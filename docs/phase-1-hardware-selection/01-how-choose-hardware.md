# Step 1.1: How to Choose Hardware (General Criteria)

**Phase:** [Phase 1 — Hardware Selection](README.md) · **Next:** [Step 1.2: Router Box](02-router-box.md)  
**Created:** 2026-10-19 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Decide what each machine must be able to do before looking at prices, like writing a shopping list before going to the market.

Choose by role. What matters for each:

| Role | Must have | Nice to have | Avoid |
|---|---|---|---|
| **Router box** | x86_64 CPU, 2+ network ports (WAN + LAN); Intel NICs | A spare port or two for isolated segments (OPT1/OPT2); low idle power; quiet or fanless | Realtek NICs on a FreeBSD-based firewall |
| **Server** | CPU with hardware virtualization (VT-x); a fast disk (NVMe) for the OS and guests; a free PCIe slot if you need an HBA | VT-d if you may pass a device through to a VM; more RAM slots than you fill on day one; ECC memory | Hardware you cannot expand (soldered RAM, no free slot) |
| **Storage** | An **HBA** (plain disk controller) in IT mode, not a hardware-RAID card; drives meant for 24/7 use (CMR, not shingled) | Enough bays/ports for a mirror; an offsite backup budget | Hardware RAID in front of ZFS |

**Facts and sources**
- OPNsense sizing: minimum is a 1 GHz dual-core CPU with 3 GB RAM; recommended is a 1.5 GHz multi-core CPU, 8 GB RAM and a 120 GB SSD ([OPNsense hardware sizing guide](https://docs.opnsense.org/manual/hardware.html)).
- NICs: the FUTO Self-Managed Guide names Intel I350 and X540 as good choices and says *"Avoid Realtek at all costs... Don't ever mix Realtek chipsets with FreeBSD based firewalls."* (quoted in [Phase 2 Step 2.3](../phase-2-opnsense-installation/03-assign-interfaces.md#step-23-assign-interfaces-wan--lan)).
- Hardware RAID and ZFS: OpenZFS's hardware page says hardware RAID controllers should not be used with ZFS; the TrueNAS hardware guide and the Proxmox ZFS wiki both point to an HBA in IT mode (audit fact-check, 2026-10-11; the pages are cited by name, not re-read for this draft).
- ECC: TrueNAS's hardware guide "strongly" recommends ECC memory; the i5-8500 in this build does **not** support ECC (Intel ARK). **Known limitation** — offsite backups are the mitigation; whether to accept it is still the owner's call.
- ZFS memory: Proxmox's installer writes a 10%-of-RAM ARC limit (clamped to 16 GiB) to `/etc/modprobe.d/zfs.conf`; without that file ZFS's own default is about 50–62.5% of RAM ([Proxmox VE — ZFS on Linux](https://pve.proxmox.com/wiki/ZFS_on_Linux)). This host was installed on ext4, so check the limit and set it when you create the pool (design doc §14.3). It is tunable, so 16 GB total is workable without a NAS VM.

**Opinion:** buy the *power budget and quiet* you can live with first, because the router box runs 24/7; CPU speed matters far less than NIC quality for a home router.

**Used vs new.** Used enterprise parts (drives, NICs, an HBA) are cheap and fine **if you check them on arrival** (Step 1.6) and keep an offsite backup. Two drives that ran side by side for their whole life tend to wear alike (*guess*; the two drives in this build show near-identical power-on hours, 55,540 h and 55,539 h), so do not treat a mirror as a backup.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-1-hardware-selection.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
