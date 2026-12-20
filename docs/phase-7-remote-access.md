# Homelab Setup Guide — Phase 7
## Remote Access via Tailscale

**Target:** Verify remote access to the LAN's real services now that they exist, and install Tailscale on your own client devices. The subnet router, family invites, and DNS (including ad-blocking over Tailscale) are already done (see [Phase 2 Step 2.7](phase-2-opnsense-installation.md#step-27-remote-access-via-tailscale-opnsense-subnet-router--optional-do-this-now-to-manage-the-rest-of-this-guide-from-anywhere), [Step 2.7.8](phase-2-opnsense-installation.md#278-invite-family-members-optional-do-this-now-too), and [Step 2.7.9](phase-2-opnsense-installation.md#279-configure-dns-in-tailscale-admin-extends-ad-blocking-to-tailscale-clients)).
**Timeframe:** Day 3 (30–60 minutes — most of the original workload here was already done in Phase 2)
**Prerequisite:** [Phase 6 — Core Services](phase-6-core-services.md) complete; all services accessible on LAN at `*.yourdomain.com`. [Phase 2 Step 2.7](phase-2-opnsense-installation.md#step-27-remote-access-via-tailscale-opnsense-subnet-router--optional-do-this-now-to-manage-the-rest-of-this-guide-from-anywhere) done (OPNsense is the Tailscale subnet router for `192.168.5.0/24`), family members already invited in [Step 2.7.8](phase-2-opnsense-installation.md#278-invite-family-members-optional-do-this-now-too) if you did that, DNS/ad-blocking over Tailscale configured in [Step 2.7.9](phase-2-opnsense-installation.md#279-configure-dns-in-tailscale-admin-extends-ad-blocking-to-tailscale-clients).
**Outcome:** Access all `*.yourdomain.com` internal services from any device, anywhere, via Tailscale — no public IP required, zero open ports. Family members can reach the same services from their own devices.
**Next:** Phase 8 — Dev & CI/CD *(not yet written)*
**Created:** 2026-05-01 · **Last updated:** 2026-12-20 (see [Changelog](#changelog))

---

## Table of Contents

1. [Phase 7 Overview](#phase-7-overview)
2. [Create Tailscale Account](#step-71-create-tailscale-account)
3. [Confirm the Subnet Router Is Active](#step-72-confirm-the-subnet-router-is-active)
4. [Configure DNS in Tailscale Admin](#step-73-configure-dns-in-tailscale-admin)
5. [Install Tailscale on Client Devices](#step-74-install-tailscale-on-client-devices)
6. [Test Family Access](#step-75-test-family-access)
7. [Test Remote Access](#step-76-test-remote-access)
8. [Security Hardening](#step-77-security-hardening)
9. [Testing & Verification Checklist](#testing--verification-checklist)
10. [Troubleshooting](#troubleshooting)

---

## Phase 7 Overview

### The Story in Plain Words

*New to IT? Read this first. Each step below also opens with an "In plain words" line. For single terms, see the [Plain-Language Glossary](../README.md#plain-language-glossary).*

Your internet provider gives the whole neighbourhood **one shared street address** (*CGNAT*). Letters can go out, but nobody outside can address a letter to *your* house. That is why the usual way to "call home" (opening a door in the router and waiting for calls) does not work here.

*Tailscale* gets around this with a **matchmaker**. Your home router and your phone each **phone the matchmaker** (outgoing calls are always allowed). The matchmaker checks that both are on your invite list and introduces them. From then on they talk **through a sealed tunnel** (*encryption*) that nobody else can see into: directly when possible, otherwise through a relay that passes the sealed messages along without being able to read them. No door is ever opened to the street, and strangers cannot even find it.

You do not need a key card for every flat. The **guard at the gate** (OPNsense, set up as a *subnet router* in Phase 2) lets tunnel members into the whole complex, so from your phone you can reach every service as if you were at home.

Most of this was already set up in Phase 2. This phase **checks it still works** now that real services exist, puts the app on your own devices, and asks a family member to try it. Last, you write a **house rulebook** (*ACLs*): which members may enter which rooms.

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

> **Why not also run Tailscale on Proxmox, for redundancy?** Tailscale does support multiple nodes advertising the same route for high-availability failover — but the standby node needs its own independent path to Tailscale's control plane to take over ([Tailscale — Subnet Router HA](https://tailscale.com/kb/1115/high-availability)). Proxmox's only path to the internet *is* through OPNsense's own routing/NAT, so if OPNsense goes down, Proxmox loses its own connectivity at the same moment and can't fail over anyway. A second subnet router here would only guard against a narrower case (the `os-tailscale` plugin crashing on OPNsense while OPNsense's routing keeps working) — not worth the added complexity and attack surface for a single-router home LAN with physical access. One subnet router (OPNsense) is enough; see [Phase 2 Step 2.7](phase-2-opnsense-installation.md#step-27-remote-access-via-tailscale-opnsense-subnet-router--optional-do-this-now-to-manage-the-rest-of-this-guide-from-anywhere) for the corrected reasoning.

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
| **OPNsense** | Subnet router — bridges Tailscale to your `192.168.5.0/24` LAN and `192.168.6.0/24` server subnet. Configured in [Phase 2 Step 2.7](phase-2-opnsense-installation.md#step-27-remote-access-via-tailscale-opnsense-subnet-router--optional-do-this-now-to-manage-the-rest-of-this-guide-from-anywhere) |
| **Proxmox host + LXCs/VMs** | Ordinary LAN members — reachable through OPNsense's advertised route, no Tailscale install needed on any of them |
| **Your laptop / phone / family devices** | Tailscale clients — connect through the subnet router to reach LAN services |
| **OPNsense Unbound** | DNS — resolves `*.yourdomain.com` to internal IPs, used by both LAN and Tailscale clients |

> **Privacy note:** Tailscale relay (DERP) servers are only used as fallback when direct peer-to-peer fails. When direct connection succeeds (most cases), your traffic never touches Tailscale's servers. Even when relayed, all traffic is end-to-end WireGuard encrypted — Tailscale cannot read it.

---

## Step 7.1: Create Tailscale Account

> 💬 **In plain words:** Make your Tailscale account: the membership office that keeps the list of your devices.

> Skip this step if you already created an account back in [Phase 2 Step 2.7](phase-2-opnsense-installation.md#step-27-remote-access-via-tailscale-opnsense-subnet-router--optional-do-this-now-to-manage-the-rest-of-this-guide-from-anywhere) — you're reusing the same account, not creating a second one.

### 7.1.1: Sign Up

1. Open browser → **https://tailscale.com**
2. Click **Get started**
3. Sign in with **Google**, **GitHub**, or **Microsoft** account
   - Use your personal account — the one you'll use on all your devices
4. Choose plan: **Free** (check current limits at [tailscale.com/pricing](https://tailscale.com/pricing) — sufficient for a personal homelab either way)
5. Complete sign-up

> **Important:** Every device you sign in yourself (OPNsense, laptop, phone) must use **the same Tailscale account** to be on the same private network. Family members get their own accounts instead — see [Phase 2 Step 2.7.8](phase-2-opnsense-installation.md#278-invite-family-members-optional-do-this-now-too).

### 7.1.2: Tailscale Admin Console

After sign-up you land on: **https://login.tailscale.com/admin/machines**

This is your control panel. You will come back here to:
- See all connected devices
- Approve subnet routes
- Configure DNS
- Invite/share with family

Keep this tab open — you'll use it throughout this phase.

---

## Step 7.2: Confirm the Subnet Router Is Active

> 💬 **In plain words:** Check that the router from Phase 2 is still on duty and still lets tunnel members into your home networks.

OPNsense is already doing the subnet-router work from Phase 2. Before moving on, confirm it's still healthy rather than redoing it:

1. OPNsense: **VPN → Tailscale → Status → General** → `BackendState` should read `Running`
2. OPNsense: **VPN → Tailscale → Settings** → **Advertised Routes** lists `192.168.5.0/24` and `192.168.6.0/24`
3. **https://login.tailscale.com/admin/machines** → find the OPNsense machine → should show **Connected** and **Subnets: 192.168.5.0/24, 192.168.6.0/24**
4. Same row → confirm it shows a **No expiry** badge (this was set in Phase 2 Step 2.7's key-expiry note). If it doesn't: **`...`** → **Disable key expiry** → confirm. Without this, the subnet route disappears every 180 days until someone re-authenticates OPNsense in person.

If any of these don't match, go back to [Phase 2 Step 2.7](phase-2-opnsense-installation.md#step-27-remote-access-via-tailscale-opnsense-subnet-router--optional-do-this-now-to-manage-the-rest-of-this-guide-from-anywhere) rather than reinstalling Tailscale elsewhere.

---

## Step 7.3: Configure DNS in Tailscale Admin

> 💬 **In plain words:** Check that devices on the tunnel use your home's directory, so home names work and ads stay blocked even when you are away.

This is already done — [Phase 2 Step 2.7.9](phase-2-opnsense-installation.md#279-configure-dns-in-tailscale-admin-extends-ad-blocking-to-tailscale-clients) set up `192.168.5.1` as a global Tailscale nameserver with Override DNS servers on, specifically so it wouldn't have to wait until this phase — ad-blocking over Tailscale has been active since Phase 2, before Proxmox even existed.

**Confirm it's still correct:** **https://login.tailscale.com/admin/dns** → **Global nameservers** shows `192.168.5.1`, **Override DNS servers** toggled on.

**Now that Phase 5/4 actually have `*.yourdomain.com` services running**, this is the first point where you can verify the other half of what that config does — internal hostname resolution, not just ad-blocking:

```
Client queries: vault.yourdomain.com   OR   ads.example-ad-network.com
    │
    ▼  Override DNS servers forces ALL queries to 192.168.5.1 (OPNsense)
    │
    ▼  Query routed to 192.168.5.1 via subnet route (192.168.5.0/24, advertised by OPNsense)   [services at 192.168.6.0/24, also advertised]
    │
    ▼  Unbound: internal domain → host override (e.g. vault.yourdomain.com → 192.168.6.100)
    ▼           ad/tracker domain → DNSBL blocklist match → NXDOMAIN/0.0.0.0
    │
    ▼  Client connects to 192.168.6.100 (Traefik) — or the ad request never resolves
```

If you skipped Step 2.7.9 back in Phase 2, go do it now — full instructions (including the domain-restricted alternative and its trade-offs) are there, not repeated here.

> **Also check each client's own "Accept DNS" / "Use Tailscale DNS settings" preference** — it's on by default, but if anyone previously disabled it (only the *subnet router itself*, OPNsense, should have this off per Phase 2 Step 2.7.3 — client laptops/phones should not), that client will keep using its own local DNS regardless of what's configured above.

---

## Step 7.4: Install Tailscale on Client Devices

> 💬 **In plain words:** Install the Tailscale app on your laptop and phones. Each device gets its own membership card.

Install Tailscale on every device you want to use for remote access. Sign in with the **same account** on every device you personally own.

### 7.4.1: Windows Laptop

1. Go to **https://tailscale.com/download/windows**
2. Download and run the installer (`.exe`)
3. Follow the installation prompts
4. After install, a Tailscale icon appears in the **system tray** (bottom-right near the clock)
5. Click the tray icon → **Log in**
6. Sign in with the same account as Step 7.1
7. Tailscale connects automatically

**Enable subnet access on Windows:**

After connecting, right-click the Tailscale tray icon:
- Look for **Use Tailscale subnets** or **Accept routes** — make sure it is **checked/enabled**
- If you don't see it: click the tray icon → click **`...`** (three dots) → tick **Use subnet routes**

Without this, Windows won't route `192.168.5.x` or `192.168.6.x` traffic through Tailscale.

### 7.4.2: iPhone

1. App Store → search **Tailscale** (developer: Tailscale Inc.)
2. Install → Open
3. Tap **Get started** → sign in with same account
4. iOS will ask permission to add a VPN configuration → tap **Allow**
5. Toggle Tailscale **ON**

### 7.4.3: Android

1. Play Store → search **Tailscale** (developer: Tailscale Inc.)
2. Install → Open → sign in with same account
3. Android asks for VPN permission → tap **OK**
4. Toggle Tailscale **ON**

> **Mobile note:** Tailscale uses the device's VPN slot. Only one VPN can be active at a time. When Tailscale is on, your homelab is reachable. Regular internet browsing still works normally through Tailscale (it's not a full tunnel by default — only LAN traffic goes through the subnet).

---

## Step 7.5: Test Family Access

> 💬 **In plain words:** Ask a family member to open one of your services from their own phone, to prove their invite works.

Family members should already be invited and connected — that's [Phase 2 Step 2.7.8](phase-2-opnsense-installation.md#278-invite-family-members-optional-do-this-now-too), done before any of these services even existed. This step just confirms real services are now reachable for them too, and covers what to do if you skipped Step 2.7.8 until now.

### 7.5.1: If You Haven't Invited Them Yet

Go to [Phase 2 Step 2.7.8](phase-2-opnsense-installation.md#278-invite-family-members-optional-do-this-now-too) and do that first — invite/share, their device approved, route accepted. Come back here once `ping 192.168.5.1` succeeds from their device.

### 7.5.2: Test a Real Service From Their Device

Have them try, from **outside your home Wi-Fi** (mobile data):
```
http://vault.yourdomain.com
```
If DNS doesn't resolve for them, fall back to the raw LAN IP (e.g. `http://192.168.6.100`) to confirm subnet routing itself still works, then troubleshoot DNS separately (see Troubleshooting below) — DNS config ([Step 7.3](#step-73-configure-dns-in-tailscale-admin)) was configured after they were invited, so it's worth double-checking it reached them.

> **Access control note:** by default, every member of your tailnet can reach every other device on it — including OPNsense's admin UI and Proxmox's admin UI, not just the LAN services you meant to share. This guide's baseline is to restrict family members to DNS and the web proxy only: apply the ACL in [Step 7.7.3](#773-access-control-lists-acls--baseline) before you invite anyone.

---

## Step 7.6: Test Remote Access

> 💬 **In plain words:** Leave home (or switch off Wi-Fi) and test step by step: tunnel on, router reachable, names found, apps open.

> **Important:** This test must be done from outside your home LAN to be meaningful.
>
> - Turn off home Wi-Fi on your phone → use mobile data only, then test from your phone
> - Or: use a laptop at a coffee shop / different building
> - Or at home: connect your laptop to a phone hotspot (disconnected from home Wi-Fi)

### 7.6.1: Verify Tailscale is Connected on Client

**Windows:** The Tailscale tray icon should be filled/dark (not greyed out).
Click the icon — it shows:
```
Connected
This device: 100.x.x.x
```

**Phone:** Tailscale app shows a green/filled icon or "Connected" status.

### 7.6.2: Test IP Routing First (Before DNS)

Before testing domain names, confirm the subnet tunnel works at the IP level:

**Windows (PowerShell or cmd):**
```powershell
ping 192.168.5.1
```
Expected: replies from `192.168.5.1` (OPNsense)

```powershell
ping 192.168.6.100
```
Expected: replies from `192.168.6.100` (CT100, Traefik)

If pings fail → go to Troubleshooting. Don't proceed until pings work.

### 7.6.3: Test DNS Resolution

```powershell
nslookup vault.yourdomain.com
```

Expected output:
```
Server:  100.100.100.100
Address:  100.100.100.100#53

Non-authoritative answer:
Name:    vault.yourdomain.com
Address:  192.168.6.100
```

> `100.100.100.100` is Tailscale's internal DNS resolver. It forwards your `yourdomain.com` query to OPNsense (`192.168.5.1`) and returns the result.

If DNS returns `192.168.6.100` → split-DNS is working. ✅

### 7.6.4: Access All Services in Browser

| URL | Expected result |
|---|---|
| `http://vault.yourdomain.com` | Vaultwarden login page |
| `http://immich.yourdomain.com` | Immich web UI |
| `http://pdf.yourdomain.com` | Stirling-PDF dashboard |
| `http://status.yourdomain.com` | Uptime Kuma dashboard |
| `http://portainer.yourdomain.com` | Portainer login |
| `https://homelab.yourdomain.com` | Proxmox web dashboard |

### 7.6.5: Test SSH over Tailscale

```powershell
ssh root@homelab.yourdomain.com
```

The name resolves through OPNsense (Step 7.3's global nameserver) to `192.168.6.10`, which Tailscale reaches through OPNsense's advertised route. Proxmox has no `100.x.x.x` address of its own, because it doesn't run Tailscale itself. If DNS over Tailscale isn't working, `ssh root@192.168.6.10` does the same thing.

---

## Step 7.7: Security Hardening

> 💬 **In plain words:** Lock things down: decide who may reach what, and make sure the tunnel comes back on its own after a power cut.

### 7.7.1: Understand What is Exposed

Nothing is publicly accessible. Verify:

| Attack surface | Status |
|---|---|
| Open inbound ports on OPNsense | ❌ None (no port forwarding added) |
| Public DNS records for `*.yourdomain.com` | ❌ None (Cloudflare has no A records for internal services) |
| Tailscale access | ✅ Requires account login on an approved device |
| Tailscale relay traffic | ✅ End-to-end WireGuard encrypted; Tailscale servers cannot decrypt it |

### 7.7.2: Verify OPNsense's Tailscale Service Survives Reboots

The `os-tailscale` plugin starts automatically with OPNsense — no separate service to enable. After any OPNsense reboot, confirm:

1. **VPN → Tailscale → Status → General** → `BackendState: Running`
2. **https://login.tailscale.com/admin/machines** → OPNsense shows **Connected**

### 7.7.3: Access Control Lists (ACLs) — Baseline

By default, all devices on your Tailscale account can reach all other devices. Tailscale's access rules "deny access by default" and the only action is `accept` ([policy syntax](https://tailscale.com/kb/1337/policy-syntax)), so once you save rules, anything not listed is blocked. This baseline gives you full access and gives family members only **DNS** and the **web proxy (Traefik)**; the admin pages of OPNsense and Proxmox stay owner-only.

1. Admin console → **https://login.tailscale.com/admin/acls**
2. Copy the current policy somewhere safe (so you can revert), then replace it with the policy below. It adapts Tailscale's own group-based sample ([ACL samples](https://tailscale.com/kb/1192/acl-samples)) and uses the `hosts` and CIDR/port destination forms from the [policy syntax page](https://tailscale.com/kb/1337/policy-syntax). **Replace the email addresses and the two IPs with yours — these are placeholders:**

```json
{
  "groups": {
    "group:owner":  ["owner@example.com"],
    "group:family": ["family@example.com"]
  },
  "hosts": {
    "opnsense-lan": "192.168.5.1",
    "traefik":      "192.168.6.100"
  },
  "acls": [
    {
      "action": "accept",
      "src": ["group:owner"],
      "dst": ["*:*"]
    },
    {
      "action": "accept",
      "src": ["group:family"],
      "dst": ["opnsense-lan:53", "traefik:80,443"]
    }
  ]
}
```

**What it means**
- **`group:owner`** reaches everything, including OPNsense (`https://router.yourdomain.com`) and Proxmox (`https://homelab.yourdomain.com`, port 8006).
- **`group:family`** reaches only OPNsense's DNS (port 53 — the Global nameserver from [Step 7.3](#step-73-configure-dns-in-tailscale-admin) needs it) and Traefik on ports 80/443. Every web service you share is behind that one address.
- Leaving out `proto` allows both TCP and UDP, which DNS needs.
- Because all services share Traefik's IP and port, ACLs **cannot** separate one service from another. To keep a family member out of a specific service, restrict that service's router in Traefik, or do not give them an account.
- No tags are used: the destinations are subnet-routed addresses behind OPNsense (advertised in [Phase 2 Step 2.7.6](phase-2-opnsense-installation.md#276-advertise-the-lan-route)), not tagged Tailscale devices.

**Test it** — from a family member's device on mobile data:
```bash
nc -vz 192.168.6.100 443      # should connect
nc -vz 192.168.6.10 8006      # Proxmox admin — should fail
nc -vz 192.168.5.1 443        # OPNsense admin — should fail
```
and from your own device all three should connect. Keep a way into the admin pages that does not depend on Tailscale (a wired laptop on the LAN) in case a rule is wrong.

### 7.7.4: Tailscale Free Tier Limits

Check current limits at **https://tailscale.com/pricing** before relying on a specific number here — plan tiers change over time and this guide can't guarantee it's current.

---

## Testing & Verification Checklist

Perform all tests from **outside your home network** (phone on mobile data, or laptop on a different Wi-Fi):

```
[ ] VPN → Tailscale → Status → General on OPNsense shows BackendState: Running
[ ] OPNsense shows "No expiry" badge in Tailscale admin console
[ ] 192.168.5.0/24 and 192.168.6.0/24 subnets show as approved in Tailscale admin → OPNsense → route settings
[ ] (Phase 2 Step 2.7.9) Global nameserver 192.168.5.1 + Override DNS servers saved in Tailscale admin DNS
[ ] Step 7.7.3 baseline ACL saved; a family device can reach Traefik (443) but not Proxmox (8006) or OPNsense (443)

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
[ ] "Use subnet routes" / "Accept routes" enabled on Windows client ✅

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
- Windows: right-click Tailscale tray icon → confirm **Use subnet routes** is checked
- If option not visible: click tray icon → `...` → **Use subnet routes**
- Mac: Tailscale menu bar icon → **Preferences** → **Use Tailscale subnets** ✓
- Mobile: Tailscale app → Settings → Routes — accept all advertised routes

**Check 3 — Tailscale running on OPNsense?**
- OPNsense: **VPN → Tailscale → Status → General** → `BackendState` should read `Running`
- If it shows `NeedsLogin` or `Stopped`, revisit [Phase 2 Step 2.7.2](phase-2-opnsense-installation.md#272-authenticate) — the `AuthURL` may need approving again, or the plugin may need re-enabling under **VPN → Tailscale → Settings**

---

### Problem: `nslookup vault.yourdomain.com` returns no answer or NXDOMAIN

Split-DNS isn't routing queries to OPNsense.

**Check 1 — Nameserver configured correctly?**
- Admin console → **https://login.tailscale.com/admin/dns**
- Under Nameservers: should show `192.168.5.1` with domain restriction `yourdomain.com`
- If missing: re-add using [Phase 2 Step 2.7.9](phase-2-opnsense-installation.md#279-configure-dns-in-tailscale-admin-extends-ad-blocking-to-tailscale-clients)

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

1. Tailscale admin DNS page → nameserver `192.168.5.1` is present (Step 7.3)
2. OPNsense → Services → Unbound DNS → Overrides — all entries use Domain = `yourdomain.com` (not `lan`)
3. Disconnect/reconnect Tailscale on client to reload DNS settings

---

### Problem: Subnet routing works (can ping/reach `192.168.5.1`) but DNSBL ad-blocking doesn't apply over Tailscale

This means queries aren't being forwarded to OPNsense at all — either nothing was ever added under **Global nameservers** on the Tailscale DNS page (most common — the page only shows the built-in MagicDNS row by default, `100.100.100.100`, which is separate and doesn't touch ad domains), or a nameserver was added but **Override DNS servers** was never turned on. Either way, ad/tracker domains never reach Unbound, so the DNSBL blocklists (Phase 2 Step 2.6.4) never get a chance to match them. The client's IP routing to `192.168.5.0/24` working correctly is a separate thing from which DNS server it's actually using, and this is exactly the symptom of the second thing being wrong while the first thing is fine.

**Fix** (see [Step 7.3](#step-73-configure-dns-in-tailscale-admin) for the full walkthrough):
1. **https://login.tailscale.com/admin/dns** → confirm `192.168.5.1` appears under **Global nameservers** (not just the default MagicDNS row above it) — if it's missing, **Add nameserver → Custom** → `192.168.5.1`
2. Confirm **Override DNS servers** is toggled **on** — without it, a client with its own already-working local DNS won't switch over to using OPNsense at all, silently skipping the blocklist even with the nameserver added
3. On the affected client: confirm **Accept DNS** / **Use Tailscale DNS settings** is enabled (default; only OPNsense itself, the subnet router, should have this off)
4. Disconnect/reconnect Tailscale on the client to reload DNS settings, then re-test: `nslookup g.doubleclick.net` should return `NXDOMAIN`/`0.0.0.0` while on Tailscale, the same as it does on the home LAN

If you'd rather not have all DNS resolution depend on OPNsense being reachable while traveling, this is a real trade-off you're accepting to get ad-blocking on the go — see the table in Step 7.3 for the more conservative alternative.

---

### Problem: Key expiry warning or Tailscale disconnected after 180 days

If key expiry was never disabled, or the key already expired:

1. Physical access to OPNsense (or from LAN, over the web GUI): **VPN → Tailscale → Status → General** — check `BackendState`
2. If it shows `NeedsLogin`, revisit [Phase 2 Step 2.7.2](phase-2-opnsense-installation.md#272-authenticate) to re-authenticate
3. Admin console → find the OPNsense machine → **`...`** → **Disable key expiry**, if not already set
4. Confirm the machine shows **Connected** and **No expiry**

---

### Problem: After OPNsense reboot, remote access broken

The `os-tailscale` plugin should reconnect automatically. Verify:
- **VPN → Tailscale → Status → General** → `BackendState: Running`
- **https://login.tailscale.com/admin/machines** → OPNsense shows **Connected**

If it's stuck on `NeedsLogin` or `Stopped` after a reboot, re-check **VPN → Tailscale → Settings** → **Enabled** is still checked, and re-authenticate per [Phase 2 Step 2.7.2](phase-2-opnsense-installation.md#272-authenticate) if needed.

---

*Hostname: homelab.yourdomain.com (short: homelab)*
*LAN: 192.168.5.0/24, servers (OPT1): 192.168.6.0/24 | Subnet router: OPNsense (192.168.5.1) — configured in Phase 2*
*Tailscale: free/personal tier — https://login.tailscale.com/admin*
*Last updated: 2026-12-20*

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
