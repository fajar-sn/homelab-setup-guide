# Step 4.6: Update Proxmox & Remove Subscription Notice

**Phase:** [Phase 4 — Proxmox Installation & Foundation](README.md) · **Previous:** [Step 4.5: Access Proxmox Web Dashboard](05-access-proxmox-web-dashboard.md) · **Next:** [Step 4.7: Configure Proxmox Backup Storage](07-configure-proxmox-backup-storage.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Install the latest fixes, switch to the free update channel, and hide the "no subscription" reminder.

> **Goal:** Install security updates + remove the "no subscription" warning from the dashboard.

## 4.6.1: Update Package Lists

Click **Nodes** → **homelab** → **Shell** (in the right panel)

A terminal window opens. Type:

```bash
apt update
```

Output shows package lists being downloaded (~1 minute)

## 4.6.2: Install System Updates

```bash
apt dist-upgrade -y
```

Output shows kernel + system packages being updated (~2–5 minutes depending on pending updates)

## 4.6.3: Disable Subscription-Only Repositories

Proxmox VE 9 ships with **two** enterprise-only repos that both require a paid subscription — the PVE repo and the Ceph repo. Both cause `401 Unauthorized` errors on `apt update` if you don't have a subscription.

**Easiest method — Proxmox Web UI:**
1. In Proxmox web UI → **Nodes** → **homelab** → **Updates** → **Repositories**
2. Click `pve-enterprise` → **Disable**
3. Click `ceph-enterprise` → **Disable**

**CLI method — overwrite both files with correct content:**

```bash
cat > /etc/apt/sources.list.d/pve-entreprise.sources << 'EOF'
Types: deb
URIs: https://enterprise.proxmox.com/debian/pve
Suites: trixie
Components: pve-enterprise
Enabled: no
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF

cat > /etc/apt/sources.list.d/ceph.sources << 'EOF'
Types: deb
URIs: https://enterprise.proxmox.com/debian/ceph-squid
Suites: trixie
Components: enterprise
Enabled: no
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
```

> **Note the spelling:** Proxmox uses the French spelling `pve-entreprise.sources` — not `pve-enterprise`. The *content* inside the file still uses `pve-enterprise` as the component name.

> **Why overwrite instead of sed?** deb822 `.sources` files are stanza-based and easy to corrupt with incremental edits. Overwriting with known-good content is idempotent and safe to re-run.

**Verify both are disabled:**
```bash
grep 'Enabled' /etc/apt/sources.list.d/pve-entreprise.sources /etc/apt/sources.list.d/ceph.sources
```

Expected output:
```
/etc/apt/sources.list.d/pve-entreprise.sources:Enabled: no
/etc/apt/sources.list.d/ceph.sources:Enabled: no
```

## 4.6.4: Add No-Subscription Repository

Add the free community repository (Proxmox VE 9 / Debian 13 Trixie):

```bash
cat > /etc/apt/sources.list.d/pve-no-subscription.sources << 'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
```

> **Note:** Proxmox VE 9 is based on Debian 13 (Trixie). Earlier versions used `bullseye` or `bookworm`. Always verify the suite name at proxmox.com/wiki.

## 4.6.5: Update Again

```bash
apt update
```

(Slower this time — fetching from Proxmox community repo)

## 4.6.6: Remove Subscription Warning

The warning is a JavaScript check in the web UI. First, find the exact line in your installed version:

```bash
python3 - << 'EOF'
f = '/usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js'
for i, line in enumerate(open(f), 1):
    if 'active' in line.lower() and ('status' in line.lower() or 'subscription' in line.lower()):
        print(f"Line {i}: {line.rstrip()[:200]}")
EOF
```

This prints the relevant line(s). Then patch using the exact text found:

```bash
python3 - << 'EOF'
import re, shutil, os
f = '/usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js'
bak = f + '.bak'
# Always patch from the original backup so the script is safe to re-run
src = bak if os.path.exists(bak) else f
if not os.path.exists(bak):
    shutil.copy(f, bak)
txt = open(src).read()

# Covers all known PVE 7/8/9 variants (full null-check chain, standalone
# res.data.status check, and the older data.status form — with or without
# spaces / toLowerCase()).
patched = re.sub(
    r"(?:"
    r"res\s*===\s*null\s*\|\|\s*res\s*===\s*undefined\s*\|\|\s*!res\s*\|\|\s*res\.data\.status\.toLowerCase\(\)\s*!==\s*'active'"
    r"|res\.data\.status\.toLowerCase\(\)\s*!==\s*'active'"
    r"|res\.data\.status\s*!==\s*'active'"
    r"|data\.status\s*!==\s*'Active'"
    r"|data\.status\s*!==\s*'active'"
    r")",
    'false',
    txt
)

remaining = patched.count("!== 'active'") + patched.count("!== 'Active'")
open(f, 'w').write(patched)
print(f"Remaining: {remaining}")
EOF
```

Expected output:
```
Remaining: 0
```

> If `Remaining` is still non-zero, run the diagnostic above and share the printed line — there is a new pattern variant in your version that needs to be added.

## 4.6.7: Restart Web UI Service

```bash
systemctl restart pveproxy
```

**Close your browser tab** and wait 10 seconds.

## 4.6.8: Refresh Proxmox Dashboard

1. Go back to `https://192.168.6.10:8006`
2. Login again (credentials same as before)
3. ✅ Subscription warning is **gone**

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-4-proxmox-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
