# Step 6.4: Set Up Backblaze B2 Backup for Vaultwarden

**Phase:** [Phase 6 — Core Services](README.md) · **Previous:** [Step 6.3: Set Up Vaultwarden (Password Manager)](03-vaultwarden.md) · **Next:** [Step 6.5: Set Up Immich (Photo Library)](05-immich.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Send a locked (encrypted) copy of the password safe to a storage company in another place every night, so a fire or theft at home does not lose it.

> **CRITICAL:** Vaultwarden holds all your passwords. If the container dies with no backup, you lose everything.
> **Tool:** restic (NOT rclone — rclone syncs and can overwrite good data with corrupted data; restic creates immutable snapshots)
> **Backend:** Backblaze B2 with Object Lock planned (**untested with restic** — see Step 6.4.2 before relying on it)

## 6.4.1: Create Backblaze B2 Account

> 🖥️ **Run on:** **Backblaze website** in your laptop's browser.

1. Go to **backblaze.com** → **Sign up** → create account
2. Verify email

## 6.4.2: Create B2 Bucket with Object Lock

> 🖥️ **Run on:** **Backblaze website** in your laptop's browser.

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

## 6.4.3: Generate B2 Application Key

> 🖥️ **Run on:** **Backblaze website** in your laptop's browser.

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

## 6.4.4: Install restic in Core Services Container

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

SSH into container 101:

```bash
apt update && apt install -y restic sqlite3
restic version
sqlite3 --version
```

## 6.4.5: Configure B2 credentials as environment variables

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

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

## 6.4.6: Initialise the restic repository

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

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

## 6.4.7: Create backup script

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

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

## 6.4.8: Schedule daily backup via cron

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
crontab -e
```

Add at the end:
```
0 2 * * * /opt/vaultwarden/backup-to-b2.sh >> /var/log/vw-backup.log 2>&1
```

Save: Ctrl+O → Enter → Ctrl+X

## 6.4.9: Test backup manually and verify

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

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

## Troubleshooting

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

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-6-core-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). This step's troubleshooting entries moved here from the phase README. |
