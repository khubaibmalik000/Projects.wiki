# RustDesk Docker Server

A self-hosted [RustDesk](https://rustdesk.com/) remote-desktop server, deployed via a three-service Docker Compose stack — running the open-source ID/rendezvous server, relay server, and a web admin console on top of them.

## The three services and how they relate

```yaml
services:
  hbbs:      # ID/rendezvous server
    command: hbbs
    ports: ["21115:21115", "21116:21116", "21116:21116/udp", "21118:21118"]
    depends_on: [hbbr]

  hbbr:      # Relay server
    command: hbbr
    ports: ["21117:21117", "21119:21119"]

  rustdesk-api:   # Web admin console + REST API
    environment:
      - RUSTDESK_API_RUSTDESK_ID_SERVER=hbbs:21116
      - RUSTDESK_API_RUSTDESK_RELAY_SERVER=hbbr:21117
    depends_on: [hbbs, hbbr]
```

Both `hbbs` and `hbbr` come from the *same* image (`rustdesk/rustdesk-server`) — the only difference is the `command` passed to the container (`hbbs` vs `hbbr`), which selects which of the two server roles that image binary runs as. This is worth understanding because it means the two services aren't independently-built components — they're the same binary running in two different modes, connected to each other:

- **`hbbs`** (ID/rendezvous server) handles client registration and NAT traversal — when a RustDesk client connects, it's `hbbs` that helps two peers discover each other's real network paths and attempt a direct P2P connection.
- **`hbbr`** (relay server) is the fallback when P2P negotiation fails (both peers behind restrictive NAT, no viable direct path) — traffic gets relayed through `hbbr` instead of going peer-to-peer, at the cost of routing all session traffic through the server.

`rustdesk-api` sits on top of both, addressing them by Docker Compose's internal service DNS (`hbbs:21116`, `hbbr:21117`) rather than external ports — since all three containers share the Compose network, they can reach each other directly without going through the host's published ports at all.

## Why port 21116 needs both TCP and UDP

```yaml
ports:
  - "21116:21116"
  - "21116:21116/udp"
```

This single line pair reflects a real protocol requirement, not redundancy: NAT traversal techniques (STUN-like hole punching) that `hbbs` uses to help peers find direct P2P paths typically rely on UDP, while the initial client-to-server registration and control channel uses TCP. Docker Compose requires separate port mapping entries for TCP vs UDP on the same port number because they're genuinely different transport-layer bindings — omitting the UDP mapping would silently break P2P NAT traversal while the TCP-dependent parts of the service kept working, which is a confusing failure mode to debug without knowing this distinction upfront.

## The identity keypair: the one piece of state you cannot regenerate

On first boot, `hbbs` generates an Ed25519 keypair (`id_ed25519` / `id_ed25519.pub`) under the `./data` volume mount. This keypair *is* the server's identity from the perspective of every already-paired client — the README is explicit that losing it breaks every client that has already been configured to trust this server's public key. This is the single most important operational fact about running this stack: the keypair isn't just config, it's the trust anchor the whole deployment depends on, and it has no automatic backup or regeneration path that preserves existing client trust. Losing `./data` means re-distributing a new public key to every client that was previously configured — effectively a full re-onboarding, not a simple restart.

## Two separate SQLite databases, two separate concerns

```yaml
hbbs:
  volumes: ["./data:/root"]        # hbbs/hbbr state: keypair + registered clients DB
rustdesk-api:
  volumes: ["./data-api:/app/data"] # rustdesk-api's own DB: users, admin console
```

`./data` and `./data-api` are deliberately separate volumes because they belong to different components with different lifecycles — `hbbs`/`hbbr`'s SQLite DB tracks registered clients and relies on the identity keypair living alongside it, while `rustdesk-api`'s DB tracks admin console users and is entirely independent software (`lejianwen/rustdesk-api`, a third-party project built on top of the official RustDesk server, not part of RustDesk's own codebase). Both need to be backed up, but they're not interchangeable — restoring one without the other would leave you with either working NAT traversal and no admin console history, or vice versa.

## Client-side gotcha: the field format is inconsistent, deliberately

The README flags this directly because it trips people up: in the RustDesk client's Settings → Network panel, the **ID server** and **Relay server** fields take a bare `host:port` (e.g. `192.0.2.10:21116`), while the **API server** field takes a full URL with scheme (`http://192.0.2.10:21114`). This isn't a typo in the documentation — it reflects that the ID/relay protocol is a custom TCP/UDP protocol the client speaks directly, while the API server is a genuine HTTP REST API `rustdesk-api` exposes, so the client's config UI expects the format appropriate to each.

## Gotchas

- **`RUSTDESK_API_RUSTDESK_API_SERVER` and `RUSTDESK_API_RUSTDESK_KEY` are placeholders** (`YOUR_SERVER_IP`, `CHANGE_ME_SERVER_PUBLIC_KEY`) — both need to be set to your actual server's reachable address and its real public key (from `./data/id_ed25519.pub`, or the `hbbs` container logs) before the admin console can correctly hand out working client configs.
- **No TLS/reverse proxy is configured in this compose file** — the API server is plain HTTP by default; putting a TLS-terminating reverse proxy in front of `rustdesk-api` (and potentially the ID/relay ports, depending on client capability) is left as an operational step not covered here.
- **`./data` and `./data-api` aren't included in the repo**, by design — they're host-specific runtime state (keys, per-deployment databases), not something that belongs in version control.

## How to run this

```bash
docker compose up -d
```

Then find the server's public key (container logs or `./data/id_ed25519.pub`), set it and the reachable server address in the compose file's `rustdesk-api` environment block, and configure clients under **Settings → Network**:

- ID server: `<your-server-ip>:21116`
- Relay server: `<your-server-ip>:21117`
- API server: `http://<your-server-ip>:21114` (optional)
- Key: contents of `./data/id_ed25519.pub`

## Requirements

Docker + Docker Compose · ports `21114-21119` reachable from clients (21116 needs both TCP and UDP)

---
[[Home]]
