# Step 7.8: Optional: Web Browser Access with FileBrowser Quantum

**Phase:** [Phase 7 — Storage & Device Backup](README.md) · **Previous:** [Step 7.7: Open Your Files from Any Device](07-open-files-from-any-device.md) · **Next:** [Step 7.9: Offsite Copy to Backblaze B2](09-offsite-copy-backblaze-b2.md)  
**Created:** 2026-12-21 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** An optional web window into the storeroom, for previews and a phone-friendly page. Skip it if the file browser from Step 7.7 is enough.

Install this only if you want thumbnails, a web page that works on any of your devices without an app, or share links for people on your tailnet. It is an **addition to FUTO** (FUTO has no web file browser) — if you install it, add it to README's Deviations table.

**Which one:** [FileBrowser Quantum](https://github.com/gtsteffaniak/filebrowser) (Apache-2.0; "This repo will always be free and open-source"). Do **not** use the original FileBrowser: its README says it was archived on 2026-09-01 with "no further releases, bug fixes, or security fixes". Alternatives that were compared and why they were not picked are in the plan doc §9.3.

**Guardrails:**
- **Stable release only** — pin a `-stable` tag of the `gtstef/filebrowser` image, not the beta series (the 2.2.x beta notes list security fixes, including one rated high).
- **Tailscale only** — route it through Traefik as `files.yourdomain.com` the same way as other services: an OPNsense override plus `/opt/traefik/config/files.yml` on CT100 ([Phase 6 Step 6.11.4](../phase-6-core-services/11-check-all-traefik-routes.md#6114-how-to-add-a-future-service)), with the port from its docs; never publish it.
- **2FA on** for every user — Quantum supports "password + 2FA" and OIDC.
- **Mount the data read-only first** (`/opt/syncthing/data:/srv:ro` inside CT101), so it cannot change what Syncthing owns; give write access only to folders that need it.
- **Measure its memory** after a day of use. Its own comparison table says 512 MB minimum — not measured here.

The config file (`config.yaml`), the port and the login setup are in the project's docs ([filebrowserquantum.com](https://filebrowserquantum.com/)); they are **not reproduced here** because they were not tested for this guide.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-7-storage-device-backup.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
