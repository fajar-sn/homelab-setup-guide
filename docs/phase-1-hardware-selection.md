# Homelab Setup Guide — Phase 1
## Hardware Selection

> 🚧 **Draft skeleton.** This phase has structure only. Content is pending owner decisions (RAM size, drive choice, where ZFS lives) and a check of the FUTO guide's hardware advice. Do not treat any section below as final.

**Target:** Choose and acquire the hardware this guide runs on — a router box, a server and storage — using general criteria first, then record the actual build and why it was chosen
**Timeframe:** Planning and purchasing time, not an install day (hours of research; delivery times vary)
**Prerequisite:** None — this is the first phase
**Outcome:** Router box, server and storage chosen, bought and physically on hand, ready for [Phase 2 — OPNsense Installation](phase-2-opnsense-installation.md)
**Next:** [Phase 2 — OPNsense Installation](phase-2-opnsense-installation.md)
**Created:** 2026-10-19 · **Last updated:** 2026-10-19 (see [Changelog](#changelog))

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

This guide uses two separate machines: a dedicated **router box** that runs OPNsense ([Phase 2](phase-2-opnsense-installation.md)), and a **server** that runs Proxmox VE ([Phase 4](phase-4-proxmox-installation.md)) with the services on top. Storage (an HBA and drives) attaches to the server.

This phase has two jobs:

1. **General criteria** — how to pick each piece, so you can adapt the guide to different hardware.
2. **Your actual build** — the specific parts used in this homelab, and why.

Hardware information is currently spread across several places; this phase will consolidate it and the others will link here:

| Today | Location |
|---|---|
| Hardware & storage tables | [README — Hardware & Storage](../README.md#hardware--storage) |
| Server specs and rationale | [Design doc §5 — Your Hardware](homelab-setup-guide.md#5-your-hardware-hp-elitedesk-800-g4-sff) |
| Router minimum specs | [Phase 2 — Minimum Hardware](phase-2-opnsense-installation.md#minimum-hardware) |
| Hardware check before install | [Phase 3 Step 3.5](phase-3-preparation.md#step-35-hardware-verification-checklist) |

---

### Step 1.1: How to Choose Hardware (General Criteria)

> **To be written.** Planned scope: the criteria that matter for each role (CPU, RAM, NICs, idle power draw, noise, size, expandability, new vs used), and how to weigh them against budget.

---

### Step 1.2: Router Box

> **To be written.** Planned scope: why a dedicated box instead of a virtualized router, minimum NIC count (WAN + LAN, optional OPT1/OPT2), sizing per the OPNsense hardware guide, and what to avoid.

---

### Step 1.3: Server

> **To be written.** Planned scope: why a small-form-factor business PC, CPU generation and virtualization support (VT-x), RAM sizing for the planned services, NVMe for the OS, and expansion slots for an HBA.

---

### Step 1.4: Storage (HBA and Drives)

> **To be written — blocked on owner decisions.** Planned scope: HBA choice and firmware mode, drive class (new vs used enterprise), health checks before trusting a used drive, and how many drives the pool needs. Depends on the open ZFS-location, encryption and RAM decisions.

---

### Step 1.5: Your Actual Build

> **To be written — blocked on owner decisions.** Planned scope: a table of the parts actually in use (router box, server, NVMe, RAM, HBA, drives), with the reason for each choice and the price paid.

---

### Step 1.6: Verify Hardware on Arrival

> **To be written.** Planned scope: absorb the hardware checks currently in [Phase 3 Step 3.5](phase-3-preparation.md#step-35-hardware-verification-checklist), plus checks for the router box and for used drives. Until then, Phase 3 Step 3.5 stays where it is.

---

## Testing & Verification Checklist

```
[ ] Router box chosen and on hand, with at least 2 NICs
[ ] Server chosen and on hand
[ ] Storage (HBA and drives) chosen and on hand
[ ] Actual build recorded in Step 1.5
```

---

## Troubleshooting

### Problem: *(to be written)*

Troubleshooting entries will be added once the steps above are written.

---

## Next Steps

**Phase 1 complete!** Your hardware is chosen and on hand.

**Phase 2 — OPNsense Installation:**
- Install OPNsense on the router box
- Configure WAN/LAN and DHCP/DNS
- Optionally set up Tailscale remote access early

See: [phase-2-opnsense-installation.md](phase-2-opnsense-installation.md)

---

*Last updated: 2026-10-19*

---

## Changelog

| Date | Change |
|---|---|
| 2026-10-19 | Initial Phase 1 (Hardware Selection) skeleton: structure and planned scope only; content pending owner decisions. |
