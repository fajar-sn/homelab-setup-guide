# Step 6.4: Set Up Backblaze B2 Backup for Vaultwarden

**Phase:** [Phase 6 — Core Services](README.md) · **Previous:** [Step 6.3: Set Up Vaultwarden (Password Manager)](03-vaultwarden.md) · **Next:** [Step 6.5: Set Up Immich (Photo Library)](05-immich.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-24 (see [Changelog](#changelog))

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
4. **Object Lock:** Enable. It cannot be disabled afterwards. Do **not** set a default retention period yet — see the notes below
5. Create the bucket, then copy the value in its **Endpoint** field, for example `s3.us-east-005.backblazeb2.com`. Step 6.4.5 needs it
6. On the bucket, open **Lifecycle Settings** → select **Keep only the last version of the file** → **Update Bucket**

> **Why the lifecycle setting:** this guide connects restic to B2 through B2's S3-compatible API, which [restic recommends](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html) over its own `b2:` backend. Over S3, restic only *hides* files it no longer needs. Without this setting the hidden files stay and you keep paying for them; with it, B2 [deletes them one day after they are hidden](https://www.backblaze.com/docs/cloud-storage-lifecycle-rules). It does not remove your restic snapshots: those are separate files, not old versions of one file.
>
> **Why Object Lock is planned:** if an attacker steals the restic application key, B2 should refuse to delete locked objects.
>
> **⚠️ Enabling Object Lock does not lock anything by itself.** Backblaze: "If you do not configure default retention settings on the bucket, the uploaded files are not protected by Object Lock by default" ([Object Lock](https://www.backblaze.com/docs/cloud-storage-object-lock)). The plan is a default retention in **Governance** mode, where only a key with the `bypassGovernance` capability can delete locked files.
>
> **⚠️ Untested with restic.** restic's documentation does not cover Object Lock, and a maintainer wrote in 2023: "There's unfortunately no support for Object Locks in restic so far" (recheck the current restic). `restic forget --prune`, which the script in Step 6.4.7 runs, removes data files. How that behaves on locked files over the S3 API, and whether the lifecycle setting then cleans up as expected, is **not known**. The test is the owner's (decision D-24): do it before you set a retention period or rely on Object Lock.

## 6.4.3: Generate B2 Application Key

> 🖥️ **Run on:** **Backblaze website** in your laptop's browser.

1. In the left sidebar, under **B2 Cloud Storage**, click **Application Keys**
2. Under **Your Application Keys**, click **Add a New Application Key**. (Not **Generate New Master Application Key**: that replaces the key to the whole account, and the S3 API [does not accept the master key](https://www.backblaze.com/docs/cloud-storage-s3-compatible-app-keys).)
3. Fill in the form:

| Field | Value |
|---|---|
| **Name of Key** | `homelab-restic-core-svc` |
| **Allow access to Bucket(s)** | `homelab-backups` — the default is **All**, so change it |
| **Allow List All Bucket Names** (appears once a single bucket is selected) | Tick it. Backblaze [requires it](https://www.backblaze.com/docs/cloud-storage-s3-compatible-app-keys) "for compatibility with SDKs and integrations" when a key is limited to one bucket. The key can then see the names of your other buckets, not their contents |
| **Type of Access** | **Read and Write** |
| **File name prefix** | Leave empty: the same key also backs up Immich and Memos (Step 6.13.1) |
| **Duration (seconds)** | Leave empty. A key that expires stops the backups |

4. Click **Create New Key**

**You'll see** two values. Copy both now, because the `applicationKey` [appears only once](https://www.backblaze.com/docs/cloud-storage-create-and-manage-app-keys):
```
keyID:            [copy this]  → AWS_ACCESS_KEY_ID in Step 6.4.5
applicationKey:   [copy this]  → AWS_SECRET_ACCESS_KEY in Step 6.4.5
```

> **Not confirmed:** Backblaze's docs do not list which capabilities **Read and Write** includes. After creating the key, look at the capabilities shown for it, if any. `deleteFiles` lets a stolen key permanently delete backups, and `bypassGovernance` would let it get around Object Lock.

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
export AWS_ACCESS_KEY_ID=your_keyID_here
export AWS_SECRET_ACCESS_KEY=your_applicationKey_here
export AWS_DEFAULT_REGION=your_region_here
export RESTIC_REPO_BASE="s3:https://s3.your_region_here.backblazeb2.com/homelab-backups"
export RESTIC_PASSWORD=your_strong_restic_repo_password_here
EOF

chmod 600 /etc/restic-b2.env
```

- The variables are called `AWS_…` because restic uses Amazon's names for every S3-compatible provider. The values are your **Backblaze** ones; no Amazon account is involved.
- `your_region_here` is the middle part of the bucket's **Endpoint** from Step 6.4.2: for `s3.us-east-005.backblazeb2.com` it is `us-east-005`. Replace it in **both** lines. restic assumes `us-east-1` when no region is set, so set it to match the endpoint (whether B2 requires a match is **not confirmed**).
- `RESTIC_REPO_BASE` is this guide's own variable, not a restic one. Each service adds its folder to it: `$RESTIC_REPO_BASE/vaultwarden`, `$RESTIC_REPO_BASE/immich`.

Create `/opt/vaultwarden/restic-b2.env.example` (safe to commit — kept alongside the backup script for reference):

```bash
cat > /opt/vaultwarden/restic-b2.env.example << 'EOF'
# Backblaze B2 credentials for restic backup
# AWS_ACCESS_KEY_ID: keyID from Backblaze → B2 Cloud Storage → Application Keys
# AWS_SECRET_ACCESS_KEY: applicationKey (shown once at creation)
# AWS_DEFAULT_REGION: middle part of the bucket's Endpoint, e.g. us-east-005
# RESTIC_REPO_BASE: S3 address of the bucket; each service adds its own folder
# RESTIC_PASSWORD: Encryption key for the restic repo — keep an OFF-BOX copy (paper +
#                  a password manager that is not self-hosted); see Step 6.4.5
#                  If lost, backups are permanently unreadable
export AWS_ACCESS_KEY_ID=your_keyID_here
export AWS_SECRET_ACCESS_KEY=your_applicationKey_here
export AWS_DEFAULT_REGION=your_region_here
export RESTIC_REPO_BASE="s3:https://s3.your_region_here.backblazeb2.com/homelab-backups"
export RESTIC_PASSWORD=your_strong_restic_repo_password_here
EOF
```

> **RESTIC_PASSWORD** is the encryption key for your backup repository. restic says that "losing your password means that your data is irrecoverably lost" ([restic docs — preparing a new repository](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html)).
>
> **Keep `RESTIC_PASSWORD`, the B2 application key (`keyID` and `applicationKey`), the bucket's endpoint and the Vaultwarden master password in two places, neither of them on the server:**
> 1. **On paper**, stored away from the server (a safe, or somewhere other than the room the server is in).
> 2. **In a password manager that is not the self-hosted one** (the FUTO guide says the same: "Store it in a password manager (that you don't self-host)").
>
> **Why:** this is a circular dependency. restic backs up the vault; if the only copy of the restic password (or the B2 key) is *inside* that vault, then losing the server loses the vault, the vault holds the key to its own backup, and the backup can no longer be opened.
>
> **Recovery test (do this once, from a different machine):** using only the off-box copy, set the same five variables as in `/etc/restic-b2.env`, run `restic -r "$RESTIC_REPO_BASE/vaultwarden" snapshots` and then `restic -r "$RESTIC_REPO_BASE/vaultwarden" restore latest --target /tmp/offbox-restore`, and confirm `db.sqlite3` is in the restored folder. If you cannot do this without the server, the off-box copy is incomplete.

## 6.4.6: Initialise the restic repository

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
source /etc/restic-b2.env
restic -r "$RESTIC_REPO_BASE/vaultwarden" init
```

**Expected output:**
```
created restic repository xxxxxxxx at s3:https://s3.<region>.backblazeb2.com/homelab-backups/vaultwarden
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

REPO="$RESTIC_REPO_BASE/vaultwarden"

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
restic -r "$RESTIC_REPO_BASE/vaultwarden" snapshots
# Must show at least one snapshot

# Test restore to temp dir (non-destructive verification)
restic -r "$RESTIC_REPO_BASE/vaultwarden" restore latest --target /tmp/vw-restore
ls /tmp/vw-restore/opt/vaultwarden/backup-stage
# Must show db.sqlite3 (and attachments, sends, rsa_key*, config.json when they exist)

rm -rf /tmp/vw-restore
```

✅ restic backup configured. Your passwords are backed up offsite with encrypted, versioned snapshots. Object Lock is **not protecting anything yet** (Step 6.4.2): no retention is set, and it is untested with restic.

---

## Troubleshooting

### Problem: restic backup fails

**Cause:** Wrong credentials, B2 connectivity issue, or repo not initialised

**Solutions:**
```bash
source /etc/restic-b2.env

# Test B2 connectivity
restic -r "$RESTIC_REPO_BASE/vaultwarden" snapshots
# If this errors with "wrong password": RESTIC_PASSWORD in /etc/restic-b2.env is wrong
# If this errors with an access or signature error: AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY or
#   the region is wrong, or the key is the master key (not accepted by the S3 API)
# If the host cannot be found: the endpoint in RESTIC_REPO_BASE is wrong

# Re-check credentials in B2 dashboard:
# B2 Cloud Storage → Application Keys → verify the key still exists and covers homelab-backups

# If repo is missing (first run):
restic -r "$RESTIC_REPO_BASE/vaultwarden" init
```


---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-6-core-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). This step's troubleshooting entries moved here from the phase README. |
| 2026-12-24 | Step 6.4.3 rewritten for the current Backblaze form (access type instead of single capabilities). restic now uses B2's S3-compatible API, as restic recommends, instead of the `b2:` backend: new variables in `/etc/restic-b2.env`, endpoint and lifecycle setting in Step 6.4.2. Object Lock note corrected: enabling it locks nothing until a retention is set. |
