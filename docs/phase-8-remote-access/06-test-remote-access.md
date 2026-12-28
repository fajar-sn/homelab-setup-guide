# Step 8.6: Test Remote Access

**Phase:** [Phase 8 — Remote Access via Tailscale](README.md) · **Previous:** [Step 8.5: Test Family Access](05-test-family-access.md) · **Next:** [Step 8.7: Security Hardening](07-security-hardening.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Leave home (or switch off Wi-Fi) and test step by step: tunnel on, router reachable, names found, apps open.

> **Important:** This test must be done from outside your home LAN to be meaningful.
>
> - Turn off home Wi-Fi on your phone → use mobile data only, then test from your phone
> - Or: use a laptop at a coffee shop / different building
> - Or at home: connect your laptop to a phone hotspot (disconnected from home Wi-Fi)

## 8.6.1: Verify Tailscale is Connected on Client

**Windows:** The Tailscale tray icon should be filled/dark (not greyed out).
Click the icon — it shows:
```
Connected
This device: 100.x.x.x
```

**Phone:** Tailscale app shows a green/filled icon or "Connected" status.

## 8.6.2: Test IP Routing First (Before DNS)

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

## 8.6.3: Test DNS Resolution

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

## 8.6.4: Access All Services in Browser

| URL | Expected result |
|---|---|
| `http://vault.yourdomain.com` | Vaultwarden login page |
| `http://immich.yourdomain.com` | Immich web UI |
| `http://pdf.yourdomain.com` | Stirling-PDF dashboard |
| `http://status.yourdomain.com` | Uptime Kuma dashboard |
| `http://portainer.yourdomain.com` | Portainer login |
| `https://homelab.yourdomain.com` | Proxmox web dashboard |

## 8.6.5: Test SSH over Tailscale

```powershell
ssh root@homelab.yourdomain.com
```

The name resolves through OPNsense (Step 8.3's global nameserver) to `192.168.6.10`, which Tailscale reaches through OPNsense's advertised route. Proxmox has no `100.x.x.x` address of its own, because it doesn't run Tailscale itself. If DNS over Tailscale isn't working, `ssh root@192.168.6.10` does the same thing.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-8-remote-access.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
