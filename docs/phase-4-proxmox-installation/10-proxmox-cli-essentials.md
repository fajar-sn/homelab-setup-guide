# Step 4.10: Proxmox CLI Essentials

**Phase:** [Phase 4 — Proxmox Installation & Foundation](README.md) · **Previous:** [Step 4.9: Enable HTTPS Certificate (Optional but Recommended)](09-enable-https-certificate.md) · **Next:** [Phase 4 checklist](README.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Learn a few typed commands that do the same jobs as the mouse clicks. Handy later for automation.

> **Goal:** Learn basic Proxmox commands for managing LXCs from the terminal (useful for automation later).

## 4.10.1: List All Containers & VMs

```bash
pct list      # LXC containers
qm list       # QEMU VMs
```

## 4.10.2: Get Detailed Container Info

```bash
pct status <container-id>
pct config <container-id>
```

## 4.10.3: Start/Stop/Restart Container

```bash
pct start 100     # Start container 100
pct stop 100      # Stop container 100
pct reboot 100    # Reboot container 100
```

## 4.10.4: Enter Container Shell

```bash
pct enter 100     # Enter container 100 as root
# Type 'exit' to leave
```

## 4.10.5: View Container Logs

```bash
journalctl -u pve-container@100 -f
```

## 4.10.6: Backup a Container

```bash
vzdump 100 --compress gzip --storage proxmox-local-backup    # interim: same NVMe as the guest
```

This is a one-off manual dump. After the ZFS pool exists, use the scheduled job and the `tank-backups` target in [Phase 6 Step 6.13](../phase-6-core-services/13-backup-strategy.md#step-613-backup-strategy).

## 4.10.7: Destroy a Container (Careful!)

```bash
pct destroy 100 --purge
```

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-4-proxmox-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
