# Step 2.4: First Login & Setup Wizard

**Phase:** [Phase 2 — OPNsense Installation](README.md) · **Previous:** [Step 2.3: Assign Interfaces (WAN / LAN)](03-assign-interfaces.md) · **Next:** [Step 2.5: Configure WAN](05-configure-wan.md)  
**Created:** 2026-09-27 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Open the router's control panel in a web browser and answer the first-time questions (name, password, time zone). This is the guard's first day.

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

## 2.4.1: Access the Web GUI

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

## 2.4.2: Run the Setup Wizard

Current OPNsense (25.x) presents this as 5 tabs: **Welcome → General Information → Network [WAN] → Network [LAN] → Deployment type**, then a final reload. If you're following along with a video tutorial (e.g. NetworkChuck's OPNsense series) whose screenshots look slightly different from what's below, that's just wizard-UI drift between OPNsense versions — same wizard, same fields, sometimes reflowed onto different tabs. **A few fields matter more than they look and are worth setting deliberately rather than copying whatever a video shows, for reasons specific to this guide's architecture (Kea DHCP, pure Unbound resolution, DNSBL blocklists) — flagged below.**

**Tab: General Information**

| Field | Your value | Notes |
|---|---|---|
| Hostname | `router` (or similar) | Not the same as `homelab.yourdomain.com` — that's the Proxmox host in Phase 4. Step 2.9 uses `router.yourdomain.com` for the web UI's certificate |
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
> The actual reason is a VPN/routing collision, and it's the exact scenario the FUTO Self-Managed Guide itself uses to justify moving off the default (they land on `192.168.5.1/24` for this same reason — this guide follows suit): *"Let's say you're at a coffee shop. You connect via wifi. On their network, you are 192.168.1.3. You connect to your home network via your VPN, and you want to connect to your local mailserver… but you both have the same [router], which defaults everyone to 192.168.1.\*... Changing your home network to a less common IP range can mitigate this risk."* This guide's [Phase 8](../phase-8-remote-access/README.md) advertises `192.168.5.0/24` as a Tailscale subnet route — and `192.168.1.0/24` (the address we're avoiding) is the single most common default LAN subnet on other routers (this ONT's own kind, most home Wi-Fi, hotel/cafe networks). If Tailscale were advertising that common default instead, connecting from any network using the same block would make your device's local routing silently win over the Tailscale route, breaking remote access to your own LAN exactly when you're away from home and need it ([Tailscale docs — overlapping subnet routes](https://tailscale.com/docs/reference/troubleshooting/network-configuration/lan-traffic-overlapping-subnets)). `192.168.5.0/24` is the LAN from here on (OPNsense `.1`, DHCP `.150`–`.254`, mesh clients); the server side (the Proxmox host at `.10`, CT100 at `.100`, CT101 at `.101`) is on OPT1 `192.168.6.0/24`, and Phase 8 advertises both subnets.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-2-opnsense-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
