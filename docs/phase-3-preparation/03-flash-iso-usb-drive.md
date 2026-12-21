# Step 3.3: Flash ISO to USB Drive

**Phase:** [Phase 3 — Preparation](README.md) · **Previous:** [Step 3.2: Download Proxmox VE ISO](02-download-proxmox-ve-iso.md) · **Next:** [Step 3.4: Hardware Verification Checklist](04-hardware-verification-checklist.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Write the install kit onto a USB stick so the server can start from it. This erases everything on the stick.

> **Goal:** Create a bootable USB installer for Proxmox.
> **Hardware:** USB 3.0 drive, 4GB+ capacity

## 3.3.1: Prepare USB Drive

1. Insert USB drive into your laptop
2. **⚠️ WARNING:** This will erase everything on the USB drive
3. Download **Balena Etcher** (free):
   - **Windows:** balena.io/etcher → download `.exe`
   - **Mac:** balena.io/etcher → download `.dmg`
   - **Linux:** `sudo apt install balena-etcher-electron`

## 3.3.2: Flash with Etcher

1. Open **Balena Etcher**
2. Click **Select Image** → choose `proxmox-ve_9.1-1.iso`
3. Click **Select Target** → choose your USB drive (⚠️ verify drive letter!)
4. Click **Flash** → wait 3–5 minutes
5. When done → **Close**

**After flashing:**
```
USB drive now contains:
  ├── EFI partition (bootable)
  ├── ISO content (installer files)
  └── Ready to boot on HP EliteDesk
```

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-3-preparation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
