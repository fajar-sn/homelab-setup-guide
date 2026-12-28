# Step 4.2: Proxmox Installation Wizard

**Phase:** [Phase 4 — Proxmox Installation & Foundation](README.md) · **Previous:** [Step 4.1: Boot Proxmox Installer](01-boot-proxmox-installer.md) · **Next:** [Step 4.3: Post-Installation Boot](03-post-installation-boot.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Answer the installer's questions: which disk to use, the main password, and the server's fixed address on your network.

## 4.2.1: Welcome Screen — EULA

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

## 4.2.2: Target Hard Disk Selection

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

## 4.2.3: Location & Time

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

## 4.2.4: Network Configuration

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
| **Hostname** | `homelab.yourdomain.com` | FQDN of your Proxmox machine. Using a real domain enables a Let's Encrypt certificate for the web UI ([Step 4.9](09-enable-https-certificate.md#step-49-enable-https-certificate-optional-but-recommended)). |
| **IP Address** | `192.168.6.10/24` | Static IP on OPNsense's OPT1 network (the server subnet, Phase 2 Step 2.6.3), `/24` = netmask 255.255.255.0. Outside OPT1's DHCP pool (`.150`–`.254`). |
| **Gateway** | `192.168.6.1` | OPNsense's OPT1 IP (default router for the server subnet) |
| **DNS 1** | `192.168.6.1` | OPNsense's address on the server's subnet — its Unbound resolver (with the blocklists from Phase 2 Step 2.6.4) is the DNS server for the whole network. A public resolver here would bypass those blocklists and OPNsense's local overrides. |
| **DNS 2** | *(empty)* | OPNsense is the network's only DNS server; a second resolver couldn't help when OPNsense is down, because it's also the router ([Phase 5 Step 5.6.1](../phase-5-network-services/06-local-dns-overrides-opnsense.md#561-why-opnsense-holds-the-internal-names)). |

**Action:**
1. Enter exactly as shown above
2. Click **Next**

---

## 4.2.5: Email & Password (Root Account)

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

## 4.2.6: Installation Summary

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

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-4-proxmox-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
