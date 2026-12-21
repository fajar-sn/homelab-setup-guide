# Step 1.3: Server

**Phase:** [Phase 1 — Hardware Selection](README.md) · **Previous:** [Step 1.2: Router Box](02-router-box.md) · **Next:** [Step 1.4: Storage (HBA and Drives)](04-storage.md)  
**Created:** 2026-10-19 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Pick the main machine that will run all your services. What matters most: it can run several "virtual computers" at once, and it has room to grow.

**What the server does:** runs Proxmox VE, the LXC containers (network services, core services) and ZFS storage, and — later — a Home Assistant OS VM.

**Choose by:**
- **Virtualization.** VT-x is needed for virtual machines such as the planned Home Assistant OS VM (general knowledge, not confirmed here); the BIOS step is in [Phase 3 Step 3.1](../phase-3-preparation/01-bios-configuration.md#step-31-bios-configuration). VT-d is only needed for device passthrough; with ZFS on the host there is no HBA passthrough, so it is optional here.
- **Expansion.** A free PCIe slot for the HBA. Check whether the slot is low-profile only.
- **RAM.** Count idle use plus ZFS cache plus every VM and service you will run together. Decision for this build: **upgrade to 32 GB** (owner decision 2026-12-20, replacing "stay at 16 GB until a need appears"). The need: Immich recommends 8 GB ("Minimum 6GB, recommended 8GB" — [Immich — Requirements](https://docs.immich.app/install/requirements)) and a Jellyfin media server is planned. The EliteDesk 800 G4 SFF takes up to 64 GB in 4 slots (4 × 16 GB, per an HP-branded datasheet and HP Community; HP's QuickSpecs not opened). The budget is in [design doc §3](../homelab-setup-guide.md#ram-situation-no-nas-vm). The Home Assistant docs list 2 GB RAM, 2 vCPU and 32 GB disk as the VM minimum (audit fact-check, 2026-10-11).
- **Disk.** One NVMe for the OS and guests. Data goes on the ZFS pool, not the NVMe.
- **Power supply.** Check headroom for the drives you add; see Step 1.4.

**Facts about the chosen model (HP EliteDesk 800 G4 SFF), from the HP Maintenance & Service Guide c06472102 and Intel ARK, as recorded in the audit:**
- Expansion: one PCIe x16, one x16 slot running at x4, and two x1 slots — **low-profile cards only**. No cooling or cable-routing advice for an HBA in the guide.
- Power: a **250 W** supply (80 PLUS Platinum).
- Storage: two 3.5" bays, one 2.5" bay, three SATA 3.0 ports; two M.2 2280 slots and one M.2 2230 slot (for WLAN).
- CPU: Intel Core i5-8500 (6 cores / 6 threads, 3.0 GHz) supports AES-NI and VT-d; **no ECC**.
- Memory: four UDIMM slots, 64 GB maximum; 16 GB fitted as 2 × 8 GB (DIMM2 and DIMM4) running at 2400 MT/s, DIMM1 and DIMM3 empty (`dmidecode -t memory` on the host, 2026-12-20; [design doc §5](../homelab-setup-guide.md#5-your-hardware-hp-elitedesk-800-g4-sff)).

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-1-hardware-selection.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
