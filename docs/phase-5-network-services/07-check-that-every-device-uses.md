# Step 5.7: Check That Every Device Uses OPNsense for DNS

**Phase:** [Phase 5 — Network Services](README.md) · **Previous:** [Step 5.6: Local DNS Overrides in OPNsense (Split DNS)](06-local-dns-overrides-opnsense.md) · **Next:** [Step 5.8: Install Traefik](08-install-traefik.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Make sure every device asks your router for directions. Devices that ask someone else (Google, your provider) will not find your home names and will not get ad-blocking.

> **IMPORTANT:** Read carefully before changing any OPNsense DNS settings.

## 5.7.1: DNS Role Summary

| Component | Role | IP | Port |
|---|---|---|---|
| OPNsense Unbound | **The only DNS server** (DHCP hands this out) | 192.168.5.1 (LAN) / 192.168.6.1 (server subnet) | 53 |
| Unbound Blocklist | Ad-blocking DNSBL (Services → Unbound DNS → Blocklists, runs inside Unbound) | – | – |
| Unbound Overrides | Internal `*.yourdomain.com` names (Step 5.6) | – | – |

**Rule:** OPNsense DHCP must serve its own address as DNS (`192.168.5.1` on the LAN, `192.168.6.1` on OPT1).

## 5.7.2: Verify OPNsense DHCP DNS Is Correct

1. OPNsense web UI (`https://router.yourdomain.com`) → **Services** → **Kea DHCP** → **KEA DHCPv4** → **Subnets** tab (this guide uses Kea; there is no "DHCP Server → LAN" page — [OPNsense — Kea DHCP](https://docs.opnsense.org/manual/kea.html))
2. Open the LAN subnet (`192.168.5.0/24`), then the OPT1 subnet (`192.168.6.0/24`)
3. Verify **Auto collect option data** is checked (Phase 2 Step 2.6.2). Kea then offers the interface's own address as router **and** DNS server (`192.168.5.1` on LAN, `192.168.6.1` on OPT1) and the form hides those fields ✅
   - If you ever unchecked it, the **DNS servers** field must hold the interface's own address

> ⚠️ **Do NOT put any other DNS server in DHCP** (a public resolver, or a container's IP). Devices using it would bypass the Unbound Blocklist and lose the internal `*.yourdomain.com` names.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-5-network-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
