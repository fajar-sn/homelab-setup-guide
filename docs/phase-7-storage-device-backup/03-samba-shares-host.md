# Step 7.3: Samba Shares on the Host

**Phase:** [Phase 7 — Storage & Device Backup](README.md) · **Previous:** [Step 7.2: Automatic Snapshots with sanoid](02-automatic-snapshots-sanoid.md) · **Next:** [Step 7.4: Back Up a Mac with Time Machine](04-back-mac-time-machine.md)  
**Created:** 2026-12-21 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Put a lock on each locker, and give each person a key that only opens their own.

Samba runs on the Proxmox host, next to the pool — the same place FUTO runs it ("Step 6: Setting Up Samba to Share ZFS Pool Directories"). Debian 13 ships Samba 4.22.11 ([packages.debian.org](https://packages.debian.org/trixie/samba)), new enough for Time Machine (needs 4.8+) and past the 4.22.6 fix that makes the old `fruit:posix_rename = yes` workaround unnecessary ([Samba wiki](https://wiki.samba.org/index.php/Configure_Samba_to_Work_Better_with_Mac_OS_X)).

> **Never expose Samba (port 445) to the internet.** It is reachable from home and over Tailscale only. There are no port forwards in this guide, and the CGNAT setup would block them anyway.

### 7.3.1: Install and Back Up the Default Config

```bash
apt install samba
apt policy samba                     # confirm the version
cp /etc/samba/smb.conf /etc/samba/smb.conf.orig
```

### 7.3.2: One User per Person

Samba logins map to Linux users on the host. Make each one a user that cannot log in to a shell, then give it a Samba password (use a long, unique one and keep it in your password manager):

```bash
useradd --no-create-home --shell /usr/sbin/nologin alice
smbpasswd -a alice
chown alice:alice /tank/clients/alice-tm /tank/clients/alice-win
chmod 700 /tank/clients/alice-tm /tank/clients/alice-win
```

### 7.3.3: The Configuration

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

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-7-storage-device-backup.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
