# Step 3.2: Download Proxmox VE ISO

**Phase:** [Phase 3 — Preparation](README.md) · **Previous:** [Step 3.1: BIOS Configuration](01-bios-configuration.md) · **Next:** [Step 3.3: Flash ISO to USB Drive](03-flash-iso-usb-drive.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Download the Proxmox installer, a complete install kit in one file, and check its fingerprint against the official one.

> **Goal:** Get the Proxmox installer. We're using Proxmox VE 9.x (latest stable).

## 3.2.1: Download from Official Source

1. Go to **proxmox.com/en/proxmox-virtual-environment/overview**
2. Scroll to **Download** section
3. Download **Proxmox VE 9.x ISO** (latest stable)
   - File: `proxmox-ve_9.x-1.iso` (~1.2 GB)
   - Save to your laptop/desktop

**Alternative (faster):** Download via torrent from proxmox.com

## 3.2.2: Verify ISO Integrity (Optional but Recommended)

1. In the same directory, download the **SHA256 checksum file**
2. On Linux/Mac:
   ```bash
   sha256sum -c proxmox-ve_9.x-1.iso.sha256
   ```
3. On Windows: Use **7-Zip** → right-click ISO → **CRC SHA**
4. Compare with published checksum on proxmox.com ✅

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-3-preparation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
