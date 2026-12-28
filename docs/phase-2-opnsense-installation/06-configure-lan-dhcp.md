# Step 2.6: Configure LAN & DHCP

**Phase:** [Phase 2 — OPNsense Installation](README.md) · **Previous:** [Step 2.5: Configure WAN](05-configure-wan.md) · **Next:** [Step 2.7: Remote Access via Tailscale (OPNsense Subnet Router)](07-remote-access-tailscale.md)  
**Created:** 2026-09-27 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Set up the inside of the complex: hand out house numbers automatically (DHCP), give the server its own fenced area (OPT1), and switch on ad-blocking.

## 2.6.1: Confirm LAN Static IP

**Interfaces → LAN** → IPv4 Configuration Type: **Static** → `192.168.5.1/24` (set by the wizard in Step 2.4.2 — just verify it stuck).

## 2.6.2: Set DHCP Range

> **No "Services → DHCPv4" menu?** The legacy ISC DHCP service is deprecated: OPNsense's DHCP manual says "ISC DHCP is end-of-life and no longer receives updates or security patches". It is **still present through the 25.x series** — the release notes recorded in the audit say 25.1 expected ISC to stay until 25.7 and likely move to a plugin for 26.1; 25.7 made **Dnsmasq** the default DHCP service; 26.1 moves ISC DHCP into a plugin (installed automatically on upgrade). Depending on your version you will see **Kea DHCP** and **Dnsmasq DNS & DHCP** under **Services**, and possibly an ISC plugin entry. This guide uses Kea. The installed OPNsense version is not recorded in this guide — check **System → Firmware**. Source: [OPNsense — DHCP](https://docs.opnsense.org/manual/dhcp.html) (the version history comes from the release notes as recorded in the audit §6.5, not re-read for this edit), [OPNsense forum — ISC DHCP deprecated](https://forum.opnsense.org/index.php?topic=51317.0).
>
> **Use Kea, not Dnsmasq, for this guide.** Dnsmasq bundles DNS *and* DHCP into one process — using it would mean Dnsmasq becomes your LAN's DNS resolver, which conflicts with this guide's design: Step 2.6.3 below (and [Phase 5](../phase-5-network-services/README.md) Step 5.6.11) deliberately makes **Unbound** the one DNS resolver everything relies on for `*.yourdomain.com` host overrides. Kea is DHCP-only and runs alongside Unbound without stepping on it — same relationship the old ISC `dhcpd` had. Source: [OPNsense — Kea DHCP](https://docs.opnsense.org/manual/kea.html).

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

## 2.6.3: Configure OPT1 / OPT2 (Static IP + DHCP)

> **OPT1 is required; OPT2 is optional.** From Step 2.3, OPT1 (`igb2`) and OPT2 (`igb3`) are mapped to physical ports but otherwise unconfigured — no IP, no DHCP, no firewall rules. **OPT1 is the server subnet** (`192.168.6.0/24`): the Proxmox host, the LXC containers and the Home Assistant VM attach to it, so configure it before Phase 4 and plug the server's network cable into the OPT1 port (`igb2`), not into the LAN switch. OPT2 (`192.168.7.0/24`) has no defined purpose yet — leave it unconfigured, or use it for a second segment or a DMZ later. Keep both out of `192.168.5.0/24` (LAN), `192.168.50.0/24` (planned IoT VLAN — see [homelab-setup-guide.md §12](../homelab-setup-guide.md#12-iot-vlan--home-automation)), and `192.168.100.0/24` (ONT-side).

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

> **Owner decision (2026-10-19):** the server's subnet (OPT1) keeps this allow-all rule. The segment that gets restricted rules is the planned IoT VLAN — see [design doc §12](../homelab-setup-guide.md#12-iot-vlan--home-automation).
>
> This is a simple "allow all outbound" rule, same posture as LAN. If you later decide OPT1/OPT2 should be isolated from each other or from LAN (e.g. one becomes a DMZ), tighten this rule then — don't leave it this open if you land on a security-sensitive use case.

> **Remote access to OPT1/OPT2:** when you set up Tailscale in [Step 2.7](07-remote-access-tailscale.md#step-27-remote-access-via-tailscale-opnsense-subnet-router), also advertise these subnets in [Step 2.7.6](07-remote-access-tailscale.md#276-advertise-the-lan-route) — otherwise devices on OPT1/OPT2 can't be reached over Tailscale.

Sources: [OPNsense — Kea DHCP](https://docs.opnsense.org/manual/kea.html), [OPNsense — Firewall Rules](https://docs.opnsense.org/manual/firewall.html), [Netgate — Configuring an OPT interface as an additional LAN](https://docs.netgate.com/pfsense/en/latest/solutions/xg-1537/opt-lan.html).

## 2.6.4: Enable the Unbound Blocklist (Primary Ad-Blocking DNS)

> **DNSSEC check:** if you checked **Enable DNSSEC Support** back in [Step 2.4.2](04-first-login-setup-wizard.md#242-run-the-setup-wizard), it's already on — nothing more to do. If you skipped it or aren't sure: **Services → Unbound DNS → General** → check **Enable DNSSEC Support** → **Apply**.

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
- **Allowlist Domains**: `^(.*\.)?tailscale\.com$` — **required: [Step 2.7](07-remote-access-tailscale.md#step-27-remote-access-via-tailscale-opnsense-subnet-router) sets up Tailscale on this network** (see note below)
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

**Keep the lists up to date.** OPNsense doesn't refresh downloaded blocklists by itself. Its docs say to add a cron task for the command **Update Unbound DNSBLs**, and that once a day is usually enough ([OPNsense — Unbound DNS](https://docs.opnsense.org/manual/unbound.html)). Without it, the lists stay as they were on the day you applied them, and ads served from domains that appeared later get through, which feels like blocking "wearing off" after weeks or months.

1. **System → Settings → Cron** → **+**.
2. **Command**: **Update Unbound DNSBLs**. Set the time to once a day at a quiet hour, e.g. minute `30`, hour `3`, the other time fields `*`.
3. **Description**: `Daily blocklist update` → **Save** → **Apply**.

(The exact form labels other than the command name aren't in the docs page; check them on your screen.)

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

> This is also where [Phase 5 — Network Services](../phase-5-network-services/README.md) Step 5.7 picks up — that phase assumes this blocklist is already active, and keeps OPNsense as the network's only DNS server.

## 2.6.5: Verify the Blocklist Actually Works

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

## 2.6.6: Set Up DNS over TLS (Encrypt Upstream Queries)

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

## 2.6.7: Enable Unbound DNS Reporting (Optional)

**Reporting → Unbound DNS** → check **Enabled** → **Apply**. If a banner still says "Local gathering of statistics is not enabled" right after checking the box, that's just the page not having reloaded state yet — click Apply and it should clear.

> **If you're following a video tutorial and its Reporting page looks different (one combined "Reporting: Settings" page with a "Round-Robin-Database"/RRD toggle and a "Collected Reports" deletion list):** that's an older OPNsense version. Current versions split this into separate pages per subsystem — **Reporting → Unbound DNS** (what you just enabled, DNS-specific stats) and **Reporting → Health** (the general RRD graphing backend for CPU/memory/gateway-quality/etc., labeled just "Enabled" there too — [source](https://github.com/opnsense/core/blob/master/src/opnsense/mvc/app/controllers/OPNsense/Diagnostics/forms/systemhealth.xml), help text: *"Enables the RRD graphing backend"*, confirming it's the same setting under a new page). Enable **Reporting → Health** as well if you want the full system graphs the older tutorial shows, not just DNS stats — nothing is missing, it's just reorganized.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-2-opnsense-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
