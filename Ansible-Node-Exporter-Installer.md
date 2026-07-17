# Ansible Node Exporter Installer

A runbook + Ansible playbook that bulk-installs Prometheus Node Exporter across a fleet, secured with HTTP Basic Auth, using `raw` tasks exclusively — meaning it works even on hosts that don't have Python 3 installed. This last point is the whole reason the playbook is written the way it is: a normal Ansible module (`ansible.builtin.package`, `ansible.builtin.template`, etc.) depends on Python being present on the target to interpret the module code that gets shipped over; `raw` bypasses that entirely and just executes a shell command over SSH, which is why it's the only module type usable against a fleet that hasn't been bootstrapped yet.

## The bootstrapping problem this solves

Most Ansible playbooks assume Python 3 is already on the target — a reasonable assumption for a fleet that's already under config management, but not for freshly provisioned or legacy hosts. This project's inventory setup documents both paths explicitly:

```bash
# If Python 3 is already installed:
ansible all -m ping --ask-pass

# If it isn't:
ansible all -i /etc/ansible/hosts -m raw -a "echo pong" --ask-pass -u khubaib \
  -o -e 'ansible_ssh_common_args="-o StrictHostKeyChecking=no"'
```

The second form is the fallback for a genuinely Python-less target — `raw` is one of the only module types (along with `script`) that doesn't require the Ansible Python runtime on the remote end.

## Walking through the playbook, task by task

Every task in `install_node_exporter.txt` uses `raw`, chained together to reconstruct what a normal multi-module playbook would otherwise do with `get_url`, `unarchive`, `user`, `template`, and `systemd` modules:

```yaml
- name: Download Node Exporter
  raw: curl -LO https://github.com/prometheus/node_exporter/releases/download/v{{ node_exporter_version }}/node_exporter-{{ node_exporter_version }}.linux-amd64.tar.gz

- name: Extract Node Exporter
  raw: tar xvf node_exporter-{{ node_exporter_version }}.linux-amd64.tar.gz

- name: Move Node Exporter binary
  raw: sudo cp node_exporter-{{ node_exporter_version }}.linux-amd64/node_exporter /usr/local/bin/

- name: Create node_exporter Linux user
  raw: sudo id -u node_exporter >/dev/null 2>&1 || sudo useradd -rs /bin/false node_exporter
```

The user-creation task is worth noting as an idempotency pattern even inside a `raw` task: `id -u node_exporter || useradd ...` only creates the user if it doesn't already exist, rather than unconditionally running `useradd` (which would fail loudly on a second playbook run against an already-provisioned host). This is a deliberate idempotency check embedded in shell logic, since `raw` gives up Ansible's built-in module-level idempotency (a real `ansible.builtin.user` task is naturally idempotent; a bare shell command isn't unless you write the check yourself).

## Generating the Basic Auth credential

```yaml
- name: Generate hashed password for Basic Auth
  raw: |
    HASHED_PASS=$(htpasswd -nbBC 10 dummy {{ basic_auth_plain_password }} | cut -d: -f2)
    echo $HASHED_PASS | sudo tee /tmp/node_exporter_hash.txt

- name: Create Node Exporter web config with proper YAML
  raw: |
    HASH=$(cat /tmp/node_exporter_hash.txt)
    echo "basic_auth_users:" | sudo tee /etc/node_exporter_web.yml
    echo "  {{ inventory_hostname }}: '$HASH'" | sudo tee -a /etc/node_exporter_web.yml
```

`htpasswd -nbBC 10` generates a bcrypt hash (`-B`) with cost factor 10 (`-C 10`) rather than storing the password in cleartext — Node Exporter's `--web.config.file` format expects a bcrypt hash for basic auth users, not a plaintext credential, so the plaintext `basic_auth_plain_password` variable only exists transiently in the hashing command and is never written to disk. The hash is written to an intermediate file (`/tmp/node_exporter_hash.txt`) and read back in the next task because `raw` tasks don't share shell state or Ansible facts between separate task invocations the way a single shell script would — each `raw` task is its own independent SSH command.

## Systemd unit and the final verification loop

```yaml
- name: Create systemd service file
  raw: |
    echo "[Unit]
    Description=Prometheus Node Exporter
    After=network.target

    [Service]
    User=node_exporter
    ExecStart=/usr/local/bin/node_exporter --web.config.file=/etc/node_exporter_web.yml

    [Install]
    WantedBy=multi-user.target" | sudo tee /etc/systemd/system/node_exporter.service
```

The service runs as the dedicated `node_exporter` user created earlier, not root — a basic least-privilege practice for a metrics exporter that has no reason to run with elevated permissions. Verification after the playbook run checks both service state and that auth is actually enforced:

```bash
ansible -i /etc/ansible/hosts workers -m raw -a "systemctl is-active node_exporter" -u khubaib -k -b -K

ansible -i /etc/ansible/hosts workers -m raw -a \
  "curl -s -o /dev/null -w '%{http_code}' -u <inventory_hostname>:<password> http://<ansible_host>:9100/metrics" \
  -u khubaib -k -b -K
```

The second check isn't just "is the service up" — it's "is the service up *and actually enforcing the auth we configured*," by asserting the metrics endpoint returns HTTP 200 only with the correct credentials. A service that's running but has silently fallen back to unauthenticated access would fail this check differently than a service that's down entirely, which is a useful distinction during rollout verification across a fleet.

## Gotchas

- **`raw` tasks give up nearly all of Ansible's idempotency/error-handling guarantees.** Every safety property this playbook has (the `id -u || useradd` check, for example) had to be hand-written into the shell command, because `raw` is just "run this over SSH" — there's no dry-run/check-mode support, no automatic "already in desired state" detection.
- **This is explicitly a bootstrapping tool, not a long-term config management pattern.** Once Python 3 is present on the fleet, the natural next step is migrating this to normal Ansible modules (`ansible.builtin.get_url`, `ansible.builtin.user`, `ansible.builtin.template`, `ansible.builtin.systemd`) to regain idempotency checks, check-mode, and better error reporting — the README's own "bonus one-liner" for discovering hostnames on raw IPs exists specifically for the pre-bootstrap phase this tool targets.
- **Inventory hostnames/IPs and the auth password are placeholders** in this repo — real fleet details need to replace them before running against anything real.

## How to run this

```bash
sudo apt install ansible
sudo mkdir -p /etc/ansible && sudo chown -R $(whoami):$(whoami) /etc/ansible
sudo nano /etc/ansible/hosts   # define [workers] group

ansible-playbook -i /etc/ansible/hosts /etc/ansible/playbooks/install_node_exporter_basic_auth.yml \
  -u <ssh_user> -k -b -K

ansible -i /etc/ansible/hosts workers -m raw -a "systemctl is-active node_exporter" -u <ssh_user> -k -b -K
```

## Requirements

Ansible control node with SSH access to targets · `sshpass` (for password-based SSH auth) · `apache2-utils` on targets (auto-installed by the playbook, for `htpasswd`)

---
[[Home]]
