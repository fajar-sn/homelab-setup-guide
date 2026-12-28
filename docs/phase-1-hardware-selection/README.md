# Homelab Setup Guide — Phase 1
## Hardware Selection

> 🚧 **Draft.** Steps 1.1–1.6 are written from decided choices and cited sources. Items marked **TBD** are facts only the owner can supply (exact HBA model, how the drives are mounted and cabled, the router box's CPU/RAM). Decided so far: **ZFS lives on the Proxmox host (no TrueNAS VM)**, **32 GB RAM** (2026-12-20; was 16 GB until a need appeared), **no encryption at rest, plus a written drive-retirement wipe procedure**. The README and the design doc still describe the older TrueNAS-VM plan until they are updated to match.

**Target:** Choose and acquire the hardware this guide runs on — a router box, a server and storage — using general criteria first, then record the actual build and why it was chosen
**Timeframe:** Planning and purchasing time, not an install day (hours of research; delivery times vary)
**Prerequisite:** None — this is the first phase
**Outcome:** Router box, server and storage chosen, bought and physically on hand, ready for [Phase 2 — OPNsense Installation](../phase-2-opnsense-installation/README.md)
**Next:** [Phase 2 — OPNsense Installation](../phase-2-opnsense-installation/README.md)
**Created:** 2026-10-19 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

---

## Table of Contents

Start with the [Phase 1 Overview](#phase-1-overview). Phase 1 is split into one file per step; work through them in this order:

1. [Step 1.1: How to Choose Hardware (General Criteria)](01-how-choose-hardware.md)
2. [Step 1.2: Router Box](02-router-box.md)
3. [Step 1.3: Server](03-server.md)
4. [Step 1.4: Storage (HBA and Drives)](04-storage.md)
5. [Step 1.5: Your Actual Build](05-actual-build.md)
6. [Step 1.6: Verify Hardware on Arrival](06-verify-hardware-arrival.md)

- [Testing & Verification Checklist](#testing--verification-checklist)
- [Troubleshooting](#troubleshooting)
- [Next Steps](#next-steps)
- [Changelog](#changelog)

---

## Phase 1 Overview

### The Story in Plain Words

*New to IT? Read this first. Each step below also opens with an "In plain words" line. For single terms, see the [Plain-Language Glossary](../../README.md#plain-language-glossary).*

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

This guide uses two separate machines: a dedicated **router box** that runs OPNsense ([Phase 2](../phase-2-opnsense-installation/README.md)), and a **server** that runs Proxmox VE ([Phase 4](../phase-4-proxmox-installation/README.md)) with the services on top. Storage (an HBA and drives) attaches to the server, and ZFS runs on the Proxmox host itself.

This phase has two jobs:

1. **General criteria** — how to pick each piece, so you can adapt the guide to different hardware.
2. **Your actual build** — the specific parts used in this homelab.

Prices and shop links are deliberately **not** in this phase: they go stale quickly. The Indonesian e-commerce buying guide stays in [design doc §15](../homelab-setup-guide.md#15-buying-guide-indonesian-e-commerce).

Hardware information is also spread across other documents; this phase is the place that explains the choices, and the others should link here:

| Also see | Location |
|---|---|
| Hardware & storage tables | [README — Hardware & Storage](../../README.md#hardware--storage) |
| Server specs and layout | [Design doc §5 — Your Hardware](../homelab-setup-guide.md#5-your-hardware-hp-elitedesk-800-g4-sff) |
| Router minimum specs | [Phase 2 — Minimum Hardware](../phase-2-opnsense-installation/README.md#minimum-hardware) |
| Hardware check before install | [Phase 3 Step 3.4](../phase-3-preparation/04-hardware-verification-checklist.md#step-34-hardware-verification-checklist) |

**Labels used below:** *Fact* has a source named next to it. *Opinion* is a judgment call. *Guess* is unverified.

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

See: [phase-2-opnsense-installation/](../phase-2-opnsense-installation/README.md)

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
| 2026-12-21 | Split into a folder: this README keeps the overview, checklist, troubleshooting and changelog; each step is now its own file (01-how-choose-hardware.md, 02-router-box.md, 03-server.md, 04-storage.md, 05-actual-build.md, 06-verify-hardware-arrival.md). Was `docs/phase-1-hardware-selection.md`. |
