# Step 5.1: Generate SSH Key Pair (Local Machine)

**Phase:** [Phase 5 — Network Services](README.md) · **Next:** [Step 5.2: Add SSH Key to Proxmox](02-add-ssh-key-proxmox.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Create a personal key pair on your laptop: a private key that never leaves it, and a matching "padlock" (public key) that you can hand out. It replaces typing passwords.

## 5.1.1: Check if You Already Have Keys

Open terminal/PowerShell on your laptop:

**Linux/Mac:**
```bash
ls -la ~/.ssh/
```

**Windows (PowerShell):**
```powershell
ls $env:USERPROFILE\.ssh\
```

**Look for files:**
- `id_ed25519` (private key) — keep this SECRET
- `id_ed25519.pub` (public key) — can be shared

**If both exist:** Skip to Step 5.1.3.

## 5.1.2: Generate New SSH Key Pair

> **Algorithm:** Use `ed25519` — current industry best practice. Smaller key, faster, more secure than RSA-4096. Use RSA only if the remote host is too old to support ed25519 (rare).

**Linux/Mac:**
```bash
ssh-keygen -t ed25519 -C "your-device-name"
```

**Windows (PowerShell):**
```powershell
ssh-keygen -t ed25519 -C "your-device-name"
```

**Prompts:**
```
Enter passphrase (empty for no passphrase): [LEAVE BLANK or set one for extra security]
Enter same passphrase again: [confirm]
```

## 5.1.3: Verify Keys Generated

**Linux/Mac:**
```bash
cat ~/.ssh/id_ed25519.pub
```

**Windows (PowerShell):**
```powershell
cat $env:USERPROFILE\.ssh\id_ed25519.pub
```

**Output shows public key:**
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5... your-device-name
```

**Copy this entire line — you'll paste it into Proxmox.**

**⚠️ IMPORTANT:**
- **Private key** (`id_ed25519`) → Keep SECRET, never share, never commit to Git
- **Public key** (`id_ed25519.pub`) → Safe to share, paste into servers

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-5-network-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
