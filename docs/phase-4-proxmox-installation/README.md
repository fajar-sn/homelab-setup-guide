# Homelab Setup Guide — Phase 4
## Proxmox Installation & Foundation

**Target:** Install Proxmox VE on NVMe, configure networking, updates, and storage
**Timeframe:** Day 1–2 (2–3 hours)
**Prerequisite:** [Phase 3 — Preparation](../phase-3-preparation/README.md) complete (USB installer ready, VT-x enabled); OPNsense's **OPT1** interface configured as the server subnet ([Phase 2 Step 2.6.3](../phase-2-opnsense-installation/06-configure-lan-dhcp.md#263-configure-opt1--opt2-static-ip--dhcp)) and the server's network cable plugged into the OPT1 port (`igb2`)
**Outcome:** Proxmox running at `https://192.168.6.10:8006`, network bridge ready for LXC containers
**Next:** [Phase 5 — Network Services](../phase-5-network-services/README.md)
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

---

## Table of Contents

Start with the [Phase 4 Overview](#phase-4-overview). Phase 4 is split into one file per step; work through them in this order:

1. [Step 4.1: Boot Proxmox Installer](01-boot-proxmox-installer.md)
2. [Step 4.2: Proxmox Installation Wizard](02-proxmox-installation-wizard.md)
3. [Step 4.3: Post-Installation Boot](03-post-installation-boot.md)
4. [Step 4.4: First Login via Console](04-first-login-console.md)
5. [Step 4.5: Access Proxmox Web Dashboard](05-access-proxmox-web-dashboard.md)
6. [Step 4.6: Update Proxmox & Remove Subscription Notice](06-update-proxmox-remove-subscription-notice.md)
7. [Step 4.7: Configure Proxmox Backup Storage](07-configure-proxmox-backup-storage.md)
8. [Step 4.8: Configure Networking for LXC Containers](08-configure-networking-lxc-containers.md)
9. [Step 4.9: Enable HTTPS Certificate (Optional but Recommended)](09-enable-https-certificate.md)
10. [Step 4.10: Proxmox CLI Essentials](10-proxmox-cli-essentials.md)

- [Testing & Verification Checklist](#testing--verification-checklist)
- [Troubleshooting](#troubleshooting)
- [Next Steps](#next-steps)
- [Changelog](#changelog)

---

## Phase 4 Overview

### The Story in Plain Words

*New to IT? Read this first. Each step below also opens with an "In plain words" line. For single terms, see the [Plain-Language Glossary](../../README.md#plain-language-glossary).*

You have bought a **large building** (the server). Instead of one family living in all of it, you hire a **building manager** (*Proxmox*) who divides it into **separate flats** (*containers* and *virtual machines*).

Each flat has its own front door, its own address and its own lock. If one tenant floods their bathroom, the neighbours stay dry. The manager can **take a full photo of any flat** (a *backup*) and rebuild it exactly as it was.

The manager runs everything from an **office with a window** you can visit from your laptop (the *web dashboard* at port 8006), so you rarely need to walk to the server itself. The manager also does **routine maintenance** (*updates*). Proxmox is free to use. The paid plan mainly adds a separate "enterprise" update channel and support, so this guide switches to the free update channel and hides the "no subscription" reminder.

Last, you build the **corridor** that connects every flat to the building's front door (a *network bridge*). Without it, the flats would have no way out to the network.

| In the story | The real thing |
|---|---|
| The building | HP EliteDesk server |
| Building manager | Proxmox VE |
| Flats | LXC containers and virtual machines |
| Photo of a flat | A `vzdump` backup |
| Manager's office | Web dashboard at `https://192.168.6.10:8006` |
| Routine maintenance | `apt` updates from the no-subscription repository |
| Corridor to the front door | Network bridge `vmbr0` |

---

## Testing & Verification Checklist

After completing all Phase 4 steps, verify:

```
[ ] Proxmox boots without USB drive
[ ] Proxmox web UI accessible at https://192.168.6.10:8006
[ ] Login with root works
[ ] No "subscription" warning banner (removed in Step 4.6.6)
[ ] apt update runs without errors
[ ] lsblk shows NVMe correctly (nvme0n1 with 3 partitions)
[ ] VT-x confirmed: grep -o vmx /proc/cpuinfo | head -1 shows "vmx"
[ ] /etc/hosts has: 192.168.6.10 homelab.yourdomain.com homelab
[ ] vmbr0 bridge has IP 192.168.6.10/24
[ ] bridge link shows NIC attached to vmbr0
[ ] Backup storage visible in Datacenter → Storage
[ ] System time correct (Jakarta timezone)
[ ] (If you did Step 4.9) nslookup homelab.yourdomain.com 192.168.5.1 returns 192.168.6.10
[ ] (If you did Step 4.9) https://homelab.yourdomain.com:8006 opens with no certificate warning
[ ] (If you did Step 4.9) systemctl list-timers pve-daily-update.timer shows the timer scheduled
[ ] (If you did Step 4.9.7) https://homelab.yourdomain.com (no port) opens the dashboard, also after a reboot
```

---

## Troubleshooting

### Problem: "No bootable device found"

**Cause:** BIOS not seeing USB, or USB not flashed correctly

**Solutions:**
1. Re-flash USB with Balena Etcher (use a different USB if possible)
2. In BIOS → Boot Options → check USB is listed
3. Try different USB port (rear USB ports are more reliable)
4. Try **Legacy Boot** mode (disable Secure Boot in BIOS)

---

### Problem: Proxmox web UI not accessible after install

**Cause:** Network misconfiguration during install

**Solutions:**
1. Console login → `ip addr show` → verify IP is 192.168.6.10
2. If wrong IP: `nano /etc/network/interfaces` → fix → `ifreload -a`
3. Verify OPNsense DHCP range doesn't conflict (192.168.6.10 should be outside DHCP pool)
4. Check OPNsense firewall — the OPT1 rule (Phase 2 Step 2.6.3) should allow all outbound traffic

---

### Problem: "subscription" warning still shows after Step 4.6.6

**Cause:** The `sed` command silently fails due to bash treating `!` as history expansion inside double quotes. The JS file is unmodified.

**Solution — use python3 instead:**
```bash
python3 - << 'EOF'
import re, shutil, os
f = '/usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js'
bak = f + '.bak'
src = bak if os.path.exists(bak) else f
if not os.path.exists(bak):
    shutil.copy(f, bak)
txt = open(src).read()
patched = re.sub(
    r"(?:"
    r"res\s*===\s*null\s*\|\|\s*res\s*===\s*undefined\s*\|\|\s*!res\s*\|\|\s*res\.data\.status\.toLowerCase\(\)\s*!==\s*'active'"
    r"|res\.data\.status\.toLowerCase\(\)\s*!==\s*'active'"
    r"|res\.data\.status\s*!==\s*'active'"
    r"|data\.status\s*!==\s*'Active'"
    r"|data\.status\s*!==\s*'active'"
    r")",
    'false', txt
)
remaining = patched.count("!== 'active'") + patched.count("!== 'Active'")
open(f, 'w').write(patched)
print(f"Remaining: {remaining}")
EOF
systemctl restart pveproxy
```

---

### Problem: `apt update` fails with `401 Unauthorized` or `Malformed stanza` from enterprise.proxmox.com

**Cause:** Proxmox ships with two enterprise-only repos (`pve-entreprise.sources` and `ceph.sources`) enabled by default. Previous attempts to disable them with `echo >>` or `sed` may have also left the files in a corrupted state.

**Solution — overwrite both files with known-good content:**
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

apt update
```

---

### Problem: `apt update` fails with GPG error

**Cause:** Missing Proxmox archive keyring

**Solutions:**
```bash
# Download and install the keyring
wget https://enterprise.proxmox.com/debian/proxmox-release-bookworm.gpg -O /usr/share/keyrings/proxmox-archive-keyring.gpg
apt update
```

---

### Problem: `pvenode acme cert order` fails during DNS validation

**Cause:** Cloudflare refused the API call (wrong token, wrong Zone ID, or a token without DNS edit rights on this zone), or Let's Encrypt checked before the TXT record was visible.

**Solutions:**
1. Re-check the token in Cloudflare → **API Tokens**: it must have Zone → DNS → Edit on `yourdomain.com` and must not be expired or IP-restricted to another address.
2. Re-check the Zone ID on the domain's **Overview** page.
3. Fix the credentials in place: write a corrected `/root/cf-acme.txt` as in Step 4.9.4, then `pvenode acme plugin set cloudflare --data /root/cf-acme.txt` and `rm /root/cf-acme.txt`. To start over instead: `pvenode acme plugin remove cloudflare`, then repeat Step 4.9.4 ([pvenode(1)](https://pve.proxmox.com/pve-docs/pvenode.1.html)).
4. If the error says the TXT record was not found, raise the delay: `pvenode acme plugin set cloudflare --validation-delay 120`, then order again.
5. Read the full task log: Proxmox web UI → the node → **Tasks** (bottom panel) → the failed ACME task.

---

### Problem: Browser still shows a certificate warning after Step 4.9

**Cause:** You are opening the IP (`192.168.6.10`) instead of the name, or the name doesn't resolve to the server on your network.

**Solutions:**
1. Open `https://homelab.yourdomain.com:8006`, not the IP.
2. Run `nslookup homelab.yourdomain.com 192.168.5.1`. If it doesn't return `192.168.6.10`, check the OPNsense host override (Step 4.9.2) and click **Apply Changes**.
3. If `nslookup` is right but the browser still goes elsewhere, your laptop may not be using OPNsense for DNS (manual DNS, a VPN, or browser DNS-over-HTTPS). Check the laptop's DNS settings.
4. Run the `openssl s_client` check from Step 4.9.6. If the issuer is not Let's Encrypt, the order did not complete; run `pvenode acme cert order` again and read its output.

---

### Problem: `https://homelab.yourdomain.com` (no port) doesn't load after Step 4.9.7

**Cause:** the redirect rule is missing (lost at reboot, or the `post-up` line has a typo), or you are testing from the wrong place.

**Solutions:**
1. On Proxmox: `iptables -t nat -S PREROUTING | grep 8006`. If nothing is listed, run the command from Step 4.9.7 point 2 again, then check the `post-up` line in `/etc/network/interfaces` for typos.
2. Test from your laptop, not from the Proxmox shell. The rule only catches connections arriving on `vmbr0`; connections the host makes to itself don't pass through it.
3. Check that the name resolves to `192.168.6.10` (`nslookup homelab.yourdomain.com 192.168.5.1`). If it points somewhere else, the rule's `-d 192.168.6.10` never matches.
4. `https://homelab.yourdomain.com:8006` should still work. If it doesn't, the problem is Proxmox itself, not the redirect: see "Proxmox web UI not accessible after install" above.

---

### Problem: NVMe not detected during Proxmox install

**Cause:** NVMe not seated properly, or M.2 slot issue

**Solutions:**
1. Power off → open HP EliteDesk → reseat NVMe in M.2 slot
2. Check BIOS → Storage → verify M.2 controller is enabled
3. Try BIOS update (HP EliteDesk 800 G4 BIOS updates available on HP support site)

---

## Next Steps

**Phase 4 complete!** Proxmox VE is running and ready for containers.

**Phase 5 — Network Services:**
- Generate SSH keys and add to Proxmox
- Download the Debian 13 LXC template
- Create CT100 (network-svc, 192.168.6.100) — for Traefik
- Create CT101 (core-svc, 192.168.6.101) — for all Docker services
- Configure OPNsense DNS + host overrides for `*.yourdomain.com` internal subdomains (split-DNS)
- Install Traefik via Docker

See: [phase-5-network-services/](../phase-5-network-services/README.md)

---

*Last updated: 2026-12-21*
*Based on: HP EliteDesk 800 G4 SFF (i5-8500, 16GB DDR4, 500GB NVMe WD Blue SN570)*
*Proxmox VE 9.1-1 on Debian 13 Trixie*
*Hostname: homelab.yourdomain.com (short: homelab)*
*Network: OPNsense OPT1 (192.168.6.1) → Proxmox (192.168.6.10)*

---

## Changelog

| Date | Change |
|---|---|
| 2026-05-01 | Initial Phase 1 (Proxmox Installation) guide written. |
| 2026-05-02 | Replaced Nginx Proxy Manager with Traefik in the service configuration section. |
| 2026-09-29 | Renumbered from Phase 1 to Phase 2 (file renamed `phase-1-proxmox-installation.md` → `phase-2-proxmox-installation.md`). |
| 2026-10-19 | Renumbered from Phase 2 to Phase 4 (file renamed `phase-2-proxmox-installation.md` → `phase-4-proxmox-installation.md`) to make room for the new Phase 1 (Hardware Selection); step numbers, cross-references and anchors updated, no other content changes. |
| 2026-10-19 | Marked the NVMe backup directory and the manual `vzdump` example as interim (same disk as the guests) and pointed to the scheduled `tank-backups` job in Phase 6 Step 6.12. |
| 2026-10-19 | Proxmox host DNS is now OPNsense (`192.168.6.1`) instead of Google Public DNS (installer fields, test output, `/etc/network/interfaces`); added a check that Unbound answers on the server's subnet. |
| 2026-10-19 | Moved the Proxmox host to the OPT1 subnet: address `192.168.6.10/24`, gateway `192.168.6.1` (OPNsense's OPT1 address) in the installer, the test output, `/etc/hosts` and `/etc/network/interfaces`. |
| 2026-10-19 | Replaced the realistic example root password with a placeholder. |
| 2026-12-18 | Step 4.9 is now a real, optional step instead of "skip until after Phase 5" (no later phase came back to it): Let's Encrypt certificate for the web UI by ACME DNS-01 with the Cloudflare plugin and a zone-scoped token, the `homelab` host override in OPNsense Unbound, verification and auto-renewal; added checklist and troubleshooting entries; the installer table's stale "Phase 2.9" reference now points to Step 4.9. |
| 2026-12-18 | Added optional Step 4.9.7: redirect port 443 to 8006 on the Proxmox host (limited to `192.168.6.10`, persisted with `post-up`/`post-down` in `/etc/network/interfaces`) so the dashboard opens without `:8006`, kept on the host rather than in Traefik so the Phase 7 family ACL still blocks it; added a checklist line and a troubleshooting entry. |
| 2026-12-18 | Step 4.9.1 rewritten to follow Cloudflare's Create API token page (both dashboard layouts, token name, Edit zone DNS template, zone scope, IP filtering and expiration advice, Continue to summary, optional verify call, Zone ID location from Cloudflare's docs); Step 4.9.3 no longer says Let's Encrypt sends expiry emails (it stopped on 2025-06-04) and suggests checking the certificate's dates instead. |
| 2026-12-18 | Step 4.9.2 uses the current OPNsense menu (Services → Unbound DNS → Overrides) instead of the old "DNS Resolver → Host Overrides" path, with the documented fields (Host, Domain, Type, IP, Description). |
| 2026-12-20 | The OPNsense web UI address is now `https://router.yourdomain.com` (set up in Phase 2 Step 2.9) instead of `https://192.168.5.1`; DNS server, ping and ACL references keep the IP. |
| 2026-12-20 | Step 4.9.3: note on why Proxmox registers its own Let's Encrypt account instead of reusing OPNsense's. |
| 2026-12-20 | Step 4.9.3: expanded production vs staging (directory URLs, trust, rate limits from Let's Encrypt's docs, accounts scoped per environment, same email allowed for both, a staging-then-production command sequence). |
| 2026-12-20 | Step 4.9: added a short plain-language summary of certificates, Let's Encrypt, ACME and DNS-01, pointing to the fuller explainer in Phase 2 Step 2.9. |
| 2026-12-20 | Next Steps: Phase 5 now uses the Debian 13 LXC template. |
| 2026-12-20 | AdGuard Home removed from the guide: the DNS 2 note and Next Steps updated; links to the Phase 5 host overrides now point at Step 5.6.2. |
| 2026-12-20 | Added "The Story in Plain Words" (an everyday analogy for this phase, with a story-to-real-thing table) and an "In plain words" line under every step, for readers without an IT background. No technical content changed. |
| 2026-12-21 | Link to the ACL step updated: Remote Access is now Phase 8 (Step 8.7.3), after a new Phase 7 — Storage & Device Backup was inserted. |
| 2026-12-21 | Links to Phase 6 Step 6.12 (backup strategy) now point to Step 6.13, after Phase 6 gained Step 6.10 (Obsidian in the browser). |
| 2026-12-21 | Split into a folder: this README keeps the overview, checklist, troubleshooting and changelog; each step is now its own file (01-boot-proxmox-installer.md, 02-proxmox-installation-wizard.md, 03-post-installation-boot.md, 04-first-login-console.md, 05-access-proxmox-web-dashboard.md, 06-update-proxmox-remove-subscription-notice.md, 07-configure-proxmox-backup-storage.md, 08-configure-networking-lxc-containers.md, 09-enable-https-certificate.md, 10-proxmox-cli-essentials.md). Was `docs/phase-4-proxmox-installation.md`. |
