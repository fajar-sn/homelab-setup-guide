# Homelab Setup Guide — Phase 5
## Network Services

**Target:** Create LXC containers, add the internal DNS names in OPNsense, and deploy the Traefik reverse proxy
**Timeframe:** Day 2 (2–3 hours)
**Prerequisite:** [Phase 4 — Proxmox Installation](phase-4-proxmox-installation.md) complete, Proxmox web UI at `https://homelab.yourdomain.com` ([Phase 4 Step 4.9](phase-4-proxmox-installation.md#step-49-enable-https-certificate-optional-but-recommended); `https://192.168.6.10:8006` still works as a fallback, with a certificate warning)
**Outcome:** CT100 (`network-svc`, 192.168.6.100) running Traefik; CT101 (`core-svc`, 192.168.6.101) ready for Docker services
**Next:** [Phase 6 — Core Services](phase-6-core-services.md)
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

---

## Table of Contents

1. [Phase 5 Overview](#phase-5-overview)
2. [SSH Key Setup](#step-51-generate-ssh-key-pair-local-machine)
3. [Add SSH Key to Proxmox](#step-52-add-ssh-key-to-proxmox)
4. [Download LXC Template](#step-53-download-lxc-template)
5. [Create Network Services Container (CT100)](#step-54-create-network-services-container-id-100)
6. [Create Core Services Container (CT101)](#step-55-create-core-services-container-id-101)
7. [Local DNS Overrides in OPNsense](#step-56-local-dns-overrides-in-opnsense-split-dns)
8. [Check That Every Device Uses OPNsense for DNS](#step-57-check-that-every-device-uses-opnsense-for-dns)
9. [Install Traefik](#step-58-install-traefik)
10. [Testing & Verification](#testing--verification-checklist)
11. [Troubleshooting](#troubleshooting)

---

## Phase 5 Overview

### The Story in Plain Words

*New to IT? Read this first. Each step below also opens with an "In plain words" line. For single terms, see the [Plain-Language Glossary](../README.md#plain-language-glossary).*

The building now has a manager (Phase 4). In this phase you **build the first two flats and hire a receptionist** for the lobby.

First you get **your own personal key** (an *SSH key*). It comes in two halves: a **key** that never leaves your laptop (the *private key*) and a **matching padlock** you can fit on any door (the *public key*). You fit the padlock on the server, so your laptop can open it without typing a password, and nobody else's can.

Both flats are built from the **same standard floor plan** (a *template*). The small flat (*CT100*) is the lobby with the receptionist. The bigger flat (*CT101*) is the workshop where your apps will move in during Phase 6.

Then you update the **residents' directory** at the gate (*split DNS* in OPNsense). Inside the complex, a name like `vault.yourdomain.com` now points to your own lobby, not somewhere on the internet. People outside never see these entries.

Finally, the **receptionist** (*Traefik*, a *reverse proxy*). Every visitor arrives at the same front desk and says "I'm here for the password safe" or "I'm here for the photo album", and the receptionist walks them to the right flat. The receptionist also renews the building's **official ID badges** (*HTTPS certificates*) on time, so browsers always show a padlock.

| In the story | The real thing |
|---|---|
| Key and matching padlock | SSH private key and public key |
| Standard floor plan | Debian LXC template |
| Lobby flat / workshop flat | CT100 `network-svc` / CT101 `core-svc` |
| Residents' directory entries | OPNsense Unbound host overrides (split DNS) |
| Receptionist | Traefik reverse proxy |
| Official ID badges | Let's Encrypt certificates |

### What We're Building

```
┌──────────────────────────────────────────────────────────────────┐
│                        PROXMOX VE                                │
│                    (192.168.6.10:8006)                           │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ LXC CT100: Network Services (1GB RAM) [Docker]          │    │
│  │ IP: 192.168.6.100                                       │    │
│  │ ┌────────────────────────┐                              │    │
│  │ │ Traefik                │                              │    │
│  │ │ HTTP(S) reverse proxy  │                              │    │
│  │ │ Port 80, 443           │                              │    │
│  │ └────────────────────────┘                              │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ LXC CT101: Core Services (8GB RAM) [Docker-based]       │    │
│  │ IP: 192.168.6.101                                       │    │
│  │ → Phase 6 services go here                              │    │
│  └─────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
```

### LXC Container Summary

| Container | ID | IP | RAM | Storage | Purpose |
|---|---|---|---|---|---|
| Network Services | CT100 | 192.168.6.100 | 1 GB | 20 GB | Traefik (reverse proxy for every web service) |
| Core Services | CT101 | 192.168.6.101 | 8 GB (4 GB until the RAM upgrade) | 50 GB with HDDs / 130 GB without | Docker services (Phase 6) |

### DNS Architecture

```
Your devices (DHCP clients)
        │
        ▼ DNS queries
┌───────────────────────────┐
│  OPNsense (192.168.5.1 LAN │  ← PRIMARY DNS
│  / 192.168.6.1 OPT1)       │    DHCP serves that interface's own
│  Unbound + Blocklist      │    address as DNS to its clients
│  Unbound DNS              │    Handles: ad-blocking, DNSBL,
│  Host Overrides (.yourdomain.com) │  local split-DNS resolution
└───────────────────────────┘
        │
        ▼ upstream
    Cloudflare 1.1.1.1
```

OPNsense is the only DNS server on the network: no second resolver runs in a container (Step 5.6.1 explains why).

---

## SSH Key Setup (Security)

> **Goal:** Generate SSH key pair for secure passwordless access to Proxmox and containers.
> **Why:** Passwords are weak. SSH keys are required for CI/CD automation in later phases.

### Step 5.1: Generate SSH Key Pair (Local Machine)

> 💬 **In plain words:** Create a personal key pair on your laptop: a private key that never leaves it, and a matching "padlock" (public key) that you can hand out. It replaces typing passwords.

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

> 💬 **In plain words:** Fit your padlock on the server's door, so your laptop's key opens it.

#### 5.2.1: Create SSH Directory in Proxmox

In Proxmox shell (web UI at `https://homelab.yourdomain.com` → Nodes → homelab → Shell):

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
ssh root@homelab.yourdomain.com
```

**Windows (PowerShell):**
```powershell
ssh root@homelab.yourdomain.com
```

> **If the name doesn't resolve** (`Could not resolve hostname`): the `homelab` host override in OPNsense doesn't exist yet. It comes from [Phase 4 Step 4.9.2](phase-4-proxmox-installation.md#492-add-the-host-override-in-opnsense); if you skipped that, add it now as in [Step 5.6.2](#562-configure-local-dns-overrides-in-opnsense), or use `ssh root@192.168.6.10` until then. The IP also works whenever DNS is down.

**First time:**
```
The authenticity of host 'homelab.yourdomain.com (192.168.6.10)' can't be established.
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

> 💬 **In plain words:** Download a ready-made floor plan (template) for a basic Linux system. Every container starts from it.

A container is built from a **template**: a ready-made, minimal copy of an operating system. A fresh Proxmox install has none, and the **Template** step of the Create CT wizard only lists templates already downloaded to a storage, so download one first ([Proxmox VE — Linux Container, Container Images](https://pve.proxmox.com/pve-docs/chapter-pct.html)).

**Which one: Debian 13 (trixie).** It's Debian's current stable release (13.0 on 2025-08-09; latest point release 13.8 on 2026-11-21, [Debian releases](https://www.debian.org/releases/)), and the same base as Proxmox VE 9 itself. Debian 12 has been superseded and only gets Long Term Support until 2028-06-30 ([Debian 12](https://www.debian.org/releases/bookworm/)).

**In the web UI:**
1. Left sidebar → **homelab** (your node) → **local** storage → **CT Templates**
2. Click the **Templates** button (top of content area)
3. In the search box type: `debian-13`
4. Select **debian-13-standard** (pick the newest version shown) → click **Download**
5. Wait for the download to finish (progress in the Task Log at the bottom)

**Or from the Proxmox shell** (commands from the same Proxmox page):
```bash
pveam update
pveam available --section system | grep debian-13
# Download the newest one listed, for example:
pveam download local debian-13-standard_13.6-1_amd64.tar.zst
```

> The version in the file name changes as Proxmox rebuilds the template; `13.6-1` was the newest on 2026-12-20. Updating the packages inside the container (Step 5.8.1) brings it to the current point release anyway.

---

### Step 5.4: Create Network Services Container (ID: 100)

> 💬 **In plain words:** Build the first, small container. It will hold the receptionist (Traefik), who sends visitors to the right app.

#### 5.4.1: In Proxmox Web UI

1. Left sidebar → **Nodes** → **homelab** → **Create CT** (top right button)

The wizard opens on the **General** tab (field names from the Proxmox VE 9 wizard and [Proxmox VE — Linux Container, General Settings](https://pve.proxmox.com/pve-docs/chapter-pct.html)):

```
┌─ Create: LXC Container ─────────────────────────────────────────┐
│ [General] Template  Disks  CPU  Memory  Network  DNS  Confirm   │
│                                                                 │
│ Node:          homelab          Resource Pool:  (empty)         │
│ CT ID:         100              Password:       ••••••••••••    │
│ Hostname:      network-svc      Confirm         ••••••••••••    │
│ Unprivileged   [✓]              password:                       │
│ container:                      SSH public      ssh-ed25519 ... │
│ Nesting:       [✓]              key(s):                         │
│ Add to HA:     [ ]                              [Load SSH Key   │
│                                                  File]          │
│                                          Advanced [ ]   [Next]  │
└─────────────────────────────────────────────────────────────────┘
```

**Fill in:**

| Field | Value | Why |
|---|---|---|
| **Node** | `homelab` | your only Proxmox host |
| **CT ID** | `100` | |
| **Hostname** | `network-svc` | |
| **Unprivileged container** | leave checked | the safer default (Step 5.5.2) |
| **Nesting** | leave checked | Docker (Traefik, Step 5.8) needs it; the docs describe it as exposing procfs and sysfs for nested containers |
| **Add to HA** | leave unchecked | High Availability moves guests between hosts in a Proxmox cluster; with one host there's nowhere to move to |
| **Resource Pool** | leave empty | the docs: "a logical group of containers and VMs"; not needed with a handful of guests |
| **Password** / **Confirm password** | a strong root password (written here as `<your-strong-root-password>`; choose your own) | for the console, and as a fallback if the key is lost |
| **SSH public key(s)** | your public key from Step 5.1.3 | the docs: "a public key for connecting to the root account over SSH" |

**Two ways to add the key:**
- **Paste it.** On the Mac, `pbcopy < ~/.ssh/id_ed25519.pub` copies it; paste the whole single line (`ssh-ed25519 AAAA... your-device-name`) into the box. On Windows, copy the output of `cat $env:USERPROFILE\.ssh\id_ed25519.pub`.
- **Load SSH Key File** → pick `id_ed25519.pub`. On a Mac, the `.ssh` folder is hidden in the file picker: press **Cmd + Shift + .** to show hidden files.

> Use the `.pub` file only. The file without `.pub` is your private key and never leaves your laptop. To let several devices in, put one key per line.

Click **Next**

#### 5.4.2: Select the Template

- **Storage:** `local`
- **Template:** the `debian-13-standard_…` file from Step 5.3

Click **Next**

#### 5.4.3: Disk Configuration

- **Storage:** `local-lvm`
- **Size:** `20` GB

> **Why 20 GB:** Traefik is one small image; the rest is the Debian system, Docker's image cache and logs. 20 GB leaves room for image updates and logs without watching the disk, and costs little on the 500 GB NVMe.

Click **Next**

#### 5.4.4: CPU Configuration

- **Cores:** `2` (the wizard's default is `1` — change it)

> **Why 2:** the `cores` option limits how many CPUs the container can see ("You can restrict the number of visible CPUs inside the container using the cores option" — [Proxmox VE admin guide, Container CPU](https://pve.proxmox.com/pve-docs/chapter-pct.html)). It does not reserve them: idle cores stay free for the other containers on the i5-8500's 6 cores. A second core lets Traefik keep serving TLS while Docker pulls or updates an image.

Click **Next**

#### 5.4.5: Memory Configuration

- **Memory (MB):** `1024` (1 GB)
- **Swap (MB):** `512` (the wizard's default)

> **Why 1 GB:** Traefik and the Docker daemon are light, and 1 GB matches CT100's line in the RAM budget ([design doc — RAM Situation](homelab-setup-guide.md#ram-situation-no-nas-vm)). The wizard's default is 512 MB. Swap stays at its 512 MB default as a buffer for short spikes; per the admin guide it "allows the container to use additional swap memory from the host swap space".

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
│ OS:           Debian 13                  │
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

> 💬 **In plain words:** Build the second, bigger container, where all your personal apps move in during Phase 6.

#### 5.5.1: Repeat Container Creation

1. Proxmox web UI → **Nodes** → **homelab** → **Create CT**
2. Follow the same steps as 5.4.1–5.4.8, but change:

| Field | Value |
|---|---|
| Hostname | `core-svc` |
| CT ID | `101` |
| Size | `50` GB if you have hard drives, `130` GB if not — see below |
| Cores | `4` |
| Memory | `8192` MB with 32 GB in the host; `4096` MB while it still has 16 GB — see below |
| IP Address | `192.168.6.101/24` |

Everything else stays the same (swap `512`).

> **Why the disk size depends on your drives:** Immich's photo library is the only large thing in CT101. With hard drives installed, the library goes on the ZFS pool and CT101's disk only holds the system, Docker images and the Immich database ("typically between 1-3 GB" — [Immich — Requirements](https://docs.immich.app/install/requirements)), so `50` GB is enough. Without drives, the library lives on this disk until drives are added: `130` GB is the design doc's NVMe plan for Core Services (20 GB system + 100 GB Immich + 2 Vaultwarden + 5 Stirling-PDF + 2 Syncthing + 1 Memos — [Storage Layout on NVMe](homelab-setup-guide.md#storage-layout-on-nvme-500gb)). The choice is explained in [Phase 6 Step 6.5.0](phase-6-core-services.md#650-choose-your-storage-path-hdd-or-no-hdd).
>
> **Why 4 cores:** Immich's requirements are "Minimum 2 cores, recommended 4 cores" ([Immich — Requirements](https://docs.immich.app/install/requirements)), and CT101 runs four other services beside it. Cores are a limit, not a reservation (see 5.4.4), so 4 costs the other containers nothing while CT101 is idle.
>
> **Why 8 GB:** Immich states "Minimum 6GB, recommended 8GB" ([Immich — Requirements](https://docs.immich.app/install/requirements)), and CT101 shares that with Vaultwarden, Stirling-PDF and the rest. 8 GB fits only after the planned upgrade to 32 GB (owner decision 2026-12-20 — budget in [design doc §3](homelab-setup-guide.md#ram-situation-no-nas-vm)).
>
> **⚠️ Still on 16 GB?** Use `4096` MB for now: the 16 GB budget has no room for 8. That is below Immich's minimum — Immich says "For systems with only 4GB of RAM, Immich can be run with machine learning features disabled" — so expect smart search and face recognition to be slow or to need turning off. After fitting the new RAM, raise CT101's memory to `8192` (`pct set 101 --memory 8192`, the `memory` option in [pct(1)](https://pve.proxmox.com/pve-docs/pct.1.html)).

#### 5.5.2: Enable Nesting and keyctl (Docker needs both)

Docker runs inside this unprivileged container, which needs two container features turned on. **Nesting** was already checked in the wizard (Step 5.4.1); **keyctl** isn't on the General tab, so set both from the Proxmox host shell (the `pct set` option is from [pct(1)](https://pve.proxmox.com/pve-docs/pct.1.html); the GUI route is container → **Options** → **Features**, an UI path not confirmed in the pages read):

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

## Local DNS

### Step 5.6: Local DNS Overrides in OPNsense (Split DNS)

> 💬 **In plain words:** Add entries to your home's own directory, so names like `vault.yourdomain.com` point to your server when you are at home.

> **Goal:** names like `vault.yourdomain.com` resolve to your own servers when you're at home (or on Tailscale), instead of to the public internet.

#### 5.6.1: Why OPNsense Holds the Internal Names

1. **Every device already asks OPNsense.** OPNsense is the DHCP server, so it hands out its own address (`192.168.5.1` on the LAN, `192.168.6.1` on the server subnet) as the DNS server. A name added there works on every device at once.
2. **It's always on.** OPNsense is the router; if it's down, nothing on the network works anyway. A DNS server in a container can be restarted, updated or crash on its own.
3. **One place to look.** Ad blocking (Phase 2 Step 2.6.4) and the internal names live in the same Unbound, so adding a service is one entry in one place.

> **Why there's no second DNS server (such as AdGuard Home or Pi-hole) in this guide:** it couldn't act as a backup. If OPNsense is down, devices on the LAN can't reach the server subnet either, because OPNsense is what routes between them. And a device pointed at a second server would lose these internal names and get a different set of blocklists. FUTO's guide also uses a single blocker on the router.

#### 5.6.2: Configure Local DNS Overrides in OPNsense

1. Log into OPNsense at `https://router.yourdomain.com` (`https://192.168.5.1` works too if DNS is down, with a certificate warning)
2. Go to **Services** → **Unbound DNS** → **Overrides** (older OPNsense versions and guides call this "Services → DNS Resolver → Host Overrides"; field names from [OPNsense — Unbound DNS](https://docs.opnsense.org/manual/unbound.html))
3. In the host overrides list, click **+** to add an entry

Add each entry:

| Host | Domain | IP | Description |
|---|---|---|---|
| `homelab` | `yourdomain.com` | `192.168.6.10` | Proxmox management (skip if you added it in [Phase 4 Step 4.9.2](phase-4-proxmox-installation.md#492-add-the-host-override-in-opnsense)) |
| `traefik` | `yourdomain.com` | `192.168.6.100` | Traefik dashboard |
| `vault` | `yourdomain.com` | `192.168.6.100` | Vaultwarden (via Traefik) |
| `immich` | `yourdomain.com` | `192.168.6.100` | Immich (via Traefik) |
| `pdf` | `yourdomain.com` | `192.168.6.100` | Stirling-PDF (via Traefik) |
| `status` | `yourdomain.com` | `192.168.6.100` | Uptime Kuma (via Traefik) |
| `portainer` | `yourdomain.com` | `192.168.6.100` | Portainer (via Traefik) |
| `syncthing` | `yourdomain.com` | `192.168.6.100` | Syncthing (via Traefik) |
| `memos` | `yourdomain.com` | `192.168.6.100` | Memos (via Traefik) |
| `obsidian` | `yourdomain.com` | `192.168.6.100` | Obsidian web UI (via Traefik; LAN and Tailscale only) |

For each entry: **Host** + **Domain** + **Type** `A` + **IP** → **Save** → when all done, click **Apply**

> **Why does everything point to `192.168.6.100` when the apps run on CT101?**
> OPNsense DNS must resolve service names to **Traefik's IP** (CT100), not CT101's. When your browser opens `https://vault.yourdomain.com`, it connects to Traefik at `192.168.6.100:443`. Traefik then reads `services.yml` and internally forwards the request to `192.168.6.101:8080` (Vaultwarden on CT101). Without this, there would be no HTTPS certificate and no routing. Think of Traefik as the front door — DNS always points at the front door, not at the rooms behind it.

**Verify resolution from laptop:**
```bash
nslookup vault.yourdomain.com 192.168.5.1
# Should return 192.168.6.100 (your internal Traefik IP, NOT Cloudflare's public IP)
```

> **This is split-DNS in action:** OPNsense intercepts `vault.yourdomain.com` and returns the internal IP. The query never reaches Cloudflare's public DNS.

---

### Step 5.7: Check That Every Device Uses OPNsense for DNS

> 💬 **In plain words:** Make sure every device asks your router for directions. Devices that ask someone else (Google, your provider) will not find your home names and will not get ad-blocking.

> **IMPORTANT:** Read carefully before changing any OPNsense DNS settings.

#### 5.7.1: DNS Role Summary

| Component | Role | IP | Port |
|---|---|---|---|
| OPNsense Unbound | **The only DNS server** (DHCP hands this out) | 192.168.5.1 (LAN) / 192.168.6.1 (server subnet) | 53 |
| Unbound Blocklist | Ad-blocking DNSBL (Services → Unbound DNS → Blocklists, runs inside Unbound) | – | – |
| Unbound Overrides | Internal `*.yourdomain.com` names (Step 5.6) | – | – |

**Rule:** OPNsense DHCP must serve its own address as DNS (`192.168.5.1` on the LAN, `192.168.6.1` on OPT1).

#### 5.7.2: Verify OPNsense DHCP DNS Is Correct

1. OPNsense web UI (`https://router.yourdomain.com`) → **Services** → **Kea DHCP** → **KEA DHCPv4** → **Subnets** tab (this guide uses Kea; there is no "DHCP Server → LAN" page — [OPNsense — Kea DHCP](https://docs.opnsense.org/manual/kea.html))
2. Open the LAN subnet (`192.168.5.0/24`), then the OPT1 subnet (`192.168.6.0/24`)
3. Verify **Auto collect option data** is checked (Phase 2 Step 2.6.2). Kea then offers the interface's own address as router **and** DNS server (`192.168.5.1` on LAN, `192.168.6.1` on OPT1) and the form hides those fields ✅
   - If you ever unchecked it, the **DNS servers** field must hold the interface's own address

> ⚠️ **Do NOT put any other DNS server in DHCP** (a public resolver, or a container's IP). Devices using it would bypass the Unbound Blocklist and lose the internal `*.yourdomain.com` names.

---

### Step 5.8: Install Traefik

> 💬 **In plain words:** Hire the receptionist: Traefik receives every visit, sends it to the right app, and renews the padlock certificates on its own.

> **Goal:** Docker-native reverse proxy that auto-discovers services via container labels and handles SSL.
> **Why Traefik instead of Nginx Proxy Manager:** Services declare their own routing in `docker-compose.yml` labels. No GUI clicking required. Every route change is a code change — reviewable in Git and consistent with how real DevOps environments work. CNCF-listed, 50k+ GitHub stars.

#### 5.8.1: Install Docker in Network Services Container

SSH into container 100:

```bash
ssh root@192.168.6.100
```

> Enable `nesting` and `keyctl` on CT100 first — see [Step 5.5.2](#552-enable-nesting-and-keyctl-docker-needs-both).

Bring the container's packages up to date, then install Docker from Docker's official apt repository:

```bash
apt update && apt full-upgrade -y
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

Traefik uses the Cloudflare DNS-01 challenge to get Let's Encrypt certificates for your internal `*.yourdomain.com` names (no port 80 exposure needed; see [Phase 2 Step 2.9](phase-2-opnsense-installation.md#step-29-trusted-certificate-for-the-opnsense-web-ui-optional) for what that means).

Give Traefik its **own** token, separate from the OPNsense and Proxmox ones, so you can revoke each alone.

1. Open **API Tokens** in the Cloudflare dashboard and click **Create Token**, as in [Phase 4 Step 4.9.1](phase-4-proxmox-installation.md#491-create-a-scoped-cloudflare-api-token). Name it `traefik-acme`.
2. **Permissions:** **Zone → DNS → Edit** *and* **Zone → Zone → Read**. Traefik's ACME library (lego) needs Zone Read to look up your domain's Zone ID; the **Edit zone DNS** template alone gives only the first ([lego — Cloudflare](https://go-acme.github.io/lego/dns/cloudflare/)).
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
# Generate at: Cloudflare Dashboard → API Tokens (Phase 5 Step 5.8.4)
# Required permissions: Zone → DNS → Edit and Zone → Zone → Read (scoped to your domain)
CLOUDFLARE_API_TOKEN=your_cloudflare_api_token_here
EOF
```

Create `/opt/traefik/docker-compose.yml`:

> ⚠️ **Two placeholders to replace in this file** — the check in [5.8.6](#586-start-traefik) catches any you miss:
> - `you@example.com` → your real email (the Let's Encrypt account's contact address; Let's Encrypt no longer sends expiry emails, see [Phase 4 Step 4.9.3](phase-4-proxmox-installation.md#493-register-the-lets-encrypt-account)).
> - `yourdomain.com` → your actual domain. Left as is, Traefik asks for a certificate for `traefik.yourdomain.com`, a zone your Cloudflare token does not cover, and the challenge fails (see Troubleshooting).

```bash
cat > docker-compose.yml << 'EOF'
services:
  traefik:
    # Pinned to an exact release. Latest release when written: v3.8.3 (checked 2026-12-20, github.com/traefik/traefik/releases)
    image: traefik:v3.8.3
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
      # Ask public resolvers, not OPNsense, which zone the challenge name is in (see the note below)
      - "--certificatesresolvers.cloudflare.acme.dnschallenge.resolvers=1.1.1.1:53,1.0.0.1:53"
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

> **Why the `dnschallenge.resolvers` line:** before placing the challenge record, Traefik asks DNS which zone `_acme-challenge.traefik.yourdomain.com` belongs to (an SOA query). By default it asks CT100's resolver — OPNsense's Unbound — and on this build Unbound answered `SERVFAIL` while `1.1.1.1` answered correctly with the Cloudflare zone (tested 2026-12-20 with `dig`, see Troubleshooting). The option is Traefik's `acme.dnsChallenge.resolvers`, "DNS servers to resolve the FQDN authority" ([Traefik — ACME reference](https://doc.traefik.io/traefik/reference/install-configuration/tls/certificate-resolvers/acme/)). It only changes this lookup; everything else on CT100 still uses OPNsense. Why Unbound fails this query is **not confirmed**.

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

First check that no placeholder is left. This must print **nothing**:

```bash
cd /opt/traefik
grep -rn -e 'yourdomain.com' -e 'you@example.com' docker-compose.yml config/
```

If it prints lines, replace them (put your own domain and email in place of `example.net` and `you@yourmail.com`), then run the check again:

```bash
sed -i -e 's/yourdomain\.com/example.net/g' -e 's/you@example\.com/you@yourmail.com/g' docker-compose.yml config/services.yml
```

Then start Traefik:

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

Services on CT101 run on a **different Docker daemon** — Traefik cannot read their container labels. Routes are files in `/opt/traefik/config/` on CT100: Traefik loads every file in that folder (`--providers.file.directory=/config`) and hot-reloads on every change — no restart required.

To route a new service, create one file per service, `/opt/traefik/config/SERVICE_NAME.yml`:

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
- `SERVICE_NAME` must be unique across all routers and services, in all files
- `PORT` is the host port CT101 exposes (e.g. `8080` for Vaultwarden)
- The CT101 `docker-compose.yml` needs **no labels** and **no proxy network** — the service just needs to be accessible on `192.168.6.101:PORT`
- Each Phase 6 service step ends with its own "Route via Traefik" sub-step; Phase 6 Step 6.11 checks them all

✅ Traefik is running and ready. Add one route file per service in `config/` on CT100 — they go live immediately.

---

## Testing & Verification Checklist

```
[ ] SSH key works: ssh root@homelab.yourdomain.com (no password prompt)
[ ] CT100 running: pct status 100 → shows "running"
[ ] CT101 running: pct status 101 → shows "running"
[ ] OPNsense host overrides added and applied
[ ] nslookup vault.yourdomain.com 192.168.5.1 → returns 192.168.6.100 (internal IP, not Cloudflare)
[ ] OPNsense DHCP DNS is OPNsense's own address — 192.168.5.1 on LAN, 192.168.6.1 on OPT1 (no other DNS server listed)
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

### Problem: `*.yourdomain.com` internal domains not resolving after adding OPNsense host overrides

**Solutions:**
1. Verify **Apply** was clicked in OPNsense → **Services** → **Unbound DNS** → **Overrides**
2. Flush DNS cache on laptop: `ipconfig /flushdns` (Windows) or `sudo dscacheutil -flushcache` (Mac)
3. Test from OPNsense itself: OPNsense → **Diagnostics** → **DNS Lookup** → type `vault.yourdomain.com`
4. Verify OPNsense Unbound is running: OPNsense → **Services** → **Unbound DNS** → check status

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

### Problem: `could not find zone for domain "traefik.yourdomain.com"` in the Traefik log

**Symptom:** `docker logs traefik` shows `ERR Unable to obtain ACME certificate` with `cloudflare: could not find zone for domain` and the literal name `traefik.yourdomain.com`.

**Cause:** the `yourdomain.com` placeholder is still in `docker-compose.yml`, so Traefik asks Let's Encrypt for a certificate on a domain that is not in your Cloudflare account.

**Fix:** run the placeholder check and the `sed` replacement at the start of [5.8.6](#586-start-traefik), then recreate the container so it reads the new labels and command:

```bash
docker compose up -d --force-recreate
docker logs -f traefik
```

If the error now names **your** domain, see the next problem.

### Problem: `could not find zone for domain` with your real domain and `code=SERVFAIL`

**Symptom:** the same ACME error, but with your real domain, ending in `question='_acme-challenge.traefik.<your domain>. IN SOA', code=SERVFAIL`.

**Cause:** Traefik could not learn which zone the name is in, because the resolver it asked failed. Check from CT100 (`apt install -y bind9-dnsutils` first):

```bash
dig SOA _acme-challenge.traefik.yourdomain.com             # through OPNsense
dig @1.1.1.1 SOA _acme-challenge.traefik.yourdomain.com    # public resolver
```

On this build (2026-12-20) the first returned `SERVFAIL` (after a timeout to `192.168.6.1`), and the second returned `NXDOMAIN` with the Cloudflare `SOA` in the authority section — the correct answer, since the record does not exist until the challenge runs. So OPNsense's Unbound breaks this lookup; why is **not confirmed**.

**Fix:** make sure the `dnschallenge.resolvers` line from Step 5.8.5 is in `docker-compose.yml`, then `docker compose up -d --force-recreate`. If both `dig` commands fail, the problem is the domain's public DNS instead — and if the error persists after the fix, check that the Cloudflare token from 5.8.4 is scoped to that zone with Zone Read and DNS Edit.

### Problem: Traefik dashboard not accessible at traefik.yourdomain.com

**Cause:** Either OPNsense host override not added, or certificate not yet issued

**Solutions:**
```bash
# Check Traefik logs for certificate errors
docker logs traefik 2>&1 | grep -i "error\|cert\|acme"

# Verify OPNsense host override for traefik.yourdomain.com → 192.168.6.100 was added
# OPNsense → Services → Unbound DNS → Overrides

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
- Add each new service's route file to `/opt/traefik/config/` on CT100 — routes go live immediately (no Traefik restart needed)

See: [phase-6-core-services.md](phase-6-core-services.md)

---

*Last updated: 2026-12-21*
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
| 2026-12-18 | The `homelab` host override row notes that it may already exist from Phase 4 Step 4.9.2. |
| 2026-12-18 | OPNsense menu paths use the current Services → Unbound DNS → Overrides (was "DNS Resolver → Host Overrides"), with the documented fields (Host, Domain, Type, IP, Description) and **Apply**; the `homelab` row links to Phase 4 Step 4.9.2. |
| 2026-12-20 | The OPNsense web UI address is now `https://router.yourdomain.com` (set up in Phase 2 Step 2.9) instead of `https://192.168.5.1`; DNS server, ping and ACL references keep the IP. |
| 2026-12-20 | The Proxmox web UI address is now `https://homelab.yourdomain.com` (certificate and port redirect from Phase 4 Step 4.9) instead of `https://192.168.6.10:8006`; SSH, scripts, diagrams and ACL tests keep the IP. |
| 2026-12-20 | Step 5.2.4 and the checklist SSH to `homelab.yourdomain.com` instead of `192.168.6.10`, with a note on adding the host override first and using the IP as a fallback. |
| 2026-12-20 | Step 5.3 onward reviewed: containers now use the **Debian 13 (trixie)** template (current stable; Debian 12 is superseded), with a `pveam` alternative and why the download step is needed; Step 5.4.2 matches the wizard's Template tab; Step 5.5.1 points at 5.4.1–5.4.8 (was the old 2.4.x numbers); AdGuard Home downloads the latest release (v1.0.2) instead of a pinned v0.107.46; Step 5.8.4 gives Traefik its own Cloudflare token with Zone Read added (lego needs it) and the current dashboard path; Traefik pin bumped to v3.8.3; removed the claim that Let's Encrypt sends expiry emails. |
| 2026-12-20 | Removed AdGuard Home (former Step 5.6 install and Step 5.7.3): it couldn't act as a backup, since LAN devices can't reach the server subnet when OPNsense is down, and devices pointed at it lost the internal names. Step 5.6 is now Local DNS Overrides in OPNsense (old 5.6.11 is 5.6.2, with a 5.6.1 explaining why OPNsense is the only DNS server); Step 5.7 checks that DHCP hands out only OPNsense; the container update moved into Step 5.8.1; diagrams, tables, checklist and troubleshooting updated; `adguard` host override removed. |
| 2026-12-20 | Step 5.4.1 matches the Proxmox VE 9 wizard's General tab: the mock-up and a field table (Node, CT ID, Hostname, Unprivileged container, Nesting, Add to HA, Resource Pool, Password, **SSH public key(s)** instead of the old "Root SSH Key"), with how to paste or load the `.pub` file; Step 5.5.2 notes Nesting is already checked in the wizard. |
| 2026-12-20 | Steps 5.4.3–5.4.5 and 5.5.1 sizing: Step 5.4.4 no longer calls 2 cores the default (the Proxmox wizard's default is 1); each CT100 value now gives its reason, with the Proxmox admin guide's wording on `cores` and swap; CT101 gets 4 cores (Immich recommends 4) and a warning that 4 GB is below Immich's stated 6 GB minimum (owner keeps 4 GB). |
| 2026-12-20 | Step 5.5.1: CT101's disk is `50` GB with hard drives (library on the ZFS pool) or `130` GB without (library on the NVMe, per the design doc's storage layout); links to the new Phase 6 Step 6.5.0. |
| 2026-12-20 | Step 5.5.1: CT101 memory is `8192` MB after the planned 32 GB RAM upgrade, `4096` MB until then (with Immich's 4 GB caveat); overview diagram and container table updated; removed an unverified UI path. |
| 2026-12-20 | Added "The Story in Plain Words" (an everyday analogy for this phase, with a story-to-real-thing table) and an "In plain words" line under every step, for readers without an IT background. No technical content changed. |
| 2026-12-20 | Step 5.8.5: the warning to replace `you@example.com` and `yourdomain.com` now comes before the `docker-compose.yml` command (it came after, so it was easy to miss); Step 5.8.6 starts with a `grep` check for leftover placeholders and a `sed` fix; new Troubleshooting entry for Traefik's `could not find zone for domain "traefik.yourdomain.com"` error. |
| 2026-12-20 | Step 5.8.5: Traefik's compose adds `dnschallenge.resolvers=1.1.1.1:53,1.0.0.1:53` with the reason (OPNsense's Unbound returned SERVFAIL for the challenge name's SOA lookup while 1.1.1.1 answered, tested with `dig` on this build); new Troubleshooting entry with the `dig` check. |
| 2026-12-21 | Added the `obsidian` host override (Obsidian web UI, Phase 6 Step 6.10); the `services.yml` pointer now names Phase 6 Step 6.11 after Phase 6 gained a step. |
| 2026-12-21 | Step 5.8.8 and Next Steps: routes are now one file per service in `/opt/traefik/config/` (matching Phase 6's per-service "Route via Traefik" sub-steps); `services.yml` stays as the comment-only starter file. |
