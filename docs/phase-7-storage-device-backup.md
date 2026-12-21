# Homelab Setup Guide — Phase 7
## Storage & Device Backup

**Target:** Turn the ZFS pool into the home's file store and backup target — automatic snapshots, Samba shares, backups of every device (Mac, Windows, Linux, Android), file access from anywhere over Tailscale, and an offsite copy in Backblaze B2
**Timeframe:** Day 3–4 (3–5 hours, plus the first full backup of each device, which can run overnight)
**Prerequisite:** [Phase 6 — Core Services](phase-6-core-services.md) complete (Syncthing, Immich and the restic → B2 setup exist); [Phase 2 Step 2.7](phase-2-opnsense-installation.md#step-27-remote-access-via-tailscale-opnsense-subnet-router) done (Tailscale on OPNsense and on your devices); the ZFS pool `tank` created — [design doc §14.1–§14.4](homelab-setup-guide.md#14-hdd-migration-plan) (pre-flight, burn-in, pool, datasets)
**Outcome:** Every device backs up to the pool on its own; deleted or damaged files can be restored from snapshots or file versions; the shares open in each device's own file manager at home and away; the device backups also exist in B2
**Next:** [Phase 8 — Remote Access via Tailscale](phase-8-remote-access.md)
**Created:** 2026-12-21 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> **Status: draft.** Written from official documentation (sources are linked in each step) but **not yet run end-to-end** on this hardware. Lines marked **not confirmed** are the ones to check when you do it. The reasoning and the options that were rejected are in [`docs/plans/2026-11-02-19-08-plan-client-device-backup.md`](plans/2026-11-02-19-08-plan-client-device-backup.md) §9.

---

## Table of Contents

1. [Phase 7 Overview](#phase-7-overview)
2. [Prepare the Datasets](#step-71-prepare-the-datasets)
3. [Automatic Snapshots with sanoid](#step-72-automatic-snapshots-with-sanoid)
4. [Samba Shares on the Host](#step-73-samba-shares-on-the-host)
5. [Back Up a Mac with Time Machine](#step-74-back-up-a-mac-with-time-machine)
6. [Back Up a Windows PC with File History](#step-75-back-up-a-windows-pc-with-file-history)
7. [Sync and Back Up with Syncthing (Android, Linux, Mac, Windows)](#step-76-sync-and-back-up-with-syncthing-android-linux-mac-windows)
8. [Open Your Files from Any Device](#step-77-open-your-files-from-any-device)
9. [Optional: Web Browser Access with FileBrowser Quantum](#step-78-optional-web-browser-access-with-filebrowser-quantum)
10. [Offsite Copy to Backblaze B2](#step-79-offsite-copy-to-backblaze-b2)
11. [Restore Tests](#step-710-restore-tests)
12. [Testing & Verification Checklist](#testing--verification-checklist)
13. [Troubleshooting](#troubleshooting)
14. [Next Steps](#next-steps)

---

## Phase 7 Overview

### The Story in Plain Words

*New to IT? Read this first. Each step below also opens with an "In plain words" line. For single terms, see the [Plain-Language Glossary](../README.md#plain-language-glossary).*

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

FUTO serves Samba from the host and uses Syncthing to replace Google Drive — this phase does the same. It goes further in three places, recorded in README's [Deviations from FUTO](../README.md#deviations-from-futo): **automatic snapshots** (FUTO names snapshots as a reason to use ZFS but sets none up: "Snapshots That Actually Work (although I'm not getting into that here)"), **Time Machine and File History shares** (FUTO has no laptop or desktop backup), and the **optional web browser** (FUTO has none; it opens the Samba share in a file manager app over the VPN).

---

## Step 7.1: Prepare the Datasets

> 💬 **In plain words:** Make one locker per person per device on the pool, plus one for the courier's deliveries.

The pool and its first datasets come from the [design doc §14.1–§14.4](homelab-setup-guide.md#14-hdd-migration-plan). Do those first — this step only adds the ones this phase needs. Replace `alice` with each person's name; repeat per family member.

```bash
# On the Proxmox host (192.168.6.10)
zfs create tank/clients
zfs create tank/clients/alice-tm      # Mac Time Machine — nothing else may live here
zfs create tank/clients/alice-win     # Windows File History
zfs create tank/syncthing             # Syncthing's data folder (phone, Linux laptop, other synced folders)
zfs list -r tank
```

**Limit each person's space** so one device cannot fill the pool. [`zfsprops(7)`](https://openzfs.github.io/openzfs-docs/man/master/7/zfsprops.7.html) has `refquota` (does not count snapshots) and `quota` (counts snapshots and child datasets). The sizes are yours to choose — measure each device's data first:

```bash
zfs set refquota=1T tank/clients/alice-tm     # example size only
zfs set refquota=500G tank/clients/alice-win  # example size only
```

**Give the Syncthing container the dataset.** Syncthing runs in Docker inside CT101 and keeps its files in `/opt/syncthing/data` ([Phase 6 Step 6.8.1](phase-6-core-services.md#681-create-docker-compose-for-syncthing)). Bind-mount the dataset there (CT101 already uses `mp0` for Vaultwarden, so this is `mp1`):

```bash
# On the Proxmox host. Stop Syncthing in CT101 first: cd /opt/syncthing && docker compose stop
# If /opt/syncthing/data already has files, copy them to /tank/syncthing first (rsync -a), then mount.
pct set 101 -mp1 /tank/syncthing,mp=/opt/syncthing/data
chown -R 101000:101000 /tank/syncthing
pct reboot 101
```

> **Why `101000`:** CT101 is unprivileged, so user 1000 inside it (the `PUID=1000` in the Syncthing compose) is a different number on the host. Proxmox's default mapping adds 100000 — **not confirmed** for your host; check `cat /etc/subuid` (a line like `root:100000:65536` means user 1000 inside is 101000 outside). The [Proxmox Linux Container wiki](https://pve.proxmox.com/wiki/Linux_Container) warns of exactly these permission problems with bind mounts, and says bind-mount contents are **not** in `vzdump` backups — Step 7.9 covers them instead.

---

## Step 7.2: Automatic Snapshots with sanoid

> 💬 **In plain words:** Hire the photographer: every 15 minutes it checks the schedule, takes the photos that are due and throws away the ones past their keep date.

[sanoid](https://github.com/jimsalterjrs/sanoid) is a "policy-driven ZFS snapshot management" tool ([Debian package description](https://packages.debian.org/trixie/sanoid)). Debian 13 — which Proxmox VE 9 is built on — ships version 2.2.0-2.

#### 7.2.1: Install

```bash
apt update && apt install sanoid
```

The package ships a systemd timer. Its `README.Debian` says the timer (and a cron job for non-systemd systems) "will both run sanoid in cron mode every 15 minutes". Check the timer is on:

```bash
systemctl status sanoid.timer        # expect: active (waiting)
systemctl enable --now sanoid.timer  # only if it was not active
```

Whether the timer is enabled right after install is **not confirmed** — that is why the check is here.

#### 7.2.2: Write the Policy

sanoid reads `/etc/sanoid/sanoid.conf` (its own `sanoid.defaults.conf` is not meant to be edited). The format below follows the example in sanoid's README: one block per dataset pointing at a template, and templates at the bottom.

```bash
cat > /etc/sanoid/sanoid.conf << 'EOF'
[tank/syncthing]
	use_template = files
[tank/archive]
	use_template = files
[tank/clients]
	use_template = devicebackup
	recursive = yes
	process_children_only = yes

#############################
# templates below this line #
#############################

[template_files]
	frequently = 0
	hourly = 24
	daily = 30
	monthly = 6
	yearly = 0
	autosnap = yes
	autoprune = yes

[template_devicebackup]
	frequently = 0
	hourly = 0
	daily = 14
	monthly = 0
	yearly = 0
	autosnap = yes
	autoprune = yes
EOF
```

- **`files`** — the shared folders people edit: a day of hourly photos, a month of dailies, six monthlies.
- **`devicebackup`** — Time Machine and File History already keep their own version history inside their backup, so the server only needs a short safety net in case the backup itself is damaged or deleted. Two weeks of dailies keeps the extra space small (opinion — raise it if you have room).
- `recursive = yes` with `process_children_only = yes` applies the template to every `tank/clients/<person>-…` dataset but not to `tank/clients` itself (that is what the README example says these two lines do).
- Add other datasets (for example `tank/immich`, `tank/vaultwarden`) the same way when you want them covered.

Test without changing anything, then for real:

```bash
sanoid --cron --readonly --verbose   # --readonly: "Skip creation/deletion of snapshots (Simulate)"
sanoid --cron --verbose
zfs list -t snapshot -r tank | head
```

Snapshot names look like `tank/syncthing@autosnap_2026-12-21_10:00:00_hourly`.

#### 7.2.3: How to Get a File Back from a Snapshot

Every dataset has a `.zfs/snapshot` directory with one read-only folder per snapshot. It is hidden from directory listings by default (`snapdir` default `hidden`, per [`zfsprops(7)`](https://openzfs.github.io/openzfs-docs/man/master/7/zfsprops.7.html)) but you can still go into it by name:

```bash
ls /tank/syncthing/.zfs/snapshot/
cp -a "/tank/syncthing/.zfs/snapshot/autosnap_2026-12-21_10:00:00_hourly/alice-laptop/Documents/taxes-2026.pdf" /tank/syncthing/alice-laptop/Documents/
```

Prefer copying a file back over `zfs rollback`: a rollback throws away everything written after that snapshot.

---

## Step 7.3: Samba Shares on the Host

> 💬 **In plain words:** Put a lock on each locker, and give each person a key that only opens their own.

Samba runs on the Proxmox host, next to the pool — the same place FUTO runs it ("Step 6: Setting Up Samba to Share ZFS Pool Directories"). Debian 13 ships Samba 4.22.11 ([packages.debian.org](https://packages.debian.org/trixie/samba)), new enough for Time Machine (needs 4.8+) and past the 4.22.6 fix that makes the old `fruit:posix_rename = yes` workaround unnecessary ([Samba wiki](https://wiki.samba.org/index.php/Configure_Samba_to_Work_Better_with_Mac_OS_X)).

> **Never expose Samba (port 445) to the internet.** It is reachable from home and over Tailscale only. There are no port forwards in this guide, and the CGNAT setup would block them anyway.

#### 7.3.1: Install and Back Up the Default Config

```bash
apt install samba
apt policy samba                     # confirm the version
cp /etc/samba/smb.conf /etc/samba/smb.conf.orig
```

#### 7.3.2: One User per Person

Samba logins map to Linux users on the host. Make each one a user that cannot log in to a shell, then give it a Samba password (use a long, unique one and keep it in your password manager):

```bash
useradd --no-create-home --shell /usr/sbin/nologin alice
smbpasswd -a alice
chown alice:alice /tank/clients/alice-tm /tank/clients/alice-win
chmod 700 /tank/clients/alice-tm /tank/clients/alice-win
```

#### 7.3.3: The Configuration

Replace the file with the block below (one `[<person>-tm]` and `[<person>-win]` pair per person). Every parameter is from [`smb.conf(5)`](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html), [`vfs_fruit(8)`](https://www.samba.org/samba/docs/current/man-html/vfs_fruit.8.html) or the [Samba wiki's Mac page](https://wiki.samba.org/index.php/Configure_Samba_to_Work_Better_with_Mac_OS_X):

```bash
cat > /etc/samba/smb.conf << 'EOF'
[global]
   workgroup = HOME
   server string = homelab
   security = user
   min protocol = SMB2
   # Home LAN, server subnet, and Tailscale addresses (see the note below)
   hosts allow = 127.0.0.1 192.168.5.0/24 192.168.6.0/24 100.64.0.0/10
   hosts deny = 0.0.0.0/0
   # Apple support for every share (wiki: set in [global]; a share-level "vfs objects" REPLACES this)
   vfs objects = catia fruit streams_xattr
   fruit:metadata = stream
   load printers = no
   disable spoolss = yes

[alice-tm]
   comment = Time Machine - alice
   path = /tank/clients/alice-tm
   valid users = alice
   read only = no
   fruit:time machine = yes
   fruit:time machine max size = 900G

[alice-win]
   comment = File History - alice
   path = /tank/clients/alice-win
   valid users = alice
   read only = no

[files]
   comment = Synced files (read-only view)
   path = /tank/syncthing
   valid users = alice
   read only = yes

[archive]
   comment = Archive
   path = /tank/archive
   valid users = alice
   read only = no
   invalid users = root
EOF
testparm -s          # must report no errors
systemctl restart smbd
```

What the lines do (defaults from `smb.conf(5)`):
- **`valid users`** — the default is that *anyone* with a login may connect, so set it on every share.
- **`read only = no`** — the default is `yes`, which would block every backup.
- **`guest ok`** is `no` by default and stays that way: no password-less access.
- **`hosts allow`** — the default allows every address. `100.64.0.0/10` is Tailscale's address range: whether your devices' traffic reaches the host from their Tailscale address or from OPNsense's own `192.168.6.1` (the subnet router translating it) is **not confirmed** for the OPNsense plugin, so both are allowed. Only devices in your tailnet can use a `100.64.0.0/10` address.
- **`fruit:time machine = yes`** — advertises Time Machine support to Macs (`vfs_fruit(8)`). Setting it also turns on durable handles and turns off kernel oplocks, kernel share modes and POSIX locking for that share.
- **`fruit:time machine max size`** — caps the size the Mac sees. `vfs_fruit(8)` calls it an approximation that only counts Time Machine sparsebundles, which is why `alice-tm` is its own dataset with nothing else in it. Set it a little below the dataset's `refquota`.
- **`[files]` is read-only.** Syncthing owns those files; a second writer over Samba could fight with it. Read access works because Syncthing writes ordinary readable files — **not confirmed** for every file; if a folder shows "permission denied", see Troubleshooting.
- FUTO's share also sets `map to guest = bad user`; this guide leaves the default (`Never`), so a wrong username is refused rather than considered for guest access.

> **No Bonjour/mDNS needed.** `vfs_fruit(8)` says Time Machine shares are registered with mDNS "in case Samba is built with mDNS support"; the Samba wiki's own instructions connect by address (`smb://User@Server`). This guide connects by IP, so it does not depend on discovery — which also does not cross Tailscale.

---

## Step 7.4: Back Up a Mac with Time Machine

> 💬 **In plain words:** Tell the Mac's built-in packer where its locker is. From then on it packs up by itself.

Apple supports Time Machine on a shared network folder ([Apple Support — Back up to a shared folder](https://support.apple.com/guide/mac-help/back-up-to-a-shared-folder-mchl31533145/mac)).

1. **Finder → Go → Connect to Server** (⌘K) → `smb://192.168.6.10/alice-tm` → **Connect** → log in as `alice` with the Samba password → tick **Remember this password in my keychain**.
2. **System Settings → General → Time Machine → Add Backup Disk** → choose **alice-tm** → **Set Up Disk** → turn on **Encrypt backup** if you want the backup encrypted on the pool (the pool itself is not encrypted — design doc decision D-03).
3. Let the first backup finish on home Wi-Fi or a cable. It copies the whole Mac and can take hours.

**If the share does not appear in the list** (the list relies on discovery, which this guide does not set up): add it from Terminal instead. `tmutil(8)` says `setdestination` takes an SMB URL `protocol://user[:pass]@host/share`, and that `-p` asks for the password "at a non-echoing interactive prompt" instead of putting it on the command line:

```bash
sudo tmutil setdestination -a -p smb://alice@192.168.6.10/alice-tm
tmutil destinationinfo
```

> **Away from home:** the Mac can reach the same address through Tailscale, because OPNsense routes `192.168.6.0/24`. Whether Time Machine backs up reliably over Tailscale is **not confirmed** — Apple and Tailscale document neither. Test it once from outside the home before counting on it.

---

## Step 7.5: Back Up a Windows PC with File History

> 💬 **In plain words:** Tell the PC's built-in packer where its locker is.

File History saves copies of your libraries, Desktop and other folders to a drive or network location ([Microsoft Support — Backup and Restore with File History](https://support.microsoft.com/en-us/windows/backup-and-restore-with-file-history-7bf065bf-f1ea-0a78-c1cf-7dcf51cc8bfc)). It backs up **files only, not Windows itself**: Microsoft lists the old system-image tool as deprecated ([deprecated features](https://learn.microsoft.com/en-us/windows/whats-new/deprecated-features)). If you need to rebuild the whole PC, reinstall Windows and restore your files.

1. **File Explorer** → address bar → `\\192.168.6.10\alice-win` → enter `alice` and the Samba password → tick **Remember my credentials**.
2. **Control Panel → System and Security → File History → Select drive → Add network location** → `\\192.168.6.10\alice-win` → **OK** → **Turn on**.
3. **Advanced settings** — set how often it saves copies and how long it keeps them.

The exact menu names differ between Windows versions (**not confirmed** for the newest builds). If Settings does not show File History, it is still in Control Panel.

---

## Step 7.6: Sync and Back Up with Syncthing (Android, Linux, Mac, Windows)

> 💬 **In plain words:** Send the courier to every device, and make the storeroom keep the old copy whenever a delivery replaces or removes something.

The server side is the Syncthing you set up in [Phase 6 Step 6.8](phase-6-core-services.md#step-68-set-up-syncthing-file-sync), now storing on the pool (Step 7.1). This step adds devices and turns on versioning.

#### 7.6.1: Turn On File Versioning on the Server

[Syncthing's versioning docs](https://docs.syncthing.net/users/versioning.html): Syncthing can archive "the old version of a file when it is deleted or replaced with a newer version from the cluster". The default is no versioning. Versioning is set per folder, per device, and **applies to changes received from other devices** — so it belongs on the **server**: when the laptop deletes a file, the server keeps the old copy.

For **each** folder on the server's Syncthing web UI (`http://192.168.6.101:8384`): **Edit → File Versioning → Staggered File Versioning** → set a **Maximum Age** (for example 365 days) → **Save**. Staggered versioning keeps more versions of recent changes and fewer of old ones; the exact intervals are in the docs above.

#### 7.6.2: Android Phone

Use **Syncthing-Fork** — the official Syncthing Android app is discontinued (its repository was archived on 2024-12-03). Setup is in [Phase 6 Step 6.8.5](phase-6-core-services.md#685-connect-your-android-phone). For backup, share each phone folder you care about (for example `DCIM`, `Download`, `Documents`) with the folder type **Send Only** on the phone. Photos and videos also go to Immich through the Immich app (Phase 6 Step 6.5.5).

#### 7.6.3: Linux Laptop

This is the Linux laptop's backup: there is no Time Machine for Linux, and restic's docs advise against keeping a backup repository on an SMB share.

1. Install Syncthing from your distribution's packages or [syncthing.net/downloads](https://syncthing.net/downloads/).
2. Start it as your own user. Most packages include a user service: `systemctl --user enable --now syncthing.service` (**not confirmed** for every distribution — Syncthing's docs cover autostart per platform).
3. Open its web UI (`http://127.0.0.1:8384`) → **Actions → Show ID** → copy the device ID.
4. On the server's web UI: **Add Remote Device** → paste the ID → name it `alice-laptop` → **Save**. Accept on the laptop.
5. On the laptop, **Add Folder** for each folder to back up (for example `~/Documents`, `~/Pictures`, `~/Projects`) → **Sharing**: tick the server → **Advanced → Folder Type: Send Only** → **Save**. On the server, accept it into `/data/alice-laptop/<folder>`.
6. Apply the same hardening as the phone ([Phase 6 Step 6.8.7](phase-6-core-services.md#687-harden-syncthing-no-global-discovery-fixed-server-address)): on the laptop, set the server's address to `tcp://192.168.6.101:22000` instead of `dynamic`.

What this covers: the folders you add, with history from the server's versioning (7.6.1) and the pool's snapshots (Step 7.2), plus the offsite copy (Step 7.9). It does **not** back up the whole system — reinstall Linux, then let Syncthing bring the folders back.

#### 7.6.4: Mac and Windows (Optional Sync)

For files you want **the same on several devices** (not for backup — Time Machine and File History do that), install a Syncthing wrapper listed under "Integrations" on [syncthing.net/downloads](https://syncthing.net/downloads/): **syncthing-macos** on the Mac, **SyncTrayzor** or **Syncthing Windows Setup** on Windows. Pair it with the server as in 7.6.3, but use **Send & Receive** for folders you edit on more than one device.

---

## Step 7.7: Open Your Files from Any Device

> 💬 **In plain words:** Open the storeroom from the file browser you already use — at home, or away through the tunnel.

The shares open in each device's own file manager. Away from home, the same addresses work once Tailscale is on, because OPNsense routes `192.168.6.0/24` to your devices (Phase 2 Step 2.7.6). This is how FUTO does remote file access too ("Accessing Your Samba Share from Any Device").

| Device | How |
|---|---|
| **Mac** | Finder → **Go → Connect to Server** → `smb://192.168.6.10/files` (or `archive`) |
| **Windows** | File Explorer → `\\192.168.6.10\files` → right-click → **Map network drive** to keep it |
| **Linux** | File manager → **Other Locations** / **Connect to Server** → `smb://192.168.6.10/files` (menu names vary by desktop) |
| **Android** | A file manager app that supports SMB → add server `192.168.6.10`, user `alice`. FUTO uses OwlFiles; any app with SMB2/3 support should work (**not confirmed** for specific apps) |

---

## Step 7.8: Optional: Web Browser Access with FileBrowser Quantum

> 💬 **In plain words:** An optional web window into the storeroom, for previews and a phone-friendly page. Skip it if the file browser from Step 7.7 is enough.

Install this only if you want thumbnails, a web page that works on any of your devices without an app, or share links for people on your tailnet. It is an **addition to FUTO** (FUTO has no web file browser) — if you install it, add it to README's Deviations table.

**Which one:** [FileBrowser Quantum](https://github.com/gtsteffaniak/filebrowser) (Apache-2.0; "This repo will always be free and open-source"). Do **not** use the original FileBrowser: its README says it was archived on 2026-09-01 with "no further releases, bug fixes, or security fixes". Alternatives that were compared and why they were not picked are in the plan doc §9.3.

**Guardrails:**
- **Stable release only** — pin a `-stable` tag of the `gtstef/filebrowser` image, not the beta series (the 2.2.x beta notes list security fixes, including one rated high).
- **Tailscale only** — route it through Traefik as `files.yourdomain.com` the same way as other services: an OPNsense override plus `/opt/traefik/config/files.yml` on CT100 ([Phase 6 Step 6.11.4](phase-6-core-services.md#6114-how-to-add-a-future-service)), with the port from its docs; never publish it.
- **2FA on** for every user — Quantum supports "password + 2FA" and OIDC.
- **Mount the data read-only first** (`/opt/syncthing/data:/srv:ro` inside CT101), so it cannot change what Syncthing owns; give write access only to folders that need it.
- **Measure its memory** after a day of use. Its own comparison table says 512 MB minimum — not measured here.

The config file (`config.yaml`), the port and the login setup are in the project's docs ([filebrowserquantum.com](https://filebrowserquantum.com/)); they are **not reproduced here** because they were not tested for this guide.

---

## Step 7.9: Offsite Copy to Backblaze B2

> 💬 **In plain words:** Every night, a sealed and locked copy of the lockers goes to a storage unit in another city.

The device data lives on the host's pool, so the host runs its own restic job, reading the ZFS paths directly — restic's docs say a repository on, or data from, a CIFS (SMB) share "is not recommended" ([restic — Preparing a new repository](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html)). This mirrors the B2 setup in [Phase 6 Step 6.4](phase-6-core-services.md#step-64-set-up-backblaze-b2-backup-for-vaultwarden) and [Step 6.13.1](phase-6-core-services.md#6131-automated-backups-to-backblaze-b2-restic).

#### 7.9.1: Install restic and Credentials on the Host

```bash
apt install restic     # Debian 13 ships restic 0.18.0
```

Create `/etc/restic-b2.env` on the **host** the same way as in Phase 6 Step 6.4.5 (the CT101 file is inside the container and the host cannot read it). A separate B2 application key for the host, limited to the same bucket, means one leaked key does not expose both (opinion). Keep the off-box copy of the restic password, as Step 6.4.5 says.

```bash
chmod 600 /etc/restic-b2.env
source /etc/restic-b2.env && restic -r b2:homelab-backups:/clients init   # one time
```

#### 7.9.2: Back Up from a Snapshot

A Time Machine sparsebundle or a Syncthing folder can be half-written at any moment. Backing up a ZFS snapshot instead of the live folder gives restic a frozen, consistent view:

```bash
cat > /usr/local/sbin/clients-to-b2.sh << 'SCRIPT'
#!/bin/bash
set -euo pipefail
source /etc/restic-b2.env
REPO="b2:homelab-backups:/clients"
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

## Step 7.10: Restore Tests

> 💬 **In plain words:** A backup you have never restored is only a hope. Take one file back from each device's backup.

| Device | Test |
|---|---|
| **Mac** | Delete a test file → Time Machine (menu bar) → **Browse Time Machine Backups** → restore it |
| **Windows** | Right-click a test file → **Restore previous versions** (or File History → **Restore personal files**) |
| **Linux / Android** | Delete a test file on the device → find the old copy on the server in the folder's `.stversions` directory ([versioning docs](https://docs.syncthing.net/users/versioning.html)) or in a snapshot (Step 7.2.3) |
| **Snapshots** | `ls /tank/syncthing/.zfs/snapshot/` shows hourly and daily snapshots after a day |
| **Offsite** | `restic -r b2:homelab-backups:/clients snapshots`, then restore one file to `/tmp/restore-test` — using the **off-box** copy of the password, not the one on the host |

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

**[Phase 8 — Remote Access via Tailscale](phase-8-remote-access.md):** check that every service works away from home, test family access, and set the access rules (ACLs). If family members will use their own shares, add them to the ACL's allowed ports for the Proxmox host (`192.168.6.10:445`) — the baseline ACL in Phase 8 only lets family reach DNS and the web proxy.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Created as a draft from the client-device backup plan (§9): datasets, sanoid snapshots, per-person Samba shares, Time Machine, File History, Syncthing for Android and Linux with server-side versioning, file access over Tailscale, optional FileBrowser Quantum, host-side restic to B2 from ZFS snapshots, restore tests. Inserted as Phase 7; Remote Access moved to Phase 8. |
| 2026-12-21 | Links into Phase 6 renumbered after it gained Step 6.10 (Obsidian in the browser): "how to add a future service" is now Step 6.11.4, the restic backups Step 6.13.1. |
| 2026-12-21 | Step 7.8: the FileBrowser Quantum Traefik note names the per-service route file `files.yml`. |
