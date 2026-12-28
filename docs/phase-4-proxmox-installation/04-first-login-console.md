# Step 4.4: First Login via Console

**Phase:** [Phase 4 — Proxmox Installation & Foundation](README.md) · **Previous:** [Step 4.3: Post-Installation Boot](03-post-installation-boot.md) · **Next:** [Step 4.5: Access Proxmox Web Dashboard](05-access-proxmox-web-dashboard.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Log in on the server's own screen and keyboard and run a few quick checks: does it have an address, can it reach the internet, is it on the right disk.

> **Goal:** Verify Proxmox is running + initial system checks.

## 4.4.1: Wait for Login Prompt

After boot completes (when you see):
```
Proxmox Virtual Environment 9.1-1
homelab login:
```

## 4.4.2: Log in as Root

```
homelab login: root
Password: [the password you set in Step 4.2.5]
```

**Successful login shows:**
```
root@homelab:~#
```

## 4.4.3: Verify Network Connectivity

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

## 4.4.4: Verify Proxmox Services

```bash
# Check Proxmox daemon status
systemctl status pveproxy

# Expected output:
# ● pveproxy.service - PVE API Proxy Server
#    Loaded: loaded
#    Active: active (running)
```

## 4.4.5: Check NVMe Installation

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

## 4.4.6: Verify Virtualization is Enabled

```bash
# Check for VMX support (Intel VT-x)
grep -o 'vmx' /proc/cpuinfo | head -1

# Expected output:
# vmx ✅

# If no output: VT-x is NOT enabled → go back to Step 2.2
```

## 4.4.7: Verify `/etc/hosts` Entry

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

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-4-proxmox-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
