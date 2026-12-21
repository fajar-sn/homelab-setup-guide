# Step 4.3: Post-Installation Boot

**Phase:** [Phase 4 — Proxmox Installation & Foundation](README.md) · **Previous:** [Step 4.2: Proxmox Installation Wizard](02-proxmox-installation-wizard.md) · **Next:** [Step 4.4: First Login via Console](04-first-login-console.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Remove the USB stick and let the server start on its own for the first time.

## 4.3.1: Wait for Installation to Complete

```
┌──────────────────────────────────────────────────────────┐
│  Installing Proxmox VE                                   │
│                                                          │
│  ▓▓▓▓▓▓▓▓▓▓▓▓░░░░░ 65%                                  │
│                                                          │
│  Extracting files...                                     │
└──────────────────────────────────────────────────────────┘
```

**Wait 3–5 minutes until:**
```
Installation complete!

Remove USB drive and press any key to reboot.
```

## 4.3.2: Eject USB & Reboot

1. **Power off** the HP EliteDesk (via on-screen prompt or button)
2. **Remove the USB drive**
3. Power on the machine
4. Proxmox boots from NVMe (no more installer)

**Boot sequence:**
```
BIOS ↓
GRUB (Proxmox bootloader) ↓
Linux kernel loads ↓
Proxmox services start ↓
(takes ~1 minute after POST)

Ready for login!
```

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-4-proxmox-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
