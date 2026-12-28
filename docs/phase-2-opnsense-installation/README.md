# Homelab Setup Guide — Phase 2
## OPNsense Installation

**Target:** Install and configure OPNsense as the router/firewall — the foundation everything else in this guide sits behind
**Timeframe:** Day 1 (1–2 hours)
**Prerequisite:** [Phase 1 — Hardware Selection](../phase-1-hardware-selection/README.md) complete — dedicated router hardware on hand (separate box from the Proxmox host), with at least 2 NICs (WAN + LAN)
**Outcome:** OPNsense running at `https://192.168.5.1`, WAN connected to your ISP modem/ONT, LAN serving `192.168.5.0/24` to your own devices and OPT1 serving `192.168.6.0/24` to the server (Step 2.6.3); Tailscale remote access to that LAN working, with the app on your own devices (Step 2.7); optionally, family members already invited (Step 2.7.8); DNSBL ad-blocking already extended to Tailscale clients (Step 2.7.9), all of it before Proxmox even exists; your domain's DNS on Cloudflare (Step 2.8) and, optionally, a trusted certificate at `https://router.yourdomain.com` (Step 2.9)
**Next:** [Phase 3 — Preparation](../phase-3-preparation/README.md)
**Created:** 2026-09-27 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

---

## Table of Contents

Start with the [Phase 2 Overview](#phase-2-overview). Phase 2 is split into one file per step; work through them in this order:

1. [Step 2.1: Create Installation Media](01-create-installation-media.md)
2. [Step 2.2: Boot the Installer & Install OPNsense](02-boot-installer-install-opnsense.md)
3. [Step 2.3: Assign Interfaces (WAN / LAN)](03-assign-interfaces.md)
4. [Step 2.4: First Login & Setup Wizard](04-first-login-setup-wizard.md)
5. [Step 2.5: Configure WAN](05-configure-wan.md)
6. [Step 2.6: Configure LAN & DHCP](06-configure-lan-dhcp.md)
7. [Step 2.7: Remote Access via Tailscale (OPNsense Subnet Router)](07-remote-access-tailscale.md)
8. [Step 2.8: Move Your Domain's DNS to Cloudflare](08-move-domain-s-dns-cloudflare.md)
9. [Step 2.9: Trusted Certificate for the OPNsense Web UI (Optional)](09-trusted-certificate-opnsense-web-ui.md)
10. [Step 2.10: SSH Access to OPNsense (Optional)](10-ssh-access-opnsense.md)

- [Testing & Verification Checklist](#testing--verification-checklist)
- [Troubleshooting](#troubleshooting)
- [Next Steps](#next-steps)
- [Changelog](#changelog)

---

## Phase 2 Overview

### The Story in Plain Words

*New to IT? Read this first. Each step below also opens with an "In plain words" line. For single terms, see the [Plain-Language Glossary](../../README.md#plain-language-glossary).*

Imagine your home network is a **gated housing complex**, and in this phase you build the **security post at the gate** and hire the guard (*OPNsense*).

The gate has an **outside door facing the street** (*WAN*, towards the internet) and an **inside door facing the complex** (*LAN*, your phones and laptops). There is also a **separate fenced area for the workshop** (*OPT1*), where the server will live later, so a problem in one area does not spread to the other.

The guard does several jobs: **handing every arriving device a house number** (*DHCP* gives out IP addresses), keeping the **residents' directory** that turns names into house numbers (*DNS*), and refusing letters from a **list of known junk-mail senders** (*the ad blocklist*), so ads and trackers never arrive. When the guard asks the outside world for directions, the question goes out in a **sealed envelope** (*DNS over TLS*).

Your internet provider gives the whole neighbourhood **one shared street address** (*CGNAT*), so strangers cannot address a letter to your house. That is good for safety, but it also means you cannot simply "call home". So you give yourself and your family a **private key card** (*Tailscale*) that opens a hidden, invite-only tunnel into the complex from anywhere.

The guard gets a building of their own at the gate, not a room inside the main house. If the main house closes for repairs, the gate is still guarded.

| In the story | The real thing |
|---|---|
| Security post and guard | The router box running OPNsense |
| Outside door / inside door | WAN port / LAN port |
| Fenced workshop area | OPT1 network for the server (`192.168.6.x`) |
| Handing out house numbers | DHCP |
| Residents' directory | DNS (Unbound) |
| Junk-mail list | DNS blocklist (ad-blocking) |
| Shared street address | IndiHome CGNAT (no public IP) |
| Private key card | Tailscale |
| Official ID badge for the guard's web page | Let's Encrypt certificate (Step 2.9) |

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

Running the router as a VM on the same host it protects creates a chicken-and-egg problem (no network if the hypervisor is down or being reinstalled) and is why this phase exists *before* [Phase 3 — Preparation](../phase-3-preparation/README.md) rather than after Proxmox is up.

### Minimum Hardware

Per the official [OPNsense hardware sizing guide](https://docs.opnsense.org/manual/hardware.html): minimum is a 1 GHz dual-core CPU with 3 GB RAM; recommended is a 1.5 GHz multi-core CPU, 8 GB RAM, and a 120 GB SSD. Any small x86_64 box with **2+ NICs** (one for WAN, one for LAN) meets this comfortably.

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
[ ] System → Settings → Cron has a daily "Update Unbound DNSBLs" task (Step 2.6.4)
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

[ ] Domain uses Cloudflare's nameservers; Cloudflare shows Status: Active (Step 2.8)
[ ] (If you did Step 2.9) nslookup router.yourdomain.com 192.168.5.1 returns an OPNsense address
[ ] (If you did Step 2.9) https://router.yourdomain.com opens with no certificate warning
[ ] (If you did Step 2.9) Services → ACME Client → Settings has Auto Renewal checked

[ ] (If you did Step 2.10) ssh root@192.168.5.1 logs in with the key, no password prompt
[ ] (If you did Step 2.10) Permit password login is unchecked; Listen Interfaces is LAN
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

### Problem: Ads come back after days, weeks, months or years

**Cause:** one of three things:
- **the device bypasses OPNsense**, so the blocklists never see its queries;
- **OPNsense is asked but no longer blocks**, because the lists are stale or not loaded;
- **the ads are ones DNS can't block**, so nothing is actually broken.

**Check first: who answers, and what they say.** Run this on a device that shows ads:

```bash
nslookup g.doubleclick.net
```

| What you see | Meaning | Go to |
|---|---|---|
| `Server: 192.168.5.1` and `0.0.0.0` or NXDOMAIN | OPNsense is blocking. The ads you see are ones DNS can't block | Fix C |
| `Server: 192.168.5.1` and a real IP | OPNsense is asked but the blocklist isn't working | Fix A |
| `Server:` anything else (e.g. `192.168.100.1`, `8.8.8.8`, `100.100.100.100` without Tailscale DNS set up) | the device bypasses OPNsense | Fix B |

**Fix A: OPNsense answers but doesn't block.**
1. **Services → Unbound DNS → Blocklists → Tester** → `g.doubleclick.net`. It should report `"action": "Block"` ([Step 2.6.5](06-configure-lan-dhcp.md#265-verify-the-blocklist-actually-works)).
2. On the **Blocklists** list, check every entry still has **Enabled** checked, then click **Apply**.
3. Check **System → Settings → Cron** has the daily **Update Unbound DNSBLs** task from [Step 2.6.4](06-configure-lan-dhcp.md#264-enable-the-unbound-blocklist-primary-ad-blocking-dns). Without it, the lists never refresh and miss newer ad domains. This is the most likely cause when blocking fades over weeks or months.
4. After a firmware update, look in **System → Log Files → General** (search `unbound`) for download or start errors. A failed list download during an update is a possible cause; this guide hasn't confirmed it.

**Fix B: the device bypasses OPNsense.** Most likely first:
1. **It's on the Huawei ONT's own Wi-Fi.** Traffic on that network never passes through OPNsense. Turn off the ONT's Wi-Fi in its web UI (`192.168.100.1`), or at least tell every device to forget that network, and use an access point plugged in behind OPNsense.
2. **Private DNS / secure DNS is on.** Menu paths vary by version:
   - Android: **Settings → Network & internet → Private DNS** → **Off** or **Automatic**.
   - Chrome: **Settings → Privacy and security → Security → Use secure DNS** → off, or set to your current service provider.
   - iPhone/iPad/Mac: turn off **iCloud Private Relay**, for all networks in the iCloud settings or for just your home Wi-Fi in that network's settings.

   The DoH bypass list from Step 2.6.4 blocks many of these, but not every provider.
3. **Tailscale on that device:** with Tailscale on, the server should be `100.100.100.100`, forwarding to `192.168.5.1`. If ads appear only with Tailscale on, re-check [Step 2.7.9](07-remote-access-tailscale.md#279-configure-dns-in-tailscale-admin-extends-ad-blocking-to-tailscale-clients) in the Tailscale admin console.
4. **DNS typed in by hand** in the device's Wi-Fi or network settings: set it back to automatic so it takes `192.168.5.1` from DHCP.

**Fix C: ads DNS can't block.**
- **YouTube, Instagram, Facebook and TikTok** serve ads from the same domains as the videos and posts, so blocking them would break the apps. No DNS setting fixes this. In a browser, a content-blocking extension (e.g. uBlock Origin) can; inside the phone apps, nothing at the network level can.
- **A new ad domain not in the lists yet:** add it to the entry's **Blocklist Domains** (plain domains, no regular expressions) or **Wildcard Domains** (blocks all subdomains), then **Apply**. You can also block a domain from **Reporting → Unbound DNS**, and it then appears in **Blocklist Domains** ([OPNsense — Unbound DNS](https://docs.opnsense.org/manual/unbound.html)).

---

### Problem: ACME certificate won't issue (Step 2.9)

**Cause:** Cloudflare refused the API call (wrong token, Account ID or Zone ID, or a token missing a permission), or Let's Encrypt checked before the TXT record was visible.

**Solutions:**
1. Read **Services → ACME Client → Log Files** → **ACME Log** tab for the actual error. If it's empty, acme.sh's own lines (tagged `acme.sh`) may be in OPNsense's main system log instead: **System → Log Files → General**, or over SSH `grep -i acme /var/log/system/system_YYYYMMDD.log | tail -n 30` with today's date in the file name.
2. In Cloudflare → **API Tokens**, check the token has **Zone → DNS → Edit** and **Zone → Zone → Read** on `yourdomain.com`, and isn't expired or IP-restricted.
3. Re-check the **CF Account ID** and **CF Zone ID** against the domain's **Overview** → **API** section.
4. If the log shows `Failed to connect to cloudflare-dns.com` (or `dns.google`, `doh.pub`) with `IPv4: 0.0.0.0`, followed by `Error checking DNS`: the DoH bypass blocklist (Step 2.6.4) is blocking acme.sh's propagation check. Set **DNS Sleep Time** to `120` on the challenge type (Step 2.9.6) and issue again. The same fix applies if the log says the TXT record wasn't found.
5. If the **ACME Log** tab is empty, read the log files directly over SSH ([Step 2.10](10-ssh-access-opnsense.md#step-210-ssh-access-to-opnsense-optional)). Choose **8) Shell**, then find the files changed in the last 30 minutes and read the newest one:
   ```sh
   find /var/log /var/etc/acme-client -iname '*log*' -mmin -30
   tail -n 60 /path/from/the/find/output
   ```
   OPNsense's root shell is `csh`, not `sh`, so Bourne-style redirections such as `2>/dev/null` fail with `find: 2: unknown primary or operator`. Leave them out, or type `sh` first.

---

### Problem: Browser still warns at `https://router.yourdomain.com` after Step 2.9

**Cause:** the web UI still uses the self-signed certificate, or the name doesn't resolve to OPNsense.

**Solutions:**
1. **System → Settings → Administration** → **SSL Certificate** must show the ACME certificate, not the self-signed one. Save again.
2. `nslookup router.yourdomain.com 192.168.5.1` must return an OPNsense address (Step 2.9.1).
3. "A potential DNS Rebind attack has been detected": add `router.yourdomain.com` to **Alternate Hostnames** (Step 2.9.9), using `https://192.168.5.1` to get in.
4. Run the `openssl s_client` check from Step 2.9.10. If the issuer isn't Let's Encrypt, the web UI hasn't restarted with the new certificate yet: save the Administration page again, or check that the `restart-webui` automation is attached to the certificate.

---

### Problem: `ssh root@192.168.5.1` fails (Step 2.10)

**Cause:** SSH isn't on, it listens on another interface, or the key on the router doesn't match the laptop's.

**Solutions:**
1. `Connection refused` or a timeout: check **Secure Shell Server** is checked and **Listen Interfaces** includes **LAN**, then Save again.
2. `Permission denied (publickey)`: check the user's **Authorized keys** holds the whole single line from `~/.ssh/id_ed25519.pub`. For root, also check **Permit Root Login**.
3. Run `ssh -v root@192.168.5.1` to see which key the laptop offers.
4. Locked out entirely: the physical console and the web UI still work; turn on **Permit password login** temporarily, fix the key, then turn it off.

---

## Next Steps

**Phase 2 complete!** OPNsense is running as the router/firewall for the whole homelab.

**Phase 3 — Preparation:**
- Enable VT-x in BIOS on the Proxmox box
- Download the Proxmox VE ISO and flash it to USB

See: [phase-3-preparation/](../phase-3-preparation/README.md)

---

*Last updated: 2026-12-21*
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
| 2026-12-18 | Added Step 2.8 (move the domain's DNS to Cloudflare, moved here from Phase 3 Step 3.1, with a note that it can be done first) and optional Step 2.9 (Let's Encrypt certificate for the web UI at `router.yourdomain.com` with the ACME client plugin, Cloudflare DNS-01 and its own zone-scoped token; labels from the plugin's source, unconfirmed ones marked); checklist, troubleshooting and Next Steps updated; the wizard table now says the Proxmox host is in Phase 4. |
| 2026-12-20 | Step 2.9.8 and its troubleshooting entry point to the **ACME Log** tab, where acme.sh's errors appear; the default System Log tab doesn't show why validation failed. |
| 2026-12-20 | Added optional Step 2.10 (SSH with key-only login, listening on LAN only), with checklist lines and a troubleshooting entry; the ACME troubleshooting entry now says how to read the log files over SSH when the ACME Log tab is empty. |
| 2026-12-20 | ACME troubleshooting fix 5: removed `2>/dev/null` from the `find` command, because OPNsense's root shell (`csh`) rejects it; added a note on this. |
| 2026-12-20 | Step 2.9.6: **DNS Sleep Time** is now `120` instead of the default, because with it empty acme.sh checks propagation through public DoH resolvers that the Step 2.6.4 DoH bypass blocklist sinks to `0.0.0.0` (found on a real install: `Error checking DNS`). Troubleshooting updated with that log signature and where acme.sh's lines actually appear. |
| 2026-12-20 | Step 2.9.9: adding `router.yourdomain.com` to **Alternate Hostnames** is now part of the step, not a conditional note, because a hostname left at the default `OPNsense` triggers the DNS rebind page (found on a real install); troubleshooting entry added. |
| 2026-12-20 | Step 2.9: added "Certificates in plain language" for non-IT readers: a story about the browser checking the router's ID card, a glossary (HTTPS, SSL/TLS, certificate, CA, Let's Encrypt, ACME, ACME client, DNS-01, Cloudflare API token) with Let's Encrypt sources, and why it works behind CGNAT, why the IP still warns, and why renewal needs checking. |
| 2026-12-20 | Step 2.6.4: added a daily cron task for **Update Unbound DNSBLs**, which OPNsense's docs say is needed for blocklists to refresh; checklist line added. New troubleshooting entry for ads coming back after days, weeks or months: an `nslookup` check splits it into lists not blocking, a device bypassing OPNsense, or ads DNS can't block, each with fixes. |
| 2026-12-20 | The Phase 5 cross-reference no longer mentions AdGuard Home, which was removed from the guide. |
| 2026-12-20 | Added "The Story in Plain Words" (an everyday analogy for this phase, with a story-to-real-thing table) and an "In plain words" line under every step, for readers without an IT background. No technical content changed. |
| 2026-12-21 | Step 2.7 (Tailscale on OPNsense) is now **required**, not optional: later phases depend on it (Phase 7 backups and file access away from home, Phase 8 remote-access tests). Title and anchor changed. The Tailscale account sign-up (was Phase 7 Step 7.1) and the per-device app install for Windows, macOS, Linux, Android and iPhone (was Phase 7 Step 7.4) moved into Step 2.7, so a required step no longer points to a later phase. Route acceptance corrected from Tailscale's subnet-router page: Windows picks up subnet routes automatically like Android, iOS and macOS; only Linux needs `sudo tailscale set --accept-routes`. Remote Access is now Phase 8 (links renumbered). |
| 2026-12-21 | Split into a folder: this README keeps the overview, checklist, troubleshooting and changelog; each step is now its own file (01-create-installation-media.md, 02-boot-installer-install-opnsense.md, 03-assign-interfaces.md, 04-first-login-setup-wizard.md, 05-configure-wan.md, 06-configure-lan-dhcp.md, 07-remote-access-tailscale.md, 08-move-domain-s-dns-cloudflare.md, 09-trusted-certificate-opnsense-web-ui.md, 10-ssh-access-opnsense.md). Was `docs/phase-2-opnsense-installation.md`. |
