# Homelab Setup Guide — Phase 4
## Proxmox Installation & Foundation

**Target:** Install Proxmox VE on NVMe, configure networking, updates, and storage
**Timeframe:** Day 1–2 (2–3 hours)
**Prerequisite:** [Phase 3 — Preparation](phase-3-preparation.md) complete (USB installer ready, VT-x enabled); OPNsense's **OPT1** interface configured as the server subnet ([Phase 2 Step 2.6.3](phase-2-opnsense-installation.md#263-configure-opt1--opt2-static-ip--dhcp)) and the server's network cable plugged into the OPT1 port (`igb2`)
**Outcome:** Proxmox running at `https://192.168.6.10:8006`, network bridge ready for LXC containers
**Next:** [Phase 5 — Network Services](phase-5-network-services.md)
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

---

## Table of Contents

1. [Phase 4 Overview](#phase-4-overview)
2. [Boot Proxmox Installer](#step-41-boot-proxmox-installer)
3. [Proxmox Installation Wizard](#step-42-proxmox-installation-wizard)
4. [Post-Installation Boot](#step-43-post-installation-boot)
5. [First Login via Console](#step-44-first-login-via-console)
6. [Access Proxmox Web Dashboard](#step-45-access-proxmox-web-dashboard)
7. [Update Proxmox & Remove Subscription Notice](#step-46-update-proxmox--remove-subscription-notice)
8. [Configure Proxmox Backup Storage](#step-47-configure-proxmox-backup-storage)
9. [Configure Networking for LXC Containers](#step-48-configure-networking-for-lxc-containers)
10. [Enable HTTPS Certificate (Optional)](#step-49-enable-https-certificate-optional-but-recommended)
11. [Proxmox CLI Essentials](#step-410-proxmox-cli-essentials)
12. [Testing & Verification Checklist](#testing--verification-checklist)
13. [Troubleshooting](#troubleshooting)

---

## Phase 4 Overview

### The Story in Plain Words

*New to IT? Read this first. Each step below also opens with an "In plain words" line. For single terms, see the [Plain-Language Glossary](../README.md#plain-language-glossary).*

You have bought a **large building** (the server). Instead of one family living in all of it, you hire a **building manager** (*Proxmox*) who divides it into **separate flats** (*containers* and *virtual machines*).

Each flat has its own front door, its own address and its own lock. If one tenant floods their bathroom, the neighbours stay dry. The manager can **take a full photo of any flat** (a *backup*) and rebuild it exactly as it was.

The manager runs everything from an **office with a window** you can visit from your laptop (the *web dashboard* at port 8006), so you rarely need to walk to the server itself. The manager also does **routine maintenance** (*updates*). Proxmox is free to use. The paid plan mainly adds a separate "enterprise" update channel and support, so this guide switches to the free update channel and hides the "no subscription" reminder.

Last, you build the **corridor** that connects every flat to the building's front door (a *network bridge*). Without it, the flats would have no way out to the network.

| In the story | The real thing |
|---|---|
| The building | HP EliteDesk server |
| Building manager | Proxmox VE |
| Flats | LXC containers and virtual machines |
| Photo of a flat | A `vzdump` backup |
| Manager's office | Web dashboard at `https://192.168.6.10:8006` |
| Routine maintenance | `apt` updates from the no-subscription repository |
| Corridor to the front door | Network bridge `vmbr0` |

---

### Step 4.1: Boot Proxmox Installer

> 💬 **In plain words:** Start the server from the USB stick you made in Phase 3.

#### 4.1.1: Insert USB & Power On

1. Insert **bootable USB** into HP EliteDesk front USB 3.0 port
2. Power on the machine
3. Proxmox boot menu appears (within 5 seconds)

#### 4.1.2: Select Installation Mode

```
Proxmox VE installer boot screen shows:
  ┌──────────────────────────────────────────────────────┐
  │ Proxmox Virtual Environment 9.1-1                    │
  ├──────────────────────────────────────────────────────┤
  │ Install Proxmox VE (Graphical)                       │ ← Select this
  │ Install Proxmox VE (Terminal UI)                     │
  │ Advanced Options: Install Proxmox VE (Graphical)     │
  │ Advanced Options: Install Proxmox VE (Terminal UI)   │
  │ Advanced Options: Rescue Boot                        │
  │ Advanced Options: Test Memory (memtest86+)            │
  └──────────────────────────────────────────────────────┘
```

**Action:** Use arrow keys to highlight **Install Proxmox VE (Graphical)** → Press **Enter**

> **Tip:** If the graphical installer fails to render, reboot and use **Install Proxmox VE (Terminal UI)** instead — it uses the same steps but text-only.

The installer loads Linux kernel + Proxmox installer (takes ~1 minute)

---

### Step 4.2: Proxmox Installation Wizard

> 💬 **In plain words:** Answer the installer's questions: which disk to use, the main password, and the server's fixed address on your network.

#### 4.2.1: Welcome Screen — EULA

```
┌─────────────────────────────────────────┐
│  Proxmox Virtual Environment installer  │
│                                         │
│  Welcome to Proxmox VE 9.1-1            │
│  End User License Agreement (EULA)      │
│                                         │
│  [I agree] [Abort]                      │
└─────────────────────────────────────────┘
```

**Action:** Read the EULA (AGPL v3 license) then click **I agree**

---

#### 4.2.2: Target Hard Disk Selection

**This is the most critical step — you're selecting which disk to install to.**

```
┌──────────────────────────────────────────────────────────┐
│  Target Hard Disk                                        │
│                                                          │
│  [✓] nvme0n1 - 500.1 GB (WD Blue SN570)  [selected]    │
│  [ ] ata0    - (not used)                               │
│                                                          │
│  Options...  [Next]                                      │
└──────────────────────────────────────────────────────────┘
```

**Verify before proceeding:**
- [ ] **nvme0n1** is selected (shows your NVMe size, e.g., 500.1 GB)
- [ ] ⚠️ Any USB drives are NOT selected

**Click "Options..." to verify file system:**
- File system: **ext4** (default, fine for NVMe homelab)
- SSD discard: ☑ Enable (allows NVMe TRIM — extends drive life)
- Leave other options as default

**Action:** Click **Next**

---

#### 4.2.3: Location & Time

```
┌──────────────────────────────────────────────────────────┐
│  Location & Time Zone                                    │
│                                                          │
│  Country:    [Indonesia ▼]                              │
│  Time Zone:  [Asia/Jakarta ▼]                           │
│                                                          │
│  [Next]                                                  │
└──────────────────────────────────────────────────────────┘
```

**Action:** 
- Country: **Indonesia**
- Time Zone: **Asia/Jakarta**
- Click **Next**

---

#### 4.2.4: Network Configuration

> **Before you type the DNS address below, check that OPNsense answers DNS on the server's subnet.** From any device on that subnet (or over Tailscale), run:
>
> ```bash
> dig @192.168.6.1 example.com +short      # expect an IP address
> ```
>
> If it times out, one of three things is missing:
> 1. **Unbound is not listening on that interface.** OPNsense's manual says Unbound answers on every interface address by default, and discards queries to interface addresses you did not select if you changed that (Services → Unbound DNS → General → *Network Interfaces*) ([OPNsense — Unbound](https://docs.opnsense.org/manual/unbound.html)).
> 2. **No access list covers the subnet.** The same page says a client must be covered by an ACL under Services → Unbound DNS → Access Lists; interfaces normally get one automatically — if `192.168.6.0/24` is missing, add it.
> 3. **The firewall blocks it.** The subnet needs the allow rule from Phase 2 Step 2.6.3 (without it, devices on that interface can reach nothing, including DNS).

**This is where you configure Proxmox to connect to the server subnet (OPNsense OPT1).**

```
┌──────────────────────────────────────────────────────────┐
│  Network Configuration                                   │
│                                                          │
│  Hostname:           [homelab.yourdomain.com]            │
│  IP Address (CIDR):  [192.168.6.10/24]                  │
│  Gateway:            [192.168.6.1]                      │
│  DNS 1:              [192.168.6.1]                      │
│  DNS 2:              [ ] (leave empty)                  │
│                                                          │
│  [Next]                                                  │
└──────────────────────────────────────────────────────────┘
```

**Explanation of each field:**

| Field | Your Value | Explanation |
|---|---|---|
| **Hostname** | `homelab.yourdomain.com` | FQDN of your Proxmox machine. Using a real domain enables a Let's Encrypt certificate for the web UI ([Step 4.9](#step-49-enable-https-certificate-optional-but-recommended)). |
| **IP Address** | `192.168.6.10/24` | Static IP on OPNsense's OPT1 network (the server subnet, Phase 2 Step 2.6.3), `/24` = netmask 255.255.255.0. Outside OPT1's DHCP pool (`.150`–`.254`). |
| **Gateway** | `192.168.6.1` | OPNsense's OPT1 IP (default router for the server subnet) |
| **DNS 1** | `192.168.6.1` | OPNsense's address on the server's subnet — its Unbound resolver (with the blocklists from Phase 2 Step 2.6.4) is the DNS server for the whole network. A public resolver here would bypass those blocklists and OPNsense's local overrides. |
| **DNS 2** | *(empty)* | OPNsense is the network's only DNS server; a second resolver couldn't help when OPNsense is down, because it's also the router ([Phase 5 Step 5.6.1](phase-5-network-services.md#561-why-opnsense-holds-the-internal-names)). |

**Action:**
1. Enter exactly as shown above
2. Click **Next**

---

#### 4.2.5: Email & Password (Root Account)

```
┌──────────────────────────────────────────────────────────┐
│  Administrator Account                                   │
│                                                          │
│  Email Address:  [your-email@gmail.com]                 │
│  Password:       [••••••••••••] ← strong password!      │
│  Confirm:        [••••••••••••]                          │
│                                                          │
│  [Next]                                                  │
└──────────────────────────────────────────────────────────┘
```

**Important:**
- **Email:** Use a personal email (alerts will be sent here)
- **Password:** Must be 8+ characters, mix of upper/lower/numbers/special chars
  
**Strong password:** use your own, written here as `<your-strong-root-password>`

**⚠️ Save this password immediately** (Vaultwarden will manage it later, but note it down now)

**Action:**
1. Enter email + strong password
2. Click **Next**

---

#### 4.2.6: Installation Summary

```
┌──────────────────────────────────────────────────────────┐
│  Summary                                                 │
│                                                          │
│  Target Disk:    nvme0n1 (500.1 GB)                      │
│  File System:    ext4                                    │
│  Hostname:       homelab.yourdomain.com                  │
│  IP Address:     192.168.6.10/24                         │
│  Gateway:        192.168.6.1                             │
│  DNS:            192.168.6.1                             │
│  Email:          your-email@gmail.com                    │
│                                                          │
│  ⚠️  All data on nvme0n1 will be ERASED                 │
│                                                          │
│  [Install] [Cancel]                                      │
└──────────────────────────────────────────────────────────┘
```

**⚠️ This is your last chance to cancel before data is erased.**

**Verification checklist:**
- [ ] Disk: **nvme0n1** (your NVMe SSD)
- [ ] Hostname: **homelab.yourdomain.com**
- [ ] IP: **192.168.6.10/24**
- [ ] Gateway: **192.168.6.1** (OPNsense's OPT1 IP)

**Action:** Click **Install**

**Installation begins** → takes ~3–5 minutes (progress bar shows extraction + formatting)

---

### Step 4.3: Post-Installation Boot

> 💬 **In plain words:** Remove the USB stick and let the server start on its own for the first time.

#### 4.3.1: Wait for Installation to Complete

```
┌──────────────────────────────────────────────────────────┐
│  Installing Proxmox VE                                   │
│                                                          │
│  ▓▓▓▓▓▓▓▓▓▓▓▓░░░░░ 65%                                  │
│                                                          │
│  Extracting files...                                     │
└──────────────────────────────────────────────────────────┘
```

**Wait 3–5 minutes until:**
```
Installation complete!

Remove USB drive and press any key to reboot.
```

#### 4.3.2: Eject USB & Reboot

1. **Power off** the HP EliteDesk (via on-screen prompt or button)
2. **Remove the USB drive**
3. Power on the machine
4. Proxmox boots from NVMe (no more installer)

**Boot sequence:**
```
BIOS ↓
GRUB (Proxmox bootloader) ↓
Linux kernel loads ↓
Proxmox services start ↓
(takes ~1 minute after POST)

Ready for login!
```

---

### Step 4.4: First Login via Console

> 💬 **In plain words:** Log in on the server's own screen and keyboard and run a few quick checks: does it have an address, can it reach the internet, is it on the right disk.

> **Goal:** Verify Proxmox is running + initial system checks.

#### 4.4.1: Wait for Login Prompt

After boot completes (when you see):
```
Proxmox Virtual Environment 9.1-1
homelab login:
```

#### 4.4.2: Log in as Root

```
homelab login: root
Password: [the password you set in Step 4.2.5]
```

**Successful login shows:**
```
root@homelab:~#
```

#### 4.4.3: Verify Network Connectivity

```bash
# Test IP address assignment
ip addr show | grep 192.168

# Expected output:
# inet 192.168.6.10/24 brd 192.168.6.255 scope global ...

# Test DNS resolution
nslookup google.com

# Expected output:
# Server: 192.168.6.1
# Name: google.com
# Address: X.X.X.X
```

#### 4.4.4: Verify Proxmox Services

```bash
# Check Proxmox daemon status
systemctl status pveproxy

# Expected output:
# ● pveproxy.service - PVE API Proxy Server
#    Loaded: loaded
#    Active: active (running)
```

#### 4.4.5: Check NVMe Installation

```bash
# Verify disk is installed on correct drive
lsblk

# Expected output:
# NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
# nvme0n1     259:0    0 500.1G  0 disk
# ├─nvme0n1p1 259:1    0  1024M  0 part /boot/efi
# ├─nvme0n1p2 259:2    0  1024M  0 part /boot
# └─nvme0n1p3 259:3    0 497.1G  0 part /
```

#### 4.4.6: Verify Virtualization is Enabled

```bash
# Check for VMX support (Intel VT-x)
grep -o 'vmx' /proc/cpuinfo | head -1

# Expected output:
# vmx ✅

# If no output: VT-x is NOT enabled → go back to Step 2.2
```

#### 4.4.7: Verify `/etc/hosts` Entry

The installer automatically creates the correct `/etc/hosts` entry when you use an FQDN hostname. Verify:

```bash
cat /etc/hosts
```

**Expected:**
```
127.0.0.1 localhost.localdomain localhost
192.168.6.10 homelab.yourdomain.com homelab

::1     ip6-localhost ip6-loopback
...
```

> **If the entry is missing or wrong:** Edit manually with `nano /etc/hosts` and add:
> `192.168.6.10 homelab.yourdomain.com homelab`
> (Replace `192.168.6.10` with your actual Proxmox IP.)

**If everything shows ✅**, you can now access Proxmox via web UI.

---

### Step 4.5: Access Proxmox Web Dashboard

> 💬 **In plain words:** From now on you manage the server from a web browser on your laptop, so you rarely need to touch the server itself.

> **Goal:** Connect to Proxmox UI from your laptop to complete initial setup.

#### 4.5.1: From Your Laptop

1. Open a web browser (Firefox, Chrome, Edge, Safari)
2. Navigate to:
   ```
   https://192.168.6.10:8006
   ```

3. You'll see:
   ```
   ⚠️ Your connection is not private
   (Self-signed certificate warning)
   ```

   **This is normal.** Proxmox uses self-signed SSL certificates by default.

#### 4.5.2: Bypass Self-Signed Certificate Warning

**Firefox:**
1. Click **Advanced** (or similar)
2. Click **Accept the Risk and Continue**

**Chrome:**
1. Click **Advanced**
2. Click **Proceed to 192.168.6.10 (unsafe)**

#### 4.5.3: Proxmox Login Page

```
┌──────────────────────────────────────┐
│  Proxmox Virtual Environment         │
│                                      │
│  Username:  [root]                   │
│  Password:  [••••••••••••]           │
│  Realm:     [PAM]                    │
│                                      │
│  [Login]                             │
└──────────────────────────────────────┘
```

**Action:**
- Username: `root`
- Password: (the one you set in Step 4.2.5)
- Realm: `PAM` (keep as default)
- Click **Login**

#### 4.5.4: Proxmox Dashboard Appears

```
┌─────────────────────────────────────────────────────────┐
│  Proxmox Virtual Environment                            │
│                                                         │
│  Left Sidebar:                                          │
│  ├─ homelab (cluster)                                   │
│  │  ├─ homelab (node)                                   │
│  │  │  ├─ Summary                                       │
│  │  │  ├─ Nodes                                         │
│  │  │  ├─ Storage                                       │
│  │  │  └─ ...                                           │
│  ├─ Datacenter                                          │
│  └─ Help                                                │
│                                                         │
│  Center pane: System stats                              │
│  - CPU: 6C/6T @ 3.0GHz                                  │
│  - RAM: 16 GB                                           │
│  - Disk: 500 GB NVMe                                    │
│                                                         │
│  ✅ Welcome to Proxmox!                                 │
└─────────────────────────────────────────────────────────┘
```

**Congratulations! Proxmox is installed and accessible.** ✅

---

### Step 4.6: Update Proxmox & Remove Subscription Notice

> 💬 **In plain words:** Install the latest fixes, switch to the free update channel, and hide the "no subscription" reminder.

> **Goal:** Install security updates + remove the "no subscription" warning from the dashboard.

#### 4.6.1: Update Package Lists

Click **Nodes** → **homelab** → **Shell** (in the right panel)

A terminal window opens. Type:

```bash
apt update
```

Output shows package lists being downloaded (~1 minute)

#### 4.6.2: Install System Updates

```bash
apt dist-upgrade -y
```

Output shows kernel + system packages being updated (~2–5 minutes depending on pending updates)

#### 4.6.3: Disable Subscription-Only Repositories

Proxmox VE 9 ships with **two** enterprise-only repos that both require a paid subscription — the PVE repo and the Ceph repo. Both cause `401 Unauthorized` errors on `apt update` if you don't have a subscription.

**Easiest method — Proxmox Web UI:**
1. In Proxmox web UI → **Nodes** → **homelab** → **Updates** → **Repositories**
2. Click `pve-enterprise` → **Disable**
3. Click `ceph-enterprise` → **Disable**

**CLI method — overwrite both files with correct content:**

```bash
cat > /etc/apt/sources.list.d/pve-entreprise.sources << 'EOF'
Types: deb
URIs: https://enterprise.proxmox.com/debian/pve
Suites: trixie
Components: pve-enterprise
Enabled: no
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF

cat > /etc/apt/sources.list.d/ceph.sources << 'EOF'
Types: deb
URIs: https://enterprise.proxmox.com/debian/ceph-squid
Suites: trixie
Components: enterprise
Enabled: no
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
```

> **Note the spelling:** Proxmox uses the French spelling `pve-entreprise.sources` — not `pve-enterprise`. The *content* inside the file still uses `pve-enterprise` as the component name.

> **Why overwrite instead of sed?** deb822 `.sources` files are stanza-based and easy to corrupt with incremental edits. Overwriting with known-good content is idempotent and safe to re-run.

**Verify both are disabled:**
```bash
grep 'Enabled' /etc/apt/sources.list.d/pve-entreprise.sources /etc/apt/sources.list.d/ceph.sources
```

Expected output:
```
/etc/apt/sources.list.d/pve-entreprise.sources:Enabled: no
/etc/apt/sources.list.d/ceph.sources:Enabled: no
```

#### 4.6.4: Add No-Subscription Repository

Add the free community repository (Proxmox VE 9 / Debian 13 Trixie):

```bash
cat > /etc/apt/sources.list.d/pve-no-subscription.sources << 'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
```

> **Note:** Proxmox VE 9 is based on Debian 13 (Trixie). Earlier versions used `bullseye` or `bookworm`. Always verify the suite name at proxmox.com/wiki.

#### 4.6.5: Update Again

```bash
apt update
```

(Slower this time — fetching from Proxmox community repo)

#### 4.6.6: Remove Subscription Warning

The warning is a JavaScript check in the web UI. First, find the exact line in your installed version:

```bash
python3 - << 'EOF'
f = '/usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js'
for i, line in enumerate(open(f), 1):
    if 'active' in line.lower() and ('status' in line.lower() or 'subscription' in line.lower()):
        print(f"Line {i}: {line.rstrip()[:200]}")
EOF
```

This prints the relevant line(s). Then patch using the exact text found:

```bash
python3 - << 'EOF'
import re, shutil, os
f = '/usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js'
bak = f + '.bak'
# Always patch from the original backup so the script is safe to re-run
src = bak if os.path.exists(bak) else f
if not os.path.exists(bak):
    shutil.copy(f, bak)
txt = open(src).read()

# Covers all known PVE 7/8/9 variants (full null-check chain, standalone
# res.data.status check, and the older data.status form — with or without
# spaces / toLowerCase()).
patched = re.sub(
    r"(?:"
    r"res\s*===\s*null\s*\|\|\s*res\s*===\s*undefined\s*\|\|\s*!res\s*\|\|\s*res\.data\.status\.toLowerCase\(\)\s*!==\s*'active'"
    r"|res\.data\.status\.toLowerCase\(\)\s*!==\s*'active'"
    r"|res\.data\.status\s*!==\s*'active'"
    r"|data\.status\s*!==\s*'Active'"
    r"|data\.status\s*!==\s*'active'"
    r")",
    'false',
    txt
)

remaining = patched.count("!== 'active'") + patched.count("!== 'Active'")
open(f, 'w').write(patched)
print(f"Remaining: {remaining}")
EOF
```

Expected output:
```
Remaining: 0
```

> If `Remaining` is still non-zero, run the diagnostic above and share the printed line — there is a new pattern variant in your version that needs to be added.

#### 4.6.7: Restart Web UI Service

```bash
systemctl restart pveproxy
```

**Close your browser tab** and wait 10 seconds.

#### 4.6.8: Refresh Proxmox Dashboard

1. Go back to `https://192.168.6.10:8006`
2. Login again (credentials same as before)
3. ✅ Subscription warning is **gone**

---

### Step 4.7: Configure Proxmox Backup Storage

> 💬 **In plain words:** Make a temporary shelf for backups. It sits on the same disk, like a spare house key kept inside the house: handy, but not real protection. The real backup place comes in Phase 6.

> **Goal:** Set up a temporary local backup directory on NVMe so manual dumps have somewhere to go before the ZFS pool exists.
>
> ⚠️ **This is not a real backup:** it is on the same NVMe as the containers. The real target is the `tank-backups` storage on the ZFS pool, with a scheduled weekly job — set up in [Phase 6 Step 6.13](phase-6-core-services.md#step-613-backup-strategy) once the pool exists (design doc §14).

#### 4.7.1: Create Backup Directory

Back in the **Shell** (or open a new one), create a backup directory:

```bash
mkdir -p /var/lib/vz/dump/backups
chmod 700 /var/lib/vz/dump/backups
```

#### 4.7.2: Create Storage Configuration in Proxmox UI

1. In Proxmox web UI, left sidebar → **Datacenter** → **Storage**

2. Click **Add** → **Directory**

```
┌───────────────────────────────────────┐
│  Add Storage — Directory              │
│                                       │
│  ID:           [proxmox-local-backup] │
│  Directory:    [/var/lib/vz/dump]     │
│  Content:      [Disk image]           │
│                [VZDump backup file]   │
│  Nodes:        [homelab] (selected)   │
│  Disable:      [ ] (unchecked)        │
│                                       │
│  [Create]                             │
└───────────────────────────────────────┘
```

**Fill in:**
- **ID:** `proxmox-local-backup` (internal name)
- **Directory:** `/var/lib/vz/dump` (full path)
- **Content:** Check both:
  - ☑ Disk image
  - ☑ VZDump backup file
- **Nodes:** `homelab` should be checked

**Action:** Click **Create**

#### 4.7.3: Verify Storage is Available

Back in **Datacenter** → **Storage**, you should see:

```
┌─────────────────────────────────┐
│ Storage List                    │
├─────────────────────────────────┤
│ local         ext4   (system)   │
│ local-lvm     LVM    (VMs)      │
│ proxmox-local-backup DIR (✓)    │
└─────────────────────────────────┘
```

✅ Backup storage is ready.

---

### Step 4.8: Configure Networking for LXC Containers

> 💬 **In plain words:** Build the "corridor" (a network bridge) that connects every container to your network.

> **Goal:** Set up a bridge so LXC containers can connect to the server subnet (OPNsense OPT1).
> 
> **Key concept:** By default, Proxmox has `vmbr0` (VM bridge). We want LXCs on the server subnet (192.168.6.x), not isolated.

#### 4.8.1: Discover Your Physical Network Interface Name

Network interface names vary by hardware. **Never hardcode a name before checking.** Find yours first:

```bash
ip -brief link show | grep -vE '^(lo |vmbr|veth|fwbr|fwln|fwpr)'
```

**Example output:**
```
nic0             UP             c8:d9:d2:29:bc:a9
```

The first word is your NIC name. Common examples:
- `nic0` (Proxmox-renamed NIC — seen on HP EliteDesk 800 G4 with PVE 9)
- `eno1` (onboard NIC, older naming)
- `enp3s0` (PCI bus 3, slot 0)
- `eth0` (legacy naming)

**On HP EliteDesk 800 G4 with Proxmox VE 9, the name is typically `nic0`.**

> **If output is empty:** Your NIC is already enslaved to `vmbr0` (bridge is already configured). Verify with `bridge link` — if your NIC appears there, skip to Step 4.8.5.

> **Write this name down.** You'll use it in the next step.

#### 4.8.2: Understand Current Network Config

In Proxmox shell:

```bash
cat /etc/network/interfaces
```

Expected output (NIC name may differ):
```
auto lo
iface lo inet loopback

auto nic0            # ← your NIC name here
iface nic0 inet static
    address 192.168.6.10/24
    gateway 192.168.6.1

auto vmbr0
iface vmbr0 inet static
    address 192.168.6.10/24
    gateway 192.168.6.1
    bridge-ports none
    bridge-stp off
    bridge-fd 0
```

**Explanation:**
- `nic0` = physical Ethernet port (your name may differ)
- `vmbr0` = virtual bridge (VMs/LXCs connect here)
- Currently both have IP `192.168.6.10` (redundant — the installer did this)

#### 4.8.3: Fix Network Configuration

We need to move the IP from the physical port to the bridge, so containers can reach the server subnet.

> **⚠️ Replace `nic0` below with your actual NIC name from Step 4.8.1.**

**Recommended: Use Proxmox Web UI (safer, no SSH drop):**
1. In Proxmox web UI → **Nodes** → **homelab** → **Network**
2. Click `vmbr0` → **Edit**:
   - Set **Bridge ports** to your NIC name (e.g., `nic0`)
   - Keep IP: `192.168.6.10/24`, Gateway: `192.168.6.1`
3. Click `nic0` → **Edit** → change to `No IP address (manual)`
4. Click **Apply Configuration** (top of page)

**Alternative: CLI** (may briefly drop SSH):

```bash
# Replace nic0 with your actual NIC name from Step 4.8.1
NIC=nic0

cat > /etc/network/interfaces << EOF
auto lo
iface lo inet loopback

auto ${NIC}
iface ${NIC} inet manual

auto vmbr0
iface vmbr0 inet static
    address 192.168.6.10/24
    gateway 192.168.6.1
    dns-nameservers 192.168.6.1
    bridge-ports ${NIC}
    bridge-stp off
    bridge-fd 0
EOF
```

**Verify the file:**

```bash
cat /etc/network/interfaces
```

#### 4.8.4: Apply Network Changes

**If using CLI:**
```bash
ifreload -a
```

> Proxmox VE 9 uses `ifupdown2` by default (installed with Proxmox). `ifreload -a` applies changes live without a full restart — SSH connection stays up.

If `ifreload` is not available, use:
```bash
systemctl restart networking
```
(**This will drop SSH briefly.** Wait 10 seconds, then reconnect.)

#### 4.8.5: Verify Network Bridge

```bash
ip addr show vmbr0
```

Expected output:
```
4: vmbr0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500
    inet 192.168.6.10/24 brd 192.168.6.255 scope global vmbr0
```

```bash
bridge link
```

Should show your NIC (e.g., `nic0`) attached to `vmbr0`.

✅ Network bridge is active and ready for LXC containers.

---

### Step 4.9: Enable HTTPS Certificate (Optional but Recommended)

> 💬 **In plain words:** Give the server's web page an official ID badge (certificate), so your browser shows a padlock.

> **Goal:** Replace Proxmox's self-signed certificate with a Let's Encrypt certificate for `homelab.yourdomain.com`, so the dashboard opens at `https://homelab.yourdomain.com:8006` with no browser warning.
>
> **Optional:** skipping this step is fine. The self-signed certificate still encrypts the connection; you just click through the warning, as you did for OPNsense before [Phase 2 Step 2.9](phase-2-opnsense-installation.md#step-29-trusted-certificate-for-the-opnsense-web-ui-optional). If you skip it, nothing later in the guide depends on it.

**In plain language:** a certificate is a digital ID card that proves to your browser that it's really talking to `homelab.yourdomain.com`. Right now Proxmox shows a card it made itself, so the browser warns you. This step gets Proxmox a card from Let's Encrypt, a free issuer every browser trusts. *ACME* is the automatic process that requests and renews that card. *DNS-01* is how you prove you own the domain: Proxmox puts a temporary code in your domain's DNS at Cloudflare for Let's Encrypt to check. If these words are new, [Phase 2 Step 2.9](phase-2-opnsense-installation.md#step-29-trusted-certificate-for-the-opnsense-web-ui-optional) explains them with a story and a glossary (read that part even if you skipped the step).

**Why this works now, behind CGNAT and before Phase 5:**

- **Getting the certificate** uses the ACME **DNS-01** challenge: Proxmox puts a temporary TXT record in your Cloudflare zone through Cloudflare's API, and Let's Encrypt checks that record. No inbound port is opened and Let's Encrypt never connects to your server, so CGNAT does not matter. Port 80 is needed only for the `standalone` (HTTP) plugin, which this guide does not use ([Proxmox VE — Certificate Management](https://pve.proxmox.com/wiki/Certificate_Management)). Your domain has been on Cloudflare since [Phase 2 Step 2.8](phase-2-opnsense-installation.md#step-28-move-your-domains-dns-to-cloudflare).
- **Using the certificate** needs `homelab.yourdomain.com` to resolve to `192.168.6.10` on your network. That is a host override in **OPNsense Unbound**, which has existed since Phase 2. Phase 5 puts all host overrides there too ([Phase 5 Step 5.6.2](phase-5-network-services.md#562-configure-local-dns-overrides-in-opnsense)), so there is no reason to wait for it.

**What you need:**

- The Proxmox host's FQDN, set in the installer (Step 4.2): `homelab.yourdomain.com`
- Access to your Cloudflare dashboard
- An email address for the Let's Encrypt account (its contact address)

> **Two trade-offs to know about:**
> 1. **The Cloudflare token lives on the Proxmox host.** Anyone with root on Proxmox can read it and change your domain's DNS records. Scope it to DNS edits on this one zone (Step 4.9.1) so it cannot do anything else in your Cloudflare account.
> 2. **The hostname becomes public.** Every publicly trusted certificate is logged in public Certificate Transparency logs, so `homelab.yourdomain.com` becomes visible to anyone searching those logs. The private IP is not in the certificate. If you don't want the name to be public, skip this step.

> **Commands vs web UI:** the steps below use the `pvenode` command in the Proxmox **Shell**, because its syntax is documented in [pvenode(1)](https://pve.proxmox.com/pve-docs/pvenode.1.html). The same settings exist in the web UI: the ACME account and DNS plugin under **Datacenter** → **ACME**, and the domain and the order under the node → **Certificates** ([Certificate Management](https://pve.proxmox.com/wiki/Certificate_Management)). The exact button labels in those panels are not confirmed in the pages read.

#### 4.9.1: Create a Scoped Cloudflare API Token

Steps follow Cloudflare's [Create API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) page. This creates a **user token**; Cloudflare also offers account-owned tokens, which this guide doesn't need. If you did [Phase 2 Step 2.9](phase-2-opnsense-installation.md#step-29-trusted-certificate-for-the-opnsense-web-ui-optional), create a **new** token here rather than reusing OPNsense's, so each can be revoked alone.

1. Open the API tokens page in the Cloudflare dashboard. Depending on which dashboard layout you see:
   - **Settings layout:** profile icon → **Settings** → **User settings** → **API credentials** → **API tokens**
   - **Classic layout:** **My Profile** → **API Tokens**
2. Click **Create token**.
3. **Token name:** something that says what it is for, e.g. `proxmox-acme-homelab`.
4. Next to the **Edit zone DNS** template, click **Use template**. It sets the permission to **Zone** → **DNS** → **Edit**.
5. Under **Zone Resources**, choose **Include** → **Specific zone** → `yourdomain.com`. Do not pick "All zones".
6. Optional restrictions:
   - **Client IP address filtering:** leave empty. Your public IP behind CGNAT is shared and can change, so filtering on it would break renewals.
   - **Token expiration:** leaving **No expiration** is simplest. If you set one, renewals start failing silently once the token expires, so put a reminder in your calendar to replace it before then (see the troubleshooting entry for `pvenode acme cert order` on how to update the plugin).
7. Click **Continue to summary**, check the **Token Summary**, then click **Create token**.
8. Copy the token **now**: Cloudflare shows it only once. Store it in your password manager.
9. Optional, from your laptop: check that the token works:
   ```bash
   curl "https://api.cloudflare.com/client/v4/user/tokens/verify" \
     --header "Authorization: Bearer <API_TOKEN>"
   # Expect "success": true and "status": "active"
   ```
   Running this puts the token in your shell history. Clear that line afterwards, or skip this check and rely on Step 4.9.5.
10. Copy the **Zone ID**: **Domains** → select `yourdomain.com` → on its **Overview** page, scroll down to the **API** section → copy button next to **Zone ID** ([Find account and zone IDs](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/)).

The minimum permission for the acme.sh Cloudflare plugin (which Proxmox reuses) is **Zone → DNS → Edit** on the zones it manages. The global API key also works but is not recommended ([acme.sh — DNS API, Cloudflare](https://github.com/acmesh-official/acme.sh/wiki/dnsapi)).

#### 4.9.2: Add the Host Override in OPNsense

1. Log into OPNsense at `https://router.yourdomain.com`
2. **Services** → **Unbound DNS** → **Overrides**. In the host overrides list, click **+** to add an entry.
3. Fill in:
   - **Host:** `homelab` (the name without the domain)
   - **Domain:** `yourdomain.com`
   - **Type:** `A` (IPv4)
   - **IP:** `192.168.6.10`
   - **Description:** `Proxmox management`
4. **Save**, then **Apply** so Unbound reloads with the new entry.

The menu and field names come from [OPNsense — Unbound DNS, Overrides](https://docs.opnsense.org/manual/unbound.html) (the page OPNsense 26.7 uses; older guides call this "Services → DNS Resolver → Host Overrides"). The docs don't name the add, save and apply buttons, so the labels above may differ slightly on your screen.

This is the same `homelab` row that [Phase 5 Step 5.6.2](phase-5-network-services.md#562-configure-local-dns-overrides-in-opnsense) lists. If you add it here, skip that row in Phase 5.

**Verify from your laptop:**
```bash
nslookup homelab.yourdomain.com 192.168.5.1
# Should return 192.168.6.10
```

> **Over Tailscale:** if you set the tailnet's global nameserver to OPNsense ([Phase 2 Step 2.7.9](phase-2-opnsense-installation.md#279-configure-dns-in-tailscale-admin-extends-ad-blocking-to-tailscale-clients)), the name also resolves on your devices away from home.

#### 4.9.3: Register the Let's Encrypt Account

In the Proxmox **Shell**:

```bash
pvenode acme account register default you@example.com
```

When asked for the directory, choose **0** (`Let's Encrypt V2`, production). Then accept the Terms of Service with `y`.

> **Already have a Let's Encrypt account on OPNsense (Phase 2 Step 2.9)? Register a new one here anyway.** An ACME account is a key pair created on the machine that registers it; Let's Encrypt keeps only the public half, and there is no login to share. Reusing OPNsense's account would mean copying its private key (`account.key` under `/var/etc/acme-client/accounts/`) onto Proxmox, so a break-in on either machine would expose both. A second account is free and can use the same email. The weekly limit on certificates per domain applies however many accounts you have ([Let's Encrypt — Rate Limits](https://letsencrypt.org/docs/rate-limits/)), so sharing an account wouldn't buy anything. Same idea as the separate Cloudflare token in Step 4.9.1.

> **No expiry emails.** Let's Encrypt stopped sending certificate expiration emails on 2025-06-04 ([Let's Encrypt — Ending Support for Expiration Notification Emails](https://letsencrypt.org/2025/01/22/ending-expiration-emails/)). If renewal ever fails (an expired or revoked Cloudflare token, for example), nothing will warn you by email. Re-run the `openssl` check in Step 4.9.6 now and then; `notAfter` should never be less than about 30 days away. Let's Encrypt lists other monitoring options on its [monitoring options](https://letsencrypt.org/docs/monitoring-options/) page.

##### Production or staging?

Let's Encrypt runs two separate environments. The `pvenode` prompt calls them **0** and **1**:

| | **Production** (choice 0) | **Staging** (choice 1) |
|---|---|---|
| ACME directory | `https://acme-v02.api.letsencrypt.org/directory` | `https://acme-staging-v02.api.letsencrypt.org/directory` |
| Certificate trusted by browsers? | ✅ yes | ❌ no: issued by roots such as "(STAGING) Pretend Pear X1" that no browser trusts |
| Failed validations allowed, per name per account | 5 per hour | 200 per hour |
| Certificates per registered domain (all accounts together) | 50 per 7 days | effectively unlimited |
| Use it for | the real certificate | testing the DNS plugin and token without using up production limits |

Sources: [Let's Encrypt — Staging Environment](https://letsencrypt.org/docs/staging-environment/), [Let's Encrypt — Rate Limits](https://letsencrypt.org/docs/rate-limits/). Proxmox also suggests staging for experiments ([Certificate Management](https://pve.proxmox.com/wiki/Certificate_Management)).

**Accounts don't cross over.** Let's Encrypt says accounts are scoped to each environment, so a staging account can't order production certificates and the other way round. That's why testing needs its own account name, such as `staging`, next to `default`.

**Same email for both? Yes.** Each account is its own key pair, and the email is only contact information. Nothing in Let's Encrypt's docs asks for a different address per account or per environment, so use the same one for `default`, `staging` and OPNsense's account.

**Which to use:**
- **One certificate, configured once (this guide):** go straight to production. Five failed attempts per hour is plenty if the token and Zone ID are right.
- **Production keeps failing at DNS validation:** switch to staging while you debug, so retries don't hit the hourly limit, then switch back.

**Testing on staging first, then switching:**

```bash
# 1. Register a staging account (choose 1 at the directory prompt)
pvenode acme account register staging you@example.com

# 2. After Step 4.9.4, order with the staging account instead of default
pvenode config set --acme account=staging --acmedomain0 homelab.yourdomain.com,plugin=cloudflare
pvenode acme cert order

# 3. Check the issuer: it should start with "(STAGING)". That proves the plugin and token work.
openssl x509 -in /etc/pve/local/pveproxy-ssl.pem -noout -issuer

# 4. Switch to the production account and order the real certificate
pvenode config set --acme account=default --acmedomain0 homelab.yourdomain.com,plugin=cloudflare
pvenode acme cert order --force
```

`--force` lets the order replace the staging certificate already installed. Once the production certificate is in, you can remove the test account with `pvenode acme account deactivate staging`.

#### 4.9.4: Add the Cloudflare DNS Plugin

Write the credentials to a temporary file, one `KEY=VALUE` pair per line (the variable names come from the [acme.sh Cloudflare section](https://github.com/acmesh-official/acme.sh/wiki/dnsapi)):

```bash
umask 077
cat > /root/cf-acme.txt << 'EOF'
CF_Token=PASTE_YOUR_TOKEN_HERE
CF_Zone_ID=PASTE_YOUR_ZONE_ID_HERE
EOF
```

Add the plugin, then delete the temporary file:

```bash
pvenode acme plugin add dns cloudflare --api cf --data /root/cf-acme.txt
rm /root/cf-acme.txt
```

- `dns` is the challenge type, `cloudflare` is the plugin's name (your choice), and `cf` is the Cloudflare API provider ([pvenode(1)](https://pve.proxmox.com/pve-docs/pvenode.1.html)).
- Proxmox stores the plugin settings in `/etc/pve/priv/acme/plugins.cfg` ([Certificate Management](https://pve.proxmox.com/wiki/Certificate_Management)), so the temporary file is no longer needed.
- The default validation delay is 30 seconds (the wait between creating the TXT record and asking Let's Encrypt to check it). If validation fails because the record isn't visible yet, raise it with `pvenode acme plugin set cloudflare --validation-delay 120`.

#### 4.9.5: Set the Domain and Order the Certificate

```bash
pvenode config set --acme account=default --acmedomain0 homelab.yourdomain.com,plugin=cloudflare
pvenode acme cert order
```

On success, the output ends with `Setting pveproxy certificate and key`, `Restarting pveproxy` and `Task OK`. The web UI restarts with the new certificate, so reload your browser tab.

#### 4.9.6: Verify the Certificate and Auto-Renewal

1. Open `https://homelab.yourdomain.com:8006`. There should be no warning, and the padlock should show a certificate issued by Let's Encrypt.
2. Or check from your laptop:
   ```bash
   echo | openssl s_client -connect homelab.yourdomain.com:8006 -servername homelab.yourdomain.com 2>/dev/null | openssl x509 -noout -subject -issuer -dates
   # issuer should name Let's Encrypt; notAfter is about 90 days away
   ```
3. Check that the renewal timer is active:
   ```bash
   systemctl list-timers pve-daily-update.timer
   ```

Renewal is automatic: `pve-daily-update.service` renews the certificate when it has expired or will expire within 30 days ([Certificate Management](https://pve.proxmox.com/wiki/Certificate_Management)). Nothing else to schedule.

> **Use the name, not the IP.** The certificate is for `homelab.yourdomain.com`, so `https://192.168.6.10:8006` will now show a name-mismatch warning. Both still reach the same dashboard. If DNS is broken (e.g. OPNsense is down), the IP is your fallback: click through the warning.

✅ Proxmox web UI has a trusted certificate that renews itself.

#### 4.9.7: Drop the `:8006` From the Address (Optional)

> **Goal:** open the dashboard at `https://homelab.yourdomain.com`, with no port.
>
> Browsers use port 443 for `https://` by default, but the Proxmox web server listens only on 8006. Its settings file (`/etc/default/pveproxy`) has options for the listen address, allowed clients and TLS, and no port option ([pveproxy(8)](https://pve.proxmox.com/pve-docs/pveproxy.8.html)). So this step adds one firewall rule on the host that sends connections for port 443 to 8006.

**Why a redirect on the host, not a route in Traefik:** Traefik's address (`192.168.6.100:443`) is the one Tailscale address family members are allowed to reach ([Phase 8 Step 8.7.3](phase-8-remote-access.md#873-access-control-lists-acls--baseline)). The ACL only sees addresses and ports, not hostnames, so putting Proxmox behind Traefik would show its login page to every family device. The redirect keeps Proxmox on its own address (`192.168.6.10`), which family has no rule for on any port, so they stay blocked before any login page.

**1. Check that `iptables` is installed:**

```bash
command -v iptables || apt install -y iptables
```

**2. Add the rule now:**

```bash
iptables -t nat -C PREROUTING -i vmbr0 -d 192.168.6.10 -p tcp --dport 443 -j REDIRECT --to-ports 8006 2>/dev/null \
  || iptables -t nat -A PREROUTING -i vmbr0 -d 192.168.6.10 -p tcp --dport 443 -j REDIRECT --to-ports 8006
```

- `-C` checks whether the rule already exists, so running this twice does not add a duplicate.
- **`-d 192.168.6.10` matters.** Your containers' traffic also crosses `vmbr0`, including connections to Traefik on `192.168.6.100:443`. Limiting the rule to the host's own address keeps it from catching that traffic. Don't leave it out.
- Port 8006 keeps working as before. The redirect only adds 443.

**3. Make it survive reboots.** The rule above is lost on reboot. Add it to the `vmbr0` section of `/etc/network/interfaces`, the same `post-up`/`post-down` pattern Proxmox's docs use for NAT rules ([Network Configuration — Masquerading](https://pve.proxmox.com/wiki/Network_Configuration)):

```bash
nano /etc/network/interfaces
```

Add the last two lines to the end of the `iface vmbr0` block (keep your own NIC name on `bridge-ports`):

```
iface vmbr0 inet static
    address 192.168.6.10/24
    gateway 192.168.6.1
    dns-nameservers 192.168.6.1
    bridge-ports nic0
    bridge-stp off
    bridge-fd 0
    post-up   iptables -t nat -C PREROUTING -i vmbr0 -d 192.168.6.10 -p tcp --dport 443 -j REDIRECT --to-ports 8006 2>/dev/null || iptables -t nat -A PREROUTING -i vmbr0 -d 192.168.6.10 -p tcp --dport 443 -j REDIRECT --to-ports 8006
    post-down iptables -t nat -D PREROUTING -i vmbr0 -d 192.168.6.10 -p tcp --dport 443 -j REDIRECT --to-ports 8006 2>/dev/null || true
```

Save. You don't need `ifreload -a` now, because the rule from point 2 is already active. The new lines take effect at the next boot.

**4. Verify:**

```bash
# On Proxmox — the rule is listed once
iptables -t nat -S PREROUTING | grep 8006

# From your laptop — should show the Let's Encrypt issuer, same as Step 4.9.6
echo | openssl s_client -connect homelab.yourdomain.com:443 -servername homelab.yourdomain.com 2>/dev/null | openssl x509 -noout -issuer
```

Then open `https://homelab.yourdomain.com` in the browser: the Proxmox login page, no warning. Reboot once when convenient and check again, to confirm the `post-up` line works.

> **Limits of this step:**
> - **Plain `http://` still doesn't work.** Nothing answers on port 80, so type `https://` (or bookmark it).
> - **The Proxmox firewall is off by default** ([Proxmox VE Firewall](https://pve.proxmox.com/pve-docs/chapter-pve-firewall.html)). If you turn it on later: the redirect happens before the firewall's input rules run, so those rules should see port 8006, not 443 (my reading of how `REDIRECT` works, not stated in Proxmox's docs). Proxmox's docs don't say whether the classic `pve-firewall` service leaves hand-added `nat` rules alone; the newer nftables `proxmox-firewall` says it only touches its own tables. After turning either on, run the `iptables -t nat -S` check above again.

✅ Proxmox dashboard opens at `https://homelab.yourdomain.com`, and stays owner-only.

---

### Step 4.10: Proxmox CLI Essentials

> 💬 **In plain words:** Learn a few typed commands that do the same jobs as the mouse clicks. Handy later for automation.

> **Goal:** Learn basic Proxmox commands for managing LXCs from the terminal (useful for automation later).

#### 4.10.1: List All Containers & VMs

```bash
pct list      # LXC containers
qm list       # QEMU VMs
```

#### 4.10.2: Get Detailed Container Info

```bash
pct status <container-id>
pct config <container-id>
```

#### 4.10.3: Start/Stop/Restart Container

```bash
pct start 100     # Start container 100
pct stop 100      # Stop container 100
pct reboot 100    # Reboot container 100
```

#### 4.10.4: Enter Container Shell

```bash
pct enter 100     # Enter container 100 as root
# Type 'exit' to leave
```

#### 4.10.5: View Container Logs

```bash
journalctl -u pve-container@100 -f
```

#### 4.10.6: Backup a Container

```bash
vzdump 100 --compress gzip --storage proxmox-local-backup    # interim: same NVMe as the guest
```

This is a one-off manual dump. After the ZFS pool exists, use the scheduled job and the `tank-backups` target in [Phase 6 Step 6.13](phase-6-core-services.md#step-613-backup-strategy).

#### 4.10.7: Destroy a Container (Careful!)

```bash
pct destroy 100 --purge
```

---

## Testing & Verification Checklist

After completing all Phase 4 steps, verify:

```
[ ] Proxmox boots without USB drive
[ ] Proxmox web UI accessible at https://192.168.6.10:8006
[ ] Login with root works
[ ] No "subscription" warning banner (removed in Step 4.6.6)
[ ] apt update runs without errors
[ ] lsblk shows NVMe correctly (nvme0n1 with 3 partitions)
[ ] VT-x confirmed: grep -o vmx /proc/cpuinfo | head -1 shows "vmx"
[ ] /etc/hosts has: 192.168.6.10 homelab.yourdomain.com homelab
[ ] vmbr0 bridge has IP 192.168.6.10/24
[ ] bridge link shows NIC attached to vmbr0
[ ] Backup storage visible in Datacenter → Storage
[ ] System time correct (Jakarta timezone)
[ ] (If you did Step 4.9) nslookup homelab.yourdomain.com 192.168.5.1 returns 192.168.6.10
[ ] (If you did Step 4.9) https://homelab.yourdomain.com:8006 opens with no certificate warning
[ ] (If you did Step 4.9) systemctl list-timers pve-daily-update.timer shows the timer scheduled
[ ] (If you did Step 4.9.7) https://homelab.yourdomain.com (no port) opens the dashboard, also after a reboot
```

---

## Troubleshooting

### Problem: "No bootable device found"

**Cause:** BIOS not seeing USB, or USB not flashed correctly

**Solutions:**
1. Re-flash USB with Balena Etcher (use a different USB if possible)
2. In BIOS → Boot Options → check USB is listed
3. Try different USB port (rear USB ports are more reliable)
4. Try **Legacy Boot** mode (disable Secure Boot in BIOS)

---

### Problem: Proxmox web UI not accessible after install

**Cause:** Network misconfiguration during install

**Solutions:**
1. Console login → `ip addr show` → verify IP is 192.168.6.10
2. If wrong IP: `nano /etc/network/interfaces` → fix → `ifreload -a`
3. Verify OPNsense DHCP range doesn't conflict (192.168.6.10 should be outside DHCP pool)
4. Check OPNsense firewall — the OPT1 rule (Phase 2 Step 2.6.3) should allow all outbound traffic

---

### Problem: "subscription" warning still shows after Step 4.6.6

**Cause:** The `sed` command silently fails due to bash treating `!` as history expansion inside double quotes. The JS file is unmodified.

**Solution — use python3 instead:**
```bash
python3 - << 'EOF'
import re, shutil, os
f = '/usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js'
bak = f + '.bak'
src = bak if os.path.exists(bak) else f
if not os.path.exists(bak):
    shutil.copy(f, bak)
txt = open(src).read()
patched = re.sub(
    r"(?:"
    r"res\s*===\s*null\s*\|\|\s*res\s*===\s*undefined\s*\|\|\s*!res\s*\|\|\s*res\.data\.status\.toLowerCase\(\)\s*!==\s*'active'"
    r"|res\.data\.status\.toLowerCase\(\)\s*!==\s*'active'"
    r"|res\.data\.status\s*!==\s*'active'"
    r"|data\.status\s*!==\s*'Active'"
    r"|data\.status\s*!==\s*'active'"
    r")",
    'false', txt
)
remaining = patched.count("!== 'active'") + patched.count("!== 'Active'")
open(f, 'w').write(patched)
print(f"Remaining: {remaining}")
EOF
systemctl restart pveproxy
```

---

### Problem: `apt update` fails with `401 Unauthorized` or `Malformed stanza` from enterprise.proxmox.com

**Cause:** Proxmox ships with two enterprise-only repos (`pve-entreprise.sources` and `ceph.sources`) enabled by default. Previous attempts to disable them with `echo >>` or `sed` may have also left the files in a corrupted state.

**Solution — overwrite both files with known-good content:**
```bash
cat > /etc/apt/sources.list.d/pve-entreprise.sources << 'EOF'
Types: deb
URIs: https://enterprise.proxmox.com/debian/pve
Suites: trixie
Components: pve-enterprise
Enabled: no
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF

cat > /etc/apt/sources.list.d/ceph.sources << 'EOF'
Types: deb
URIs: https://enterprise.proxmox.com/debian/ceph-squid
Suites: trixie
Components: enterprise
Enabled: no
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF

apt update
```

---

### Problem: `apt update` fails with GPG error

**Cause:** Missing Proxmox archive keyring

**Solutions:**
```bash
# Download and install the keyring
wget https://enterprise.proxmox.com/debian/proxmox-release-bookworm.gpg -O /usr/share/keyrings/proxmox-archive-keyring.gpg
apt update
```

---

### Problem: `pvenode acme cert order` fails during DNS validation

**Cause:** Cloudflare refused the API call (wrong token, wrong Zone ID, or a token without DNS edit rights on this zone), or Let's Encrypt checked before the TXT record was visible.

**Solutions:**
1. Re-check the token in Cloudflare → **API Tokens**: it must have Zone → DNS → Edit on `yourdomain.com` and must not be expired or IP-restricted to another address.
2. Re-check the Zone ID on the domain's **Overview** page.
3. Fix the credentials in place: write a corrected `/root/cf-acme.txt` as in Step 4.9.4, then `pvenode acme plugin set cloudflare --data /root/cf-acme.txt` and `rm /root/cf-acme.txt`. To start over instead: `pvenode acme plugin remove cloudflare`, then repeat Step 4.9.4 ([pvenode(1)](https://pve.proxmox.com/pve-docs/pvenode.1.html)).
4. If the error says the TXT record was not found, raise the delay: `pvenode acme plugin set cloudflare --validation-delay 120`, then order again.
5. Read the full task log: Proxmox web UI → the node → **Tasks** (bottom panel) → the failed ACME task.

---

### Problem: Browser still shows a certificate warning after Step 4.9

**Cause:** You are opening the IP (`192.168.6.10`) instead of the name, or the name doesn't resolve to the server on your network.

**Solutions:**
1. Open `https://homelab.yourdomain.com:8006`, not the IP.
2. Run `nslookup homelab.yourdomain.com 192.168.5.1`. If it doesn't return `192.168.6.10`, check the OPNsense host override (Step 4.9.2) and click **Apply Changes**.
3. If `nslookup` is right but the browser still goes elsewhere, your laptop may not be using OPNsense for DNS (manual DNS, a VPN, or browser DNS-over-HTTPS). Check the laptop's DNS settings.
4. Run the `openssl s_client` check from Step 4.9.6. If the issuer is not Let's Encrypt, the order did not complete; run `pvenode acme cert order` again and read its output.

---

### Problem: `https://homelab.yourdomain.com` (no port) doesn't load after Step 4.9.7

**Cause:** the redirect rule is missing (lost at reboot, or the `post-up` line has a typo), or you are testing from the wrong place.

**Solutions:**
1. On Proxmox: `iptables -t nat -S PREROUTING | grep 8006`. If nothing is listed, run the command from Step 4.9.7 point 2 again, then check the `post-up` line in `/etc/network/interfaces` for typos.
2. Test from your laptop, not from the Proxmox shell. The rule only catches connections arriving on `vmbr0`; connections the host makes to itself don't pass through it.
3. Check that the name resolves to `192.168.6.10` (`nslookup homelab.yourdomain.com 192.168.5.1`). If it points somewhere else, the rule's `-d 192.168.6.10` never matches.
4. `https://homelab.yourdomain.com:8006` should still work. If it doesn't, the problem is Proxmox itself, not the redirect: see "Proxmox web UI not accessible after install" above.

---

### Problem: NVMe not detected during Proxmox install

**Cause:** NVMe not seated properly, or M.2 slot issue

**Solutions:**
1. Power off → open HP EliteDesk → reseat NVMe in M.2 slot
2. Check BIOS → Storage → verify M.2 controller is enabled
3. Try BIOS update (HP EliteDesk 800 G4 BIOS updates available on HP support site)

---

## Next Steps

**Phase 4 complete!** Proxmox VE is running and ready for containers.

**Phase 5 — Network Services:**
- Generate SSH keys and add to Proxmox
- Download the Debian 13 LXC template
- Create CT100 (network-svc, 192.168.6.100) — for Traefik
- Create CT101 (core-svc, 192.168.6.101) — for all Docker services
- Configure OPNsense DNS + host overrides for `*.yourdomain.com` internal subdomains (split-DNS)
- Install Traefik via Docker

See: [phase-5-network-services.md](phase-5-network-services.md)

---

*Last updated: 2026-12-21*
*Based on: HP EliteDesk 800 G4 SFF (i5-8500, 16GB DDR4, 500GB NVMe WD Blue SN570)*
*Proxmox VE 9.1-1 on Debian 13 Trixie*
*Hostname: homelab.yourdomain.com (short: homelab)*
*Network: OPNsense OPT1 (192.168.6.1) → Proxmox (192.168.6.10)*

---

## Changelog

| Date | Change |
|---|---|
| 2026-05-01 | Initial Phase 1 (Proxmox Installation) guide written. |
| 2026-05-02 | Replaced Nginx Proxy Manager with Traefik in the service configuration section. |
| 2026-09-29 | Renumbered from Phase 1 to Phase 2 (file renamed `phase-1-proxmox-installation.md` → `phase-2-proxmox-installation.md`). |
| 2026-10-19 | Renumbered from Phase 2 to Phase 4 (file renamed `phase-2-proxmox-installation.md` → `phase-4-proxmox-installation.md`) to make room for the new Phase 1 (Hardware Selection); step numbers, cross-references and anchors updated, no other content changes. |
| 2026-10-19 | Marked the NVMe backup directory and the manual `vzdump` example as interim (same disk as the guests) and pointed to the scheduled `tank-backups` job in Phase 6 Step 6.12. |
| 2026-10-19 | Proxmox host DNS is now OPNsense (`192.168.6.1`) instead of Google Public DNS (installer fields, test output, `/etc/network/interfaces`); added a check that Unbound answers on the server's subnet. |
| 2026-10-19 | Moved the Proxmox host to the OPT1 subnet: address `192.168.6.10/24`, gateway `192.168.6.1` (OPNsense's OPT1 address) in the installer, the test output, `/etc/hosts` and `/etc/network/interfaces`. |
| 2026-10-19 | Replaced the realistic example root password with a placeholder. |
| 2026-12-18 | Step 4.9 is now a real, optional step instead of "skip until after Phase 5" (no later phase came back to it): Let's Encrypt certificate for the web UI by ACME DNS-01 with the Cloudflare plugin and a zone-scoped token, the `homelab` host override in OPNsense Unbound, verification and auto-renewal; added checklist and troubleshooting entries; the installer table's stale "Phase 2.9" reference now points to Step 4.9. |
| 2026-12-18 | Added optional Step 4.9.7: redirect port 443 to 8006 on the Proxmox host (limited to `192.168.6.10`, persisted with `post-up`/`post-down` in `/etc/network/interfaces`) so the dashboard opens without `:8006`, kept on the host rather than in Traefik so the Phase 7 family ACL still blocks it; added a checklist line and a troubleshooting entry. |
| 2026-12-18 | Step 4.9.1 rewritten to follow Cloudflare's Create API token page (both dashboard layouts, token name, Edit zone DNS template, zone scope, IP filtering and expiration advice, Continue to summary, optional verify call, Zone ID location from Cloudflare's docs); Step 4.9.3 no longer says Let's Encrypt sends expiry emails (it stopped on 2025-06-04) and suggests checking the certificate's dates instead. |
| 2026-12-18 | Step 4.9.2 uses the current OPNsense menu (Services → Unbound DNS → Overrides) instead of the old "DNS Resolver → Host Overrides" path, with the documented fields (Host, Domain, Type, IP, Description). |
| 2026-12-20 | The OPNsense web UI address is now `https://router.yourdomain.com` (set up in Phase 2 Step 2.9) instead of `https://192.168.5.1`; DNS server, ping and ACL references keep the IP. |
| 2026-12-20 | Step 4.9.3: note on why Proxmox registers its own Let's Encrypt account instead of reusing OPNsense's. |
| 2026-12-20 | Step 4.9.3: expanded production vs staging (directory URLs, trust, rate limits from Let's Encrypt's docs, accounts scoped per environment, same email allowed for both, a staging-then-production command sequence). |
| 2026-12-20 | Step 4.9: added a short plain-language summary of certificates, Let's Encrypt, ACME and DNS-01, pointing to the fuller explainer in Phase 2 Step 2.9. |
| 2026-12-20 | Next Steps: Phase 5 now uses the Debian 13 LXC template. |
| 2026-12-20 | AdGuard Home removed from the guide: the DNS 2 note and Next Steps updated; links to the Phase 5 host overrides now point at Step 5.6.2. |
| 2026-12-20 | Added "The Story in Plain Words" (an everyday analogy for this phase, with a story-to-real-thing table) and an "In plain words" line under every step, for readers without an IT background. No technical content changed. |
| 2026-12-21 | Link to the ACL step updated: Remote Access is now Phase 8 (Step 8.7.3), after a new Phase 7 — Storage & Device Backup was inserted. |
| 2026-12-21 | Links to Phase 6 Step 6.12 (backup strategy) now point to Step 6.13, after Phase 6 gained Step 6.10 (Obsidian in the browser). |
