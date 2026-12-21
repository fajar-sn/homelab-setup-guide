# Step 1.5: Your Actual Build

**Phase:** [Phase 1 — Hardware Selection](README.md) · **Previous:** [Step 1.4: Storage (HBA and Drives)](04-storage.md) · **Next:** [Step 1.6: Verify Hardware on Arrival](06-verify-hardware-arrival.md)  
**Created:** 2026-10-19 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Write down exactly what was bought and why, so you (or a friend) can repeat or repair it later.

| Role | Part | Notes |
|---|---|---|
| **Router box** | Fujitsu Futro S940 | Intel Pentium Silver J5005 @ 1.50 GHz (4 cores / 4 threads), 4 GB RAM, 128 GB SSD — owner-reported |
| **Router NICs** | HPE 366FLR, 4× RJ45 Intel I350 (`igb0`–`igb3`), fitted through a FlexibleLOM→PCIe adapter bracket | Onboard Realtek RTL8111G (`re0`) left unused — source: [Phase 2 Step 2.3](../phase-2-opnsense-installation/03-assign-interfaces.md#step-23-assign-interfaces-wan--lan) |
| **Server** | HP EliteDesk 800 G4 SFF, Intel Core i5-8500 | Facts in Step 1.3 |
| **Server RAM** | 16 GB DDR4 UDIMM (2 × 8 GB at 2400 MT/s, 2 slots free) | Upgrade to 32 GB planned (2026-12-20) |
| **Server OS disk** | 500 GB NVMe | Owner-reported |
| **HBA** | LSI SAS2008-based card (`lspci`: Broadcom / LSI SAS2008 Fusion-MPT SAS-2 [Falcon], `1000:0072`, rev 03). Purchase listing: "LSI SAS2008 6Gbps SAS HBA 9220-8i P20 IT Mode", 8 internal ports on two SFF-8087 connectors, PCIe 2.0 x8 | **IT mode is the seller's claim, not verified** (see Step 1.4). The listing photo shows a full-height bracket; this server takes low-profile cards only — the fitted bracket is **to be confirmed** by the owner |
| **HBA cable** | Mini-SAS SFF-8087 → 2 × SFF-8482 breakout, 40 cm, used (per the purchase listing; the listing text is inconsistent, e.g. it also says "8084") | Used together with the HBA above (owner). Whether the cable carries drive power: **TBD** |
| **Data drives** | 2 × used 4 TB SAS, `SEAGATE DKS2E-H4R0SS` rev `7FA5` (model identity: see Step 1.4) | Owner-reported: both SMART-OK; 55,540 and 55,539 power-on hours (about 6.3 years); one drive has 2 grown defects, the other 0; no uncorrected errors. Both drives show four ~682.7 GB partitions with no recognised signature (`lsblk -f`, `wipefs -n` on the whole disk) |
| **Drive mounting / power** | Internal bays, connected to the HBA through the breakout cable (owner) | How the drives are powered: **TBD** |
| **Modem / ONT** | Huawei HG8145V5, IndiHome CGNAT | See [design doc §4](../homelab-setup-guide.md#4-recommended-architecture) |
| **Wi-Fi** | TP-Link Deco mesh on the LAN | Cannot tag VLANs per SSID — see the design doc's VLAN section |

**Why these parts:** *TBD — the owner's reasons for each choice (availability, price, power, noise) go here. Prices stay out of this phase by decision.*

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-1-hardware-selection.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
