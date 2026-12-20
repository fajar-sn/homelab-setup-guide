# Homelab Setup Guide — Phase 3
## Preparation

**Target:** Prepare hardware, download software and configure BIOS (the domain's move to Cloudflare is now [Phase 2 Step 2.8](phase-2-opnsense-installation.md#step-28-move-your-domains-dns-to-cloudflare))
**Timeframe:** Day 1 (1–2 hours)
**Prerequisite:** [Phase 2 — OPNsense Installation](phase-2-opnsense-installation.md) complete; LAN reachable at `192.168.5.1`, OPNsense web UI at `https://router.yourdomain.com` ([Phase 2 Step 2.9](phase-2-opnsense-installation.md#step-29-trusted-certificate-for-the-opnsense-web-ui-optional); `https://192.168.5.1` still works as a fallback, with a certificate warning)
**Outcome:** Hardware verified, Proxmox ISO on bootable USB
**Next:** [Phase 4 — Proxmox Installation](phase-4-proxmox-installation.md)
**Created:** 2026-05-01 · **Last updated:** 2026-12-20 (see [Changelog](#changelog))

---

## Table of Contents

1. [Phase 3 Overview](#phase-3-overview)
2. [BIOS Configuration](#step-31-bios-configuration)
3. [Download Proxmox VE ISO](#step-32-download-proxmox-ve-iso)
4. [Flash ISO to USB Drive](#step-33-flash-iso-to-usb-drive)
5. [Hardware Verification Checklist](#step-34-hardware-verification-checklist)

---

## Phase 3 Overview

### The Story in Plain Words

*New to IT? Read this first. Each step below also opens with an "In plain words" line. For single terms, see the [Plain-Language Glossary](../README.md#plain-language-glossary).*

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

### Step 3.1: BIOS Configuration

> 💬 **In plain words:** Flip a switch in the computer's basic settings (the BIOS, a bit like its fuse box) that lets it run several virtual computers at once.

> **Goal:** Enable CPU virtualization (VT-x) so Proxmox can run virtual machines.

#### 3.1.1: Access BIOS

1. **Power off** the HP EliteDesk 800 G4 completely
2. Power on → immediately press **F10** (repeatedly, not held)
3. BIOS setup screen appears

#### 3.1.2: Navigate to Virtualization Settings

```
BIOS Menu Path:
  ► Advanced
    ► Device Options
      ► Intel Virtualization Technology → Enable
```

**What you're looking for:**
- **Intel Virtualization Technology (VT-x)** → should show **Enabled** after change
- **VT-d** → leave as **Disabled** for now (only needed later for PCIe passthrough with HDD)

#### 3.1.3: Save & Exit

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

### Step 3.2: Download Proxmox VE ISO

> 💬 **In plain words:** Download the Proxmox installer, a complete install kit in one file, and check its fingerprint against the official one.

> **Goal:** Get the Proxmox installer. We're using Proxmox VE 9.x (latest stable).

#### 3.2.1: Download from Official Source

1. Go to **proxmox.com/en/proxmox-virtual-environment/overview**
2. Scroll to **Download** section
3. Download **Proxmox VE 9.x ISO** (latest stable)
   - File: `proxmox-ve_9.x-1.iso` (~1.2 GB)
   - Save to your laptop/desktop

**Alternative (faster):** Download via torrent from proxmox.com

#### 3.2.2: Verify ISO Integrity (Optional but Recommended)

1. In the same directory, download the **SHA256 checksum file**
2. On Linux/Mac:
   ```bash
   sha256sum -c proxmox-ve_9.x-1.iso.sha256
   ```
3. On Windows: Use **7-Zip** → right-click ISO → **CRC SHA**
4. Compare with published checksum on proxmox.com ✅

---

### Step 3.3: Flash ISO to USB Drive

> 💬 **In plain words:** Write the install kit onto a USB stick so the server can start from it. This erases everything on the stick.

> **Goal:** Create a bootable USB installer for Proxmox.
> **Hardware:** USB 3.0 drive, 4GB+ capacity

#### 3.3.1: Prepare USB Drive

1. Insert USB drive into your laptop
2. **⚠️ WARNING:** This will erase everything on the USB drive
3. Download **Balena Etcher** (free):
   - **Windows:** balena.io/etcher → download `.exe`
   - **Mac:** balena.io/etcher → download `.dmg`
   - **Linux:** `sudo apt install balena-etcher-electron`

#### 3.3.2: Flash with Etcher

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

### Step 3.4: Hardware Verification Checklist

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

See: [phase-4-proxmox-installation.md](phase-4-proxmox-installation.md)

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
| 2026-12-18 | Moved Domain & DNS Setup (old Step 3.1, the move to Cloudflare) to [Phase 2 Step 2.8](phase-2-opnsense-installation.md#step-28-move-your-domains-dns-to-cloudflare), so the OPNsense certificate step can follow it; old Steps 3.2–3.5 are now 3.1–3.4; Target, Outcome and checklist updated. |
| 2026-12-20 | The OPNsense web UI address is now `https://router.yourdomain.com` (set up in Phase 2 Step 2.9) instead of `https://192.168.5.1`; DNS server, ping and ACL references keep the IP. |
| 2026-12-20 | Added "The Story in Plain Words" (an everyday analogy for this phase, with a story-to-real-thing table) and an "In plain words" line under every step, for readers without an IT background. No technical content changed. |
