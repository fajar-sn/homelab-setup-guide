# Homelab Setup Guide — Phase 8
## Remote Access via Tailscale

**Target:** Verify remote access to the LAN's real services now that they exist. The subnet router, the Tailscale app on your own devices, family invites, and DNS (including ad-blocking over Tailscale) are already done (see [Phase 2 Step 2.7](../phase-2-opnsense-installation/07-remote-access-tailscale.md#step-27-remote-access-via-tailscale-opnsense-subnet-router), [Step 2.7.8](../phase-2-opnsense-installation/07-remote-access-tailscale.md#278-invite-family-members-optional-do-this-now-too), and [Step 2.7.9](../phase-2-opnsense-installation/07-remote-access-tailscale.md#279-configure-dns-in-tailscale-admin-extends-ad-blocking-to-tailscale-clients)).
**Timeframe:** Day 3 (30–60 minutes — most of the original workload here was already done in Phase 2)
**Prerequisite:** [Phase 7 — Storage & Device Backup](../phase-7-storage-device-backup/README.md) complete; all services accessible on LAN at `*.yourdomain.com`. [Phase 2 Step 2.7](../phase-2-opnsense-installation/07-remote-access-tailscale.md#step-27-remote-access-via-tailscale-opnsense-subnet-router) done (OPNsense is the Tailscale subnet router for `192.168.5.0/24`), family members already invited in [Step 2.7.8](../phase-2-opnsense-installation/07-remote-access-tailscale.md#278-invite-family-members-optional-do-this-now-too) if you did that, DNS/ad-blocking over Tailscale configured in [Step 2.7.9](../phase-2-opnsense-installation/07-remote-access-tailscale.md#279-configure-dns-in-tailscale-admin-extends-ad-blocking-to-tailscale-clients).
**Outcome:** Access all `*.yourdomain.com` internal services from any device, anywhere, via Tailscale — no public IP required, zero open ports. Family members can reach the same services from their own devices.
**Next:** Phase 9 — Dev & CI/CD *(not yet written)*
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

---

## Table of Contents

Start with the [Phase 8 Overview](#phase-8-overview). Phase 8 is split into one file per step; work through them in this order:

1. [Step 8.1: Confirm Your Tailscale Account](01-confirm-tailscale-account.md)
2. [Step 8.2: Confirm the Subnet Router Is Active](02-confirm-subnet-router-is-active.md)
3. [Step 8.3: Configure DNS in Tailscale Admin](03-configure-dns-tailscale-admin.md)
4. [Step 8.4: Confirm Tailscale on Your Devices](04-confirm-tailscale-devices.md)
5. [Step 8.5: Test Family Access](05-test-family-access.md)
6. [Step 8.6: Test Remote Access](06-test-remote-access.md)
7. [Step 8.7: Security Hardening](07-security-hardening.md)

- [Testing & Verification Checklist](#testing--verification-checklist)
- [Troubleshooting](#troubleshooting)
- [Changelog](#changelog)

---

## Phase 8 Overview

### The Story in Plain Words

*New to IT? Read this first. Each step below also opens with an "In plain words" line. For single terms, see the [Plain-Language Glossary](../../README.md#plain-language-glossary).*

Your internet provider gives the whole neighbourhood **one shared street address** (*CGNAT*). Letters can go out, but nobody outside can address a letter to *your* house. That is why the usual way to "call home" (opening a door in the router and waiting for calls) does not work here.

*Tailscale* gets around this with a **matchmaker**. Your home router and your phone each **phone the matchmaker** (outgoing calls are always allowed). The matchmaker checks that both are on your invite list and introduces them. From then on they talk **through a sealed tunnel** (*encryption*) that nobody else can see into: directly when possible, otherwise through a relay that passes the sealed messages along without being able to read them. No door is ever opened to the street, and strangers cannot even find it.

You do not need a key card for every flat. The **guard at the gate** (OPNsense, set up as a *subnet router* in Phase 2) lets tunnel members into the whole complex, so from your phone you can reach every service as if you were at home.

Most of this was already set up in Phase 2, including the app on your own devices. This phase **checks it still works** now that real services exist and asks a family member to try it. Last, you write a **house rulebook** (*ACLs*): which members may enter which rooms.

| In the story | The real thing |
|---|---|
| Shared street address | IndiHome CGNAT (no public IP) |
| Matchmaker | Tailscale coordination servers |
| Sealed tunnel | WireGuard encryption |
| Invite list | Your Tailscale network (tailnet) |
| Guard who lets members into the whole complex | OPNsense as Tailscale subnet router |
| House rulebook | Tailscale ACLs |
| Membership card that expires | Device key expiry (180 days) |

### What is Tailscale?

Tailscale creates a **private encrypted mesh network** between your devices using **WireGuard** underneath. Every device on your Tailscale network gets a `100.x.x.x` IP address. Devices can reach each other directly regardless of where they are — home, office, mobile data, hotel Wi-Fi.

A **subnet router** is a Tailscale node that shares access to a whole IP range with the rest of the Tailscale network. **OPNsense is already configured as this subnet router** (Phase 2 Step 2.7) — it advertises `192.168.5.0/24` (LAN) and `192.168.6.0/24` (server subnet), so any device signed into your Tailscale network can reach everything on them (Proxmox, every LXC/VM, every service) as if it were physically plugged in at home. Nothing needs to be installed on the Proxmox host itself for this to work.

> **Why not also run Tailscale on Proxmox, for redundancy?** Tailscale does support multiple nodes advertising the same route for high-availability failover — but the standby node needs its own independent path to Tailscale's control plane to take over ([Tailscale — Subnet Router HA](https://tailscale.com/kb/1115/high-availability)). Proxmox's only path to the internet *is* through OPNsense's own routing/NAT, so if OPNsense goes down, Proxmox loses its own connectivity at the same moment and can't fail over anyway. A second subnet router here would only guard against a narrower case (the `os-tailscale` plugin crashing on OPNsense while OPNsense's routing keeps working) — not worth the added complexity and attack surface for a single-router home LAN with physical access. One subnet router (OPNsense) is enough; see [Phase 2 Step 2.7](../phase-2-opnsense-installation/07-remote-access-tailscale.md#step-27-remote-access-via-tailscale-opnsense-subnet-router) for the corrected reasoning.

### Why This Works Without a Public IP (CGNAT-safe)

```
Your situation:
  IndiHome → CGNAT → No real public IP
  Traditional VPN (OpenVPN, WireGuard self-hosted) → IMPOSSIBLE (can't receive inbound)

How Tailscale bypasses this:
  ┌────────────────────────────────────────────────────────────────────┐
  │  OPNsense opens OUTBOUND connection to Tailscale relay servers     │
  │  Your laptop (coffee shop) also opens OUTBOUND to same relay       │
  │  Tailscale brokers a direct peer-to-peer WireGuard tunnel          │
  │  No inbound ports opened. No public IP needed.                     │
  └────────────────────────────────────────────────────────────────────┘
```

### How Access Works

```
You (on phone/laptop outside home)
       │  Tailscale is ON
       ▼
Tailscale network (100.x.x.x encrypted mesh)
       │  subnet routes: 192.168.5.0/24 + 192.168.6.0/24 via OPNsense (advertised in Phase 2)
       ▼
OPNsense (192.168.5.1) → routes to the LAN and the server subnet (OPT1, 192.168.6.1)
       │
       ▼  OPNsense split-DNS: vault.yourdomain.com → 192.168.6.100
       ▼
Traefik (192.168.6.100) → Vaultwarden (CT101:8080)
```

The same `vault.yourdomain.com` URL that works at home works over Tailscale — no URL changes, no separate "remote" addresses.

### Access Scenarios

| Where you are | Tailscale on? | URL | Works? |
|---|---|---|---|
| Home LAN | No | `http://vault.yourdomain.com` | ✅ direct via OPNsense DNS |
| Home LAN | Yes | `http://vault.yourdomain.com` | ✅ still works (Tailscale doesn't break LAN) |
| Coffee shop / mobile | Yes | `http://vault.yourdomain.com` | ✅ via Tailscale tunnel |
| Anywhere | No | `http://vault.yourdomain.com` | ❌ intentional — private only |

### Component Roles

| Component | Role |
|---|---|
| **Tailscale coordination server** | Manages device discovery and key exchange. Does NOT see your traffic content |
| **OPNsense** | Subnet router — bridges Tailscale to your `192.168.5.0/24` LAN and `192.168.6.0/24` server subnet. Configured in [Phase 2 Step 2.7](../phase-2-opnsense-installation/07-remote-access-tailscale.md#step-27-remote-access-via-tailscale-opnsense-subnet-router) |
| **Proxmox host + LXCs/VMs** | Ordinary LAN members — reachable through OPNsense's advertised route, no Tailscale install needed on any of them |
| **Your laptop / phone / family devices** | Tailscale clients — connect through the subnet router to reach LAN services |
| **OPNsense Unbound** | DNS — resolves `*.yourdomain.com` to internal IPs, used by both LAN and Tailscale clients |

> **Privacy note:** Tailscale relay (DERP) servers are only used as fallback when direct peer-to-peer fails. When direct connection succeeds (most cases), your traffic never touches Tailscale's servers. Even when relayed, all traffic is end-to-end WireGuard encrypted — Tailscale cannot read it.

---

## Testing & Verification Checklist

Perform all tests from **outside your home network** (phone on mobile data, or laptop on a different Wi-Fi):

```
[ ] VPN → Tailscale → Status → General on OPNsense shows BackendState: Running
[ ] OPNsense shows "No expiry" badge in Tailscale admin console
[ ] 192.168.5.0/24 and 192.168.6.0/24 subnets show as approved in Tailscale admin → OPNsense → route settings
[ ] (Phase 2 Step 2.7.9) Global nameserver 192.168.5.1 + Override DNS servers saved in Tailscale admin DNS
[ ] Step 8.7.3 baseline ACL saved; a family device can reach Traefik (443) but not Proxmox (8006) or OPNsense (443)

[ ] ping 192.168.5.1 succeeds from Tailscale client (subnet routing works)
[ ] ping 192.168.6.100 succeeds from Tailscale client
[ ] nslookup vault.yourdomain.com returns 192.168.6.100 (DNS via OPNsense works)
[ ] nslookup g.doubleclick.net returns NXDOMAIN/0.0.0.0 over Tailscale (ad-blocking extends over Tailscale too)

[ ] http://vault.yourdomain.com → Vaultwarden login ✅
[ ] http://immich.yourdomain.com → Immich web UI ✅
[ ] http://pdf.yourdomain.com → Stirling-PDF ✅
[ ] http://status.yourdomain.com → Uptime Kuma ✅
[ ] https://homelab.yourdomain.com → Proxmox dashboard ✅
[ ] ssh root@homelab.yourdomain.com works over Tailscale ✅

[ ] Tailscale installed on your laptop ✅
[ ] Tailscale installed on your phone ✅
[ ] Linux clients: `sudo tailscale set --accept-routes` run (other platforms accept subnet routes automatically) ✅

[ ] (Phase 2 Step 2.7.8) Family member invited and device approved in Tailscale admin console ✅
[ ] Family member can reach at least one real service (e.g. vault.yourdomain.com) from outside your home Wi-Fi ✅
```

---

## Troubleshooting

### Problem: `ping 192.168.5.1` fails from Tailscale client

The subnet tunnel isn't routing.

**Check 1 — Subnet approved in admin console?**
- Admin console → **https://login.tailscale.com/admin/machines**
- Click `...` next to the OPNsense machine → **Edit route settings**
- `192.168.5.0/24` and `192.168.6.0/24` must both be toggled **ON** (blue)

**Check 2 — "Accept routes" enabled on the client?**
- Linux: run `sudo tailscale set --accept-routes` — Linux only discovers Tailscale addresses by default ([Tailscale — subnet routers](https://tailscale.com/kb/1019/subnets))
- Android, iOS, macOS and Windows pick up subnet routes automatically, per the same page. On an older Windows client, check the tray menu for **Use subnet routes**
- Mac: Tailscale menu bar icon → **Preferences** → **Use Tailscale subnets** ✓
- Mobile: Tailscale app → Settings → Routes — accept all advertised routes

**Check 3 — Tailscale running on OPNsense?**
- OPNsense: **VPN → Tailscale → Status → General** → `BackendState` should read `Running`
- If it shows `NeedsLogin` or `Stopped`, revisit [Phase 2 Step 2.7.2](../phase-2-opnsense-installation/07-remote-access-tailscale.md#272-authenticate) — the `AuthURL` may need approving again, or the plugin may need re-enabling under **VPN → Tailscale → Settings**

---

### Problem: `nslookup vault.yourdomain.com` returns no answer or NXDOMAIN

Split-DNS isn't routing queries to OPNsense.

**Check 1 — Nameserver configured correctly?**
- Admin console → **https://login.tailscale.com/admin/dns**
- Under Nameservers: should show `192.168.5.1` with domain restriction `yourdomain.com`
- If missing: re-add using [Phase 2 Step 2.7.9](../phase-2-opnsense-installation/07-remote-access-tailscale.md#279-configure-dns-in-tailscale-admin-extends-ad-blocking-to-tailscale-clients)

**Check 2 — OPNsense reachable via Tailscale?**
```powershell
ping 192.168.5.1
```
If this fails, the IP routing issue (above) must be fixed first — DNS over Tailscale can only work if `192.168.5.1` is reachable.

**Check 3 — Test OPNsense DNS directly:**
```powershell
nslookup vault.yourdomain.com 192.168.5.1
```
If this returns `192.168.6.100` but Tailscale DNS doesn't → the split-DNS config in Tailscale admin is wrong.

**Check 4 — Reconnect Tailscale on client:**
Disconnect and reconnect Tailscale on your client device — DNS config changes sometimes need a reconnect to take effect.

---

### Problem: Services load at 192.168.x.x IPs but not at yourdomain.com URLs

Subnet routing works, but DNS isn't forwarding to OPNsense. Confirm:

1. Tailscale admin DNS page → nameserver `192.168.5.1` is present (Step 8.3)
2. OPNsense → Services → Unbound DNS → Overrides — all entries use Domain = `yourdomain.com` (not `lan`)
3. Disconnect/reconnect Tailscale on client to reload DNS settings

---

### Problem: Subnet routing works (can ping/reach `192.168.5.1`) but DNSBL ad-blocking doesn't apply over Tailscale

This means queries aren't being forwarded to OPNsense at all — either nothing was ever added under **Global nameservers** on the Tailscale DNS page (most common — the page only shows the built-in MagicDNS row by default, `100.100.100.100`, which is separate and doesn't touch ad domains), or a nameserver was added but **Override DNS servers** was never turned on. Either way, ad/tracker domains never reach Unbound, so the DNSBL blocklists (Phase 2 Step 2.6.4) never get a chance to match them. The client's IP routing to `192.168.5.0/24` working correctly is a separate thing from which DNS server it's actually using, and this is exactly the symptom of the second thing being wrong while the first thing is fine.

**Fix** (see [Step 8.3](03-configure-dns-tailscale-admin.md#step-83-configure-dns-in-tailscale-admin) for the full walkthrough):
1. **https://login.tailscale.com/admin/dns** → confirm `192.168.5.1` appears under **Global nameservers** (not just the default MagicDNS row above it) — if it's missing, **Add nameserver → Custom** → `192.168.5.1`
2. Confirm **Override DNS servers** is toggled **on** — without it, a client with its own already-working local DNS won't switch over to using OPNsense at all, silently skipping the blocklist even with the nameserver added
3. On the affected client: confirm **Accept DNS** / **Use Tailscale DNS settings** is enabled (default; only OPNsense itself, the subnet router, should have this off)
4. Disconnect/reconnect Tailscale on the client to reload DNS settings, then re-test: `nslookup g.doubleclick.net` should return `NXDOMAIN`/`0.0.0.0` while on Tailscale, the same as it does on the home LAN

If you'd rather not have all DNS resolution depend on OPNsense being reachable while traveling, this is a real trade-off you're accepting to get ad-blocking on the go — see the table in Step 8.3 for the more conservative alternative.

---

### Problem: Key expiry warning or Tailscale disconnected after 180 days

If key expiry was never disabled, or the key already expired:

1. Physical access to OPNsense (or from LAN, over the web GUI): **VPN → Tailscale → Status → General** — check `BackendState`
2. If it shows `NeedsLogin`, revisit [Phase 2 Step 2.7.2](../phase-2-opnsense-installation/07-remote-access-tailscale.md#272-authenticate) to re-authenticate
3. Admin console → find the OPNsense machine → **`...`** → **Disable key expiry**, if not already set
4. Confirm the machine shows **Connected** and **No expiry**

---

### Problem: After OPNsense reboot, remote access broken

The `os-tailscale` plugin should reconnect automatically. Verify:
- **VPN → Tailscale → Status → General** → `BackendState: Running`
- **https://login.tailscale.com/admin/machines** → OPNsense shows **Connected**

If it's stuck on `NeedsLogin` or `Stopped` after a reboot, re-check **VPN → Tailscale → Settings** → **Enabled** is still checked, and re-authenticate per [Phase 2 Step 2.7.2](../phase-2-opnsense-installation/07-remote-access-tailscale.md#272-authenticate) if needed.

---

*Hostname: homelab.yourdomain.com (short: homelab)*
*LAN: 192.168.5.0/24, servers (OPT1): 192.168.6.0/24 | Subnet router: OPNsense (192.168.5.1) — configured in Phase 2*
*Tailscale: free/personal tier — https://login.tailscale.com/admin*
*Last updated: 2026-12-21*

---

## Changelog

| Date | Change |
|---|---|
| 2026-05-01 | Initial Phase 4 (Remote Access) guide written. |
| 2026-09-29 | Renumbered from Phase 4 to Phase 5 (file renamed `phase-4-remote-access.md` → `phase-5-remote-access.md`); content already assumed the OPNsense/Phase 0 subnet router setup. |
| 2026-10-19 | Renumbered from Phase 5 to Phase 7 (file renamed `phase-5-remote-access.md` → `phase-7-remote-access.md`) to make room for the new Phase 1 (Hardware Selection); step numbers, cross-references and anchors updated, no other content changes. |
| 2026-10-19 | Fixed the **Next** pointer (Phase 8 is Dev & CI/CD), the DNS re-add pointer (Phase 2 Step 2.7.9), and two OpenVPN item references (Step 7.10, items 3 and 4). |
| 2026-10-19 | Step 7.7.3 (ACLs) promoted from optional to baseline: a copy-ready group-based policy adapted from Tailscale's samples (owner full access; family DNS + Traefik only) with a test; updated the access-control note. |
| 2026-10-19 | Server-side addresses moved to the OPT1 subnet (Traefik `192.168.6.100`, Proxmox `192.168.6.10`); the Tailscale subnet-route text, checks and diagrams now list both `192.168.5.0/24` and `192.168.6.0/24`; the OPNsense LAN address and the global nameserver stay on `192.168.5.1`. |
| 2026-10-19 | Removed the optional self-hosted OpenVPN section (former Steps 7.8–7.13): it needs a public IP, which contradicts this guide's CGNAT/zero-open-ports design (owner decision D-17). Replaced the stale "Nginx PM" wording with Traefik. |
| 2026-12-18 | OPNsense menu path updated to Services → Unbound DNS → Overrides (was "DNS Resolver → Host Overrides"). |
| 2026-12-20 | The OPNsense web UI address is now `https://router.yourdomain.com` (set up in Phase 2 Step 2.9) instead of `https://192.168.5.1`; DNS server, ping and ACL references keep the IP. |
| 2026-12-20 | The Proxmox web UI address is now `https://homelab.yourdomain.com` (certificate and port redirect from Phase 4 Step 4.9) instead of `https://192.168.6.10:8006`; SSH, scripts, diagrams and ACL tests keep the IP. |
| 2026-12-20 | Step 7.6.5 and the checklist SSH to `homelab.yourdomain.com`, with the IP as a fallback when DNS over Tailscale isn't working. |
| 2026-12-20 | Added "The Story in Plain Words" (an everyday analogy for this phase, with a story-to-real-thing table) and an "In plain words" line under every step, for readers without an IT background. No technical content changed. |
| 2026-12-21 | Renumbered from Phase 7 to Phase 8 (file renamed to `phase-8-remote-access.md`, steps 7.x → 8.x) after a new Phase 7 — Storage & Device Backup was inserted; the next phase is now Phase 9. Step 8.1 (account) and Step 8.4 (apps on your devices) are now short checks that point to Phase 2 Step 2.7, where both moved when Tailscale became a required step there. Prerequisite is now Phase 7. |
| 2026-12-21 | Split into a folder: this README keeps the overview, checklist, troubleshooting and changelog; each step is now its own file (01-confirm-tailscale-account.md, 02-confirm-subnet-router-is-active.md, 03-configure-dns-tailscale-admin.md, 04-confirm-tailscale-devices.md, 05-test-family-access.md, 06-test-remote-access.md, 07-security-hardening.md). Was `docs/phase-8-remote-access.md`. |
