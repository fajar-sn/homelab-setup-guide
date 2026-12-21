# Step 2.1: Create Installation Media

**Phase:** [Phase 2 — OPNsense Installation](README.md) · **Next:** [Step 2.2: Boot the Installer & Install OPNsense](02-boot-installer-install-opnsense.md)  
**Created:** 2026-09-27 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Copy the router's operating system onto a USB stick and check its fingerprint (checksum), so you know nobody changed it on the way.

## 2.1.1: Download the OPNsense Image

1. Go to **opnsense.org** → **Downloads**
2. Select:
   - **Architecture:** `amd64`
   - **Image type:** `dvd` (easiest for USB-write + install) or `nano` (if you want a pre-configured, no-install image on flash media)
   - **Mirror:** pick the nearest one
3. Download both the `.img.bz2` and its `.sig`/checksum file

## 2.1.2: Verify the Download

```bash
# Verify checksum matches the published value before writing to USB
sha256sum OPNsense-*.img.bz2
```

> **Why:** A corrupted or tampered installer image is a bad thing to boot a router from. Don't skip this.

## 2.1.3: Decompress and Write to USB

```bash
bzip2 -d OPNsense-*.img.bz2
```

**macOS:**
```bash
diskutil list                # find your USB drive, e.g. /dev/disk4
diskutil unmountDisk /dev/disk4
sudo dd if=OPNsense-*.img of=/dev/rdisk4 bs=64k
```

**Linux:**
```bash
lsblk                         # find your USB drive, e.g. /dev/sdX
sudo dd if=OPNsense-*.img of=/dev/sdX bs=16k status=progress
```

> ⚠️ **Double-check the target device.** `dd` overwrites without confirmation — pointing it at the wrong disk destroys data.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-2-opnsense-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
