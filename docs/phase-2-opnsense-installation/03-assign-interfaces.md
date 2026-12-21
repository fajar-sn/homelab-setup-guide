# Step 2.3: Assign Interfaces (WAN / LAN)

**Phase:** [Phase 2 — OPNsense Installation](README.md) · **Previous:** [Step 2.2: Boot the Installer & Install OPNsense](02-boot-installer-install-opnsense.md) · **Next:** [Step 2.4: First Login & Setup Wizard](04-first-login-setup-wizard.md)  
**Created:** 2026-09-27 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Tell OPNsense which socket faces the internet (WAN) and which faces your home (LAN), so the guard never mixes up the outside and inside doors.

After reboot, the console presents an interface-assignment prompt.

> **Hardware note — Fujitsu Futro S940 + HPE 366FLR:** this box exposes two different NIC chipsets to FreeBSD/OPNsense, under two different driver names:
>
> | Physical port(s) | Chipset | FreeBSD driver | Recommendation |
> |---|---|---|---|
> | Onboard RJ45 (built into the S940) | Realtek RTL8111G | `re0` | **Don't use for WAN/LAN.** The FreeBSD `re` driver has long-documented stability issues on OPNsense/pfSense under sustained load — watchdog timeouts and link flaps ([serverbuilds.net Realtek stability guide](https://forums.serverbuilds.net/t/guide-resolve-realtek-nic-stability-issues-on-freebsd-freenas-truenas-pfsense-2-4-4-2-4-5-2-5-0-opnsense-use-2-5gb-realtek/3555), [OPNsense forum — Realtek NIC](https://forum.opnsense.org/index.php?topic=22019.0)). The FUTO Self-Managed Guide you're following is blunter about it: *"Avoid Realtek at all costs... Don't ever mix Realtek chipsets with FreeBSD based firewalls."* Leave it uncabled/unassigned for now.
> | 4× RJ45 on the HPE 366FLR (fitted via a FlexibleLOM→PCIe adapter bracket — the 366FLR is a FlexibleLOM card, not native PCIe, so it needs that bracket to physically fit the S940's slot) | Intel I350 | `igb0`–`igb3` | **Use these for WAN and LAN.** `igb` is the reference-quality NIC driver on FreeBSD/OPNsense — and the Intel 350 is literally one of the two example "good NICs" the FUTO guide names outright, so this card is exactly on-script for the guide you're working from. |
>
> `igb0`–`igb3` numbering follows PCI bus enumeration order and is **not guaranteed to match the 1/2/3/4 printed on the card bracket** — don't assume "port 1" on the card is `igb0`. Identify each port physically with the auto-detect trick in step 2 below, rather than guessing from the label.

1. If asked about VLANs, type **n** unless you specifically planned a VLAN setup now — this guide's planned IoT VLAN is added later as a tagged interface on top of LAN, not a separate physical port, so it doesn't need deciding here
2. For each interface it asks for (WAN, then LAN, then any optional interfaces), type **`a`** at the prompt to auto-detect instead of typing an interface name by guess:
   - Unplug all Ethernet cables from the box first
   - When prompted for **WAN**, plug in only the cable going to the ONT — the console detects the link coming up and assigns that interface automatically
   - When prompted for **LAN**, plug in only the cable going to your switch — repeat the same trick
   - When asked whether to configure an optional interface (**OPT1**, then **OPT2**), answer **y** and repeat the same plug-in-one-cable-and-auto-detect trick for each

   (Standard OPNsense/pfSense flow — the WAN/LAN/auto-detect steps are documented verbatim; the console also loops back and asks "configure an optional interface?" after LAN for exactly this purpose, though the exact wording isn't reproduced in the docs below. See [OPNsense — Interface configuration](https://docs.opnsense.org/manual/interfaces.html), [Netgate — Assign Interfaces](https://docs.netgate.com/pfsense/en/latest/install/assign-interfaces.html).)
   - If your OPNsense version's wizard doesn't loop for optional interfaces, skip ahead and add them afterward from the web GUI instead: **Interfaces → Assignments** → pick the unassigned `igb2`/`igb3` device from the dropdown → **+ Add**. Functionally identical to doing it in the console.
3. Press Enter to confirm

**Recommended mapping for this hardware** (keeps this guide's existing single-WAN/single-LAN architecture, plus your two extra i350 ports as optional interfaces):
- **WAN** → `igb0` (first auto-detected i350 port) → ONT
- **LAN** → `igb1` (second auto-detected i350 port) → switch
- **OPT1** → `igb2`
- **OPT2** → `igb3`
- `re0` (onboard Realtek) → leave unassigned/uncabled

> **OPT1/OPT2 are created but inert until configured.** Assigning them here just maps the physical port to a name — OPNsense leaves a newly-assigned optional interface disabled, with no IP address, DHCP, or firewall rules, until you go into **Interfaces → [OPT1]** and set it up (Step 2.6.3 walks through giving both a static IP, DHCP, and a firewall rule). Deciding what each one is *for* (a second LAN segment, a DMZ, a dedicated storage/NAS network, a LAGG member, etc.) is a separate decision you can make later, per whatever phase ends up using it — no need to lock that in now.

**Verify before proceeding:**
- [ ] WAN interface is connected to the ONT, not the LAN switch
- [ ] LAN interface is connected to the switch that everything else (Proxmox, laptops) plugs into
- [ ] **Interfaces → Overview** in the web GUI shows WAN/LAN mapped to `igb0`/`igb1`, and OPT1/OPT2 mapped to `igb2`/`igb3` — none of them mapped to `re0`

> **Cause of most early confusion:** swapping WAN and LAN — if the web GUI isn't reachable at `192.168.5.1` after this step, this is the first thing to check.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-2-opnsense-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
