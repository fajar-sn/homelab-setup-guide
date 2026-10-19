# Homelab Setup Guide — Phase 2
## OPNsense Installation

**Target:** Install and configure OPNsense as the router/firewall — the foundation everything else in this guide sits behind
**Timeframe:** Day 1 (1–2 hours)
**Prerequisite:** [Phase 1 — Hardware Selection](phase-1-hardware-selection.md) complete — dedicated router hardware on hand (separate box from the Proxmox host), with at least 2 NICs (WAN + LAN)
**Outcome:** OPNsense running at `https://192.168.5.1`, WAN connected to your ISP modem/ONT, LAN serving `192.168.5.0/24` to your own devices and OPT1 serving `192.168.6.0/24` to the server (Step 2.6.3) — optionally, Tailscale remote access to that LAN already working (Step 2.7), family members already invited (Step 2.7.8), DNSBL ad-blocking already extended to Tailscale clients (Step 2.7.9), all of it before Proxmox even exists
**Next:** [Phase 3 — Preparation](phase-3-preparation.md)
**Created:** 2026-09-27 · **Last updated:** 2026-10-19 (see [Changelog](#changelog))

---

## Table of Contents

1. [Phase 2 Overview](#phase-2-overview)
2. [Create Installation Media](#step-21-create-installation-media)
3. [Boot the Installer & Install OPNsense](#step-22-boot-the-installer--install-opnsense)
4. [Assign Interfaces (WAN / LAN)](#step-23-assign-interfaces-wan--lan)
5. [First Login & Setup Wizard](#step-24-first-login--setup-wizard)
6. [Configure WAN](#step-25-configure-wan)
7. [Configure LAN & DHCP](#step-26-configure-lan--dhcp)
8. [Remote Access via Tailscale (OPNsense Subnet Router)](#step-27-remote-access-via-tailscale-opnsense-subnet-router--optional-do-this-now-to-manage-the-rest-of-this-guide-from-anywhere)
9. [Testing & Verification Checklist](#testing--verification-checklist)
10. [Troubleshooting](#troubleshooting)

---

## Phase 2 Overview

### What We're Building

```
Internet (IndiHome — CGNAT, no public IP)
        │
        ▼
   ONT / Huawei modem (bridge/router mode)
        │  hands out 192.168.100.x via DHCP
        ▼
┌─────────────────────────────┐
│  OPNsense (dedicated box)   │
│  WAN: 192.168.100.x (DHCP)  │  ← from ONT
│  LAN: 192.168.5.1 (static)  │  ← your devices attach here
│  OPT1: 192.168.6.1 (static) │  ← the Proxmox host attaches here
└─────────────────────────────┘
        │
        ▼
   LAN devices on 192.168.5.0/24; Proxmox host and LXC containers on OPT1 192.168.6.0/24
```

OPNsense is a separate physical box from the Proxmox host — it goes in first, before the HP EliteDesk is even racked, because every later phase assumes a working LAN at `192.168.5.1` to plug into — and a configured OPT1 (`192.168.6.1`, Step 2.6.3) for the Proxmox host.

### Why a Dedicated Box Instead of a VM

Running the router as a VM on the same host it protects creates a chicken-and-egg problem (no network if the hypervisor is down or being reinstalled) and is why this phase exists *before* [Phase 3 — Preparation](phase-3-preparation.md) rather than after Proxmox is up.

### Minimum Hardware

Per the official [OPNsense hardware sizing guide](https://docs.opnsense.org/manual/hardware.html): minimum is a 1 GHz dual-core CPU with 3 GB RAM; recommended is a 1.5 GHz multi-core CPU, 8 GB RAM, and a 120 GB SSD. Any small x86_64 box with **2+ NICs** (one for WAN, one for LAN) meets this comfortably.

---

### Step 2.1: Create Installation Media

#### 2.1.1: Download the OPNsense Image

1. Go to **opnsense.org** → **Downloads**
2. Select:
   - **Architecture:** `amd64`
   - **Image type:** `dvd` (easiest for USB-write + install) or `nano` (if you want a pre-configured, no-install image on flash media)
   - **Mirror:** pick the nearest one
3. Download both the `.img.bz2` and its `.sig`/checksum file

#### 2.1.2: Verify the Download

```bash
# Verify checksum matches the published value before writing to USB
sha256sum OPNsense-*.img.bz2
```

> **Why:** A corrupted or tampered installer image is a bad thing to boot a router from. Don't skip this.

#### 2.1.3: Decompress and Write to USB

```bash
bzip2 -d OPNsense-*.img.bz2
```

**macOS:**
```bash
diskutil list                # find your USB drive, e.g. /dev/disk4
diskutil unmountDisk /dev/disk4
sudo dd if=OPNsense-*.img of=/dev/rdisk4 bs=64k
```

**Linux:**
```bash
lsblk                         # find your USB drive, e.g. /dev/sdX
sudo dd if=OPNsense-*.img of=/dev/sdX bs=16k status=progress
```

> ⚠️ **Double-check the target device.** `dd` overwrites without confirmation — pointing it at the wrong disk destroys data.

---

### Step 2.2: Boot the Installer & Install OPNsense

#### 2.2.1: Boot from USB

1. Insert the USB drive into the OPNsense box
2. Power on, enter the boot menu (usually `Esc`, `F#`, or `Del` within the first few seconds)
3. Select the USB drive as the boot device

#### 2.2.2: Log Into the Live Environment

At the login prompt:

```
login: installer
password: opnsense
```

Skip the **OPNsense Importer** prompt (that's only for restoring a config backup).

#### 2.2.3: Run Through the Installer Menu

```
1. Keymap selection       → default is fine unless you use a non-US layout
2. Install (UFS | ZFS)    → choose ZFS (recommended — more reliable, supports snapshots)
3. Partitioning (ZFS)     → default stripe (single disk)
4. Disk selection         → choose your target disk (e.g. da0, nvd0, ada0)
5. Last chance confirm    → Yes (this ERASES the selected disk)
6. Swap configuration     → Yes
7. Root password          → set a strong password now (don't leave the default)
8. Complete install       → reboot when prompted, remove the USB drive
```

> **Save the root password immediately** — it also gates the web GUI in the next step.

Source for this sequence: [OPNsense — Initial Installation & Configuration](https://docs.opnsense.org/manual/install.html).

---

### Step 2.3: Assign Interfaces (WAN / LAN)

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

### Step 2.4: First Login & Setup Wizard

> **Prefer to do this directly at the router PC, without a second laptop yet — the way the FUTO Self-Managed Guide walks through it?** Everything up through a working LAN IP can be done from the OPNsense console itself — monitor/keyboard plugged straight into the Fujitsu S940 — before you ever open a browser from another machine. This is FUTO's exact sequence (their step numbering, "Set Interface IP address" → option 2), applied to OPNsense's equivalent console menu:
>
> 1. At the console main menu (the same place Step 2.3's interface assignment ran), choose **`2) Set interface IP address`**
> 2. Select **LAN**
> 3. When asked "Configure IPv4 address LAN interface via DHCP?" answer **n** — FUTO's guide is explicit this is *not* asking whether LAN clients get DHCP (they will, separately, in step 4); it's asking whether the router's own LAN-side IP should be dynamic, which you don't want
> 4. Enter the new LAN IPv4 address — this guide uses **`192.168.5.1`** here rather than OPNsense's actual default of `192.168.1.1` (see note below for why)
> 5. Enter the subnet bit count — `24` for a standard `/24` (255.255.255.0), same as this guide already uses
> 6. When asked for an IPv4 upstream gateway address, press **Enter** for none (the LAN interface doesn't need one — OPNsense/the router *is* the gateway)
> 7. When asked to configure IPv6 via DHCP6, answer **y** or **n** — doesn't matter, this guide doesn't use IPv6
> 8. Back at the DHCP prompt: answer **y** to enable the DHCP server on LAN, then enter the start/end of your DHCP range — `192.168.5.150` to `192.168.5.254` (same range this guide uses in Step 2.6.2; `.2`–`.149` stays free for static reservations on the LAN; the Proxmox host is not on this subnet — it lives on OPT1, `192.168.6.10`)
>    - **Confirmed:** this console step enables **Dnsmasq DNS & DHCP**, not Kea — since OPNsense 25.7 Dnsmasq is the default DHCP service (it replaced the legacy ISC `dhcpd`), and Dnsmasq is what the console-level DHCP toggle now configures. That's the wrong service for this guide (see Step 2.6.2 for why — it also takes over DNS, which conflicts with Unbound). Before Step 2.6.3's Unbound setup, go to **Services → Dnsmasq DNS & DHCP → General** and uncheck **Enable** to fully turn it off, then set up **Kea** per Step 2.6.2 instead. Don't run both — they'll fight over the same lease pool.
> 9. When asked "Do you want to revert to HTTP as the webConfigurator protocol?" answer **n** (keep HTTPS)
>
> That's a working LAN with DHCP, entirely from the console. FUTO's own closing advice for this stage: once this is done, *"unplug the monitor, keyboard, and mouse from your [box]... you shouldn't need to directly connect to the [router] with a monitor and keyboard again unless something breaks."* Everything after this (Step 2.4.2's wizard screens for hostname/domain/DNS/timezone, and later phases' package installs, blocklists, etc.) genuinely needs the web GUI, so you do need a laptop/device on the LAN at some point — this just lets you defer that until the network layer itself is already up and the console is put away.
>
> Sources: FUTO Self-Managed Guide ([wiki.futo.org](https://wiki.futo.org/index.php/Introduction_to_a_Self_Managed_Life:_a_13_hour_%26_28_minute_presentation_by_FUTO_software), §"Changing the LAN IP" / "Finishing Up" — pfSense console, functionally identical menu on OPNsense), [OPNsense — WebGUI access / console menu behavior](https://docs.opnsense.org/troubleshooting/webgui.html), [Netgate — Console Menu Basics](https://docs.netgate.com/pfsense/en/latest/config/console-menu.html).
>
> **On the LAN subnet in step 4:** this guide deliberately does not use OPNsense's actual default (`192.168.1.0/24`) — see the note below Step 2.4.2 for the real reason behind `192.168.5.0/24` instead. If you're following along fresh, use `192.168.5.1` here now rather than discovering the reason after DHCP reservations and every later phase's service IPs already assume one or the other.

#### 2.4.1: Access the Web GUI

From a device on the LAN side (temporarily connect a laptop directly to the LAN port if nothing else is wired yet):

```
https://192.168.5.1/
```

Accept the self-signed certificate warning (expected — OPNsense hasn't issued a real cert yet).

Login:

```
username: root
password: <the root password you set in Step 2.2.3>
```

> OPNsense's documented factory default is `root` / `opnsense` ([OPNsense — Initial Installation](https://docs.opnsense.org/manual/install.html)); it applies only if you did not change the root password during the installer. This guide has you set one at installer step 7 (Step 2.2.3), so use that. If you skipped it, log in with the default and change it immediately.

#### 2.4.2: Run the Setup Wizard

Current OPNsense (25.x) presents this as 5 tabs: **Welcome → General Information → Network [WAN] → Network [LAN] → Deployment type**, then a final reload. If you're following along with a video tutorial (e.g. NetworkChuck's OPNsense series) whose screenshots look slightly different from what's below, that's just wizard-UI drift between OPNsense versions — same wizard, same fields, sometimes reflowed onto different tabs. **A few fields matter more than they look and are worth setting deliberately rather than copying whatever a video shows, for reasons specific to this guide's architecture (Kea DHCP, pure Unbound resolution, DNSBL blocklists) — flagged below.**

**Tab: General Information**

| Field | Your value | Notes |
|---|---|---|
| Hostname | `router` (or similar) | Not the same as `homelab.yourdomain.com` — that's the Proxmox host in Phase 3 |
| Domain | `yourdomain.com` | Or `home.arpa` if you don't want to tie this to your real domain |
| Language | Whatever you prefer | No functional impact |
| Timezone | Asia/Jakarta | |
| DNS Servers | `1.1.1.1`, `9.9.9.9` | Upstream resolvers — Unbound uses these |
| **Override DNS** | **Unchecked** | ⚠️ Its actual tooltip is *"Allow DNS servers to be overridden by DHCP/PPP on WAN"* ([source](https://github.com/opnsense/core/blob/master/src/opnsense/mvc/app/controllers/OPNsense/Core/forms/wizard_general_info.xml)) — checked means IndiHome's own DHCP-supplied DNS servers can silently replace the `1.1.1.1`/`9.9.9.9` you just set, undermining Unbound + the DNSBL blocklists from Step 2.6.4 later. Leave it **unchecked**, even if a tutorial you're following shows it checked |
| Enable Resolver | Checked | Turns Unbound on now instead of waiting for Step 2.6 |
| **Enable DNSSEC Support** | **Checked** | This is the DNSSEC toggle — doing it here is equivalent to (and earlier than) doing it later via Services → Unbound DNS → General |
| Harden DNSSEC data | **Checked (recommended)** | Tooltip: *"If this is disabled and no DNSSEC data is received, then the zone is made insecure"* — i.e. unchecked silently falls back to unvalidated DNS for a zone that's supposed to be signed but isn't presenting valid signatures (could mean a stripped/attacked response). Checked fails loudly (bogus) instead, which is what you want for an actual security control rather than the default demo-friendly setting some tutorials leave off |

**Tab: Network [WAN]**

| Field | Your value | Notes |
|---|---|---|
| Type | DHCP | Confirms the ONT hands out a `192.168.100.x`-range address |
| MAC / MTU / MSS / DHCP hostname | Leave blank | Not needed for this setup |
| **Block RFC1918 Private Networks** | **Unchecked** | Its own tooltip says why: *"This option should only be set for WAN interfaces that use the public IP address space"* ([source](https://github.com/opnsense/core/blob/master/src/opnsense/mvc/app/controllers/OPNsense/Core/forms/wizard_network_wan.xml)) — your WAN gets a private `192.168.100.x` address from the ONT, not a public one, so checking this would block your own legitimate WAN traffic. This one genuinely should stay unchecked, and matches what most OPNsense tutorials show too |
| Block bogon networks | Checked | Safe regardless of the private-address WAN situation above — blocks unallocated/reserved IANA space, unrelated to RFC1918 |

**Tab: Network [LAN]**

| Field | Your value | Notes |
|---|---|---|
| IP Address | `192.168.5.1/24` | This becomes the gateway for your LAN devices (the Proxmox host uses OPT1's `192.168.6.1`, Step 2.6.3) |
| Configure DHCP server | Checked | You'll replace this with Kea's own fuller config in Step 2.6.2 anyway, but leaving it checked here doesn't hurt |

**Tab: Deployment type**

| Field | Your value | Notes |
|---|---|---|
| Optimize for Multiwan | Unchecked | Single WAN in this guide |
| **Automatic DHCP/DNS registration** | **Unchecked** | ⚠️ Its tooltip reveals what it actually does: *"forward local dns requests for our domain... to Dnsmasq which is used as our default dhcp service... configure Dnsmasq to listen on port 53053 and install forwards to it from Unbound"* ([source](https://github.com/opnsense/core/blob/master/src/opnsense/mvc/app/controllers/OPNsense/Core/forms/wizard_deployment_type.xml)) — checking this spins up **Dnsmasq** as a DNS forwarder, which is exactly the conflict the note under Step 2.4's console-setup callout above already warns about (Dnsmasq vs. Kea/Unbound fighting over the same job). Leave unchecked even if a tutorial shows it checked — Step 2.6.2 sets up Kea DHCP instead, and Unbound alone (not Unbound+Dnsmasq) does the resolving |
| Optimize for IPsec | Unchecked | Not used in this guide. Verifying later: System → Settings → Tunables, searching `net.isr.maxthreads`, correctly shows **"No results found"** when this was left unchecked — that's the expected state, not an error; the tunable only gets created if this box was checked |

Also on this last screen: **Root password** — set again if you want to change it from Step 2.2.3.

**Action:** Click through **Next** on each tab, **Reload** at the end.

> **Why `192.168.5.0/24` instead of OPNsense's actual default (`192.168.1.0/24`):** changing the gateway IP itself buys **little real security** on its own — it's obscurity, not a control; the actual gatekeeping is the root password and the WAN default-deny firewall, both in place regardless of which subnet you pick ([HomePrivacyNetwork on this exact question](https://homeprivacynetwork.com/blog/featured/best-practices-for-changing-default-security-settings-on-wi-fi-routers/) — treats it as a minor supplementary measure, not the real protection).
>
> The actual reason is a VPN/routing collision, and it's the exact scenario the FUTO Self-Managed Guide itself uses to justify moving off the default (they land on `192.168.5.1/24` for this same reason — this guide follows suit): *"Let's say you're at a coffee shop. You connect via wifi. On their network, you are 192.168.1.3. You connect to your home network via your VPN, and you want to connect to your local mailserver… but you both have the same [router], which defaults everyone to 192.168.1.\*... Changing your home network to a less common IP range can mitigate this risk."* This guide's [Phase 7](phase-7-remote-access.md) advertises `192.168.5.0/24` as a Tailscale subnet route — and `192.168.1.0/24` (the address we're avoiding) is the single most common default LAN subnet on other routers (this ONT's own kind, most home Wi-Fi, hotel/cafe networks). If Tailscale were advertising that common default instead, connecting from any network using the same block would make your device's local routing silently win over the Tailscale route, breaking remote access to your own LAN exactly when you're away from home and need it ([Tailscale docs — overlapping subnet routes](https://tailscale.com/docs/reference/troubleshooting/network-configuration/lan-traffic-overlapping-subnets)). `192.168.5.0/24` is the LAN from here on (OPNsense `.1`, DHCP `.150`–`.254`, mesh clients); the server side (the Proxmox host at `.10`, CT100 at `.100`, CT101 at `.101`) is on OPT1 `192.168.6.0/24`, and Phase 7 advertises both subnets.

---

### Step 2.5: Configure WAN

1. **Interfaces → WAN**
2. Confirm **IPv4 Configuration Type: DHCP**
3. Under **Status → Interfaces**, confirm WAN shows an IP in the `192.168.100.x` range (or whatever range your ONT hands out)

> If the ONT is in router mode (not bridge mode) you'll get a private/CGNAT address here — that's expected and matches this guide's architecture (IndiHome CGNAT, no public IP). No port-forwarding will work from this WAN IP; that's why this guide uses Tailscale (an outbound-only mesh) instead of inbound port-forwards. A Cloudflare Tunnel is another outbound-only option, but it is optional and not part of this build.

> **VPN alternative to Tailscale:** OPNsense ships with OpenVPN, IPsec, and WireGuard built into core (no plugin required) under the **VPN** menu. A self-hosted OpenVPN/WireGuard server still needs an inbound-reachable endpoint, which the IndiHome CGNAT WAN above doesn't provide — that's the actual reason this guide uses Tailscale in [Phase 7 — Remote Access](phase-7-remote-access.md) instead of a self-hosted VPN, not a limitation of OPNsense itself. Source: [OPNsense — Virtual Private Networking](https://docs.opnsense.org/manual/vpnet.html).

---

### Step 2.6: Configure LAN & DHCP

#### 2.6.1: Confirm LAN Static IP

**Interfaces → LAN** → IPv4 Configuration Type: **Static** → `192.168.5.1/24` (set by the wizard in Step 2.4.2 — just verify it stuck).

#### 2.6.2: Set DHCP Range

> **No "Services → DHCPv4" menu?** The legacy ISC DHCP service is deprecated: OPNsense's DHCP manual says "ISC DHCP is end-of-life and no longer receives updates or security patches". It is **still present through the 25.x series** — the release notes recorded in the audit say 25.1 expected ISC to stay until 25.7 and likely move to a plugin for 26.1; 25.7 made **Dnsmasq** the default DHCP service; 26.1 moves ISC DHCP into a plugin (installed automatically on upgrade). Depending on your version you will see **Kea DHCP** and **Dnsmasq DNS & DHCP** under **Services**, and possibly an ISC plugin entry. This guide uses Kea. The installed OPNsense version is not recorded in this guide — check **System → Firmware**. Source: [OPNsense — DHCP](https://docs.opnsense.org/manual/dhcp.html) (the version history comes from the release notes as recorded in the audit §6.5, not re-read for this edit), [OPNsense forum — ISC DHCP deprecated](https://forum.opnsense.org/index.php?topic=51317.0).
>
> **Use Kea, not Dnsmasq, for this guide.** Dnsmasq bundles DNS *and* DHCP into one process — using it would mean Dnsmasq becomes your LAN's DNS resolver, which conflicts with this guide's design: Step 2.6.3 below (and [Phase 5](phase-5-network-services.md) Step 5.6.11) deliberately makes **Unbound** the one DNS resolver everything relies on for `*.yourdomain.com` host overrides. Kea is DHCP-only and runs alongside Unbound without stepping on it — same relationship the old ISC `dhcpd` had. Source: [OPNsense — Kea DHCP](https://docs.opnsense.org/manual/kea.html).

**Services → Kea DHCP → KEA DHCPv4 → Settings** (tab):
1. Under **Service**, check **Enabled**
2. Under **General settings** → **Interfaces**, select **LAN**
3. Optionally check **Firewall rules** to auto-permit DHCP traffic on LAN
4. **Save**

**Services → Kea DHCP → KEA DHCPv4 → Subnets** (tab) → **+ Add**:
- **Subnet:** `192.168.5.0/24`
- **Pools:** `192.168.5.150 - 192.168.5.254`
- Leave **Auto collect option data** checked (it's on by default, and there's nothing to fill in for Routers/DNS while it's on — see note below)

**Save** → **Apply**.

> **Why there's no "Routers" or "DNS servers" field to fill in:** those fields exist in the Kea model, but the form hides them while **Auto collect option data** is checked. When checked, OPNsense's `setNodes()` scans all interfaces for one whose IPv4 address falls inside the subnet you just entered, and uses that interface's IP as both the `routers` (gateway) and `domain_name_servers` option for every client in this pool — unconditionally overwriting whatever you'd type manually, so there's no point unchecking it here. For `192.168.5.0/24`, that's LAN's own `192.168.5.1` — exactly the gateway and DNS resolver (Unbound) you want, with zero manual entry. Source: [opnsense/core — `KeaDhcpv4.php`, `setNodes()`](https://github.com/opnsense/core/blob/master/src/opnsense/mvc/app/models/OPNsense/Kea/KeaDhcpv4.php). Only uncheck this if you ever need a subnet's gateway/DNS to be something *other* than the bound interface's own IP (uncommon).

Leave `192.168.5.2`–`192.168.5.149` free for static reservations on the LAN (Kea's **Reservations** tab is where those get added). The Proxmox host and the containers are **not** on this subnet: they live on OPT1 (`192.168.6.10`, `.100`, `.101`, outside OPT1's pool `.150`–`.254`) — see Step 2.6.3.

#### 2.6.3: Configure OPT1 / OPT2 (Static IP + DHCP)

> **OPT1 is required; OPT2 is optional.** From Step 2.3, OPT1 (`igb2`) and OPT2 (`igb3`) are mapped to physical ports but otherwise unconfigured — no IP, no DHCP, no firewall rules. **OPT1 is the server subnet** (`192.168.6.0/24`): the Proxmox host, the LXC containers and the Home Assistant VM attach to it, so configure it before Phase 4 and plug the server's network cable into the OPT1 port (`igb2`), not into the LAN switch. OPT2 (`192.168.7.0/24`) has no defined purpose yet — leave it unconfigured, or use it for a second segment or a DMZ later. Keep both out of `192.168.5.0/24` (LAN), `192.168.50.0/24` (planned IoT VLAN — see [homelab-setup-guide.md §12](homelab-setup-guide.md#12-iot-vlan--home-automation)), and `192.168.100.0/24` (ONT-side).

**1. Set a static IP — repeat for each interface:**

**Interfaces → [OPT1]**
1. Check **Enable interface**
2. **IPv4 Configuration Type:** Static IPv4
3. **IPv4 Address:** `192.168.6.1` / `24`
4. **Save** → **Apply changes**

**Interfaces → [OPT2]** — same steps, `192.168.7.1` / `24`.

**2. Add DHCP for each — Services → Kea DHCP → KEA DHCPv4:**

1. **Settings** tab → **Interfaces**: add **OPT1** and **OPT2** to the list alongside LAN, now that they have real subnets → **Save**
2. **Subnets** tab → **+ Add**, once per interface:

| Field | OPT1 | OPT2 |
|---|---|---|
| Subnet | `192.168.6.0/24` | `192.168.7.0/24` |
| Pools | `192.168.6.150 - 192.168.6.254` | `192.168.7.150 - 192.168.7.254` |

Leave **Auto collect option data** checked on both — same reasoning as Step 2.6.2: it'll auto-fill Routers/DNS as `192.168.6.1` and `192.168.7.1` respectively (each interface's own IP), no manual entry needed.

3. **Save** → **Apply**

**3. Add a firewall rule — without this, devices on OPT1/OPT2 get an IP but can't reach anything:**

Unlike LAN (which gets an "allow all" rule from the setup wizard in Step 2.4.2), OPNsense does **not** create any firewall rules automatically for a newly-configured optional interface — it defaults to block-everything until you add rules yourself.

**Firewall → Rules → OPT1** (repeat for **OPT2**) → **+ Add**:
- Action: **Pass**
- Source: **OPT1 net**
- Destination: **any**
- Description: `Allow OPT1 outbound`
- **Save** → **Apply**

> **Owner decision (2026-10-19):** the server's subnet (OPT1) keeps this allow-all rule. The segment that gets restricted rules is the planned IoT VLAN — see [design doc §12](homelab-setup-guide.md#12-iot-vlan--home-automation).
>
> This is a simple "allow all outbound" rule, same posture as LAN. If you later decide OPT1/OPT2 should be isolated from each other or from LAN (e.g. one becomes a DMZ), tighten this rule then — don't leave it this open if you land on a security-sensitive use case.

> **Remote access to OPT1/OPT2:** if you set up Tailscale in [Step 2.7](#step-27-remote-access-via-tailscale-opnsense-subnet-router--optional-do-this-now-to-manage-the-rest-of-this-guide-from-anywhere), also advertise these subnets in [Step 2.7.6](#276-advertise-the-lan-route) — otherwise devices on OPT1/OPT2 can't be reached over Tailscale.

Sources: [OPNsense — Kea DHCP](https://docs.opnsense.org/manual/kea.html), [OPNsense — Firewall Rules](https://docs.opnsense.org/manual/firewall.html), [Netgate — Configuring an OPT interface as an additional LAN](https://docs.netgate.com/pfsense/en/latest/solutions/xg-1537/opt-lan.html).

#### 2.6.4: Enable the Unbound Blocklist (Primary Ad-Blocking DNS)

> **DNSSEC check:** if you checked **Enable DNSSEC Support** back in [Step 2.4.2](#242-run-the-setup-wizard), it's already on — nothing more to do. If you skipped it or aren't sure: **Services → Unbound DNS → General** → check **Enable DNSSEC Support** → **Apply**.

**Services → Unbound DNS → Blocklists** (note: plural — this is a list, not a single settings page). There's no standalone master "Enable" toggle on this page; the play/refresh/stop icons top-right control the Unbound *service* itself, not blocklisting. You enable blocklisting by adding entries — **add five separate entries**, not one combined entry, so each can be tuned/disabled independently later:

**Entry 1 — primary ad/tracker blocking:**
1. Click the **+** button (bottom-right of the empty list)
2. **Enable** — leave checked
3. **Type of DNSBL** → under **"Hagezi Multi - Clean the Internet"** → **NORMAL - Relaxed/Balanced Blocking**
4. Leave Allowlist/Blocklist/Wildcard Domains and Source Net(s) blank
5. **Description**: `Primary ad/tracker blocking (Hagezi Normal)`
6. **Save**

**Entry 2 — security (different purpose from ads, worth having regardless of which ad-list you use):**
- **Type of DNSBL** → under **"General Blocklists"** → **Abuse.ch - ThreatFox IOC**
- **Description**: `Malware C2 threat intel`
- **Save**

**Entry 3 — stop browsers from bypassing this entirely via DoH:**
- **Type of DNSBL** → under **"Hagezi Targeted Lists"** → **DoH/VPN/TOR/Proxy Bypass**
- **Allowlist Domains**: `^(.*\.)?tailscale\.com$` — **required if you're doing [Step 2.7](#step-27-remote-access-via-tailscale-opnsense-subnet-router--optional-do-this-now-to-manage-the-rest-of-this-guide-from-anywhere) or [Phase 7](phase-7-remote-access.md)** (see note below — skip this field only if you're certain you'll never use Tailscale on this network)
- **Description**: `Block DoH/DoT bypass`
- **Save**

**Entry 4 — scam/phishing protection (different category from ads, not covered by Multi tiers):**
- **Type of DNSBL** → under **"Hagezi Targeted Lists"** → **Fake - scams / fakes**
- **Description**: `Scam/phishing sites (Hagezi Fake)`
- **Save**

**Entry 5 — survey/redirect popup networks (also not covered by Multi tiers):**
- **Type of DNSBL** → under **"Hagezi Targeted Lists"** → **Pop-Up Ads**
- **Description**: `Popup/survey ad networks (Hagezi)`
- **Save**

Then back on the list page, click **Apply** once for all five.

> **If you're comparing against NetworkChuck's (or another tutorial's) choice of lists:** I checked the actual OPNsense DNSBL catalog ([`Unbound.xml`, opnsense/core](https://github.com/opnsense/core/blob/master/src/opnsense/mvc/app/models/OPNsense/Unbound/Unbound.xml)) to compare properly rather than guess. A combination like *AdGuard List + Hagezi Multi PRO/PRO++ + Hagezi Fake + Hagezi Pop-Up Ads + OISD Ads + OISD Big* has real overlap in it: AdGuard List is already one of the upstream sources Hagezi's Multi tiers aggregate (same redundancy as the note below), and **OISD's own catalog label says it outright** — "Big Blocklist (**incl. Ads**)" — so enabling OISD's Ads list *and* Big list together is blocking the same domains twice, and running OISD Big alongside Hagezi Multi is also mostly-overlapping coverage from a second general-purpose aggregator (same class of redundancy as AdGuard List, just a different vendor). The two **targeted** lists — Fake/scams and Pop-Up Ads — are genuinely worth merging in (Entries 4–5 above): they're a separate catalog category ("Hagezi Targeted Lists"), not part of any Multi tier, so they're additive rather than redundant, and unlike Gambling/Anti-Piracy/Social Networks they block by a narrow, low-false-positive category. If you want stronger blocking than Multi-**NORMAL** provides, stepping up to **PRO** (or **PRO++** if you're fine with occasional allowlist upkeep) is a reasonable choice — that's a real tradeoff, not a mistake, just a stricter default than this guide starts with. One thing a from-scratch list like that commonly misses: it doesn't include anything from "DoH/VPN/TOR/Proxy Bypass" (Entry 3) — without it, Chrome/Android devices can quietly bypass all of the above via DNS-over-HTTPS regardless of which combination of lists you picked.

> **Why Hagezi Normal alone, not stacked with AdGuard List/EasyList/EasyPrivacy/Steven Black/YoYo:** Hagezi's Multi tiers already aggregate those same upstream sources — enabling them alongside Hagezi is pure redundancy (bigger memory footprint in Unbound, zero extra blocking). If Normal ever breaks a legitimate site, step down to **LIGHT**; if you want more coverage, step up to **PRO**/**PRO++** — avoid jumping straight to **ULTIMATE**, which needs regular allowlist maintenance. Community comparisons as of 2026 rate Hagezi as the most actively-maintained option, ahead of OISD/Steven Black, with an active feedback loop for false positives.
>
> **Why the DoH/VPN/TOR/Proxy Bypass list matters:** Chrome/Chromium is documented to fall back to its own DNS-over-HTTPS resolver (`dns.google`) for ads even when network-level DNS blocking is in place — silently defeating everything above on any Chrome-based browser or Android device with private DNS enabled. Firefox self-disables DoH when it detects filtering (a canary-domain check), but Chrome doesn't.
>
> **Why the Allowlist Domains line above is necessary — this isn't hypothetical, it's confirmed:** checking Hagezi's actual list source (`doh-vpn-proxy-bypass.txt`) shows a single entry, `||tailscale.com^` — the `||...^` syntax blocks the domain *and every subdomain of it*. This list's whole purpose is blocking VPN/proxy services that let people bypass network-level filtering, and Tailscale — being a VPN mesh network — legitimately fits that description from the list maintainer's point of view, even though it's exactly the tool this guide asks you to depend on for remote access. Left unfixed, this silently blocks `login.tailscale.com`, `controlplane.tailscale.com`, and `log.tailscale.com` — Tailscale's own documented required control-plane domains, all under the `tailscale.com` zone — breaking authentication and connectivity for every device on your LAN, not just OPNsense's own Tailscale client.
>
> Per OPNsense's own field documentation, **the Allowlist only applies within this same policy entry** — it must go on *this* DoH/VPN/TOR/Proxy Bypass entry specifically, not any other. Verify the fix with the **Tester** tab (Step 2.6.5) — `tailscale.com` should now report `"action"` as something other than `"Block"`.
>
> **On the exact regex — `^(.*\.)?tailscale\.com$`, not `(^|\.)tailscale\.com$`:** the naive-looking pattern doesn't actually work, and it's worth knowing why so you don't reintroduce it. I traced the real matching code (`scripts/unbound-dnsbl/lib/dnsbl.py` in opnsense/core) — the passlist regex is evaluated with Python's `re.match()`, which only ever attempts a match anchored at **position 0** of the string; it does not scan the middle of the string the way `re.search()` would. `(^|\.)tailscale\.com$` was written assuming the `\.` alternative could match a dot found *anywhere* in the string (like the one right before `tailscale` in `login.tailscale.com`) — but since matching only ever starts at position 0, and position 0 of `login.tailscale.com` is `l`, not `.`, that branch can never fire. It only ever matched the bare apex domain, which is exactly the symptom: `tailscale.com` passed, but `login.tailscale.com`, `controlplane.tailscale.com`, etc. stayed blocked. `^(.*\.)?tailscale\.com$` fixes this by making the "any subdomain prefix" part of the match itself, anchored correctly from the start: `(.*\.)?` optionally consumes everything up through the last dot before `tailscale.com` — matching the bare domain (zero repetitions) and any subdomain (one or more labels) alike.

Sources: [Tailscale — Using Tailscale with your firewall](https://tailscale.com/docs/integrations/firewalls), [hagezi/dns-blocklists — doh-vpn-proxy-bypass.txt source](https://github.com/hagezi/dns-blocklists/blob/main/adblock/doh-vpn-proxy-bypass.txt).
>
> **Deliberately not enabled:** OISD's NSFW list, and Hagezi's Gambling/Social Networks/Anti Piracy lists — these block by content category rather than ads/threats. This guide's own source material (the FUTO Self-Managed Guide's pfBlockerNG chapter) warns explicitly against this style of over-blocking: *"It is very easy to block too much and then not be able to log into youtube, receive email, visit your bank, etc. More isn't better here."* Add any of these later as their own separate entry if you specifically want that kind of content filtering (e.g. parental controls) — don't fold them into the entries above.

This is OPNsense's built-in equivalent to what pfSense users know as pfBlockerNG — it runs inside the same Unbound resolver, no separate package needed.

Sources: [Hagezi dns-blocklists — GitHub Discussions on list selection](https://github.com/hagezi/dns-blocklists/discussions/8909), [Pi-hole forum — Chromium DoH bypass](https://discourse.pi-hole.net/t/chromium-bypasses-pi-hole-by-tunneling-via-doh-solution-is-to-block-dns-google/71330), [XDA — DNS filters being bypassed](https://www.xda-developers.com/your-dns-filters-are-probably-being-bypassed-heres-how-to-fix-that/).

Source: [OPNsense — Unbound DNS](https://docs.opnsense.org/manual/unbound.html) (current page documents this exact list-based UI — the older single-page "Extended Blocklists" vendor doc I'd previously cited has since been removed, now 404), [opnsense/core — Unbound model source (`dnsbl.blocklist`)](https://github.com/opnsense/core/blob/master/src/opnsense/mvc/app/models/OPNsense/Unbound/Unbound.xml).

> This is also where [Phase 5 — Network Services](phase-5-network-services.md) Step 5.7 picks up — that phase assumes this blocklist is already active and AdGuard Home is a secondary/backup resolver only.

#### 2.6.5: Verify the Blocklist Actually Works

Test at the DNS layer first — this isolates whether *OPNsense* is blocking, independent of anything running in a browser:

1. **Services → Unbound DNS → Blocklists → Tester** tab → enter a known ad domain, e.g. `g.doubleclick.net` → it reports `"action": "Block"` and which list matched. This is instant and needs no other device.
   - **Don't test with the bare apex domain (`doubleclick.net` without a subdomain).** Blocklists deliberately exclude it — Google shares that root domain with non-ad infrastructure, so blocking it risks breaking unrelated services. Hagezi's Multi/Normal list (confirmed by checking its actual contents) blocks dozens of `doubleclick.net` *subdomains* — `g.doubleclick.net`, `static.doubleclick.net`, `fls.doubleclick.net`, the country-specific `ad.XX.doubleclick.net` ones — but never the bare domain itself. Testing the apex will always look "unblocked" even with a perfectly working setup.
   - **Limitation:** this tester only matches the exact domain against your lists locally — it can't follow CNAMEs (a domain that *resolves to* a blocked domain via CNAME won't show as blocked here even though real DNS resolution would catch it). For those, use **Interfaces → Diagnostics → DNS Lookup** instead, or query from a client directly:
     ```bash
     nslookup g.doubleclick.net 192.168.5.1
     ```
     Expected if blocked: `NXDOMAIN` or `0.0.0.0` — not a real IP. If this still resolves to a real address, check (in order): the **Apply** button was clicked on the Blocklists list page after saving the entry (saving the dialog alone doesn't push config to the running Unbound), the list has finished its first download/compile (can take a minute+), and the entry's **Enable** checkbox is still checked in the list view.

2. **Only then**, test in a real browser — and this is where it matters that the *browser* isn't also blocking ads, or you can't tell which layer actually did the blocking. Before testing in Safari:
   - **macOS:** Safari menu → **Settings → Extensions** → disable every extension (ad blockers like AdGuard/1Blocker/Wipr register here); also check **Settings → Content Blockers** if that pane exists in your macOS version — some ad blockers use the older content-blocker API instead of the extensions API.
   - **iOS/iPadOS:** **Settings app → Apps → Safari → Extensions** (or **Settings → Safari → Extensions** on older iOS) → toggle off anything listed.
   - With all of that off, visit **https://adblock.turtlecute.org/** — the maintained, open-source continuation of d3ward's ad-blocker test — and confirm it reports blocks. If Safari has zero extensions and this still shows low blocking, the problem is upstream of the browser (check step 1 again); if Safari *does* have something enabled, disable it first — otherwise you're testing Safari's blocker, not OPNsense's.
   - **Set realistic expectations for the score.** The site's own docs say a DNS-only filter should typically land around 40–60% (it can't touch its 4 cosmetic/script checks, which need a browser extension) — but a comprehensive blocklist combo (like Hagezi Normal + ThreatFox + DoH-bypass) commonly scores much higher than that, because blocking a domain at DNS level also prevents anything hosted *on* that domain from loading, which cascades into passing the cosmetic/script checks too. **Avoid other "ad blocker test" sites that push a paid product or a "buy this blocker" discount** — several exist that are themselves ad-monetized, and openly admit their own checks are heuristic/unreliable (e.g. "test has most likely passed"); a low score there often reflects the test's own blind spots (image-based banner ads, which are inherently hard to catch at any network level) rather than a real gap in your setup.

> **Confirmed result (this guide's actual setup, tested):** with Hagezi Multi upgraded from NORMAL to **PRO++**, plus the two targeted lists from Step 2.6.4 (Fake-scams, Pop-Up Ads), on top of ThreatFox and DoH/VPN/TOR/Proxy Bypass — the turtlecute-style test scored **88% (116/132, 116 blocked)**. That test's own stated ceiling for a DNS-only setup is ~97% (128/132 — the other 4 checks are cosmetic/script-based and structurally need a browser extension, no DNS resolver can pass them), so 88% means roughly 91% of the DNS-blockable host category (116/128) was actually caught — well above the 40–60% baseline the site itself calls normal, and close to the practical ceiling. A separate, less reliable test (the paid-upsell kind flagged above) scored 63/100 on the same setup — its failures were concentrated in the banner/image-heuristic category it already admits is unreliable, and its contextual-ad/tracker checks (Google AdSense, Yandex Direct, Hotjar, Yandex Metrica) all passed. No broken legitimate sites reported so far at PRO++ — worth continuing to watch for that over the next few days, per the gradual-tuning approach in the note above (Step 2.6.4).

Sources: [OPNsense forum — Unbound DNSBL "check what's blocked?"](https://forum.opnsense.org/index.php?topic=20580.0), [Apple Support — Change Extensions settings in Safari on Mac](https://support.apple.com/guide/safari/extensions-sfri32153/mac).

#### 2.6.6: Set Up DNS over TLS (Encrypt Upstream Queries)

DNSSEC (Step 2.4.2) validates that upstream answers are *authentic* — it doesn't hide *what you're asking*. Anyone on the path between OPNsense and `1.1.1.1`/`9.9.9.9` (your ISP, in IndiHome's case) can otherwise see every domain OPNsense/Unbound resolves, in plaintext, since it's talking to those two servers over ordinary port 53. DNS over TLS (DoT) encrypts that specific hop. The two are complementary, not a replacement for each other.

1. **Services → Unbound DNS → DNS over TLS**
2. Leave **Use System Nameservers** unchecked at the top — checking it makes Unbound ignore everything below and fall back to whatever's in System → Settings → General (including WAN-DHCP-supplied DNS if Override DNS ever got checked) — the opposite of what Step 2.4.2 set up
3. **+ Add** → first entry:
   - **Enabled**: checked
   - **Domain**: leave blank (applies to all queries)
   - **Server IP**: `1.1.1.1`
   - **Server Port**: `853`
   - **Forward first**: unchecked
   - **Verify CN**: `cloudflare-dns.com`
   - **Description**: `Cloudflare`
   - **Save**
4. **+ Add** a second entry the same way, for redundancy:
   - **Server IP**: `9.9.9.9`, **Verify CN**: `dns.quad9.net`, **Description**: `Quad9`
   - **Save**
5. **Apply**

Two blank-domain entries aren't a conflict — OPNsense groups all entries sharing the same domain (blank = `.`, i.e. everything) into one Unbound `forward-zone`, with each becoming its own `forward-addr` line ([source — `dot.conf` template, opnsense/core](https://github.com/opnsense/core/blob/master/src/opnsense/service/templates/OPNsense/Unbound/core/dot.conf)), so Unbound has both as upstream options rather than picking only one.

**Verify:** `openssl s_client -connect 192.168.5.1:853` isn't meaningful (that's not where the TLS connection originates — OPNsense is the client here, not a DoT server); instead check **Services → Unbound DNS → Statistics** after a few minutes of normal traffic, or watch `tcpdump -i <wan_if> port 853` on the WAN side of OPNsense while a LAN device does a DNS lookup — you should see encrypted traffic on 853, not plaintext on 53, leaving the router.

> The plain `1.1.1.1`/`9.9.9.9` you entered in Step 2.4.2's **DNS Servers** field still exists in `System → Settings → General`, but with **Use System Nameservers** unchecked here, Unbound (and therefore every LAN client + the blocklists) resolves through the encrypted DoT entries above instead — that field now mostly just serves OPNsense's own system-level lookups outside of Unbound.

#### 2.6.7: Enable Unbound DNS Reporting (Optional)

**Reporting → Unbound DNS** → check **Enabled** → **Apply**. If a banner still says "Local gathering of statistics is not enabled" right after checking the box, that's just the page not having reloaded state yet — click Apply and it should clear.

> **If you're following a video tutorial and its Reporting page looks different (one combined "Reporting: Settings" page with a "Round-Robin-Database"/RRD toggle and a "Collected Reports" deletion list):** that's an older OPNsense version. Current versions split this into separate pages per subsystem — **Reporting → Unbound DNS** (what you just enabled, DNS-specific stats) and **Reporting → Health** (the general RRD graphing backend for CPU/memory/gateway-quality/etc., labeled just "Enabled" there too — [source](https://github.com/opnsense/core/blob/master/src/opnsense/mvc/app/controllers/OPNsense/Diagnostics/forms/systemhealth.xml), help text: *"Enables the RRD graphing backend"*, confirming it's the same setting under a new page). Enable **Reporting → Health** as well if you want the full system graphs the older tutorial shows, not just DNS stats — nothing is missing, it's just reorganized.

---

### Step 2.7: Remote Access via Tailscale (OPNsense Subnet Router) — Optional, Do This Now to Manage the Rest of This Guide From Anywhere

**Why here, and not wait for Phase 7:** Proxmox doesn't exist yet at this point in the guide, and OPNsense is architecturally the right place for the subnet router anyway — it's the first thing that exists, it's always-on, and it already has full visibility of the LAN. Setting it up here means every later phase that's just SSH/HTTPS configuration work (most of Phase 5 and Phase 6) can genuinely be done from anywhere, the moment each device gets an IP on `192.168.5.0/24` — the only things that still require being physically present are the truly physical steps (racking hardware, flashing/booting USB installers, plugging cables). [Phase 7](phase-7-remote-access.md) doesn't repeat this setup on Proxmox — one subnet router is enough (see the correction below) — it covers split-DNS, client devices, and inviting family instead.

**Correction (this used to say "do both, it's free redundancy" — that overstated the case):** Tailscale's subnet-router HA failover requires the standby node to still have its own working connection to Tailscale's control plane — "if a subnet router is disconnected from the control plane for more than 15 seconds, traffic will be routed to another subnet router" ([Tailscale — Subnet Router HA](https://tailscale.com/kb/1115/high-availability)). In this topology Proxmox has no path to the internet other than through OPNsense's own routing/NAT, so the specific example this section used to give — "if OPNsense is mid-reboot, Proxmox's route keeps you connected" — is wrong: during an OPNsense reboot, Proxmox loses its own path to the control plane at the same moment, so it can't fail over either. Running Tailscale on both OPNsense and Proxmox only helps against a narrower failure (the `os-tailscale` plugin/process crashing on OPNsense while OPNsense's actual routing/firewall keeps working) — not against OPNsense itself being down. For a single-router home LAN where you have physical access to fix OPNsense yourself, that narrow case usually isn't worth a second subnet router's added complexity (a second node's Tailscale keys/attack surface to maintain). **Recommendation: do this step here in Phase 2, and skip installing Tailscale on Proxmox in [Phase 7](phase-7-remote-access.md) — one subnet router is enough.**

**Prerequisite:** a Tailscale account — see [Phase 7 Step 7.1](phase-7-remote-access.md#step-71-create-tailscale-account) if you don't have one yet (free tier, sign up with Google/GitHub/Microsoft).

**Requires OPNsense 25.1.1 or later** (matches what you're already running, given Step 2.6.2's Kea/Dnsmasq situation).

#### 2.7.1: Install the Tailscale Plugin

**System → Firmware → Plugins** → check **Show community plugins** (if the list looks empty/short) → find **os-tailscale** → **Install**.

#### 2.7.2: Authenticate

1. In a browser: **https://login.tailscale.com/admin/settings/keys** → **Generate auth key** — leave **Reusable** off (only authenticating this one node), **Ephemeral** off (OPNsense is permanent, don't auto-remove it if briefly offline), **Tags** off (not needed) → **Generate key** → copy it
2. OPNsense: **VPN → Tailscale → Authentication** → toggle **advanced mode** on (top-left of the page, next to the gear icon) — **Pre-authentication Key** is hidden by default and only appears once advanced mode is on → paste the key there → **Apply**
3. Continue through Step 2.7.3 (enable the service) and Step 2.7.4 (assign/enable the interface), then check **VPN → Tailscale → Status → General**. **Don't assume the pre-auth key alone finished the job** — in practice this plugin can still leave `BackendState` as `NeedsLogin` with an `AuthURL` provided, even with a key set. If you see that, open the `AuthURL` shown there in any browser and approve the login — that's what actually completes registration. Refresh the Status page afterward; `BackendState` should read `Running` once it's done, and the machine will then appear in the Tailscale admin console.
   - If the `AuthURL` link itself errors out (the single-use key it was tied to may have gotten consumed by an earlier failed attempt — e.g. if DNSBL was still blocking `login.tailscale.com`/`controlplane.tailscale.com` at the time, see Step 2.6.4 Entry 3), generate a fresh key and repeat step 2, then check Status again for a new `AuthURL`.

#### 2.7.3: Enable the Service

**VPN → Tailscale → Settings**:
- Check **Enabled**
- **Uncheck "Accept DNS"** (it's checked by default — turn it off). This lets Tailscale's control plane push its own DNS settings onto the host, overriding what it resolves through; OPNsense's own Unbound needs to stay the one source of truth for OPNsense's own DNS. This checkbox is the GUI equivalent of Tailscale's `--accept-dns=false` CLI flag.
- Leave **Listen Port** (`41641`), **Advertise Exit Node** (unchecked), **Use Exit Node** (`None`), and **Accept Subnet Routes** (unchecked) at their defaults — none of those are relevant to this guide's setup (OPNsense is advertising a route here, not consuming one, and isn't meant to be an exit node for other tailnet traffic)
- **Apply**

#### 2.7.4: Assign the Tailscale Interface

This is two separate pages, not one — easy to miss since nothing on the first page hints you need the second:

1. **Interfaces → Assignments** → **+** → in the **Edit Assignment** dialog: **Device** should already show `tailscale0` selected, set **Description** to `Tailscale`, leave **Lock** checked, leave **Identifier** blank (auto-assigned, e.g. `opt4`) → **Save**
2. The **Enable Interface** checkbox is *not* on that dialog. Instead, go to the left sidebar: **Interfaces → [Tailscale]** (a new entry that now appears there, named after the Description you just set) → check **Enable Interface** (Lock/Identifier/Device are already filled in from step 1) → leave **IPv4/IPv6 Configuration Type** both set to `None` (this interface gets its address from the Tailscale daemon itself, not from OPNsense's normal interface IP assignment) → **Save**

#### 2.7.5: Add a Firewall Rule

**Firewall → Rules → Tailscale** (new tab, appears after Step 2.7.4) → **+ Add** → Action **Pass**, Source: **Tailscale net**, Destination: **any** → Description: `Allow Tailscale to LAN` → **Save** → **Apply**

#### 2.7.6: Advertise the LAN Route

1. **VPN → Tailscale → Settings → Advertised Routes** → **+ Add** → enter `192.168.5.0/24` → optional description → **Save**
2. **If you did [Step 2.6.3](#263-configure-opt1--opt2-static-ip--dhcp), add the OPT subnets too** — repeat step 1 once per entry for `192.168.6.0/24` (OPT1) and `192.168.7.0/24` (OPT2), or whichever subnets you picked there. Tailscale only routes the exact subnets that are advertised: with just `192.168.5.0/24` listed, the router itself (`192.168.5.1`) still answers over Tailscale, but anything cabled to OPT1/OPT2 (e.g. the Proxmox host on `192.168.6.10`) does not.
3. **Click Apply** at the bottom of the Settings page. **Save** alone only stores the entry — in practice the new routes don't reach Tailscale, and don't show up in the admin console in the next step, until you Apply.
4. **https://login.tailscale.com/admin/machines** → find this OPNsense machine → **`...`** → **Edit route settings** → check the box next to **each** advertised subnet (`192.168.5.0/24`, plus `192.168.6.0/24` and `192.168.7.0/24` if you added them) → **Save**. Approving one subnet doesn't approve the others — every new route needs its own tick.

#### 2.7.7: Install Tailscale on Your Laptop/Phone and Test

Install same as [Phase 7 Step 7.4](phase-7-remote-access.md#step-74-install-tailscale-on-client-devices), sign in with the same account. Whether you need to manually enable route acceptance depends on the platform:
- **Windows** — yes, check **"Use subnet routes"**/**"Accept routes"** via the tray icon (per [Phase 7 Step 7.4.1](phase-7-remote-access.md#741-windows-laptop))
- **Android, iOS, macOS** — no toggle exists or is needed. These platforms automatically accept subnet routes the moment they're approved in the Tailscale admin console (which you just did in Step 2.7.6) — nothing to find or enable in the app itself.

Then, from **outside your home network** (mobile data, or a different Wi-Fi):

```bash
ping 192.168.5.1
```

Expected: replies from OPNsense. From here on, any device you bring onto `192.168.5.0/24` or `192.168.6.0/24` (the Proxmox host, LXC containers and Docker services are on OPT1) is reachable the same way, automatically — no per-device Tailscale config needed, since the whole subnet is already routed.

> **Disable key expiry now** (this is also what [Phase 7 Step 7.2](phase-7-remote-access.md#step-72-confirm-the-subnet-router-is-active) checks for later): **https://login.tailscale.com/admin/machines** → find this machine → **`...`** → **Disable key expiry**. If it expires while you're away, you lose remote access to your only router until you're physically there again.

#### 2.7.8: Invite Family Members (Optional, Do This Now Too)

There's nothing behind the LAN yet except OPNsense itself, but the account-level mechanics of adding another person — invite, their own login, their device approved, their client accepting the subnet route — don't depend on any later phase. Doing it now means every service you add from Phase 6 onward is reachable to them automatically, with zero extra setup per-service, since the whole subnet is already routed to them.

**Two ways to add someone, depending on trust level:**

| | Invite as tailnet member | Share just the OPNsense node |
|---|---|---|
| **Where** | Admin console → **Settings → Users** → **Invite member** | Admin console → **Machines** → OPNsense node → **`...`** → **Share** |
| **Scope** | Full tailnet — reaches every device you ever add | Only the OPNsense node, plus (if you tick the box) its advertised subnet |
| **Good for** | Spouse/kids — people you'd trust with LAN-wide access anyway | Someone who should only reach one specific future service, nothing else |

For immediate family, invite as a tailnet member:

1. **https://login.tailscale.com/admin/users** → **Invite member** → their email
2. They accept the invite email and sign in with **their own** account (not yours)
3. They install Tailscale from **https://tailscale.com/download** and sign in with that account
4. **https://login.tailscale.com/admin/machines** → their new device may need approval → click it → **Approve**
5. They enable route acceptance the same way you just did in Step 2.7.7 (Windows/Linux: manual toggle; Android/iOS/macOS: automatic)
6. From outside your home Wi-Fi, they test: `ping 192.168.5.1` — should reply from OPNsense

That's all there is to do at this point — there's nothing else on the LAN yet for them to reach. [Phase 7 Step 7.5](phase-7-remote-access.md#step-75-test-family-access) picks this back up once real services (Vaultwarden, Immich, etc.) exist, to actually test they can use them.

> **Access control note:** by default every tailnet member reaches every other device on it, including OPNsense's own admin UI and, later, Proxmox's. This guide's baseline restricts family members to DNS and the web proxy — apply the ACL in [Phase 7 Step 7.7.3](phase-7-remote-access.md#773-access-control-lists-acls--baseline) before you invite anyone to services.

#### 2.7.9: Configure DNS in Tailscale Admin (Extends Ad-Blocking to Tailscale Clients)

Like Step 2.7.8, this doesn't depend on Proxmox or any later phase — it only needs OPNsense's Tailscale (this step) and Unbound/DNSBL (Step 2.6.4) to already be running, both already true at this point. Doing it now means every Tailscale-connected device — yours and any family member's from Step 2.7.8 — gets the same ad/tracker blocking as devices on the home LAN, from day one, instead of only once you get to Phase 7.

**Two ways to configure this, with a real trade-off between them:**

| | Domain-restricted (only if your Tailscale plan/version offers it) | Global + Override DNS servers |
|---|---|---|
| `*.yourdomain.com` resolves over Tailscale once Phase 5/4 set it up | ✅ | ✅ |
| DNSBL ad-blocking applies to Tailscale clients | ❌ — only domain-matching queries go to OPNsense; ad domains resolve via the client's own local network DNS instead, bypassing Unbound entirely | ✅ — every query goes through OPNsense's Unbound, same as on the home LAN |
| Normal browsing if OPNsense/Unbound is ever down | Unaffected — falls through to normal internet DNS | Breaks until Unbound is back up or the device disconnects from Tailscale |
| Recommended for this guide | No — this is what breaks ad-blocking over Tailscale | **Yes** — ad-blocking working everywhere is the whole point of the Step 2.6.4 investment |

1. **https://login.tailscale.com/admin/dns** — you'll see a **Nameservers** section with one row already there: the tailnet's own MagicDNS resolver (`100.100.100.100`), locked/system-managed, not something you edit. Below it, a separate **Global nameservers** box with an **Override DNS servers** toggle (greyed out until something is added) and an **Add nameserver** button.
2. Click **Add nameserver** → **Custom** → enter `192.168.5.1` → confirm/save. It lands in the **Global nameservers** box, not the MagicDNS row.
3. The **Override DNS servers** toggle should now be clickable — turn it **on**. Per [Tailscale's own DNS docs](https://tailscale.com/kb/1054/dns): without it, "devices in your tailnet prefer their local DNS settings and only use the tailnet's DNS servers when needed" — a laptop with its own working local Wi-Fi DNS would just keep using that, silently skipping the blocklist even with the nameserver added.
4. **Verify:** the DNS page shows `192.168.5.1` under **Global nameservers**, Override DNS servers on. Then, from a Tailscale-connected device outside your home Wi-Fi: `nslookup g.doubleclick.net` should return `NXDOMAIN`/`0.0.0.0`, the same as it does on the LAN (Step 2.6.5).

> **If you'd rather keep ad-blocking home-LAN-only and never risk losing all DNS resolution over Tailscale if OPNsense goes down:** leave Override DNS servers off, and use a domain-restricted entry for `yourdomain.com` instead if your Tailscale plan/version's add-nameserver flow offers that option — the safer, more limited alternative. This guide defaults to the global option above.

> **Do NOT enable MagicDNS** for your own domain. MagicDNS is Tailscale's own `*.ts.net` hostname system and is separate — it doesn't conflict with the `192.168.5.1` nameserver above.

Sources: [Tailscale — Using OPNsense with Tailscale](https://tailscale.com/docs/install/opnsense), [Ryan Van Massenhoven — Setting up Tailscale on OPNSense in 2025](https://ryanvanmassenhoven.com/posts/Setting-up-tailscale-on-OPNSense/), [Ryan Van Massenhoven — Tailscale Subnet Routing on OPNSense](https://ryanvanmassenhoven.com/posts/Subnet-routing-OPNSense/), [Tailscale — Set up high availability](https://tailscale.com/docs/how-to/set-up-high-availability), [Tailscale — Sharing](https://tailscale.com/kb/1084/sharing), [Tailscale — DNS](https://tailscale.com/kb/1054/dns).

---

## Testing & Verification Checklist

```
[ ] Web GUI reachable at https://192.168.5.1
[ ] Login with root works
[ ] Status → Interfaces: WAN shows an IP from the ONT (192.168.100.x range)
[ ] Status → Interfaces: LAN shows 192.168.5.1/24
[ ] A device on the LAN gets a DHCP lease in 192.168.5.150–254
[ ] That device can reach the internet (ping 1.1.1.1)
[ ] That device resolves DNS (nslookup opnsense.org)
[ ] Services → Unbound DNS → Blocklists shows at least one entry, checkbox in the Enable column checked
[ ] Services → Unbound DNS → General shows Enable DNSSEC Support checked
[ ] dig +dnssec opnsense.org @192.168.5.1 shows the `ad` flag (or nslookup dnssec-failed.org fails to resolve)

[ ] (If you did Step 2.6.3) Status → Interfaces: OPT1 shows 192.168.6.1/24, OPT2 shows 192.168.7.1/24
[ ] (If you did Step 2.6.3) A device on OPT1/OPT2 gets a DHCP lease and can reach the internet

[ ] (If you did Step 2.7) VPN → Tailscale → Settings shows Enabled, Advertised Routes lists 192.168.5.0/24
[ ] (If you did Steps 2.6.3 + 2.7) Advertised Routes also lists 192.168.6.0/24 and 192.168.7.0/24, and Apply was clicked
[ ] (If you did Step 2.7) Route approved in Tailscale admin console (Machines → this device → Subnets)
[ ] (If you did Steps 2.6.3 + 2.7) 192.168.6.0/24 and 192.168.7.0/24 each approved too
[ ] (If you did Step 2.7) From outside your home network: ping 192.168.5.1 succeeds over Tailscale
[ ] (If you did Steps 2.6.3 + 2.7) From outside your home network: ping a device on OPT1/OPT2 succeeds over Tailscale
[ ] (If you did Step 2.7) Key expiry disabled for this machine in Tailscale admin console
[ ] (If you did Step 2.7.8) Family member invited, device approved, ping 192.168.5.1 succeeds from their device
[ ] (If you did Step 2.7.9) Tailscale admin DNS page shows 192.168.5.1 under Global nameservers, Override DNS servers on
[ ] (If you did Step 2.7.9) nslookup g.doubleclick.net returns NXDOMAIN/0.0.0.0 from a Tailscale-connected device outside your home Wi-Fi
```

---

## Troubleshooting

### Problem: Web GUI not reachable at `192.168.5.1`

**Cause:** WAN/LAN interfaces swapped during Step 2.3, or connecting device is on the wrong port

**Solutions:**
1. Console menu → option to reassign interfaces → double-check which physical port is WAN vs LAN
2. Confirm the connecting laptop is plugged into the LAN port, not WAN
3. Console → option 1 (Assign Interfaces) → re-run assignment

---

### Problem: Huawei HG8145V5 ONT won't accept bridge mode

**Cause:** IndiHome often locks the ONT's superadmin/`telecomadmin` account, and bridge mode access is inconsistent across firmware/provisioning batches — some units expose it freely, others reject default credentials (`telecomadmin/admintelecom`) outright, and an ISP firmware push can re-lock a previously-working unit.

**Solutions:**
1. Try logging into the ONT's web UI with the superadmin/`telecomadmin` account — if it works, bridge mode is usually under the WAN profile settings.
2. If access is denied, contact IndiHome support directly and ask them to enable bridge mode on the ONT — this is frequently possible even when self-service is blocked.
3. If bridge mode genuinely isn't available, don't block on it: leave the ONT in router mode and let OPNsense's WAN take a DHCP lease from it (double-NAT), exactly as described in Step 2.5 above. This guide's architecture already assumes this fallback, so no rewiring is needed either way.

Sources: [Huawei ONT Bridge Mode Introduction](https://forum.huawei.com/enterprise/en/huawei-ont-bridge-mode-introduction/thread/498679-100181), [Huawei HG8145V5 bridge mode — India Broadband Forum](https://broadband.forum/threads/huawei-hg8145v5-bridge-mode.205159/)

---

### Problem: WAN shows no IP / "no carrier"

**Cause:** ONT not handing out DHCP, or cable/mode mismatch

**Solutions:**
1. Confirm the ONT is in bridge or router mode (not both OPNsense and ONT trying to be the router)
2. Reboot the ONT after connecting OPNsense's WAN port
3. **Interfaces → WAN** → confirm IPv4 Configuration Type is DHCP, then **Save** → **Apply**

---

### Problem: Devices on LAN get an IP but no internet access

**Cause:** Firewall rules on LAN blocking outbound, or WAN not actually up

**Solutions:**
1. **Firewall → Rules → LAN** — confirm a default "allow LAN to any" rule exists (OPNsense ships with one by default; don't delete it before adding a replacement)
2. **Status → Interfaces** — confirm WAN has a valid IP and gateway
3. **Diagnostics → Ping** — from OPNsense itself, ping `1.1.1.1` to isolate whether the problem is OPNsense's WAN or the client's LAN config

---

### Problem: Router is reachable over Tailscale, but a device on OPT1/OPT2 (e.g. Proxmox) is not

**Cause:** Only `192.168.5.0/24` is advertised (or `192.168.6.0/24` is advertised but not approved). OPT1/OPT2 are separate subnets, so Tailscale never sends their traffic to OPNsense.

**Solutions:**
1. **VPN → Tailscale → Settings → Advertised Routes** — add `192.168.6.0/24` and/or `192.168.7.0/24` (see Step 2.7.6), then click **Apply**
2. Approve each new route in **https://login.tailscale.com/admin/machines** → this machine → **Edit route settings**
3. If the routes still don't appear in the admin console, confirm Apply was clicked (Save alone isn't enough), then toggle the Tailscale service off and on under **VPN → Tailscale → Settings**
4. On Windows/Linux clients, confirm route acceptance is on (Step 2.7.7)

---

## Next Steps

**Phase 2 complete!** OPNsense is running as the router/firewall for the whole homelab.

**Phase 3 — Preparation:**
- Point your domain's nameservers to Cloudflare
- Enable VT-x in BIOS on the Proxmox box
- Download the Proxmox VE ISO and flash it to USB

See: [phase-3-preparation.md](phase-3-preparation.md)

---

*Last updated: 2026-10-19*
*Sources: [OPNsense — Initial Installation & Configuration](https://docs.opnsense.org/manual/install.html), [OPNsense — Hardware sizing & setup](https://docs.opnsense.org/manual/hardware.html), [OPNsense — Unbound DNS](https://docs.opnsense.org/manual/unbound.html), [OPNsense — Interface configuration](https://docs.opnsense.org/manual/interfaces.html), [Netgate — Assign Interfaces](https://docs.netgate.com/pfsense/en/latest/install/assign-interfaces.html), [OPNsense — Virtual Private Networking](https://docs.opnsense.org/manual/vpnet.html), [OPNsense — WebGUI access / console menu](https://docs.opnsense.org/troubleshooting/webgui.html), [Netgate — Console Menu Basics](https://docs.netgate.com/pfsense/en/latest/config/console-menu.html), [Tailscale — overlapping subnet routes](https://tailscale.com/docs/reference/troubleshooting/network-configuration/lan-traffic-overlapping-subnets), [OPNsense — DHCP](https://docs.opnsense.org/manual/dhcp.html), [OPNsense — Kea DHCP](https://docs.opnsense.org/manual/kea.html), [OPNsense forum — ISC DHCP deprecated](https://forum.opnsense.org/index.php?topic=51317.0), [OPNsense — Dnsmasq DNS & DHCP](https://docs.opnsense.org/manual/dnsmasq.html), [OPNsense — Firewall Rules](https://docs.opnsense.org/manual/firewall.html), [Netgate — Configuring an OPT interface as an additional LAN](https://docs.netgate.com/pfsense/en/latest/solutions/xg-1537/opt-lan.html), [opnsense/core — Kea DHCPv4 model source](https://github.com/opnsense/core/blob/master/src/opnsense/mvc/app/models/OPNsense/Kea/KeaDhcpv4.php), [opnsense/core — Unbound model source](https://github.com/opnsense/core/blob/master/src/opnsense/mvc/app/models/OPNsense/Unbound/Unbound.xml), [Hagezi dns-blocklists — list selection discussion](https://github.com/hagezi/dns-blocklists/discussions/8909), [Pi-hole forum — Chromium DoH bypass](https://discourse.pi-hole.net/t/chromium-bypasses-pi-hole-by-tunneling-via-doh-solution-is-to-block-dns-google/71330), [Tailscale — Using OPNsense with Tailscale](https://tailscale.com/docs/install/opnsense), [Tailscale — Set up high availability](https://tailscale.com/docs/how-to/set-up-high-availability), [OPNsense forum — Unbound DNSBL tester](https://forum.opnsense.org/index.php?topic=20580.0), [Apple Support — Safari Extensions settings](https://support.apple.com/guide/safari/extensions-sfri32153/mac), [hagezi/dns-blocklists — multi.txt (Normal tier) source](https://github.com/hagezi/dns-blocklists/blob/main/adblock/multi.txt), [Turtlecute33/adblocktest — README (DNS-only score expectations)](https://github.com/Turtlecute33/adblocktest/blob/master/README.md), [Tailscale — Using Tailscale with your firewall](https://tailscale.com/docs/integrations/firewalls), [hagezi/dns-blocklists — doh-vpn-proxy-bypass.txt source](https://github.com/hagezi/dns-blocklists/blob/main/adblock/doh-vpn-proxy-bypass.txt), [opnsense/core — dnsbl.py passlist matching logic](https://github.com/opnsense/core/blob/master/src/opnsense/scripts/unbound-dnsbl/lib/dnsbl.py), [opnsense/plugins — security/tailscale form source](https://github.com/opnsense/plugins/blob/master/security/tailscale/src/opnsense/mvc/app/controllers/OPNsense/Tailscale/forms/authentication.xml), [Tailscale — subnet routers (auto-accept on Android/iOS/macOS)](https://tailscale.com/docs/features/subnet-routers)*
*Network: ONT/Huawei modem → OPNsense (192.168.5.1) → everything else*

---

## Changelog

| Date | Change |
|---|---|
| 2026-09-27 | Initial Phase 0 (OPNsense Installation) guide written. |
| 2026-09-29 | Fixed the IoT VLAN cross-reference link to point directly at `homelab-setup-guide.md` §12 instead of the bare file. |
| 2026-10-19 | Step 0.7.6: also advertise the OPT1/OPT2 subnets (`192.168.6.0/24`, `192.168.7.0/24`) when Step 0.6.3 was done, click Apply after adding routes, and approve each route separately. Added a cross-reference in Step 0.6.3, checklist items, and a Troubleshooting entry. |
| 2026-10-19 | Renumbered from Phase 0 to Phase 2 (file renamed `phase-0-opnsense-installation.md` → `phase-2-opnsense-installation.md`) to make room for the new Phase 1 (Hardware Selection); step numbers, cross-references and anchors updated, no other content changes. |
| 2026-10-19 | Access-control note now points at the Phase 7 Step 7.7.3 baseline ACL; noted that OPT1 keeps the allow-all rule and the IoT VLAN is the restricted segment. |
| 2026-10-19 | OPT1 is now the required server subnet (`192.168.6.0/24`): the overview, diagram, gateway note and static-reservation note say where the Proxmox host and containers live; Step 2.6.3 is no longer optional for OPT1 (OPT2 stays optional); the OPNsense LAN address and LAN DHCP are unchanged. |
| 2026-10-19 | Corrected the ISC DHCP claim (deprecated, not gone; Dnsmasq default since 25.7, ISC moves to a plugin in 26.1); made the first-login password agree with the installer step; the Tailscale/VPN notes no longer promise a Cloudflare Tunnel or compare against self-hosted OpenVPN. |
| 2026-10-19 | Removed two stale statements that put the Proxmox host and containers on `192.168.5.x`. |
