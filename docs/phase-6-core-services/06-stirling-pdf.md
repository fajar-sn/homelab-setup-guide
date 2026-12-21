# Step 6.6: Set Up Stirling-PDF

**Phase:** [Phase 6 — Core Services](README.md) · **Previous:** [Step 6.5: Set Up Immich (Photo Library)](05-immich.md) · **Next:** [Step 6.7: Set Up Uptime Kuma (Monitoring)](07-uptime-kuma.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Set up Stirling-PDF, a toolbox for merging, splitting and editing PDF files without uploading them to a website.

> **Goal:** PDF manipulation tool (merge, split, rotate, extract, etc.).
> **Lightweight:** ~200 MB Docker image, minimal resource usage.

## 6.6.1: Create Docker Compose for Stirling-PDF

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
mkdir -p /opt/stirling-pdf
cd /opt/stirling-pdf
```

Create `docker-compose.yml`:

```bash
cat > docker-compose.yml << 'EOF'
services:
  stirling-pdf:
    # Pinned. Latest release when written: v3.6.2 (checked 2026-12-21, github.com/Stirling-Tools/Stirling-PDF/releases).
    # The current docs use the image name stirlingtools/stirling-pdf (older guides show frooodle/s-pdf).
    image: stirlingtools/stirling-pdf:3.6.2
    container_name: stirling-pdf
    restart: always
    ports:
      - "8081:8080"
    environment:
      DOCKER_ENABLE_SECURITY: "true"            # not re-verified against v3 — see Stirling-PDF's Configuration docs
      ALLOWED_HOSTS: "192.168.6.101,pdf.yourdomain.com"
    volumes:
      - ./stirling-data/configs:/configs
      - ./stirling-data/logs:/logs
      - ./stirling-data/customFiles:/customFiles
      - ./stirling-data/pipeline:/pipeline
      - ./stirling-data/storage:/storage
      - ./stirling-data/tessdata:/usr/share/tessdata
    networks:
      - pdf-network

networks:
  pdf-network:
    driver: bridge
EOF
```

> The volumes and port follow [Stirling-PDF's Docker install page](https://docs.stirlingpdf.com/Server/Install/Docker/) (read 2026-10-19). That page recommends **4 GB of memory** for the standard image — as much as CT101's whole budget while it is still at 4 GB, half of it at 8 GB. The environment variables above were not on that page, and whether a lighter image exists for v3 is **not confirmed**. Watch memory (`docker stats`) and raise CT101's RAM, or run this service on demand, if it competes with Immich.

## 6.6.2: Start Stirling-PDF

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
docker compose up -d
```

## 6.6.3: Access Stirling-PDF Web UI

> 🖥️ **Run on:** **your laptop's browser**.

From laptop:
```
http://192.168.6.101:8081
```

You see the Stirling-PDF dashboard with tools: Merge PDFs, Split PDF, Rotate pages, Extract images, etc. ✅

## 6.6.4: Route via Traefik (`pdf.yourdomain.com`)

> 🖥️ **Run on:** 1 in the **OPNsense web UI**, 2 on **CT100 `network-svc`** shell (`ssh root@192.168.6.100`, prompt `root@network-svc`), 3 in **your laptop's browser**. When done, type `exit` to leave CT100 — the next sub-step runs on CT101 again.

> 💬 **In plain words:** Tell the receptionist (Traefik) which room Stirling-PDF is in, so you can open it as `https://pdf.yourdomain.com`.

1. **DNS:** OPNsense web UI (`https://router.yourdomain.com`) → **Services** → **Unbound DNS** → **Overrides** → add **Host** `pdf`, **Domain** `yourdomain.com`, **Type** `A`, **IP** `192.168.6.100` (Traefik on CT100, not CT101), **Description** `Stirling-PDF via Traefik` → **Save** → **Apply**.
2. **Route:** on CT100, give the service its own file. Traefik loads every file in `/opt/traefik/config/` (`--providers.file.directory=/config`, Phase 5 Step 5.8.5) and reloads on save, so no restart is needed:
   ```bash
   ssh root@192.168.6.100
   cat > /opt/traefik/config/pdf.yml << 'EOF'
   http:
     routers:
       pdf:
         rule: "Host(`pdf.yourdomain.com`)"
         entryPoints: [websecure]
         tls:
           certResolver: cloudflare
         service: pdf-svc
     services:
       pdf-svc:
         loadBalancer:
           servers:
             - url: "http://192.168.6.101:8081"
   EOF
   sed -i 's/yourdomain\.com/example.net/g' /opt/traefik/config/pdf.yml   # put your real domain in place of example.net
   ```
3. **Check:** open `https://pdf.yourdomain.com` on your laptop → Stirling-PDF loads with a padlock ✅. The first load can take a little longer while Traefik gets the certificate. If it fails: `docker logs traefik 2>&1 | tail -20` on CT100, and see Troubleshooting → "502 Bad Gateway".
4. **Applying changes:** you never need to restart Traefik for this file. It reloads on save; watch it with `docker logs -f traefik` (Ctrl+C to stop). A failed certificate is retried after a delay; to retry right away after a fix, run `cd /opt/traefik && docker compose up -d --force-recreate`. Only edits to `/opt/traefik/docker-compose.yml` or `.env` need that recreate (`docker restart` keeps the old `.env` values).

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-6-core-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
