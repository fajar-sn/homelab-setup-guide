# Step 6.13: Backup Strategy

**Phase:** [Phase 6 — Core Services](README.md) · **Previous:** [Step 6.12: Test DNS & Access Services](12-test-dns-access-services.md) · **Next:** [Step 6.14: Updating the Services](14-updating-services.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-24 (see [Changelog](#changelog))

> 💬 **In plain words:** Write down what gets backed up, where, and how often. Backups that are never tested are only hopes.

> **Summary:** What gets backed up, where, and how often. Three layers: consistent application backups to B2 (offsite), a scheduled Proxmox job for the containers (on the ZFS pool), and manual exports.
>
> **Sources:** [Proxmox VE — Backup and Restore](https://pve.proxmox.com/pve-docs/chapter-vzdump.html), [Vaultwarden wiki — Backing up your vault](https://github.com/dani-garcia/vaultwarden/wiki/Backing-up-your-vault), [Immich — Backup and restore](https://docs.immich.app/administration/backup-and-restore/), [Memos — Backup & restore](https://usememos.com/docs/operations/backup-restore) (found through a search result, page not opened), [Syncthing FAQ](https://docs.syncthing.net/users/faq.html).

## 6.13.1: Automated backups to Backblaze B2 (restic)

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

| Service | What is backed up | Frequency | Method |
|---|---|---|---|
| Vaultwarden | a `sqlite3 .backup` copy of the database plus attachments, sends, `rsa_key*`, `config.json`, `icon_cache` | Daily at 2 AM | Step 6.4 script → restic → B2 |
| Immich | a database dump **and** `library/`, `upload/`, `profile/` | Weekly (Sunday 3 AM) | script below → restic → B2 |
| Memos | a `sqlite3 .backup` copy of `memos_prod.db` plus the `assets/` folder | Daily (see below) | restic → B2 |
| Syncthing | its config folder, with the container stopped (see below) | Weekly | restic → B2 |
| Obsidian (web UI) | nothing extra: the vault is in Syncthing's data (next row) and on your other devices; `/opt/obsidian/config` holds only the streamed app's own state | — | Proxmox job (6.13.2) covers CT101's disk |
| Syncthing data and device backups (Time Machine, File History) | `tank/syncthing` and `tank/clients/*`, from a ZFS snapshot | Daily | host-side restic → B2 ([Phase 7 Step 7.9](../phase-7-storage-device-backup/09-offsite-copy-backblaze-b2.md#step-79-offsite-copy-to-backblaze-b2)) |

**restic snapshot retention policy:** 30 daily + 12 monthly snapshots. restic deduplicates across snapshots — only changed chunks are uploaded each run.

**Immich — database dump plus files.** Immich's backup page says the database holds the file paths and metadata and must be backed up together with the files: "Database backups do **not** contain photos or videos — only metadata." Regenerable folders (`thumbs/`, `encoded-video/`) can be skipped; you would re-run the thumbnail and transcoding jobs after a restore. Replace `<DB_DATABASE_NAME>` and `<DB_USERNAME>` with the values in `/opt/immich/.env`:

```bash
cat > /opt/immich/backup-to-b2.sh << 'SCRIPT'
#!/bin/bash
set -euo pipefail
source /etc/restic-b2.env
REPO="$RESTIC_REPO_BASE/immich"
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
source /etc/restic-b2.env && restic -r "$RESTIC_REPO_BASE/immich" init     # one time
crontab -e    # then add:  0 3 * * 0 /opt/immich/backup-to-b2.sh >> /var/log/immich-backup.log 2>&1
```

> The paths above assume the library lives at `/opt/immich/library` (the compose in Step 6.5 sets `UPLOAD_LOCATION`); adjust them if yours differs, and keep the container name `immich_postgres` unless your compose names it otherwise.

**Memos.** Memos keeps a SQLite database (`memos_prod.db`) and an `assets/` folder in its data directory (`/opt/memos/data` here). Memos' own documentation lists an offline method (stop, copy, start) and an online one using `sqlite3 ... ".backup ..."`; this guide uses the online one:

```bash
sqlite3 /opt/memos/data/memos_prod.db ".backup '/opt/memos/backup-stage/memos_prod.db'"
source /etc/restic-b2.env
restic -r "$RESTIC_REPO_BASE/memos" backup /opt/memos/backup-stage /opt/memos/data/assets --tag memos
```

(Create the `/opt/memos/backup-stage` folder and the `memos` repository the same way as for Immich.)

**Syncthing.** The Syncthing FAQ says Syncthing is "not a great backup application because all changes to your files (modifications, deletions, etc.) will be propagated to all your devices" — synced folders are replicas, not backups. No export command is documented for its configuration. **Not confirmed:** the file names inside the config folder. Safe approach: stop the container (`docker compose stop syncthing` in `/opt/syncthing`), back up `/opt/syncthing/config` with restic, start it again.

## 6.13.2: Scheduled Proxmox backup job (containers)

> 🖥️ **Run on:** **Proxmox host** shell (`ssh root@192.168.6.10`, prompt `root@homelab`) or the Proxmox web UI.

> **Prerequisite:** the ZFS pool exists and the `tank-backups` storage is added ([design doc §14.3](../homelab-setup-guide.md#14-hdd-migration-plan)). Until then the only copy of the containers is the manual dump on the NVMe from Phase 4 Step 4.10.6 — which is on the same disk as the guests and is **not** a real backup.

**Settings (FUTO's schedule and retention: weekly, Sunday 1 AM, kept 56 days):**

| Setting | Value |
|---|---|
| Storage | `tank-backups` — the ZFS pool, **not** the NVMe the guests live on |
| Schedule | Sunday 01:00 (the schedule field uses systemd-calendar-like syntax; the GUI has examples) |
| Selection | CT100 and CT101 |
| Mode | Snapshot (no downtime). The Proxmox docs list snapshot, suspend and stop; snapshot "uses the snapshotting facilities of the underlying storage" and is crash-consistent, which is why the databases are backed up separately in 6.13.1. FUTO shuts its VMs down for consistency; stop mode would do the same here at the cost of downtime. |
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

> **Bind-mounted data is not in the dumps.** The Proxmox Linux Container wiki says bind-mount contents are not backed up by `vzdump`. If a dataset such as `tank/vaultwarden` is bind-mounted into CT101, it is protected only by the restic job in 6.13.1 (and ZFS snapshots, once set up).

## 6.13.3: Manual backups

> 🖥️ **Run on:** Vaultwarden export: **your laptop's browser**. `vzdump`: **Proxmox host** shell (`ssh root@192.168.6.10`, prompt `root@homelab`).

| Service | Method | Frequency |
|---|---|---|
| Vaultwarden vault | Export encrypted JSON → USB | Monthly |
| Any container, before a risky change | `vzdump 101 --compress zstd --storage tank-backups` | Before major changes |

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-6-core-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
| 2026-12-24 | restic commands use B2's S3-compatible API through `$RESTIC_REPO_BASE` (set in Step 6.4.5); the Memos snippet now loads the credentials file. |
