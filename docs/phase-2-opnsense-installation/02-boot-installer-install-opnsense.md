# Step 2.2: Boot the Installer & Install OPNsense

**Phase:** [Phase 2 — OPNsense Installation](README.md) · **Previous:** [Step 2.1: Create Installation Media](01-create-installation-media.md) · **Next:** [Step 2.3: Assign Interfaces (WAN / LAN)](03-assign-interfaces.md)  
**Created:** 2026-09-27 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Start the router box from the USB stick and install OPNsense on its own disk. The guard moves into the security post.

## 2.2.1: Boot from USB

1. Insert the USB drive into the OPNsense box
2. Power on, enter the boot menu (usually `Esc`, `F#`, or `Del` within the first few seconds)
3. Select the USB drive as the boot device

## 2.2.2: Log Into the Live Environment

At the login prompt:

```
login: installer
password: opnsense
```

Skip the **OPNsense Importer** prompt (that's only for restoring a config backup).

## 2.2.3: Run Through the Installer Menu

```
1. Keymap selection       → default is fine unless you use a non-US layout
2. Install (UFS | ZFS)    → choose ZFS (recommended — more reliable, supports snapshots)
3. Partitioning (ZFS)     → default stripe (single disk)
4. Disk selection         → choose your target disk (e.g. da0, nvd0, ada0)
5. Last chance confirm    → Yes (this ERASES the selected disk)
6. Swap configuration     → Yes
7. Root password          → set a strong password now (don't leave the default)
8. Complete install       → reboot when prompted, remove the USB drive
```

> **Save the root password immediately** — it also gates the web GUI in the next step.

Source for this sequence: [OPNsense — Initial Installation & Configuration](https://docs.opnsense.org/manual/install.html).

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-2-opnsense-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
