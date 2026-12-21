# Homelab Setup Guide — Phase 6
## Core Services

**Target:** Deploy all personal services in CT101 via Docker — Portainer, Vaultwarden, Immich, Stirling-PDF, Uptime Kuma, Syncthing, Memos
**Timeframe:** Day 2–3 (4–6 hours)
**Prerequisite:** [Phase 5 — Network Services](phase-5-network-services.md) complete (CT101 running, Traefik ready at 192.168.6.100:443)
**Outcome:** All personal services accessible via `*.yourdomain.com` internal HTTPS URLs through Traefik
**Next:** [Phase 7 — Storage & Device Backup](phase-7-storage-device-backup.md)
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

---

## Table of Contents

1. [Phase 6 Overview](#phase-6-overview)
2. [Install Docker in CT101](#step-61-install-docker-in-core-services-container)
3. [Install Portainer](#step-62-install-portainer-docker-management-ui)
4. [Set Up Vaultwarden](#step-63-set-up-vaultwarden-password-manager)
5. [Set Up Backblaze B2 Backup](#step-64-set-up-backblaze-b2-backup-for-vaultwarden)
6. [Set Up Immich](#step-65-set-up-immich-photo-library) (start with [6.5.0 — storage path](#650-choose-your-storage-path-hdd-or-no-hdd))
7. [Set Up Stirling-PDF](#step-66-set-up-stirling-pdf)
8. [Set Up Uptime Kuma](#step-67-set-up-uptime-kuma-monitoring)
9. [Set Up Syncthing](#step-68-set-up-syncthing-file-sync)
10. [Set Up Memos](#step-69-set-up-memos-quick-notes)
11. [Configure Traefik Routes](#step-610-configure-traefik-routes)
12. [Test DNS & Access Services](#step-611-test-dns--access-services)
13. [Backup Strategy](#step-612-backup-strategy)
14. [Updating the Services](#step-613-updating-the-services)
15. [Testing & Verification Checklist](#testing--verification-checklist)
16. [Troubleshooting](#troubleshooting)

---

## Phase 6 Overview

### The Story in Plain Words

*New to IT? Read this first. Each step below also opens with an "In plain words" line. For single terms, see the [Plain-Language Glossary](../README.md#plain-language-glossary).*

The workshop flat (CT101) is empty. In this phase you **move in the useful shops**, one by one.

Each app arrives in its own **sealed lunch box** (a *Docker container*) that holds everything the app needs. You can drop a box in, take it out, or swap it for a newer one without spilling food all over the kitchen. A **control panel on the wall** (*Portainer*) shows every box and whether it is running.

The shops you move in:

- A **home safe for passwords** (*Vaultwarden*). It is so important that a **locked copy of its contents goes to a bank vault in another city** (*restic* backups to *Backblaze B2*). If the house burns down, the copy survives. Only you hold the key to that copy, and if you lose that key, the copy cannot be opened by anyone, including you.
- Your own **family photo album** (*Immich*), like Google Photos, but on your own shelf.
- A **toolbox for PDF files** (*Stirling-PDF*): merge, split, sign, without uploading them to a website.
- A **night watchman** (*Uptime Kuma*) who keeps checking every door and warns you when one gets stuck, or when the storeroom is getting full.
- A **courier** (*Syncthing*) who keeps the same folder on your phone and on the server matching.
- A **notice board for sticky notes** (*Memos*).

For each new shop you **tell the receptionist which room it is in** (a *Traefik route*), so visitors can find it by name. Then you write down **how each shop is backed up**, and how to **update** it. Every box has an exact model number (a *pinned version*), so nothing changes by surprise. You decide when to upgrade.

| In the story | The real thing |
|---|---|
| Sealed lunch box | Docker container |
| Control panel on the wall | Portainer |
| Home safe | Vaultwarden (password manager) |
| Locked copy in a far-away bank vault | Encrypted restic backup on Backblaze B2 |
| Photo album / PDF toolbox / sticky notes | Immich / Stirling-PDF / Memos |
| Night watchman | Uptime Kuma |
| Courier | Syncthing |
| Telling the receptionist the room | Traefik route in `services.yml` |
| Exact model number | Pinned image tag |

### Services Being Deployed

| Service | Type | Port | Container | Purpose |
|---|---|---|---|---|
| **Portainer CE** | Docker | 9000, 9443 | CT101 | Docker container management UI |
| **Vaultwarden** | Docker | 8080 (internal) | CT101 | Self-hosted password manager |
| **Immich** | Docker | 2283 (internal) | CT101 | Photo library (Google Photos alternative) |
| **Stirling-PDF** | Docker | 8081 (internal) | CT101 | PDF editing tools |
| **Uptime Kuma** | Docker | 3001 (internal) | CT101 | Service uptime monitoring |
| **Syncthing** | Docker | 8384 (internal) | CT101 | File sync — phone/devices to server |
| **Memos** | Docker | 5230 (internal) | CT101 | Quick notes (Google Keep replacement) |

### URL Access Map (After Phase 6)

| URL | Service | Underlying Port |
|---|---|---|
| `https://vault.yourdomain.com` | Vaultwarden | CT101:8080 → Traefik |
| `https://immich.yourdomain.com` | Immich | CT101:2283 → Traefik |
| `https://pdf.yourdomain.com` | Stirling-PDF | CT101:8081 → Traefik |
| `https://status.yourdomain.com` | Uptime Kuma | CT101:3001 → Traefik |
| `https://portainer.yourdomain.com` | Portainer | CT101:9000 → Traefik |
| `https://syncthing.yourdomain.com` | Syncthing | CT101:8384 → Traefik |
| `https://memos.yourdomain.com` | Memos | CT101:5230 → Traefik |

> **All `*.yourdomain.com` URLs route through Traefik at 192.168.6.100 — not directly to CT101. OPNsense resolves them internally via split-DNS. All routes are HTTPS with auto-renewed Let's Encrypt certs via Cloudflare DNS challenge.**

### Storage Warning (NVMe-only Setup)

```
Total NVMe: ~500 GB
  Used (Proxmox OS + CT overhead): ~100 GB
  Available for Docker volumes: ~300 GB
  
Immich allocation: ~100 GB
  → DO NOT import your full photo library yet
  → Use only for NEW photos until HDD arrives (Phase HDD Migration)
```

---

### Step 6.1: Install Docker in Core Services Container

> 💬 **In plain words:** Install Docker, the system that runs each app in its own sealed box.

SSH into container 101:

```bash
ssh root@192.168.6.101
```

> `nesting` and `keyctl` must already be enabled on CT101 ([Phase 5 Step 5.5.2](phase-5-network-services.md#552-enable-nesting-and-keyctl-docker-needs-both)); without them Docker will not run in this container.

Install Docker from Docker's official apt repository:

```bash
apt update
apt install -y ca-certificates curl
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker
```

> These are the commands from Docker's own page ([Install Docker Engine on Debian](https://docs.docker.com/engine/install/debian/), read 2026-10-19; `sudo` dropped because you are root in the container). It supports Debian 12 (bookworm) and 13. The Compose plugin gives you `docker compose` (Compose v2) — use that, not the old `docker-compose` command. Docker's page warns that ports published by Docker bypass `ufw`/`firewalld` rules, so do not rely on a container-level firewall to hide a published port.

Verify:

```bash
docker --version
docker compose version
docker run --rm hello-world
```

**Expected:** a Docker version line, a Compose version line, and `Hello from Docker!` from the test container ✅

---

### Step 6.2: Install Portainer (Docker Management UI)

> 💬 **In plain words:** Add Portainer, a control panel in your browser that shows every app box and whether it is running.

> **Goal:** Web UI to manage Docker containers across all services. Access at port 9000.

SSH into container 101:

```bash
ssh root@192.168.6.101
```

Create Portainer directory and compose file:

```bash
mkdir -p /opt/portainer
cd /opt/portainer

cat > docker-compose.yml << 'EOF'
services:
  portainer:
    # Pinned. Latest release when written: 2.45.2 (checked 2026-10-19, github.com/portainer/portainer/releases)
    image: portainer/portainer-ce:2.45.2
    container_name: portainer
    restart: always
    ports:
      - "9000:9000"
      - "9443:9443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/data
    networks:
      - portainer-network

networks:
  portainer-network:
    driver: bridge
EOF
```

Start Portainer:

```bash
docker compose up -d
```

Access from laptop:
```
http://192.168.6.101:9000
```

**First-time setup:**
1. Set admin username + password (min 12 chars)
2. Choose **Get Started** (local Docker environment)
3. You'll see all running containers on CT101 ✅

> **Route via Traefik:** Once Traefik is running, add the `portainer` route to `/opt/traefik/config/services.yml` on CT100 (covered in Step 6.10).

---

### Step 6.3: Set Up Vaultwarden (Password Manager)

> 💬 **In plain words:** Set up Vaultwarden, your own password safe, which works with the Bitwarden apps on your phone and laptop.

> **Goal:** Self-hosted password manager. Critical service — MUST be backed up to Backblaze B2.

#### 6.3.1: Create Docker Compose for Vaultwarden

```bash
mkdir -p /opt/vaultwarden
cd /opt/vaultwarden
```

**Step A — Install argon2 and generate the admin token hash:**

> **Why argon2id?** Vaultwarden ≥1.28.0 recommends hashing the admin token with argon2id. If someone reads your `.env` file (e.g. a backup leak), a raw token is immediately usable — an argon2id hash is not. This is the approach documented in the [Vaultwarden Wiki: Enabling admin page](https://github.com/dani-garcia/vaultwarden/wiki/Enabling-admin-page).

```bash
apt install -y argon2
```

Choose a strong but **memorable** admin password — you will type this in the browser when accessing `/admin`. Do not use a random string; you need to remember it.

```bash
# Replace "YourStrongAdminPassword" with your chosen password
echo -n "YourStrongAdminPassword" | argon2 "$(openssl rand -base64 32)" -id -k 65540 -t 3 -p 4 -e
```

You will see output like:
```
$argon2id$v=19$m=65540,t=3,p=4$abc123...=$xyz789...=
```

Copy the entire `$argon2id$...` string — this is the **hash** you store, not the password itself.

**Step B — Create `.env` file for secrets (never committed to Git):**

> **Why `.env`?** Your `docker-compose.yml` is tracked in Git. Secrets inside a committed file are a credential leak — even in a private repo, a misconfigured repo setting or future fork exposes them. The `.env` file stays on disk only, with `chmod 600`. ([OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html))

```bash
cat > .env << 'EOF'
# Vaultwarden secrets — DO NOT commit this file to Git
# Single quotes are required to prevent $ signs in the argon2 hash from being misinterpreted
ADMIN_TOKEN='$argon2id$v=19$m=65540,t=3,p=4$paste_your_full_hash_here'
EOF

chmod 600 .env
```

Replace the placeholder with your actual `$argon2id$...` hash from Step A (keep the surrounding single quotes).

Create `/opt/vaultwarden/.env.example` (safe to commit — documents required variables without real values):

```bash
cat > .env.example << 'EOF'
# Vaultwarden admin panel token (argon2id hash — NOT the plaintext password)
# Generate with:
#   echo -n "YourAdminPassword" | argon2 "$(openssl rand -base64 32)" -id -k 65540 -t 3 -p 4 -e
# Then paste the full $argon2id$... output below (wrap in single quotes).
# Login at: https://vault.yourdomain.com/admin using your plaintext password.
ADMIN_TOKEN='$argon2id$v=19$m=65540,t=3,p=4$replace_this_with_your_hash'
EOF
```

**Step C — Add `.env` to `.gitignore`:**

```bash
echo ".env" >> .gitignore
echo "vw-data/" >> .gitignore
```

> `vw-data/` contains the SQLite database with all your passwords — it must never be committed. Backblaze B2 backup (Step 6.4) is its offsite copy.

**Step D — Create `docker-compose.yml` (no secrets inside):**

```bash
cat > docker-compose.yml << 'EOF'
services:
  vaultwarden:
    # Pinned. Latest release when written: 1.37.4 (checked 2026-10-19, github.com/dani-garcia/vaultwarden/releases)
    image: vaultwarden/server:1.37.4
    container_name: vaultwarden
    restart: always
    ports:
      - "8080:80"
    env_file:
      - .env                        # ← secrets loaded from .env, not hardcoded here
    environment:
      DOMAIN: https://vault.yourdomain.com
      SIGNUPS_ALLOWED: "true"       # ← enabled for first-time account creation only
      INVITATIONS_ORG_ALLOWED: "false"
      SHOW_PASSWORD_HINT: "false"
      LOG_LEVEL: info
      EXTENDED_LOGGING: "true"
    volumes:
      - ./vw-data:/data
    networks:
      - vw-network

networks:
  vw-network:
    driver: bridge
EOF
```

> Replace `yourdomain.com` with your actual domain. `docker-compose.yml` is safe to commit — it contains no secrets.

#### 6.3.2: Start Vaultwarden

```bash
docker compose up -d
```

Wait ~10 seconds for startup.

#### 6.3.3: Verify Vaultwarden Running

```bash
docker ps | grep vaultwarden
```

**Expected:** A line showing `vaultwarden` and status `Up X seconds` ✅

> ⚠️ **Do NOT access Vaultwarden via `http://192.168.6.101:8080` directly.** Vaultwarden requires a secure context (HTTPS) for its Web Crypto API — opening it over plain HTTP will show the error *"You need to enable HTTPS!"* and the UI will not function.
>
> The correct URL is `https://vault.yourdomain.com` — this becomes available after Step 6.10 (Traefik routes). Continue to Step 6.3.4 for now and return to create your account once Traefik is configured.

#### 6.3.4: Create Your Account (First-Time Setup)

> **Do this after Step 6.10 (Traefik routes).** Vaultwarden only works over HTTPS.

**Step 1 — Create account via the web UI:**

1. Open `https://vault.yourdomain.com` in your browser
2. Click **Create account**
3. Fill in your email and a strong master password (min 12 chars; written here as `<your-strong-master-password>` — choose your own and record it off the server, see Step 6.4.5)
4. Click **Create account**

You are now logged in ✅

**Step 2 — Disable public signups:**

Once your account is created, prevent anyone else from registering:

```bash
ssh root@192.168.6.101
cd /opt/vaultwarden
```

Edit `docker-compose.yml` and change `SIGNUPS_ALLOWED` from `"true"` to `"false"`:

```bash
sed -i 's/SIGNUPS_ALLOWED: "true"/SIGNUPS_ALLOWED: "false"/' docker-compose.yml
docker compose up -d
```

Verify it took effect — the **Create account** link should no longer appear at `https://vault.yourdomain.com`.

**Step 3 — Verify admin panel access:**

The admin panel lets you manage users, check server status, and re-enable signups temporarily if you ever need to add another user:

```
https://vault.yourdomain.com/admin
```

Enter the **admin password** you chose in Step 6.3.1 (not the argon2 hash — the original plaintext password you typed). Vaultwarden verifies your input against the stored hash. You should see the Vaultwarden admin dashboard ✅

> The argon2 hash in `.env` is a one-way hash — Vaultwarden re-hashes what you type and compares. You never store or use the raw hash directly.

**Write down / store in a secure note:**
- Vaultwarden URL: `https://vault.yourdomain.com`
- Account email: your-email@gmail.com
- Master password: (your chosen password)
- Admin panel: `https://vault.yourdomain.com/admin` + your admin password (not the hash)

#### 6.3.5: Offline USB Backup (Emergency Recovery)

> **Why:** If Backblaze B2 is unavailable or the backup job fails, you need a physical backup accessible offline.

1. Log into Vaultwarden → click account name → **Account Settings**
2. Go to **Security** → **Export Vault**
3. Choose **Encrypted JSON** format
4. Enter master password → **Confirm Format** → **Export Vault**
5. Save the downloaded `.json` file to a **USB drive** (keep offline — not normally connected)
6. Label the USB drive clearly
7. Repeat monthly or after any major change

> **Store the USB drive securely.** The encrypted JSON is protected by your master password.
>
> **Restoring a SQLite copy:** the Vaultwarden wiki says that when restoring a `.backup` copy you must first delete any existing `db.sqlite3-wal` file, because a stale write-ahead file can corrupt the restored database.

---

### Step 6.4: Set Up Backblaze B2 Backup for Vaultwarden

> 💬 **In plain words:** Send a locked (encrypted) copy of the password safe to a storage company in another place every night, so a fire or theft at home does not lose it.

> **CRITICAL:** Vaultwarden holds all your passwords. If the container dies with no backup, you lose everything.
> **Tool:** restic (NOT rclone — rclone syncs and can overwrite good data with corrupted data; restic creates immutable snapshots)
> **Backend:** Backblaze B2 with Object Lock planned (**untested with restic** — see Step 6.4.2 before relying on it)

#### 6.4.1: Create Backblaze B2 Account

1. Go to **backblaze.com** → **Sign up** → create account
2. Verify email

#### 6.4.2: Create B2 Bucket with Object Lock

1. B2 dashboard → **Buckets** → **Create a Bucket**
2. Bucket name: `homelab-backups`
3. **Files in Bucket:** Private
4. **Object Lock:** Enable → **Governance mode** (per Backblaze's docs, Governance-locked objects can be changed or overridden only by an application key that has the `bypassGovernance` capability; the key in Step 6.4.3 does not have it)
5. Create bucket

> **Why Object Lock is planned:** if an attacker steals the restic application key, B2 should refuse to delete locked objects.
>
> **⚠️ Untested with restic.** restic's documentation does not cover Object Lock, and a maintainer wrote in 2023: "There's unfortunately no support for Object Locks in restic so far" (recheck the current restic). `restic forget --prune` — which the script in Step 6.4.7 runs — deletes data files, so with a lock on it will probably fail on locked data; nobody has tested this combination here. The test is the owner's (decision D-24): do it before you rely on Object Lock.
>
> **Also check (not confirmed against restic's docs):** pruning needs the B2 `deleteFiles` capability, and the application key in Step 6.4.3 lists only `listBuckets`, `listFiles`, `readFiles` and `writeFiles`. With that key `forget --prune` may fail regardless of Object Lock. Decide deliberately: either add `deleteFiles` to the key, or prune with a separate, rarely used key.

#### 6.4.3: Generate B2 Application Key

1. B2 dashboard → **Account** → **Application Keys**
2. Click **Create New Application Key**
3. **Capabilities:** Select `listBuckets`, `listFiles`, `readFiles`, `writeFiles`
4. **Bucket restriction:** Select `homelab-backups`
5. Generate key

**You'll see:**
```
Application Key ID:     [copy this]
Application Key:        [copy this]
```

**Do not keep these two values only in Vaultwarden** — see the circular-dependency note in Step 6.4.5. Write them down for the off-box copy described there.

#### 6.4.4: Install restic in Core Services Container

SSH into container 101:

```bash
apt update && apt install -y restic sqlite3
restic version
sqlite3 --version
```

#### 6.4.5: Configure B2 credentials as environment variables

```bash
cat > /etc/restic-b2.env << 'EOF'
export B2_ACCOUNT_ID=your_application_key_id_here
export B2_ACCOUNT_KEY=your_application_key_here
export RESTIC_PASSWORD=your_strong_restic_repo_password_here
EOF

chmod 600 /etc/restic-b2.env
```

Create `/opt/vaultwarden/restic-b2.env.example` (safe to commit — kept alongside the backup script for reference):

```bash
cat > /opt/vaultwarden/restic-b2.env.example << 'EOF'
# Backblaze B2 credentials for restic backup
# B2_ACCOUNT_ID: Application Key ID from B2 dashboard → Account → Application Keys
# B2_ACCOUNT_KEY: Application Key secret (shown once at creation)
# RESTIC_PASSWORD: Encryption key for the restic repo — keep an OFF-BOX copy (paper +
#                  a password manager that is not self-hosted); see Step 6.4.5
#                  If lost, backups are permanently unreadable
export B2_ACCOUNT_ID=your_application_key_id_here
export B2_ACCOUNT_KEY=your_application_key_here
export RESTIC_PASSWORD=your_strong_restic_repo_password_here
EOF
```

> **RESTIC_PASSWORD** is the encryption key for your backup repository. restic says that "losing your password means that your data is irrecoverably lost" ([restic docs — preparing a new repository](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html)).
>
> **Keep `RESTIC_PASSWORD`, the B2 application key (ID and secret) and the Vaultwarden master password in two places, neither of them on the server:**
> 1. **On paper**, stored away from the server (a safe, or somewhere other than the room the server is in).
> 2. **In a password manager that is not the self-hosted one** (the FUTO guide says the same: "Store it in a password manager (that you don't self-host)").
>
> **Why:** this is a circular dependency. restic backs up the vault; if the only copy of the restic password (or the B2 key) is *inside* that vault, then losing the server loses the vault, the vault holds the key to its own backup, and the backup can no longer be opened.
>
> **Recovery test (do this once, from a different machine):** using only the off-box copy of the B2 key and the restic password, run `restic -r b2:homelab-backups:/vaultwarden snapshots` and then `restic -r b2:homelab-backups:/vaultwarden restore latest --target /tmp/offbox-restore`, and confirm `db.sqlite3` is in the restored folder. If you cannot do this without the server, the off-box copy is incomplete.

#### 6.4.6: Initialise the restic repository

```bash
source /etc/restic-b2.env
restic -r b2:homelab-backups:/vaultwarden init
```

**Expected output:**
```
created restic repository xxxxxxxx at b2:homelab-backups:/vaultwarden
Please note that knowledge of your password is required to access the repository.
Losing your password means that your data is irrecoverably lost!
```

#### 6.4.7: Create backup script

```bash
cat > /opt/vaultwarden/backup-to-b2.sh << 'SCRIPT'
#!/bin/bash
# Vaultwarden restic backup to Backblaze B2
# Tool: restic (immutable snapshots, always encrypted, deduplication)

set -euo pipefail
source /etc/restic-b2.env

REPO="b2:homelab-backups:/vaultwarden"

# 1. Consistent copy of the data directory.
#    A plain copy of a live SQLite file can be inconsistent. The Vaultwarden wiki says to use
#    sqlite3's .backup command, and to keep attachments, sends, rsa_key*, config.json and icon_cache.
VW=/opt/vaultwarden/vw-data
STAGE=/opt/vaultwarden/backup-stage
mkdir -p "$STAGE" && chmod 700 "$STAGE"
rm -rf "${STAGE:?}"/*
sqlite3 "$VW/db.sqlite3" ".backup '$STAGE/db.sqlite3'"
for f in attachments sends config.json icon_cache; do
  [ -e "$VW/$f" ] && cp -a "$VW/$f" "$STAGE/"
done
cp -a "$VW"/rsa_key* "$STAGE/"

# 2. Back up the consistent copy, not the live database
restic -r "$REPO" backup "$STAGE" \
  --tag vaultwarden \
  --exclude '*.tmp'

# 3. Verify snapshot integrity
restic -r "$REPO" check --read-data-subset=5%

# 4. Prune: keep 30 daily, 12 monthly snapshots
restic -r "$REPO" forget \
  --keep-daily 30 \
  --keep-monthly 12 \
  --prune

echo "restic backup completed: $(date)" >> /var/log/vw-backup.log
SCRIPT

chmod +x /opt/vaultwarden/backup-to-b2.sh
```

#### 6.4.8: Schedule daily backup via cron

```bash
crontab -e
```

Add at the end:
```
0 2 * * * /opt/vaultwarden/backup-to-b2.sh >> /var/log/vw-backup.log 2>&1
```

Save: Ctrl+O → Enter → Ctrl+X

#### 6.4.9: Test backup manually and verify

```bash
# Run backup
/opt/vaultwarden/backup-to-b2.sh

# Verify snapshots exist
source /etc/restic-b2.env
restic -r b2:homelab-backups:/vaultwarden snapshots
# Must show at least one snapshot

# Test restore to temp dir (non-destructive verification)
restic -r b2:homelab-backups:/vaultwarden restore latest --target /tmp/vw-restore
ls /tmp/vw-restore/opt/vaultwarden/backup-stage
# Must show db.sqlite3 (and attachments, sends, rsa_key*, config.json when they exist)

rm -rf /tmp/vw-restore
```

✅ restic backup configured. Your passwords are backed up offsite with encrypted, versioned snapshots. Object Lock's protection against a stolen key is **untested with restic** (Step 6.4.2) — do not count on it until the test has been run.

---

### Step 6.5: Set Up Immich (Photo Library)

> 💬 **In plain words:** Set up Immich, your own family photo album, like Google Photos but stored on your server.

> **Goal:** Self-hosted photo management (like Google Photos). Phones upload with the **official Immich mobile app** (owner decision D-09). This differs from FUTO's model (Syncthing plus a read-only external library) — see the README's Deviations table.
> **Version note:** this step follows the **official Immich v3.3.3 `docker-compose.yml` and `example.env`** (released 2026-10-14, read 2026-10-19). Immich's own file warns to use the compose file of the release you install, because the one on `main` may not be compatible — so download it from the release, do not copy it from elsewhere. Source: [Immich — Docker Compose install](https://docs.immich.app/install/docker-compose).
> **Storage:** where the photo library lives depends on whether you have hard drives — pick a path in [6.5.0](#650-choose-your-storage-path-hdd-or-no-hdd) before you start. The **database always stays on local disk** (the NVMe): Immich's `example.env` says "Network shares are not supported for the database".

#### 6.5.0: Choose Your Storage Path (HDD or No HDD)

Immich keeps two kinds of data, and they have different needs ([Immich — Requirements](https://docs.immich.app/install/requirements)):

| Data | Path in CT101 | Size | Where it should live |
|---|---|---|---|
| Postgres database | `/opt/immich/postgres` (`DB_DATA_LOCATION`) | "typically between 1-3 GB" | Local SSD — "should ideally use local SSD storage", and "never a network share of any kind" |
| Photo library (originals, thumbnails, encoded video) | `/opt/immich/library` (`UPLOAD_LOCATION`) | Your photos plus "10-20% on average" for thumbnails and transcoded video | No SSD requirement on that page — the HDD pool is fine |

So the only question is where the **library** goes:

| | **Path A — hard drives installed** | **Path B — no hard drives (yet)** |
|---|---|---|
| Library on | ZFS pool, dataset `tank/immich` (2-way mirror) | CT101's own disk on the NVMe |
| Room for photos | About 3.6 TiB before ZFS overhead ([design doc — Capacity](homelab-setup-guide.md#capacity)) | About 100 GB ([design doc — Storage Layout on NVMe](homelab-setup-guide.md#storage-layout-on-nvme-500gb)) |
| CT101 disk (Phase 5 Step 5.5.1) | `50` GB | `130` GB |
| Later move | None | Yes — design doc §14.10, once drives are added |
| When to import your full library | Right away | Not until Path A is done |

**Path A — do this before 6.5.1:**

1. Finish the storage runbook on the Proxmox host first: [design doc §14.1–§14.4](homelab-setup-guide.md#14-hdd-migration-plan) (pre-flight, burn-in, pool, datasets). §14.2 and §14.3 erase the drives — they come only after you agree to the burn-in plan.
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
4. Continue with 6.5.1 **unchanged**: `UPLOAD_LOCATION=/opt/immich/library` now points at the pool, and the backup script in Step 6.12.1 reads the same paths.

> **Backups on Path A:** bind-mount contents are **not included in `vzdump` backups** (Proxmox Linux Container wiki, as recorded in design doc §14.5). The library is still covered by the restic job in [Step 6.12.1](#6121-automated-backups-to-backblaze-b2-restic), which reads `/opt/immich/library` directly — check its first snapshot.

**Path B:** skip to 6.5.1. Read the warning in 6.5.6, and follow design doc §14.10 when you add drives.

#### 6.5.1: Download the official compose file and create `.env`

```bash
mkdir -p /opt/immich
cd /opt/immich
wget -O docker-compose.yml https://github.com/immich-app/immich/releases/download/v3.3.3/docker-compose.yml
wget -O .env.example https://github.com/immich-app/immich/releases/download/v3.3.3/example.env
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
IMMICH_VERSION=v3.3.3
DB_PASSWORD=<paste the generated password here>
DB_USERNAME=postgres
DB_DATABASE_NAME=immich
```

> `IMMICH_VERSION` pins the exact release (`v3.3.3`, checked 2026-10-19). Immich's `example.env` ships `IMMICH_VERSION=v3`, which follows the whole major version; this guide pins the exact version so nothing changes until you decide — see [Step 6.13](#step-613-updating-the-services). The other variables are the ones from `example.env` that the guide changes; `.env.example` keeps the upstream defaults.

**Reference copy of the official v3.3.3 compose file** (four services: `immich-server`, `immich-machine-learning`, `redis`, `database`; the web port is `2283:2283`). If the file you downloaded differs, trust the downloaded one:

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
    image: valkey/valkey:9@sha256:c123e3715db63d06d4ad6964884037aa0d5d4d703939b9929954112889708e1d
    healthcheck:
      test: redis-cli ping | grep -q PONG || exit 1
    restart: always

  database:
    container_name: immich_postgres
    image: ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0@sha256:bcf63357191b76a916ae5eb93464d65c07511da41e3bf7a8416db519b40b1c23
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

> One deliberate edit to the reference copy: the `redis` image line shows `valkey/valkey:9@sha256:…` without the Docker Hub registry prefix that the official file spells out (Docker Hub is the default registry; the digest is unchanged). Immich's `redis` service runs Valkey.

> **RAM:** this compose adds a machine-learning container to the earlier design; CT101 has an 8 GB budget (4 GB until the host's RAM upgrade — Phase 5 Step 5.5.1) shared with every other service. Immich's requirements page states "Minimum 6GB, recommended 8GB" ([Immich — Requirements](https://docs.immich.app/install/requirements)) — watch `docker stats` after the first photo uploads. Hardware acceleration is **not configured** in this guide (the `extends:` lines in the compose stay commented out).

#### 6.5.2: Start Immich

```bash
cd /opt/immich
docker compose up -d
```

Wait about a minute for all four containers to start.

#### 6.5.3: Verify Immich Running

```bash
docker ps | grep immich
```

**Should show 4 containers:** `immich_server`, `immich_machine_learning`, `immich_redis`, `immich_postgres` (the compose enables health checks, so `healthy` appears once they are ready).

#### 6.5.4: Access Immich Web UI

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

#### 6.5.5: Upload from your phone (Immich app)

1. Install the **Immich** app on your phone and enter the server URL: `https://immich.yourdomain.com` (available after Step 6.10; remotely, connect Tailscale first).
2. Log in with the account from 6.5.4 and turn on the app's automatic backup for the albums you choose.
3. Photos are therefore stored by Immich under `UPLOAD_LOCATION`. **Back up the database and `library/` together** — see [Step 6.12.1](#6121-automated-backups-to-backblaze-b2-restic).

#### 6.5.6: ⚠️ Storage Limitation Warning (Path B only — until the ZFS pool exists)

Skip this on Path A (6.5.0): the library is already on the pool.

| Upload rate | Duration on 100 GB |
|---|---|
| 1 GB/month | ~8 years |
| 5 GB/month | ~20 months |
| 10 GB/month | ~10 months |

**Action:** do not import your full photo library until the pool exists and `UPLOAD_LOCATION` has moved to it.

---

### Step 6.6: Set Up Stirling-PDF

> 💬 **In plain words:** Set up Stirling-PDF, a toolbox for merging, splitting and editing PDF files without uploading them to a website.

> **Goal:** PDF manipulation tool (merge, split, rotate, extract, etc.).
> **Lightweight:** ~200 MB Docker image, minimal resource usage.

#### 6.6.1: Create Docker Compose for Stirling-PDF

```bash
mkdir -p /opt/stirling-pdf
cd /opt/stirling-pdf
```

Create `docker-compose.yml`:

```bash
cat > docker-compose.yml << 'EOF'
services:
  stirling-pdf:
    # Pinned. Latest release when written: v3.2.0 (checked 2026-10-19, github.com/Stirling-Tools/Stirling-PDF/releases).
    # The current docs use the image name stirlingtools/stirling-pdf (older guides show frooodle/s-pdf).
    image: stirlingtools/stirling-pdf:3.2.0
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

#### 6.6.2: Start Stirling-PDF

```bash
docker compose up -d
```

#### 6.6.3: Access Stirling-PDF Web UI

From laptop:
```
http://192.168.6.101:8081
```

You see the Stirling-PDF dashboard with tools: Merge PDFs, Split PDF, Rotate pages, Extract images, etc. ✅

---

### Step 6.7: Set Up Uptime Kuma (Monitoring)

> 💬 **In plain words:** Set up Uptime Kuma, a watchman that keeps checking every service and warns you if one stops, or if the disk is getting full.

> **Goal:** Monitor service uptime + get alerts when anything goes down.
> **Critical for NVMe-only:** Alert when disk reaches 70% capacity.

#### 6.7.1: Create Docker Compose for Uptime Kuma

```bash
mkdir -p /opt/uptime-kuma
cd /opt/uptime-kuma
```

Create `docker-compose.yml`:

```bash
cat > docker-compose.yml << 'EOF'
services:
  uptime-kuma:
    # Pinned. Latest release when written: 2.5.6 (checked 2026-10-19, github.com/louislam/uptime-kuma/releases)
    image: louislam/uptime-kuma:2.5.6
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

#### 6.7.2: Start Uptime Kuma

```bash
docker compose up -d
```

#### 6.7.3: Access Uptime Kuma Web UI

From laptop:
```
http://192.168.6.101:3001
```

**First time:**
1. Create admin account with email + password
2. Click **Create account**

#### 6.7.4: Add Monitors

In Uptime Kuma dashboard → **Add New Monitor**.

For each row below: click **Add New Monitor** → set **Monitor Type** to `HTTP(s)` → fill in **Friendly Name** and **URL** → set **Heartbeat Interval** to `60` seconds → click **Save**.

| Friendly Name | Monitor Type | URL |
|---|---|---|
| Vaultwarden | HTTP(s) | `http://192.168.6.101:8080/alive` |
| Immich | HTTP(s) | `http://192.168.6.101:2283/api/server/ping` |
| Stirling-PDF | HTTP(s) | `http://192.168.6.101:8081/health` |
| Syncthing | HTTP(s) | `http://192.168.6.101:8384` |
| Memos | HTTP(s) | `http://192.168.6.101:5230` |
| Traefik | HTTP(s) | `https://traefik.yourdomain.com` |
| Proxmox | HTTP(s) | `https://homelab.yourdomain.com:8006` |

**After adding all monitors, they should all show "UP" ✅**

> **Note:** Syncthing and Memos monitors will show "DOWN" until those services are deployed in Steps 6.8 and 6.9. That is expected — add them now and they will turn green after those steps.

#### 6.7.5: Set Up Disk Usage Alert (NVMe-only)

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

---

### Step 6.8: Set Up Syncthing (File Sync)

> 💬 **In plain words:** Set up Syncthing, which keeps a folder on your phone and a folder on the server identical.

> **Goal:** Sync files from your phone and other devices to the server automatically. Replaces Google Drive/iCloud for documents and photos. Uses P2P encrypted sync — no account required, works on your LAN without internet.
> **RAM usage:** ~50 MB idle.
> **Ports:** `8384` (web admin UI), `22000` (sync protocol), `21027` (device discovery).

#### 6.8.1: Create Docker Compose for Syncthing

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
    # Pinned. Upstream Syncthing v2.1.6; linuxserver build v2.1.6-ls232 (checked 2026-10-19, github.com/linuxserver/docker-syncthing/releases)
    image: lscr.io/linuxserver/syncthing:v2.1.6-ls232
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

#### 6.8.2: Start Syncthing

```bash
docker compose up -d
```

Wait ~10 seconds for startup.

#### 6.8.3: Verify Syncthing Is Running

```bash
docker ps | grep syncthing
```

**Expected output:** A line showing `syncthing` and status `Up X seconds` ✅

#### 6.8.4: Access Syncthing Web UI

From your laptop browser:
```
http://192.168.6.101:8384
```

You will see the Syncthing dashboard. The first time you open it, it may prompt you to set a GUI password:

1. Click **Actions** (top-right) → **Settings**
2. Click the **GUI** tab
3. Set **GUI Authentication User** and **GUI Authentication Password**
4. Click **Save**

#### 6.8.5: Connect Your Android Phone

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

#### 6.8.6: Create a Shared Folder (e.g. Documents, or a Phone Camera Copy)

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

> **Sync is not backup.** A file deleted on the phone is deleted on the server too, even with Send Only. [Phase 7 Step 7.6](phase-7-storage-device-backup.md#step-76-sync-and-back-up-with-syncthing-android-linux-mac-windows) turns on file versioning on the server and adds ZFS snapshots, which is what makes this a backup.

#### 6.8.7: Harden Syncthing: no global discovery, fixed server address

FUTO's guide (Syncthing chapter, "Don't trust local or global discovery") explains why; the option names are from [Syncthing's configuration docs](https://docs.syncthing.net/users/config.html).

1. **Turn off global discovery.** Web UI → **Actions** → **Settings** → **Connections** → uncheck **Global Discovery** (the option `globalAnnounceEnabled`: "announce this device to the global announce (discovery) server, and also use it to look up other devices"). FUTO: unchecking it removes the information shared with external servers (your IP address, that you use Syncthing, when you are online) and an unnecessary point of failure. FUTO keeps **Local Discovery** checked.
2. **Use a fixed address, not `dynamic`, for the server on your phone.** In the Android app, edit the server device → **Addresses** → replace `dynamic` with `tcp://192.168.6.101:22000`. In Syncthing's docs `dynamic` means "to use local and global discovery to find the device"; a fixed address is written as `tcp://host:port`. FUTO's rule: do not leave Addresses on dynamic — enter the server's IP, and test it three separate times under three conditions (on the home network, on mobile data with Tailscale connected, and after reconnecting). Over Tailscale the LAN address works because OPNsense advertises the subnet.
3. **Camera folder: Send Only** — see Step 6.8.6.
4. Not changed here: NAT traversal and relays (`natEnabled`, `relaysEnabled`) — FUTO does not cover them and what disabling them does to Android connectivity is **not confirmed**.

#### 6.8.8: Add OPNsense DNS Override for Syncthing

1. Open OPNsense web UI (`https://router.yourdomain.com`) → **Services** → **Unbound DNS** → **Overrides**
2. Add a host override:
   - **Host:** `syncthing`
   - **Domain:** `yourdomain.com`
   - **Type:** `A`
   - **IP:** `192.168.6.100` ← Traefik (CT100), not CT101
   - **Description:** `Syncthing via Traefik`
3. Click **Save** → **Apply**

The Traefik HTTPS route (`https://syncthing.yourdomain.com`) is configured in Step 6.10.

> ⚠️ **Security note:** Keep the Syncthing admin UI accessible on LAN only. Do not expose port 8384 to the internet. Traefik will serve it internally via HTTPS.

---

### Step 6.9: Set Up Memos (Quick Notes)

> 💬 **In plain words:** Set up Memos, a simple notes board for quick thoughts and lists.

> **Goal:** Self-hosted quick note app — replaces Google Keep. Runs as a single lightweight container. Accessible from any browser on your LAN.
> **RAM usage:** ~50 MB.
> **Port 5230:** Web UI and REST API.

#### 6.9.1: Create Docker Compose for Memos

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
    # Pinned (the old 'stable' tag moves). Latest release when written: v0.31.0, image tag 0.31.0 (checked 2026-10-19, github.com/usememos/memos/releases)
    image: neosmemo/memos:0.31.0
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

#### 6.9.2: Start Memos

```bash
docker compose up -d
```

Wait ~10 seconds for startup.

#### 6.9.3: Verify Memos Is Running

```bash
docker ps | grep memos
```

**Expected output:** A line showing `memos` and status `Up X seconds` ✅

#### 6.9.4: Access Memos Web UI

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

#### 6.9.5: Add OPNsense DNS Override for Memos

1. Open OPNsense web UI (`https://router.yourdomain.com`) → **Services** → **Unbound DNS** → **Overrides**
2. Add a host override:
   - **Host:** `memos`
   - **Domain:** `yourdomain.com`
   - **Type:** `A`
   - **IP:** `192.168.6.100` ← Traefik (CT100), not CT101
   - **Description:** `Memos via Traefik`
3. Click **Save** → **Apply**

The Traefik HTTPS route (`https://memos.yourdomain.com`) is configured in Step 6.10.

---

## DNS & Reverse Proxy Configuration

### Step 6.10: Configure Traefik Routes

> 💬 **In plain words:** Tell the receptionist (Traefik) where each new app lives, so it can be opened by name.

> **Goal:** Define HTTPS routes for all CT101 services in Traefik's file provider config on CT100.
> **Why file provider, not labels:** Traefik runs on CT100 and reads only its own Docker daemon. Labels on CT101 containers are on a completely separate Docker daemon — invisible to Traefik. The file provider (a YAML config file on disk) is the correct approach for cross-host routing.

#### 6.10.1: SSH into CT100 and populate services.yml

```bash
ssh root@192.168.6.100
```

Replace the placeholder `services.yml` created in Phase 5 with the full config for all CT101 services:

```bash
cat > /opt/traefik/config/services.yml << 'EOF'
# Traefik file provider — cross-host routes for CT101 services
# Traefik watches this file (watch=true) and hot-reloads on every save.
# Replace yourdomain.com with your actual domain throughout this file.
http:
  routers:
    vault:
      rule: "Host(`vault.yourdomain.com`)"
      entryPoints: [websecure]
      tls:
        certResolver: cloudflare
      service: vault-svc

    portainer:
      rule: "Host(`portainer.yourdomain.com`)"
      entryPoints: [websecure]
      tls:
        certResolver: cloudflare
      service: portainer-svc

    immich:
      rule: "Host(`immich.yourdomain.com`)"
      entryPoints: [websecure]
      tls:
        certResolver: cloudflare
      service: immich-svc

    pdf:
      rule: "Host(`pdf.yourdomain.com`)"
      entryPoints: [websecure]
      tls:
        certResolver: cloudflare
      service: pdf-svc

    status:
      rule: "Host(`status.yourdomain.com`)"
      entryPoints: [websecure]
      tls:
        certResolver: cloudflare
      service: status-svc

    syncthing:
      rule: "Host(`syncthing.yourdomain.com`)"
      entryPoints: [websecure]
      tls:
        certResolver: cloudflare
      service: syncthing-svc

    memos:
      rule: "Host(`memos.yourdomain.com`)"
      entryPoints: [websecure]
      tls:
        certResolver: cloudflare
      service: memos-svc

  services:
    vault-svc:
      loadBalancer:
        servers:
          - url: "http://192.168.6.101:8080"

    portainer-svc:
      loadBalancer:
        servers:
          - url: "http://192.168.6.101:9000"

    immich-svc:
      loadBalancer:
        servers:
          - url: "http://192.168.6.101:2283"

    pdf-svc:
      loadBalancer:
        servers:
          - url: "http://192.168.6.101:8081"

    status-svc:
      loadBalancer:
        servers:
          - url: "http://192.168.6.101:3001"

    syncthing-svc:
      loadBalancer:
        servers:
          - url: "http://192.168.6.101:8384"

    memos-svc:
      loadBalancer:
        servers:
          - url: "http://192.168.6.101:5230"
EOF
```

> **Replace** `yourdomain.com` with your actual domain throughout the file above.

Routes go live within seconds — no Traefik restart needed (Traefik watches the file and hot-reloads automatically).

#### 6.10.2: Verify routes are active

Check that Traefik picked up the new config without errors:

```bash
docker logs traefik 2>&1 | tail -20
# Look for: "Configuration loaded" or "Adding route"
# No errors = file was parsed correctly
```

#### 6.10.3: Verify all routers appear in Traefik dashboard

From your laptop browser:
```
https://traefik.yourdomain.com
```

**Expected:** Traefik dashboard → **HTTP** → **Routers** → shows `vault`, `portainer`, `immich`, `pdf`, `status`, `syncthing`, `memos` → all green

If a router is missing or red: check `services.yml` YAML indentation. YAML requires exactly 2 spaces per indentation level — no tabs. Fix and re-save; Traefik will reload within seconds.

#### 6.10.4: How to add a future service

For any new service deployed to CT101, append to `services.yml` on CT100:

```yaml
# Under http.routers: (same indentation as existing routers)
    new-service:
      rule: "Host(`new-service.yourdomain.com`)"
      entryPoints: [websecure]
      tls:
        certResolver: cloudflare
      service: new-service-svc

# Under http.services: (same indentation as existing services)
    new-service-svc:
      loadBalancer:
        servers:
          - url: "http://192.168.6.101:PORT"
```

Also add an OPNsense host override: **Services** → **Unbound DNS** → **Overrides** → `new-service` → `yourdomain.com` → `A` → `192.168.6.100`.

The CT101 `docker-compose.yml` for the new service needs **no Traefik labels and no proxy network** — the service just needs to listen on `192.168.6.101:PORT`.

---

### Step 6.11: Test DNS & Access Services

> 💬 **In plain words:** Open every app by its name in a browser and check that it loads with a padlock.

#### 6.11.1: Add Missing OPNsense DNS Overrides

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
| `traefik` | `yourdomain.com` | `192.168.6.100` | ← already added in Phase 5 |

Add any that are missing, then click **Apply Changes**.

#### 6.11.2: Verify DNS Resolution

From your laptop terminal:

```bash
nslookup vault.yourdomain.com
# Expected: Address 192.168.6.100 (OPNsense split-DNS intercepted it — correct)

nslookup memos.yourdomain.com
# Expected: Address 192.168.6.100

nslookup syncthing.yourdomain.com
# Expected: Address 192.168.6.100
```

If any return a different IP or fail to resolve: the OPNsense host override for that service is missing or has a typo. Re-check Step 6.11.1.

#### 6.11.3: Access All Services via HTTPS URLs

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
| `https://traefik.yourdomain.com` | Traefik dashboard |

All should load with a valid HTTPS certificate (padlock icon in browser — issued by Let's Encrypt via Cloudflare DNS challenge) ✅

If you see a certificate warning: the cert may still be generating (wait 2 minutes and retry). If it persists, check Traefik logs for ACME errors.

---

### Step 6.12: Backup Strategy

> 💬 **In plain words:** Write down what gets backed up, where, and how often. Backups that are never tested are only hopes.

> **Summary:** What gets backed up, where, and how often. Three layers: consistent application backups to B2 (offsite), a scheduled Proxmox job for the containers (on the ZFS pool), and manual exports.
>
> **Sources:** [Proxmox VE — Backup and Restore](https://pve.proxmox.com/pve-docs/chapter-vzdump.html), [Vaultwarden wiki — Backing up your vault](https://github.com/dani-garcia/vaultwarden/wiki/Backing-up-your-vault), [Immich — Backup and restore](https://docs.immich.app/administration/backup-and-restore/), [Memos — Backup & restore](https://usememos.com/docs/operations/backup-restore) (found through a search result, page not opened), [Syncthing FAQ](https://docs.syncthing.net/users/faq.html).

#### 6.12.1: Automated backups to Backblaze B2 (restic)

| Service | What is backed up | Frequency | Method |
|---|---|---|---|
| Vaultwarden | a `sqlite3 .backup` copy of the database plus attachments, sends, `rsa_key*`, `config.json`, `icon_cache` | Daily at 2 AM | Step 6.4 script → restic → B2 |
| Immich | a database dump **and** `library/`, `upload/`, `profile/` | Weekly (Sunday 3 AM) | script below → restic → B2 |
| Memos | a `sqlite3 .backup` copy of `memos_prod.db` plus the `assets/` folder | Daily (see below) | restic → B2 |
| Syncthing | its config folder, with the container stopped (see below) | Weekly | restic → B2 |
| Syncthing data and device backups (Time Machine, File History) | `tank/syncthing` and `tank/clients/*`, from a ZFS snapshot | Daily | host-side restic → B2 ([Phase 7 Step 7.9](phase-7-storage-device-backup.md#step-79-offsite-copy-to-backblaze-b2)) |

**restic snapshot retention policy:** 30 daily + 12 monthly snapshots. restic deduplicates across snapshots — only changed chunks are uploaded each run.

**Immich — database dump plus files.** Immich's backup page says the database holds the file paths and metadata and must be backed up together with the files: "Database backups do **not** contain photos or videos — only metadata." Regenerable folders (`thumbs/`, `encoded-video/`) can be skipped; you would re-run the thumbnail and transcoding jobs after a restore. Replace `<DB_DATABASE_NAME>` and `<DB_USERNAME>` with the values in `/opt/immich/.env`:

```bash
cat > /opt/immich/backup-to-b2.sh << 'SCRIPT'
#!/bin/bash
set -euo pipefail
source /etc/restic-b2.env
REPO="b2:homelab-backups:/immich"
DUMP_DIR=/opt/immich/db-dump
mkdir -p "$DUMP_DIR" && chmod 700 "$DUMP_DIR"

# 1. Consistent database dump, taken from the database container (command from the Immich docs)
docker exec -t immich_postgres pg_dump --clean --if-exists \
  --dbname=<DB_DATABASE_NAME> --username=<DB_USERNAME> | gzip > "$DUMP_DIR/dump.sql.gz"

# 2. Back up the dump together with the original files
restic -r "$REPO" backup "$DUMP_DIR" /opt/immich/library/library /opt/immich/library/upload /opt/immich/library/profile --tag immich

restic -r "$REPO" forget --keep-daily 30 --keep-monthly 12 --prune
SCRIPT
chmod +x /opt/immich/backup-to-b2.sh
source /etc/restic-b2.env && restic -r b2:homelab-backups:/immich init     # one time
crontab -e    # then add:  0 3 * * 0 /opt/immich/backup-to-b2.sh >> /var/log/immich-backup.log 2>&1
```

> The paths above assume the library lives at `/opt/immich/library` (the compose in Step 6.5 sets `UPLOAD_LOCATION`); adjust them if yours differs, and keep the container name `immich_postgres` unless your compose names it otherwise.

**Memos.** Memos keeps a SQLite database (`memos_prod.db`) and an `assets/` folder in its data directory (`/opt/memos/data` here). Memos' own documentation lists an offline method (stop, copy, start) and an online one using `sqlite3 ... ".backup ..."`; this guide uses the online one:

```bash
sqlite3 /opt/memos/data/memos_prod.db ".backup '/opt/memos/backup-stage/memos_prod.db'"
restic -r b2:homelab-backups:/memos backup /opt/memos/backup-stage /opt/memos/data/assets --tag memos
```

(Create the `/opt/memos/backup-stage` folder and the `memos` repository the same way as for Immich.)

**Syncthing.** The Syncthing FAQ says Syncthing is "not a great backup application because all changes to your files (modifications, deletions, etc.) will be propagated to all your devices" — synced folders are replicas, not backups. No export command is documented for its configuration. **Not confirmed:** the file names inside the config folder. Safe approach: stop the container (`docker compose stop syncthing` in `/opt/syncthing`), back up `/opt/syncthing/config` with restic, start it again.

#### 6.12.2: Scheduled Proxmox backup job (containers)

> **Prerequisite:** the ZFS pool exists and the `tank-backups` storage is added ([design doc §14.3](homelab-setup-guide.md#14-hdd-migration-plan)). Until then the only copy of the containers is the manual dump on the NVMe from Phase 4 Step 4.10.6 — which is on the same disk as the guests and is **not** a real backup.

**Settings (FUTO's schedule and retention: weekly, Sunday 1 AM, kept 56 days):**

| Setting | Value |
|---|---|
| Storage | `tank-backups` — the ZFS pool, **not** the NVMe the guests live on |
| Schedule | Sunday 01:00 (the schedule field uses systemd-calendar-like syntax; the GUI has examples) |
| Selection | CT100 and CT101 |
| Mode | Snapshot (no downtime). The Proxmox docs list snapshot, suspend and stop; snapshot "uses the snapshotting facilities of the underlying storage" and is crash-consistent, which is why the databases are backed up separately in 6.12.1. FUTO shuts its VMs down for consistency; stop mode would do the same here at the cost of downtime. |
| Compression | zstd |
| Retention | `prune-backups keep-weekly=8` — eight weekly backups, which is the 56 days FUTO keeps |

In the web UI: **Datacenter → Backup → Add**. The job is stored in `/etc/pve/jobs.cfg`. From the shell the same job is `pvesh create /cluster/backup` with the options above (`--schedule`, `--storage`, `--mode`, `--compress`, `--prune-backups` are in the Proxmox option list; `--vmid` and `--enabled` are **not confirmed** — if the command rejects an option, create the job in the GUI):

```bash
pvesh create /cluster/backup --schedule "sun 01:00" --storage tank-backups \
  --vmid 100,101 --mode snapshot --compress zstd --prune-backups keep-weekly=8 --enabled 1
```

Check afterwards: **Datacenter → Backup** shows the job, and after the first Sunday `ls /tank/backups/dump` shows the dumps (and `pvesm list tank-backups`).

**Failure mail (optional):** the job options include `mailto` and `mailnotification` (`always` or `failure`). A mail relay is not configured in this guide yet (audit D-26), so mail will not leave the host until one is.

**Host configuration** is not inside container dumps. Save it to the pool weekly, using the same 56-day rule (`/etc/pve` is a special filesystem; that `tar` reads it correctly is **not confirmed** — test the archive):

```bash
crontab -e     # on the Proxmox host; % must be escaped in cron
0 2 * * 0 tar czf /tank/backups/host-config-$(date +\%F).tar.gz /etc/pve /etc/network/interfaces /etc/hosts && find /tank/backups -maxdepth 1 -name 'host-config-*.tar.gz' -mtime +56 -delete
```

> **Bind-mounted data is not in the dumps.** The Proxmox Linux Container wiki says bind-mount contents are not backed up by `vzdump`. If a dataset such as `tank/vaultwarden` is bind-mounted into CT101, it is protected only by the restic job in 6.12.1 (and ZFS snapshots, once set up).

#### 6.12.3: Manual backups

| Service | Method | Frequency |
|---|---|---|
| Vaultwarden vault | Export encrypted JSON → USB | Monthly |
| Any container, before a risky change | `vzdump 101 --compress zstd --storage tank-backups` | Before major changes |

---

### Step 6.13: Updating the Services

> 💬 **In plain words:** Learn how to update each app safely. Every app has an exact version number, so nothing changes until you decide.

Every image in this phase is pinned to an exact tag, so nothing changes until you change it. The tags below were the latest releases on 2026-10-19:

| Service | Tag in this guide | Look up the newest release |
|---|---|---|
| Portainer | `portainer/portainer-ce:2.45.2` | github.com/portainer/portainer/releases |
| Vaultwarden | `vaultwarden/server:1.37.4` | github.com/dani-garcia/vaultwarden/releases |
| Immich | `IMMICH_VERSION=v3.3.3` in `/opt/immich/.env` | github.com/immich-app/immich/releases |
| Stirling-PDF | `stirlingtools/stirling-pdf:3.2.0` | github.com/Stirling-Tools/Stirling-PDF/releases |
| Uptime Kuma | `louislam/uptime-kuma:2.5.6` | github.com/louislam/uptime-kuma/releases |
| Syncthing | `lscr.io/linuxserver/syncthing:v2.1.6-ls232` | github.com/linuxserver/docker-syncthing/releases |
| Memos | `neosmemo/memos:0.31.0` | github.com/usememos/memos/releases |
| Traefik (CT100) | `traefik:v3.7.15` | github.com/traefik/traefik/releases |

**To update one service:**
1. **Read the release notes** for every version between yours and the new one and account for breaking changes (Immich's upgrade page: "you should read the release notes and account for any breaking changes").
2. **Back up first** ([Step 6.12](#step-612-backup-strategy); for Immich, the database dump).
3. **Change the tag** (the `image:` line, or `IMMICH_VERSION` in `.env`).
4. **Apply it:** `docker compose pull && docker compose up -d` — the commands Immich's [upgrade page](https://docs.immich.app/install/upgrading) gives.
5. **Check** the service and its logs.

> ⚠️ **Immich does not support downgrades:** "Downgrading to an earlier version, even within the same minor version, is not supported." If an update goes wrong, restore from the backup you took in step 2 instead of pinning an older tag.

---

## Testing & Verification Checklist

```
Phase 6 — Core Services
[ ] Docker installed in CT101: docker --version

--- Portainer ---
[ ] Portainer running: http://192.168.6.101:9000
[ ] Portainer admin account created

--- Vaultwarden ---
[ ] Vaultwarden container running: docker ps | grep vaultwarden
[ ] Vaultwarden accessible via HTTPS: https://vault.yourdomain.com (requires Step 6.10 first)
[ ] Vaultwarden admin account created
[ ] Vaultwarden USB backup done (encrypted JSON exported to USB drive)

--- Backblaze B2 Backup ---
[ ] restic installed in CT101: restic version
[ ] B2 bucket created with Object Lock (Governance mode)
[ ] /etc/restic-b2.env created with chmod 600
[ ] restic repo initialised: restic -r b2:homelab-backups:/vaultwarden snapshots
[ ] Backup tested manually: /opt/vaultwarden/backup-to-b2.sh runs without error
[ ] Restore tested: /tmp/vw-restore/opt/vaultwarden/backup-stage/db.sqlite3 exists
[ ] Off-box copy of RESTIC_PASSWORD, the B2 key and the master password exists (paper + non-self-hosted manager) and a restore worked using only that copy
[ ] Cron job set for daily backup at 2 AM: crontab -l shows the entry
[ ] Immich: /opt/immich/backup-to-b2.sh runs and `restic -r b2:homelab-backups:/immich snapshots` shows a snapshot (after the pool exists, if you wait for it)
[ ] Scheduled Proxmox backup job exists (Datacenter → Backup), target tank-backups, keep-weekly=8 (after the pool exists)

--- Immich ---
[ ] Immich running: http://192.168.6.101:2283 (4 containers: server, machine-learning, redis, database)
[ ] Immich admin account created
[ ] Storage warning understood: new photos only until HDD arrives

--- Stirling-PDF ---
[ ] Stirling-PDF running: http://192.168.6.101:8081

--- Uptime Kuma ---
[ ] Uptime Kuma running: http://192.168.6.101:3001
[ ] Admin account created
[ ] All 7 monitors added (Vaultwarden, Immich, Stirling-PDF, Syncthing, Memos, Traefik, Proxmox)
[ ] All monitors showing UP (Syncthing and Memos may show DOWN until Steps 6.8/6.9 complete)

--- Syncthing ---
[ ] Syncthing running: http://192.168.6.101:8384
[ ] GUI password set
[ ] Phone paired as remote device
[ ] At least one shared folder configured and syncing
[ ] OPNsense DNS override added: syncthing.yourdomain.com → 192.168.6.100

--- Memos ---
[ ] Memos running: http://192.168.6.101:5230
[ ] Admin account created
[ ] OPNsense DNS override added: memos.yourdomain.com → 192.168.6.100

--- Traefik Routes ---
[ ] /opt/traefik/config/services.yml on CT100 populated with all 7 routes (vault, portainer, immich, pdf, status, syncthing, memos)
[ ] Traefik dashboard shows all 7 routers green: https://traefik.yourdomain.com

--- DNS & HTTPS ---
[ ] nslookup vault.yourdomain.com returns 192.168.6.100
[ ] nslookup memos.yourdomain.com returns 192.168.6.100
[ ] nslookup syncthing.yourdomain.com returns 192.168.6.100
[ ] https://vault.yourdomain.com → Vaultwarden ✅ (valid HTTPS cert)
[ ] https://immich.yourdomain.com → Immich ✅
[ ] https://pdf.yourdomain.com → Stirling-PDF ✅
[ ] https://status.yourdomain.com → Uptime Kuma ✅
[ ] https://portainer.yourdomain.com → Portainer ✅
[ ] https://syncthing.yourdomain.com → Syncthing ✅
[ ] https://memos.yourdomain.com → Memos ✅
```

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

---

### Problem: Traefik shows 502 Bad Gateway for a service URL

**Cause:** Service not running on CT101, wrong port in `services.yml`, or `services.yml` YAML syntax error

**Solutions:**
```bash
# 1. Verify the service is running on CT101
ssh root@192.168.6.101
docker ps | grep SERVICE_NAME

# 2. Test direct access (bypassing Traefik entirely)
curl http://192.168.6.101:PORT
# If this fails: the service itself is down, not a Traefik issue

# 3. Check services.yml on CT100 has the correct port
ssh root@192.168.6.100
cat /opt/traefik/config/services.yml | grep -A3 SERVICE_NAME

# 4. Check Traefik picked up the config (no YAML parse errors)
docker logs traefik 2>&1 | tail -30 | grep -i "error\|warn"

# 5. Validate YAML syntax
python3 -c "import yaml; yaml.safe_load(open('/opt/traefik/config/services.yml'))"
# No output = valid YAML
```

---

### Problem: Immich ML containers high memory usage

**Cause:** Machine learning models loading into RAM

**Solutions:**
1. Immich Admin → **Administration** → **Machine Learning** → disable if not needed for now
2. Alternatively: raise CT101's RAM — 8 GB is the planned size once the host has 32 GB (Phase 5 Step 5.5.1); do not go below 4 GB

---

### Problem: restic backup fails

**Cause:** Wrong credentials, B2 connectivity issue, or repo not initialised

**Solutions:**
```bash
source /etc/restic-b2.env

# Test B2 connectivity
restic -r b2:homelab-backups:/vaultwarden snapshots
# If this errors with "wrong password": RESTIC_PASSWORD in .env is wrong
# If this errors with "unauthorized": B2_ACCOUNT_ID or B2_ACCOUNT_KEY is wrong

# Re-check credentials in B2 dashboard:
# Account → Application Keys → verify key is still active

# If repo is missing (first run):
restic -r b2:homelab-backups:/vaultwarden init
```

---

### Problem: `*.yourdomain.com` URL loads but shows wrong service

**Cause:** OPNsense host override pointing to wrong IP, or Traefik label has wrong router name/hostname

**Solutions:**
1. `nslookup vault.yourdomain.com` → verify it returns `192.168.6.100` (Traefik host, not CT101 directly)
2. Check Traefik dashboard → **HTTP** → **Routers** → verify `vault` router rule shows `Host(\`vault.yourdomain.com\`)`
3. Check `services.yml` on CT100: `cat /opt/traefik/config/services.yml | grep -A2 vault`
4. In OPNsense → Services → Unbound DNS → Overrides → all service entries should have Domain = `yourdomain.com` and IP = `192.168.6.100`

---

### Problem: Docker out of disk space on CT101

**Cause:** Unused Docker images accumulating

**Solutions:**
```bash
docker system prune -f        # Remove stopped containers + unused images + networks
docker volume prune -f        # ⚠️ Only if volumes are truly unused
df -h /var/lib/docker         # Check space
```

---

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

## Next Steps

**Phase 6 complete!** All personal services are running and accessible via `*.yourdomain.com` HTTPS URLs through Traefik.

**Phase 7 — [Storage & Device Backup](phase-7-storage-device-backup.md):**
- Automatic ZFS snapshots (sanoid) and per-person Samba shares on the pool
- Back up the Mac (Time Machine), Windows PC (File History), Linux laptop and Android phone (Syncthing with server-side versioning)
- Open your files from any device over Tailscale; offsite copy of the device backups to B2

**Phase 8 — [Remote Access via Tailscale](phase-8-remote-access.md):**
- Confirm the Tailscale subnet router and the app on your devices (both set up in Phase 2) and the DNS setting
- Test your services from outside your home network
- Apply the baseline ACL for family members
- A Cloudflare Tunnel for public dev/staging URLs is optional and not part of this build (design doc §3)

**Phase 9 — Dev Environment & CI/CD** *(guide not yet written)*:
- Gitea (self-hosted Git)
- Jenkins + SonarQube
- Container registry

---

*Last updated: 2026-12-21*
*Based on: HP EliteDesk 800 G4 SFF (i5-8500, 16GB DDR4, 500GB NVMe)*
*CT101: 192.168.6.101 (8GB RAM — 4GB until the RAM upgrade; 50GB with HDDs, 130GB without), Docker services*
*Immich: v1.91+ (pgvecto-rs, no Typesense)*
*B2 backup path: `b2:homelab-backups/vaultwarden/`*
*New in this revision: Syncthing (step 6.8), Memos (step 6.9)*

---

## Changelog

| Date | Change |
|---|---|
| 2026-05-01 | Initial Phase 3 (Core Services) guide written. |
| 2026-05-02 | Updated prerequisites/outcomes for Traefik integration, added route configuration, enhanced restic backup strategy. |
| 2026-05-04 | Added Syncthing and Memos, adjusted deployment targets/timeframes, enhanced Traefik routing configuration. |
| 2026-09-29 | Renumbered from Phase 3 to Phase 4 (file renamed `phase-3-core-services.md` → `phase-4-core-services.md`). |
| 2026-10-19 | Renumbered from Phase 4 to Phase 6 (file renamed `phase-4-core-services.md` → `phase-6-core-services.md`) to make room for the new Phase 1 (Hardware Selection); step numbers, cross-references and anchors updated, no other content changes. |
| 2026-10-19 | Fixed cross-references to Steps 6.8/6.9 (Syncthing, Memos) and to Phase 5 Step 5.6 (AdGuard Home install). |
| 2026-10-19 | Moved the backup key off the server (paper + a non-self-hosted password manager, with the circular-dependency reason and an off-box recovery test); replaced the realistic master-password example with a placeholder; Vaultwarden is now backed up from a `sqlite3 .backup` copy; Step 6.12 rewritten: Immich database dump plus files, Memos and Syncthing guidance, a scheduled weekly `vzdump` job to `tank-backups` with 8 weeks kept, and a host-config backup. |
| 2026-10-19 | Docker is installed from Docker's official apt repository with the Compose plugin (`docker compose` everywhere; the `version:` key removed from compose files); every image pinned to an exact tag checked on 2026-10-19; Immich rewritten on the official v3.3.3 compose (four containers, port 2283, `.env` with the database password, database on local disk, phone upload through the Immich app); Stirling-PDF compose updated to the current image and volumes; Syncthing hardened (global discovery off, fixed server address, Send Only camera folder); new Step 6.13 (updating, no Immich downgrades). |
| 2026-10-19 | Container and Proxmox addresses moved to the OPT1 subnet (`192.168.6.101` for CT101, `192.168.6.100` for Traefik/CT100, `192.168.6.10` for Proxmox). |
| 2026-10-19 | Object Lock described honestly: planned, untested with restic, and the B2 key may need `deleteFiles` for pruning; the Next Steps now describe the real Phase 7 (Tailscale) instead of a Cloudflare Tunnel / Nginx PM guide that was never written. |
| 2026-12-18 | OPNsense menu paths use the current Services → Unbound DNS → Overrides (was "DNS Resolver → Host Overrides"); host override steps list Type `A` and **Apply**. |
| 2026-12-20 | The OPNsense web UI address is now `https://router.yourdomain.com` (set up in Phase 2 Step 2.9) instead of `https://192.168.5.1`; DNS server, ping and ACL references keep the IP. |
| 2026-12-20 | The Proxmox web UI address is now `https://homelab.yourdomain.com` (certificate and port redirect from Phase 4 Step 4.9) instead of `https://192.168.6.10:8006`; SSH, scripts, diagrams and ACL tests keep the IP. |
| 2026-12-20 | AdGuard Home removed from the guide: its URL-map row, Uptime Kuma monitor, Traefik route and service, host-override row, test URL and checklist lines are gone; route and router counts are now 7. |
| 2026-12-20 | Step 6.5.0 added: choose a storage path before installing Immich — Path A (hard drives installed: create the pool first, bind-mount `tank/immich` at `/opt/immich/library`, import right away) or Path B (no drives: library on the NVMe, ~100 GB, move later). The database stays on the NVMe on both, per Immich's requirements page; 6.5.6 now applies to Path B only. |
| 2026-12-20 | CT101 RAM is now 8 GB after the planned 32 GB host upgrade (4 GB until then): the Immich RAM note quotes Immich's requirements page (was "not confirmed"); Stirling-PDF note, troubleshooting tip and footer updated. |
| 2026-12-20 | Added "The Story in Plain Words" (an everyday analogy for this phase, with a story-to-real-thing table) and an "In plain words" line under every step, for readers without an IT background. No technical content changed. |
| 2026-12-21 | Step 6.8.5 now installs Syncthing-Fork (F-Droid `com.github.catfriend1.syncthingfork`) instead of the discontinued official Syncthing app; Step 6.8.6 notes that sync is not backup and points to the new Phase 7; Step 6.12.1 gains a row for the device backups; "Next" and Next Steps point to the new Phase 7 — Storage & Device Backup; Remote Access is now Phase 8 and the planned phases are 9–13. |
