# Homelab Setup Guide — Phase 1
## Hardware Selection

> 🚧 **Draft.** Steps 1.1–1.6 are written from decided choices and cited sources. Items marked **TBD** are facts only the owner can supply (exact HBA model, how the drives are mounted and cabled, the router box's CPU/RAM). Decided so far: **ZFS lives on the Proxmox host (no TrueNAS VM)**, **32 GB RAM** (2026-12-20; was 16 GB until a need appeared), **no encryption at rest, plus a written drive-retirement wipe procedure**. The README and the design doc still describe the older TrueNAS-VM plan until they are updated to match.

**Target:** Choose and acquire the hardware this guide runs on — a router box, a server and storage — using general criteria first, then record the actual build and why it was chosen
**Timeframe:** Planning and purchasing time, not an install day (hours of research; delivery times vary)
**Prerequisite:** None — this is the first phase
**Outcome:** Router box, server and storage chosen, bought and physically on hand, ready for [Phase 2 — OPNsense Installation](phase-2-opnsense-installation.md)
**Next:** [Phase 2 — OPNsense Installation](phase-2-opnsense-installation.md)
**Created:** 2026-10-19 · **Last updated:** 2026-12-20 (see [Changelog](#changelog))

---

## Table of Contents

1. [How to Choose Hardware (General Criteria)](#step-11-how-to-choose-hardware-general-criteria)
2. [Router Box](#step-12-router-box)
3. [Server](#step-13-server)
4. [Storage (HBA and Drives)](#step-14-storage-hba-and-drives)
5. [Your Actual Build](#step-15-your-actual-build)
6. [Verify Hardware on Arrival](#step-16-verify-hardware-on-arrival)

---

## Phase 1 Overview

### The Story in Plain Words

*New to IT? Read this first. Each step below also opens with an "In plain words" line. For single terms, see the [Plain-Language Glossary](../README.md#plain-language-glossary).*

Think of this phase as **shopping for a small family restaurant** before you cook anything.

You need three things. A **front door with a doorman** (the *router box*), who decides who may come in and who may not. A **kitchen** (the *server*), where all the cooking happens: the more counter space it has (*RAM*), the more cooks can work at the same time. And a **storeroom** (the *drives*), for things you want to keep for years, like family photos.

In the storeroom you keep **two identical shelves with the same stock on both** (a *mirror*). If one shelf collapses, nothing is lost. To carry boxes to the head chef (*ZFS*, the system that looks after your files), you hire a **plain delivery helper** (an *HBA* card) who hands every box over unopened. You avoid a "clever" helper (a *hardware RAID card*) who repacks boxes in its own way, because then the chef cannot see when a box is damaged.

Last, you **check every delivery when it arrives**, the way you would check eggs for cracks. Used drives come with a health record, and you read it before you trust them with anything.

| In the story | The real thing |
|---|---|
| Doorman at the front door | Router box running OPNsense (Phase 2) |
| Kitchen | Server running Proxmox (Phase 4) |
| Counter space | RAM (memory) |
| Two identical shelves | Two drives in a ZFS mirror |
| Plain delivery helper | HBA card in IT mode |
| Checking the eggs | Reading the drives' SMART health data (Step 1.6) |

### What This Phase Covers

This guide uses two separate machines: a dedicated **router box** that runs OPNsense ([Phase 2](phase-2-opnsense-installation.md)), and a **server** that runs Proxmox VE ([Phase 4](phase-4-proxmox-installation.md)) with the services on top. Storage (an HBA and drives) attaches to the server, and ZFS runs on the Proxmox host itself.

This phase has two jobs:

1. **General criteria** — how to pick each piece, so you can adapt the guide to different hardware.
2. **Your actual build** — the specific parts used in this homelab.

Prices and shop links are deliberately **not** in this phase: they go stale quickly. The Indonesian e-commerce buying guide stays in [design doc §15](homelab-setup-guide.md#15-buying-guide-indonesian-e-commerce).

Hardware information is also spread across other documents; this phase is the place that explains the choices, and the others should link here:

| Also see | Location |
|---|---|
| Hardware & storage tables | [README — Hardware & Storage](../README.md#hardware--storage) |
| Server specs and layout | [Design doc §5 — Your Hardware](homelab-setup-guide.md#5-your-hardware-hp-elitedesk-800-g4-sff) |
| Router minimum specs | [Phase 2 — Minimum Hardware](phase-2-opnsense-installation.md#minimum-hardware) |
| Hardware check before install | [Phase 3 Step 3.4](phase-3-preparation.md#step-34-hardware-verification-checklist) |

**Labels used below:** *Fact* has a source named next to it. *Opinion* is a judgment call. *Guess* is unverified.

---

### Step 1.1: How to Choose Hardware (General Criteria)

> 💬 **In plain words:** Decide what each machine must be able to do before looking at prices, like writing a shopping list before going to the market.

Choose by role. What matters for each:

| Role | Must have | Nice to have | Avoid |
|---|---|---|---|
| **Router box** | x86_64 CPU, 2+ network ports (WAN + LAN); Intel NICs | A spare port or two for isolated segments (OPT1/OPT2); low idle power; quiet or fanless | Realtek NICs on a FreeBSD-based firewall |
| **Server** | CPU with hardware virtualization (VT-x); a fast disk (NVMe) for the OS and guests; a free PCIe slot if you need an HBA | VT-d if you may pass a device through to a VM; more RAM slots than you fill on day one; ECC memory | Hardware you cannot expand (soldered RAM, no free slot) |
| **Storage** | An **HBA** (plain disk controller) in IT mode, not a hardware-RAID card; drives meant for 24/7 use (CMR, not shingled) | Enough bays/ports for a mirror; an offsite backup budget | Hardware RAID in front of ZFS |

**Facts and sources**
- OPNsense sizing: minimum is a 1 GHz dual-core CPU with 3 GB RAM; recommended is a 1.5 GHz multi-core CPU, 8 GB RAM and a 120 GB SSD ([OPNsense hardware sizing guide](https://docs.opnsense.org/manual/hardware.html)).
- NICs: the FUTO Self-Managed Guide names Intel I350 and X540 as good choices and says *"Avoid Realtek at all costs... Don't ever mix Realtek chipsets with FreeBSD based firewalls."* (quoted in [Phase 2 Step 2.3](phase-2-opnsense-installation.md#step-23-assign-interfaces-wan--lan)).
- Hardware RAID and ZFS: OpenZFS's hardware page says hardware RAID controllers should not be used with ZFS; the TrueNAS hardware guide and the Proxmox ZFS wiki both point to an HBA in IT mode (audit fact-check, 2026-10-11; the pages are cited by name, not re-read for this draft).
- ECC: TrueNAS's hardware guide "strongly" recommends ECC memory; the i5-8500 in this build does **not** support ECC (Intel ARK). **Known limitation** — offsite backups are the mitigation; whether to accept it is still the owner's call.
- ZFS memory: Proxmox's installer writes a 10%-of-RAM ARC limit (clamped to 16 GiB) to `/etc/modprobe.d/zfs.conf`; without that file ZFS's own default is about 50–62.5% of RAM ([Proxmox VE — ZFS on Linux](https://pve.proxmox.com/wiki/ZFS_on_Linux)). This host was installed on ext4, so check the limit and set it when you create the pool (design doc §14.3). It is tunable, so 16 GB total is workable without a NAS VM.

**Opinion:** buy the *power budget and quiet* you can live with first, because the router box runs 24/7; CPU speed matters far less than NIC quality for a home router.

**Used vs new.** Used enterprise parts (drives, NICs, an HBA) are cheap and fine **if you check them on arrival** (Step 1.6) and keep an offsite backup. Two drives that ran side by side for their whole life tend to wear alike (*guess*; the two drives in this build show near-identical power-on hours, 55,540 h and 55,539 h), so do not treat a mirror as a backup.

---

### Step 1.2: Router Box

> 💬 **In plain words:** Pick the box that will guard your front door: a small, quiet computer with at least two network sockets, one facing the internet and one facing your home.

**What the router box does:** runs OPNsense — firewall, DHCP, DNS, and the Tailscale subnet router — as a separate machine from the Proxmox host.

**Opinion — why a separate box:** the network keeps working while you reboot, upgrade or break the Proxmox host.

**Choose by:**
- **Ports.** Two are required (WAN, LAN). This build uses more: WAN, LAN (carrying the Wi-Fi mesh), OPT1 (the server) and OPT2 (spare). See [Phase 2 Step 2.3](phase-2-opnsense-installation.md#step-23-assign-interfaces-wan--lan) for the interface mapping.
- **NIC chipset.** Intel (`igb` driver) for every port you use. A Realtek port may exist on the board; leave it unused.
- **Size.** Anything meeting the sizing in Step 1.1 is enough. A small, low-power, quiet machine is the right fit (*opinion*).

**This build:** Fujitsu Futro S940 plus an HPE 366FLR 4-port Intel I350 card (see Step 1.5).

---

### Step 1.3: Server

> 💬 **In plain words:** Pick the main machine that will run all your services. What matters most: it can run several "virtual computers" at once, and it has room to grow.

**What the server does:** runs Proxmox VE, the LXC containers (network services, core services) and ZFS storage, and — later — a Home Assistant OS VM.

**Choose by:**
- **Virtualization.** VT-x is needed for virtual machines such as the planned Home Assistant OS VM (general knowledge, not confirmed here); the BIOS step is in [Phase 3 Step 3.1](phase-3-preparation.md#step-31-bios-configuration). VT-d is only needed for device passthrough; with ZFS on the host there is no HBA passthrough, so it is optional here.
- **Expansion.** A free PCIe slot for the HBA. Check whether the slot is low-profile only.
- **RAM.** Count idle use plus ZFS cache plus every VM and service you will run together. Decision for this build: **upgrade to 32 GB** (owner decision 2026-12-20, replacing "stay at 16 GB until a need appears"). The need: Immich recommends 8 GB ("Minimum 6GB, recommended 8GB" — [Immich — Requirements](https://docs.immich.app/install/requirements)) and a Jellyfin media server is planned. The EliteDesk 800 G4 SFF takes up to 64 GB in 4 slots (4 × 16 GB, per an HP-branded datasheet and HP Community; HP's QuickSpecs not opened). The budget is in [design doc §3](homelab-setup-guide.md#ram-situation-no-nas-vm). The Home Assistant docs list 2 GB RAM, 2 vCPU and 32 GB disk as the VM minimum (audit fact-check, 2026-10-11).
- **Disk.** One NVMe for the OS and guests. Data goes on the ZFS pool, not the NVMe.
- **Power supply.** Check headroom for the drives you add; see Step 1.4.

**Facts about the chosen model (HP EliteDesk 800 G4 SFF), from the HP Maintenance & Service Guide c06472102 and Intel ARK, as recorded in the audit:**
- Expansion: one PCIe x16, one x16 slot running at x4, and two x1 slots — **low-profile cards only**. No cooling or cable-routing advice for an HBA in the guide.
- Power: a **250 W** supply (80 PLUS Platinum).
- Storage: two 3.5" bays, one 2.5" bay, three SATA 3.0 ports; two M.2 2280 slots and one M.2 2230 slot (for WLAN).
- CPU: Intel Core i5-8500 (6 cores / 6 threads, 3.0 GHz) supports AES-NI and VT-d; **no ECC**.
- Memory: four UDIMM slots, 64 GB maximum; 16 GB fitted as 2 × 8 GB (DIMM2 and DIMM4) running at 2400 MT/s, DIMM1 and DIMM3 empty (`dmidecode -t memory` on the host, 2026-12-20; [design doc §5](homelab-setup-guide.md#5-your-hardware-hp-elitedesk-800-g4-sff)).

---

### Step 1.4: Storage (HBA and Drives)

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

**Runbook:** the full storage procedure (pre-flight, burn-in, pool creation, NFS/Samba, alerts, scrub, drive replacement, retirement wipe) is [design doc §14](homelab-setup-guide.md#14-hdd-migration-plan).

**Do not (yet):** run `badblocks -w`, `sg_format`, or create the ZFS pool until the owner has agreed the burn-in plan (§14.2) and decided that nothing on the drives' existing partitions is wanted. The protection-format check is done (see "Protection format" above). Those commands destroy data or fix the pool's properties permanently.

---

### Step 1.5: Your Actual Build

> 💬 **In plain words:** Write down exactly what was bought and why, so you (or a friend) can repeat or repair it later.

| Role | Part | Notes |
|---|---|---|
| **Router box** | Fujitsu Futro S940 | Intel Pentium Silver J5005 @ 1.50 GHz (4 cores / 4 threads), 4 GB RAM, 128 GB SSD — owner-reported |
| **Router NICs** | HPE 366FLR, 4× RJ45 Intel I350 (`igb0`–`igb3`), fitted through a FlexibleLOM→PCIe adapter bracket | Onboard Realtek RTL8111G (`re0`) left unused — source: [Phase 2 Step 2.3](phase-2-opnsense-installation.md#step-23-assign-interfaces-wan--lan) |
| **Server** | HP EliteDesk 800 G4 SFF, Intel Core i5-8500 | Facts in Step 1.3 |
| **Server RAM** | 16 GB DDR4 UDIMM (2 × 8 GB at 2400 MT/s, 2 slots free) | Upgrade to 32 GB planned (2026-12-20) |
| **Server OS disk** | 500 GB NVMe | Owner-reported |
| **HBA** | LSI SAS2008-based card (`lspci`: Broadcom / LSI SAS2008 Fusion-MPT SAS-2 [Falcon], `1000:0072`, rev 03). Purchase listing: "LSI SAS2008 6Gbps SAS HBA 9220-8i P20 IT Mode", 8 internal ports on two SFF-8087 connectors, PCIe 2.0 x8 | **IT mode is the seller's claim, not verified** (see Step 1.4). The listing photo shows a full-height bracket; this server takes low-profile cards only — the fitted bracket is **to be confirmed** by the owner |
| **HBA cable** | Mini-SAS SFF-8087 → 2 × SFF-8482 breakout, 40 cm, used (per the purchase listing; the listing text is inconsistent, e.g. it also says "8084") | Used together with the HBA above (owner). Whether the cable carries drive power: **TBD** |
| **Data drives** | 2 × used 4 TB SAS, `SEAGATE DKS2E-H4R0SS` rev `7FA5` (model identity: see Step 1.4) | Owner-reported: both SMART-OK; 55,540 and 55,539 power-on hours (about 6.3 years); one drive has 2 grown defects, the other 0; no uncorrected errors. Both drives show four ~682.7 GB partitions with no recognised signature (`lsblk -f`, `wipefs -n` on the whole disk) |
| **Drive mounting / power** | Internal bays, connected to the HBA through the breakout cable (owner) | How the drives are powered: **TBD** |
| **Modem / ONT** | Huawei HG8145V5, IndiHome CGNAT | See [design doc §4](homelab-setup-guide.md#4-recommended-architecture) |
| **Wi-Fi** | TP-Link Deco mesh on the LAN | Cannot tag VLANs per SSID — see the design doc's VLAN section |

**Why these parts:** *TBD — the owner's reasons for each choice (availability, price, power, noise) go here. Prices stay out of this phase by decision.*

---

### Step 1.6: Verify Hardware on Arrival

> 💬 **In plain words:** Check the delivery before you trust it. For used drives this is like reading a used car's mileage and service book.

Do these read-only checks before you trust any part. (BIOS-level checks for the server remain in [Phase 3 Step 3.4](phase-3-preparation.md#step-34-hardware-verification-checklist).)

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

## Testing & Verification Checklist

```
[ ] Router box chosen and on hand, with at least 2 NICs (Intel for every port you use)
[ ] Router interfaces identified: igb0–igb3 present, Realtek port unused
[ ] Server chosen and on hand; VT-x available; free PCIe slot confirmed
[ ] HBA identified (model recorded) and not in RAID/IR mode
[ ] Each drive visible individually (TRAN=sas) and SMART health OK
[ ] Grown defects, uncorrected errors and power-on hours recorded for each drive
[ ] PROT_EN / P_TYPE checked for each drive before any format or burn-in
[ ] Actual build recorded in Step 1.5, including the TBD items
```

---

## Troubleshooting

### Problem: `sg_readcap` or `smartctl` is "command not found"

**Cause:** `sg3-utils` and `smartmontools` are not installed by default, and installing them needs internet access on the Proxmox host.

**Solutions:**
1. Get the host online first (Phase 4 network setup), then `apt install -y smartmontools sg3-utils`
2. Do the checks later; do not format or burn in the drives without them

---

### Problem: only some drives appear, or `lsblk` shows `TRAN` other than `sas`

**Cause (guess):** cabling, a power-connector problem, or the HBA in a mode that hides disks.

**Solutions:**
1. Reseat the data and power cables and the HBA
2. Re-check the HBA mode from Step 1.4 (a RAID/IR firmware card does not present plain disks)
3. Check `dmesg` for controller errors

---

## Next Steps

**Phase 1 complete!** Your hardware is chosen and on hand.

**Phase 2 — OPNsense Installation:**
- Install OPNsense on the router box
- Configure WAN/LAN and DHCP/DNS
- Optionally set up Tailscale remote access early

See: [phase-2-opnsense-installation.md](phase-2-opnsense-installation.md)

---

*Last updated: 2026-12-18*

---

## Changelog

| Date | Change |
|---|---|
| 2026-10-19 | Initial Phase 1 (Hardware Selection) skeleton: structure and planned scope only; content pending owner decisions. |
| 2026-10-19 | Wrote Steps 1.1–1.6 from decided choices (ZFS on the Proxmox host, 16 GB RAM, no encryption plus a wipe procedure, no prices) and cited sources; unknown facts marked TBD. |
| 2026-10-19 | Filled in owner-supplied facts: router CPU/RAM/SSD, HBA chip and listing, breakout cable, internal drive mounting, `smartctl -i` output. Flagged that the drives identify as `DKS2E-H4R0SS`, not ST4000NM0023, and that they carry existing partitions. |
| 2026-10-19 | Recorded `sg_readcap -l` results: both drives are not protection-formatted (`prot_en=0`) with 512-byte logical and physical blocks. |
| 2026-10-19 | Step 1.4 now links the host-side ZFS runbook (design doc §14) and states which gate is still open. |
| 2026-10-19 | Corrected the ZFS ARC default (10% limit only if the installer wrote it; ZFS's own default is about 50–62.5% of RAM). |
| 2026-12-18 | Links to Phase 3 updated after its steps were renumbered (BIOS is now Step 3.1, the hardware checklist Step 3.4). |
| 2026-12-20 | RAM decision changed to 32 GB (Immich's recommended 8 GB for CT101 plus a planned Jellyfin LXC); added the model's 64 GB / 4-slot maximum with sources. |
| 2026-12-20 | Server RAM corrected from the host's `dmidecode` output: four slots (not two), 64 GB maximum, 2 × 8 GB fitted at 2400 MT/s (not DDR4-2666); the decision column shows the planned 32 GB upgrade. |
| 2026-12-20 | Added "The Story in Plain Words" (an everyday analogy for this phase, with a story-to-real-thing table) and an "In plain words" line under every step, for readers without an IT background. No technical content changed. |
