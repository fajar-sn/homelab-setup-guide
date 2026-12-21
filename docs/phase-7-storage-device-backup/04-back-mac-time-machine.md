# Step 7.4: Back Up a Mac with Time Machine

**Phase:** [Phase 7 — Storage & Device Backup](README.md) · **Previous:** [Step 7.3: Samba Shares on the Host](03-samba-shares-host.md) · **Next:** [Step 7.5: Back Up a Windows PC with File History](05-back-windows-pc-file-history.md)  
**Created:** 2026-12-21 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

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

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-7-storage-device-backup.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
