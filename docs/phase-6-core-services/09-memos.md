# Step 6.9: Set Up Memos (Quick Notes)

**Phase:** [Phase 6 — Core Services](README.md) · **Previous:** [Step 6.8: Set Up Syncthing (File Sync)](08-syncthing.md) · **Next:** [Step 6.10: Set Up Obsidian in the Browser (Notes Web UI)](10-obsidian-browser.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Set up Memos, a simple notes board for quick thoughts and lists.

> **Goal:** Self-hosted quick note app — replaces Google Keep. Runs as a single lightweight container. Accessible from any browser on your LAN.
> **RAM usage:** ~50 MB.
> **Port 5230:** Web UI and REST API.

## 6.9.1: Create Docker Compose for Memos

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

SSH into container 101 (if not already connected):

```bash
ssh root@192.168.6.101
```

Create the directory and compose file:

```bash
mkdir -p /opt/memos
cd /opt/memos

cat > docker-compose.yml << 'EOF'
services:
  memos:
    # Pinned (the old 'stable' tag moves). Latest release when written: 26.11.3 (Memos uses calendar versions `YY.MM.N` since 26.10.0; fresh installs need no migration), image tag 26.11.3 (checked 2026-12-21, github.com/usememos/memos/releases)
    image: neosmemo/memos:26.11.3
    container_name: memos
    restart: always
    ports:
      - "5230:5230"
    volumes:
      - ./data:/var/opt/memos
    networks:
      - memos-network

networks:
  memos-network:
    driver: bridge
EOF
```

## 6.9.2: Start Memos

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
docker compose up -d
```

Wait ~10 seconds for startup.

## 6.9.3: Verify Memos Is Running

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
docker ps | grep memos
```

**Expected output:** A line showing `memos` and status `Up X seconds` ✅

## 6.9.4: Access Memos Web UI

> 🖥️ **Run on:** **your laptop's browser**.

From your laptop browser:
```
http://192.168.6.101:5230
```

You will see the Memos welcome screen:

1. Click **Sign up**
2. Enter a username (e.g. your first name) and password
3. Click **Sign up**

You are now in Memos. You can start writing notes immediately. ✅

**On your phone:** Navigate to `http://192.168.6.101:5230` in your phone browser and add it to your home screen for quick access (works as a PWA — Progressive Web App).

## 6.9.5: Add OPNsense DNS Override for Memos

> 🖥️ **Run on:** **OPNsense web UI** in your laptop's browser.

1. Open OPNsense web UI (`https://router.yourdomain.com`) → **Services** → **Unbound DNS** → **Overrides**
2. Add a host override:
   - **Host:** `memos`
   - **Domain:** `yourdomain.com`
   - **Type:** `A`
   - **IP:** `192.168.6.100` ← Traefik (CT100), not CT101
   - **Description:** `Memos via Traefik`
3. Click **Save** → **Apply**

## 6.9.6: Route via Traefik (`memos.yourdomain.com`)

> 🖥️ **Run on:** 2 on **CT100 `network-svc`** shell (`ssh root@192.168.6.100`, prompt `root@network-svc`), 3 in **your laptop's browser**. When done, type `exit` to leave CT100 — the next sub-step runs on CT101 again.

> 💬 **In plain words:** Tell the receptionist (Traefik) which room Memos is in, so you can open it as `https://memos.yourdomain.com`.

1. **DNS:** done in the sub-step above.
2. **Route:** on CT100, give the service its own file. Traefik loads every file in `/opt/traefik/config/` (`--providers.file.directory=/config`, Phase 5 Step 5.8.5) and reloads on save, so no restart is needed:
   ```bash
   ssh root@192.168.6.100
   cat > /opt/traefik/config/memos.yml << 'EOF'
   http:
     routers:
       memos:
         rule: "Host(`memos.yourdomain.com`)"
         entryPoints: [websecure]
         tls:
           certResolver: cloudflare
         service: memos-svc
     services:
       memos-svc:
         loadBalancer:
           servers:
             - url: "http://192.168.6.101:5230"
   EOF
   sed -i 's/yourdomain\.com/example.net/g' /opt/traefik/config/memos.yml   # put your real domain in place of example.net
   ```
3. **Check:** open `https://memos.yourdomain.com` on your laptop → Memos loads with a padlock ✅. The first load can take a little longer while Traefik gets the certificate. If it fails: `docker logs traefik 2>&1 | tail -20` on CT100, and see Troubleshooting → "502 Bad Gateway".
4. **Applying changes:** you never need to restart Traefik for this file. It reloads on save; watch it with `docker logs -f traefik` (Ctrl+C to stop). A failed certificate is retried after a delay; to retry right away after a fix, run `cd /opt/traefik && docker compose up -d --force-recreate`. Only edits to `/opt/traefik/docker-compose.yml` or `.env` need that recreate (`docker restart` keeps the old `.env` values).

---

## Troubleshooting

### Problem: Memos container starts but UI shows blank page or error

**Cause:** Data directory permissions issue or port conflict

**Solutions:**
```bash
cd /opt/memos

# Check container logs for errors
docker compose logs memos

# Check if port 5230 is already used by something else
ss -tulnp | grep 5230

# If there is a permissions error on ./data, fix it:
chown -R 1000:1000 ./data
docker compose restart
```


---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-6-core-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). This step's troubleshooting entries moved here from the phase README. |
