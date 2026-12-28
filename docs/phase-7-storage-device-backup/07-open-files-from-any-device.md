# Step 7.7: Open Your Files from Any Device

**Phase:** [Phase 7 — Storage & Device Backup](README.md) · **Previous:** [Step 7.6: Sync and Back Up with Syncthing (Android, Linux, Mac, Windows)](06-sync-back-syncthing.md) · **Next:** [Step 7.8: Optional: Web Browser Access with FileBrowser Quantum](08-optional-web-browser-access-filebrowser.md)  
**Created:** 2026-12-21 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Open the storeroom from the file browser you already use — at home, or away through the tunnel.

The shares open in each device's own file manager. Away from home, the same addresses work once Tailscale is on, because OPNsense routes `192.168.6.0/24` to your devices (Phase 2 Step 2.7.6). This is how FUTO does remote file access too ("Accessing Your Samba Share from Any Device").

| Device | How |
|---|---|
| **Mac** | Finder → **Go → Connect to Server** → `smb://192.168.6.10/files` (or `archive`) |
| **Windows** | File Explorer → `\\192.168.6.10\files` → right-click → **Map network drive** to keep it |
| **Linux** | File manager → **Other Locations** / **Connect to Server** → `smb://192.168.6.10/files` (menu names vary by desktop) |
| **Android** | A file manager app that supports SMB → add server `192.168.6.10`, user `alice`. FUTO uses OwlFiles; any app with SMB2/3 support should work (**not confirmed** for specific apps) |

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-7-storage-device-backup.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
