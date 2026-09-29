# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository overview

This is a documentation-only repository: a personal homelab build guide (HP EliteDesk 800 G4 SFF running Proxmox VE, behind IndiHome CGNAT, with Tailscale for remote access). There is no application code, build system, CI, or linter — all content is Markdown. Changes here are documentation edits, not code changes.

## Structure

- `README.md` — top-level overview: architecture diagrams, hardware/storage tables, tech stack, the phase table (links to each `docs/phase-N-*.md`), post-restart recovery checklist, key IPs/ports reference, and the `.env` file conventions used *on the deployed server* (those `.env`/`.env.example` files live on the server, not in this repo).
- `docs/phase-N-<slug>.md` — the step-by-step setup guide, split into numbered phases (0: OPNsense installation, 1: preparation, 2: Proxmox installation, 3: network services, 4: core services, 5: remote access; phases 6–10 are planned but not yet written per the README's phase table).
- `docs/homelab-setup-guide.md` — a separate, larger reference/design document covering architecture rationale, trade-off comparisons, the full roadmap, and the HDD migration plan. This is the "why" companion to the phase docs' "how."
- `docs/plans/YYYY-MM-DD-HH-MM-plan-<slug>.md` — dated planning documents for future infrastructure changes (e.g. centralized Docker management). Follow this naming convention for new planning docs.
- `credentials.md` — **gitignored, contains live real secrets** (root/service passwords, real domain, real subnet). Never read, quote, echo, or commit this file. Docs elsewhere use placeholder values (`yourdomain.com`, `192.168.1.x`) on purpose — keep it that way when editing.

## Conventions

- **Phase doc template** — when editing or adding a phase doc, keep the existing structure: H1 title → H2 subtitle → `## Table of Contents` → `## Phase N Overview` → numbered `### Step N.M: <Title>` sections (with `#### N.M.x` sub-steps for command/config blocks) → `## Testing & Verification Checklist` → `## Troubleshooting` (`### Problem: ...` entries) → `## Next Steps`.
- **Keep README in sync** — if a phase doc's scope or status changes, update the corresponding row in README's phase table and any cross-referenced descriptions.
- **Shell snippets inside docs are instructions for the reader**, meant to run on the actual Proxmox host / LXC containers / Docker services being documented — not commands to execute against this repository itself.
- **Commit messages** follow `type(scope): description` (e.g. `docs(phase-3): ...`, `feat(implementation): ...`), with the scope typically matching the phase file or doc name being changed.
- **Created/updated dates & changelog** — every guide file (`README.md`, `docs/homelab-setup-guide.md`, and each `docs/phase-N-*.md`) carries a `**Created:** YYYY-MM-DD · **Last updated:** YYYY-MM-DD` line near the top (linking to `#changelog`) and a `## Changelog` section at the very end (a `| Date | Change |` table, newest entry last). When editing a guide file, update its `Last updated` date and append a changelog row — don't rewrite or reorder past entries.
