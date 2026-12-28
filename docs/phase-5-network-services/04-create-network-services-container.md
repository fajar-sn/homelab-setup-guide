# Step 5.4: Create Network Services Container (ID: 100)

**Phase:** [Phase 5 — Network Services](README.md) · **Previous:** [Step 5.3: Download LXC Template](03-download-lxc-template.md) · **Next:** [Step 5.5: Create Core Services Container (ID: 101)](05-create-core-services-container.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Build the first, small container. It will hold the receptionist (Traefik), who sends visitors to the right app.

## 5.4.1: In Proxmox Web UI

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

## 5.4.2: Select the Template

- **Storage:** `local`
- **Template:** the `debian-13-standard_…` file from Step 5.3

Click **Next**

## 5.4.3: Disk Configuration

- **Storage:** `local-lvm`
- **Size:** `20` GB

> **Why 20 GB:** Traefik is one small image; the rest is the Debian system, Docker's image cache and logs. 20 GB leaves room for image updates and logs without watching the disk, and costs little on the 500 GB NVMe.

Click **Next**

## 5.4.4: CPU Configuration

- **Cores:** `2` (the wizard's default is `1` — change it)

> **Why 2:** the `cores` option limits how many CPUs the container can see ("You can restrict the number of visible CPUs inside the container using the cores option" — [Proxmox VE admin guide, Container CPU](https://pve.proxmox.com/pve-docs/chapter-pct.html)). It does not reserve them: idle cores stay free for the other containers on the i5-8500's 6 cores. A second core lets Traefik keep serving TLS while Docker pulls or updates an image.

Click **Next**

## 5.4.5: Memory Configuration

- **Memory (MB):** `1024` (1 GB)
- **Swap (MB):** `512` (the wizard's default)

> **Why 1 GB:** Traefik and the Docker daemon are light, and 1 GB matches CT100's line in the RAM budget ([design doc — RAM Situation](../homelab-setup-guide.md#ram-situation-no-nas-vm)). The wizard's default is 512 MB. Swap stays at its 512 MB default as a buffer for short spikes; per the admin guide it "allows the container to use additional swap memory from the host swap space".

Click **Next**

## 5.4.6: Network Configuration

- **IP Address:** `192.168.6.100/24`
- **Gateway:** `192.168.6.1`

Click **Next**

## 5.4.7: DNS Configuration

Keep the wizard's default (**use host settings**): the container inherits the host's DNS, which is OPNsense (`192.168.6.1`) after Phase 4. Do not type a public resolver here. Click **Next**

## 5.4.8: Summary & Confirm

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

## 5.4.9: Start the Container

Once creation finishes → **network-svc (100)** → **Start**

Verify:
```bash
pct status 100
# Expected: running
```

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-5-network-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
