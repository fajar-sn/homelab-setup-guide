# Step 7.6: Sync and Back Up with Syncthing (Android, Linux, Mac, Windows)

**Phase:** [Phase 7 — Storage & Device Backup](README.md) · **Previous:** [Step 7.5: Back Up a Windows PC with File History](05-back-windows-pc-file-history.md) · **Next:** [Step 7.7: Open Your Files from Any Device](07-open-files-from-any-device.md)  
**Created:** 2026-12-21 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Send the courier to every device, and make the storeroom keep the old copy whenever a delivery replaces or removes something.

The server side is the Syncthing you set up in [Phase 6 Step 6.8](../phase-6-core-services/08-syncthing.md#step-68-set-up-syncthing-file-sync), now storing on the pool (Step 7.1). This step adds devices and turns on versioning.

### 7.6.1: Turn On File Versioning on the Server

[Syncthing's versioning docs](https://docs.syncthing.net/users/versioning.html): Syncthing can archive "the old version of a file when it is deleted or replaced with a newer version from the cluster". The default is no versioning. Versioning is set per folder, per device, and **applies to changes received from other devices** — so it belongs on the **server**: when the laptop deletes a file, the server keeps the old copy.

For **each** folder on the server's Syncthing web UI (`http://192.168.6.101:8384`): **Edit → File Versioning → Staggered File Versioning** → set a **Maximum Age** (for example 365 days) → **Save**. Staggered versioning keeps more versions of recent changes and fewer of old ones; the exact intervals are in the docs above.

### 7.6.2: Android Phone

Use **Syncthing-Fork** — the official Syncthing Android app is discontinued (its repository was archived on 2024-12-03). Setup is in [Phase 6 Step 6.8.5](../phase-6-core-services/08-syncthing.md#685-connect-your-android-phone). For backup, share each phone folder you care about (for example `DCIM`, `Download`, `Documents`) with the folder type **Send Only** on the phone. Photos and videos also go to Immich through the Immich app (Phase 6 Step 6.5.5).

### 7.6.3: Linux Laptop

This is the Linux laptop's backup: there is no Time Machine for Linux, and restic's docs advise against keeping a backup repository on an SMB share.

1. Install Syncthing from your distribution's packages or [syncthing.net/downloads](https://syncthing.net/downloads/).
2. Start it as your own user. Most packages include a user service: `systemctl --user enable --now syncthing.service` (**not confirmed** for every distribution — Syncthing's docs cover autostart per platform).
3. Open its web UI (`http://127.0.0.1:8384`) → **Actions → Show ID** → copy the device ID.
4. On the server's web UI: **Add Remote Device** → paste the ID → name it `alice-laptop` → **Save**. Accept on the laptop.
5. On the laptop, **Add Folder** for each folder to back up (for example `~/Documents`, `~/Pictures`, `~/Projects`) → **Sharing**: tick the server → **Advanced → Folder Type: Send Only** → **Save**. On the server, accept it into `/data/alice-laptop/<folder>`.
6. Apply the same hardening as the phone ([Phase 6 Step 6.8.7](../phase-6-core-services/08-syncthing.md#687-harden-syncthing-no-global-discovery-fixed-server-address)): on the laptop, set the server's address to `tcp://192.168.6.101:22000` instead of `dynamic`.

What this covers: the folders you add, with history from the server's versioning (7.6.1) and the pool's snapshots (Step 7.2), plus the offsite copy (Step 7.9). It does **not** back up the whole system — reinstall Linux, then let Syncthing bring the folders back.

### 7.6.4: Mac and Windows (Optional Sync)

For files you want **the same on several devices** (not for backup — Time Machine and File History do that), install a Syncthing wrapper listed under "Integrations" on [syncthing.net/downloads](https://syncthing.net/downloads/): **syncthing-macos** on the Mac, **SyncTrayzor** or **Syncthing Windows Setup** on Windows. Pair it with the server as in 7.6.3, but use **Send & Receive** for folders you edit on more than one device.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-7-storage-device-backup.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
