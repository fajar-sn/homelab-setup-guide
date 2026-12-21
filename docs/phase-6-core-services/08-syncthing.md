# Step 6.8: Set Up Syncthing (File Sync)

**Phase:** [Phase 6 — Core Services](README.md) · **Previous:** [Step 6.7: Set Up Uptime Kuma (Monitoring)](07-uptime-kuma.md) · **Next:** [Step 6.9: Set Up Memos (Quick Notes)](09-memos.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Set up Syncthing, which keeps a folder on your phone and a folder on the server identical.

> **Goal:** Sync files from your phone and other devices to the server automatically. Replaces Google Drive/iCloud for documents and photos. Uses P2P encrypted sync — no account required, works on your LAN without internet.
> **RAM usage:** ~50 MB idle.
> **Ports:** `8384` (web admin UI), `22000` (sync protocol), `21027` (device discovery).

## 6.8.1: Create Docker Compose for Syncthing

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

SSH into container 101 (if not already connected):

```bash
ssh root@192.168.6.101
```

Create the directory and compose file:

```bash
mkdir -p /opt/syncthing
cd /opt/syncthing

cat > docker-compose.yml << 'EOF'
services:
  syncthing:
    # Pinned. Upstream Syncthing v2.2.0; linuxserver build v2.2.0-ls241 (checked 2026-12-21, github.com/linuxserver/docker-syncthing/releases)
    image: lscr.io/linuxserver/syncthing:v2.2.0-ls241
    container_name: syncthing
    restart: always
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Jakarta
    ports:
      - "8384:8384"      # Web admin UI
      - "22000:22000/tcp" # Sync protocol (TCP)
      - "22000:22000/udp" # Sync protocol (QUIC/UDP)
      - "21027:21027/udp" # Local device discovery
    volumes:
      - ./config:/config
      - ./data:/data
    networks:
      - syncthing-network

networks:
  syncthing-network:
    driver: bridge
EOF
```

> **TZ=Asia/Jakarta:** Change this to your timezone if you are not in Indonesia (e.g. `Asia/Singapore`, `America/New_York`). This affects timestamps on sync logs.

## 6.8.2: Start Syncthing

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
docker compose up -d
```

Wait ~10 seconds for startup.

## 6.8.3: Verify Syncthing Is Running

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
docker ps | grep syncthing
```

**Expected output:** A line showing `syncthing` and status `Up X seconds` ✅

## 6.8.4: Access Syncthing Web UI

> 🖥️ **Run on:** **your laptop's browser**.

From your laptop browser:
```
http://192.168.6.101:8384
```

You will see the Syncthing dashboard. The first time you open it, it may prompt you to set a GUI password:

1. Click **Actions** (top-right) → **Settings**
2. Click the **GUI** tab
3. Set **GUI Authentication User** and **GUI Authentication Password**
4. Click **Save**

## 6.8.5: Connect Your Android Phone

> 🖥️ **Run on:** **your phone** (Syncthing-Fork app).

1. Install **Syncthing-Fork** on your phone from F-Droid: package `com.github.catfriend1.syncthingfork` ([F-Droid page](https://f-droid.org/en/packages/com.github.catfriend1.syncthingfork/); it "requires Android 6.0 or newer"). Builds are also on the project's [GitHub releases](https://github.com/researchxxl/syncthing-android/releases).
   - **Do not install the old official "Syncthing" app.** Its repository was archived on 2024-12-03 and its README says "This app is discontinued" ([syncthing/syncthing-android](https://github.com/syncthing/syncthing-android)). Syncthing-Fork is the maintained app that Syncthing's own [community page](https://docs.syncthing.net/users/contrib.html) lists for Android, and the one FUTO links.
   - Already using the old app? The fork's README links a guide, "Switching from the deprecated official version" (not reproduced here).
   - Whether Syncthing-Fork is on Google Play is **not confirmed**; its README points to GitHub releases and F-Droid.
2. Open Syncthing-Fork on your phone → tap the menu → **Show device ID**
3. Copy the long alphanumeric device ID
4. On your laptop browser, go to `http://192.168.6.101:8384`
5. Click **Add Remote Device** → paste the device ID → give it a name (e.g. `My Phone`) → click **Save**
6. On your phone, a notification will appear asking to accept the connection → tap **Accept**

The two devices are now paired.

## 6.8.6: Create a Shared Folder (e.g. Documents, or a Phone Camera Copy)

> 🖥️ **Run on:** **your laptop's browser** (Syncthing web UI) and **your phone**.

> **Photos go to Immich with the Immich app** (Step 6.5.5), not through Syncthing. Syncthing here carries documents, notes and other files. If you *also* want a plain copy of your camera roll on the server, sync it as below with the folder type **Send Only** — it does not become an Immich library.

On the Syncthing web UI (`http://192.168.6.101:8384`):

1. Click **Add Folder**
2. **Folder Label:** `Phone Camera` (or any name you like)
3. **Folder Path:** `/data/phone-camera` (this maps to `./data/phone-camera` inside the container)
4. Under the **Sharing** tab: tick your phone's device name
5. Under the **Advanced** tab set **Folder Type** to **Send Only** on the **phone** side for a camera folder (the folder type's `sendonly` description in Syncthing's docs: "it will not be modified by Syncthing on this device"). FUTO's guide chooses Send Only for photos and videos it records, and Send & Receive for documents it wants both ways.
6. Click **Save**

On your phone, a notification appears to accept the shared folder → tap **Accept** and choose a local folder (e.g. your DCIM folder).

Files will now sync automatically whenever phone and server can reach each other (see the hardening in Step 6.8.7 first).

> **Sync is not backup.** A file deleted on the phone is deleted on the server too, even with Send Only. [Phase 7 Step 7.6](../phase-7-storage-device-backup/06-sync-back-syncthing.md#step-76-sync-and-back-up-with-syncthing-android-linux-mac-windows) turns on file versioning on the server and adds ZFS snapshots, which is what makes this a backup.

## 6.8.7: Harden Syncthing: no global discovery, fixed server address

> 🖥️ **Run on:** **your laptop's browser** (Syncthing web UI) and **your phone**.

FUTO's guide (Syncthing chapter, "Don't trust local or global discovery") explains why; the option names are from [Syncthing's configuration docs](https://docs.syncthing.net/users/config.html).

1. **Turn off global discovery.** Web UI → **Actions** → **Settings** → **Connections** → uncheck **Global Discovery** (the option `globalAnnounceEnabled`: "announce this device to the global announce (discovery) server, and also use it to look up other devices"). FUTO: unchecking it removes the information shared with external servers (your IP address, that you use Syncthing, when you are online) and an unnecessary point of failure. FUTO keeps **Local Discovery** checked.
2. **Use a fixed address, not `dynamic`, for the server on your phone.** In the Android app, edit the server device → **Addresses** → replace `dynamic` with `tcp://192.168.6.101:22000`. In Syncthing's docs `dynamic` means "to use local and global discovery to find the device"; a fixed address is written as `tcp://host:port`. FUTO's rule: do not leave Addresses on dynamic — enter the server's IP, and test it three separate times under three conditions (on the home network, on mobile data with Tailscale connected, and after reconnecting). Over Tailscale the LAN address works because OPNsense advertises the subnet.
3. **Camera folder: Send Only** — see Step 6.8.6.
4. Not changed here: NAT traversal and relays (`natEnabled`, `relaysEnabled`) — FUTO does not cover them and what disabling them does to Android connectivity is **not confirmed**.

## 6.8.8: Add OPNsense DNS Override for Syncthing

> 🖥️ **Run on:** **OPNsense web UI** in your laptop's browser.

1. Open OPNsense web UI (`https://router.yourdomain.com`) → **Services** → **Unbound DNS** → **Overrides**
2. Add a host override:
   - **Host:** `syncthing`
   - **Domain:** `yourdomain.com`
   - **Type:** `A`
   - **IP:** `192.168.6.100` ← Traefik (CT100), not CT101
   - **Description:** `Syncthing via Traefik`
3. Click **Save** → **Apply**

## 6.8.9: Route via Traefik (`syncthing.yourdomain.com`)

> 🖥️ **Run on:** 2 on **CT100 `network-svc`** shell (`ssh root@192.168.6.100`, prompt `root@network-svc`), 3 in **your laptop's browser**. When done, type `exit` to leave CT100 — the next sub-step runs on CT101 again.

> 💬 **In plain words:** Tell the receptionist (Traefik) which room Syncthing is in, so you can open it as `https://syncthing.yourdomain.com`.

1. **DNS:** done in the sub-step above.
2. **Route:** on CT100, give the service its own file. Traefik loads every file in `/opt/traefik/config/` (`--providers.file.directory=/config`, Phase 5 Step 5.8.5) and reloads on save, so no restart is needed:
   ```bash
   ssh root@192.168.6.100
   cat > /opt/traefik/config/syncthing.yml << 'EOF'
   http:
     routers:
       syncthing:
         rule: "Host(`syncthing.yourdomain.com`)"
         entryPoints: [websecure]
         tls:
           certResolver: cloudflare
         service: syncthing-svc
     services:
       syncthing-svc:
         loadBalancer:
           servers:
             - url: "http://192.168.6.101:8384"
   EOF
   sed -i 's/yourdomain\.com/example.net/g' /opt/traefik/config/syncthing.yml   # put your real domain in place of example.net
   ```
3. **Check:** open `https://syncthing.yourdomain.com` on your laptop → Syncthing loads with a padlock ✅. The first load can take a little longer while Traefik gets the certificate. If it fails: `docker logs traefik 2>&1 | tail -20` on CT100, and see Troubleshooting → "502 Bad Gateway".
4. **Applying changes:** you never need to restart Traefik for this file. It reloads on save; watch it with `docker logs -f traefik` (Ctrl+C to stop). A failed certificate is retried after a delay; to retry right away after a fix, run `cd /opt/traefik && docker compose up -d --force-recreate`. Only edits to `/opt/traefik/docker-compose.yml` or `.env` need that recreate (`docker restart` keeps the old `.env` values).

> ⚠️ **Security note:** Keep the Syncthing admin UI accessible on LAN only. Do not expose port 8384 to the internet. Traefik will serve it internally via HTTPS.

---

## Troubleshooting

### Problem: Syncthing shows "Disconnected" for phone

**Cause:** Phone and server are not on the same network, or discovery is blocked

**Solutions:**
```bash
# 1. Confirm Syncthing container is running
docker ps | grep syncthing

# 2. Check all ports are open (should see 8384, 22000, 21027)
ss -tulnp | grep -E "8384|22000|21027"

# 3. In Syncthing web UI → Actions → Advanced → confirm the device ID matches what you entered on your phone

# 4. Try adding the server's IP manually on your phone:
#    Syncthing app → (server device) → Edit → Addresses → add tcp://192.168.6.101:22000
```


---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-6-core-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). This step's troubleshooting entries moved here from the phase README. |
