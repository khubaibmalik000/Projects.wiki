# Chef → Ansible Migration — HPC Estate Re-platform

**Client: Eli Lilly HPC team. Status: in progress.**

A full re-platform of a large HPC compute estate from Chef to Ansible Automation Platform. This is explicitly *not* a lift-and-shift: every Chef cookbook is redesigned as an Ansible role and validated with Molecule against real EC2 instances (replacing Chef Test Kitchen), rather than mechanically transliterated. This page walks through the actual pilot conversion (nginx) file by file, the reuse-ordered migration strategy, and the conventions the team established from doing real conversions — not from a migration guide.

## Scope, and why the migration is ordered the way it is

A full scan of the Chef estate found:

| Metric | Count |
|---|---|
| Role files (server groups) | 161 |
| Unique cookbooks | 186 |
| Recipe references across all roles | 2,328 |
| OS split | RHEL 9 (majority), RHEL 8, one legacy RHEL 7 |

References (2,328) outnumber unique cookbooks (186) by more than 12x because cookbooks are layered — a single foundational cookbook (base RPM-repo setup) is reused across 323 roles. This is the reason the migration is sequenced by **reuse count, not by cookbook size or team convenience**:

| Tier | Count | What's in it |
|---|---|---|
| Foundation | 12 | Present in nearly every server; one alone appears in 323 roles. Converted first — everything else depends on these. |
| Shared services | 36 | Schedulers (UGE, Slurm), monitoring (Nagios, Splunk), language/compiler runtimes, environment modules, GPU drivers. |
| Applications | 138 | Long-tail, single-purpose, low reuse — order-independent, the parallelizable bulk of the work. |

The rationale is straightforward but easy to get wrong under deadline pressure: converting a shared foundation cookbook *last* means every earlier conversion that depended on it has to guess at its future Ansible interface, or get re-touched once it lands. Converting it *first* means every later role builds on an already-validated, already-converted dependency — no rework, no interface guessing.

## The conversion pipeline, and where the hard gate is

```
Chef cookbook → Role scaffolded from a shared cookiecutter template (never hand-built)
              → Ansible role: tasks, defaults, templates
              → Molecule: converge + idempotence, on real EC2 (not local Docker)
              → passes, zero diff on 2nd converge
              → ansible-lint + yamllint via CI
              → PR review + merge
```

**Idempotence is a hard gate**: running `molecule converge` twice must produce zero changes on the second run. This matters because the cookiecutter template's default `test_sequence` *omits* the idempotence check — it has to be added back manually, per role, per the team's testing standard. That's a real trap for anyone who scaffolds a role and trusts the generated Molecule config as-is: it will pass CI without ever proving the role is actually idempotent.

## The nginx pilot, walked through end to end

nginx is the one cookbook that's been fully converted and validated — used specifically to prove the whole toolchain (scaffold → Molecule on real EC2 → lint → merge) before rolling the process out to the rest of the team.

### Before: the Chef pattern (`examples/before-chef-recipe.rb`)

```ruby
package 'nginx' do
  action :install
end

template '/etc/nginx/nginx.conf' do
  source 'nginx.conf.erb'
  owner 'root'
  group 'root'
  mode '0644'
  variables(
    worker_processes: node['nginx']['worker_processes'],
    worker_connections: node['nginx']['worker_connections']
  )
  notifies :reload, 'service[nginx]'
end

service 'nginx' do
  action [:enable, :start]
end
```

Three Chef resources: package, templated config with a `notifies` reload hook, and a service enabled+started.

### After: the Ansible role, resource by resource

`roles/nginx/tasks/main.yml` mirrors each Chef resource 1:1, and — per the team's traceability convention — every task is annotated with the exact Chef recipe line it replaces:

```yaml
# Mirrors: recipes/default.rb
- name: Install nginx
  ansible.builtin.package:
    name: nginx
    state: present

# Mirrors: recipes/default.rb (template resource)
- name: Deploy nginx configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    group: root
    mode: "0644"
  notify: Reload nginx

# Mirrors: recipes/default.rb (service resource)
- name: Ensure nginx is enabled and running
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

The Chef `notifies :reload, 'service[nginx]'` becomes Ansible's `notify: Reload nginx`, handled by `roles/nginx/handlers/main.yml`:

```yaml
# Mirrors: notifies :reload, 'service[nginx]' in recipes/default.rb
- name: Reload nginx
  ansible.builtin.service:
    name: nginx
    state: reloaded
```

Chef's `notifies` and Ansible's `handlers` are conceptually the same idea (only fire a side-effecting action when something actually changed) but the Ansible version is declared as a separate handler triggered by `notify:`, rather than inlined as an argument on the resource — this is one of the mechanical shape differences the traceability comments exist to bridge for a reviewer who knows the Chef side but not Ansible.

Chef attributes become `defaults/main.yml`:

```yaml
# Mirrors: attributes/default.rb
nginx_worker_processes: auto
nginx_worker_connections: 1024
nginx_keepalive_timeout: 65
nginx_server_tokens: "off"
```

And the ERB template becomes Jinja2 with the same structure, different syntax:

```jinja
{# Mirrors: templates/default/nginx.conf.erb — same structure, Jinja2 syntax #}
user  nginx;
worker_processes  {{ nginx_worker_processes }};

events {
    worker_connections  {{ nginx_worker_connections }};
}

http {
    server_tokens {{ nginx_server_tokens }};
    keepalive_timeout  {{ nginx_keepalive_timeout }};
    include /etc/nginx/conf.d/*.conf;
}
```

`roles/nginx/meta/main.yml` records role metadata — `min_ansible_version: "2.15"`, target platforms `EL 8`/`EL 9` — which has no direct Chef equivalent since cookbooks don't self-declare compatible platforms/tool versions the same way.

### How it's actually tested — Molecule against real EC2, not local Docker

This is a deliberate, non-default choice. Most Molecule tutorials default to a Docker driver because it's fast and free; this project uses the `ec2` driver instead, because the roles configure real systemd services, real package managers, and real host-level state that a container doesn't faithfully reproduce. `molecule/default/molecule.yml`:

```yaml
driver:
  name: ec2

platforms:
  - name: nginx-test-rhel9
    image_owner: self
    image_name: "RHEL-9-internal-base-*"
    instance_type: t3.medium
    region: us-east-2
    vpc_subnet_id: "${MOLECULE_SUBNET_ID}"
    security_group_ids:
      - "${MOLECULE_SECURITY_GROUP_ID}"
    ssh_user: ec2-user

scenario:
  test_sequence:
    - dependency
    - create
    - prepare
    - converge
    - idempotence     # added back manually — cookiecutter's default omits it
    - verify
    - destroy
```

Real account/subnet/security-group IDs are injected via environment variables rather than hardcoded — meaning this file is safe to check in and share across the team without leaking infra identifiers, and every role in the estate tests against the *same* baseline image family, so results are comparable role-to-role.

`molecule/default/converge.yml` is a one-line playbook that just applies the role (`roles: [nginx]`) against the test instance. `molecule/default/verify.yml` is the actual assertion layer:

```yaml
- name: Confirm nginx is installed
  ansible.builtin.command: nginx -v
  changed_when: false

- name: Confirm nginx is active
  ansible.builtin.systemd:
    name: nginx
  register: nginx_status
  failed_when: nginx_status.status.ActiveState != "active"
```

`changed_when: false` on the version check matters: without it, Ansible would report this read-only command as a "change" on every run, which would silently break the idempotence gate (a converge that reports changes on its second pass, even from a no-op verification command, fails the idempotence check for the wrong reason).

### Linting lives in CI, not in Molecule

`ci/lint.yml` runs `ansible-lint` and `yamllint` as a separate GitHub Actions job, triggered on any PR touching `roles/**`. The README is explicit about why this is a separate job rather than part of `molecule test`: current Molecule versions dropped native lint integration from the test sequence, so the team moved linting to CI instead of trying to route around the missing feature inside Molecule itself.

## Conventions established from real conversion work

These aren't theoretical best practices — the README is explicit that each one traces back to something that actually happened during conversion work:

- **Never hand-build role scaffolding** — always start from the shared cookiecutter template, so every role has the same shape and the idempotence-gate fix is a known, repeatable step rather than something each engineer has to remember independently.
- **Ruby attribute logic becomes Jinja2 inside `set_fact`**, not hand-translated imperative Ansible — this keeps the translation mechanical and reviewable against the original Chef logic rather than introducing new logic during the port.
- **Secrets go into Ansible Vault, never plaintext** — enforced as a rule specifically *because* a real plaintext token was found and flagged during the testing-standard work. This is a rule born from an actual near-miss, not a generic security checklist item.
- **Fully-qualified module names** (`ansible.builtin.package`, `ansible.builtin.template`, `amazon.aws.*`) throughout — visible in every task in the nginx role — avoids ambiguity if a short module name collides across collections.
- **Testing infrastructure is shared, not per-role**: one AWS test account/region, one SSH key pair in team secrets storage (never per-user), and a fixed family of internal base AMIs. This is what makes Molecule results comparable across the 186-cookbook estate instead of each engineer's results being an artifact of their personal test setup.

## Chef → Ansible concept mapping

| Chef | Ansible |
|---|---|
| Cookbook | Role |
| Recipe (Ruby) | Tasks file (YAML) |
| Attributes | `defaults/main.yml` + `host_vars` |
| Ruby logic in attributes | Jinja2 inside `set_fact` |
| ERB template | Jinja2 (`.j2`) template |
| Roles / run_list | Inventory groups + playbook |
| Test Kitchen + InSpec | Molecule on real EC2 |
| cookstyle | `ansible-lint` + `yamllint` |

## What's actually done vs. not — don't overstate this

The README is careful to draw this line, and it's worth preserving here rather than smoothing over: only nginx is a real, pilot-validated conversion. Splunk OTel Collector is in progress and serves as the current reference example for team conventions, but isn't merged. pandoc is a scaffold-only artifact generated purely to prove the AWS/SSH/Molecule toolchain works — it contains generic starter tasks with no actual pandoc logic, and should not be read as a completed conversion.

## Open decisions — genuinely unresolved, not just unstated

- Molecule verifier: native Ansible assertions (as used in the nginx pilot's `verify.yml`) vs. InSpec, as the team-wide default.
- What replaces Chef's ~30-minute self-heal / drift-correction loop — Ansible doesn't have a direct equivalent, and no replacement pattern has been decided.
- Whether to keep supporting both UGE and Slurm schedulers long-term or consolidate on one.
- Approved instance types and budget ceiling for GPU/high-memory Molecule test runs — relevant because some of the 138 application-tier cookbooks configure GPU drivers, which need real GPU instances to test against.

## Why this design over the obvious alternatives

- **Cookiecutter scaffolding over hand-building** — guarantees the idempotence-gate omission is fixed the same way every time, and gives every role in a 186-cookbook estate the same directory shape, which matters a lot when 138 of those conversions are happening in parallel across a team.
- **EC2 Molecule driver over Docker** — the roles manage real systemd units and host-level package state that containers don't reproduce faithfully; testing against the same instance type/AMI family the roles will actually run on catches problems Docker-based testing would miss.
- **CI-based linting over `molecule test`-integrated linting** — a pragmatic response to a tooling regression (Molecule dropping native lint), not a deliberate architectural preference.

## Repo layout

| File | Purpose |
|---|---|
| `examples/before-chef-recipe.rb` | The generic Chef pattern being replaced (illustrative reconstruction) |
| `roles/nginx/tasks/main.yml` | Converted tasks, each annotated with the Chef recipe it mirrors |
| `roles/nginx/defaults/main.yml` | Converted from Chef attributes |
| `roles/nginx/handlers/main.yml` | Converted from the Chef `notifies` pattern |
| `roles/nginx/templates/nginx.conf.j2` | Converted from the ERB template |
| `roles/nginx/meta/main.yml` | Role metadata (platforms, min Ansible version) |
| `molecule/default/molecule.yml` | Shared EC2 driver config — real IDs come from env vars |
| `molecule/default/converge.yml`, `verify.yml` | Molecule provisioning and verification playbooks |
| `ci/lint.yml` | `ansible-lint` + `yamllint`, run in CI |

Role code, config values, and infrastructure identifiers are illustrative, modeled on the real nginx pilot, with internal AWS account details, key names, and repo URLs generalized for this public repo.

## Stack

Ansible + Ansible Automation Platform (target) · Molecule (EC2 driver) · Cookiecutter role scaffolding · `ansible-lint` / `yamllint` · GitHub Actions · Ansible Vault

---
[[Home]]
