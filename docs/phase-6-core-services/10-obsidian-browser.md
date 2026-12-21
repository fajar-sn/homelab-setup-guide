# Step 6.10: Set Up Obsidian in the Browser (Notes Web UI)

**Phase:** [Phase 6 — Core Services](README.md) · **Previous:** [Step 6.9: Set Up Memos (Quick Notes)](09-memos.md) · **Next:** [Step 6.11: Check All Traefik Routes](11-check-all-traefik-routes.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Put a copy of the Obsidian notes app on the server, so you can open your notes from any web browser, even on a computer where Obsidian is not installed.

> **Goal:** Open your Obsidian vault from a browser. LinuxServer's `obsidian` image runs the Obsidian desktop app inside the container and "streams a desktop or single application to your web browser" ([LinuxServer docs](https://docs.linuxserver.io/images/docker-obsidian/)). It opens the same vault folder that Syncthing keeps in sync, so the server becomes one more Obsidian device: your plugins, settings and Bases work as they do on your laptop.
> **Phones:** keep using the normal Obsidian app with the synced vault. This step is for computers.
> **RAM usage:** not published by LinuxServer and **not measured**. Check it with `docker stats obsidian` after you have used it for a while. CT101's 8 GB is shared with Immich, which asks for all of it, so you can stop this container when you don't need it (`docker compose stop` in `/opt/obsidian`).
> **Port 3000:** HTTP, for Traefik only ("Obsidian desktop gui HTTP, must be proxied"). The image's own HTTPS port, 3001, is **not published**: Uptime Kuma already uses 3001 on CT101, and Traefik provides the HTTPS.

> ⚠️ **Security: read this first.** LinuxServer's docs say "By default there is no authentication", and that anyone who can reach the GUI "can gain root inside the container" (its web desktop has a terminal with passwordless `sudo`). So this step:
> - turns on the image's own login (`CUSTOM_USER` and `PASSWORD`, HTTP basic auth, which the docs call "suitable only for a trusted local network": your LAN and Tailscale);
> - serves it **only** through Traefik on your LAN and Tailscale. Never route it through the Cloudflare Tunnel or any public URL; the docs say "Do not expose it to the Internet unless you have secured it properly";
> - mounts **only the vault folder** into the container, not the rest of Syncthing's data.

## 6.10.1: Create the vault folder in Syncthing

> 🖥️ **Run on:** **your laptop's browser** (Syncthing web UI).

On the Syncthing web UI (`http://192.168.6.101:8384`):

1. Click **Add Folder**
2. **Folder Label:** `ObsidianVault`
3. **Folder Path:** `/data/ObsidianVault` (on CT101 this is `/opt/syncthing/data/ObsidianVault`)
4. Under the **Sharing** tab: tick your phone and your laptop
5. Leave **Folder Type** on **Send & Receive** (notes are edited on every device; Step 6.8.6 uses Send & Receive for documents too)
6. Click **Save**

On each device, accept the shared folder and choose a local folder (for example `~/Documents/ObsidianVault` on a laptop). Then open Obsidian there → **Open folder as vault** → pick that folder.

> **Already have a vault?** Share it from the device that has it instead: in that device's Syncthing, add the existing vault folder and share it with the server, then accept it on the server with the path `/data/ObsidianVault`.

## 6.10.2: Create the login file

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

SSH into container 101 (if not already connected):

```bash
ssh root@192.168.6.101
```

```bash
mkdir -p /opt/obsidian
cd /opt/obsidian

cat > .env << 'EOF'
# Login for the Obsidian web UI (HTTP basic auth) — DO NOT commit this file to Git
CUSTOM_USER=yourname
PASSWORD=ChangeMe-UseALongRandomPassword
EOF
chmod 600 .env
```

Generate a long random password and save it in Vaultwarden. Also create `/opt/obsidian/.env.example` with the same two names and empty values (see the README's "Secrets & Environment Files").

## 6.10.3: Create Docker Compose for Obsidian

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
cat > docker-compose.yml << 'EOF'
services:
  obsidian:
    # Pinned. Obsidian v1.15.1; linuxserver build v1.15.1-ls158 (checked 2026-12-21, github.com/linuxserver/docker-obsidian/releases)
    image: lscr.io/linuxserver/obsidian:v1.15.1-ls158
    container_name: obsidian
    # unless-stopped (not always): if you stop it to save RAM, it stays stopped after a reboot
    restart: unless-stopped
    env_file: .env          # CUSTOM_USER and PASSWORD (the login)
    environment:
      - PUID=1000           # same user as Syncthing, so both can write the vault
      - PGID=1000
      - TZ=Asia/Jakarta
    ports:
      - "3000:3000"         # HTTP for Traefik only; 3001 is not published (Uptime Kuma uses it)
    volumes:
      - ./config:/config
      - /opt/syncthing/data/ObsidianVault:/config/ObsidianVault
    shm_size: "1gb"         # LinuxServer: "needed for electron applications to function properly"
    networks:
      - obsidian-network

networks:
  obsidian-network:
    driver: bridge
EOF
```

> **After Phase 7:** Phase 7 Step 7.1 mounts the pool's `tank/syncthing` at `/opt/syncthing/data`. The vault path stays the same, but restart this container afterwards (`docker compose restart`) so it sees the new mount.

## 6.10.4: Start Obsidian and verify

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
docker compose up -d
docker ps | grep obsidian
```

**Expected output:** A line showing `obsidian` and status `Up X seconds` ✅

> **Not confirmed:** that this image's browser streaming works inside an unprivileged LXC like CT101. LinuxServer's docs do not cover LXC. A GPU is optional ("the CPU pipeline is fast enough for smooth sessions on modest hardware"), so no `/dev/dri` passthrough is set up here. If the container keeps restarting, see Troubleshooting.

## 6.10.5: Add OPNsense DNS Override for Obsidian

> 🖥️ **Run on:** **OPNsense web UI** in your laptop's browser.

1. Open OPNsense web UI (`https://router.yourdomain.com`) → **Services** → **Unbound DNS** → **Overrides**
2. Add a host override:
   - **Host:** `obsidian`
   - **Domain:** `yourdomain.com`
   - **Type:** `A`
   - **IP:** `192.168.6.100` ← Traefik (CT100), not CT101
   - **Description:** `Obsidian web UI via Traefik`
3. Click **Save** → **Apply**

## 6.10.6: Route via Traefik (`obsidian.yourdomain.com`)

> 🖥️ **Run on:** 2 on **CT100 `network-svc`** shell (`ssh root@192.168.6.100`, prompt `root@network-svc`), 3 in **your laptop's browser**. When done, type `exit` to leave CT100 — the next sub-step runs on CT101 again.

> 💬 **In plain words:** Tell the receptionist (Traefik) which room the Obsidian web UI is in, so you can open it as `https://obsidian.yourdomain.com`.

1. **DNS:** done in the sub-step above.
2. **Route:** on CT100, give the service its own file. Traefik loads every file in `/opt/traefik/config/` (`--providers.file.directory=/config`, Phase 5 Step 5.8.5) and reloads on save, so no restart is needed:
   ```bash
   ssh root@192.168.6.100
   cat > /opt/traefik/config/obsidian.yml << 'EOF'
   http:
     routers:
       obsidian:
         rule: "Host(`obsidian.yourdomain.com`)"
         entryPoints: [websecure]
         tls:
           certResolver: cloudflare
         service: obsidian-svc
     services:
       obsidian-svc:
         loadBalancer:
           servers:
             - url: "http://192.168.6.101:3000"
   EOF
   sed -i 's/yourdomain\.com/example.net/g' /opt/traefik/config/obsidian.yml   # put your real domain in place of example.net
   ```
3. **Check:** open `https://obsidian.yourdomain.com` on your laptop → the Obsidian web UI loads with a padlock ✅. The first load can take a little longer while Traefik gets the certificate. If it fails: `docker logs traefik 2>&1 | tail -20` on CT100, and see Troubleshooting → "502 Bad Gateway".
4. **Applying changes:** you never need to restart Traefik for this file. It reloads on save; watch it with `docker logs -f traefik` (Ctrl+C to stop). A failed certificate is retried after a delay; to retry right away after a fix, run `cd /opt/traefik && docker compose up -d --force-recreate`. Only edits to `/opt/traefik/docker-compose.yml` or `.env` need that recreate (`docker restart` keeps the old `.env` values).

## 6.10.7: Open the vault in the browser

> 🖥️ **Run on:** **your laptop's browser**.

1. Open `https://obsidian.yourdomain.com`, **not** `http://192.168.6.101:3000`. LinuxServer's docs say "HTTPS is required": the browser's video features (WebCodecs) "only work in a secure context".
2. Log in with the `CUSTOM_USER` and `PASSWORD` from Step 6.10.2.
3. Obsidian opens in the page → **Open folder as vault** → choose `/config/ObsidianVault`.
4. Create a test note and check that it appears on your laptop within a few seconds. ✅

> **One vault, several editors.** The server is now one more device editing the same files. If the same note is changed on two devices before Syncthing has synced, Syncthing keeps the other version as a `.sync-conflict-…` file next to it. See Troubleshooting.

---

## Troubleshooting

### Problem: Obsidian web UI stays black, or never finishes connecting

**Cause:** Most often the page was opened over plain HTTP. LinuxServer's docs say "HTTPS is required" because the browser's video features (WebCodecs) "only work in a secure context".

**Solutions:**
1. Open `https://obsidian.yourdomain.com`, not `http://192.168.6.101:3000`.
2. Check the route and the container:
```bash
cd /opt/obsidian
docker compose logs --tail 50 obsidian
ss -tlnp | grep 3000          # port 3000 must be listening
```
3. If the page loads but the stream never starts, the proxy may not be passing WebSocket connections. LinuxServer's docs list "proxying websockets and subfolders correctly" as a reverse-proxy requirement and link their [Selkies reverse proxy guide](https://docs.linuxserver.io/selkies/user-guide/reverse-proxy/). **Not confirmed** with this guide's Traefik route; check Traefik's logs while the page loads.

### Problem: Obsidian container keeps restarting

**Cause:** Not confirmed. Possible causes: the `shm_size` line is missing (LinuxServer says it is "needed for electron applications to function properly"), the vault folder does not exist yet, or the image's streaming does not run inside an unprivileged LXC (not covered by LinuxServer's docs).

**Solutions:**
```bash
cd /opt/obsidian
docker compose logs --tail 100 obsidian
ls -ld /opt/syncthing/data/ObsidianVault   # must exist, owned by 1000:1000
```
If the logs point at the LXC (permission or device errors), stop the container and use Obsidian on your devices only; report what the logs say before changing CT101's settings.

### Problem: Files named `.sync-conflict-…` appear in the vault

**Cause:** The same note was changed on two devices (for example in the browser and on your phone) before Syncthing synced them. Syncthing keeps the other version in a conflict file instead of losing it.

**Solutions:**
1. Open both files, merge the text into the real note, and delete the conflict file.
2. Avoid editing the same note in two places at once. The browser copy keeps running after you close the tab, with whatever note you had open still open.


---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-6-core-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). This step's troubleshooting entries moved here from the phase README. |
