# Step 4.7: Configure Proxmox Backup Storage

**Phase:** [Phase 4 — Proxmox Installation & Foundation](README.md) · **Previous:** [Step 4.6: Update Proxmox & Remove Subscription Notice](06-update-proxmox-remove-subscription-notice.md) · **Next:** [Step 4.8: Configure Networking for LXC Containers](08-configure-networking-lxc-containers.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Make a temporary shelf for backups. It sits on the same disk, like a spare house key kept inside the house: handy, but not real protection. The real backup place comes in Phase 6.

> **Goal:** Set up a temporary local backup directory on NVMe so manual dumps have somewhere to go before the ZFS pool exists.
>
> ⚠️ **This is not a real backup:** it is on the same NVMe as the containers. The real target is the `tank-backups` storage on the ZFS pool, with a scheduled weekly job — set up in [Phase 6 Step 6.13](../phase-6-core-services/13-backup-strategy.md#step-613-backup-strategy) once the pool exists (design doc §14).

## 4.7.1: Create Backup Directory

Back in the **Shell** (or open a new one), create a backup directory:

```bash
mkdir -p /var/lib/vz/dump/backups
chmod 700 /var/lib/vz/dump/backups
```

## 4.7.2: Create Storage Configuration in Proxmox UI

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

## 4.7.3: Verify Storage is Available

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

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-4-proxmox-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
