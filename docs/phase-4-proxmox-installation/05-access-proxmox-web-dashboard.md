# Step 4.5: Access Proxmox Web Dashboard

**Phase:** [Phase 4 — Proxmox Installation & Foundation](README.md) · **Previous:** [Step 4.4: First Login via Console](04-first-login-console.md) · **Next:** [Step 4.6: Update Proxmox & Remove Subscription Notice](06-update-proxmox-remove-subscription-notice.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** From now on you manage the server from a web browser on your laptop, so you rarely need to touch the server itself.

> **Goal:** Connect to Proxmox UI from your laptop to complete initial setup.

## 4.5.1: From Your Laptop

1. Open a web browser (Firefox, Chrome, Edge, Safari)
2. Navigate to:
   ```
   https://192.168.6.10:8006
   ```

3. You'll see:
   ```
   ⚠️ Your connection is not private
   (Self-signed certificate warning)
   ```

   **This is normal.** Proxmox uses self-signed SSL certificates by default.

## 4.5.2: Bypass Self-Signed Certificate Warning

**Firefox:**
1. Click **Advanced** (or similar)
2. Click **Accept the Risk and Continue**

**Chrome:**
1. Click **Advanced**
2. Click **Proceed to 192.168.6.10 (unsafe)**

## 4.5.3: Proxmox Login Page

```
┌──────────────────────────────────────┐
│  Proxmox Virtual Environment         │
│                                      │
│  Username:  [root]                   │
│  Password:  [••••••••••••]           │
│  Realm:     [PAM]                    │
│                                      │
│  [Login]                             │
└──────────────────────────────────────┘
```

**Action:**
- Username: `root`
- Password: (the one you set in Step 4.2.5)
- Realm: `PAM` (keep as default)
- Click **Login**

## 4.5.4: Proxmox Dashboard Appears

```
┌─────────────────────────────────────────────────────────┐
│  Proxmox Virtual Environment                            │
│                                                         │
│  Left Sidebar:                                          │
│  ├─ homelab (cluster)                                   │
│  │  ├─ homelab (node)                                   │
│  │  │  ├─ Summary                                       │
│  │  │  ├─ Nodes                                         │
│  │  │  ├─ Storage                                       │
│  │  │  └─ ...                                           │
│  ├─ Datacenter                                          │
│  └─ Help                                                │
│                                                         │
│  Center pane: System stats                              │
│  - CPU: 6C/6T @ 3.0GHz                                  │
│  - RAM: 16 GB                                           │
│  - Disk: 500 GB NVMe                                    │
│                                                         │
│  ✅ Welcome to Proxmox!                                 │
└─────────────────────────────────────────────────────────┘
```

**Congratulations! Proxmox is installed and accessible.** ✅

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-4-proxmox-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
