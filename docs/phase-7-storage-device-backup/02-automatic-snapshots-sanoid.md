# Step 7.2: Automatic Snapshots with sanoid

**Phase:** [Phase 7 — Storage & Device Backup](README.md) · **Previous:** [Step 7.1: Prepare the Datasets](01-prepare-datasets.md) · **Next:** [Step 7.3: Samba Shares on the Host](03-samba-shares-host.md)  
**Created:** 2026-12-21 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Hire the photographer: every 15 minutes it checks the schedule, takes the photos that are due and throws away the ones past their keep date.

[sanoid](https://github.com/jimsalterjrs/sanoid) is a "policy-driven ZFS snapshot management" tool ([Debian package description](https://packages.debian.org/trixie/sanoid)). Debian 13 — which Proxmox VE 9 is built on — ships version 2.2.0-2.

### 7.2.1: Install

```bash
apt update && apt install sanoid
```

The package ships a systemd timer. Its `README.Debian` says the timer (and a cron job for non-systemd systems) "will both run sanoid in cron mode every 15 minutes". Check the timer is on:

```bash
systemctl status sanoid.timer        # expect: active (waiting)
systemctl enable --now sanoid.timer  # only if it was not active
```

Whether the timer is enabled right after install is **not confirmed** — that is why the check is here.

### 7.2.2: Write the Policy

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

### 7.2.3: How to Get a File Back from a Snapshot

Every dataset has a `.zfs/snapshot` directory with one read-only folder per snapshot. It is hidden from directory listings by default (`snapdir` default `hidden`, per [`zfsprops(7)`](https://openzfs.github.io/openzfs-docs/man/master/7/zfsprops.7.html)) but you can still go into it by name:

```bash
ls /tank/syncthing/.zfs/snapshot/
cp -a "/tank/syncthing/.zfs/snapshot/autosnap_2026-12-21_10:00:00_hourly/alice-laptop/Documents/taxes-2026.pdf" /tank/syncthing/alice-laptop/Documents/
```

Prefer copying a file back over `zfs rollback`: a rollback throws away everything written after that snapshot.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-7-storage-device-backup.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
