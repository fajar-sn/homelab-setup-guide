# Step 6.14: Updating the Services

**Phase:** [Phase 6 — Core Services](README.md) · **Previous:** [Step 6.13: Backup Strategy](13-backup-strategy.md) · **Next:** [Phase 6 checklist](README.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Learn how to update each app safely. Every app has an exact version number, so nothing changes until you decide.

Every image in this phase is pinned to an exact tag, so nothing changes until you change it. The tags below were the latest releases on 2026-12-21 (checked against each project's GitHub releases and Docker Hub):

| Service | Tag in this guide | Look up the newest release |
|---|---|---|
| Portainer | `portainer/portainer-ce:2.45.6` | github.com/portainer/portainer/releases |
| Vaultwarden | `vaultwarden/server:1.38.0` | github.com/dani-garcia/vaultwarden/releases |
| Immich | `IMMICH_VERSION=v4.0.0` in `/opt/immich/.env` | github.com/immich-app/immich/releases |
| Stirling-PDF | `stirlingtools/stirling-pdf:3.6.2` | github.com/Stirling-Tools/Stirling-PDF/releases |
| Uptime Kuma | `louislam/uptime-kuma:2.5.13` | github.com/louislam/uptime-kuma/releases |
| Syncthing | `lscr.io/linuxserver/syncthing:v2.2.0-ls241` | github.com/linuxserver/docker-syncthing/releases |
| Memos | `neosmemo/memos:26.11.3` | github.com/usememos/memos/releases |
| Obsidian (web UI) | `lscr.io/linuxserver/obsidian:v1.15.1-ls158` (checked 2026-12-21) | github.com/linuxserver/docker-obsidian/releases |
| Traefik (CT100) | `traefik:v3.8.3` | github.com/traefik/traefik/releases |

**To update one service:**

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`) for every service except Traefik, which runs on **CT100 `network-svc`** shell (`ssh root@192.168.6.100`, prompt `root@network-svc`) (`cd /opt/traefik`). Run the commands in that service's folder, e.g. `cd /opt/vaultwarden`.

1. **Read the release notes** for every version between yours and the new one and account for breaking changes (Immich's upgrade page: "you should read the release notes and account for any breaking changes").
2. **Back up first** ([Step 6.13](13-backup-strategy.md#step-613-backup-strategy); for Immich, the database dump).
3. **Change the tag** (the `image:` line, or `IMMICH_VERSION` in `.env`).
4. **Apply it:** `docker compose pull && docker compose up -d` — the commands Immich's [upgrade page](https://docs.immich.app/install/upgrading) gives.
5. **Check** the service and its logs.

> ⚠️ **Immich does not support downgrades:** "Downgrading to an earlier version, even within the same minor version, is not supported." If an update goes wrong, restore from the backup you took in step 2 instead of pinning an older tag.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-6-core-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
