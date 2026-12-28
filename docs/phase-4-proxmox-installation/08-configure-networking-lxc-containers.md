# Step 4.8: Configure Networking for LXC Containers

**Phase:** [Phase 4 — Proxmox Installation & Foundation](README.md) · **Previous:** [Step 4.7: Configure Proxmox Backup Storage](07-configure-proxmox-backup-storage.md) · **Next:** [Step 4.9: Enable HTTPS Certificate (Optional but Recommended)](09-enable-https-certificate.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Build the "corridor" (a network bridge) that connects every container to your network.

> **Goal:** Set up a bridge so LXC containers can connect to the server subnet (OPNsense OPT1).
> 
> **Key concept:** By default, Proxmox has `vmbr0` (VM bridge). We want LXCs on the server subnet (192.168.6.x), not isolated.

## 4.8.1: Discover Your Physical Network Interface Name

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

## 4.8.2: Understand Current Network Config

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

## 4.8.3: Fix Network Configuration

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

## 4.8.4: Apply Network Changes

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

## 4.8.5: Verify Network Bridge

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

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-4-proxmox-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
