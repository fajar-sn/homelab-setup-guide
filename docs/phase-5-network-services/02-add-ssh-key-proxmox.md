# Step 5.2: Add SSH Key to Proxmox

**Phase:** [Phase 5 — Network Services](README.md) · **Previous:** [Step 5.1: Generate SSH Key Pair (Local Machine)](01-generate-ssh-key-pair.md) · **Next:** [Step 5.3: Download LXC Template](03-download-lxc-template.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Fit your padlock on the server's door, so your laptop's key opens it.

## 5.2.1: Create SSH Directory in Proxmox

In Proxmox shell (web UI at `https://homelab.yourdomain.com` → Nodes → homelab → Shell):

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

## 5.2.2: Add Your Public Key

```bash
cat >> ~/.ssh/authorized_keys << 'EOF'
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5... your-device-name
EOF
```

**Replace `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5...` with your actual public key from Step 5.1.3**

> **Multiple devices:** `authorized_keys` holds one key per line and supports any number of keys. The `>>` operator appends without overwriting existing entries — repeat this command for each device.

## 5.2.3: Set Correct Permissions

```bash
chmod 600 ~/.ssh/authorized_keys
```

## 5.2.4: Test SSH Connection from Laptop

**Linux/Mac:**
```bash
ssh root@homelab.yourdomain.com
```

**Windows (PowerShell):**
```powershell
ssh root@homelab.yourdomain.com
```

> **If the name doesn't resolve** (`Could not resolve hostname`): the `homelab` host override in OPNsense doesn't exist yet. It comes from [Phase 4 Step 4.9.2](../phase-4-proxmox-installation/09-enable-https-certificate.md#492-add-the-host-override-in-opnsense); if you skipped that, add it now as in [Step 5.6.2](06-local-dns-overrides-opnsense.md#562-configure-local-dns-overrides-in-opnsense), or use `ssh root@192.168.6.10` until then. The IP also works whenever DNS is down.

**First time:**
```
The authenticity of host 'homelab.yourdomain.com (192.168.6.10)' can't be established.
Are you sure you want to continue connecting? (yes/no/[fingerprint]):
```

**Type:** `yes`

**Expected:** Logged in without entering a password ✅

## 5.2.5: Add Keys for Additional Devices

For each extra device (laptop, desktop, phone via Termux, etc.), get its public key and append it to the same file on every host you want it to access:

```bash
# On the new device — get the public key
cat ~/.ssh/id_ed25519.pub
# (or id_rsa.pub if RSA)
```

Then on each server (Proxmox host and/or containers), append it:

```bash
cat >> ~/.ssh/authorized_keys << 'EOF'
ssh-ed25519 AAAAC3NzaC1lZDI1... device-name
EOF
```

Verify all keys are present:

```bash
cat ~/.ssh/authorized_keys
# Each line is one key — one per device
```

To revoke a device's access, delete its line from `authorized_keys`.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-5-network-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
