# Terraform AWS EKS Platform

A modular, environment-aware Terraform project that provisions a production-grade Amazon EKS platform from scratch — VPC, IAM, and the Kubernetes control plane + managed node group — structured the way a real infrastructure team organizes multi-environment IaC, not as one flat `main.tf`. This page walks through the actual module graph, the apply order, and the specific mechanisms (OIDC/IRSA, remote state bootstrapping, environment-specific tradeoffs) that make this more than a boilerplate `terraform-aws-eks-module` wrapper.

## Repository structure and the resource dependency graph

```
terraform-aws-eks-platform/
├── modules/
│   ├── vpc/     — VPC, public/private subnets across AZs, IGW, NAT Gateway(s), route tables
│   ├── iam/     — IAM roles for the EKS control plane and worker nodes
│   └── eks/     — EKS cluster, managed node group, cluster security group, OIDC provider (IRSA)
├── environments/
│   ├── dev/     — smaller, cost-optimized (single NAT GW, SPOT nodes)
│   └── prod/    — HA (NAT GW per AZ), on-demand nodes, 3 AZs
├── bootstrap/   — one-time setup: S3 bucket + DynamoDB table for remote state
```

Each environment's `main.tf` (dev and prod are structurally identical, differing only in the values passed in) wires the three modules together in dependency order:

```hcl
module "vpc" {
  source = "../../modules/vpc"
  single_nat_gateway = true   # dev only — prod sets this false
  ...
}

module "iam" {
  source = "../../modules/iam"
  ...
}

module "eks" {
  source = "../../modules/eks"
  cluster_role_arn = module.iam.cluster_role_arn
  node_role_arn    = module.iam.node_role_arn
  subnet_ids       = module.vpc.private_subnet_ids
  node_capacity_type = "SPOT"       # dev; prod uses "ON_DEMAND"
  ...
}
```

The actual apply order Terraform derives from this is: **`vpc` and `iam` have no dependency on each other and can apply in parallel**, but **`eks` depends on outputs from both** — `module.vpc.private_subnet_ids` (where the node group and control plane ENIs live) and `module.iam.cluster_role_arn`/`module.iam.node_role_arn` (which IAM identities the cluster and nodes assume). Terraform's dependency graph resolves this automatically from the `module.X.output` references — there's no explicit `depends_on` needed here because the data dependency itself establishes the order.

## The VPC module, resource by resource

`modules/vpc/main.tf` builds a fairly standard two-tier network, but a few details are deliberate rather than default:

```hcl
resource "aws_subnet" "public" {
  count = local.az_count
  tags = merge(local.common_tags, {
    "kubernetes.io/role/elb"                    = "1"
    "kubernetes.io/cluster/${var.cluster_name}" = "shared"
  })
}

resource "aws_subnet" "private" {
  count = local.az_count
  tags = merge(local.common_tags, {
    "kubernetes.io/role/internal-elb"           = "1"
    "kubernetes.io/cluster/${var.cluster_name}" = "shared"
  })
}
```

These `kubernetes.io/role/elb` and `kubernetes.io/role/internal-elb` tags aren't cosmetic — they're how the in-cluster AWS Load Balancer Controller (or the legacy in-tree cloud provider) discovers *which* subnets to place external vs. internal load balancers into, when a `Service` of type `LoadBalancer` or an `Ingress` gets created later. Without these tags, subnet auto-discovery for load balancer provisioning silently fails and requires manual subnet ID annotation on every Service/Ingress instead.

The NAT Gateway logic is the clearest embodiment of the dev/prod cost-vs-HA tradeoff in the whole codebase:

```hcl
resource "aws_eip" "nat" {
  count = var.single_nat_gateway ? 1 : local.az_count
}

resource "aws_nat_gateway" "this" {
  count         = var.single_nat_gateway ? 1 : local.az_count
  subnet_id     = aws_subnet.public[count.index].id
}

resource "aws_route_table" "private" {
  count = local.az_count
  route {
    nat_gateway_id = var.single_nat_gateway ? aws_nat_gateway.this[0].id : aws_nat_gateway.this[count.index].id
  }
}
```

With `single_nat_gateway = true` (dev), every private subnet's route table points at the *same* single NAT Gateway (`aws_nat_gateway.this[0]`) regardless of which AZ it's in — meaning traffic from a private subnet in `us-east-1b` crosses an AZ boundary to reach the NAT Gateway sitting in `us-east-1a`'s public subnet. That's the actual cost/HA tradeoff made concrete: it's cheaper (one NAT Gateway instead of N) but means an AZ outage in AZ1 (where the shared NAT lives) takes down outbound internet access for *every* AZ's private subnets, not just its own. With `single_nat_gateway = false` (prod), each AZ gets its own NAT Gateway (`aws_nat_gateway.this[count.index]`), so an AZ failure only affects that AZ's own outbound path — this is the concrete mechanism behind the README's stated "NAT Gateway per AZ for HA" design decision.

## The IAM module: two roles, minimal and explicit

`modules/iam/main.tf` creates exactly two roles, each scoped to the AWS service that assumes it:

```hcl
data "aws_iam_policy_document" "eks_assume_role" {
  statement {
    principals { type = "Service", identifiers = ["eks.amazonaws.com"] }
  }
}
resource "aws_iam_role" "cluster" { ... }
resource "aws_iam_role_policy_attachment" "cluster_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
}
```

```hcl
data "aws_iam_policy_document" "ec2_assume_role" {
  statement {
    principals { type = "Service", identifiers = ["ec2.amazonaws.com"] }
  }
}
resource "aws_iam_role" "node" { ... }
resource "aws_iam_role_policy_attachment" "node_worker_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
}
resource "aws_iam_role_policy_attachment" "node_cni_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
}
resource "aws_iam_role_policy_attachment" "node_ecr_readonly" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
}
```

The **cluster role** is assumed by the EKS control plane itself (`eks.amazonaws.com`) with exactly one AWS-managed policy — the minimum needed for EKS to manage the cluster's AWS-side resources. The **node role** is assumed by EC2 instances (`ec2.amazonaws.com`) and needs three separate managed policies: `AmazonEKSWorkerNodePolicy` (join the cluster, report status), `AmazonEKS_CNI_Policy` (the VPC CNI plugin needs to attach/detach ENIs and assign IPs for pod networking), and `AmazonEC2ContainerRegistryReadOnly` (pull images from ECR). This is a deliberately minimal, AWS-managed-policy-only IAM surface — no custom inline policies, no wildcard permissions — which keeps the IAM footprint auditable at a glance.

## The EKS module: control plane, node group, and OIDC/IRSA

`modules/eks/main.tf` is where the cluster and its node group actually get created, plus a piece that's easy to skip if you're following a generic tutorial — the OIDC provider for IRSA:

```hcl
resource "aws_eks_cluster" "this" {
  vpc_config {
    subnet_ids              = var.subnet_ids
    security_group_ids      = [aws_security_group.cluster.id]
    endpoint_public_access  = var.endpoint_public_access
    endpoint_private_access = var.endpoint_private_access
  }
}

resource "aws_eks_node_group" "default" {
  cluster_name  = aws_eks_cluster.this.name
  node_role_arn = var.node_role_arn
  subnet_ids    = var.subnet_ids   # private subnets — nodes have no public IPs

  update_config { max_unavailable = 1 }

  lifecycle {
    ignore_changes = [scaling_config[0].desired_size]
  }
}

data "tls_certificate" "eks" {
  url = aws_eks_cluster.this.identity[0].oidc[0].issuer
}

resource "aws_iam_openid_connect_provider" "eks" {
  url             = aws_eks_cluster.this.identity[0].oidc[0].issuer
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = [data.tls_certificate.eks.certificates[0].sha1_fingerprint]
}
```

Three details worth understanding here:

- **`lifecycle { ignore_changes = [scaling_config[0].desired_size] }`** exists because `desired_size` is meant to be managed by the Cluster Autoscaler (or Karpenter) at runtime once the cluster is live, not by Terraform on every apply. Without this `ignore_changes`, a routine `terraform apply` after the autoscaler has scaled the node group up or down would try to force it back to the `tfvars`-defined `desired_size`, fighting the autoscaler — a classic Terraform/autoscaler conflict this line specifically prevents.
- **`update_config { max_unavailable = 1 }`** bounds how many nodes can be replaced simultaneously during a managed node group update (e.g., an AMI version bump) — limiting blast radius during node replacement rather than letting the whole group cycle at once.
- **The OIDC provider is what makes IRSA (IAM Roles for Service Accounts) possible.** EKS clusters expose an OIDC issuer URL; registering that issuer as an AWS IAM OIDC identity provider (with a thumbprint derived from its TLS certificate) is the prerequisite that lets individual Kubernetes ServiceAccounts assume fine-grained IAM roles directly, instead of every pod on a node inheriting the same broad node IAM role. This is set up here even though no application workloads or IRSA roles exist yet in this repo — it's provisioned as platform-level infrastructure so that application teams can adopt IRSA later without needing to touch the cluster's Terraform.

## Remote state: the bootstrap chicken-and-egg problem, solved explicitly

`bootstrap/main.tf` exists to solve a genuine bootstrapping paradox: `environments/dev` and `environments/prod` both use an S3 backend for remote state (with DynamoDB locking), but *something* has to create that S3 bucket and DynamoDB table before any environment can `terraform init` against them. The bootstrap module's own comment states this directly: "it deliberately has no remote backend of its own (chicken-and-egg problem)" — its state stays local (or can be migrated into the bucket it creates, after the fact, as a manual follow-up step).

```hcl
resource "aws_s3_bucket_versioning" "terraform_state" {
  versioning_configuration { status = "Enabled" }
}
resource "aws_s3_bucket_server_side_encryption_configuration" "terraform_state" {
  rule { apply_server_side_encryption_by_default { sse_algorithm = "AES256" } }
}
resource "aws_s3_bucket_public_access_block" "terraform_state" {
  block_public_acls = true
  block_public_policy = true
  ignore_public_acls = true
  restrict_public_buckets = true
}
resource "aws_dynamodb_table" "terraform_locks" {
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"
}
```

Versioning is enabled so a corrupted or accidentally-`terraform destroy`'d state file can be recovered from a prior version; encryption-at-rest and a full public-access block are baseline hardening for a bucket holding Terraform state (which routinely contains resource IDs and can contain sensitive values); `PAY_PER_REQUEST` billing on the lock table avoids provisioning fixed DynamoDB capacity for what's typically very low, bursty lock-check traffic. `lifecycle { prevent_destroy = true }` on the state bucket itself is a deliberate guardrail against a `terraform destroy` run against the bootstrap config accidentally deleting the bucket every other environment's state lives in.

Each environment's `backend.tf` then references this bucket by name, with an explicit note about *why* it can't be templated:

```hcl
# Terraform doesn't allow variables in a `backend` block.
terraform {
  backend "s3" {
    bucket         = "CHANGE_ME_terraform-state-bucket"
    key            = "eks-platform/dev/terraform.tfstate"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

This is a real, easy-to-forget Terraform limitation worth flagging explicitly: `backend` blocks can't reference variables or use interpolation, so the bucket name has to be hand-edited after bootstrap rather than flowing automatically from bootstrap's output — a rough edge in Terraform itself, not a gap in this project's design.

## Dev vs. prod, concretely

| | dev | prod |
|---|---|---|
| AZs | 2 (`us-east-1a/b`) | 3 (`us-east-1a/b/c`) |
| NAT Gateways | 1 shared | 1 per AZ |
| Node capacity type | SPOT | ON_DEMAND |
| Instance type | `t3.medium` | `m5.large` |
| Node count (desired/min/max) | 2 / 1 / 3 | 3 / 3 / 10 |

Every one of these differences is expressed purely through `terraform.tfvars` values and one hardcoded difference in each environment's `main.tf` (`single_nat_gateway` and `node_capacity_type`) — the underlying modules themselves have no environment-awareness baked in, which is the actual point of the modules/environments split: the same reusable `vpc`/`iam`/`eks` modules produce a cheap, low-HA dev cluster or a full-HA prod cluster purely from different inputs, not different code paths.

## CI: what actually gets checked on every push

`.github/workflows/terraform-ci.yml` runs four jobs, three of them (`validate`, `tflint`, `checkov`) gated behind `fmt` passing first:

```yaml
validate:
  needs: fmt
  strategy:
    matrix:
      dir: [bootstrap, environments/dev, environments/prod]
  steps:
    - run: terraform init -backend=false -input=false
    - run: terraform validate
```

`-backend=false` is the detail that makes this workable in CI without real AWS credentials or state access — `terraform validate` only needs to check syntax and internal consistency (variable types, resource argument shapes), not actually talk to a real backend, so initializing without backend configuration lets CI validate all three configurations without needing S3/DynamoDB credentials at all. `checkov` runs with `soft_fail: true` — meaning security scan findings are surfaced in the CI output but don't block the pipeline, a common pragmatic choice for a security scanner that can have false positives, while still keeping the findings visible for review rather than suppressing them entirely.

## Gotchas

- **`endpoint_public_access` defaults to `true`** in `modules/eks/variables.tf` — meaning the EKS API server is reachable from the public internet by default unless explicitly overridden. For a real production cluster, restricting this (or pairing it with `endpoint_private_access` and a properly scoped public access CIDR) is worth deliberately deciding rather than accepting the module default silently.
- **The `desired_size` `ignore_changes` lifecycle rule means `terraform plan` will never show a diff for desired_size drift** caused by an autoscaler — which is the intended behavior, but worth knowing so you don't mistake "no diff shown" for "nothing changed."
- **Backend bucket names must be globally unique across all of AWS** (S3 bucket namespace is global) — the placeholder `CHANGE_ME_terraform-state-bucket` will fail on `terraform init` until replaced with something actually unique.

## How to run this

```bash
# 1. One-time: create the remote state backend
cd bootstrap
terraform init && terraform apply -var="state_bucket_name=your-unique-bucket-name"

# 2. Update environments/<env>/backend.tf with your bucket name, then:
cd ../environments/dev
terraform init
terraform plan  -var-file=terraform.tfvars
terraform apply -var-file=terraform.tfvars

# 3. Point kubectl at the new cluster
aws eks update-kubeconfig --region us-east-1 --name platform-dev
```

## Requirements

Terraform >= 1.5.0 · an AWS account with permissions to create VPC/IAM/EKS resources · `aws` CLI and `kubectl`

---
[[Home]]
