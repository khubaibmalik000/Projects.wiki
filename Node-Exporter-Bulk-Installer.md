# Node Exporter Bulk Installer (SSH loop)

A bash script (`install_node_exporter.sh`) that installs and secures Prometheus Node Exporter across a list of servers over plain SSH — no Ansible, no config management tool, just `sshpass` and a heredoc. It's the sibling project to [[Ansible Node Exporter Installer|Ansible-Node-Exporter-Installer]], covering the same end goal (Node Exporter + Basic Auth + systemd service, across a fleet) via the simplest possible toolchain instead of a config management layer.

## The core mechanism: a remote heredoc per host

```bash
while read -r IP USERNAME; do
  sshpass -p "$SSH_PASSWORD" ssh -o StrictHostKeyChecking=no $SSH_USER@$IP "bash -s" <<ENDSSH
set -e
...
ENDSSH
done < "$NODE_FILE"
```

`"bash -s"` tells the remote SSH session to read a script from stdin, and the local heredoc (`<<ENDSSH ... ENDSSH`) is what gets piped to it — effectively shipping a whole shell script over the SSH connection in one round trip rather than running individual remote commands one at a time. `set -e` *inside* the heredoc means the remote script aborts on its first failure, same as the local backup/cleanup scripts elsewhere in this portfolio — a single failed step (e.g., `apt install` failing) stops that host's provisioning rather than continuing into a broken half-installed state.

The nodes file format (`IP USERNAME` pairs) is read with `while read -r IP USERNAME; do ... done < "$NODE_FILE"` — a standard bash idiom for looping over a file line by line, where each line supplies both the target IP and the Node Exporter system username to create on that host, letting different hosts use different Node Exporter usernames if needed.

## Variable interpolation: local vs. remote, and why some are escaped

This is the trickiest part of the script to get right, and it's worth understanding explicitly. Inside the heredoc, some variables (`$USERNAME`, `$EXPORTER_PASSWORD`) are meant to be substituted *locally* before the script is even sent over SSH, while others need to be evaluated *on the remote host* after arrival:

```bash
HASH=\$(htpasswd -nb $USERNAME $EXPORTER_PASSWORD | cut -d: -f2)
cat | sudo tee /etc/node_exporter_web.yml >/dev/null <<WEB
basic_auth_users:
  $USERNAME: "\$HASH"
WEB
```

`$USERNAME` and `$EXPORTER_PASSWORD` are unescaped, so the *local* shell substitutes their actual values into the heredoc text before it's sent — meaning the credential and username are baked into the literal script text transmitted over SSH. `\$HASH` is escaped with a backslash specifically so the local shell does *not* expand it (there's no local `$HASH` variable to expand anyway) — instead, the literal string `$HASH` is preserved in the remote script text, and it's the *remote* bash session that evaluates `htpasswd` and assigns `$HASH` when the script actually runs on the target host. Getting this escaping wrong in either direction is one of the most common failure modes with nested heredocs — an unescaped `$HASH` would try to expand a non-existent local variable and silently produce an empty hash in the remote config.

## The full per-host provisioning sequence

```bash
export DEBIAN_FRONTEND=noninteractive
sudo apt update -y
sudo apt install -y curl apache2-utils

id $USERNAME &>/dev/null || sudo useradd -rs /usr/sbin/nologin $USERNAME

cd /tmp
curl -LO https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz
tar xzf node_exporter-1.7.0.linux-amd64.tar.gz
sudo cp node_exporter-1.7.0.linux-amd64/node_exporter /usr/local/bin/
sudo chown $USERNAME:$USERNAME /usr/local/bin/node_exporter
```

`DEBIAN_FRONTEND=noninteractive` prevents `apt` from blocking on an interactive prompt it can't display over a non-interactive SSH heredoc session — without it, an `apt install` that needs to ask a question (e.g., a config file conflict) would hang the script indefinitely rather than failing or proceeding. The `id $USERNAME &>/dev/null || useradd ...` check is the same idempotency pattern seen in the Ansible sibling project — safe to re-run against an already-provisioned host without erroring on user creation.

The web config permissions are locked down immediately after being written:

```bash
sudo chown $USERNAME:$USERNAME /etc/node_exporter_web.yml
sudo chmod 600 /etc/node_exporter_web.yml
```

`600` means only the owning user (`$USERNAME`, the same account the systemd service runs as) can read the file containing the bcrypt hash — a basic but important hardening step, since the whole point of Basic Auth on Node Exporter is defeated if the hash file is world-readable.

## Design rationale: why SSH-loop over Ansible here

This project and the Ansible version solve the same problem with deliberately different tradeoffs: the SSH-loop version needs zero control-node tooling beyond `sshpass` and a `NODE_FILE` — no inventory format, no playbook syntax, no Python on either end. That makes it a reasonable choice for a very small fleet, a one-off provisioning pass, or an environment where introducing Ansible isn't worth the setup cost. The tradeoff is everything Ansible would otherwise give for free: parallel execution across hosts (this loop is fully sequential — one host finishes before the next starts), structured error aggregation across the whole fleet, and check-mode/dry-run support.

## Gotchas

- **Fully sequential execution.** For a large fleet, provisioning time scales linearly with host count — there's no `-f <forks>`-style parallelism the way Ansible provides by default.
- **Password-based SSH auth via `sshpass`** is inherently less secure than key-based auth — the README calls this out directly, recommending SSH keys for larger or more dynamic fleets. `sshpass` also means the SSH password briefly exists in the process list/shell history unless care is taken.
- **A failure partway through one host's heredoc (`set -e` triggers) stops that host's provisioning but the loop continues to the next host** — there's no fleet-wide success/failure summary at the end, so verifying success across all hosts means checking each one (or wrapping the loop with your own logging).
- **Node Exporter version (`v1.7.0`) is hardcoded** in the download URL — bumping it means editing the script directly, there's no version variable at the top the way `basic_auth_plain_password` etc. are configurable.

## How to run this

```bash
# nodes file — one "IP USERNAME" pair per line:
# 10.0.0.11 node_exporter
# 10.0.0.12 node_exporter

# edit NODE_FILE, SSH_USER, SSH_PASSWORD, EXPORTER_PASSWORD at the top of the script

chmod +x install_node_exporter.sh
./install_node_exporter.sh
```

## Requirements

`sshpass` · SSH (password auth) access to every target host · Debian/Ubuntu-based targets (uses `apt`)

---
[[Home]]
