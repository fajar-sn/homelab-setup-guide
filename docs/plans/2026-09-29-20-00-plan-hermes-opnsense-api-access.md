# Plan: Hermes Agent — Autonomous OPNsense Management via API
**Date:** September 29, 2026
**Status:** Draft / Under Review

> **Numbering note (2026-10-19):** this document was written before the phases were renumbered and uses the **old** numbers. Mapping — old → new: Phase 0→2 (OPNsense Installation), 1→3 (Preparation), 2→4 (Proxmox Installation), 3→5 (Network Services), 4→6 (Core Services), 5→7 (Remote Access), planned 6–10→8–12; the new Phase 1 is Hardware Selection. Files: `phase-0-opnsense-installation.md`→`phase-2-…`, `phase-1-preparation.md`→`phase-3-…`, `phase-2-proxmox-installation.md`→`phase-4-…`, `phase-3-network-services.md`→`phase-5-…`, `phase-4-core-services.md`→`phase-6-…`, `phase-5-remote-access.md`→`phase-7-…`. Step numbers shift the same way (Step 0.7 → Step 2.7, Step 3.11 → Step 5.11).

---

## Table of Contents
1. [Short Answer](#1-short-answer)
2. [Why This Needs More Care Than a Normal Integration](#2-why-this-needs-more-care-than-a-normal-integration)
3. [How OPNsense's API Actually Works](#3-how-opnsenses-api-actually-works)
4. [Recommended Safety Net](#4-recommended-safety-net)
5. [Implementation Steps](#5-implementation-steps)
6. [Trade-offs & Caveats](#6-trade-offs--caveats)
7. [Open Questions](#7-open-questions)

---

## 1. Short Answer

**Not previously documented in this repo — this is new.** OPNsense does have a real REST API with key/secret auth built for exactly this kind of machine-to-machine access, so it's technically straightforward. The part worth planning carefully is the scope you already chose: **full read-write**. That's the single highest-blast-radius integration in this entire homelab — worth pairing with a backup/rollback safety net before pointing Hermes at it, not after.

---

## 2. Why This Needs More Care Than a Normal Integration

OPNsense isn't just another service Hermes could manage — it's the thing every other recovery path in this guide depends on:

- **WAN/LAN/DHCP** — if Hermes misconfigures the LAN interface or IP, every device on `192.168.5.0/24` (including whatever Hermes itself is running on, if it's on this LAN) loses connectivity at the same moment.
- **DNS (Unbound/DNSBL)** — a broken resolver config breaks name resolution for the whole LAN, not just one service.
- **Tailscale (Phase 0 Step 0.7)** — this is the guide's whole remote-access story. If Hermes disables the Tailscale interface, changes the advertised route, or breaks the firewall rule allowing Tailscale traffic to the LAN, remote recovery is gone too — the same moment as the LAN/DHCP failure above, not as a separate fallback.

The compounding risk is that **all three can fail together from one bad change**, because they're all configured on the same box. Unlike a coding agent editing files in this git repo — where a bad change is a `git revert` away and doesn't affect your ability to keep working — a bad OPNsense change can mean physical console access is the only way back in, exactly like the very first steps of Phase 0.

This isn't a reason not to do it — full read-write is what you asked for, and OPNsense's API genuinely supports it. It's a reason to build in a backup/rollback path *before* the first real write, not after something breaks.

---

## 3. How OPNsense's API Actually Works

Confirmed against [OPNsense's own API docs](https://docs.opnsense.org/development/how-tos/api.html) and the `opnsense/core` source:

- **Auth:** HTTP Basic Authentication — the API key is the username, the API secret is the password, always over HTTPS. No separate token/OAuth flow.
- **Generating a key:** **System → Access → Users** → select (or create) a user → the API keys section on that user's page → **+** → downloads a one-time text file (`key=...` / `secret=...`, INI format).
  - **The secret is shown exactly once and is not retrievable again afterward** ("Secrets are not stored on OPNsense and can be downloaded only once" — per OPNsense's own docs). Save it immediately wherever Hermes reads its credentials from — **not into this git repo**, same rule this repo already applies to `credentials.md`.
- **Base URL pattern:** `https://192.168.5.1/api/<module>/<controller>/<action>` — e.g. `https://192.168.5.1/api/core/backup/download`. Full per-module reference: https://docs.opnsense.org/development/api.html.
- **Config backup/restore is a real, scriptable API**, confirmed directly from `BackupController.php` in the `opnsense/core` source (not just the GUI's Configuration → History page — that page is backed by the same mechanism):
  - `backupsAction($host)` — list available revisions
  - `downloadAction($host, $backup)` — pull a specific revision's `config.xml`
  - `diffAction($host, $backup1, $backup2)` — diff two revisions
  - `revertBackupAction($backup)` — roll back to a prior revision
  - Source: [`opnsense/core` — `Core/Api/BackupController.php`](https://github.com/opnsense/core/blob/master/src/opnsense/mvc/app/controllers/OPNsense/Core/Api/BackupController.php)

---

## 4. Recommended Safety Net

Given full read-write scope, I'd pair it with these — none of them reduce Hermes's actual capability, they just make a bad change recoverable:

1. **Dedicated API user, not root's key.** Create a separate user (e.g. `svc-hermes`) and generate the API key on *that* user, granted the same full effective privileges you want Hermes to have. This costs nothing in capability, but every change Hermes makes is then attributable to that user in OPNsense's own config history — not blended with your own manual root-login changes — and the key can be revoked/rotated independently if Hermes (or wherever it stores the secret) is ever compromised.
2. **Backup before every write.** Have Hermes call `/api/core/backup/download` (or confirm a fresh revision exists on **System → Configuration → History**) before it makes any config change, not just when something looks risky. This is the actual rollback path if a change breaks something — `revertBackupAction` is what undoes it.
3. **Treat WAN, LAN IP, and Tailscale (VPN → Tailscale) config as a manual-review tier**, even though the API key can technically touch them. OPNsense's own permission model works at the controller level, not "everything except these three specific settings," so this isn't something the API key itself can enforce — it has to be an instruction *you* give Hermes (in its own task/prompt config), backed by the backup/revert path in case it's ever overridden or ignored. These three are exactly the settings whose breakage removes every remote recovery path at once (see Section 2).
4. **Reach the API only over a trusted path** (LAN, or via the Tailscale subnet route from Phase 0 Step 0.7 — already set up, no extra network config needed) — not over the raw internet. OPNsense's API is served over its own self-signed cert by default (replacing it with a real one is a Phase 8 Hardening backlog item, not yet done in this guide), so avoid exposing it beyond LAN/Tailscale until that's addressed.

---

## 5. Implementation Steps

1. **System → Access → Users → +Add** → create `svc-hermes` (or similar dedicated name) → grant it the group/effective-privilege set you want Hermes to have. *(Exact field wording for "grant all controller access" varies slightly by OPNsense version — verify the actual checkbox/group name in your installed version's Users page rather than assuming a specific label here.)*
2. On that same user's page, generate an API key → **download the one-time key/secret file immediately** → store it wherever Hermes reads credentials from (its own secrets store or env var — not this repo).
3. Sanity-check from a shell first, before wiring up Hermes itself:
   ```bash
   curl -s -u <key>:<secret> https://192.168.5.1/api/core/firmware/status
   ```
   (add `-k` only if you haven't replaced the self-signed cert yet)
4. Point Hermes's OPNsense integration at `https://192.168.5.1` — reachable directly if Hermes runs on the LAN, or over the Tailscale subnet route (Phase 0 Step 0.7) if it runs elsewhere.
5. **First run: read-only dry run.** Have Hermes hit only GET-style endpoints first (firmware status, backup listing) and confirm you can see its activity reflected in **System → Configuration → History** before letting it make its first real write.

---

## 6. Trade-offs & Caveats

- Full read-write means a single bad change (or a leaked key) can reach every part of OPNsense's config — there's no scoped blast radius to fall back on with this option, by design.
- The API's self-signed cert means credentials should only ever travel over LAN or the Tailscale tunnel — never point this at a WAN-exposed endpoint.
- **I don't have verified specifics on Hermes Agent's own safety behavior** (whether it has a dry-run mode, a diff/confirmation step before destructive actions, or logs what it changed) — that matters a lot given the scope here, and is worth confirming on Hermes's side before relying on the OPNsense-side backup/revert path as your only safety net.

---

## 7. Open Questions

- What specific tasks is Hermes actually meant to do with this access (DNSBL entry maintenance? Firewall rule review? Full config-as-code management)? Full read-write was the chosen scope, but knowing the actual task list would help decide whether a narrower group membership gets you the same outcome with less exposure — worth revisiting once Hermes is actually in use here, not a blocker to starting.
