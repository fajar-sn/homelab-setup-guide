# Homelab Setup Guide

A step-by-step personal homelab build guide for an **HP EliteDesk 800 G4 SFF** running behind **IndiHome CGNAT**, using **Proxmox VE** as the hypervisor and **Tailscale** for zero-config remote access.

**Created:** 2026-05-01 · **Last updated:** 2026-10-19 (see [Changelog](#changelog))

---

## Project Architecture

```
Internet (IndiHome — CGNAT, no public IP)
        │
        ▼
    Your Router (OPNsense — LAN 192.168.5.1, server subnet OPT1 192.168.6.1)
        │  DHCP, DNS, Unbound Blocklist, split-DNS for *.yourdomain.com
        │  Tailscale subnet router (100.x.x.x mesh) — see Phase 2
        │
        ▼
    Proxmox VE Host (192.168.6.10:8006)
    HP EliteDesk 800 G4 SFF — NVMe-only
        │
        ├── LXC CT100: Network Services (192.168.6.100)
        │       ├── AdGuard Home  — systemd service, port 53 / admin :3000
        │       └── Traefik v3    — Docker, ports 80, 443 / dashboard :8080
        │
        └── LXC CT101: Core Services (192.168.6.101)
                └── Docker
                        ├── Portainer CE   — :9000 / :9443
                        ├── Vaultwarden    — :8080  → vault.yourdomain.com
                        ├── Immich         — :2283  → immich.yourdomain.com
                        ├── Stirling-PDF   — :8081  → pdf.yourdomain.com
                        ├── Uptime Kuma    — :3001  → status.yourdomain.com
                        ├── Syncthing      — :8384 (LAN only)
                        └── Memos          — :5230  → memos.yourdomain.com
```

### Remote Access

All `*.yourdomain.com` URLs are **internal-only**. Remote access is provided by Tailscale — no open ports, no public IP required (CGNAT-safe).

```
Remote device (phone / laptop)
    │  Tailscale ON
    ▼
Tailscale mesh (100.x.x.x) ──► OPNsense subnet router
    │  routes: 192.168.5.0/24 (LAN) + 192.168.6.0/24 (server subnet)
    ▼
OPNsense DNS: vault.yourdomain.com → 192.168.6.100 (Traefik)
    ▼
Traefik reads services.yml → forwards to CT101 Docker service
```

### Hardware & Storage

| Component | Spec |
|---|---|
| Machine | HP EliteDesk 800 G4 SFF |
| RAM | 16 GB DDR4 |
| Storage | NVMe SSD (no HDD — starter config) |
| Network | 1 GbE onboard |

| Container | ID | IP | RAM | Disk | Purpose |
|---|---|---|---|---|---|
| Network Services | CT100 | 192.168.6.100 | 1 GB | 20 GB | AdGuard Home (systemd) + Traefik (Docker) |
| Core Services | CT101 | 192.168.6.101 | 4 GB | 50 GB | Docker workloads (all user-facing services) |

---

## Tech Stack

### Infrastructure

| Layer | Technology | Role |
|---|---|---|
| Hypervisor | **Proxmox VE** | Runs LXC containers; web UI at `:8006` |
| Containers | **LXC** (Proxmox) | Lightweight OS-level isolation per service group |
| Container runtime | **Docker + Compose** | Runs all user-facing services inside CT101 |
| Container UI | **Portainer CE** | Web UI for managing Docker containers |

### Networking & DNS

| Layer | Technology | Role |
|---|---|---|
| Router / firewall | **OPNsense** | DHCP, firewall, split-DNS for `*.yourdomain.com` |
| Primary DNS | **Unbound Blocklist** (on OPNsense) | Ad-blocking + malware DNS filter |
| Backup DNS | **AdGuard Home** (CT100, systemd) | Fallback DNS if OPNsense/Unbound Blocklist has issues |
| Reverse proxy | **Traefik v3** (CT100, Docker) | TLS termination, routes by hostname to CT101 services |
| TLS certificates | **Let's Encrypt** (Cloudflare DNS challenge) | Wildcard cert for `*.yourdomain.com` |
| Remote access | **Tailscale** | WireGuard mesh — CGNAT-safe, no open ports |
| Public DNS | **Cloudflare** | Authoritative DNS for `yourdomain.com` |

### Core Services (CT101)

| Service | Technology | Purpose |
|---|---|---|
| Password manager | **Vaultwarden** | Self-hosted Bitwarden-compatible server |
| Photo management | **Immich** | Google Photos replacement; phones upload with the Immich app (hardware acceleration not configured) |
| PDF tools | **Stirling-PDF** | Merge, split, convert PDFs |
| Uptime monitor | **Uptime Kuma** | Service health checks with Telegram alerts |
| File sync | **Syncthing** | P2P encrypted sync: phone/laptop → server (Google Drive replacement) |
| Quick notes | **Memos** | Google Keep replacement; lightweight, Docker-native |

### Backup & Storage

| Tool | Role |
|---|---|
| **restic** | Encrypted, deduplicated backup snapshots |
| **Backblaze B2** | Offsite object storage (Object Lock planned — untested with restic) |
| `vzdump` (Proxmox) | Scheduled weekly job (Sunday 01:00) for CT100 and CT101 to the ZFS pool (`tank-backups`), 8 weeks kept — set up in Phase 6 Step 6.12 once the pool exists; until then only manual dumps to the NVMe |

### Planned (future phases)

| Technology | Phase | Purpose |
|---|---|---|
| Jenkins | Phase 8 | Legacy CI/CD — Groovy DSL, enterprise patterns |
| GitHub Actions (self-hosted runner) | Phase 8 | Modern CI/CD — zero RAM idle |
| SonarQube | Phase 8 | Static code analysis |
| Terraform | Phase 8 | IaC for cloud staging environments |
| Ansible | Phase 8 | Configuration management |
| Prometheus + Grafana | Phase 9 | Metrics, dashboards, Telegram alerts (30-day retention) |
| ZFS pool on the Proxmox host | After pre-flight checks and burn-in | 2 used SAS drives behind an HBA; Samba/NFS served from the host; no storage VM |
| Home Assistant (HaOS VM) | After the IoT VLAN is set up | Home automation — 16 GB is enough alone; plan 32 GB if it runs with heavier services |

---

## Setup Phases

| Phase | Description | Guide | Status |
|---|---|---|---|
| **Phase 1** | Hardware Selection — how to choose the router box, server and storage (general criteria), plus the actual build and why it was chosen | [phase-1-hardware-selection.md](docs/phase-1-hardware-selection.md) | 🚧 Draft (some facts TBD) |
| **Phase 2** | OPNsense Installation — router/firewall setup, the first install step once the hardware is on hand; optional early Tailscale remote access + family invites + ad-blocking extended to Tailscale clients | [phase-2-opnsense-installation.md](docs/phase-2-opnsense-installation.md) | ✅ Written |
| **Phase 3** | Preparation — domain → Cloudflare, BIOS VT-x, download ISO, flash USB | [phase-3-preparation.md](docs/phase-3-preparation.md) | ✅ Written |
| **Phase 4** | Proxmox Installation — install, network bridge, updates, storage | [phase-4-proxmox-installation.md](docs/phase-4-proxmox-installation.md) | ✅ Written |
| **Phase 5** | Network Services — LXC containers, AdGuard Home (systemd), Traefik (Docker), OPNsense split-DNS | [phase-5-network-services.md](docs/phase-5-network-services.md) | ✅ Written |
| **Phase 6** | Core Services — Docker, Portainer, Vaultwarden, Immich, Stirling-PDF, Uptime Kuma, Syncthing, Memos | [phase-6-core-services.md](docs/phase-6-core-services.md) | ✅ Written |
| **Phase 7** | Remote Access — client devices, testing family access to real services (subnet router, family invites, and DNS/ad-blocking over Tailscale all set up in Phase 2) | [phase-7-remote-access.md](docs/phase-7-remote-access.md) | ✅ Written |
| **Phase 8** | Dev & CI/CD — Jenkins, SonarQube, GitHub webhooks, Terraform, Ansible | *(not yet written)* | 🔲 Planned |
| **Phase 9** | Monitoring — Prometheus, Grafana, node_exporter, cAdvisor, Telegram alerts | *(not yet written)* | 🔲 Planned |
| **Phase 10** | Hardening — 2FA everywhere, SSH key-only, DNSSEC, B2 restore drill | *(not yet written)* | 🔲 Planned |
| **Phase 11** | Cloud Staging — Terraform AWS/GCP, Ansible deploy.yml, Jenkins pipeline gate | *(not yet written)* | 🔲 Planned |
| **Phase 12** | VPS Migration — Hetzner VPS, WireGuard + Caddy, replace Tailscale | *(not yet written)* | 🔲 Planned |

For full architecture notes, trade-off analysis, and the software decision guide, see [docs/homelab-setup-guide.md](docs/homelab-setup-guide.md).

---

## Continuing Setup on a New / Different Client Device

If you're picking this up from a different laptop, desktop, or fresh OS install:

### 1. Clone this repo

```bash
git clone https://github.com/fajar-sn/homelab-setup-guide.git
cd homelab-setup-guide
```

### 2. Install Tailscale

Download and install from **https://tailscale.com/download** for your OS, then sign in with the **same account** used when setting up the server.

```bash
# Linux
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Once connected, your device gets a `100.x.x.x` address and the subnet routes `192.168.5.0/24` (LAN) and `192.168.6.0/24` (server subnet) become reachable.

### 3. Set up SSH key on this device

#### Algorithm note

Use **ed25519** — it is the current industry best practice. It produces smaller keys, is faster, and is more resistant to side-channel attacks than RSA. RSA-4096 is still acceptable on legacy systems that do not support ed25519, but there is no reason to prefer it on modern hardware.

| Algorithm | Recommendation | Notes |
|---|---|---|
| `ed25519` | ✅ Use this | Current standard, fast, compact |
| `rsa -b 4096` | ⚠️ Legacy fallback | Only if the remote host is very old |
| `ecdsa` | ✅ Acceptable | Rarely needed; ed25519 is preferred |
| `dsa` / `rsa -b 1024` | ❌ Do not use | Cryptographically broken |

#### Option A — Generate a new key on this device

```bash
ssh-keygen -t ed25519 -C "your-device-name"
```

Get your new public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the entire output line. Then append it to `authorized_keys` on each host (this adds the key without removing existing ones):

```bash
# Proxmox host
ssh-copy-id root@192.168.6.10

# CT100 — Network Services
ssh-copy-id root@192.168.6.100

# CT101 — Core Services
ssh-copy-id root@192.168.6.101
```

> `ssh-copy-id` appends your public key to `~/.ssh/authorized_keys` on the remote host — it does not overwrite existing keys. All previously authorized devices remain working.
>
> If password authentication has already been disabled on the server (hardened setup), you will need to append the key manually from a device that already has access — see [Step 5.2.5 in Phase 5](docs/phase-5-network-services.md#525-add-keys-for-additional-devices).

#### Option B — Reuse your existing key from another device

Copy `~/.ssh/id_ed25519` (private) and `~/.ssh/id_ed25519.pub` (public) from your old device via a password manager or encrypted transfer (e.g., Vaultwarden → secure note). No server changes needed — the public key is already in `authorized_keys`.

### 4. Verify LAN / Tailscale connectivity

```bash
# Proxmox web UI
open https://192.168.6.10:8006   # or navigate manually

# Ping containers
ping 192.168.6.100
ping 192.168.6.101
```

### 5. Access service dashboards

| Service | URL |
|---|---|
| Proxmox VE | https://192.168.6.10:8006 |
| Traefik dashboard | http://192.168.6.100:8080 |
| AdGuard Home | http://192.168.6.100:3000 |
| Portainer | http://portainer.yourdomain.com or http://192.168.6.101:9000 |
| Vaultwarden | https://vault.yourdomain.com |
| Immich | https://immich.yourdomain.com |
| Stirling-PDF | https://pdf.yourdomain.com |
| Uptime Kuma | https://status.yourdomain.com |
| Syncthing | http://192.168.6.101:8384 (LAN only) |
| Memos | https://memos.yourdomain.com |

> Replace `yourdomain.com` with your actual domain. All URLs require either being on your home LAN or Tailscale connected.

---

## After Restarting the Server

All LXC containers and Docker services are configured to start automatically. After a hard reboot or power cut, verify services have come back up cleanly.

### 1. Confirm Proxmox has booted

```bash
ssh root@192.168.6.10
```

Check that both containers are running:

```bash
pct list
```

Expected output:

```
VMID  Status   Name
100   running  network-svc
101   running  core-svc
```

If a container shows `stopped`, start it:

```bash
pct start 100
pct start 101
```

### 2. Verify Docker is running in CT101

```bash
ssh root@192.168.6.101
docker ps
```

All containers (`portainer`, `vaultwarden`, `immich_server`, `immich_machine_learning`, `immich_postgres`, `immich_redis`, `stirling-pdf`, `uptime-kuma`, `syncthing`, `memos`) should show `Up`. If Docker itself failed to start:

```bash
systemctl start docker
docker ps
```

### 3. Verify Tailscale is active on OPNsense

Tailscale runs on OPNsense (the `os-tailscale` plugin), not on the Proxmox host — see [Phase 2 Step 2.7](docs/phase-2-opnsense-installation.md#step-27-remote-access-via-tailscale-opnsense-subnet-router--optional-do-this-now-to-manage-the-rest-of-this-guide-from-anywhere).

OPNsense web GUI → **VPN → Tailscale → Status → General** → `BackendState` should read `Running`.

If it shows `NeedsLogin` or `Stopped`:
1. **VPN → Tailscale → Settings** → confirm **Enabled** is still checked → **Apply**
2. If `BackendState` still isn't `Running`, re-authenticate — see [Phase 2 Step 2.7.2](docs/phase-2-opnsense-installation.md#272-authenticate)

Then re-check that the subnet route is still advertised: **VPN → Tailscale → Settings → Advertised Routes** should list `192.168.5.0/24` and `192.168.6.0/24`. If one is missing, re-add it and re-approve it in **https://login.tailscale.com/admin/machines** (find the OPNsense node → route settings).

### 4. Verify DNS is resolving

From any LAN device (or via Tailscale):

```bash
nslookup vault.yourdomain.com 192.168.5.1
```

Expected: resolves to `192.168.6.100` (Traefik).

If DNS is broken, check OPNsense → **Services → DNS Resolver → Host Overrides** and verify the `*.yourdomain.com` entries are intact.

### 5. Quick service health check

Open **http://status.yourdomain.com** (Uptime Kuma) — all monitored services should show green within ~2 minutes of the server booting. This is the fastest single-screen confirmation that everything is healthy.

### Post-restart checklist

- [ ] `pct list` — both CT100 and CT101 show `running`
- [ ] `docker ps` on CT101 — all containers `Up`
- [ ] OPNsense **VPN → Tailscale → Status → General** — `BackendState: Running`
- [ ] Subnet routes `192.168.5.0/24` and `192.168.6.0/24` approved in Tailscale admin (against the OPNsense node)
- [ ] Uptime Kuma dashboard — all services green
- [ ] `vault.yourdomain.com` loads in browser (Vaultwarden — most critical)

---

## Key IPs & Ports Reference

| Host | Address | Access |
|---|---|---|
| OPNsense router | 192.168.5.1 (LAN) / 192.168.6.1 (server subnet, OPT1) | LAN only |
| Proxmox VE | 192.168.6.10:8006 | LAN / Tailscale |
| CT100 — Network Services | 192.168.6.100 | LAN / Tailscale |
| CT101 — Core Services | 192.168.6.101 | LAN / Tailscale |

| Service | Direct Address | Proxy URL |
|---|---|---|
| Traefik dashboard | 192.168.6.100:8080 | — (LAN only) |
| AdGuard Home admin | 192.168.6.100:3000 | — (LAN only) |
| Portainer | 192.168.6.101:9000 | portainer.yourdomain.com |
| Vaultwarden | 192.168.6.101:8080 | vault.yourdomain.com |
| Immich | 192.168.6.101:2283 | immich.yourdomain.com |
| Stirling-PDF | 192.168.6.101:8081 | pdf.yourdomain.com |
| Uptime Kuma | 192.168.6.101:3001 | status.yourdomain.com |
| Syncthing | 192.168.6.101:8384 | — (LAN only) |
| Memos | 192.168.6.101:5230 | memos.yourdomain.com |

---

## Secrets & Environment Files

All secrets are stored in `.env` files on the server, never in committed files. Each `.env` has a corresponding `.env.example` that is safe to commit and documents the required variables.

| File (on server) | Example template | Phase | Variables |
|---|---|---|---|
| `/opt/traefik/.env` | `/opt/traefik/.env.example` | Phase 5 | `CLOUDFLARE_API_TOKEN` |
| `/opt/vaultwarden/.env` | `/opt/vaultwarden/.env.example` | Phase 6 | `ADMIN_TOKEN` (argon2id hash) |
| `/opt/immich/.env` | `/opt/immich/.env.example` | Phase 6 | `IMMICH_VERSION`, `DB_PASSWORD`, `UPLOAD_LOCATION`, `DB_DATA_LOCATION` (plus `TZ`, `DB_USERNAME`, `DB_DATABASE_NAME`) |
| `/etc/restic-b2.env` | `/opt/vaultwarden/restic-b2.env.example` | Phase 6 | `B2_ACCOUNT_ID`, `B2_ACCOUNT_KEY`, `RESTIC_PASSWORD` — keep an off-box copy (paper + a password manager that is not self-hosted), see Phase 6 Step 6.4.5 |

**Rules that apply to all `.env` files:**
- `chmod 600` — readable only by root
- Listed in `.gitignore` — never committed
- Actual values stored in Vaultwarden as secure notes (once Vaultwarden is up)

**To set up on a new machine from scratch:**
```bash
cp /opt/traefik/.env.example /opt/traefik/.env
# Fill in real values, then:
chmod 600 /opt/traefik/.env
```

---

## Important Notes

- **Backups are non-negotiable.** Vaultwarden data lives on a single NVMe with no redundancy. Backblaze B2 daily backup must be running at all times. Verify it in Portainer after any restart.
- **No redundancy until the ZFS pool exists.** The two SAS drives and the HBA are installed, but until the mirror is created (after pre-flight checks and burn-in) a NVMe failure means total data loss. Runbook: [design doc §14](docs/homelab-setup-guide.md#14-hdd-migration-plan).
- **Prometheus retention** is capped at 30 days to prevent the NVMe from filling up. Do not raise this limit until the ZFS pool exists.
- **Tailscale key expiry** must be disabled for the OPNsense subnet router node (Tailscale runs on OPNsense, not Proxmox — see Phase 2 Step 2.7). If the key expires, remote access drops. Check Tailscale admin → machine settings → disable key expiry.

---

## Planned Additions

For the full roadmap checklist, see [docs/homelab-setup-guide.md § Full Roadmap](docs/homelab-setup-guide.md#13-full-roadmap).

### HDD Migration Plan

The two used SAS drives and the HBA are installed (see [Phase 1 Step 1.5](docs/phase-1-hardware-selection.md#step-15-your-actual-build)). The pool is **one ZFS 2-way mirror created on the Proxmox host** — no TrueNAS VM, no HBA passthrough, no encryption (a drive-retirement wipe procedure replaces it). Full runbook: [docs/homelab-setup-guide.md § HDD Migration Plan](docs/homelab-setup-guide.md#14-hdd-migration-plan).

**What is blocked until the pool exists:**
- Full Immich photo library import (new photos only for now)
- Prometheus retention beyond 30 days
- Samba/NFS shares served from the host

**Status:**

| Step | Status |
|---|---|
| Drives and HBA installed | ✅ done |
| Pre-flight (read-only) and burn-in | ⏳ not run yet |
| Pool `tank` (2-way mirror) | ⏳ after the gates above |
| NFS/Samba, alerts, scrub, data migration | ⏳ after the pool exists |

**Hardware:** already bought (HBA, breakout cable, 2 drives). RAM stays at 16 GB; consider 32 GB only if the Home Assistant OS VM runs alongside heavier services. The offsite backup (restic → Backblaze B2) stays mandatory — a mirror protects against one failed drive, not against deletion or fire.

---

### Centralized Docker Management (Portainer CE + Agents)

Full plan: [docs/plans/2026-04-26-13-22-plan-centralized-docker-management.md](docs/plans/2026-04-26-13-22-plan-centralized-docker-management.md)

**Goal:** One Portainer Server in CT101 manages Docker across all LXC containers via lightweight Portainer Agents — single UI for deploying, updating, and monitoring containers on CT100, CT101, and any future LXC.

**Current state:** Portainer CE in CT101 manages CT101's own containers only.

**To implement (deferred until Phase 8 creates CT102):**
1. Deploy `portainer/agent` container in CT100 on port `9001`
2. When CT102 (dev/CI-CD) exists: deploy agent there too
3. In Portainer UI → **Environments → Add environment → Agent** — register each container's IP + port `9001`

**Why deferred:** CT102 doesn't exist yet. Setting up multi-container management before the full topology is stable adds unnecessary churn. Best done once after Phase 8.

---

## Sources & Acknowledgements

This guide uses the **FUTO Self-Managed Guide** as its primary reference for principles and practices:

- [Introduction to a Self Managed Life: a 13 hour & 28 minute presentation by FUTO software](https://wiki.futo.org/index.php/Introduction_to_a_Self_Managed_Life:_a_13_hour_%26_28_minute_presentation_by_FUTO_software) — content licensed under Creative Commons Attribution (per the wiki's page footer).

**How it is used:** FUTO is the baseline for *what* a self-managed setup should do (own your router, single-port VPN access, DNS-level ad blocking, encrypted redundant storage with separate backups, drive-failure alerting, and so on). This guide adapts those practices to a different stack — OPNsense instead of pfSense, Proxmox + LXC instead of Ubuntu Server + libvirt VMs, Tailscale instead of OpenVPN — because of the hardware and the IndiHome CGNAT constraint.

Where this guide deliberately differs from FUTO, the difference is recorded in [Deviations from FUTO](#deviations-from-futo) rather than left implicit.

The full audit of this guide against FUTO, the primary-source fact-check of the claims made along the way, and the open decision register are in [`docs/plans/2026-10-11-12-42-plan-futo-audit-and-fact-check.md`](docs/plans/2026-10-11-12-42-plan-futo-audit-and-fact-check.md).

### Deviations from FUTO

Each row: the topic, what FUTO does, what this guide does instead, and why. The FUTO column comes from the FUTO page (read 2026-10-19) or, where marked *audit*, from the verdicts recorded in the [audit](docs/plans/2026-10-11-12-42-plan-futo-audit-and-fact-check.md). Items the owner has not decided yet are not listed. ZFS on the host with Samba on the host *aligns* with FUTO and has no row.

| Topic | FUTO | This guide | Why |
|---|---|---|---|
| Host OS | Ubuntu Server with KVM virtual machines (the page has no Proxmox) | Proxmox VE (D-14) | One web UI for guests, snapshots and scheduled `vzdump` backup jobs; the RAM difference against a plain Debian host is under 1.5 GiB at most (audit §8). Ubuntu + KVM is a fully capable alternative. |
| Docker placement | Docker inside Ubuntu Server virtual machines, one VM per workload | Docker inside an unprivileged LXC (CT101, and CT100 for Traefik) with `keyctl` and `nesting` (D-10) | Lower RAM overhead; Proxmox supports unprivileged containers with nesting. Proxmox's own docs say a VM is the recommended choice for maximum isolation — it remains the alternative. |
| Encryption at rest | Encrypted ZFS pool (`aes-256-gcm`, passphrase) and a LUKS-encrypted OS drive (*audit* B1/B2) | None, plus a drive-retirement wipe procedure (D-03) | The Proxmox wiki calls native ZFS encryption "experimental" and lists checksum errors with snapshots or ZVOLs. Offsite restic backups are encrypted. **Accepted cost:** a failed drive cannot be wiped before it leaves your hands. |
| Router and VPN | pfSense, with OpenVPN reached through an inbound port | OPNsense with Tailscale | IndiHome's CGNAT gives no inbound port; Tailscale only makes outbound connections. The practice is the same: your own router, one VPN door, no open ports. |
| Reverse proxy | nginx as a reverse proxy where a service needs one (its Frigate example) | Traefik, with routes in a file on CT100 | Product swap: one proxy for every service, with Let's Encrypt certificates through the Cloudflare DNS challenge. |
| Password manager | Says self-hosting a password manager "is a bad idea" and walks through the official Bitwarden server | Self-hosted Vaultwarden **and** a hosted password manager (D-02) | Vaultwarden is lighter and works with the Bitwarden clients. The hosted manager holds the restic password, the B2 key and the vault master password off the server, which removes the circular dependency FUTO warns about. |
| IoT firewall | Default deny with an allow-list (*audit* A21/A22) | Allow DNS/NTP and the Home Assistant ports, block every private range, allow the internet (D-05) | Simpler to run. **Accepted cost:** a compromised IoT device can still send data out to the internet. |
| Server network firewall | Trusted/untrusted networks, default deny with an allow-list (*audit* D-29) | Rule "allow OPT1 net → any" on the server network (Q-G), so the servers can reach the mesh LAN | Fewer rules to maintain. **Accepted cost:** a compromised server can reach LAN clients; restricting OPT1 → LAN is the next step. |
| Immich photo model | Syncthing (send-only) into a read-only Immich external library — not the Immich app (*audit* C8) | The Immich mobile app uploads photos; Syncthing carries other files (D-09) | One moving part instead of Syncthing on every phone plus a library mount; albums and edits on external-library photos live only in Immich anyway; the database and files must be backed up together either way. |


---

## Changelog

| Date | Change |
|---|---|
| 2026-05-01 | Initial README with comprehensive homelab setup guide overview added. |
| 2026-05-02 | Updated setup phases with detailed descriptions; added planned additions section; refined SSH key setup instructions. |
| 2026-05-04 | Replaced Nginx Proxy Manager references with Traefik; enhanced service descriptions; added environment file guidelines. |
| 2026-09-29 | Migrated router references from pfSense to OPNsense (IPs updated to `192.168.5.x`); renumbered the phase table to insert the new Phase 0 (OPNsense Installation) and shift later phases accordingly. |
| 2026-10-11 | Added a Sources & Acknowledgements section crediting the FUTO Self-Managed Guide as the primary reference, with a placeholder Deviations from FUTO table. |
| 2026-10-11 | Linked the FUTO audit, fact-check and decision-register plan from the Sources & Acknowledgements section. |
| 2026-10-19 | Renumbered the phase table (+2) and updated all phase/step cross-references to make room for the new Phase 1 (Hardware Selection); planned phases are now 8–12. |
| 2026-10-19 | Fixed broken links to the design doc's Full Roadmap (§13) and HDD Migration Plan (§14) sections, and the SSH-key cross-reference (now Phase 5 Step 5.2.5). |
| 2026-10-19 | Phase 1 (Hardware Selection) written from decided choices; its status is now Draft (some facts TBD). |
| 2026-10-19 | Storage plan moved to host-side ZFS: replaced the TrueNAS Scale VM row, the Stage A/B table, the 32 GB RAM requirement and the WD Red/SATA-card hardware list with the installed hardware and a status table; linked the new §14 runbook. |
| 2026-10-19 | Updated the `vzdump` row (scheduled weekly job to the ZFS pool) and the restic `.env` row (off-box key copy). |
| 2026-10-19 | Immich now described as four containers with phone upload through the Immich app (no hardware acceleration claim); added the Immich `.env` row to the conventions table. |
| 2026-10-19 | Moved the Proxmox host and both containers to the OPT1 subnet (`192.168.6.10`, `.100`, `.101`); OPNsense's LAN address and the mesh stay on `192.168.5.x`; Tailscale routes now list both subnets. |
| 2026-10-19 | The Backblaze B2 row now says Object Lock is planned and untested with restic. |
| 2026-10-19 | Filled in the "Deviations from FUTO" table: host OS, Docker placement, encryption at rest, router and VPN, reverse proxy, password manager, IoT firewall and Immich photo model. |
| 2026-10-19 | Added the "Server network firewall" row to the Deviations table (owner kept "allow OPT1 net → any"). |
