# Step 1.4: Storage (HBA and Drives)

**Phase:** [Phase 1 — Hardware Selection](README.md) · **Previous:** [Step 1.3: Server](03-server.md) · **Next:** [Step 1.5: Your Actual Build](05-actual-build.md)  
**Created:** 2026-10-19 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Pick the storage: drives built to run day and night, plus a plain connector card that hands them straight to the system without hiding anything.

**Decisions for this build**
- **ZFS runs on the Proxmox host**, with Samba/NFS configured on the host (or in an LXC with a bind mount — unverified). There is **no TrueNAS VM** and **no HBA passthrough**.
- **No encryption at rest**, plus a **drive-retirement wipe procedure** *(to be written — a failed drive cannot be wiped, so this covers working drives only)*. Reason: Proxmox's wiki calls native ZFS encryption "experimental", lists "checksum errors when using Snapshots or ZVOLs" as a known issue, and says unlocking at boot has "only limited support" ([Proxmox VE — ZFS on Linux](https://pve.proxmox.com/wiki/ZFS_on_Linux)). This is a deliberate difference from the FUTO guide, which uses encrypted ZFS.
- **Offsite backup is mandatory** (Backblaze B2 via restic); a mirror protects against one drive failing, not against deletion or a fire.

**HBA.** Use a plain SAS/SATA host bus adapter in **IT mode** (each disk is exposed individually). A card in IR/RAID mode hides the disks from ZFS. How to tell: the Linux `mpt3sas` driver prints "Raid" in its capabilities line only on integrated-RAID firmware, so its absence is strong evidence of IT firmware, not proof (audit fact-check). For SAS2-generation cards, `sas2flash -list` shows the firmware mode in community-documented output (not in Broadcom's guides).

**Drives.** Choose CMR (not shingled) drives rated for 24/7 use. If you buy used:
- Read the SMART data (Step 1.6) — in particular the grown-defect list, uncorrected errors and power-on hours.
- Check whether the drive is **protection-formatted** (T10 PI / 520-byte sectors) *before* anything else. SAS drives of this family can be PI-formatted; changing the format re-formats the whole drive and destroys its data.
- Keep an offsite backup regardless.

**Drives in this build:** two used 4 TB SAS drives. `smartctl -i` on the Proxmox host (2026-10-19) reports, for both: Vendor `SEAGATE`, Product `DKS2E-H4R0SS`, Revision `7FA5`, 7200 rpm, 3.5", SAS (SPL-4), 4,000,787,030,016 bytes, **512-byte logical blocks**, "LU is fully provisioned".
- **The model is not confirmed as ST4000NM0023.** Earlier notes (owner-reported) said ST4000NM0023 (Seagate Constellation ES.3). The drives identify as `DKS2E-H4R0SS`, which web search results associate with Hitachi Data Systems storage arrays (VSP G1000), with custom firmware ([eBay listing](https://www.ebay.de/itm/388802364401), [HDDGuru thread](https://forum.hddguru.com/viewtopic.php?p=319073)). Whether these are rebadged ES.3 drives is an *unverified guess*.
- **The Seagate datasheet figures below may not apply to these drives.** They are for the ST4000NM0023 (datasheet DS1769.3, Product Manual 100671510 Rev F, as recorded in the audit): 7200 rpm, SAS 6 Gb/s, 128 MB cache; sector sizes 512/520/528; Protection Information supported (PI Types 1 and 2); MTBF 2.0 million hours and AFR 0.44% (**vendor ratings, not field data**); idle 7.8 W and about 11.9 W in typical operation (SAS model). The manual does not say "shingled"; CMR is *inferred* from the drive's age and "perpendicular recording" wording.
- **Protection format: none.** `sg_readcap -l` on both drives (2026-10-19) reports `prot_en=0`, `p_type=0`, 512-byte logical blocks, "Logical blocks per physical block exponent=0" (physical = logical = 512 bytes), 7,814,037,168 blocks. So neither drive is PI-formatted and no `sg_format` is needed.

**Runbook:** the full storage procedure (pre-flight, burn-in, pool creation, NFS/Samba, alerts, scrub, drive replacement, retirement wipe) is [design doc §14](../homelab-setup-guide.md#14-hdd-migration-plan).

**Do not (yet):** run `badblocks -w`, `sg_format`, or create the ZFS pool until the owner has agreed the burn-in plan (§14.2) and decided that nothing on the drives' existing partitions is wanted. The protection-format check is done (see "Protection format" above). Those commands destroy data or fix the pool's properties permanently.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-1-hardware-selection.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
