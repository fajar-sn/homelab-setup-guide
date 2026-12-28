# Step 1.6: Verify Hardware on Arrival

**Phase:** [Phase 1 — Hardware Selection](README.md) · **Previous:** [Step 1.5: Your Actual Build](05-actual-build.md) · **Next:** [Phase 1 checklist](README.md)  
**Created:** 2026-10-19 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Check the delivery before you trust it. For used drives this is like reading a used car's mileage and service book.

Do these read-only checks before you trust any part. (BIOS-level checks for the server remain in [Phase 3 Step 3.4](../phase-3-preparation/04-hardware-verification-checklist.md#step-34-hardware-verification-checklist).)

**Router box** (after installing OPNsense in Phase 2):
- All four Intel ports appear as `igb0`–`igb3`, and the Realtek port as `re0`.
- Identify each physical port by unplugging and watching which interface loses link; the numbering does not necessarily match the labels on the card.

**HBA and drives** (run on the Proxmox host; install `smartmontools` and `sg3-utils` first — this needs internet access):

```bash
lspci -nn | grep -i -E 'sas|lsi|broadcom'      # HBA model
lsblk -o NAME,SIZE,MODEL,TRAN,ROTA             # drives visible individually, TRAN=sas
lsblk -f                                       # existing filesystems / signatures
wipefs -n /dev/sda                             # -n = dry run: lists signatures, erases nothing
smartctl -x /dev/sda                           # repeat for each drive
sg_readcap -l /dev/sda                         # PROT_EN, P_TYPE, logical block length
```

Used drives may already carry partitions from their previous life. On this build both drives show four partitions each. **Do not wipe or reuse them until you have decided that nothing on them is wanted.**

Read the output like this:
- **SMART Health Status** should be OK; note **Elements in grown defect list**, **Total uncorrected errors** (read/write/verify) and **Accumulated power on time**. Facts: these labels come from smartmontools' SCSI output code (audit fact-check).
- **`PROT_EN=0` and 512-byte logical blocks** means no protection-format problem. If `PROT_EN=1`, stop: do not use the drive until the format question is resolved (re-formatting with `sg_format` destroys all data; a runbook is *to be written*).
- Write down what you saw: model, firmware, serial, power-on hours, grown defects.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-1-hardware-selection.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
