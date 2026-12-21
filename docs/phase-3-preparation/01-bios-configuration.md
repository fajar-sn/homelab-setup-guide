# Step 3.1: BIOS Configuration

**Phase:** [Phase 3 — Preparation](README.md) · **Next:** [Step 3.2: Download Proxmox VE ISO](02-download-proxmox-ve-iso.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Flip a switch in the computer's basic settings (the BIOS, a bit like its fuse box) that lets it run several virtual computers at once.

> **Goal:** Enable CPU virtualization (VT-x) so Proxmox can run virtual machines.

## 3.1.1: Access BIOS

1. **Power off** the HP EliteDesk 800 G4 completely
2. Power on → immediately press **F10** (repeatedly, not held)
3. BIOS setup screen appears

## 3.1.2: Navigate to Virtualization Settings

```
BIOS Menu Path:
  ► Advanced
    ► Device Options
      ► Intel Virtualization Technology → Enable
```

**What you're looking for:**
- **Intel Virtualization Technology (VT-x)** → should show **Enabled** after change
- **VT-d** → leave as **Disabled** for now (only needed later for PCIe passthrough with HDD)

## 3.1.3: Save & Exit

1. Press **F10** (Save)
2. Confirm **Yes**
3. System reboots

**Verify after reboot:**
```bash
# After installing Linux, run this to confirm:
grep -o 'vmx' /proc/cpuinfo | head -1
# Output: vmx ← means VT-x is enabled ✅
```

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-3-preparation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
