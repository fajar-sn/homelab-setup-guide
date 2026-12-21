# Homelab Setup Guide — Phase 5
## Network Services

**Target:** Create LXC containers, add the internal DNS names in OPNsense, and deploy the Traefik reverse proxy
**Timeframe:** Day 2 (2–3 hours)
**Prerequisite:** [Phase 4 — Proxmox Installation](../phase-4-proxmox-installation/README.md) complete, Proxmox web UI at `https://homelab.yourdomain.com` ([Phase 4 Step 4.9](../phase-4-proxmox-installation/09-enable-https-certificate.md#step-49-enable-https-certificate-optional-but-recommended); `https://192.168.6.10:8006` still works as a fallback, with a certificate warning)
**Outcome:** CT100 (`network-svc`, 192.168.6.100) running Traefik; CT101 (`core-svc`, 192.168.6.101) ready for Docker services
**Next:** [Phase 6 — Core Services](../phase-6-core-services/README.md)
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

---

## Table of Contents

Start with the [Phase 5 Overview](#phase-5-overview). Phase 5 is split into one file per step; work through them in this order:

1. [Step 5.1: Generate SSH Key Pair (Local Machine)](01-generate-ssh-key-pair.md)
2. [Step 5.2: Add SSH Key to Proxmox](02-add-ssh-key-proxmox.md)

**Create LXC Containers**

3. [Step 5.3: Download LXC Template](03-download-lxc-template.md)
4. [Step 5.4: Create Network Services Container (ID: 100)](04-create-network-services-container.md)
5. [Step 5.5: Create Core Services Container (ID: 101)](05-create-core-services-container.md)

**Local DNS**

6. [Step 5.6: Local DNS Overrides in OPNsense (Split DNS)](06-local-dns-overrides-opnsense.md)
7. [Step 5.7: Check That Every Device Uses OPNsense for DNS](07-check-that-every-device-uses.md)
8. [Step 5.8: Install Traefik](08-install-traefik.md)

- [Testing & Verification Checklist](#testing--verification-checklist)
- [Troubleshooting](#troubleshooting)
- [Next Steps](#next-steps)
- [Changelog](#changelog)

---

## Phase 5 Overview

### The Story in Plain Words

*New to IT? Read this first. Each step below also opens with an "In plain words" line. For single terms, see the [Plain-Language Glossary](../../README.md#plain-language-glossary).*

The building now has a manager (Phase 4). In this phase you **build the first two flats and hire a receptionist** for the lobby.

First you get **your own personal key** (an *SSH key*). It comes in two halves: a **key** that never leaves your laptop (the *private key*) and a **matching padlock** you can fit on any door (the *public key*). You fit the padlock on the server, so your laptop can open it without typing a password, and nobody else's can.

Both flats are built from the **same standard floor plan** (a *template*). The small flat (*CT100*) is the lobby with the receptionist. The bigger flat (*CT101*) is the workshop where your apps will move in during Phase 6.

Then you update the **residents' directory** at the gate (*split DNS* in OPNsense). Inside the complex, a name like `vault.yourdomain.com` now points to your own lobby, not somewhere on the internet. People outside never see these entries.

Finally, the **receptionist** (*Traefik*, a *reverse proxy*). Every visitor arrives at the same front desk and says "I'm here for the password safe" or "I'm here for the photo album", and the receptionist walks them to the right flat. The receptionist also renews the building's **official ID badges** (*HTTPS certificates*) on time, so browsers always show a padlock.

| In the story | The real thing |
|---|---|
| Key and matching padlock | SSH private key and public key |
| Standard floor plan | Debian LXC template |
| Lobby flat / workshop flat | CT100 `network-svc` / CT101 `core-svc` |
| Residents' directory entries | OPNsense Unbound host overrides (split DNS) |
| Receptionist | Traefik reverse proxy |
| Official ID badges | Let's Encrypt certificates |

### What We're Building

```
┌──────────────────────────────────────────────────────────────────┐
│                        PROXMOX VE                                │
│                    (192.168.6.10:8006)                           │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ LXC CT100: Network Services (1GB RAM) [Docker]          │    │
│  │ IP: 192.168.6.100                                       │    │
│  │ ┌────────────────────────┐                              │    │
│  │ │ Traefik                │                              │    │
│  │ │ HTTP(S) reverse proxy  │                              │    │
│  │ │ Port 80, 443           │                              │    │
│  │ └────────────────────────┘                              │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ LXC CT101: Core Services (8GB RAM) [Docker-based]       │    │
│  │ IP: 192.168.6.101                                       │    │
│  │ → Phase 6 services go here                              │    │
│  └─────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
```

### LXC Container Summary

| Container | ID | IP | RAM | Storage | Purpose |
|---|---|---|---|---|---|
| Network Services | CT100 | 192.168.6.100 | 1 GB | 20 GB | Traefik (reverse proxy for every web service) |
| Core Services | CT101 | 192.168.6.101 | 8 GB (4 GB until the RAM upgrade) | 50 GB with HDDs / 130 GB without | Docker services (Phase 6) |

### DNS Architecture

```
Your devices (DHCP clients)
        │
        ▼ DNS queries
┌───────────────────────────┐
│  OPNsense (192.168.5.1 LAN │  ← PRIMARY DNS
│  / 192.168.6.1 OPT1)       │    DHCP serves that interface's own
│  Unbound + Blocklist      │    address as DNS to its clients
│  Unbound DNS              │    Handles: ad-blocking, DNSBL,
│  Host Overrides (.yourdomain.com) │  local split-DNS resolution
└───────────────────────────┘
        │
        ▼ upstream
    Cloudflare 1.1.1.1
```

OPNsense is the only DNS server on the network: no second resolver runs in a container (Step 5.6.1 explains why).

---

## SSH Key Setup (Security)

> **Goal:** Generate SSH key pair for secure passwordless access to Proxmox and containers.
> **Why:** Passwords are weak. SSH keys are required for CI/CD automation in later phases.

---

## Testing & Verification Checklist

```
[ ] SSH key works: ssh root@homelab.yourdomain.com (no password prompt)
[ ] CT100 running: pct status 100 → shows "running"
[ ] CT101 running: pct status 101 → shows "running"
[ ] OPNsense host overrides added and applied
[ ] nslookup vault.yourdomain.com 192.168.5.1 → returns 192.168.6.100 (internal IP, not Cloudflare)
[ ] OPNsense DHCP DNS is OPNsense's own address — 192.168.5.1 on LAN, 192.168.6.1 on OPT1 (no other DNS server listed)
[ ] Traefik running: docker ps | grep traefik → shows "Up"
[ ] Traefik listening on 80 and 443: ss -tlnp | grep -E '80|443'
[ ] proxy Docker network exists: docker network ls | grep proxy
[ ] /opt/traefik/letsencrypt/acme.json has chmod 600
```

---

## Troubleshooting

### Problem: `pct enter 100` fails or container won't start

**Solutions:**
1. Check Proxmox storage has space: `df -h /` on Proxmox host
2. Check container logs: `journalctl -u pve-container@100`
3. Destroy and recreate: `pct stop 100 && pct destroy 100 --purge` → repeat Step 5.4

---

### Problem: `*.yourdomain.com` internal domains not resolving after adding OPNsense host overrides

**Solutions:**
1. Verify **Apply** was clicked in OPNsense → **Services** → **Unbound DNS** → **Overrides**
2. Flush DNS cache on laptop: `ipconfig /flushdns` (Windows) or `sudo dscacheutil -flushcache` (Mac)
3. Test from OPNsense itself: OPNsense → **Diagnostics** → **DNS Lookup** → type `vault.yourdomain.com`
4. Verify OPNsense Unbound is running: OPNsense → **Services** → **Unbound DNS** → check status

---

### Problem: Traefik container exits immediately on start

**Cause:** Usually a YAML syntax error in `docker-compose.yml` or missing `acme.json` permissions

**Solutions:**
```bash
# Check Traefik logs
docker logs traefik

# Verify acme.json has correct permissions (must be 600 or Traefik refuses to start)
ls -la /opt/traefik/letsencrypt/acme.json
# If wrong: chmod 600 /opt/traefik/letsencrypt/acme.json

# Verify .env file has the token set
cat /opt/traefik/.env
# Should show: CLOUDFLARE_API_TOKEN=...
```

---

### Problem: `could not find zone for domain "traefik.yourdomain.com"` in the Traefik log

**Symptom:** `docker logs traefik` shows `ERR Unable to obtain ACME certificate` with `cloudflare: could not find zone for domain` and the literal name `traefik.yourdomain.com`.

**Cause:** the `yourdomain.com` placeholder is still in `docker-compose.yml`, so Traefik asks Let's Encrypt for a certificate on a domain that is not in your Cloudflare account.

**Fix:** run the placeholder check and the `sed` replacement at the start of [5.8.6](08-install-traefik.md#586-start-traefik), then recreate the container so it reads the new labels and command:

```bash
docker compose up -d --force-recreate
docker logs -f traefik
```

If the error now names **your** domain, see the next problem.

### Problem: `could not find zone for domain` with your real domain and `code=SERVFAIL`

**Symptom:** the same ACME error, but with your real domain, ending in `question='_acme-challenge.traefik.<your domain>. IN SOA', code=SERVFAIL`.

**Cause:** Traefik could not learn which zone the name is in, because the resolver it asked failed. Check from CT100 (`apt install -y bind9-dnsutils` first):

```bash
dig SOA _acme-challenge.traefik.yourdomain.com             # through OPNsense
dig @1.1.1.1 SOA _acme-challenge.traefik.yourdomain.com    # public resolver
```

On this build (2026-12-20) the first returned `SERVFAIL` (after a timeout to `192.168.6.1`), and the second returned `NXDOMAIN` with the Cloudflare `SOA` in the authority section — the correct answer, since the record does not exist until the challenge runs. So OPNsense's Unbound breaks this lookup; why is **not confirmed**.

**Fix:** make sure the `dnschallenge.resolvers` line from Step 5.8.5 is in `docker-compose.yml`, then `docker compose up -d --force-recreate`. If both `dig` commands fail, the problem is the domain's public DNS instead — and if the error persists after the fix, check that the Cloudflare token from 5.8.4 is scoped to that zone with Zone Read and DNS Edit.

### Problem: Traefik dashboard not accessible at traefik.yourdomain.com

**Cause:** Either OPNsense host override not added, or certificate not yet issued

**Solutions:**
```bash
# Check Traefik logs for certificate errors
docker logs traefik 2>&1 | grep -i "error\|cert\|acme"

# Verify OPNsense host override for traefik.yourdomain.com → 192.168.6.100 was added
# OPNsense → Services → Unbound DNS → Overrides

# Certificate issuance can take 1–2 minutes on first deploy
# Check acme.json is being populated:
cat /opt/traefik/letsencrypt/acme.json | python3 -m json.tool | grep -i domain
```

---

## Next Steps

**Phase 5 complete!** Both containers are running, DNS is configured, and Traefik is ready.

**Phase 6 — Core Services:**
- Install Docker in CT101
- Deploy Portainer, Vaultwarden, Immich, Stirling-PDF, Uptime Kuma, Syncthing, Memos
- Configure restic + B2 Object Lock backup for Vaultwarden
- Add each new service's route file to `/opt/traefik/config/` on CT100 — routes go live immediately (no Traefik restart needed)

See: [phase-6-core-services/](../phase-6-core-services/README.md)

---

*Last updated: 2026-12-21*
*Based on: HP EliteDesk 800 G4 SFF (i5-8500, 16GB DDR4, 500GB NVMe)*
*Network: OPNsense 2.8.1-RELEASE/amd64 (FreeBSD 15.0-CURRENT) → CT100 (192.168.6.100) → CT101 (192.168.6.101)*

---

## Changelog

| Date | Change |
|---|---|
| 2026-05-01 | Initial Phase 2 (Network Services) guide written. |
| 2026-05-02 | Replaced Nginx Proxy Manager with Traefik; refined SSH key setup instructions for multiple devices. |
| 2026-05-04 | Updated AdGuard Home URL description, added Syncthing and Memos entries, clarified Traefik routing explanation. |
| 2026-09-29 | Renumbered from Phase 2 to Phase 3 (file renamed `phase-2-network-services.md` → `phase-3-network-services.md`). |
| 2026-10-19 | Renumbered from Phase 3 to Phase 5 (file renamed `phase-3-network-services.md` → `phase-5-network-services.md`) to make room for the new Phase 1 (Hardware Selection); step numbers, cross-references and anchors updated, no other content changes. |
| 2026-10-19 | Fixed two cross-references: "Skip to Step 5.1.3" (there is no 5.1.4) and the `services.yml` pointer (now Phase 6 Step 6.10). |
| 2026-10-19 | Containers inherit the host's DNS (OPNsense) instead of Google Public DNS; removed the IoT subnet from the Traefik `lan-only` allowlist and warned against adding it. |
| 2026-10-19 | Added Step 5.5.2 (enable `nesting` and `keyctl` for the Docker containers, with a security note; old 5.5.2 is now 5.5.3); Docker is installed from Docker's official apt repository with the Compose plugin; `docker compose` replaces `docker-compose`; Traefik image pinned to an exact tag. |
| 2026-10-19 | Moved the containers to the OPT1 subnet (`192.168.6.100`, `.101`, gateway `192.168.6.1`); DNS role summary shows both OPNsense addresses; the Traefik `lan-only` allowlist is now `192.168.5.0/24,192.168.6.0/24` (the stray subnet is gone). |
| 2026-10-19 | OPNsense URLs now use HTTPS; the DHCP verification and per-device AdGuard steps use the Kea menus (Services → Kea DHCP → KEA DHCPv4); realistic example passwords replaced with placeholders. |
| 2026-12-18 | The `homelab` host override row notes that it may already exist from Phase 4 Step 4.9.2. |
| 2026-12-18 | OPNsense menu paths use the current Services → Unbound DNS → Overrides (was "DNS Resolver → Host Overrides"), with the documented fields (Host, Domain, Type, IP, Description) and **Apply**; the `homelab` row links to Phase 4 Step 4.9.2. |
| 2026-12-20 | The OPNsense web UI address is now `https://router.yourdomain.com` (set up in Phase 2 Step 2.9) instead of `https://192.168.5.1`; DNS server, ping and ACL references keep the IP. |
| 2026-12-20 | The Proxmox web UI address is now `https://homelab.yourdomain.com` (certificate and port redirect from Phase 4 Step 4.9) instead of `https://192.168.6.10:8006`; SSH, scripts, diagrams and ACL tests keep the IP. |
| 2026-12-20 | Step 5.2.4 and the checklist SSH to `homelab.yourdomain.com` instead of `192.168.6.10`, with a note on adding the host override first and using the IP as a fallback. |
| 2026-12-20 | Step 5.3 onward reviewed: containers now use the **Debian 13 (trixie)** template (current stable; Debian 12 is superseded), with a `pveam` alternative and why the download step is needed; Step 5.4.2 matches the wizard's Template tab; Step 5.5.1 points at 5.4.1–5.4.8 (was the old 2.4.x numbers); AdGuard Home downloads the latest release (v1.0.2) instead of a pinned v0.107.46; Step 5.8.4 gives Traefik its own Cloudflare token with Zone Read added (lego needs it) and the current dashboard path; Traefik pin bumped to v3.8.3; removed the claim that Let's Encrypt sends expiry emails. |
| 2026-12-20 | Removed AdGuard Home (former Step 5.6 install and Step 5.7.3): it couldn't act as a backup, since LAN devices can't reach the server subnet when OPNsense is down, and devices pointed at it lost the internal names. Step 5.6 is now Local DNS Overrides in OPNsense (old 5.6.11 is 5.6.2, with a 5.6.1 explaining why OPNsense is the only DNS server); Step 5.7 checks that DHCP hands out only OPNsense; the container update moved into Step 5.8.1; diagrams, tables, checklist and troubleshooting updated; `adguard` host override removed. |
| 2026-12-20 | Step 5.4.1 matches the Proxmox VE 9 wizard's General tab: the mock-up and a field table (Node, CT ID, Hostname, Unprivileged container, Nesting, Add to HA, Resource Pool, Password, **SSH public key(s)** instead of the old "Root SSH Key"), with how to paste or load the `.pub` file; Step 5.5.2 notes Nesting is already checked in the wizard. |
| 2026-12-20 | Steps 5.4.3–5.4.5 and 5.5.1 sizing: Step 5.4.4 no longer calls 2 cores the default (the Proxmox wizard's default is 1); each CT100 value now gives its reason, with the Proxmox admin guide's wording on `cores` and swap; CT101 gets 4 cores (Immich recommends 4) and a warning that 4 GB is below Immich's stated 6 GB minimum (owner keeps 4 GB). |
| 2026-12-20 | Step 5.5.1: CT101's disk is `50` GB with hard drives (library on the ZFS pool) or `130` GB without (library on the NVMe, per the design doc's storage layout); links to the new Phase 6 Step 6.5.0. |
| 2026-12-20 | Step 5.5.1: CT101 memory is `8192` MB after the planned 32 GB RAM upgrade, `4096` MB until then (with Immich's 4 GB caveat); overview diagram and container table updated; removed an unverified UI path. |
| 2026-12-20 | Added "The Story in Plain Words" (an everyday analogy for this phase, with a story-to-real-thing table) and an "In plain words" line under every step, for readers without an IT background. No technical content changed. |
| 2026-12-20 | Step 5.8.5: the warning to replace `you@example.com` and `yourdomain.com` now comes before the `docker-compose.yml` command (it came after, so it was easy to miss); Step 5.8.6 starts with a `grep` check for leftover placeholders and a `sed` fix; new Troubleshooting entry for Traefik's `could not find zone for domain "traefik.yourdomain.com"` error. |
| 2026-12-20 | Step 5.8.5: Traefik's compose adds `dnschallenge.resolvers=1.1.1.1:53,1.0.0.1:53` with the reason (OPNsense's Unbound returned SERVFAIL for the challenge name's SOA lookup while 1.1.1.1 answered, tested with `dig` on this build); new Troubleshooting entry with the `dig` check. |
| 2026-12-21 | Added the `obsidian` host override (Obsidian web UI, Phase 6 Step 6.10); the `services.yml` pointer now names Phase 6 Step 6.11 after Phase 6 gained a step. |
| 2026-12-21 | Step 5.8.8 and Next Steps: routes are now one file per service in `/opt/traefik/config/` (matching Phase 6's per-service "Route via Traefik" sub-steps); `services.yml` stays as the comment-only starter file. |
| 2026-12-21 | Split into a folder: this README keeps the overview, checklist, troubleshooting and changelog; each step is now its own file (01-generate-ssh-key-pair.md, 02-add-ssh-key-proxmox.md, 03-download-lxc-template.md, 04-create-network-services-container.md, 05-create-core-services-container.md, 06-local-dns-overrides-opnsense.md, 07-check-that-every-device-uses.md, 08-install-traefik.md). Was `docs/phase-5-network-services.md`. |
