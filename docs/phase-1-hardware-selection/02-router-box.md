# Step 1.2: Router Box

**Phase:** [Phase 1 — Hardware Selection](README.md) · **Previous:** [Step 1.1: How to Choose Hardware (General Criteria)](01-how-choose-hardware.md) · **Next:** [Step 1.3: Server](03-server.md)  
**Created:** 2026-10-19 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Pick the box that will guard your front door: a small, quiet computer with at least two network sockets, one facing the internet and one facing your home.

**What the router box does:** runs OPNsense — firewall, DHCP, DNS, and the Tailscale subnet router — as a separate machine from the Proxmox host.

**Opinion — why a separate box:** the network keeps working while you reboot, upgrade or break the Proxmox host.

**Choose by:**
- **Ports.** Two are required (WAN, LAN). This build uses more: WAN, LAN (carrying the Wi-Fi mesh), OPT1 (the server) and OPT2 (spare). See [Phase 2 Step 2.3](../phase-2-opnsense-installation/03-assign-interfaces.md#step-23-assign-interfaces-wan--lan) for the interface mapping.
- **NIC chipset.** Intel (`igb` driver) for every port you use. A Realtek port may exist on the board; leave it unused.
- **Size.** Anything meeting the sizing in Step 1.1 is enough. A small, low-power, quiet machine is the right fit (*opinion*).

**This build:** Fujitsu Futro S940 plus an HPE 366FLR 4-port Intel I350 card (see Step 1.5).

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-1-hardware-selection.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
