# Step 7.1: Prepare the Datasets

**Phase:** [Phase 7 — Storage & Device Backup](README.md) · **Next:** [Step 7.2: Automatic Snapshots with sanoid](02-automatic-snapshots-sanoid.md)  
**Created:** 2026-12-21 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Make one locker per person per device on the pool, plus one for the courier's deliveries.

The pool and its first datasets come from the [design doc §14.1–§14.4](../homelab-setup-guide.md#14-hdd-migration-plan). Do those first — this step only adds the ones this phase needs. Replace `alice` with each person's name; repeat per family member.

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

**Give the Syncthing container the dataset.** Syncthing runs in Docker inside CT101 and keeps its files in `/opt/syncthing/data` ([Phase 6 Step 6.8.1](../phase-6-core-services/08-syncthing.md#681-create-docker-compose-for-syncthing)). Bind-mount the dataset there (CT101 already uses `mp0` for Vaultwarden, so this is `mp1`):

```bash
# On the Proxmox host. Stop Syncthing in CT101 first: cd /opt/syncthing && docker compose stop
# If /opt/syncthing/data already has files, copy them to /tank/syncthing first (rsync -a), then mount.
pct set 101 -mp1 /tank/syncthing,mp=/opt/syncthing/data
chown -R 101000:101000 /tank/syncthing
pct reboot 101
```

> **Why `101000`:** CT101 is unprivileged, so user 1000 inside it (the `PUID=1000` in the Syncthing compose) is a different number on the host. Proxmox's default mapping adds 100000 — **not confirmed** for your host; check `cat /etc/subuid` (a line like `root:100000:65536` means user 1000 inside is 101000 outside). The [Proxmox Linux Container wiki](https://pve.proxmox.com/wiki/Linux_Container) warns of exactly these permission problems with bind mounts, and says bind-mount contents are **not** in `vzdump` backups — Step 7.9 covers them instead.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-7-storage-device-backup.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
