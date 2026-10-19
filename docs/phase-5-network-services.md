# Homelab Setup Guide — Phase 5
## Network Services

**Target:** Create LXC containers, deploy AdGuard Home DNS server, and Traefik reverse proxy
**Timeframe:** Day 2 (2–3 hours)
**Prerequisite:** [Phase 4 — Proxmox Installation](phase-4-proxmox-installation.md) complete, Proxmox at `https://192.168.6.10:8006`
**Outcome:** CT100 (`network-svc`, 192.168.6.100) running AdGuard Home + Traefik; CT101 (`core-svc`, 192.168.6.101) ready for Docker services
**Next:** [Phase 6 — Core Services](phase-6-core-services.md)
**Created:** 2026-05-01 · **Last updated:** 2026-10-19 (see [Changelog](#changelog))

---

## Table of Contents

1. [Phase 5 Overview](#phase-5-overview)
2. [SSH Key Setup](#step-51-generate-ssh-key-pair-local-machine)
3. [Add SSH Key to Proxmox](#step-52-add-ssh-key-to-proxmox)
4. [Download LXC Template](#step-53-download-lxc-template)
5. [Create Network Services Container (CT100)](#step-54-create-network-services-container-id-100)
6. [Create Core Services Container (CT101)](#step-55-create-core-services-container-id-101)
7. [Install AdGuard Home](#step-56-install-adguard-home-system-service)
8. [DNS Architecture](#step-57-dns-architecture--opnsense-primary-adguard-backup)
9. [Install Traefik](#step-58-install-traefik)
10. [Testing & Verification](#testing--verification-checklist)
11. [Troubleshooting](#troubleshooting)

---

## Phase 5 Overview

### What We're Building

```
┌──────────────────────────────────────────────────────────────────┐
│                        PROXMOX VE                                │
│                    (192.168.6.10:8006)                           │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ LXC CT100: Network Services (1GB RAM) [system service]  │    │
│  │ IP: 192.168.6.100                                       │    │
│  │ ┌──────────────────────────┐  ┌────────────────────────┐│    │
│  │ │ AdGuard Home             │  │ Traefik                ││    │
│  │ │ DNS port: 53             │  │ HTTP(S) reverse proxy  ││    │
│  │ │ Admin: port 3000         │  │ Port 80, 443, 8080     ││    │
│  │ └──────────────────────────┘  └────────────────────────┘│    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ LXC CT101: Core Services (4GB RAM) [Docker-based]       │    │
│  │ IP: 192.168.6.101                                       │    │
│  │ → Phase 6 services go here                              │    │
│  └─────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
```

### LXC Container Summary

| Container | ID | IP | RAM | Storage | Purpose |
|---|---|---|---|---|---|
| Network Services | CT100 | 192.168.6.100 | 1 GB | 20 GB | AdGuard Home + Traefik |
| Core Services | CT101 | 192.168.6.101 | 4 GB | 50 GB | Docker services (Phase 6) |

### DNS Architecture

```
Your devices (DHCP clients)
        │
        ▼ DNS queries
┌───────────────────────────┐
│  OPNsense (192.168.5.1 LAN │  ← PRIMARY DNS
│  / 192.168.6.1 OPT1)       │    DHCP serves that interface's own
│  Unbound + Blocklist      │    address as DNS to its clients
│  DNS Resolver             │    Handles: ad-blocking, DNSBL,
│  Host Overrides (.yourdomain.com) │  local split-DNS resolution
└───────────────────────────┘
        │
        ▼ upstream
    Cloudflare 1.1.1.1

┌───────────────────────────┐
│  AdGuard Home (CT100)     │  ← BACKUP only (per-device optional)
│  192.168.6.100 port 53    │    Do NOT set as DHCP DNS server
└───────────────────────────┘
```

---

## SSH Key Setup (Security)

> **Goal:** Generate SSH key pair for secure passwordless access to Proxmox and containers.
> **Why:** Passwords are weak. SSH keys are required for CI/CD automation in later phases.

### Step 5.1: Generate SSH Key Pair (Local Machine)

#### 5.1.1: Check if You Already Have Keys

Open terminal/PowerShell on your laptop:

**Linux/Mac:**
```bash
ls -la ~/.ssh/
```

**Windows (PowerShell):**
```powershell
ls $env:USERPROFILE\.ssh\
```

**Look for files:**
- `id_ed25519` (private key) — keep this SECRET
- `id_ed25519.pub` (public key) — can be shared

**If both exist:** Skip to Step 5.1.3.

#### 5.1.2: Generate New SSH Key Pair

> **Algorithm:** Use `ed25519` — current industry best practice. Smaller key, faster, more secure than RSA-4096. Use RSA only if the remote host is too old to support ed25519 (rare).

**Linux/Mac:**
```bash
ssh-keygen -t ed25519 -C "your-device-name"
```

**Windows (PowerShell):**
```powershell
ssh-keygen -t ed25519 -C "your-device-name"
```

**Prompts:**
```
Enter passphrase (empty for no passphrase): [LEAVE BLANK or set one for extra security]
Enter same passphrase again: [confirm]
```

#### 5.1.3: Verify Keys Generated

**Linux/Mac:**
```bash
cat ~/.ssh/id_ed25519.pub
```

**Windows (PowerShell):**
```powershell
cat $env:USERPROFILE\.ssh\id_ed25519.pub
```

**Output shows public key:**
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5... your-device-name
```

**Copy this entire line — you'll paste it into Proxmox.**

**⚠️ IMPORTANT:**
- **Private key** (`id_ed25519`) → Keep SECRET, never share, never commit to Git
- **Public key** (`id_ed25519.pub`) → Safe to share, paste into servers

---

### Step 5.2: Add SSH Key to Proxmox

#### 5.2.1: Create SSH Directory in Proxmox

In Proxmox shell (web UI → Nodes → homelab → Shell):

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

#### 5.2.2: Add Your Public Key

```bash
cat >> ~/.ssh/authorized_keys << 'EOF'
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5... your-device-name
EOF
```

**Replace `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5...` with your actual public key from Step 5.1.3**

> **Multiple devices:** `authorized_keys` holds one key per line and supports any number of keys. The `>>` operator appends without overwriting existing entries — repeat this command for each device.

#### 5.2.3: Set Correct Permissions

```bash
chmod 600 ~/.ssh/authorized_keys
```

#### 5.2.4: Test SSH Connection from Laptop

**Linux/Mac:**
```bash
ssh root@192.168.6.10
```

**Windows (PowerShell):**
```powershell
ssh root@192.168.6.10
```

**First time:**
```
The authenticity of host '192.168.6.10' can't be established.
Are you sure you want to continue connecting? (yes/no/[fingerprint]):
```

**Type:** `yes`

**Expected:** Logged in without entering a password ✅

#### 5.2.5: Add Keys for Additional Devices

For each extra device (laptop, desktop, phone via Termux, etc.), get its public key and append it to the same file on every host you want it to access:

```bash
# On the new device — get the public key
cat ~/.ssh/id_ed25519.pub
# (or id_rsa.pub if RSA)
```

Then on each server (Proxmox host and/or containers), append it:

```bash
cat >> ~/.ssh/authorized_keys << 'EOF'
ssh-ed25519 AAAAC3NzaC1lZDI1... device-name
EOF
```

Verify all keys are present:

```bash
cat ~/.ssh/authorized_keys
# Each line is one key — one per device
```

To revoke a device's access, delete its line from `authorized_keys`.

---

## Create LXC Containers

### Step 5.3: Download LXC Template

Before creating containers, download the Debian OS template in Proxmox:

1. Proxmox web UI → left sidebar → **homelab** (your node) → **local** storage → **CT Templates**
2. Click **Templates** button (top of content area)
3. In the search box type: `debian-12`
4. Select **Debian 12 Bookworm Standard** → Click **Download**
5. Wait for download to complete (progress in Task Log at bottom)

> **Why:** Without this step, the OS dropdown in the CT creation wizard is empty.

---

### Step 5.4: Create Network Services Container (ID: 100)

#### 5.4.1: In Proxmox Web UI

1. Left sidebar → **Nodes** → **homelab** → **Create CT** (top right button)

```
┌──────────────────────────────────────────┐
│ Create: LXC Container                    │
│                                          │
│ Hostname:     [network-svc]              │
│ CT ID:        [100]                      │
│ Password:     [••••••••••••]             │
│ Root SSH Key: [copy/paste your key]      │
│                                          │
│ [Next] [Cancel]                          │
└──────────────────────────────────────────┘
```

**Fill in:**
- **Hostname:** `network-svc`
- **CT ID:** `100`
- **Password:** Set a strong root password (written here as `<your-strong-root-password>` — choose your own)
- **Root SSH Key:** Paste your public key from Step 5.1.3

Click **Next**

#### 5.4.2: Select OS

Keep **Debian 12 (bookworm)** → Click **Next**

#### 5.4.3: Disk Configuration

- **Storage:** `local-lvm`
- **Size:** `20` GB

Click **Next**

#### 5.4.4: CPU Configuration

- **Cores:** `2` (keep default)

Click **Next**

#### 5.4.5: Memory Configuration

- **Memory (MB):** `1024` (1 GB)
- **Swap (MB):** `512`

Click **Next**

#### 5.4.6: Network Configuration

- **IP Address:** `192.168.6.100/24`
- **Gateway:** `192.168.6.1`

Click **Next**

#### 5.4.7: DNS Configuration

Keep the wizard's default (**use host settings**): the container inherits the host's DNS, which is OPNsense (`192.168.6.1`) after Phase 4. Do not type a public resolver here. Click **Next**

#### 5.4.8: Summary & Confirm

```
┌──────────────────────────────────────────┐
│ Summary                                  │
│                                          │
│ CT ID:        100                        │
│ Hostname:     network-svc                │
│ OS:           Debian 12                  │
│ CPU:          2 cores                    │
│ RAM:          1024 MB                    │
│ Disk:         20 GB                      │
│ IP:           192.168.6.100/24           │
│ Gateway:      192.168.6.1                │
│                                          │
│ [Finish] [Cancel]                        │
└──────────────────────────────────────────┘
```

Review carefully, then click **Finish**. Container creation takes ~2–3 minutes.

#### 5.4.9: Start the Container

Once creation finishes → **network-svc (100)** → **Start**

Verify:
```bash
pct status 100
# Expected: running
```

---

### Step 5.5: Create Core Services Container (ID: 101)

#### 5.5.1: Repeat Container Creation

1. Proxmox web UI → **Nodes** → **homelab** → **Create CT**
2. Follow the same steps as 2.4.1–2.4.8, but change:

| Field | Value |
|---|---|
| Hostname | `core-svc` |
| CT ID | `101` |
| Size | `50` GB (Docker storage needs) |
| Memory | `4096` MB (4 GB — services are RAM-heavy) |
| IP Address | `192.168.6.101/24` |

Everything else stays the same.

#### 5.5.2: Enable Nesting and keyctl (Docker needs both)

Docker runs inside this unprivileged container, which needs two container features turned on. From the Proxmox host shell (the `pct set` option is from [pct(1)](https://pve.proxmox.com/pve-docs/pct.1.html); the GUI route is container → **Options** → **Features**, an UI path not confirmed in the pages read):

```bash
pct set 101 --features keyctl=1,nesting=1
pct reboot 101        # restart so the features apply (whether a running container picks them up is not confirmed)
```

- **`nesting`** exposes `procfs` and `sysfs` so nested containers (Docker) work; **`keyctl`** enables the keyctl syscalls and is for unprivileged containers (pct(1)).
- **Security note:** unprivileged is Proxmox's default and the safer choice, and Proxmox supports unprivileged + nesting. pct(1) warns that nesting "should be carefully considered" because it exposes kernel interfaces normally hidden from containers. For maximum isolation, Proxmox's own container documentation recommends running Docker inside a VM instead.
- **CT100 needs the same** (Traefik runs in Docker there, Step 5.8): `pct set 100 --features keyctl=1,nesting=1` before you install Docker in it.
- The check that it works is in Phase 6 Step 6.1: `docker run --rm hello-world` must succeed inside the container.

#### 5.5.3: Start Container 101

```bash
pct status 101
# Expected: running
```

---

## Network Services LXC

### Step 5.6: Install AdGuard Home (System Service)

> **Goal:** DNS server with ad-blocking, running as system service (not Docker).
> **Why system service:** DNS is critical; it must not depend on Docker daemon health.

> **Architecture note:** AdGuard is placed in **CT100 (network-svc)**, not CT101. DNS should be separate from Docker-based services.

#### 5.6.1: Access Container 100 Shell

```bash
ssh root@192.168.6.100
# OR via Proxmox: pct enter 100
```

#### 5.6.2: Update System

```bash
apt update && apt upgrade -y
```

#### 5.6.3: Download & Install AdGuard Home

```bash
cd /tmp
curl -L https://github.com/AdguardTeam/AdGuardHome/releases/download/v0.107.46/AdGuardHome_linux_amd64.tar.gz -o adguard.tar.gz
tar -xzf adguard.tar.gz
```

> **Check for latest version:** https://github.com/AdguardTeam/AdGuardHome/releases — replace `v0.107.46` if newer.

#### 5.6.4: Install to System Directory

```bash
mkdir -p /opt/AdGuardHome
mv /tmp/AdGuardHome/AdGuardHome /opt/AdGuardHome/
chmod +x /opt/AdGuardHome/AdGuardHome
```

#### 5.6.5: Create AdGuard Home Data Directory

```bash
mkdir -p /var/lib/adguardhome
chmod 755 /var/lib/adguardhome
```

#### 5.6.6: Create Systemd Service File

```bash
cat > /etc/systemd/system/adguardhome.service << 'EOF'
[Unit]
Description=AdGuard Home
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/var/lib/adguardhome
ExecStart=/opt/AdGuardHome/AdGuardHome -c /var/lib/adguardhome/AdGuardHome.yaml -w /var/lib/adguardhome
Restart=on-failure
RestartSec=10s

[Install]
WantedBy=multi-user.target
EOF
```

#### 5.6.7: Start AdGuard Home Service

```bash
systemctl daemon-reload
systemctl enable adguardhome
systemctl start adguardhome
```

#### 5.6.8: Verify Service is Running

```bash
systemctl status adguardhome
```

**Expected:**
```
● adguardhome.service - AdGuard Home
   Active: active (running) since ...
```

#### 5.6.9: Access AdGuard Home Web UI

From laptop browser:
```
http://192.168.6.100:3000
```

**First-time setup wizard:**
1. Change Admin Interface to: `0.0.0.0:3000` (accessible from laptop)
2. Keep DNS Server Bind: `0.0.0.0:53` (this controls what port AdGuard *listens* on — leave as-is)
3. Click **Configure**

**Set admin credentials:**
- Username: `admin`
- Password: `<your-strong-adguard-password>` (choose your own)

Click **Next** → **Finish**

#### 5.6.10: Fix Upstream DNS Servers

After the wizard, the **Upstream DNS servers** list may contain `0.0.0.0:53` — this is wrong (it forwards queries back to itself, causing a loop). Fix it:

1. AdGuard Home → **Settings** → **DNS settings**
2. Under **Upstream DNS servers**, clear the field and replace with:
   ```
   https://dns10.quad9.net/dns-query
   https://dns.cloudflare.com/dns-query
   ```
3. Remove `0.0.0.0:53` if present
4. Click **Apply**

> These are DNS-over-HTTPS (DoH) upstreams — encrypted so your ISP can't see your DNS queries. Quad9 also blocks malware domains. You can use any upstream from the [AdGuard known providers list](https://kb.adguard.com/en/general/dns-providers).

#### 5.6.11: Configure Local DNS Overrides in OPNsense

> **Why OPNsense, not AdGuard, for host overrides:**
> 1. **Traffic flow** — OPNsense is your DHCP server, so it hands out its own address (`192.168.5.1` on the LAN, `192.168.6.1` on the server subnet) as the DNS server to every device. All DNS queries go to OPNsense first. AdGuard is only consulted by devices manually configured to use it — so overrides in AdGuard are invisible to the rest of your network.
> 2. **Failure isolation** — OPNsense is your router; it's always on. AdGuard lives in an LXC container that can be restarted, updated, or crash. If AdGuard goes down and your overrides live there, `vault.yourdomain.com` stops resolving internally and falls back to Cloudflare's public IP — which either doesn't exist yet or routes traffic externally instead of staying on your LAN.
> 3. **Single source of truth** — keeping all internal DNS in one place (OPNsense) means adding a new service is one step, not two. Overrides split across OPNsense and AdGuard can silently diverge.

**Verify you're in the right place before adding anything:**

| | OPNsense ✅ (correct) | AdGuard ❌ (wrong) |
|---|---|---|
| **URL** | `https://192.168.5.1` | `http://192.168.6.100:3000` (or your AdGuard IP) |
| **Page title** | OPNsense — Services / DNS Resolver | AdGuard Home — Filters / DNS rewrites |
| **Navigation path** | Services → DNS Resolver → Host Overrides | Filters → DNS rewrites |
| **Form fields** | Host, Domain, IP address, Description | Domain, Answer (IP or domain) |

If you see **"DNS rewrites"** in the nav — you're in AdGuard, close that tab and go to `https://192.168.5.1` instead.

1. Log into OPNsense at `https://192.168.5.1` (accept the self-signed certificate warning, as in Phase 2)
2. Go to **Services** → **DNS Resolver**
3. Scroll to the bottom to **Host Overrides** section → click **+ Add**

Add each entry:

| Host | Domain | IP | Description |
|---|---|---|---|
| `homelab` | `yourdomain.com` | `192.168.6.10` | Proxmox management |
| `adguard` | `yourdomain.com` | `192.168.6.100` | AdGuard Home (direct on CT100) |
| `traefik` | `yourdomain.com` | `192.168.6.100` | Traefik dashboard |
| `vault` | `yourdomain.com` | `192.168.6.100` | Vaultwarden (via Traefik) |
| `immich` | `yourdomain.com` | `192.168.6.100` | Immich (via Traefik) |
| `pdf` | `yourdomain.com` | `192.168.6.100` | Stirling-PDF (via Traefik) |
| `status` | `yourdomain.com` | `192.168.6.100` | Uptime Kuma (via Traefik) |
| `portainer` | `yourdomain.com` | `192.168.6.100` | Portainer (via Traefik) |
| `syncthing` | `yourdomain.com` | `192.168.6.100` | Syncthing (via Traefik) |
| `memos` | `yourdomain.com` | `192.168.6.100` | Memos (via Traefik) |

For each entry: **Host** + **Domain** + **IP** → **Save** → when all done, click **Apply Changes**

> **Why does everything point to `192.168.6.100` when the apps run on CT101?**
> OPNsense DNS must resolve service names to **Traefik's IP** (CT100), not CT101's. When your browser opens `https://vault.yourdomain.com`, it connects to Traefik at `192.168.6.100:443`. Traefik then reads `services.yml` and internally forwards the request to `192.168.6.101:8080` (Vaultwarden on CT101). Without this, there would be no HTTPS certificate and no routing. Think of Traefik as the front door — DNS always points at the front door, not at the rooms behind it.

**Verify resolution from laptop:**
```bash
nslookup vault.yourdomain.com 192.168.5.1
# Should return 192.168.6.100 (your internal Traefik IP, NOT Cloudflare's public IP)
```

> **This is split-DNS in action:** OPNsense intercepts `vault.yourdomain.com` and returns the internal IP. The query never reaches Cloudflare's public DNS.

---

### Step 5.7: DNS Architecture — OPNsense Primary, AdGuard Backup

> **IMPORTANT:** Read carefully before changing any OPNsense DNS settings.

#### 5.7.1: DNS Role Summary

| Component | Role | IP | Port |
|---|---|---|---|
| OPNsense Unbound | **Primary DNS** (DHCP hands this out) | 192.168.5.1 (LAN) / 192.168.6.1 (server subnet) | 53 |
| Unbound Blocklist | Ad-blocking DNSBL (Services → Unbound DNS → Blocklist, runs inside Unbound) | – | – |
| AdGuard Home | **Secondary/Backup** (per-device optional) | 192.168.6.100 | 53 |

**Rule:** OPNsense DHCP must serve its own address as DNS (`192.168.5.1` on the LAN, `192.168.6.1` on OPT1). AdGuard is for specific devices only.

#### 5.7.2: Verify OPNsense DHCP DNS Is Correct

1. OPNsense web UI → **Services** → **Kea DHCP** → **KEA DHCPv4** → **Subnets** tab (this guide uses Kea; there is no "DHCP Server → LAN" page — [OPNsense — Kea DHCP](https://docs.opnsense.org/manual/kea.html))
2. Open the LAN subnet (`192.168.5.0/24`), then the OPT1 subnet (`192.168.6.0/24`)
3. Verify **Auto collect option data** is checked (Phase 2 Step 2.6.2). Kea then offers the interface's own address as router **and** DNS server (`192.168.5.1` on LAN, `192.168.6.1` on OPT1) and the form hides those fields ✅
   - If you ever unchecked it, the **DNS servers** field must hold the interface's own address
   - If it shows `192.168.6.100` → **change it back to the interface's own address** (or re-check Auto collect option data)

> ⚠️ **Do NOT set DNS to `192.168.6.100` (AdGuard) in DHCP.** That bypasses the Unbound Blocklist and breaks ad-blocking + internal `*.yourdomain.com` split-DNS resolution.

#### 5.7.3: Optional — Point Specific Devices to AdGuard

If you want one device to use AdGuard Home instead of OPNsense:

1. OPNsense → **Services** → **Kea DHCP** → **KEA DHCPv4** → **Reservations** tab → **+ Add**
2. Enter that device's MAC address and an IP address outside the pool (the pool is `.150`–`.254`)
3. Set the **DNS servers** DHCP option on that reservation to `192.168.6.100`, for that specific device only (Kea's manual says a reservation can set additional DHCP options through the options dropdown; the exact option label is **not confirmed** here)

All other devices remain on OPNsense DNS.

---

### Step 5.8: Install Traefik

> **Goal:** Docker-native reverse proxy that auto-discovers services via container labels and handles SSL.
> **Why Traefik instead of Nginx Proxy Manager:** Services declare their own routing in `docker-compose.yml` labels. No GUI clicking required. Every route change is a code change — reviewable in Git and consistent with how real DevOps environments work. CNCF-listed, 50k+ GitHub stars.

#### 5.8.1: Install Docker in Network Services Container

SSH into container 100:

```bash
ssh root@192.168.6.100
```

> Enable `nesting` and `keyctl` on CT100 first — see [Step 5.5.2](#552-enable-nesting-and-keyctl-docker-needs-both).

Install Docker from Docker's official apt repository:

```bash
apt update
apt install -y ca-certificates curl
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker
```

> These are the commands from Docker's own page ([Install Docker Engine on Debian](https://docs.docker.com/engine/install/debian/), read 2026-10-19; `sudo` dropped because you are root in the container). It supports Debian 12 (bookworm) and 13. The Compose plugin gives you `docker compose` (Compose v2) — use that, not the old `docker-compose` command. Docker's page warns that ports published by Docker bypass `ufw`/`firewalld` rules, so do not rely on a container-level firewall to hide a published port.

#### 5.8.2: Verify Docker Works

```bash
docker --version
docker compose version
docker run --rm hello-world
```

**Expected:** Container runs and prints "Hello from Docker!"

#### 5.8.3: Create the shared proxy network

All services that Traefik proxies must be on the same Docker network:

```bash
docker network create proxy
```

#### 5.8.4: Get your Cloudflare API Token

Traefik uses Cloudflare DNS challenge to issue Let's Encrypt certificates for your internal `*.yourdomain.com` domains (no port 80 exposure needed).

1. Cloudflare dashboard → **My Profile** → **API Tokens** → **Create Token**
2. Use template: **Edit zone DNS**
3. **Zone Resources:** Include → Specific zone → `yourdomain.com`
4. Click **Continue to summary** → **Create Token**
5. Copy the token — you will only see it once

Store it in Vaultwarden once deployed, and also in `/opt/traefik/.env` now.

#### 5.8.5: Create Traefik directory and config files

```bash
mkdir -p /opt/traefik/letsencrypt /opt/traefik/config
cd /opt/traefik
touch letsencrypt/acme.json
chmod 600 letsencrypt/acme.json
```

Create `/opt/traefik/.env`:

```bash
cat > .env << 'EOF'
CLOUDFLARE_API_TOKEN=your_cloudflare_api_token_here
EOF

chmod 600 .env
```

Create `/opt/traefik/.env.example` (safe to commit — documents required variables without real values):

```bash
cat > .env.example << 'EOF'
# Cloudflare API token for Let's Encrypt DNS-01 challenge
# Generate at: Cloudflare Dashboard → My Profile → API Tokens
# Required permissions: Zone → DNS → Edit (scoped to your domain)
CLOUDFLARE_API_TOKEN=your_cloudflare_api_token_here
EOF
```

Create `/opt/traefik/docker-compose.yml`:

```bash
cat > docker-compose.yml << 'EOF'
services:
  traefik:
    # Pinned to an exact release. Latest release when written: v3.7.15 (checked 2026-10-19, github.com/traefik/traefik/releases)
    image: traefik:v3.7.15
    container_name: traefik
    restart: unless-stopped
    command:
      - "--api.dashboard=true"
      - "--api.insecure=false"
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--providers.file.directory=/config"
      - "--providers.file.watch=true"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.web.http.redirections.entrypoint.to=websecure"
      - "--entrypoints.web.http.redirections.entrypoint.scheme=https"
      - "--entrypoints.websecure.address=:443"
      - "--certificatesresolvers.cloudflare.acme.dnschallenge=true"
      - "--certificatesresolvers.cloudflare.acme.dnschallenge.provider=cloudflare"
      - "--certificatesresolvers.cloudflare.acme.email=you@example.com"
      - "--certificatesresolvers.cloudflare.acme.storage=/letsencrypt/acme.json"
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./letsencrypt:/letsencrypt
      - ./config:/config
    environment:
      - CF_DNS_API_TOKEN=${CLOUDFLARE_API_TOKEN}
    networks:
      - proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.dashboard.rule=Host(`traefik.yourdomain.com`)"
      - "traefik.http.routers.dashboard.entrypoints=websecure"
      - "traefik.http.routers.dashboard.tls.certresolver=cloudflare"
      - "traefik.http.routers.dashboard.service=api@internal"
      # Restrict dashboard to your own networks (LAN 192.168.5.0/24 and the server subnet 192.168.6.0/24)
      # Do not add the IoT subnet to this list: IoT devices must not reach admin dashboards (design doc §12)
      - "traefik.http.routers.dashboard.middlewares=lan-only"
      - "traefik.http.middlewares.lan-only.ipallowlist.sourcerange=192.168.5.0/24,192.168.6.0/24"

networks:
  proxy:
    external: true
EOF
```

> **Replace** `you@example.com` with your real email (used for Let's Encrypt expiry notices).
> **Replace** `yourdomain.com` throughout with your actual domain.

#### 5.8.5b: Create initial services.yml (file provider config)

This file defines routes for services running on CT101. Traefik watches it and hot-reloads on every save — no restart needed.

```bash
cat > /opt/traefik/config/services.yml << 'EOF'
# Traefik file provider — cross-host routes for CT101 services
# Add a router + service block for each new service
# Changes here take effect immediately (watch=true)
EOF
```

> **Why a file instead of Docker labels?** Traefik's Docker provider can only discover containers on the **same Docker daemon** it's connected to. CT101 is a separate host with its own Docker daemon. Labels on CT101 containers are invisible to Traefik on CT100. The file provider is the correct approach for cross-host routing.

#### 5.8.6: Start Traefik

```bash
docker compose up -d
docker logs traefik
```

**Expected in logs (within 60 seconds):**
```
time="..." level=info msg="Configuration loaded from flags."
time="..." level=info msg="Starting provider aggregator"
```

No errors = Traefik is running. Certificate issuance happens automatically when the first service with a cert resolver is deployed in Phase 6.

#### 5.8.7: Verify Traefik is listening

```bash
ss -tlnp | grep -E '80|443'
# Expected: 0.0.0.0:80 and 0.0.0.0:443 both listening
```

#### 5.8.8: How to add a new service to Traefik (reference)

Services on CT101 run on a **different Docker daemon** — Traefik cannot read their container labels. Routes are defined in `/opt/traefik/config/services.yml` on CT100. Traefik hot-reloads this file on every change — no restart required.

To route a new service, append a router + service block to `services.yml`:

```yaml
http:
  routers:
    SERVICE_NAME:
      rule: "Host(`SERVICE_NAME.yourdomain.com`)"
      entryPoints: [websecure]
      tls:
        certResolver: cloudflare
      service: SERVICE_NAME-svc

  services:
    SERVICE_NAME-svc:
      loadBalancer:
        servers:
          - url: "http://192.168.6.101:PORT"
```

**Rules:**
- `SERVICE_NAME` must be unique across all routers and services
- `PORT` is the host port CT101 exposes (e.g. `8080` for Vaultwarden)
- The CT101 `docker-compose.yml` needs **no labels** and **no proxy network** — the service just needs to be accessible on `192.168.6.101:PORT`
- Full `services.yml` with all Phase 6 services is in Phase 6 Step 6.10

✅ Traefik is running and ready. Add routes in `config/services.yml` on CT100 — they go live immediately.

---

## Testing & Verification Checklist

```
[ ] SSH key works: ssh root@192.168.6.10 (no password prompt)
[ ] CT100 running: pct status 100 → shows "running"
[ ] CT101 running: pct status 101 → shows "running"
[ ] AdGuard Home accessible: http://192.168.6.100:3000
[ ] AdGuard systemd service active: systemctl status adguardhome
[ ] OPNsense host overrides added and applied
[ ] nslookup vault.yourdomain.com 192.168.5.1 → returns 192.168.6.100 (internal IP, not Cloudflare)
[ ] OPNsense DHCP DNS is OPNsense's own address — 192.168.5.1 on LAN, 192.168.6.1 on OPT1 (NOT 192.168.6.100)
[ ] Traefik running: docker ps | grep traefik → shows "Up"
[ ] Traefik listening on 80 and 443: ss -tlnp | grep -E '80|443'
[ ] proxy Docker network exists: docker network ls | grep proxy
[ ] /opt/traefik/letsencrypt/acme.json has chmod 600
```

---

## Troubleshooting

### Problem: `pct enter 100` fails or container won't start

**Solutions:**
1. Check Proxmox storage has space: `df -h /` on Proxmox host
2. Check container logs: `journalctl -u pve-container@100`
3. Destroy and recreate: `pct stop 100 && pct destroy 100 --purge` → repeat Step 5.4

---

### Problem: AdGuard Home not accessible at :3000

**Solutions:**
1. Check service: `systemctl status adguardhome`
2. Check if port is listening: `ss -tlnp | grep 3000`
3. Check AdGuard logs: `journalctl -u adguardhome -n 50`
4. Check container firewall: `iptables -L` (should have no DROP rules blocking 3000)

---

### Problem: `*.yourdomain.com` internal domains not resolving after adding OPNsense host overrides

**Solutions:**
1. Verify "Apply Changes" was clicked in OPNsense DNS Resolver
2. Flush DNS cache on laptop: `ipconfig /flushdns` (Windows) or `sudo dscacheutil -flushcache` (Mac)
3. Test from OPNsense itself: OPNsense → **Diagnostics** → **DNS Lookup** → type `vault.yourdomain.com`
4. Verify OPNsense Unbound is running: OPNsense → **Services** → **DNS Resolver** → check status

---

### Problem: Traefik container exits immediately on start

**Cause:** Usually a YAML syntax error in `docker-compose.yml` or missing `acme.json` permissions

**Solutions:**
```bash
# Check Traefik logs
docker logs traefik

# Verify acme.json has correct permissions (must be 600 or Traefik refuses to start)
ls -la /opt/traefik/letsencrypt/acme.json
# If wrong: chmod 600 /opt/traefik/letsencrypt/acme.json

# Verify .env file has the token set
cat /opt/traefik/.env
# Should show: CLOUDFLARE_API_TOKEN=...
```

---

### Problem: Traefik dashboard not accessible at traefik.yourdomain.com

**Cause:** Either OPNsense host override not added, or certificate not yet issued

**Solutions:**
```bash
# Check Traefik logs for certificate errors
docker logs traefik 2>&1 | grep -i "error\|cert\|acme"

# Verify OPNsense host override for traefik.yourdomain.com → 192.168.6.100 was added
# OPNsense → Services → DNS Resolver → Host Overrides

# Certificate issuance can take 1–2 minutes on first deploy
# Check acme.json is being populated:
cat /opt/traefik/letsencrypt/acme.json | python3 -m json.tool | grep -i domain
```

---

## Next Steps

**Phase 5 complete!** Both containers are running, DNS is configured, and Traefik is ready.

**Phase 6 — Core Services:**
- Install Docker in CT101
- Deploy Portainer, Vaultwarden, Immich, Stirling-PDF, Uptime Kuma, Syncthing, Memos
- Configure restic + B2 Object Lock backup for Vaultwarden
- Add each new service's router + service block to `/opt/traefik/config/services.yml` on CT100 — routes go live immediately (no Traefik restart needed)

See: [phase-6-core-services.md](phase-6-core-services.md)

---

*Last updated: 2026-10-19*
*Based on: HP EliteDesk 800 G4 SFF (i5-8500, 16GB DDR4, 500GB NVMe)*
*Network: OPNsense 2.8.1-RELEASE/amd64 (FreeBSD 15.0-CURRENT) → CT100 (192.168.6.100) → CT101 (192.168.6.101)*

---

## Changelog

| Date | Change |
|---|---|
| 2026-05-01 | Initial Phase 2 (Network Services) guide written. |
| 2026-05-02 | Replaced Nginx Proxy Manager with Traefik; refined SSH key setup instructions for multiple devices. |
| 2026-05-04 | Updated AdGuard Home URL description, added Syncthing and Memos entries, clarified Traefik routing explanation. |
| 2026-09-29 | Renumbered from Phase 2 to Phase 3 (file renamed `phase-2-network-services.md` → `phase-3-network-services.md`). |
| 2026-10-19 | Renumbered from Phase 3 to Phase 5 (file renamed `phase-3-network-services.md` → `phase-5-network-services.md`) to make room for the new Phase 1 (Hardware Selection); step numbers, cross-references and anchors updated, no other content changes. |
| 2026-10-19 | Fixed two cross-references: "Skip to Step 5.1.3" (there is no 5.1.4) and the `services.yml` pointer (now Phase 6 Step 6.10). |
| 2026-10-19 | Containers inherit the host's DNS (OPNsense) instead of Google Public DNS; removed the IoT subnet from the Traefik `lan-only` allowlist and warned against adding it. |
| 2026-10-19 | Added Step 5.5.2 (enable `nesting` and `keyctl` for the Docker containers, with a security note; old 5.5.2 is now 5.5.3); Docker is installed from Docker's official apt repository with the Compose plugin; `docker compose` replaces `docker-compose`; Traefik image pinned to an exact tag. |
| 2026-10-19 | Moved the containers to the OPT1 subnet (`192.168.6.100`, `.101`, gateway `192.168.6.1`); DNS role summary shows both OPNsense addresses; the Traefik `lan-only` allowlist is now `192.168.5.0/24,192.168.6.0/24` (the stray subnet is gone). |
| 2026-10-19 | OPNsense URLs now use HTTPS; the DHCP verification and per-device AdGuard steps use the Kea menus (Services → Kea DHCP → KEA DHCPv4); realistic example passwords replaced with placeholders. |
