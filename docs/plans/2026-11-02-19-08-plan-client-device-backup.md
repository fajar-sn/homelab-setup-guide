# Plan: Client-Device Backup (Phone, Laptop, Desktop, Family)

**Date:** November 2, 2026
**Status:** Draft — awaiting owner review. **Nothing in this plan has been executed and no guide file has been edited.**

> **Numbering:** new phase numbers (Phase 6 = Core Services, design doc §14 = HDD/ZFS runbook).
> **Read first:** [`2026-10-11-21-13-plan-session-handoff.md`](2026-10-11-21-13-plan-session-handoff.md). None of the open decisions (D-18, D-19, D-20, D-24, D-26) touches this topic; D-26 (mail relay) only affects failure alerts.

---

## 1. Goal and scope

The guide backs up the **server** (Vaultwarden, Immich, Memos, Syncthing config → B2; containers → `tank-backups`) but has **no backup for the devices themselves**. Add one, **for the owner's devices first**, then repeat per family member.

| Device | OS | Tool | Target |
|---|---|---|---|
| Laptop | macOS (inferred: "this device", session platform `darwin`; **confirm**) | Time Machine | Dedicated per-person SMB dataset on `tank` |
| Desktop PC | Windows 11 | File History (files only) | Per-person SMB dataset on `tank` |
| Phone | Android 15 | **Both** (owner decision 2026-11-02): Immich app for photos/videos **and** Syncthing Send Only for the other folders | Immich library + Syncthing folder on the server |
| Family | Mixed | Same, per person | Per-person datasets, Immich accounts |

**Offsite:** a host-side restic job copies the client datasets and the Syncthing folder to B2, reading the ZFS paths directly (not through SMB).

## 2. Assumptions & Questions

| # | Assumption / question | Status |
|---|---|---|
| A1 | The ZFS pool `tank` does not exist yet (`README.md:408`), so this is written as a design-doc runbook, not a runnable phase | SAFE |
| A2 | Laptop is a Mac | **CONFIRMED** on this device 2026-11-02: macOS 27.2, arm64 (`sw_vers`); no Time Machine destination configured yet (`tmutil destinationinfo`) |
| A3 | Samba version on the Proxmox host (Time Machine needs ≥ 4.8; 4.5–4.22 needs `fruit:posix_rename = yes`, fixed in 4.22.6+) | **PARTLY CONFIRMED.** Proxmox VE 9 is Debian 13 trixie (`phase-4-proxmox-installation.md:545`); the [Debian tracker](https://tracker.debian.org/pkg/samba) lists 4.22.10 for trixie (search snapshot, not the live page) → ≥ 4.8 and ≥ 4.22.6. **Still verify `apt policy samba` on the host.** |
| A4 | Syncthing on Android 15 | **CHANGED — decision needed.** (1) The official app is **discontinued**: [README](https://github.com/syncthing/syncthing-android) says the last release is the December 2024 Syncthing version and the repo will be archived. Phase 6 Step 6.8.5 still tells the reader to install "Syncthing" from F-Droid/Google Play. (2) The community fork Syncthing-Fork has a release dated 2026-10-21 (v2.1.7.0, [GitHub API](https://api.github.com/repos/Catfriend1/syncthing-android/releases/latest)); its handover was criticised by users (search results, not primary). (3) Android's [all-files access](https://developer.android.com/training/data-storage/manage-all-files) gives read/write to shared storage but **not** other apps' `Android/data` → "everything" means shared storage only. Whether the fork requests and handles that permission on Android 15 is **not confirmed**. |
| A5 | Time Machine over Tailscale (laptop away from home) | **NOT CONFIRMED by official docs.** [Tailscale's subnet-router page](https://tailscale.com/kb/1019/subnets) says nothing about mDNS or SMB. macOS's own `tmutil setdestination` man page says an SMB share can be configured as a destination (read locally). Community reports (TidBITS, TrueNAS forum — not official): Bonjour discovery does not cross Tailscale, SMB does, and the destination must be added by IP/MagicDNS name. Treat as unproven until tested from outside the home. |
| A6 | Storage sizing | **PARTLY MEASURED.** Mirror: 2 × used 4 TB (`phase-1-hardware-selection.md:144`); usable space not measured. This Mac: 423 GiB used of 926 GiB; Documents 2 GB, Desktop 3 GB, Downloads 41 GB, Developer 57 GB (`du`, sizes only). B2: $6.95/TB/month, no minimum storage duration or file-size fees, free egress up to 3× average monthly storage ([Backblaze pricing](https://www.backblaze.com/cloud-storage/pricing), page undated, footer 2024). **Needs you:** desktop and phone data sizes. Note the design doc's "~$1.20/month at 200GB" (`homelab-setup-guide.md:666`) is below this page's rate ($1.39 at 200 GB). |
| A7 | File History is enough, or the desktop needs a system image | **CONFIRMED: File History is files only, and Microsoft has no current image tool.** [Microsoft's deprecated-features page](https://learn.microsoft.com/en-us/windows/whats-new/deprecated-features) lists System Image Backup ("Backup and Restore (Windows 7)") as deprecated since 1709 and points to third-party full-disk backup. A full desktop image would need a third-party tool. |

## 3. FUTO check (CLAUDE.md rule)

Source: the FUTO page downloaded 2026-11-02 (searched locally).

- **Laptop/desktop backup:** FUTO has none → this plan is an **addition**, not a conflict.
- **Samba:** FUTO uses one authenticated share for one user (`valid users`, `invalid users = root`). Same shape as design doc §14.5, but this plan needs one share per person.
- **Phone:** FUTO syncs **all** phone folders with Syncthing ("Complete phone backup of everything"). This guide currently syncs documents only and uses the Immich app for photos (D-09). Owner chose **Both** → Syncthing scope widens toward FUTO; the Immich-app difference (D-09) stays.
- **Guess, still unconfirmed:** FUTO's `veto files = /._*/.DS_Store/...` may clash with Time Machine. The Samba wiki sets `fruit:veto_appledouble = no` but gives no reason, and neither it nor the checked parts of the docs link it to Time Machine. Do not copy that line into a Time Machine share; test it.

## 4. Confirmed facts that shape the design

| Fact | Source |
|---|---|
| Time Machine can use an SMB network disk; some non-Apple disks don't support it | [Apple Support](https://support.apple.com/guide/mac-help/back-up-to-a-shared-folder-mchl31533145/mac) |
| Samba: `vfs objects = fruit streams_xattr`, `fruit:time_machine = yes` (Samba ≥ 4.8); share-level `vfs objects` **replaces** the global value | [vfs_fruit(8)](https://www.samba.org/samba/docs/current/man-html/vfs_fruit.8.html), [Samba wiki](https://wiki.samba.org/index.php/Configure_Samba_to_Work_Better_with_Mac_OS_X) |
| `fruit:time_machine_max_size` is approximate; the volume "MUST NOT" hold other content → **dedicated dataset** for Time Machine | vfs_fruit(8) |
| `smb.conf` defaults: `read only = yes`, `valid users` = anyone, `hosts allow` = all, `guest ok = no` → set `read only = no` and `valid users` explicitly | [smb.conf(5)](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html) |
| restic on Linux: a repository on, or data from, a CIFS share "is not recommended" → run restic on the host against ZFS paths; use SFTP/REST Server for any device-side restic | [restic docs](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html) |
| File History backs up to a network location; libraries + Desktop | [Microsoft](https://support.microsoft.com/en-us/windows/backup-and-restore-with-file-history-7bf065bf-f1ea-0a78-c1cf-7dcf51cc8bfc) |
| Immich: per-user libraries and optional storage quotas; album sync is one-way (phone deletions are not mirrored) | [Immich user management](https://docs.immich.app/administration/user-management), [mobile app](https://docs.immich.app/features/mobile-app) |
| `refquota` excludes snapshots and descendants; `quota` includes them → per-person limits are ZFS-side | [zfsprops(7)](https://openzfs.github.io/openzfs-docs/man/master/7/zfsprops.7.html) |
| Android's Google backup covers apps/app data, call history, contacts, settings, SMS; not locally saved files | [Android Help](https://support.google.com/android/answer/2819582?hl=en) |

## 5. Proposed design

```
Mac (Time Machine) ──SMB──► tank/clients/<person>-tm   ─┐
Windows (File History) ─SMB─► tank/clients/<person>-win ─┤  host-side restic ──► B2
Android (Syncthing, Send Only) ─► tank/clients/<person>-phone ─┤  (reads ZFS paths, not SMB)
Android (Immich app) ──► Immich library (already in Step 6.12.1) ─┘
```

- One Samba user and one dataset per share per person; `valid users` limited to that person; `hosts allow` limited to the LAN; never expose 445 (reach it only through Tailscale).
- `refquota` per dataset. No sizes are chosen here (A6).
- Time Machine share is its own dataset with `fruit:time_machine_max_size` set below the dataset `refquota`.
- Android Syncthing folders are **Send Only** on the phone. Synced folders are replicas, not backups (Syncthing FAQ, quoted in Step 6.12.1), so the history comes from the restic job and the weekly `vzdump`.
- Restic repos: one per person per dataset, reusing `/etc/restic-b2.env` conventions from Step 6.4.

## 6. Work (docs only — all gated on the ZFS pool existing and on owner approval)

1. **Design doc §14.4:** add the `clients` datasets. **§14.5:** replace the single `archive` Samba paragraph with a verified per-person config (parameters from §4; resolve A3 first).
2. **Design doc, new §14.11 "Client-device backups":** Mac, Windows and Android setup steps, plus the restore test for each. Promote to a phase doc later if wanted.
3. **Phase 6 Step 6.8.6:** widen Syncthing from documents-only to the chosen phone folders, Send Only (resolve A4 first). **Step 6.12.1:** add the host-side restic rows for the client datasets and the Syncthing folder.
4. **README:** pending-work list, a "Deviations from FUTO" row (Syncthing scope and the Immich app), phase/design cross-references, `Last updated` and a changelog row. Same for each edited guide file.
5. **Rollout order (owner first):** Mac Time Machine → Windows File History → Android → restic to B2 → restore test from a different machine, then family members one at a time.

## 7. Verification (per device, before calling it done)

- **Mac:** restore one file from Time Machine; confirm the backup survives a reboot of the server.
- **Windows:** restore a previous version of a file from File History.
- **Android:** a deleted file is still in the server copy's history (via restic), not just the replica.
- **Offsite:** `restic snapshots` and a restore from B2 using only the off-box key copy.

## 8. Not checked

- **Still needs the owner's hardware:** `apt policy samba` on the host (A3); the Syncthing-Fork permission behaviour on the phone (A4); a Time Machine test from outside the home (A5); desktop and phone data sizes and the pool's usable capacity (A6).
- **Samba in a container instead of on the host:** no Samba doc covers it. The [Proxmox LXC wiki](https://pve.proxmox.com/wiki/Linux_Container) says bind-mounted data cannot be snapshotted or quota-managed from inside the container, unprivileged containers may hit permission problems and cannot use ACLs, and `vzdump` does not back bind mounts up. CIFS in an unprivileged container is not documented. Host-side Samba stays the plan.
- **Alternatives to restic for a device-side tool:** [Kopia](https://kopia.io/docs/repositories/) lists filesystem, SFTP, WebDAV, B2, S3 and a repository server as backends, but I did not confirm its client OS support. [Borg](https://borgbackup.readthedocs.io/en/stable/usage/general.html) supports Linux/macOS/BSD; Windows only through Cygwin/WSL, so it is not a native Windows option. Restic's Windows support was not checked.
- **Google's phone backup:** [Android Help](https://support.google.com/android/answer/2819582?hl=en) confirms apps and app data, call history, contacts, settings and SMS/MMS; it does not mention files or downloads, so files are not part of it (inferred from the omission). No retention period is stated on that page.
- The exact contents of a full iPhone backup (not relevant to this owner's Android phone).
