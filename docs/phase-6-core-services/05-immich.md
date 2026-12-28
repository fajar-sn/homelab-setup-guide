# Step 6.5: Set Up Immich (Photo Library)

**Phase:** [Phase 6 — Core Services](README.md) · **Previous:** [Step 6.4: Set Up Backblaze B2 Backup for Vaultwarden](04-backblaze-b2-backup-vaultwarden.md) · **Next:** [Step 6.6: Set Up Stirling-PDF](06-stirling-pdf.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Set up Immich, your own family photo album, like Google Photos but stored on your server.

> **Goal:** Self-hosted photo management (like Google Photos). Phones upload with the **official Immich mobile app** (owner decision D-09). This differs from FUTO's model (Syncthing plus a read-only external library) — see the README's Deviations table.
> **Version note:** this step follows the **official Immich v4.0.0 `docker-compose.yml` and `example.env`** (released 2026-12-18, read 2026-12-21; v4 breaking changes only matter when upgrading an existing install — [v4 migration guide](https://immich.app/blog/v4-migration)). Immich's own file warns to use the compose file of the release you install, because the one on `main` may not be compatible — so download it from the release, do not copy it from elsewhere. Source: [Immich — Docker Compose install](https://docs.immich.app/install/docker-compose).
> **Storage:** where the photo library lives depends on whether you have hard drives — pick a path in [6.5.0](#650-choose-your-storage-path-hdd-or-no-hdd) before you start. The **database always stays on local disk** (the NVMe): Immich's `example.env` says "Network shares are not supported for the database".

## 6.5.0: Choose Your Storage Path (HDD or No HDD)

> 🖥️ **Run on:** Path A: **Proxmox host** shell (`ssh root@192.168.6.10`, prompt `root@homelab`) for the pool and `pct` commands, then **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`) for the checks. Path B: nothing to run.

Immich keeps two kinds of data, and they have different needs ([Immich — Requirements](https://docs.immich.app/install/requirements)):

| Data | Path in CT101 | Size | Where it should live |
|---|---|---|---|
| Postgres database | `/opt/immich/postgres` (`DB_DATA_LOCATION`) | "typically between 1-3 GB" | Local SSD — "should ideally use local SSD storage", and "never a network share of any kind" |
| Photo library (originals, thumbnails, encoded video) | `/opt/immich/library` (`UPLOAD_LOCATION`) | Your photos plus "10-20% on average" for thumbnails and transcoded video | No SSD requirement on that page — the HDD pool is fine |

So the only question is where the **library** goes:

| | **Path A — hard drives installed** | **Path B — no hard drives (yet)** |
|---|---|---|
| Library on | ZFS pool, dataset `tank/immich` (2-way mirror) | CT101's own disk on the NVMe |
| Room for photos | About 3.6 TiB before ZFS overhead ([design doc — Capacity](../homelab-setup-guide.md#capacity)) | About 100 GB ([design doc — Storage Layout on NVMe](../homelab-setup-guide.md#storage-layout-on-nvme-500gb)) |
| CT101 disk (Phase 5 Step 5.5.1) | `50` GB | `130` GB |
| Later move | None | Yes — design doc §14.10, once drives are added |
| When to import your full library | Right away | Not until Path A is done |

**Path A — do this before 6.5.1:**

1. Finish the storage runbook on the Proxmox host first: [design doc §14.1–§14.4](../homelab-setup-guide.md#14-hdd-migration-plan) (pre-flight, burn-in, pool, datasets). §14.2 and §14.3 erase the drives — they come only after you agree to the burn-in plan.
2. Bind-mount the dataset into CT101 at the library path, from the Proxmox host shell ([Proxmox Linux Container wiki](https://pve.proxmox.com/wiki/Linux_Container), the same form as Vaultwarden's `mp0` in §14.5):

   ```bash
   pct set 101 -mp1 /tank/immich,mp=/opt/immich/library
   pct reboot 101
   ```

   `mp1` because §14.5 gives `mp0` to Vaultwarden; use any free number.
3. Inside CT101, check the mount and ownership — the wiki warns that user mapping in unprivileged containers can cause permission problems:

   ```bash
   df -h /opt/immich/library     # should show the tank/immich dataset, not the root disk
   ls -ld /opt/immich/library
   ```

   If ownership shows as `nobody`/`nogroup`, fix it before starting Immich (the exact fix depends on your ID mapping and is **not confirmed** here).
4. Continue with 6.5.1 **unchanged**: `UPLOAD_LOCATION=/opt/immich/library` now points at the pool, and the backup script in Step 6.13.1 reads the same paths.

> **Backups on Path A:** bind-mount contents are **not included in `vzdump` backups** (Proxmox Linux Container wiki, as recorded in design doc §14.5). The library is still covered by the restic job in [Step 6.13.1](13-backup-strategy.md#6131-automated-backups-to-backblaze-b2-restic), which reads `/opt/immich/library` directly — check its first snapshot.

**Path B:** skip to 6.5.1. Read the warning in 6.5.6, and follow design doc §14.10 when you add drives.

## 6.5.1: Download the official compose file and create `.env`

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
mkdir -p /opt/immich
cd /opt/immich
wget -O docker-compose.yml https://github.com/immich-app/immich/releases/download/v4.0.0/docker-compose.yml
wget -O .env.example https://github.com/immich-app/immich/releases/download/v4.0.0/example.env
cp .env.example .env
chmod 600 .env
echo ".env" >> .gitignore
echo "library/" >> .gitignore
echo "postgres/" >> .gitignore
```

Generate a database password. Immich asks for **only the characters `A-Za-z0-9`**; hexadecimal output qualifies:

```bash
openssl rand -hex 24
```

Edit `.env` so it contains (the password is a secret and lives **only** in `.env`):

```bash
nano .env
```
```
UPLOAD_LOCATION=/opt/immich/library
DB_DATA_LOCATION=/opt/immich/postgres
TZ=Asia/Jakarta
IMMICH_VERSION=v4.0.0
DB_PASSWORD=<paste the generated password here>
DB_USERNAME=postgres
DB_DATABASE_NAME=immich
```

> `IMMICH_VERSION` pins the exact release (`v4.0.0`, checked 2026-12-21). Immich's `example.env` ships `IMMICH_VERSION=v4`, which follows the whole major version; this guide pins the exact version so nothing changes until you decide — see [Step 6.14](14-updating-services.md#step-614-updating-the-services). The other variables are the ones from `example.env` that the guide changes; `.env.example` keeps the upstream defaults.

**Reference copy of the official v4.0.0 compose file** (four services: `immich-server`, `immich-machine-learning`, `redis`, `database`; the web port is `2283:2283`). If the file you downloaded differs, trust the downloaded one:

```yaml
name: immich

services:
  immich-server:
    container_name: immich_server
    image: ghcr.io/immich-app/immich-server:${IMMICH_VERSION:-release}
    # extends:
    #   file: hwaccel.transcoding.yml
    #   service: cpu # set to one of [nvenc, quicksync, rkmpp, vaapi, vaapi-wsl] for accelerated transcoding
    volumes:
      # Do not edit the next line. If you want to change the media storage location on your system, edit the value of UPLOAD_LOCATION in the .env file
      - ${UPLOAD_LOCATION}:/data
      - ./cache:/cache
      - /etc/localtime:/etc/localtime:ro
    env_file:
      - .env
    ports:
      - '2283:2283'
    depends_on:
      - redis
      - database
    restart: always
    healthcheck:
      disable: false

  immich-machine-learning:
    container_name: immich_machine_learning
    # For hardware acceleration, add one of -[armnn, cuda, rocm, openvino, rknn] to the image tag.
    # Example tag: ${IMMICH_VERSION:-release}-cuda
    image: ghcr.io/immich-app/immich-machine-learning:${IMMICH_VERSION:-release}
    # extends: # uncomment this section for hardware acceleration - see https://docs.immich.app/features/ml-hardware-acceleration
    #   file: hwaccel.ml.yml
    #   service: cpu # set to one of [armnn, cuda, rocm, openvino, openvino-wsl, rknn] for accelerated inference - use the `-wsl` version for WSL2 where applicable
    volumes:
      - model-cache:/cache
    env_file:
      - .env
    restart: always
    healthcheck:
      disable: false

  redis:
    container_name: immich_redis
    image: valkey/valkey:9@sha256:3add1a336a920ea54770a001ab6feb3da5fceea96a40373a3a2cd469b815f0b7
    healthcheck:
      test: redis-cli ping | grep -q PONG || exit 1
    restart: always

  database:
    container_name: immich_postgres
    image: ghcr.io/immich-app/postgres:19-vectorchord1.5.0
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_USER: ${DB_USERNAME}
      POSTGRES_DB: ${DB_DATABASE_NAME}
      POSTGRES_INITDB_ARGS: '--data-checksums'
      # Uncomment the DB_STORAGE_TYPE: 'HDD' var if your database isn't stored on SSDs
      # DB_STORAGE_TYPE: 'HDD'
    volumes:
      # Do not edit the next line. If you want to change the database storage location on your system, edit the value of DB_DATA_LOCATION in the .env file
      - ${DB_DATA_LOCATION}:/var/lib/postgresql/data
    shm_size: 128mb
    restart: always
    healthcheck:
      disable: false

volumes:
  model-cache:
```

> One deliberate edit to the reference copy: the `redis` image line shows `valkey/valkey:9@sha256:…` without the Docker Hub registry prefix that the official file spells out (Docker Hub is the default registry; the digest is unchanged). Immich's `redis` service runs Valkey. New in v4: the server mounts `./cache:/cache` (that is `/opt/immich/cache` on the NVMe), and the database is PostgreSQL 19 (`19-vectorchord1.5.0`; the official file pins it by tag only, not by digest).

> **RAM:** this compose adds a machine-learning container to the earlier design; CT101 has an 8 GB budget (4 GB until the host's RAM upgrade — Phase 5 Step 5.5.1) shared with every other service. Immich's requirements page states "Minimum 6GB, recommended 8GB" ([Immich — Requirements](https://docs.immich.app/install/requirements)) — watch `docker stats` after the first photo uploads. Hardware acceleration is **not configured** in this guide (the `extends:` lines in the compose stay commented out).

## 6.5.2: Start Immich

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
cd /opt/immich
docker compose up -d
```

Wait about a minute for all four containers to start.

## 6.5.3: Verify Immich Running

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
docker ps | grep immich
```

**Should show 4 containers:** `immich_server`, `immich_machine_learning`, `immich_redis`, `immich_postgres` (the compose enables health checks, so `healthy` appears once they are ready).

## 6.5.4: Access Immich Web UI

> 🖥️ **Run on:** **your laptop's browser**.

From laptop:
```
http://192.168.6.101:2283
```

**First time:**
1. Click **Create account**
2. Email: your-email@gmail.com
3. Password: (strong password)
4. Click **Sign up**

You're now in Immich ✅

## 6.5.5: Upload from your phone (Immich app)

> 🖥️ **Run on:** **your phone** (Immich app).

1. Install the **Immich** app on your phone and enter the server URL: `https://immich.yourdomain.com` (available after Step 6.5.7; remotely, connect Tailscale first).
2. Log in with the account from 6.5.4 and turn on the app's automatic backup for the albums you choose.
3. Photos are therefore stored by Immich under `UPLOAD_LOCATION`. **Back up the database and `library/` together** — see [Step 6.13.1](13-backup-strategy.md#6131-automated-backups-to-backblaze-b2-restic).

## 6.5.6: ⚠️ Storage Limitation Warning (Path B only — until the ZFS pool exists)

> 🖥️ **Run on:** nothing to run (read only).

Skip this on Path A (6.5.0): the library is already on the pool.

| Upload rate | Duration on 100 GB |
|---|---|
| 1 GB/month | ~8 years |
| 5 GB/month | ~20 months |
| 10 GB/month | ~10 months |

**Action:** do not import your full photo library until the pool exists and `UPLOAD_LOCATION` has moved to it.

## 6.5.7: Route via Traefik (`immich.yourdomain.com`)

> 🖥️ **Run on:** 1 in the **OPNsense web UI**, 2 on **CT100 `network-svc`** shell (`ssh root@192.168.6.100`, prompt `root@network-svc`), 3 in **your laptop's browser**. When done, type `exit` to leave CT100 — the next sub-step runs on CT101 again.

> 💬 **In plain words:** Tell the receptionist (Traefik) which room Immich is in, so you can open it as `https://immich.yourdomain.com`.

1. **DNS:** OPNsense web UI (`https://router.yourdomain.com`) → **Services** → **Unbound DNS** → **Overrides** → add **Host** `immich`, **Domain** `yourdomain.com`, **Type** `A`, **IP** `192.168.6.100` (Traefik on CT100, not CT101), **Description** `Immich via Traefik` → **Save** → **Apply**.
2. **Route:** on CT100, give the service its own file. Traefik loads every file in `/opt/traefik/config/` (`--providers.file.directory=/config`, Phase 5 Step 5.8.5) and reloads on save, so no restart is needed:
   ```bash
   ssh root@192.168.6.100
   cat > /opt/traefik/config/immich.yml << 'EOF'
   http:
     routers:
       immich:
         rule: "Host(`immich.yourdomain.com`)"
         entryPoints: [websecure]
         tls:
           certResolver: cloudflare
         service: immich-svc
     services:
       immich-svc:
         loadBalancer:
           servers:
             - url: "http://192.168.6.101:2283"
   EOF
   sed -i 's/yourdomain\.com/example.net/g' /opt/traefik/config/immich.yml   # put your real domain in place of example.net
   ```
3. **Check:** open `https://immich.yourdomain.com` on your laptop → Immich loads with a padlock ✅. The first load can take a little longer while Traefik gets the certificate. If it fails: `docker logs traefik 2>&1 | tail -20` on CT100, and see Troubleshooting → "502 Bad Gateway".
4. **Applying changes:** you never need to restart Traefik for this file. It reloads on save; watch it with `docker logs -f traefik` (Ctrl+C to stop). A failed certificate is retried after a delay; to retry right away after a fix, run `cd /opt/traefik && docker compose up -d --force-recreate`. Only edits to `/opt/traefik/docker-compose.yml` or `.env` need that recreate (`docker restart` keeps the old `.env` values).

---

## Troubleshooting

### Problem: Immich shows only 2 containers running (missing one)

**Cause:** Either DB or Redis failed to start

**Solutions:**
```bash
cd /opt/immich
docker compose logs database
docker compose logs redis
# Fix the error shown, then:
docker compose restart
```

If DB crashed: check disk space on CT101:
```bash
df -h /var/lib/docker
```

### Problem: Immich ML containers high memory usage

**Cause:** Machine learning models loading into RAM

**Solutions:**
1. Immich Admin → **Administration** → **Machine Learning** → disable if not needed for now
2. Alternatively: raise CT101's RAM — 8 GB is the planned size once the host has 32 GB (Phase 5 Step 5.5.1); do not go below 4 GB


---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-6-core-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). This step's troubleshooting entries moved here from the phase README. |
