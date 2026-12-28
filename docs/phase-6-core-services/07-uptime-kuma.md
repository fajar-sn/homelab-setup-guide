# Step 6.7: Set Up Uptime Kuma (Monitoring)

**Phase:** [Phase 6 — Core Services](README.md) · **Previous:** [Step 6.6: Set Up Stirling-PDF](06-stirling-pdf.md) · **Next:** [Step 6.8: Set Up Syncthing (File Sync)](08-syncthing.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Set up Uptime Kuma, a watchman that keeps checking every service and warns you if one stops, or if the disk is getting full.

> **Goal:** Monitor service uptime + get alerts when anything goes down.
> **Critical for NVMe-only:** Alert when disk reaches 70% capacity.

## 6.7.1: Create Docker Compose for Uptime Kuma

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
mkdir -p /opt/uptime-kuma
cd /opt/uptime-kuma
```

Create `docker-compose.yml`:

```bash
cat > docker-compose.yml << 'EOF'
services:
  uptime-kuma:
    # Pinned. Latest release when written: 2.5.13 (checked 2026-12-21, github.com/louislam/uptime-kuma/releases)
    image: louislam/uptime-kuma:2.5.13
    container_name: uptime-kuma
    restart: always
    ports:
      - "3001:3001"
    volumes:
      - ./data:/app/data
    networks:
      - kuma-network

networks:
  kuma-network:
    driver: bridge
EOF
```

## 6.7.2: Start Uptime Kuma

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
docker compose up -d
```

## 6.7.3: Access Uptime Kuma Web UI

> 🖥️ **Run on:** **your laptop's browser**.

From laptop:
```
http://192.168.6.101:3001
```

**First time:**
1. Create admin account with email + password
2. Click **Create account**

## 6.7.4: Add Monitors

> 🖥️ **Run on:** **your laptop's browser** (Uptime Kuma web UI).

In Uptime Kuma dashboard → **Add New Monitor**.

For each row below: click **Add New Monitor** → set **Monitor Type** to `HTTP(s)` → fill in **Friendly Name** and **URL** → set **Heartbeat Interval** to `60` seconds → click **Save**.

| Friendly Name | Monitor Type | URL |
|---|---|---|
| Vaultwarden | HTTP(s) | `http://192.168.6.101:8080/alive` |
| Immich | HTTP(s) | `http://192.168.6.101:2283/api/server/ping` |
| Stirling-PDF | HTTP(s) | `http://192.168.6.101:8081/health` |
| Syncthing | HTTP(s) | `http://192.168.6.101:8384` |
| Memos | HTTP(s) | `http://192.168.6.101:5230` |
| Obsidian | TCP Port | Hostname `192.168.6.101`, port `3000` |
| Traefik | HTTP(s) | `https://traefik.yourdomain.com` |
| Proxmox | HTTP(s) | `https://homelab.yourdomain.com:8006` |

**After adding all monitors, they should all show "UP" ✅**

> **Note:** Syncthing, Memos and Obsidian monitors will show "DOWN" until those services are deployed in Steps 6.8–6.10. That is expected — add them now and they will turn green after those steps.
>
> **Obsidian uses a TCP Port monitor**, not HTTP(s): its page asks for a login (Step 6.10.2), so an HTTP check would get a 401 answer instead of the page. A TCP Port monitor only checks that port 3000 answers. If you stop the container to save RAM, pause this monitor too.

## 6.7.5: Set Up Disk Usage Alert (NVMe-only)

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`), then **your laptop's browser** for the Uptime Kuma part.

Create a disk check script:

```bash
cat > /opt/uptime-kuma/check-disk.sh << 'EOF'
#!/bin/bash

# Check NVMe disk usage on Proxmox host
DISK_USAGE=$(ssh root@192.168.6.10 'df /dev/nvme0n1p3 | tail -1 | awk "{print \$5}"' | sed 's/%//')

if [ "$DISK_USAGE" -gt 70 ]; then
  echo "CRITICAL: NVMe usage at ${DISK_USAGE}%"
  exit 1
else
  echo "OK: NVMe usage at ${DISK_USAGE}%"
  exit 0
fi
EOF
chmod +x /opt/uptime-kuma/check-disk.sh
```

**For now:** Monitor disk visually via Proxmox dashboard regularly.

## 6.7.6: Route via Traefik (`status.yourdomain.com`)

> 🖥️ **Run on:** 1 in the **OPNsense web UI**, 2 on **CT100 `network-svc`** shell (`ssh root@192.168.6.100`, prompt `root@network-svc`), 3 in **your laptop's browser**. When done, type `exit` to leave CT100 — the next sub-step runs on CT101 again.

> 💬 **In plain words:** Tell the receptionist (Traefik) which room Uptime Kuma is in, so you can open it as `https://status.yourdomain.com`.

1. **DNS:** OPNsense web UI (`https://router.yourdomain.com`) → **Services** → **Unbound DNS** → **Overrides** → add **Host** `status`, **Domain** `yourdomain.com`, **Type** `A`, **IP** `192.168.6.100` (Traefik on CT100, not CT101), **Description** `Uptime Kuma via Traefik` → **Save** → **Apply**.
2. **Route:** on CT100, give the service its own file. Traefik loads every file in `/opt/traefik/config/` (`--providers.file.directory=/config`, Phase 5 Step 5.8.5) and reloads on save, so no restart is needed:
   ```bash
   ssh root@192.168.6.100
   cat > /opt/traefik/config/status.yml << 'EOF'
   http:
     routers:
       status:
         rule: "Host(`status.yourdomain.com`)"
         entryPoints: [websecure]
         tls:
           certResolver: cloudflare
         service: status-svc
     services:
       status-svc:
         loadBalancer:
           servers:
             - url: "http://192.168.6.101:3001"
   EOF
   sed -i 's/yourdomain\.com/example.net/g' /opt/traefik/config/status.yml   # put your real domain in place of example.net
   ```
3. **Check:** open `https://status.yourdomain.com` on your laptop → Uptime Kuma loads with a padlock ✅. The first load can take a little longer while Traefik gets the certificate. If it fails: `docker logs traefik 2>&1 | tail -20` on CT100, and see Troubleshooting → "502 Bad Gateway".
4. **Applying changes:** you never need to restart Traefik for this file. It reloads on save; watch it with `docker logs -f traefik` (Ctrl+C to stop). A failed certificate is retried after a delay; to retry right away after a fix, run `cd /opt/traefik && docker compose up -d --force-recreate`. Only edits to `/opt/traefik/docker-compose.yml` or `.env` need that recreate (`docker restart` keeps the old `.env` values).

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-6-core-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
