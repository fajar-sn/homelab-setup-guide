# Homelab Setup Guide — Phase 7
## Storage & Device Backup

**Target:** Turn the ZFS pool into the home's file store and backup target — automatic snapshots, Samba shares, backups of every device (Mac, Windows, Linux, Android), file access from anywhere over Tailscale, and an offsite copy in Backblaze B2
**Timeframe:** Day 3–4 (3–5 hours, plus the first full backup of each device, which can run overnight)
**Prerequisite:** [Phase 6 — Core Services](../phase-6-core-services/README.md) complete (Syncthing, Immich and the restic → B2 setup exist); [Phase 2 Step 2.7](../phase-2-opnsense-installation/07-remote-access-tailscale.md#step-27-remote-access-via-tailscale-opnsense-subnet-router) done (Tailscale on OPNsense and on your devices); the ZFS pool `tank` created — [design doc §14.1–§14.4](../homelab-setup-guide.md#14-hdd-migration-plan) (pre-flight, burn-in, pool, datasets)
**Outcome:** Every device backs up to the pool on its own; deleted or damaged files can be restored from snapshots or file versions; the shares open in each device's own file manager at home and away; the device backups also exist in B2
**Next:** [Phase 8 — Remote Access via Tailscale](../phase-8-remote-access/README.md)
**Created:** 2026-12-21 · **Last updated:** 2026-12-28 (see [Changelog](#changelog))

> **Status: draft.** Written from official documentation (sources are linked in each step) but **not yet run end-to-end** on this hardware. Lines marked **not confirmed** are the ones to check when you do it. The reasoning and the options that were rejected are in [`docs/plans/2026-11-02-19-08-plan-client-device-backup.md`](../plans/2026-11-02-19-08-plan-client-device-backup.md) §9.

---

## Table of Contents

Start with the [Phase 7 Overview](#phase-7-overview). Phase 7 is split into one file per step; work through them in this order:

1. [Step 7.1: Prepare the Datasets](01-prepare-datasets.md)
2. [Step 7.2: Automatic Snapshots with sanoid](02-automatic-snapshots-sanoid.md)
3. [Step 7.3: Samba Shares on the Host](03-samba-shares-host.md)
4. [Step 7.4: Back Up a Mac with Time Machine](04-back-mac-time-machine.md)
5. [Step 7.5: Back Up a Windows PC with File History](05-back-windows-pc-file-history.md)
6. [Step 7.6: Sync and Back Up with Syncthing (Android, Linux, Mac, Windows)](06-sync-back-syncthing.md)
7. [Step 7.7: Open Your Files from Any Device](07-open-files-from-any-device.md)
8. [Step 7.8: Optional: Web Browser Access with FileBrowser Quantum](08-optional-web-browser-access-filebrowser.md)
9. [Step 7.9: Offsite Copy to Backblaze B2](09-offsite-copy-backblaze-b2.md)
10. [Step 7.10: Restore Tests](10-restore-tests.md)

- [Testing & Verification Checklist](#testing--verification-checklist)
- [Troubleshooting](#troubleshooting)
- [Next Steps](#next-steps)
- [Changelog](#changelog)

---

## Phase 7 Overview

### The Story in Plain Words

*New to IT? Read this first. Each step below also opens with an "In plain words" line. For single terms, see the [Plain-Language Glossary](../../README.md#plain-language-glossary).*

Until now your home server kept its own things safe. This phase makes it the **family storeroom** for everyone's devices.

The storeroom has **two identical shelves** (the *mirror*): if one shelf breaks, the other still holds everything. But two shelves do not help if you throw something away by mistake — both shelves lose it at once. So a **photographer** (*sanoid*) takes a **photo of the whole storeroom every hour** (*snapshots*). Nobody can change an old photo, so if a file goes missing on Tuesday you look at Monday's photo and take it back.

Each device has its own way of dropping things off:
- The Mac and the Windows PC each have a **built-in packer** (*Time Machine*, *File History*) that boxes up their files on a schedule and brings them to **their own locker** (*a Samba share*).
- The phone and the Linux laptop use the **courier** you already hired in Phase 6 (*Syncthing*), who carries changed files to the storeroom. The courier keeps the **old copy in a back room** whenever a newer one arrives or one is thrown out (*file versioning*).

From anywhere, through the **private tunnel** you built in Phase 2 (*Tailscale*), you can open the storeroom door with your own device's **ordinary file browser** (Finder, File Explorer) — no new app needed. A **web window** (*FileBrowser Quantum*) is an optional extra.

Last, every night a **mover** (*restic*) takes a sealed, locked copy of the lockers to a **storage unit in another city** (*Backblaze B2*), so a fire or theft at home does not take everything.

| In the story | The real thing |
|---|---|
| Storeroom with two identical shelves | ZFS pool `tank`, a 2-way mirror |
| Photo of the whole storeroom every hour | ZFS snapshots taken by sanoid |
| Built-in packer and its locker | Time Machine / File History writing to a Samba share |
| Courier, and the back room for old copies | Syncthing, and its file versioning |
| Ordinary file browser through the tunnel | SMB in Finder / File Explorer over Tailscale |
| Web window (optional) | FileBrowser Quantum |
| Mover and storage unit in another city | restic → Backblaze B2 |

### What Each Device Uses

| Device | Backup | Sync | Open files from anywhere |
|---|---|---|---|
| Mac | Time Machine → its own Samba share (Step 7.4) | Syncthing (syncthing-macos), if wanted (Step 7.6) | Finder → `smb://` (Step 7.7) |
| Windows PC | File History → its own Samba share (Step 7.5) | Syncthing (SyncTrayzor or Syncthing Windows Setup), if wanted (Step 7.6) | File Explorer → `\\server\share` (Step 7.7) |
| Linux laptop | Syncthing, Send Only, with versioning and snapshots on the server (Step 7.6) | Syncthing (Step 7.6) | File manager → `smb://` (Step 7.7) |
| Android phone | Immich app for photos (Phase 6 Step 6.5.5); Syncthing-Fork, Send Only, for other folders (Step 7.6) | Syncthing-Fork | An SMB-capable file manager app (Step 7.7) |

Every device's data then gets snapshots on the server (Step 7.2) and an offsite copy in B2 (Step 7.9).

### Why Sync Is Not Backup

The [Syncthing FAQ](https://docs.syncthing.net/users/faq.html) puts it plainly: Syncthing is "not a great backup application because all changes to your files (modifications, deletions, etc.) will be propagated to all your devices". A folder set to **Send Only** does not change that — Send Only only ignores changes *coming from* other devices ([Syncthing — folder types](https://docs.syncthing.net/users/foldertypes.html)); a file you delete on the laptop is still deleted on the server. The history comes from two places this phase sets up on the **server** side, where the device cannot touch it: Syncthing's file versioning and ZFS snapshots.

### How This Differs from FUTO

FUTO serves Samba from the host and uses Syncthing to replace Google Drive — this phase does the same. It goes further in three places, recorded in README's [Deviations from FUTO](../../README.md#deviations-from-futo): **automatic snapshots** (FUTO names snapshots as a reason to use ZFS but sets none up: "Snapshots That Actually Work (although I'm not getting into that here)"), **Time Machine and File History shares** (FUTO has no laptop or desktop backup), and the **optional web browser** (FUTO has none; it opens the Samba share in a file manager app over the VPN).

---

## Testing & Verification Checklist

```
Pool and snapshots
[ ] zfs list -r tank shows tank/clients/<person>-tm, tank/clients/<person>-win, tank/syncthing
[ ] systemctl status sanoid.timer → active (waiting)
[ ] zfs list -t snapshot -r tank shows autosnap_… snapshots for tank/syncthing and tank/clients/*
[ ] A file copied back from .zfs/snapshot opens correctly

Samba
[ ] testparm -s shows no errors
[ ] Each person can open only their own -tm / -win shares (another person's login is refused)
[ ] smb://192.168.6.10/files opens read-only

Devices
[ ] Mac: Time Machine finished its first backup; a test file restored
[ ] Windows: File History ran; "Restore previous versions" shows a version
[ ] Linux laptop: folders show "Up to Date" on the server; a deleted test file is in .stversions on the server
[ ] Android: Syncthing-Fork folders "Up to Date"; Immich shows new photos
[ ] Away from home with Tailscale on: the files share opens on at least one device

Offsite
[ ] clients-to-b2.sh ran from cron (check /var/log/clients-backup.log)
[ ] restic snapshots lists a backup tagged clients; one file restored with the off-box password
```

---

## Troubleshooting

### Problem: The Time Machine share does not appear in "Add Backup Disk"

The list relies on discovery (Bonjour/mDNS), which this guide does not set up and which does not cross Tailscale. Connect to the share in Finder first (Step 7.4 step 1), then try again — or add it with `sudo tmutil setdestination -a -p smb://alice@192.168.6.10/alice-tm`. Check `fruit:time machine = yes` is on the share (`testparm -s`).

### Problem: "The backup disk image could not be created"

The Samba wiki links this error to `fruit:posix_rename` on Samba 4.5–4.22.5. Debian 13's Samba (4.22.11) has the fix, so first check the basics: the share is writable (`read only = no`), the dataset belongs to the user (`ls -ld /tank/clients/alice-tm`), and the dataset is not at its `refquota` (`zfs get refquota,used tank/clients/alice-tm`).

### Problem: Windows says it cannot connect, or asks for credentials again and again

- Check the address is allowed: the device's IP must be inside `hosts allow` — at home `192.168.5.x`; away, Tailscale is on.
- Use the Samba user (`alice`), not your Windows account name. If Windows offers your Microsoft account, choose **More choices → Use a different account**.
- `smbclient -L 192.168.6.10 -U alice` on the host lists the shares the user can see.

### Problem: "Permission denied" on the files share, or Syncthing cannot write after the bind mount

The ownership on the host does not match the user inside CT101. Check `cat /etc/subuid` for the offset, then `chown -R <offset+1000>:<offset+1000> /tank/syncthing` and restart CT101. For a read-only Samba view of a folder Syncthing created with tight permissions, add `force user = <the mapped uid's name>` to `[files]` only after checking with `ls -ln` what the files actually use.

### Problem: sanoid takes no snapshots

- `systemctl status sanoid.timer` — enable it if inactive.
- `sanoid --cron --readonly --verbose` shows what it would do; a dataset name with a typo in `sanoid.conf` is the usual cause.
- `journalctl -u sanoid.service` for errors.

### Problem: A file deleted on the laptop is gone from the server too

That is how sync works — see "Why Sync Is Not Backup" in the overview. Look in the server's `.stversions` folder for that Syncthing folder (only if versioning was on before the deletion), then in `.zfs/snapshot` (Step 7.2.3).

---

## Next Steps

**[Phase 8 — Remote Access via Tailscale](../phase-8-remote-access/README.md):** check that every service works away from home, test family access, and set the access rules (ACLs). If family members will use their own shares, add them to the ACL's allowed ports for the Proxmox host (`192.168.6.10:445`) — the baseline ACL in Phase 8 only lets family reach DNS and the web proxy.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Created as a draft from the client-device backup plan (§9): datasets, sanoid snapshots, per-person Samba shares, Time Machine, File History, Syncthing for Android and Linux with server-side versioning, file access over Tailscale, optional FileBrowser Quantum, host-side restic to B2 from ZFS snapshots, restore tests. Inserted as Phase 7; Remote Access moved to Phase 8. |
| 2026-12-21 | Links into Phase 6 renumbered after it gained Step 6.10 (Obsidian in the browser): "how to add a future service" is now Step 6.11.4, the restic backups Step 6.13.1. |
| 2026-12-21 | Step 7.8: the FileBrowser Quantum Traefik note names the per-service route file `files.yml`. |
| 2026-12-21 | Split into a folder: this README keeps the overview, checklist, troubleshooting and changelog; each step is now its own file (01-prepare-datasets.md, 02-automatic-snapshots-sanoid.md, 03-samba-shares-host.md, 04-back-mac-time-machine.md, 05-back-windows-pc-file-history.md, 06-sync-back-syncthing.md, 07-open-files-from-any-device.md, 08-optional-web-browser-access-filebrowser.md, 09-offsite-copy-backblaze-b2.md, 10-restore-tests.md). Was `docs/phase-7-storage-device-backup.md`. |
| 2026-12-24 | Steps 7.9 and 7.10: restic uses B2's S3-compatible API instead of the `b2:` backend. |
| 2026-12-28 | Step 7.9: the offsite script now removes old backups as intended (fixed snapshot name, grouping by host and tag). |
