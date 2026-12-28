# Step 7.9: Offsite Copy to Backblaze B2

**Phase:** [Phase 7 — Storage & Device Backup](README.md) · **Previous:** [Step 7.8: Optional: Web Browser Access with FileBrowser Quantum](08-optional-web-browser-access-filebrowser.md) · **Next:** [Step 7.10: Restore Tests](10-restore-tests.md)  
**Created:** 2026-12-21 · **Last updated:** 2026-12-24 (see [Changelog](#changelog))

> 💬 **In plain words:** Every night, a sealed and locked copy of the lockers goes to a storage unit in another city.

The device data lives on the host's pool, so the host runs its own restic job, reading the ZFS paths directly — restic's docs say a repository on, or data from, a CIFS (SMB) share "is not recommended" ([restic — Preparing a new repository](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html)). This mirrors the B2 setup in [Phase 6 Step 6.4](../phase-6-core-services/04-backblaze-b2-backup-vaultwarden.md#step-64-set-up-backblaze-b2-backup-for-vaultwarden) and [Step 6.13.1](../phase-6-core-services/13-backup-strategy.md#6131-automated-backups-to-backblaze-b2-restic).

### 7.9.1: Install restic and Credentials on the Host

```bash
apt install restic     # Debian 13 ships restic 0.18.0
```

Create `/etc/restic-b2.env` on the **host** the same way as in Phase 6 Step 6.4.5 (the CT101 file is inside the container and the host cannot read it). A separate B2 application key for the host, created as in [Step 6.4.3](../phase-6-core-services/04-backblaze-b2-backup-vaultwarden.md#643-generate-b2-application-key) and limited to the same bucket, means one leaked key does not expose both (opinion). Keep the off-box copy of the restic password, as Step 6.4.5 says.

```bash
chmod 600 /etc/restic-b2.env
source /etc/restic-b2.env && restic -r "$RESTIC_REPO_BASE/clients" init   # one time
```

### 7.9.2: Back Up from a Snapshot

A Time Machine sparsebundle or a Syncthing folder can be half-written at any moment. Backing up a ZFS snapshot instead of the live folder gives restic a frozen, consistent view:

```bash
cat > /usr/local/sbin/clients-to-b2.sh << 'SCRIPT'
#!/bin/bash
set -euo pipefail
source /etc/restic-b2.env
REPO="$RESTIC_REPO_BASE/clients"
SNAP="restic-$(date +%F)"
DATASETS=$(zfs list -H -o name -r tank/clients | grep -v '^tank/clients$'; echo tank/syncthing)

# 1. Freeze every dataset at the same moment
for ds in $DATASETS; do zfs snapshot "$ds@$SNAP"; done

# 2. Back up the frozen copies
PATHS=""
for ds in $DATASETS; do PATHS="$PATHS /$ds/.zfs/snapshot/$SNAP"; done
restic -r "$REPO" backup $PATHS --tag clients

# 3. Remove the temporary snapshots, then apply the retention policy
for ds in $DATASETS; do zfs destroy "$ds@$SNAP"; done
restic -r "$REPO" forget --keep-daily 30 --keep-monthly 12 --prune
SCRIPT
chmod 700 /usr/local/sbin/clients-to-b2.sh
crontab -e    # then add:  30 3 * * * /usr/local/sbin/clients-to-b2.sh >> /var/log/clients-backup.log 2>&1
```

- The retention (30 daily, 12 monthly) matches Phase 6 Step 6.13.1.
- The paths stored in restic include the snapshot name (`/tank/clients/alice-tm/.zfs/snapshot/restic-2026-12-21/…`), which changes every day. restic still deduplicates the content; whether it finds the previous backup as its "parent" for a fast scan with changing paths is **not confirmed** — if backups are slow, look at restic's `--group-by` / `--parent` options.
- **Cost:** a Time Machine backup is the size of the Mac's data, and it all goes to B2. Check the space first (`zfs list -o name,used tank/clients`) and Backblaze's current price per TB before turning this on for every person. Leaving the Time Machine dataset out of B2 is a valid choice — the Mac itself is the first copy — but then a fire at home leaves you with only the Mac.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-7-storage-device-backup.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
| 2026-12-24 | restic commands use B2's S3-compatible API through `$RESTIC_REPO_BASE`, as in Phase 6 Step 6.4.5. |
