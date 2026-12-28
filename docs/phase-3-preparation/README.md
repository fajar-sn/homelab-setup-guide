# Homelab Setup Guide — Phase 3
## Preparation

**Target:** Prepare hardware, download software and configure BIOS (the domain's move to Cloudflare is now [Phase 2 Step 2.8](../phase-2-opnsense-installation/08-move-domain-s-dns-cloudflare.md#step-28-move-your-domains-dns-to-cloudflare))
**Timeframe:** Day 1 (1–2 hours)
**Prerequisite:** [Phase 2 — OPNsense Installation](../phase-2-opnsense-installation/README.md) complete; LAN reachable at `192.168.5.1`, OPNsense web UI at `https://router.yourdomain.com` ([Phase 2 Step 2.9](../phase-2-opnsense-installation/09-trusted-certificate-opnsense-web-ui.md#step-29-trusted-certificate-for-the-opnsense-web-ui-optional); `https://192.168.5.1` still works as a fallback, with a certificate warning)
**Outcome:** Hardware verified, Proxmox ISO on bootable USB
**Next:** [Phase 4 — Proxmox Installation](../phase-4-proxmox-installation/README.md)
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

---

## Table of Contents

Start with the [Phase 3 Overview](#phase-3-overview). Phase 3 is split into one file per step; work through them in this order:

1. [Step 3.1: BIOS Configuration](01-bios-configuration.md)
2. [Step 3.2: Download Proxmox VE ISO](02-download-proxmox-ve-iso.md)
3. [Step 3.3: Flash ISO to USB Drive](03-flash-iso-usb-drive.md)
4. [Step 3.4: Hardware Verification Checklist](04-hardware-verification-checklist.md)

- [Phase 3 Checklist](#phase-3-checklist)
- [Next Steps](#next-steps)
- [Changelog](#changelog)

---

## Phase 3 Overview

### The Story in Plain Words

*New to IT? Read this first. Each step below also opens with an "In plain words" line. For single terms, see the [Plain-Language Glossary](../../README.md#plain-language-glossary).*

This phase is **getting ready before a kitchen renovation**. Nothing gets installed yet. You only make sure everything is in place, so installation day goes smoothly.

First you open the house's **fuse box** (the computer's *BIOS*, the settings it reads before anything else starts) and flip one switch that is off by default. This switch (*VT-x*) lets one kitchen be split into **several separate kitchens** that cannot get in each other's way.

Then you **pick up the installation kit** (the Proxmox *ISO* file) from the official shop and check that **the seal on the box is unbroken** (the *checksum*). If the seal does not match, someone may have tampered with it, or it got damaged on the way.

You **load the kit into the van** (write the ISO to a USB stick) and finally **count the parts before you start assembling**, like checking all the screws are in the flat-pack box: is all the memory there, does the computer see its disk?

| In the story | The real thing |
|---|---|
| Fuse box | BIOS settings (press F10 at start-up) |
| Switch that allows several kitchens | VT-x (hardware virtualization) |
| Installation kit | Proxmox VE ISO file |
| Seal on the box | SHA256 checksum |
| Loading the van | Writing the ISO to a USB stick |
| Counting the screws | Hardware verification checklist (Step 3.4) |

---

## Phase 3 Checklist

```
[ ] VT-x enabled in BIOS
[ ] Proxmox VE ISO downloaded
[ ] ISO integrity verified (SHA256)
[ ] USB drive flashed with Proxmox ISO
[ ] NVMe SSD detected in BIOS
[ ] RAM shows 16 GB in BIOS
[ ] USB boot order set first
```

---

## Next Steps

**Phase 3 complete!** Your hardware is ready and USB installer is prepared.

**Phase 4 — Proxmox Installation:**
- Boot from USB and install Proxmox VE
- Configure network bridge for LXC containers
- Set static IP 192.168.6.10
- Update system and configure backup storage

See: [phase-4-proxmox-installation/](../phase-4-proxmox-installation/README.md)

---

*Last updated: 2026-12-20*
*Based on: HP EliteDesk 800 G4 SFF (i5-8500, 16GB DDR4, 500GB NVMe)*
*Network: IndiHome CGNAT → OPNsense → LAN 192.168.5.x (clients) and OPT1 192.168.6.x (servers)*

---

## Changelog

| Date | Change |
|---|---|
| 2026-05-01 | Initial Phase 0 (Preparation) guide written. |
| 2026-09-29 | Renumbered from Phase 0 to Phase 1 (file renamed `phase-0-preparation.md` → `phase-1-preparation.md`) to make room for the new OPNsense installation phase; no content changes. |
| 2026-10-19 | Renumbered from Phase 1 to Phase 3 (file renamed `phase-1-preparation.md` → `phase-3-preparation.md`) to make room for the new Phase 1 (Hardware Selection); step numbers, cross-references and anchors updated, no other content changes. |
| 2026-10-19 | Server-side address updated to the OPT1 subnet (`192.168.6.10`); footer now shows both subnets. |
| 2026-10-19 | Cloudflare Tunnel is now described as optional and not part of this build (it is not set up in Phase 7). |
| 2026-12-18 | Moved Domain & DNS Setup (old Step 3.1, the move to Cloudflare) to [Phase 2 Step 2.8](../phase-2-opnsense-installation/08-move-domain-s-dns-cloudflare.md#step-28-move-your-domains-dns-to-cloudflare), so the OPNsense certificate step can follow it; old Steps 3.2–3.5 are now 3.1–3.4; Target, Outcome and checklist updated. |
| 2026-12-20 | The OPNsense web UI address is now `https://router.yourdomain.com` (set up in Phase 2 Step 2.9) instead of `https://192.168.5.1`; DNS server, ping and ACL references keep the IP. |
| 2026-12-20 | Added "The Story in Plain Words" (an everyday analogy for this phase, with a story-to-real-thing table) and an "In plain words" line under every step, for readers without an IT background. No technical content changed. |
| 2026-12-21 | Split into a folder: this README keeps the overview, checklist, troubleshooting and changelog; each step is now its own file (01-bios-configuration.md, 02-download-proxmox-ve-iso.md, 03-flash-iso-usb-drive.md, 04-hardware-verification-checklist.md). Was `docs/phase-3-preparation.md`. |
