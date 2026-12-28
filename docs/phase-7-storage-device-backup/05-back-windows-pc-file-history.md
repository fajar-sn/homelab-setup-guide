# Step 7.5: Back Up a Windows PC with File History

**Phase:** [Phase 7 — Storage & Device Backup](README.md) · **Previous:** [Step 7.4: Back Up a Mac with Time Machine](04-back-mac-time-machine.md) · **Next:** [Step 7.6: Sync and Back Up with Syncthing (Android, Linux, Mac, Windows)](06-sync-back-syncthing.md)  
**Created:** 2026-12-21 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Tell the PC's built-in packer where its locker is.

File History saves copies of your libraries, Desktop and other folders to a drive or network location ([Microsoft Support — Backup and Restore with File History](https://support.microsoft.com/en-us/windows/backup-and-restore-with-file-history-7bf065bf-f1ea-0a78-c1cf-7dcf51cc8bfc)). It backs up **files only, not Windows itself**: Microsoft lists the old system-image tool as deprecated ([deprecated features](https://learn.microsoft.com/en-us/windows/whats-new/deprecated-features)). If you need to rebuild the whole PC, reinstall Windows and restore your files.

1. **File Explorer** → address bar → `\\192.168.6.10\alice-win` → enter `alice` and the Samba password → tick **Remember my credentials**.
2. **Control Panel → System and Security → File History → Select drive → Add network location** → `\\192.168.6.10\alice-win` → **OK** → **Turn on**.
3. **Advanced settings** — set how often it saves copies and how long it keeps them.

The exact menu names differ between Windows versions (**not confirmed** for the newest builds). If Settings does not show File History, it is still in Control Panel.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-7-storage-device-backup.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
