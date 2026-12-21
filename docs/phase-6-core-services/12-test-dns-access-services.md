# Step 6.12: Test DNS & Access Services

**Phase:** [Phase 6 — Core Services](README.md) · **Previous:** [Step 6.11: Check All Traefik Routes](11-check-all-traefik-routes.md) · **Next:** [Step 6.13: Backup Strategy](13-backup-strategy.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Open every app by its name in a browser and check that it loads with a padlock.

## 6.12.1: Add Missing OPNsense DNS Overrides

> 🖥️ **Run on:** **OPNsense web UI** in your laptop's browser.

Before testing, confirm all services have a OPNsense DNS override pointing at Traefik (`192.168.6.100`). Go to OPNsense → **Services** → **Unbound DNS** → **Overrides** and verify the following entries exist:

| Host | Domain | IP Address |
|---|---|---|
| `vault` | `yourdomain.com` | `192.168.6.100` |
| `portainer` | `yourdomain.com` | `192.168.6.100` |
| `immich` | `yourdomain.com` | `192.168.6.100` |
| `pdf` | `yourdomain.com` | `192.168.6.100` |
| `status` | `yourdomain.com` | `192.168.6.100` |
| `syncthing` | `yourdomain.com` | `192.168.6.100` |
| `memos` | `yourdomain.com` | `192.168.6.100` |
| `obsidian` | `yourdomain.com` | `192.168.6.100` |
| `traefik` | `yourdomain.com` | `192.168.6.100` | ← already added in Phase 5 |

Add any that are missing, then click **Apply Changes**.

## 6.12.2: Verify DNS Resolution

> 🖥️ **Run on:** **your laptop's terminal** (not a container).

From your laptop terminal:

```bash
nslookup vault.yourdomain.com
# Expected: Address 192.168.6.100 (OPNsense split-DNS intercepted it — correct)

nslookup memos.yourdomain.com
# Expected: Address 192.168.6.100

nslookup syncthing.yourdomain.com
# Expected: Address 192.168.6.100
```

If any return a different IP or fail to resolve: the OPNsense host override for that service is missing or has a typo. Re-check Step 6.12.1.

## 6.12.3: Access All Services via HTTPS URLs

> 🖥️ **Run on:** **your laptop's browser**.

Test each URL from your laptop browser:

| URL | Expected Result |
|---|---|
| `https://vault.yourdomain.com` | Vaultwarden login page |
| `https://portainer.yourdomain.com` | Portainer login |
| `https://immich.yourdomain.com` | Immich web UI |
| `https://pdf.yourdomain.com` | Stirling-PDF dashboard |
| `https://status.yourdomain.com` | Uptime Kuma dashboard |
| `https://syncthing.yourdomain.com` | Syncthing web UI |
| `https://memos.yourdomain.com` | Memos notes UI |
| `https://obsidian.yourdomain.com` | Login prompt, then the Obsidian app |
| `https://traefik.yourdomain.com` | Traefik dashboard |

All should load with a valid HTTPS certificate (padlock icon in browser — issued by Let's Encrypt via Cloudflare DNS challenge) ✅

If you see a certificate warning: the cert may still be generating (wait 2 minutes and retry). If it persists, check Traefik logs for ACME errors.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-6-core-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
