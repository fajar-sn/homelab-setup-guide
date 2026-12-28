# Step 7.10: Restore Tests

**Phase:** [Phase 7 — Storage & Device Backup](README.md) · **Previous:** [Step 7.9: Offsite Copy to Backblaze B2](09-offsite-copy-backblaze-b2.md) · **Next:** [Phase 7 checklist](README.md)  
**Created:** 2026-12-21 · **Last updated:** 2026-12-24 (see [Changelog](#changelog))

> 💬 **In plain words:** A backup you have never restored is only a hope. Take one file back from each device's backup.

| Device | Test |
|---|---|
| **Mac** | Delete a test file → Time Machine (menu bar) → **Browse Time Machine Backups** → restore it |
| **Windows** | Right-click a test file → **Restore previous versions** (or File History → **Restore personal files**) |
| **Linux / Android** | Delete a test file on the device → find the old copy on the server in the folder's `.stversions` directory ([versioning docs](https://docs.syncthing.net/users/versioning.html)) or in a snapshot (Step 7.2.3) |
| **Snapshots** | `ls /tank/syncthing/.zfs/snapshot/` shows hourly and daily snapshots after a day |
| **Offsite** | `source /etc/restic-b2.env`, `restic -r "$RESTIC_REPO_BASE/clients" snapshots`, then restore one file to `/tmp/restore-test` — using the **off-box** copy of the password, not the one on the host (on another machine, set the same variables by hand) |

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-7-storage-device-backup.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
| 2026-12-24 | Offsite test uses B2's S3-compatible API through `$RESTIC_REPO_BASE`. |
