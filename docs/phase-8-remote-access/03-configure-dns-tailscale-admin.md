# Step 8.3: Configure DNS in Tailscale Admin

**Phase:** [Phase 8 — Remote Access via Tailscale](README.md) · **Previous:** [Step 8.2: Confirm the Subnet Router Is Active](02-confirm-subnet-router-is-active.md) · **Next:** [Step 8.4: Confirm Tailscale on Your Devices](04-confirm-tailscale-devices.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Check that devices on the tunnel use your home's directory, so home names work and ads stay blocked even when you are away.

This is already done — [Phase 2 Step 2.7.9](../phase-2-opnsense-installation/07-remote-access-tailscale.md#279-configure-dns-in-tailscale-admin-extends-ad-blocking-to-tailscale-clients) set up `192.168.5.1` as a global Tailscale nameserver with Override DNS servers on, specifically so it wouldn't have to wait until this phase — ad-blocking over Tailscale has been active since Phase 2, before Proxmox even existed.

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

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-8-remote-access.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
