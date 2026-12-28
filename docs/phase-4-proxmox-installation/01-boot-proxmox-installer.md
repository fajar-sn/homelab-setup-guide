# Step 4.1: Boot Proxmox Installer

**Phase:** [Phase 4 — Proxmox Installation & Foundation](README.md) · **Next:** [Step 4.2: Proxmox Installation Wizard](02-proxmox-installation-wizard.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Start the server from the USB stick you made in Phase 3.

## 4.1.1: Insert USB & Power On

1. Insert **bootable USB** into HP EliteDesk front USB 3.0 port
2. Power on the machine
3. Proxmox boot menu appears (within 5 seconds)

## 4.1.2: Select Installation Mode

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

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-4-proxmox-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
