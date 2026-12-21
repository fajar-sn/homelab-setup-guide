# Step 3.4: Hardware Verification Checklist

**Phase:** [Phase 3 — Preparation](README.md) · **Previous:** [Step 3.3: Flash ISO to USB Drive](03-flash-iso-usb-drive.md) · **Next:** [Phase 3 checklist](README.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Before installing, confirm the computer sees all its parts (memory, disk), like counting the screws before assembling furniture.

> **Before you install, confirm your HP EliteDesk is ready.**

| Check | How | Expected |
|---|---|---|
| Power supply | HP EliteDesk → power button | ✅ Boots to BIOS |
| M.2 NVMe SSD | HP EliteDesk → BIOS → Storage | ✅ Detected (show capacity) |
| RAM | HP EliteDesk → BIOS → System Info | ✅ Shows 16 GB |
| CPU | HP EliteDesk → BIOS → System Info | ✅ Intel Core i5-8500 |
| VT-x | BIOS → Advanced → Device Options | ✅ Enabled |
| USB boot order | BIOS → Boot Options | ✅ USB drive listed first |

**If NVMe not detected:**
- Check if NVMe is fully seated in M.2 slot
- Check BIOS for M.2 controller enabled
- Consult HP EliteDesk service manual if needed

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-3-preparation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
