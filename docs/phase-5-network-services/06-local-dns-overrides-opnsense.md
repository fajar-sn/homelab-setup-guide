# Step 5.6: Local DNS Overrides in OPNsense (Split DNS)

**Phase:** [Phase 5 — Network Services](README.md) · **Previous:** [Step 5.5: Create Core Services Container (ID: 101)](05-create-core-services-container.md) · **Next:** [Step 5.7: Check That Every Device Uses OPNsense for DNS](07-check-that-every-device-uses.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Add entries to your home's own directory, so names like `vault.yourdomain.com` point to your server when you are at home.

> **Goal:** names like `vault.yourdomain.com` resolve to your own servers when you're at home (or on Tailscale), instead of to the public internet.

## 5.6.1: Why OPNsense Holds the Internal Names

1. **Every device already asks OPNsense.** OPNsense is the DHCP server, so it hands out its own address (`192.168.5.1` on the LAN, `192.168.6.1` on the server subnet) as the DNS server. A name added there works on every device at once.
2. **It's always on.** OPNsense is the router; if it's down, nothing on the network works anyway. A DNS server in a container can be restarted, updated or crash on its own.
3. **One place to look.** Ad blocking (Phase 2 Step 2.6.4) and the internal names live in the same Unbound, so adding a service is one entry in one place.

> **Why there's no second DNS server (such as AdGuard Home or Pi-hole) in this guide:** it couldn't act as a backup. If OPNsense is down, devices on the LAN can't reach the server subnet either, because OPNsense is what routes between them. And a device pointed at a second server would lose these internal names and get a different set of blocklists. FUTO's guide also uses a single blocker on the router.

## 5.6.2: Configure Local DNS Overrides in OPNsense

1. Log into OPNsense at `https://router.yourdomain.com` (`https://192.168.5.1` works too if DNS is down, with a certificate warning)
2. Go to **Services** → **Unbound DNS** → **Overrides** (older OPNsense versions and guides call this "Services → DNS Resolver → Host Overrides"; field names from [OPNsense — Unbound DNS](https://docs.opnsense.org/manual/unbound.html))
3. In the host overrides list, click **+** to add an entry

Add each entry:

| Host | Domain | IP | Description |
|---|---|---|---|
| `homelab` | `yourdomain.com` | `192.168.6.10` | Proxmox management (skip if you added it in [Phase 4 Step 4.9.2](../phase-4-proxmox-installation/09-enable-https-certificate.md#492-add-the-host-override-in-opnsense)) |
| `traefik` | `yourdomain.com` | `192.168.6.100` | Traefik dashboard |
| `vault` | `yourdomain.com` | `192.168.6.100` | Vaultwarden (via Traefik) |
| `immich` | `yourdomain.com` | `192.168.6.100` | Immich (via Traefik) |
| `pdf` | `yourdomain.com` | `192.168.6.100` | Stirling-PDF (via Traefik) |
| `status` | `yourdomain.com` | `192.168.6.100` | Uptime Kuma (via Traefik) |
| `portainer` | `yourdomain.com` | `192.168.6.100` | Portainer (via Traefik) |
| `syncthing` | `yourdomain.com` | `192.168.6.100` | Syncthing (via Traefik) |
| `memos` | `yourdomain.com` | `192.168.6.100` | Memos (via Traefik) |
| `obsidian` | `yourdomain.com` | `192.168.6.100` | Obsidian web UI (via Traefik; LAN and Tailscale only) |

For each entry: **Host** + **Domain** + **Type** `A` + **IP** → **Save** → when all done, click **Apply**

> **Why does everything point to `192.168.6.100` when the apps run on CT101?**
> OPNsense DNS must resolve service names to **Traefik's IP** (CT100), not CT101's. When your browser opens `https://vault.yourdomain.com`, it connects to Traefik at `192.168.6.100:443`. Traefik then reads `services.yml` and internally forwards the request to `192.168.6.101:8080` (Vaultwarden on CT101). Without this, there would be no HTTPS certificate and no routing. Think of Traefik as the front door — DNS always points at the front door, not at the rooms behind it.

**Verify resolution from laptop:**
```bash
nslookup vault.yourdomain.com 192.168.5.1
# Should return 192.168.6.100 (your internal Traefik IP, NOT Cloudflare's public IP)
```

> **This is split-DNS in action:** OPNsense intercepts `vault.yourdomain.com` and returns the internal IP. The query never reaches Cloudflare's public DNS.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-5-network-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
