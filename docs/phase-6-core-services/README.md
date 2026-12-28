# Homelab Setup Guide — Phase 6
## Core Services

**Target:** Deploy all personal services in CT101 via Docker — Portainer, Vaultwarden, Immich, Stirling-PDF, Uptime Kuma, Syncthing, Memos, Obsidian (web UI)
**Timeframe:** Day 2–3 (4–6 hours)
**Prerequisite:** [Phase 5 — Network Services](../phase-5-network-services/README.md) complete (CT101 running, Traefik ready at 192.168.6.100:443)
**Outcome:** All personal services accessible via `*.yourdomain.com` internal HTTPS URLs through Traefik
**Next:** [Phase 7 — Storage & Device Backup](../phase-7-storage-device-backup/README.md)
**Created:** 2026-05-01 · **Last updated:** 2026-12-28 (see [Changelog](#changelog))

---

## Table of Contents

Start with the [Phase 6 Overview](#phase-6-overview). Phase 6 is split into one file per step; work through them in this order:

1. [Step 6.1: Install Docker in Core Services Container](01-install-docker-core-services-container.md)
2. [Step 6.2: Install Portainer (Docker Management UI)](02-install-portainer.md)
3. [Step 6.3: Set Up Vaultwarden (Password Manager)](03-vaultwarden.md)
4. [Step 6.4: Set Up Backblaze B2 Backup for Vaultwarden](04-backblaze-b2-backup-vaultwarden.md)
5. [Step 6.5: Set Up Immich (Photo Library)](05-immich.md)
6. [Step 6.6: Set Up Stirling-PDF](06-stirling-pdf.md)
7. [Step 6.7: Set Up Uptime Kuma (Monitoring)](07-uptime-kuma.md)
8. [Step 6.8: Set Up Syncthing (File Sync)](08-syncthing.md)
9. [Step 6.9: Set Up Memos (Quick Notes)](09-memos.md)
10. [Step 6.10: Set Up Obsidian in the Browser (Notes Web UI)](10-obsidian-browser.md)

**DNS & Reverse Proxy Configuration**

11. [Step 6.11: Check All Traefik Routes](11-check-all-traefik-routes.md)
12. [Step 6.12: Test DNS & Access Services](12-test-dns-access-services.md)
13. [Step 6.13: Backup Strategy](13-backup-strategy.md)
14. [Step 6.14: Updating the Services](14-updating-services.md)

- [Testing & Verification Checklist](#testing--verification-checklist)
- [Troubleshooting](#troubleshooting)
- [Next Steps](#next-steps)
- [Changelog](#changelog)

---

## Phase 6 Overview

### The Story in Plain Words

*New to IT? Read this first. Each step below also opens with an "In plain words" line. For single terms, see the [Plain-Language Glossary](../../README.md#plain-language-glossary).*

The workshop flat (CT101) is empty. In this phase you **move in the useful shops**, one by one.

Each app arrives in its own **sealed lunch box** (a *Docker container*) that holds everything the app needs. You can drop a box in, take it out, or swap it for a newer one without spilling food all over the kitchen. A **control panel on the wall** (*Portainer*) shows every box and whether it is running.

The shops you move in:

- A **home safe for passwords** (*Vaultwarden*). It is so important that a **locked copy of its contents goes to a bank vault in another city** (*restic* backups to *Backblaze B2*). If the house burns down, the copy survives. Only you hold the key to that copy, and if you lose that key, the copy cannot be opened by anyone, including you.
- Your own **family photo album** (*Immich*), like Google Photos, but on your own shelf.
- A **toolbox for PDF files** (*Stirling-PDF*): merge, split, sign, without uploading them to a website.
- A **night watchman** (*Uptime Kuma*) who keeps checking every door and warns you when one gets stuck, or when the storeroom is getting full.
- A **courier** (*Syncthing*) who keeps the same folder on your phone and on the server matching.
- A **notice board for sticky notes** (*Memos*).
- A **spare desk with your notebook on it** (*Obsidian in the browser*): the courier keeps the same notebook here as on your phone and laptop, so you can write in it from any computer in the house. The desk has a lock, and it is never put out on the street.

For each new shop you **tell the receptionist which room it is in** (a *Traefik route*), so visitors can find it by name. Then you write down **how each shop is backed up**, and how to **update** it. Every box has an exact model number (a *pinned version*), so nothing changes by surprise. You decide when to upgrade.

| In the story | The real thing |
|---|---|
| Sealed lunch box | Docker container |
| Control panel on the wall | Portainer |
| Home safe | Vaultwarden (password manager) |
| Locked copy in a far-away bank vault | Encrypted restic backup on Backblaze B2 |
| Photo album / PDF toolbox / sticky notes | Immich / Stirling-PDF / Memos |
| Night watchman | Uptime Kuma |
| Courier | Syncthing |
| Spare desk with your notebook | Obsidian desktop app streamed to a browser (LinuxServer image), on the Syncthing vault folder |
| Telling the receptionist the room | Traefik route file in `/opt/traefik/config/` |
| Exact model number | Pinned image tag |

### Services Being Deployed

| Service | Type | Port | Container | Purpose |
|---|---|---|---|---|
| **Portainer CE** | Docker | 9000, 9443 | CT101 | Docker container management UI |
| **Vaultwarden** | Docker | 8080 (internal) | CT101 | Self-hosted password manager |
| **Immich** | Docker | 2283 (internal) | CT101 | Photo library (Google Photos alternative) |
| **Stirling-PDF** | Docker | 8081 (internal) | CT101 | PDF editing tools |
| **Uptime Kuma** | Docker | 3001 (internal) | CT101 | Service uptime monitoring |
| **Syncthing** | Docker | 8384 (internal) | CT101 | File sync — phone/devices to server |
| **Memos** | Docker | 5230 (internal) | CT101 | Quick notes (Google Keep replacement) |
| **Obsidian (web UI)** | Docker | 3000 (internal) | CT101 | The Obsidian app in a browser, on the Syncthing vault |

### URL Access Map (After Phase 6)

| URL | Service | Underlying Port |
|---|---|---|
| `https://vault.yourdomain.com` | Vaultwarden | CT101:8080 → Traefik |
| `https://immich.yourdomain.com` | Immich | CT101:2283 → Traefik |
| `https://pdf.yourdomain.com` | Stirling-PDF | CT101:8081 → Traefik |
| `https://status.yourdomain.com` | Uptime Kuma | CT101:3001 → Traefik |
| `https://portainer.yourdomain.com` | Portainer | CT101:9000 → Traefik |
| `https://syncthing.yourdomain.com` | Syncthing | CT101:8384 → Traefik |
| `https://memos.yourdomain.com` | Memos | CT101:5230 → Traefik |
| `https://obsidian.yourdomain.com` | Obsidian (web UI) | CT101:3000 → Traefik |

> **All `*.yourdomain.com` URLs route through Traefik at 192.168.6.100 — not directly to CT101. OPNsense resolves them internally via split-DNS. All routes are HTTPS with auto-renewed Let's Encrypt certs via Cloudflare DNS challenge.**

### Storage Warning (NVMe-only Setup)

```
Total NVMe: ~500 GB
  Used (Proxmox OS + CT overhead): ~100 GB
  Available for Docker volumes: ~300 GB
  
Immich allocation: ~100 GB
  → DO NOT import your full photo library yet
  → Use only for NEW photos until HDD arrives (Phase HDD Migration)
```

---

## Testing & Verification Checklist

```
Phase 6 — Core Services
[ ] Docker installed in CT101: docker --version

--- Portainer ---
[ ] Portainer running: http://192.168.6.101:9000
[ ] Portainer admin account created

--- Vaultwarden ---
[ ] Vaultwarden container running: docker ps | grep vaultwarden
[ ] Vaultwarden accessible via HTTPS: https://vault.yourdomain.com (requires Step 6.3.3b first)
[ ] Earlier passwords and tokens (Phases 2–6) saved in Vaultwarden; master password, restic password and B2 key also kept off the server
[ ] Vaultwarden admin account created
[ ] Bitwarden app or extension on each device logs in to https://vault.yourdomain.com and fills in a saved login (Step 6.3.4c)
[ ] Vaultwarden USB backup done (encrypted JSON exported to USB drive)

--- Backblaze B2 Backup ---
[ ] restic installed in CT101: restic version
[ ] B2 bucket created with Object Lock enabled (no default retention until the D-24 test) and lifecycle "Keep only the last version of the file"
[ ] B2 application key limited to homelab-backups, Read and Write
[ ] /etc/restic-b2.env created with chmod 600
[ ] restic repo initialised: source /etc/restic-b2.env && restic -r "$RESTIC_REPO_BASE/vaultwarden" snapshots
[ ] Backup tested manually: /opt/vaultwarden/backup-to-b2.sh runs without error
[ ] Restore tested: /tmp/vw-restore/opt/vaultwarden/backup-stage/db.sqlite3 exists
[ ] Off-box copy of RESTIC_PASSWORD, the B2 key and the master password exists (paper + non-self-hosted manager) and a restore worked using only that copy
[ ] Cron job set for daily backup at 2 AM: crontab -l shows the entry
[ ] Immich: /opt/immich/backup-to-b2.sh runs and `restic -r "$RESTIC_REPO_BASE/immich" snapshots` shows a snapshot (after the pool exists, if you wait for it)
[ ] Scheduled Proxmox backup job exists (Datacenter → Backup), target tank-backups, keep-weekly=8 (after the pool exists)

--- Immich ---
[ ] Immich running: http://192.168.6.101:2283 (4 containers: server, machine-learning, redis, database)
[ ] Immich admin account created
[ ] Storage warning understood: new photos only until HDD arrives

--- Stirling-PDF ---
[ ] Stirling-PDF running: http://192.168.6.101:8081

--- Uptime Kuma ---
[ ] Uptime Kuma running: http://192.168.6.101:3001
[ ] Admin account created
[ ] All 8 monitors added (Vaultwarden, Immich, Stirling-PDF, Syncthing, Memos, Obsidian, Traefik, Proxmox)
[ ] All monitors showing UP (Syncthing, Memos and Obsidian may show DOWN until Steps 6.8–6.10 complete)

--- Syncthing ---
[ ] Syncthing running: http://192.168.6.101:8384
[ ] GUI password set
[ ] Phone paired as remote device
[ ] At least one shared folder configured and syncing
[ ] OPNsense DNS override added: syncthing.yourdomain.com → 192.168.6.100

--- Memos ---
[ ] Memos running: http://192.168.6.101:5230
[ ] Admin account created
[ ] OPNsense DNS override added: memos.yourdomain.com → 192.168.6.100

--- Obsidian (web UI) ---
[ ] ObsidianVault folder shared in Syncthing (server path /data/ObsidianVault) and opened as a vault on your laptop
[ ] /opt/obsidian/.env has CUSTOM_USER and PASSWORD, chmod 600; password saved in Vaultwarden
[ ] Obsidian container running: docker ps | grep obsidian
[ ] OPNsense DNS override added: obsidian.yourdomain.com → 192.168.6.100
[ ] https://obsidian.yourdomain.com asks for the login, then opens /config/ObsidianVault
[ ] A note made in the browser appears on your laptop
[ ] No public route: obsidian is not in any Cloudflare Tunnel config

--- Traefik Routes ---
[ ] /opt/traefik/config/ on CT100 has a route file for all 8 services (vault, portainer, immich, pdf, status, syncthing, memos, obsidian)
[ ] Traefik dashboard shows all 8 routers green: https://traefik.yourdomain.com

--- DNS & HTTPS ---
[ ] nslookup vault.yourdomain.com returns 192.168.6.100
[ ] nslookup memos.yourdomain.com returns 192.168.6.100
[ ] nslookup syncthing.yourdomain.com returns 192.168.6.100
[ ] https://vault.yourdomain.com → Vaultwarden ✅ (valid HTTPS cert)
[ ] https://immich.yourdomain.com → Immich ✅
[ ] https://pdf.yourdomain.com → Stirling-PDF ✅
[ ] https://status.yourdomain.com → Uptime Kuma ✅
[ ] https://portainer.yourdomain.com → Portainer ✅
[ ] https://syncthing.yourdomain.com → Syncthing ✅
[ ] https://memos.yourdomain.com → Memos ✅
[ ] https://obsidian.yourdomain.com → Obsidian (after login) ✅
```

---

## Troubleshooting

Each service's own problems are in its file. Index:

- [Portainer asks for a setup token, or says the instance timed out](02-install-portainer.md#problem-portainer-asks-for-a-setup-token-or-says-the-instance-timed-out) — Step 6.2
- [Immich shows only 2 containers running (missing one)](05-immich.md#problem-immich-shows-only-2-containers-running-missing-one) — Step 6.5
- [Traefik shows 502 Bad Gateway for a service URL](11-check-all-traefik-routes.md#problem-traefik-shows-502-bad-gateway-for-a-service-url) — Step 6.11
- [Immich ML containers high memory usage](05-immich.md#problem-immich-ml-containers-high-memory-usage) — Step 6.5
- [restic backup fails](04-backblaze-b2-backup-vaultwarden.md#problem-restic-backup-fails) — Step 6.4
- [`*.yourdomain.com` URL loads but shows wrong service](11-check-all-traefik-routes.md#problem-yourdomaincom-url-loads-but-shows-wrong-service) — Step 6.11
- [Docker out of disk space on CT101](01-install-docker-core-services-container.md#problem-docker-out-of-disk-space-on-ct101) — Step 6.1
- [Syncthing shows "Disconnected" for phone](08-syncthing.md#problem-syncthing-shows-disconnected-for-phone) — Step 6.8
- [Memos container starts but UI shows blank page or error](09-memos.md#problem-memos-container-starts-but-ui-shows-blank-page-or-error) — Step 6.9
- [Obsidian web UI stays black, or never finishes connecting](10-obsidian-browser.md#problem-obsidian-web-ui-stays-black-or-never-finishes-connecting) — Step 6.10
- [Obsidian container keeps restarting](10-obsidian-browser.md#problem-obsidian-container-keeps-restarting) — Step 6.10
- [Files named `.sync-conflict-…` appear in the vault](10-obsidian-browser.md#problem-files-named-sync-conflict--appear-in-the-vault) — Step 6.10

---

## Next Steps

**Phase 6 complete!** All personal services are running and accessible via `*.yourdomain.com` HTTPS URLs through Traefik.

**Phase 7 — [Storage & Device Backup](../phase-7-storage-device-backup/README.md):**
- Automatic ZFS snapshots (sanoid) and per-person Samba shares on the pool
- Back up the Mac (Time Machine), Windows PC (File History), Linux laptop and Android phone (Syncthing with server-side versioning)
- Open your files from any device over Tailscale; offsite copy of the device backups to B2

**Phase 8 — [Remote Access via Tailscale](../phase-8-remote-access/README.md):**
- Confirm the Tailscale subnet router and the app on your devices (both set up in Phase 2) and the DNS setting
- Test your services from outside your home network
- Apply the baseline ACL for family members
- A Cloudflare Tunnel for public dev/staging URLs is optional and not part of this build (design doc §3)

**Phase 9 — Dev Environment & CI/CD** *(guide not yet written)*:
- Gitea (self-hosted Git)
- Jenkins + SonarQube
- Container registry

---

*Last updated: 2026-12-24*
*Based on: HP EliteDesk 800 G4 SFF (i5-8500, 16GB DDR4, 500GB NVMe)*
*CT101: 192.168.6.101 (8GB RAM — 4GB until the RAM upgrade; 50GB with HDDs, 130GB without), Docker services*
*Immich: v1.91+ (pgvecto-rs, no Typesense)*
*B2 backup path: `s3:https://s3.<region>.backblazeb2.com/homelab-backups/vaultwarden`*
*New in this revision: Obsidian in the browser (step 6.10); Traefik routes, DNS tests, backups and updates are now Steps 6.11–6.14*

---

## Changelog

| Date | Change |
|---|---|
| 2026-05-01 | Initial Phase 3 (Core Services) guide written. |
| 2026-05-02 | Updated prerequisites/outcomes for Traefik integration, added route configuration, enhanced restic backup strategy. |
| 2026-05-04 | Added Syncthing and Memos, adjusted deployment targets/timeframes, enhanced Traefik routing configuration. |
| 2026-09-29 | Renumbered from Phase 3 to Phase 4 (file renamed `phase-3-core-services.md` → `phase-4-core-services.md`). |
| 2026-10-19 | Renumbered from Phase 4 to Phase 6 (file renamed `phase-4-core-services.md` → `phase-6-core-services.md`) to make room for the new Phase 1 (Hardware Selection); step numbers, cross-references and anchors updated, no other content changes. |
| 2026-10-19 | Fixed cross-references to Steps 6.8/6.9 (Syncthing, Memos) and to Phase 5 Step 5.6 (AdGuard Home install). |
| 2026-10-19 | Moved the backup key off the server (paper + a non-self-hosted password manager, with the circular-dependency reason and an off-box recovery test); replaced the realistic master-password example with a placeholder; Vaultwarden is now backed up from a `sqlite3 .backup` copy; Step 6.12 rewritten: Immich database dump plus files, Memos and Syncthing guidance, a scheduled weekly `vzdump` job to `tank-backups` with 8 weeks kept, and a host-config backup. |
| 2026-10-19 | Docker is installed from Docker's official apt repository with the Compose plugin (`docker compose` everywhere; the `version:` key removed from compose files); every image pinned to an exact tag checked on 2026-10-19; Immich rewritten on the official v3.3.3 compose (four containers, port 2283, `.env` with the database password, database on local disk, phone upload through the Immich app); Stirling-PDF compose updated to the current image and volumes; Syncthing hardened (global discovery off, fixed server address, Send Only camera folder); new Step 6.13 (updating, no Immich downgrades). |
| 2026-10-19 | Container and Proxmox addresses moved to the OPT1 subnet (`192.168.6.101` for CT101, `192.168.6.100` for Traefik/CT100, `192.168.6.10` for Proxmox). |
| 2026-10-19 | Object Lock described honestly: planned, untested with restic, and the B2 key may need `deleteFiles` for pruning; the Next Steps now describe the real Phase 7 (Tailscale) instead of a Cloudflare Tunnel / Nginx PM guide that was never written. |
| 2026-12-18 | OPNsense menu paths use the current Services → Unbound DNS → Overrides (was "DNS Resolver → Host Overrides"); host override steps list Type `A` and **Apply**. |
| 2026-12-20 | The OPNsense web UI address is now `https://router.yourdomain.com` (set up in Phase 2 Step 2.9) instead of `https://192.168.5.1`; DNS server, ping and ACL references keep the IP. |
| 2026-12-20 | The Proxmox web UI address is now `https://homelab.yourdomain.com` (certificate and port redirect from Phase 4 Step 4.9) instead of `https://192.168.6.10:8006`; SSH, scripts, diagrams and ACL tests keep the IP. |
| 2026-12-20 | AdGuard Home removed from the guide: its URL-map row, Uptime Kuma monitor, Traefik route and service, host-override row, test URL and checklist lines are gone; route and router counts are now 7. |
| 2026-12-20 | Step 6.5.0 added: choose a storage path before installing Immich — Path A (hard drives installed: create the pool first, bind-mount `tank/immich` at `/opt/immich/library`, import right away) or Path B (no drives: library on the NVMe, ~100 GB, move later). The database stays on the NVMe on both, per Immich's requirements page; 6.5.6 now applies to Path B only. |
| 2026-12-20 | CT101 RAM is now 8 GB after the planned 32 GB host upgrade (4 GB until then): the Immich RAM note quotes Immich's requirements page (was "not confirmed"); Stirling-PDF note, troubleshooting tip and footer updated. |
| 2026-12-20 | Added "The Story in Plain Words" (an everyday analogy for this phase, with a story-to-real-thing table) and an "In plain words" line under every step, for readers without an IT background. No technical content changed. |
| 2026-12-21 | Step 6.8.5 now installs Syncthing-Fork (F-Droid `com.github.catfriend1.syncthingfork`) instead of the discontinued official Syncthing app; Step 6.8.6 notes that sync is not backup and points to the new Phase 7; Step 6.12.1 gains a row for the device backups; "Next" and Next Steps point to the new Phase 7 — Storage & Device Backup; Remote Access is now Phase 8 and the planned phases are 9–13. |
| 2026-12-21 | New Step 6.10: Obsidian in the browser (LinuxServer `obsidian` image `v1.15.1-ls158`, port 3000 behind Traefik only, login via `CUSTOM_USER`/`PASSWORD`, vault shared through Syncthing as `/data/ObsidianVault`); Traefik routes, DNS tests, backups and updates renumbered to Steps 6.11–6.14; Obsidian added to the story, services and URL tables, Uptime Kuma (TCP Port monitor), `services.yml` (8 routes), DNS and test tables, backup and update tables, checklist, and three troubleshooting entries. |
| 2026-12-21 | Step 6.2 first-time setup: get the Portainer setup token from `docker logs` (required since 2.43 / 2.39.4, 5-minute window) and skip the Edge Compute screen; new troubleshooting entry for the token and timeout. |
| 2026-12-21 | Portainer pin bumped from `2.45.2` to `2.45.6` (shown as the latest by Portainer's own update notice). |
| 2026-12-21 | Every service step now ends with a "Route via Traefik" sub-step (OPNsense override, its own route file `/opt/traefik/config/<name>.yml` on CT100, HTTPS check): 6.2.1, 6.3.3b, 6.5.7, 6.6.4, 6.7.6, 6.8.9, 6.9.6, 6.10.6 (opening the vault is now 6.10.7). Step 6.11 is now "Check All Traefik Routes" instead of one big `services.yml`; checklist and troubleshooting point to the per-service files. |
| 2026-12-21 | Each "Route via Traefik" sub-step now says how changes apply: route files reload on save, `docker compose up -d --force-recreate` to retry a failed certificate or after editing Traefik's compose file or `.env`. |
| 2026-12-21 | Every sub-step from 6.3 on starts with a "Run on" line naming where its commands go: CT101 `core-svc`, CT100 `network-svc`, the Proxmox host, OPNsense, the laptop browser or the phone; route sub-steps say to `exit` CT100 afterwards; Step 6.14 says where updates run. |
| 2026-12-21 | All pins bumped to the latest releases (GitHub releases + Docker Hub tags checked 2026-12-21): Vaultwarden 1.38.0, Immich v4.0.0 (download URLs, `IMMICH_VERSION`, reference compose: new `./cache:/cache` mount, PostgreSQL 19 image, new Valkey digest), Stirling-PDF 3.6.2, Uptime Kuma 2.5.13, Syncthing v2.2.0-ls241, Memos 26.11.3 (calendar versioning), Traefik table row v3.8.3. |
| 2026-12-21 | New Step 6.3.4b: move the passwords and API tokens from Phases 2–6 into Vaultwarden (table of each secret, where it was made, item type and URI), save later logins as they are created, keep the master password, restic password and B2 key off the server too; checklist item added. |
| 2026-12-21 | Split into a folder: this README keeps the overview, checklist, troubleshooting and changelog; each step is now its own file (01-install-docker-core-services-container.md, 02-install-portainer.md, 03-vaultwarden.md, 04-backblaze-b2-backup-vaultwarden.md, 05-immich.md, 06-stirling-pdf.md, 07-uptime-kuma.md, 08-syncthing.md, 09-memos.md, 10-obsidian-browser.md, 11-check-all-traefik-routes.md, 12-test-dns-access-services.md, 13-backup-strategy.md, 14-updating-services.md). Was `docs/phase-6-core-services.md`. |
| 2026-12-24 | Step 6.4.3 matches the current Backblaze form, and restic uses B2's S3-compatible API instead of the `b2:` backend (Steps 6.4 and 6.13.1, checklist). |
| 2026-12-28 | New Step 6.3.4c: install the Bitwarden apps and browser extensions (Chrome, Firefox, Safari, iPhone, Android, Windows, macOS, Linux), point them at Vaultwarden, turn on autofill and sync; checklist item added. |
