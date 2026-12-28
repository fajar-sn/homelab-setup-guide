# Homelab Setup Guide

A step-by-step personal homelab build guide for an **HP EliteDesk 800 G4 SFF** running behind **IndiHome CGNAT**, using **Proxmox VE** as the hypervisor and **Tailscale** for zero-config remote access.

> 💬 **New to IT?** Every written phase opens with "The Story in Plain Words", an everyday analogy for what that phase builds, and every step opens with an "In plain words" line. For single terms, see the [Plain-Language Glossary](#plain-language-glossary).

**Created:** 2026-05-01 · **Last updated:** 2026-12-24 (see [Changelog](#changelog))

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
                        ├── Memos          — :5230  → memos.yourdomain.com
                        └── Obsidian (web) — :3000  → obsidian.yourdomain.com (LAN/Tailscale only)

    Planned (not built yet):
        ├── LXC CT102: Dev & CI/CD (192.168.6.102)   — Jenkins, SonarQube, GitHub Actions runner (Phase 9)
        ├── LXC CT103: Staging (192.168.6.103)       — your own apps' staging builds + cloudflared (public)
        ├── LXC CT104: AI Stack (192.168.6.104)      — Open WebUI, 9Router, Hermes Agent, Open Design
        ├── LXC CT105: Monitoring (192.168.6.105)    — Prometheus, Grafana (Phase 10)
        ├── LXC CT106: Media (192.168.6.106)         — Jellyfin, iGPU transcoding (after the 32 GB upgrade)
        ├── VM: Home Assistant OS                    — after the IoT VLAN
        └── Host: ZFS pool `tank` + Samba + restic   — client-device backups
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
Traefik reads its route file (/opt/traefik/config/vault.yml) → forwards to CT101 Docker service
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
| Network Services | CT100 | 192.168.6.100 | 1 GB | 20 GB | Traefik (Docker) |
| Core Services | CT101 | 192.168.6.101 | 8 GB (4 GB until the RAM upgrade) | 50 GB with HDDs / 130 GB without | Docker workloads (all user-facing services); disk depends on where the Immich library lives ([Phase 6 Step 6.5.0](docs/phase-6-core-services/05-immich.md#650-choose-your-storage-path-hdd-or-no-hdd)) |
| Dev & CI/CD *(planned)* | CT102 | 192.168.6.102 | TBD | TBD | Jenkins, SonarQube, GitHub Actions runner (Phase 9) |
| Staging *(planned)* | CT103 | 192.168.6.103 | TBD | TBD | Staging builds of your own apps; the only container with a public URL (Cloudflare Tunnel) |
| AI Stack *(planned)* | CT104 | 192.168.6.104 | TBD | TBD | Open WebUI, 9Router, Hermes Agent, Open Design |
| Monitoring *(planned)* | CT105 | 192.168.6.105 | TBD | TBD | Prometheus, Grafana (Phase 10) |
| Media *(planned)* | CT106 | 192.168.6.106 | 4 GB | TBD | Jellyfin; iGPU (UHD 630) passed through for transcoding; videos on `tank/media` |

Planned sizes are TBD: measure RAM use after each one is deployed. The host has 16 GB now; a **32 GB upgrade is planned** (owner decision 2026-12-20) so CT101 can get Immich's recommended 8 GB and the Jellyfin LXC fits — the budget is in the [design doc §3](docs/homelab-setup-guide.md#ram-situation-no-nas-vm). Until it is fitted, CT101 runs at 4 GB and Jellyfin waits.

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
| DNS + ad blocking | **Unbound + Blocklist** (on OPNsense) | The network's only DNS server: ad-blocking, malware filter, internal names |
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
| Notes (knowledge base) | **Obsidian** + Syncthing | Markdown vault synced to every device; the LinuxServer image adds a browser copy on the server (Phase 6 Step 6.10) |

### Backup & Storage

| Tool | Role |
|---|---|
| **restic** | Encrypted, deduplicated backup snapshots |
| **Backblaze B2** | Offsite object storage (Object Lock planned — untested with restic) |
| **sanoid** | Automatic ZFS snapshots with keep rules on the pool (Phase 7 Step 7.2) |
| **Samba** (on the host) | Per-person shares for Time Machine and File History, a read-only view of the synced files, and the archive (Phase 7 Step 7.3) |
| `vzdump` (Proxmox) | Scheduled weekly job (Sunday 01:00) for CT100 and CT101 to the ZFS pool (`tank-backups`), 8 weeks kept — set up in Phase 6 Step 6.13 once the pool exists; until then only manual dumps to the NVMe |

### Planned (future phases)

| Technology | Phase | Purpose |
|---|---|---|
| Jenkins | Phase 9 | Legacy CI/CD — Groovy DSL, enterprise patterns |
| GitHub Actions (self-hosted runner) | Phase 9 | Modern CI/CD — zero RAM idle |
| SonarQube | Phase 9 | Static code analysis |
| Terraform | Phase 9 | IaC for cloud staging environments |
| Ansible | Phase 9 | Configuration management |
| Prometheus + Grafana | Phase 10 | Metrics, dashboards, Telegram alerts (30-day retention) |
| ZFS pool on the Proxmox host | After pre-flight checks and burn-in | 2 used SAS drives behind an HBA; Samba/NFS served from the host; no storage VM |
| Home Assistant (HaOS VM) | After the IoT VLAN is set up | Home automation — 2–4 GB from the free part of the 32 GB budget |
| RAM upgrade to 32 GB | Before CT101 goes to 8 GB and before Jellyfin | Check what is fitted first (`dmidecode -t memory`); the model takes up to 64 GB in 4 slots |
| Jellyfin (CT106) | After the RAM upgrade and the ZFS pool | Local streaming of your own videos. Chosen over Plex because Plex's hardware transcoding needs Plex Pass; Jellyfin documents iGPU passthrough to a Proxmox LXC. The UHD 630 handles H.264 and HEVC, not AV1. Remote viewing through Tailscale |
| Staging LXC (CT103) + Cloudflare Tunnel | With Phase 9 | Staging builds of your own apps, before they are deployed to the cloud for production (Phase 12). `cloudflared` runs inside CT103 and points only at the staging apps |
| Open WebUI | AI stack (CT104) | Everyday chat interface |
| 9Router | AI stack (CT104) | Model gateway; models are hosted (DeepInfra), no local LLMs |
| Hermes Agent | AI stack (CT104) | Agent behind the chat UI; drives Open Design. Whether it gets OPNsense API access is still open (see the plans below) |
| Open Design | AI stack (CT104) | Self-hosted design tool; must share a container with Hermes CLI |
| Portainer Agent | After CT102 exists | One per LXC, so the Portainer in CT101 manages all containers |

---

## Setup Phases

| Phase | Description | Guide | Status |
|---|---|---|---|
| **Phase 1** | Hardware Selection — how to choose the router box, server and storage (general criteria), plus the actual build and why it was chosen | [phase-1-hardware-selection/](docs/phase-1-hardware-selection/README.md) | 🚧 Draft (some facts TBD) |
| **Phase 2** | OPNsense Installation — router/firewall setup, the first install step once the hardware is on hand; Tailscale remote access (required: subnet router + the app on your own devices) + optional family invites + ad-blocking extended to Tailscale clients; domain DNS → Cloudflare; optional Let's Encrypt certificate for the web UI | [phase-2-opnsense-installation/](docs/phase-2-opnsense-installation/README.md) | ✅ Written |
| **Phase 3** | Preparation — BIOS VT-x, download ISO, flash USB, hardware checks | [phase-3-preparation/](docs/phase-3-preparation/README.md) | ✅ Written |
| **Phase 4** | Proxmox Installation — install, network bridge, updates, storage, optional Let's Encrypt certificate for the web UI | [phase-4-proxmox-installation/](docs/phase-4-proxmox-installation/README.md) | ✅ Written |
| **Phase 5** | Network Services — LXC containers (Debian 13), OPNsense split-DNS, Traefik (Docker) | [phase-5-network-services/](docs/phase-5-network-services/README.md) | ✅ Written |
| **Phase 6** | Core Services — Docker, Portainer, Vaultwarden, Immich, Stirling-PDF, Uptime Kuma, Syncthing, Memos, Obsidian (web UI) | [phase-6-core-services/](docs/phase-6-core-services/README.md) | ✅ Written |
| **Phase 7** | Storage & Device Backup — sanoid snapshots, per-person Samba shares, Time Machine (Mac), File History (Windows), Syncthing with server-side versioning (Linux laptop, Android), file access over Tailscale, optional FileBrowser Quantum, host-side restic → B2 | [phase-7-storage-device-backup/](docs/phase-7-storage-device-backup/README.md) | 🚧 Draft (not yet run end-to-end) |
| **Phase 8** | Remote Access — testing your services and family access from outside the home, and the access rules (ACLs) (subnet router, the app on your devices, family invites, and DNS/ad-blocking over Tailscale all set up in Phase 2) | [phase-8-remote-access/](docs/phase-8-remote-access/README.md) | ✅ Written |
| **Phase 9** | Dev & CI/CD — Jenkins, SonarQube, GitHub webhooks, Terraform, Ansible (CT102); staging LXC for your own apps with a public Cloudflare Tunnel (CT103) | *(not yet written)* | 🔲 Planned |
| **Phase 10** | Monitoring — Prometheus, Grafana, node_exporter, cAdvisor, Telegram alerts | *(not yet written)* | 🔲 Planned |
| **Phase 11** | Hardening — 2FA everywhere, SSH key-only, DNSSEC, B2 restore drill | *(not yet written)* | 🔲 Planned |
| **Phase 12** | Cloud Staging — Terraform AWS/GCP, Ansible deploy.yml, Jenkins pipeline gate; the cloud is where your own apps go to production after staging on CT103 | *(not yet written)* | 🔲 Planned |
| **Phase 13** | VPS Migration — Hetzner VPS, WireGuard + Caddy, replace Tailscale | *(not yet written)* | 🔲 Planned |

For full architecture notes, trade-off analysis, and the software decision guide, see [docs/homelab-setup-guide.md](docs/homelab-setup-guide.md).

---

## Plain-Language Glossary

The words this guide uses most, explained without IT background. "Like…" is a comparison, not an exact match.

| Term | What it means | Like… | First met in |
|---|---|---|---|
| **ACL** (access control list) | Rules that say which device or person may reach which service | A house rulebook: who may enter which room | Phase 8 |
| **Backblaze B2** | A company that stores files for you in its data centres, for a small monthly fee | A safe-deposit box at a bank in another city | Phase 6 |
| **Backup (offsite)** | A copy of your data kept in a different place, so one fire or theft cannot destroy both | Keeping copies of important papers at a relative's house | Phase 6 |
| **BIOS** | The settings a computer reads when it starts, before anything else runs | The fuse box of a house | Phase 3 |
| **Bridge (network)** | A software connection that links the containers to the real network cable | The corridor that connects every flat to the front door | Phase 4 |
| **Certificate (HTTPS)** | A digital ID that proves a website is really yours; browsers show a padlock when it is valid | An official ID badge | Phase 2 |
| **CGNAT** | Your internet provider shares one public address among many customers, so nobody outside can contact your home directly | A whole neighbourhood sharing one street address | Phase 2 |
| **Checksum** | A short "fingerprint" of a file; if it matches the official one, the file is unchanged | The unbroken seal on a box | Phase 2 |
| **Cloudflare** | The company that keeps the public records for your domain name in this guide | The office that keeps your entry in the city phone book | Phase 2 |
| **Container (LXC)** | A walled-off section of the server with its own address, sharing the server's core | A flat in an apartment building | Phase 5 |
| **DHCP** | The router hands each device an address automatically when it joins the network | A guard handing each arriving car a parking number | Phase 2 |
| **DNS** | Turns names (like `vault.yourdomain.com`) into the number addresses computers use | A phone book or residents' directory | Phase 2 |
| **DNS blocklist** | A list of advertising and tracking names that the router refuses to look up, which blocks ads on every device | A list of known junk-mail senders the guard turns away | Phase 2 |
| **Docker** | A way to run an app in its own sealed package that holds everything it needs | A sealed lunch box | Phase 6 |
| **Domain name** | Your own name on the internet, like `yourdomain.com` | Your family name on the letterbox | Phase 2 |
| **Encryption** | Scrambling data so only someone with the key can read it | A letter in a locked box | Phase 2 |
| **Firewall** | Rules that decide which network traffic may pass and which is blocked | A guard at the gate checking every visitor | Phase 2 |
| **HBA** | A plain card that connects many drives to the server without changing how they are seen | A delivery helper who hands over boxes unopened | Phase 1 |
| **IP address** | The number address of a device on a network, like `192.168.6.10` | A house number | Phase 2 |
| **ISO** | One file that contains a whole installer | A boxed installation kit | Phase 2 |
| **LAN / WAN** | LAN is your home network; WAN is the side facing the internet | The inside door and the street door | Phase 2 |
| **Mirror** | Two drives that always hold the same data, so one can fail without loss | Two identical shelves with the same stock | Phase 1 |
| **OPNsense** | The software that runs on the router box: firewall, address handout, directory and ad-blocking | The security post at the gate of a housing complex | Phase 2 |
| **OPT1** | An extra, separate network on the router, used here for the server | A fenced-off workshop area inside the complex | Phase 2 |
| **Port (network)** | A numbered "door" on a device; each service listens on its own number, such as `443` for websites | Room numbers inside one building | Phase 4 |
| **Proxmox VE** | Software that splits one physical server into many separate containers and virtual machines | A building manager who divides a building into flats | Phase 4 |
| **RAM** | The computer's short-term working memory; more RAM lets more things run at once | Counter space in a kitchen | Phase 1 |
| **restic** | The program that makes the encrypted, space-saving backups in this guide | A careful packer who only re-packs what changed | Phase 6 |
| **Reverse proxy (Traefik)** | One front door that receives all web visits and passes each to the right app | A receptionist in the lobby | Phase 5 |
| **Split DNS** | Your home directory gives inside answers for your own names, different from what the internet sees | An internal staff phone list that outsiders never see | Phase 5 |
| **SSH / SSH key** | A way to type commands on another computer over the network; a key pair replaces the password | A personal key that fits a padlock you have fitted on the door | Phase 2 |
| **Subnet** | A group of addresses that belong to one network, like `192.168.5.x` | One street with its own range of house numbers | Phase 2 |
| **Subnet router** | A device that lets tunnel members reach a whole home network, not just itself | A guard who lets key-card holders into the whole complex | Phase 2 |
| **Tailscale** | A service that links your devices in a private, encrypted network that works from anywhere | A private, invite-only tunnel with a matchmaker | Phase 2 |
| **Virtual machine (VM)** | A complete pretend computer that runs inside the real one | A self-contained house built inside a warehouse | Phase 4 |
| **VT-x** | A processor feature that lets one computer run several virtual ones efficiently | The switch that allows one kitchen to become several | Phase 3 |
| **ZFS** | A system for storing files that checks every file for damage and works well with mirrors | A head chef who inspects every box in the storeroom | Phase 1 |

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
> If password authentication has already been disabled on the server (hardened setup), you will need to append the key manually from a device that already has access — see [Step 5.2.5 in Phase 5](docs/phase-5-network-services/02-add-ssh-key-proxmox.md#525-add-keys-for-additional-devices).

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
| Portainer | http://portainer.yourdomain.com or http://192.168.6.101:9000 |
| Vaultwarden | https://vault.yourdomain.com |
| Immich | https://immich.yourdomain.com |
| Stirling-PDF | https://pdf.yourdomain.com |
| Uptime Kuma | https://status.yourdomain.com |
| Syncthing | http://192.168.6.101:8384 (LAN only) |
| Memos | https://memos.yourdomain.com |
| Obsidian (web UI) | https://obsidian.yourdomain.com (login required) |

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

All containers (`portainer`, `vaultwarden`, `immich_server`, `immich_machine_learning`, `immich_postgres`, `immich_redis`, `stirling-pdf`, `uptime-kuma`, `syncthing`, `memos`, `obsidian`) should show `Up`. `obsidian` may be stopped on purpose to save RAM (Phase 6 Step 6.10). If Docker itself failed to start:

```bash
systemctl start docker
docker ps
```

### 3. Verify Tailscale is active on OPNsense

Tailscale runs on OPNsense (the `os-tailscale` plugin), not on the Proxmox host — see [Phase 2 Step 2.7](docs/phase-2-opnsense-installation/07-remote-access-tailscale.md#step-27-remote-access-via-tailscale-opnsense-subnet-router).

OPNsense web GUI → **VPN → Tailscale → Status → General** → `BackendState` should read `Running`.

If it shows `NeedsLogin` or `Stopped`:
1. **VPN → Tailscale → Settings** → confirm **Enabled** is still checked → **Apply**
2. If `BackendState` still isn't `Running`, re-authenticate — see [Phase 2 Step 2.7.2](docs/phase-2-opnsense-installation/07-remote-access-tailscale.md#272-authenticate)

Then re-check that the subnet route is still advertised: **VPN → Tailscale → Settings → Advertised Routes** should list `192.168.5.0/24` and `192.168.6.0/24`. If one is missing, re-add it and re-approve it in **https://login.tailscale.com/admin/machines** (find the OPNsense node → route settings).

### 4. Verify DNS is resolving

From any LAN device (or via Tailscale):

```bash
nslookup vault.yourdomain.com 192.168.5.1
```

Expected: resolves to `192.168.6.100` (Traefik).

If DNS is broken, check OPNsense → **Services → Unbound DNS → Overrides** and verify the `*.yourdomain.com` entries are intact.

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
| Portainer | 192.168.6.101:9000 | portainer.yourdomain.com |
| Vaultwarden | 192.168.6.101:8080 | vault.yourdomain.com |
| Immich | 192.168.6.101:2283 | immich.yourdomain.com |
| Stirling-PDF | 192.168.6.101:8081 | pdf.yourdomain.com |
| Uptime Kuma | 192.168.6.101:3001 | status.yourdomain.com |
| Syncthing | 192.168.6.101:8384 | — (LAN only) |
| Memos | 192.168.6.101:5230 | memos.yourdomain.com |
| Obsidian (web UI) | 192.168.6.101:3000 (HTTP, for Traefik only) | obsidian.yourdomain.com |

---

## Secrets & Environment Files

All secrets are stored in `.env` files on the server, never in committed files. Each `.env` has a corresponding `.env.example` that is safe to commit and documents the required variables.

| File (on server) | Example template | Phase | Variables |
|---|---|---|---|
| `/opt/traefik/.env` | `/opt/traefik/.env.example` | Phase 5 | `CLOUDFLARE_API_TOKEN` |
| `/opt/vaultwarden/.env` | `/opt/vaultwarden/.env.example` | Phase 6 | `ADMIN_TOKEN` (argon2id hash) |
| `/opt/immich/.env` | `/opt/immich/.env.example` | Phase 6 | `IMMICH_VERSION`, `DB_PASSWORD`, `UPLOAD_LOCATION`, `DB_DATA_LOCATION` (plus `TZ`, `DB_USERNAME`, `DB_DATABASE_NAME`) |
| `/opt/obsidian/.env` | `/opt/obsidian/.env.example` | Phase 6 | `CUSTOM_USER`, `PASSWORD` (login for the Obsidian web UI) |
| `/etc/restic-b2.env` | `/opt/vaultwarden/restic-b2.env.example` | Phase 6 | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` (both hold the Backblaze key), `AWS_DEFAULT_REGION`, `RESTIC_REPO_BASE`, `RESTIC_PASSWORD` — keep an off-box copy (paper + a password manager that is not self-hosted), see Phase 6 Step 6.4.5 |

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

The two used SAS drives and the HBA are installed (see [Phase 1 Step 1.5](docs/phase-1-hardware-selection/05-actual-build.md#step-15-your-actual-build)). The pool is **one ZFS 2-way mirror created on the Proxmox host** — no TrueNAS VM, no HBA passthrough, no encryption (a drive-retirement wipe procedure replaces it). Full runbook: [docs/homelab-setup-guide.md § HDD Migration Plan](docs/homelab-setup-guide.md#14-hdd-migration-plan).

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

**Hardware:** already bought (HBA, breakout cable, 2 drives). RAM: a 32 GB upgrade is planned (2026-12-20). The offsite backup (restic → Backblaze B2) stays mandatory — a mirror protects against one failed drive, not against deletion or fire.

---

### Centralized Docker Management (Portainer CE + Agents)

Full plan: [docs/plans/2026-04-26-13-22-plan-centralized-docker-management.md](docs/plans/2026-04-26-13-22-plan-centralized-docker-management.md)

**Goal:** One Portainer Server in CT101 manages Docker across all LXC containers via lightweight Portainer Agents — single UI for deploying, updating, and monitoring containers on CT100, CT101, and any future LXC.

**Current state:** Portainer CE in CT101 manages CT101's own containers only.

**To implement (deferred until Phase 9 creates CT102):**
1. Deploy `portainer/agent` container in CT100 on port `9001`
2. When CT102 (Dev & CI/CD), CT103 (Staging), CT104 (AI Stack) and CT105 (Monitoring) exist: deploy an agent in each
3. In Portainer UI → **Environments → Add environment → Agent** — register each container's IP + port `9001`

**Why deferred:** CT102 doesn't exist yet. Setting up multi-container management before the full topology is stable adds unnecessary churn. Best done once after Phase 9.

---

### Staging LXC (CT103)

**Goal:** a place to run staging builds of your own apps on the homelab, before they are deployed to the cloud for production (Phase 12). The apps are not chosen yet.

**Flow:** code → GitHub → Jenkins / GitHub Actions in CT102 → deploy to CT103 (staging, public test URL) → deploy to the cloud (production).

**Why its own LXC:**
- It is the only part of the lab reachable from the internet. Keeping it apart from CT101 (Vaultwarden, Immich) and CT102 (Jenkins with deploy keys) means a hole in a test build stays inside a container you can wipe.
- Snapshot it, wipe it and rebuild it without touching services the family uses.
- A Proxmox RAM/CPU limit stops a runaway test build from starving the rest of the host.

**Public access:** `cloudflared` runs **inside CT103** and points only at the staging apps. It does not go through Traefik on CT100, so no public traffic reaches the proxy that serves Vaultwarden and Immich. This differs from FUTO (see [Deviations from FUTO](#deviations-from-futo)).

**To decide when it is built:** RAM/disk size, the staging domain names, and whether OPNsense blocks CT103 from reaching the rest of the server subnet (recommended, because "allow OPT1 net → any" currently lets it).

---

### AI Stack (CT104)

Plan: [§17 of the FUTO audit](docs/plans/2026-10-11-12-42-plan-futo-audit-and-fact-check.md#17-planned-ai-stack-open-webui-hermes-9router-open-design) · related: [Hermes OPNsense API plan](docs/plans/2026-09-29-20-00-plan-hermes-opnsense-api-access.md)

**Pieces:** Open WebUI (chat), 9Router (model gateway), Hermes Agent, Open Design. Models are hosted (DeepInfra); no local LLMs. Build order: Open WebUI + 9Router first, then Hermes, then Open Design. Hermes CLI and Open Design must share the container.

**Open:** whether Hermes gets OPNsense API access. The audit recommends not giving the OPNsense key to the general-purpose Hermes, because web content it reads could carry instructions that reach the firewall. LAN/Tailscale only — no public URL.

---

### Client-Device Backup (Samba + restic on the host)

**Now written as [Phase 7 — Storage & Device Backup](docs/phase-7-storage-device-backup/README.md)** (draft, not yet run end-to-end). Decisions and the options that were rejected: [docs/plans/2026-11-02-19-08-plan-client-device-backup.md](docs/plans/2026-11-02-19-08-plan-client-device-backup.md) §9. Still blocked on the ZFS pool existing.

---

## Sources & Acknowledgements

This guide uses the **FUTO Self-Managed Guide** as its primary reference for principles and practices:

- [Introduction to a Self Managed Life: a 13 hour & 28 minute presentation by FUTO software](https://wiki.futo.org/index.php/Introduction_to_a_Self_Managed_Life:_a_13_hour_%26_28_minute_presentation_by_FUTO_software) — content licensed under Creative Commons Attribution (per the wiki's page footer).
- Local copy (revision 1555, saved 2026-12-22): [index of headings](docs/references/futo-guide/INDEX.md) · [full guide with images](docs/references/futo-guide/futo-guide.md)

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
| Automatic snapshots | Names snapshots as a reason to use ZFS but sets none up ("Snapshots That Actually Work (although I'm not getting into that here)") | sanoid takes and prunes snapshots on the pool by policy (Phase 7 Step 7.2; owner decision 2026-12-21) | An addition, not a conflict: mirrored drives do not protect against deletion, and synced deletions reach the server. Snapshots give an undo the devices cannot change. |
| Laptop and desktop backup | None (the Samba share is a file archive; phones use Syncthing) | Time Machine and File History to per-person Samba shares; the Linux laptop through Syncthing (Send Only) with server-side versioning (Phase 7; owner decision 2026-12-21) | An addition: FUTO's backup practice covers servers and phones only. Same host-side Samba and Syncthing tools as FUTO. |
| Web file access (optional) | None: files are opened in a file manager app over the VPN ("Accessing Your Samba Share from Any Device") | Same as FUTO by default; FileBrowser Quantum as an optional add-on, Tailscale-only, 2FA on (Phase 7 Step 7.8) | Only applies if installed: previews and a phone-friendly page. The original FileBrowser was archived on 2026-09-01. |
| Public exposure | Opens no ports for anything (*audit* A27) | Staging apps in CT103 get public URLs through a Cloudflare Tunnel; every other service stays Tailscale-only | Testers outside the tailnet need to reach staging builds. No inbound port is opened (the tunnel only connects outward), `cloudflared` runs only in CT103, and that container holds no family data. **Accepted cost:** a new public path through a third party (Cloudflare). |
| Notes | Nextcloud Notes in Docker, synced by Nextcloud's Android app ("Nextcloud Notes to replace Google Keep"; FUTO page read 2026-12-21, section headings only) | Memos for quick notes; Obsidian vault synced by Syncthing, with a browser copy on CT101 (Phase 6 Step 6.10; owner decision 2026-12-21) | Plain Markdown files with no server database, on the Syncthing already running; this guide estimates Nextcloud at ~1.2–1.5 GB RAM for notes alone (design doc §8, not measured). Same practice as FUTO: notes stay on your own hardware. **Accepted cost:** Obsidian is not open source, and the browser copy gives root inside its container to anyone who gets past its login, so it stays off the internet. |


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
| 2026-12-18 | Phase 4 row mentions the optional Let's Encrypt certificate for the Proxmox web UI (Step 4.9 is now written). |
| 2026-12-18 | The move to Cloudflare is now in Phase 2 (Step 2.8, was Phase 3 Step 3.1), with an optional OPNsense web UI certificate (Step 2.9); Phase 2 and 3 rows updated. OPNsense menu paths now say Services → Unbound DNS → Overrides instead of the old DNS Resolver → Host Overrides. |
| 2026-12-20 | Removed AdGuard Home (backup DNS) from the architecture diagram, tech stack, phase table and address tables: OPNsense is the only DNS server. The Phase 5 row also notes the Debian 13 containers. |
| 2026-12-20 | Added the planned guests and services: CT102 Dev & CI/CD, CT103 Staging (own apps, public via Cloudflare Tunnel), CT104 AI Stack, CT105 Monitoring, Samba and restic on the host, Portainer Agents; Planned Additions sections for staging, the AI stack and client-device backup; Phase 8 and 11 rows; a "Public exposure" row in the Deviations table. |
| 2026-12-20 | Container table: CT101's disk is 50 GB with hard drives or 130 GB without, linking to the new Phase 6 Step 6.5.0 storage-path choice. |
| 2026-12-20 | Planned a 32 GB RAM upgrade (replaces "stay at 16 GB"): CT101 goes to 8 GB after it (4 GB until then); added the planned Media LXC (CT106, Jellyfin with iGPU transcoding, videos on `tank/media`) to the diagram, container table and Planned Additions. |
| 2026-12-20 | Added a "New to IT?" note under the introduction and a Plain-Language Glossary after the phase table; Phases 1–7 now open with "The Story in Plain Words" and every step with an "In plain words" line. |
| 2026-12-21 | New **Phase 7 — Storage & Device Backup** (draft) inserted; Remote Access becomes **Phase 8** and the planned phases 8–12 become **9–13** (phase table, architecture diagram, container table, planned technologies and Planned Additions renumbered; past changelog rows keep their old numbers). Phase 2's Tailscale step is now required, so the Phase 2 row no longer calls it optional. sanoid and Samba moved from "Planned" into the Backup & Storage table; the Client-Device Backup section now links to Phase 7. Deviations from FUTO: rows for automatic snapshots, laptop/desktop backup and the optional web file access. |
| 2026-12-21 | Obsidian in the browser (new Phase 6 Step 6.10; Phase 6 steps after it renumbered to 6.11–6.14): added to the architecture diagram, tech stack, Phase 6 row, dashboard URLs, restart container list, service address table and `.env` files; the `vzdump` row now points to Phase 6 Step 6.13. Deviations from FUTO: new "Notes" row (FUTO uses Nextcloud Notes). |
| 2026-12-21 | Request-flow diagram: Traefik reads a per-service route file (`/opt/traefik/config/vault.yml`) instead of one `services.yml`. |
| 2026-12-21 | Phase docs are now folders: each `docs/phase-N-<slug>/` has a README (overview, checklist, troubleshooting, changelog) and one file per step; the phase table and all links point there. |
| 2026-12-22 | Sources: linked the new local copy of the FUTO guide (`docs/references/futo-guide/`). |
| 2026-12-24 | `/etc/restic-b2.env` row: new variable names, because restic now uses B2's S3-compatible API. |
