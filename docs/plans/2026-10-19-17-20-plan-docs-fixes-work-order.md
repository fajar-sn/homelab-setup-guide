# Docs Fixes Work Order Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Bring the guide in line with the owner's 2026-10-19 decisions and the audit's approved fixes — host-side ZFS, security/backup fixes, network fixes, Docker/Immich fixes, the new server subnet, all documentation drift, and the FUTO Deviations table — without breaking links or step references.

**Architecture:** Documentation-only edits, grouped by topic in the audit's work order (§14). Each task ends with a structural check (`check_docs.py`, Task 0) plus task-specific greps, then one commit. Every new technical claim comes from a primary source read during the task; nothing is written from memory.

**Tech Stack:** Markdown, git, a small Python 3 check script kept *outside* the repo (this repo has no build system or CI, by design).

**Spec:** `docs/plans/2026-10-11-12-42-plan-futo-audit-and-fact-check.md` — §11 (drift list), §12 (decision register), §14 (work order), §19 (decisions given on 2026-10-19). Entry point: `docs/plans/2026-10-11-21-13-plan-session-handoff.md`. Read both before starting.

**Date:** October 19, 2026
**Status:** Draft — awaiting owner review. **Nothing in this plan has been executed.**

> **Numbering:** this plan uses the **new** phase numbers (Phase 1 hardware, 2 OPNsense, 3 preparation, 4 Proxmox, 5 network services, 6 core services, 7 remote access, planned 8–12, design-doc roadmap = §13). Older plan docs use the old numbers.

## Global Constraints

Copied from `CLAUDE.md`, the handoff and the owner's global rules; every task includes these.

- **`credentials.md` is gitignored and contains live secrets. Never read, quote, echo or commit it.** Docs use placeholders (`yourdomain.com`, `192.168.1.x`) on purpose — keep it that way.
- **FUTO conflicts:** "If FUTO and this repo conflict, do not silently pick one — present the conflict to the user and let them decide. Record every accepted difference as a row in README's 'Deviations from FUTO' table (topic, FUTO, this guide, why)." Check FUTO by heading (the page is ~700K characters; grep it, do not read it whole) before changing content on a topic FUTO covers.
- **Phase doc template:** H1 title → H2 subtitle → `## Table of Contents` → `## Phase N Overview` → numbered `### Step N.M: <Title>` sections (with `#### N.M.x` sub-steps for command/config blocks) → `## Testing & Verification Checklist` → `## Troubleshooting` (`### Problem: ...` entries) → `## Next Steps`.
- **Keep README in sync:** if a phase doc's scope or status changes, update the corresponding row in README's phase table and any cross-referenced descriptions.
- **Dates & changelog:** every guide file carries a `**Created:** YYYY-MM-DD · **Last updated:** YYYY-MM-DD` line near the top and a `## Changelog` table at the very end (newest entry last). When editing a guide file, update its `Last updated` date and append a changelog row — do not rewrite or reorder past entries.
- **Commit messages:** `type(scope): description`, scope = the phase file or doc name; end with the line `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`. **Do not push.** Ask the owner once, at the start of execution, whether to commit after each task; if they say no, skip every commit step.
- **Sources:** every new fact gets a primary source (official docs, man page, datasheet) named in a `Sources:` line like the existing phase docs. Never invent a URL or citation. If you cannot source something, write "I do not know" or "Based on general knowledge. Not confirmed." in the doc instead.
- **Destructive commands:** the docs may *describe* `badblocks -w`, `sg_format`, `zpool create`, `zpool destroy`, but each must sit behind an explicit warning and the pre-flight checks of Task 1. The assistant never runs anything against the server.
- **Shell snippets in docs are instructions for the reader**, run on the Proxmox host/LXC/Docker services — not against this repository.

## Decisions This Plan Implements

| ID | Decision (owner, 2026-10-19 unless noted) | Task |
|---|---|---|
| D-13 | ZFS on the Proxmox host; no TrueNAS VM, no HBA passthrough | 1 |
| D-27 | Stay at 16 GB RAM; upgrade only when needed | 1 |
| D-03 | No encryption at rest, plus a written drive-retirement wipe procedure (**deviation from FUTO**) | 1, 7 |
| D-25 | Drives already bought — document used-SAS caveats, rely on B2 backup | 1 |
| D-04 | Drive-failure alerts (ZED + `smartd`) | 1 |
| D-06 | NFS exports restricted to specific LXC IPs | 1 |
| D-01, D-22, D-23 | Backup key off-box; scheduled vzdump + retention; consistent DB backups | 2 |
| D-12, D-15, D-05, D-11 | No hardcoded Google DNS; Tailscale ACL baseline; IoT middle option (allow internet, block private ranges — owner, 2026-10-19 evening); HA addressing | 3 |
| D-10, D-07, D-08, D-21 | Docker in LXC with `keyctl`/nesting; official Docker apt repo + Compose v2; pinned images; Syncthing hardening | 4 |
| D-17 | Delete the optional OpenVPN section (contradicts "zero open ports", needs a public IP) | 6 |
| D-30 | Server subnet rewrite, case by case | 5 |
| §11 | All documentation-drift rows | 6 |
| D-14 | Stay on Proxmox | 7 (deviation row) |

**Not in this plan (still open or excluded):** D-02 Vaultwarden stance, D-09 Immich photo model, D-16 Cloudflare Tunnel, D-18 IP blocklists, D-19 exit node, D-20 DHCP service (re-evaluate), D-24 Object Lock (test first), D-26 scope additions, D-29 OPT1 rule shape. Tasks that touch these have a **Blocking input** line.

## Blocking Inputs From the Owner

Status as of 2026-10-19 (evening). Each answer is needed by the task named. **All of Q-A…Q-G and D-05 are now answered.** The HBA's bracket and firmware mode are still unconfirmed (Phase 1 marks them) but do not block any task here.

| ID | Question | Needed by | Status / answer |
|---|---|---|---|
| Q-A | Is `192.168.6.10/24` the permanent Proxmox host address, and is the host online on it? | Task 5 | **Yes** (owner), as the target. The host is **not yet** on `192.168.6.x`: both containers still sit on `192.168.15.x`. Check the host's own address with `ip -br a` before Task 5. |
| Q-B | Current IPs of CT100 and CT101; DHCP service in OPNsense | Tasks 5, 6 | **CT100** `network-svc`: 1024 MB, bridge `vmbr0`, `192.168.15.100/24`, gateway `192.168.15.1`. **CT101** `core-svc`: 4096 MB, bridge `vmbr0`, `192.168.15.101/24`, gateway `192.168.15.1`; its `net0` is named `network-svc` (probably a copy-paste slip — decide in Task 5). Both stopped. The owner says `192.168.15.x` is **not** the intended network; the audit already lists it as a stray typo (A22). **DHCP service: Kea**, as written in Phase 2. |
| Q-C | Pool layout | Task 1 | **One 2-way mirror of both installed drives now.** |
| Q-D | D-09: Immich photo model | Task 4 | **Decided 2026-10-19: Immich app upload + Syncthing for non-photo files** (differs from FUTO — Task 7 adds a Deviations row). Reasons — sources: [Immich backup docs](https://docs.immich.app/administration/backup-and-restore/) (the database and the files must be backed up together either way) and [Immich external libraries](https://docs.immich.app/features/libraries/) (albums and edits on external assets live only in Immich; moving a file loses them). |
| Q-E | D-16: Cloudflare Tunnel | Task 6 | **Decided 2026-10-19: relabel as "optional, not part of this build"** (dev/staging only; nothing in the core stack depends on it). Reason: the owner does not want a runtime dependency on Cloudflare being up. |
| Q-F | D-02: Vaultwarden | Task 7 | **Both**: self-hosted Vaultwarden and a hosted manager. |
| Q-G | D-29: OPT1 firewall rule | Tasks 3, 5 | **Keep** "allow OPT1 net → any". |
| D-05 | IoT firewall shape | Task 3 | **Middle option**: allow internet, block all private ranges (RFC1918 alias), allow DNS/NTP/Home Assistant. Not full default-deny. This differs from FUTO — Task 7 adds a Deviations row. |

## Review Focus

Failure modes the spec implies but no single task's tests would catch; each has a pinning check in the task named.

1. **A command in the docs destroys data before the checks are done** (pool create, `sg_format`, `badblocks -w` placed ahead of the protection-format check) — Task 1, Step 6 (order check).
2. **The subnet rewrite changes the OPNsense LAN address (`192.168.5.1`) or breaks access from mesh clients** (Traefik allowlist, NFS scope, split-DNS) — Task 5, Steps 4–6 (KEEP list asserted by grep).
3. **A real secret or realistic-looking credential lands in a doc** (master-password literal, AdGuard password, Tailscale emails, B2 keys) — Tasks 2, 3, 6 (`--absent` checks plus a manual placeholder read).
4. **Headings change and silently break anchors or step references** (new or removed steps, renumbered sub-steps) — every task (`check_docs.py` must print `OK` before commit).
5. **README, design doc and phase docs disagree after the rewrite** (RAM "mandatory 32 GB", TrueNAS, weekly vzdump, Stage A/B) — Tasks 1, 2, 8 (cross-file greps in Task 8).

## File Structure

| File | Responsibility | Tasks |
|---|---|---|
| `README.md` | Overview, hardware tables, phase table, `.env` conventions, **Deviations from FUTO** table | 1, 2, 5, 7, 8 |
| `docs/homelab-setup-guide.md` | Design/rationale doc: storage plan (§6), OS/software stack (§7), IoT VLAN/HA (§12), roadmap (§13), HDD migration plan (§14), buying guide (§15) | 1, 3, 4, 5, 6 |
| `docs/phase-1-hardware-selection.md` | Hardware criteria and actual build | 1 (link/consistency only) |
| `docs/phase-2-opnsense-installation.md` | Router/firewall, OPT1/OPT2, Tailscale on OPNsense | 3, 5, 6 |
| `docs/phase-4-proxmox-installation.md` | Proxmox install, network, storage, vzdump | 2, 3, 5 |
| `docs/phase-5-network-services.md` | LXC creation, AdGuard Home, Traefik | 3, 4, 5, 6 |
| `docs/phase-6-core-services.md` | Docker services, Vaultwarden, B2 backup, Immich, Syncthing | 2, 4, 5 |
| `docs/phase-7-remote-access.md` | Tailscale, ACLs, optional OpenVPN | 3, 5, 6 |
| `docs/plans/…-futo-audit-and-fact-check.md`, `…-session-handoff.md` | Record status of each decision | 8 |
| `CLAUDE.md` | Repository guidance (pointer to the work-in-progress bullet) | 8 |

---

### Task 0: Verification harness

**Files:**
- Create (outside the repo, e.g. in the session scratchpad): `check_docs.py`

**Interfaces:**
- Produces: command `python3 "$CHECK"` run from the repo root, where `$CHECK` is the path you saved the script to. Flags: `--absent REGEX FILE` (fail if the regex occurs), `--present REGEX FILE` (fail if it does not). Exit code 1 on any problem. Every later task uses it.

- [ ] **Step 1: Save the script**

Save exactly this as `check_docs.py` outside the repo and set `CHECK` to its path:

````python
#!/usr/bin/env python3
"""Consistency checks for the homelab guide (run from the repo root).

  check_docs.py                      run all structural checks
  check_docs.py --absent REGEX FILE  also assert REGEX does not occur in FILE (repeatable)
  check_docs.py --present REGEX FILE also assert REGEX occurs in FILE (repeatable)

Structural checks (guide files only: README.md, CLAUDE.md, docs/*.md):
  1. every [text](file#anchor) / (#anchor) link resolves to a real heading
  2. every phase-N-slug.md reference names a file that exists
  3. every "Step N.M[.x]" reference names a real heading id in a phase doc
  4. every "Phase P Step S.x" / "Step S.x in Phase P" has P == S
Skips docs/plans/ (historical) and everything after "## Changelog" in a file.
Exit code 1 if anything fails.
"""
import re, glob, os, sys

GUIDE = ['README.md', 'CLAUDE.md'] + sorted(glob.glob('docs/*.md'))
NUM = r'\d+\.\d+(?:\.\d+)?'
STEP_LIST = re.compile(r'\b[Ss]teps?\s+(' + NUM + r'(?:\s*(?:\+|and|&|/|,|–)\s*' + NUM + r')*)')


def read(f):
    return open(f, encoding='utf8').read().split('\n')


def body(lines):
    """(lineno, text) before the Changelog section."""
    for i, l in enumerate(lines, 1):
        if re.match(r'^##\s+Changelog\b', l):
            return
        yield i, l


def slug(text):
    t = text.strip().lower()
    t = re.sub(r'\[([^\]]*)\]\([^)]*\)', r'\1', t)
    t = t.replace('`', '').replace('*', '')
    t = re.sub(r'[^\w\- ]', '', t)
    return t.replace(' ', '-')


def heading_slugs(lines):
    seen, out, fence = {}, set(), False
    for l in lines:
        if l.lstrip().startswith('```'):
            fence = not fence
            continue
        m = None if fence else re.match(r'^#{1,6}\s+(.*?)\s*#*\s*$', l)
        if m:
            s = slug(m.group(1))
            n = seen.get(s, 0)
            seen[s] = n + 1
            out.add(s if n == 0 else f'{s}-{n}')
    return out


def main(argv):
    absent, present = [], []
    it = iter(argv)
    for a in it:
        if a in ('--absent', '--present'):
            rx, f = next(it), next(it)
            (absent if a == '--absent' else present).append((rx, f))
    data = {f: read(f) for f in GUIDE}
    problems = []

    # 1. anchors
    slugs = {f: heading_slugs(l) for f, l in data.items()}
    link = re.compile(r'\]\(([^)#\s]*)#([^)\s]+)\)')
    n_links = 0
    for f, lines in data.items():
        for i, l in body(lines):
            for m in link.finditer(l):
                path, frag = m.groups()
                if path.startswith('http'):
                    continue
                n_links += 1
                tgt = f if path == '' else os.path.normpath(os.path.join(os.path.dirname(f), path))
                if tgt not in slugs or frag not in slugs[tgt]:
                    problems.append(f'UNRESOLVED anchor {f}:{i} -> {path}#{frag}')

    # 2. phase file refs
    existing = {os.path.basename(f) for f in glob.glob('docs/*.md')}
    for f, lines in data.items():
        for i, l in body(lines):
            for m in re.finditer(r'phase-\d+-[a-z-]+\.md', l):
                if m.group(0) not in existing:
                    problems.append(f'MISSING file {f}:{i} -> {m.group(0)}')

    # 3 + 4. step refs
    ids = set()
    for f in glob.glob('docs/phase-*.md'):
        for l in read(f):
            m = re.match(r'^#{2,6}\s+(?:Step\s+)?(' + NUM + r')\b', l)
            if m:
                ids.add(m.group(1))
    for f, lines in data.items():
        for i, l in body(lines):
            for m in STEP_LIST.finditer(l):
                for n in re.findall(NUM, m.group(1)):
                    if n not in ids:
                        problems.append(f'DANGLING step {f}:{i} -> Step {n}')
            for m in re.finditer(r'Phase (\d+) Steps? (\d+)\.\d+|Steps? (\d+)\.\d+(?:\.\d+)? in Phase (\d+)', l):
                p, s = m.group(1) or m.group(4), m.group(2) or m.group(3)
                if p != s:
                    problems.append(f'WRONG-PHASE {f}:{i} -> Phase {p} vs Step {s}.x')

    # optional assertions
    for rx, f in absent:
        for i, l in enumerate(read(f), 1):
            if re.search(rx, l):
                problems.append(f'STILL PRESENT {f}:{i} /{rx}/ :: {l.strip()[:90]}')
    for rx, f in present:
        if not any(re.search(rx, l) for l in read(f)):
            problems.append(f'MISSING TEXT {f} /{rx}/')

    print(f'checked {n_links} anchor links, {len(ids)} step ids, {len(GUIDE)} guide files')
    for p in problems:
        print('  ' + p)
    print('OK' if not problems else f'FAILED: {len(problems)} problem(s)')
    return 1 if problems else 0


if __name__ == '__main__':
    sys.exit(main(sys.argv[1:]))
````

- [ ] **Step 2: Run it on the unmodified repo**

Run (repo root): `python3 "$CHECK"`
Expected: `OK` (at the time of writing: 144 anchor links, 244 step ids, 10 guide files; the counts will drift as you edit).

- [ ] **Step 3: Prove it can fail**

Run:
```bash
rm -rf /tmp/neg && mkdir /tmp/neg && cp -R README.md CLAUDE.md docs /tmp/neg/
sed -i '' 's/#13-full-roadmap/#99-nope/' /tmp/neg/README.md      # GNU sed: drop the ''
(cd /tmp/neg && python3 "$CHECK")
```
Expected: `FAILED: 1 problem(s)` with `UNRESOLVED anchor README.md:… -> docs/homelab-setup-guide.md#99-nope`. (Use the scratchpad instead of `/tmp` if your harness provides one.)

No commit (nothing in the repo changed).

---

### Task 1: Host-side ZFS storage plan (D-13, D-27, D-03, D-25, D-04, D-06)

**Blocking input:** Q-C (pool layout).

**Files:**
- Modify: `README.md` — the `TrueNAS Scale VM` row in the tech-stack table (grep `TrueNAS Scale VM`), the storage-stage table and bullets (grep `Stage A`, `WD Red`), every "32 GB" RAM statement (grep `32 GB`)
- Modify: `docs/homelab-setup-guide.md` — §1 comparison row (grep `No TrueNAS VM`), §6 Storage Planning, §7 table row (grep `~~TrueNAS~~`), §13 roadmap mentions (grep `TrueNAS`), §14 HDD Migration Plan (grep `^## 14`), §15 buying-guide Priorities 2–4 (grep `^### Priority [234]`)
- Read only: `docs/phase-1-hardware-selection.md` (must stay consistent with what you write)

**Interfaces:**
- Consumes: decisions D-13, D-27, D-03, D-25 (§19 of the spec); Q-C answer.
- Produces (names Tasks 2 and 4 rely on): ZFS pool `tank`; datasets keep the names already in the current §14 dataset table (read them, do not rename); Proxmox **directory storage ID `tank-backups`** pointing at `/tank/backups` (vzdump target for Task 2); NFS exports restricted per Step 4 below.

- [ ] **Step 1: Read the current text and FUTO**

Run:
```bash
grep -n "TrueNAS\|Stage A\|Stage B\|WD Red\|SATA card\|32 GB\|32GB" README.md docs/homelab-setup-guide.md | cut -c1-140
grep -n "^## " docs/homelab-setup-guide.md
```
Read §6, §7 and §14 in full. Then grep the FUTO page by heading for ZFS, Samba, backups and SMART/alert emails and note what it says (FUTO uses native ZFS + Samba on the host OS, so host-side ZFS **aligns** with FUTO; encryption does not).

- [ ] **Step 2: Read the primary sources you will cite**

Read (and keep the exact wording for a `Sources:` line): `zpool-create(8)`, `zpoolprops(7)`, `zfsprops(7)` (compression, atime, ashift guidance), `zed(8)` and `zed.rc` (`ZED_EMAIL_ADDR`), `zpool-replace(8)`, `zpool-scrub(8)` (all OpenZFS docs); the Proxmox ZFS-on-Linux wiki (ARC, scrub timer, ZED); `smartd.conf(5)` and smartmontools SCSI notes; `sg_format(8)`, `sg_readcap(8)`, `sg_sanitize(8)` (sg3_utils); `exports(5)`; the Seagate ST4000NM0023 product manual 100671510 Rev F. If a flag or value is not in these, write "not confirmed" in the doc.

- [ ] **Step 3: Rewrite README storage rows**

Replace the `TrueNAS Scale VM … blocked until HDD added` row with: ZFS pool on the Proxmox host (2 used SAS drives behind an HBA), status "after pre-flight checks and burn-in". Replace "32 GB mandatory" wording everywhere with: 16 GB is enough without a NAS VM; plan 32 GB if the Home Assistant OS VM and heavier services run together. Replace WD Red Plus / SATA-card text with the installed hardware (see Phase 1 Step 1.5). Keep the offsite-backup line.

- [ ] **Step 4: Rewrite design doc §6, §7 and §14**

Rewrite §14 ("HDD Migration Plan", anchor `#14-hdd-migration-plan` must survive — README links to it) as a host-side ZFS runbook with these sections in this order. Each destructive command appears only after the pre-flight section and carries a warning:
1. **Pre-flight (read-only):** HBA is in IT mode; `sg_readcap -l` shows `PROT_EN=0` and 512-byte blocks for both drives (if not, stop — `sg_format` re-formats and destroys data; runtime 7.6 h without verify, 15.3 h with verify per the Seagate manual); SMART baseline recorded.
2. **Burn-in plan** (owner agrees before running).
3. **Pool creation** — one `zpool create` command for the layout chosen in Q-C, using `/dev/disk/by-id/…` paths, with every option justified by the man page you read in Step 2 (state the `ashift` you chose and its source), compression and `atime` settings, **no encryption** (D-03).
4. **Datasets** (keep the current names under `tank/`).
5. **NFS and Samba on the host** — NFS exports restricted to the specific LXC IPs (D-06), the backups and Vaultwarden datasets not exported to the whole subnet; Samba on the host (or in an LXC with a bind mount — mark "not confirmed").
6. **Alerts (D-04):** ZED email (`ZED_EMAIL_ADDR`) and `smartd` health mail; name the mail relay as an open item if none is configured; how to test the alert.
7. **Scrub:** how to confirm the monthly scrub timer is active (`systemctl list-timers`); do not claim a schedule you did not verify.
8. **Replace a failed drive** (`zpool replace`).
9. **Drive-retirement wipe procedure (D-03):** working drives only, using the sg3_utils tool you confirmed in Step 2; state plainly that a dead drive cannot be wiped, which is the accepted cost of option A.

Rewrite §6 and §7 to match (no TrueNAS VM instructions; keep a short "why not a TrueNAS VM" note citing the TrueNAS hardware guide wording recorded in spec §6.3). Update §15 Priorities 2–4: the HBA and drives are already bought; keep prices out.

- [ ] **Step 5: Link Phase 1**

In `docs/phase-1-hardware-selection.md` Step 1.4, add a link to the new §14 runbook and remove any statement that no longer matches.

- [ ] **Step 6: Verify, including the order check**

Run:
```bash
python3 "$CHECK" \
  --absent 'Mandatory then|32 ?GB.*[Mm]andatory|[Mm]andatory.*32 ?GB' docs/homelab-setup-guide.md \
  --absent 'Scale VM.*blocked' README.md
grep -n "TrueNAS" README.md docs/*.md | cut -c1-140
python3 - <<'EOF'
import re
s=open('docs/homelab-setup-guide.md',encoding='utf8').read()
sec=s[s.index('\n## 14.'):s.index('\n## 15.')]
pos=lambda p: (m.start() if (m:=re.search(p,sec)) else -1)
pre,burn,create=pos(r'sg_readcap'),pos(r'[Bb]urn-in'),pos(r'zpool create')
assert -1 not in (pre,burn,create) and pre<create and burn<create, ('order wrong',pre,burn,create)
print('order OK: pre-flight and burn-in come before zpool create')
EOF
```
Expected: `OK`; every remaining `TrueNAS` hit is a comparison or "why not" note (none is an instruction to create a TrueNAS VM); `order OK`.

- [ ] **Step 7: Dates, changelog, commit**

Update `Last updated` and append one changelog row in `README.md` and `docs/homelab-setup-guide.md` (and Phase 1 if edited). Then:
```bash
git add README.md docs/homelab-setup-guide.md docs/phase-1-hardware-selection.md
git commit -m "docs(storage): move ZFS to the Proxmox host, drop TrueNAS VM, stay at 16 GB

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>"
```

---

### Task 2: Security and backup fixes (D-01, D-22, D-23)

**Blocking input:** none (D-24 Object Lock is excluded).

**Files:**
- Modify: `docs/phase-6-core-services.md` — Step 6.3 (grep `VaultMaster`), Step 6.4 (grep `RESTIC_PASSWORD`), Step 6.12 (grep `vzdump`)
- Modify: `docs/phase-4-proxmox-installation.md` — the manual vzdump example (grep `vzdump 100`)
- Modify: `README.md` — the `vzdump` row (grep `Weekly LXC snapshots`) and the `.env` table row for `/etc/restic-b2.env`
- Modify: `docs/homelab-setup-guide.md` — backup priorities (grep `Priority 4 — Proxmox LXC backup`)

**Interfaces:**
- Consumes: Proxmox storage `tank-backups` (Task 1).
- Produces: a scheduled backup job description other docs may cite; the placeholder `<your-strong-master-password>`.

- [ ] **Step 1: Read FUTO and the sources**

Grep FUTO headings for backups, password manager, key storage, vzdump/Proxmox backup. Read the Proxmox vzdump / backup-job documentation (schedule, `prune-backups`), the Vaultwarden wiki backup page (`sqlite3 .backup`), and the restic documentation on repository passwords.

- [ ] **Step 2: D-01 — move the backup key off-box**

In Step 6.4, replace "store in Vaultwarden" (grep `store in Vaultwarden`) with: store `RESTIC_PASSWORD`, the B2 application key and the Vaultwarden master password (1) on paper kept away from the server and (2) in a password manager that is **not** the self-hosted one. Add two sentences explaining the circular dependency (restic backs up the vault, so a vault stored only in itself loses the key to its own backup). Add a recovery test: restore a file from B2 using only the off-box copy.

- [ ] **Step 3: Remove realistic credential literals**

Replace `VaultMaster@2026!Secure` with `<your-strong-master-password>` in Step 6.3.

- [ ] **Step 4: D-22 — scheduled vzdump, retention, location**

In Step 6.12 and the Phase 4 example: add a scheduled backup job (Datacenter → Backup, exact UI path and CLI per the Proxmox docs), weekly, retention equal to FUTO's 56 days expressed through `prune-backups` as the docs define it, target storage `tank-backups` (not the same NVMe as the guests), and a step that also saves `/etc/pve`, `/etc/network/interfaces` and `/etc/hosts` to the pool. Remove "Weekly" wording anywhere no job exists, and update the README `vzdump` row to describe the real job and target.

- [ ] **Step 5: D-23 — consistent database backups**

Replace plain file copies of live databases: Vaultwarden via `sqlite3 <db> ".backup '<dest>'"` (Vaultwarden wiki); Immich via a database dump taken from the database container, and add the Immich database to the backup set; for Syncthing and Memos, state whether to stop the container or use their documented export. Show each command with placeholders only.

- [ ] **Step 6: Verify**

Run:
```bash
python3 "$CHECK" \
  --absent 'VaultMaster@2026' docs/phase-6-core-services.md \
  --absent 'store in Vaultwarden' docs/phase-6-core-services.md \
  --absent 'Weekly LXC snapshots to local NVMe' README.md \
  --present 'prune-backups|keep-weekly' docs/phase-6-core-services.md
```
Expected: `OK`. Then read the changed paragraphs once for real-looking secrets (placeholders only).

- [ ] **Step 7: Dates, changelog, commit**

Update `Last updated` and add a changelog row in each edited file, then:
```bash
git add README.md docs/homelab-setup-guide.md docs/phase-4-proxmox-installation.md docs/phase-6-core-services.md
git commit -m "docs(phase-6): move backup key off-box, schedule vzdump, make DB backups consistent

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>"
```

---

### Task 3: Network fixes (D-12, D-15, D-05, D-11)

**Blocking input:** Q-G (OPT1 rule shape) for the OPT1 wording; D-20 (DHCP service) is excluded — do not change which DHCP service the guide uses.

**Files:**
- Modify: `docs/phase-4-proxmox-installation.md` — DNS fields and `dns-nameservers` (grep `8\.8\.8\.8`)
- Modify: `docs/phase-5-network-services.md` — container DNS settings and the Traefik `lan-only` allowlist (grep `192.168.50`)
- Modify: `docs/phase-7-remote-access.md` — Step 7.7.3 (grep `Access Control Lists`)
- Modify: `docs/phase-2-opnsense-installation.md` — the access-control note (grep `Access control note`) and OPT1/IoT rule text (grep `IoT`)
- Modify: `docs/homelab-setup-guide.md` — §12 IoT VLAN & Home Automation and the VLAN firewall section (grep `^## 12`, `lan-only`)

**Interfaces:**
- Consumes: OPNsense address on the server's subnet (`192.168.6.1`, D-28/D-30).
- Produces: a baseline Tailscale ACL example other docs may cite.

- [ ] **Step 1: Read FUTO and the sources**

Grep FUTO headings for DNS-through-router, VLAN/IoT isolation, Tailscale/VPN scope, Home Assistant addressing. Read the OPNsense Unbound docs (which interfaces it listens on), the Tailscale ACL documentation page, and the Home Assistant docs on network addressing.

- [ ] **Step 2: D-12 — no hardcoded Google DNS**

In Phase 4, replace `8.8.8.8`/`8.8.4.4` for the Proxmox host with OPNsense's address on the host's subnet, and remove the "change later" note. Do the same for CT100/CT101. Add a prerequisite check: Unbound listens on the server's interface and the firewall rule allows DNS to the router; show how to test (`dig @<router> …`).

- [ ] **Step 3: D-15 — Tailscale ACL baseline**

Promote Step 7.7.3 from "Optional" to part of the baseline. Copy the ACL example from the official Tailscale page (do not hand-write the syntax), using placeholders (`family@example.com`, `tag:server`): family members reach only the services they need; the owner alone reaches OPNsense and Proxmox admin. Update the access-control notes in Phases 2 and 7 to point at it.

- [ ] **Step 4: D-05 — IoT firewall, middle option (owner decision)**

Write the IoT firewall as: pass DNS and NTP to OPNsense, pass the Home Assistant ports it needs, **block IoT → an RFC1918 alias** (all private ranges), then allow IoT → internet. Remove `192.168.50.0/24` from the Traefik `lan-only` allowlist. State plainly that this is **not** FUTO's default-deny allow-list, that a compromised device can still reach the internet, and that tightening to per-device internet rules is the next step if you want it. Task 7 records the deviation.

- [ ] **Step 5: D-11 — Home Assistant addressing**

Use a DHCP reservation for the HAOS VM and the IP address in the Home Assistant app, not `homeassistant.local`; drop the redundant Tailscale add-on. Reword the "FUTO-aligned" label so it does not claim alignment where the section diverges.

- [ ] **Step 6: Verify**

Run:
```bash
python3 "$CHECK" \
  --absent '8\.8\.8\.8|8\.8\.4\.4' docs/phase-4-proxmox-installation.md \
  --absent '192\.168\.50\.0/24.*(allow|lan-only)|lan-only.*192\.168\.50' docs/phase-5-network-services.md \
  --absent 'homeassistant\.local' docs/homelab-setup-guide.md
```
Expected: `OK`. (A connectivity test that pings `8.8.8.8` *from an IoT device* is legitimate and is not checked.)

- [ ] **Step 7: Dates, changelog, commit**

Update `Last updated` and add a changelog row in each edited file, then:
```bash
git add docs/phase-2-opnsense-installation.md docs/phase-4-proxmox-installation.md docs/phase-5-network-services.md docs/phase-7-remote-access.md docs/homelab-setup-guide.md
git commit -m "docs(network): route DNS through OPNsense, baseline Tailscale ACLs, restrict IoT to internet-only

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>"
```

---

### Task 4: Docker, Immich and Syncthing (D-07, D-08, D-10, D-21)

**Blocking input:** Q-D (D-09, Immich photo model) before Step 5.

**Files:**
- Modify: `docs/phase-5-network-services.md` — Step 5.5 "Create Core Services Container"
- Modify: `docs/phase-6-core-services.md` — Step 6.1 (Docker install), image tags in Steps 6.2, 6.3, 6.5, 6.6, Step 6.5 (Immich), Step 6.8 (Syncthing)
- Modify: `docs/homelab-setup-guide.md` — compose snippets (grep `:latest`)
- Modify: `README.md` — `.env` conventions table if the Immich variables change

**Interfaces:**
- Consumes: Q-D answer.
- Produces: the `.env` variables for Immich (`IMMICH_VERSION`, `DB_PASSWORD`, `UPLOAD_LOCATION`, `DB_DATA_LOCATION`) that Task 2's backup step refers to.

- [ ] **Step 1: Read FUTO and the sources**

Grep FUTO headings for Docker, Immich, Syncthing. Read the Proxmox documentation/wiki on container features (`keyctl`, `nesting`), Docker's official Debian installation page (apt repository, Compose plugin), the current official Immich Docker Compose docs and `example.env` (note the release version you read and its date), and the Syncthing documentation for global discovery, listen/advertised addresses and folder type "Send Only".

- [ ] **Step 2: D-10 — `keyctl` and nesting for Docker in the unprivileged LXC**

In Step 5.5 add enabling `keyctl` and `nesting` for CT101 (UI path and `pct set` equivalent per the Proxmox docs) and a short security note: unprivileged + nesting is supported by Proxmox; a VM is the alternative for maximum isolation. Add a check (`docker run --rm hello-world` inside CT101 works).

- [ ] **Step 3: D-07 — official Docker install, Compose v2**

In Step 6.1 replace the `docker.io` / Compose v1 install with the official apt-repository commands copied from Docker's page, installing the Compose plugin. Change every `docker-compose …` command in the guide to `docker compose …`. Remove the top-level `version:` key from compose files.

- [ ] **Step 4: D-08 — pin image tags**

Replace each `:latest` in the guide with an exact tag you looked up on the project's release page at execution time (write the tag and the date you checked in a comment; do not guess a version). Pin Immich and Vaultwarden first. Add an "Updating" subsection: read the release notes, change the tag, `docker compose pull && docker compose up -d`, note that Immich does not support downgrades.

- [ ] **Step 5: Rewrite the Immich step on the current release compose**

Replace the stale compose (wrong port, old database image, no machine-learning container) with the current official one: services `immich-server`, `immich-machine-learning`, `redis`, `database`; port `2283:2283`; a `.env` with the four variables above; secrets only in `.env`; the database directory on local disk, not on a network share (the official `example.env` says "Network shares are not supported for the database"). Follow the Q-D answer for photo storage (external library mounted read-only vs app upload). Fix the claims in README and elsewhere that describe containers or paths that are not configured.

- [ ] **Step 6: D-21 — Syncthing hardening**

Add: global discovery off, a fixed address instead of dynamic discovery, and the phone camera folder (DCIM) as Send Only, using option names from the Syncthing docs and FUTO's wording where it applies.

- [ ] **Step 7: Verify**

Run:
```bash
python3 "$CHECK" \
  --absent ':latest' docs/phase-6-core-services.md \
  --absent 'docker-compose ' docs/phase-6-core-services.md \
  --absent 'docker\.io|get\.docker\.com' docs/phase-6-core-services.md \
  --absent "^version: ['\"]?3" docs/phase-6-core-services.md \
  --present '2283:2283' docs/phase-6-core-services.md \
  --present 'keyctl' docs/phase-5-network-services.md
```
Expected: `OK`.

- [ ] **Step 8: Dates, changelog, commit**

Update `Last updated` and add a changelog row in each edited file, then:
```bash
git add README.md docs/homelab-setup-guide.md docs/phase-5-network-services.md docs/phase-6-core-services.md
git commit -m "docs(phase-6): official Docker install, pinned images, current Immich compose, Syncthing hardening

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>"
```

---

### Task 5: Server subnet rewrite (D-30)

**Blocking inputs:** Q-A (host address), Q-B (CT100/CT101 IPs), Q-G (OPT1 rule). Do not start without Q-A and Q-B.

**Files:**
- Modify (any that contain `192.168.5.`): `README.md`, `docs/homelab-setup-guide.md`, `docs/phase-2-opnsense-installation.md`, `docs/phase-3-preparation.md`, `docs/phase-4-proxmox-installation.md`, `docs/phase-5-network-services.md`, `docs/phase-6-core-services.md`, `docs/phase-7-remote-access.md`

**Interfaces:**
- Consumes: host address, CT100/CT101 addresses (answers to Q-A and Q-B); gateway `192.168.6.1`; OPT1 DHCP pool `.150–.254` (so static addresses must sit outside it).
- Produces: a guide where server-side hosts use `192.168.6.x` and the OPNsense LAN and mesh clients keep `192.168.5.x`.

- [ ] **Step 1: Build the inventory**

Run:
```bash
grep -n "192\.168\.5\." README.md docs/*.md | grep -v "^docs/plans" > /tmp/inventory.txt
wc -l /tmp/inventory.txt     # about 340 lines at the time of writing
```

- [ ] **Step 2: Classify every line**

Use these rules; write the class next to each inventory line (a spreadsheet or a copy of the file is fine):
- **MOVE** — the Proxmox host address and URLs (`192.168.5.10` → the Q-A address); CT100/CT101 addresses (→ Q-B values: the built containers are on the stray `192.168.15.100/.101`, gateway `192.168.15.1`, and must be re-addressed to `192.168.6.x` — both are outside the DHCP pool `.150–.254`; any `192.168.15.x` text in the docs moves with them, so Task 6 Row 6 is resolved here, not by deletion); DNS records that point services at Traefik; the host's gateway (`192.168.6.1`); NFS export scope (Task 1) and host-side firewall rules.
- **KEEP** — the OPNsense LAN address `192.168.5.1` and LAN DHCP; mesh clients and anything whose subject is LAN clients; the Traefik allowlist entry that lets **LAN clients** reach services (the mesh is on `192.168.5.0/24`).
- **ADD** — advertise `192.168.6.0/24` over Tailscale (already in Phase 2 Step 2.7.6); mention `192.168.6.x` next to a kept `192.168.5.x` where a reader needs both.
- Anything you cannot classify: ask the owner; do not guess.

- [ ] **Step 3: Apply the MOVE and ADD edits file by file**

Edit one file at a time, never with a blind global replace. After each file, `git diff <file>` and read it.

- [ ] **Step 4: Assert the KEEP list**

Run:
```bash
grep -rnE "192\.168\.5\.1([^0-9]|$)" README.md docs/*.md | grep -v "^docs/plans" | wc -l      # must not drop
grep -rnE "192\.168\.5\.10([^0-9]|$)" README.md docs/*.md | grep -v "^docs/plans"              # must be empty
```
Expected: the first count is the same as in the inventory for `192.168.5.1`; the second command prints nothing.

- [ ] **Step 5: Re-check the structure**

Run: `python3 "$CHECK"`
Expected: `OK`.

- [ ] **Step 6: Review the remaining `192.168.5.` lines**

Run: `grep -rn "192\.168\.5\." README.md docs/*.md | grep -v "^docs/plans" | wc -l` and compare with the number of KEEP lines from Step 2; every remaining line must be a KEEP line. If Q-G changed the OPT1 rule, make the Phase 2 firewall text and the Phase 5 allowlist agree with it.

- [ ] **Step 7: Dates, changelog, commit**

Update `Last updated` and add a changelog row in each edited file, then:
```bash
git add README.md docs/homelab-setup-guide.md docs/phase-2-opnsense-installation.md docs/phase-3-preparation.md docs/phase-4-proxmox-installation.md docs/phase-5-network-services.md docs/phase-6-core-services.md docs/phase-7-remote-access.md
git commit -m "docs(guide): move server-side addresses to the OPT1 subnet (192.168.6.x)

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>"
```

---

### Task 6: Documentation drift (§11, all rows, plus D-17)

**Blocking inputs:** Q-B (DHCP service) for row 1; Q-E (D-16) for the Cloudflare Tunnel row.

**Files:** as listed per row below.

**Interfaces:** Consumes the results of Tasks 1–5 (do this task last among the content tasks so line numbers and wording are final).

Work through the rows in order; after each row run `python3 "$CHECK"`. Locate text by the grep, not by the old line numbers in the audit (they drifted).

- [ ] **Row 1 — ISC DHCP claim** (`phase-2`, grep `ISC`): replace the wrong "removed in 25.x" statement with the sourced facts recorded in spec §6.5 (ISC deprecated; Dnsmasq became the default in 25.7; ISC moved to a plugin in 26.1; Kea registers static reservations only, not leases). Do not change which service the guide configures (D-20 is excluded). Use Q-B for the version.
- [ ] **Row 2 — stale DHCP menu path** (`phase-5`, grep `DHCP`): correct to the menu that exists in the installed OPNsense version (Q-B), checked against the OPNsense manual.
- [ ] **Row 3 — default credentials vs installer password** (`phase-2`, grep `root` near the first login): make the two passages agree; use placeholders only.
- [ ] **Row 4 — `http://` router URLs** (`phase-5`, grep `http://192`): change to `https://`.
- [ ] **Row 5 — realistic AdGuard password literal** (`phase-5`, grep `password`): replace with a placeholder.
- [ ] **Row 6 — stray `192.168.15.x`** (`phase-5`, grep `192\.168\.15`): the owner's containers were built on it, so it is not just a typo — re-address it to the `192.168.6.x` scheme as part of Task 5, then confirm nothing is left.
- [ ] **Row 7 — IoT subnet in the Traefik allowlist:** already done in Task 3; confirm with the grep from Task 3 Step 6.
- [ ] **Row 8 — AdGuard placement/upstream/domain drift** (`homelab-setup-guide` §4/§8 vs `phase-5`): make the design doc match Phase 5 (systemd service, the upstream actually configured, the real domain instead of `.lan`).
- [ ] **Row 9 — Google DNS note:** done in Task 3; confirm.
- [ ] **Row 10 — vzdump "weekly":** done in Task 2; confirm.
- [ ] **Row 11 — Object Lock wording** (`homelab-setup-guide` backup priorities vs `phase-6` Step 6.4): make both say the same thing and say "untested" for restic; do not claim restic supports Object Lock (the test is D-24, the owner's).
- [ ] **Row 12 — Immich ML/ingestion claims:** done in Task 4; confirm.
- [ ] **Row 13 — Cloudflare Tunnel status** (`phase-3`, `phase-6`, design doc §3): after Q-E, make the three documents agree (dev/staging only, or remove); drop the stale "Nginx PM" and "not written" wording.
- [ ] **Row 14 — Ubuntu "Limited" virtualization** (`homelab-setup-guide` §7): rewrite fairly (Ubuntu with KVM is a full hypervisor); keep the Proxmox rationale.
- [ ] **Row 15 — TrueNAS/HDD assumptions:** done in Task 1; confirm.
- [ ] **Row 16 — OPT1/OPT2 "no defined purpose"** (`phase-2` Step 2.6.3): remove "optional"; the Proxmox host lives on OPT1.
- [ ] **Row 17 — "FUTO-aligned" HA label:** done in Task 3; confirm.
- [ ] **D-17 — delete the optional OpenVPN section** (`phase-7`, grep `Alternative: Self-Hosted OpenVPN`; Steps 7.8–7.13): remove the section and the references to it (`phase-2` VPN alternative note, design doc comparison rows and diagram entries, `README` mentions), and fix any step numbers the removal affects.

- [ ] **Verify:**
```bash
python3 "$CHECK" \
  --absent 'removed in 25|removed in OPNsense 25' docs/phase-2-opnsense-installation.md \
  --absent 'http://192\.168' docs/phase-5-network-services.md \
  --absent '192\.168\.15\.' docs/phase-5-network-services.md \
  --absent 'Alternative: Self-Hosted OpenVPN' docs/phase-7-remote-access.md
```
Expected: `OK`.

- [ ] **Dates, changelog, commit**

```bash
git add README.md docs/
git commit -m "docs(guide): fix documentation drift and remove the optional OpenVPN section

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>"
```

---

### Task 7: Deviations from FUTO table

**Blocking input:** Q-F (D-02) for the Vaultwarden row; do not add rows for items still open.

**Files:**
- Modify: `README.md` — the "Deviations from FUTO" table (grep `Deviations from FUTO`)

**Interfaces:** Consumes the decisions in spec §19.

- [ ] **Step 1:** For each row below, grep the FUTO page by heading and copy FUTO's actual position into the "FUTO" column; **do not guess it**.

| Topic | This guide | Why |
|---|---|---|
| Host OS | Proxmox VE (D-14) | Backups, snapshots and rollback tooling; the host OS saves under 1.5 GiB of RAM at most if swapped for Debian |
| Docker placement | Docker in an unprivileged LXC with `keyctl` and nesting (D-10) | Lower RAM overhead; supported by Proxmox; a VM is the alternative for maximum isolation |
| Encryption at rest | None, plus a drive-retirement wipe procedure (D-03) | Proxmox calls native ZFS encryption experimental and lists checksum errors with snapshots; offsite restic/B2 backups are encrypted |
| Immich photo model | Immich app upload (photos), Syncthing for other files (D-09) | One moving part instead of Syncthing on every phone plus a read-only external library; albums and edits on external assets live only in Immich anyway, and the database and files must be backed up together either way |
| IoT firewall | Allow internet, block all private ranges, allow DNS/NTP/Home Assistant (D-05) | Simpler to run than a per-device allow-list; a compromised device can still reach the internet |
| Router / VPN / reverse proxy / password manager | The product swaps already listed in `CLAUDE.md` (OPNsense, Tailscale, Traefik, Vaultwarden) | Fill the FUTO column from the page; Vaultwarden row per Q-F (owner: keep Vaultwarden **and** a hosted manager) |

ZFS on the host with Samba on the host **aligns** with FUTO — no row.

- [ ] **Step 2: Verify**

```bash
python3 "$CHECK" --present 'Encryption at rest' README.md --present 'Docker placement' README.md
```
Expected: `OK`.

- [ ] **Step 3: Dates, changelog, commit**

```bash
git add README.md
git commit -m "docs(readme): record accepted deviations from FUTO

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>"
```

---

### Task 8: Close-out and cross-file consistency

**Files:**
- Modify: `docs/plans/2026-10-11-12-42-plan-futo-audit-and-fact-check.md` (§12 and §19 statuses), `docs/plans/2026-10-11-21-13-plan-session-handoff.md` (§6, §7, §9), `CLAUDE.md` (the "Work in progress" bullet), `README.md` (phase table text if any scope changed)

- [ ] **Step 1: Cross-file greps (Review Focus 5)**

Run:
```bash
grep -n "32 ?GB" README.md docs/homelab-setup-guide.md docs/phase-*.md | cut -c1-140
grep -n "TrueNAS" README.md docs/phase-*.md | cut -c1-140
grep -n "Weekly\|weekly" README.md docs/homelab-setup-guide.md | cut -c1-140
grep -n "Stage A\|Stage B" README.md | cut -c1-140
python3 "$CHECK"
```
Expected: every hit agrees with the decisions (16 GB baseline; no TrueNAS VM instructions; backup wording matches the real job; storage stages describe the real layout); `OK`.

- [ ] **Step 2: Record statuses**

In the audit plan's §12, mark each decision implemented by this plan as **Done** and note the commit; leave D-02, D-09, D-16, D-18, D-19, D-20, D-24, D-26, D-29 as Open (or Done if the owner answered). Update the handoff's §6/§7/§9 to match.

- [ ] **Step 3: `CLAUDE.md`**

The decision register is **not** closed while any item is open, so keep the "Work in progress — read first" bullet; update it to say which items remain open. If every item is closed, remove the bullet as it instructs.

- [ ] **Step 4: Dates, changelog, commit**

```bash
git add README.md CLAUDE.md docs/plans/
git commit -m "docs(plans): record decision statuses after the docs fixes

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>"
```

---

## Self-Review

- **Spec coverage:** D-13/D-27/D-03/D-25/D-04/D-06 → Task 1; D-01/D-22/D-23 → Task 2; D-12/D-15/D-05/D-11 → Task 3; D-10/D-07/D-08/D-21 → Task 4; D-30 → Task 5; §11 rows 1–17 and D-17 → Task 6; deviations → Task 7; status → Task 8. D-14 appears in Task 7. Excluded items are listed explicitly.
- **Placeholders:** the only deferred values are facts that must come from the owner (Q-A…Q-G) or from a source read at execution time (image tags, flag choices, menu paths); each such step names the source and the acceptance check.
- **Names:** pool `tank`, storage ID `tank-backups`, `$CHECK`, anchor `#14-hdd-migration-plan`, Immich variables — used identically across tasks.
- **Review Focus:** items 1–5 map to Task 1 Step 6, Task 5 Steps 4–6, Tasks 2/3/6 `--absent` checks, every task's `check_docs.py` run, and Task 8 Step 1.

---

## Changelog

| Date | Change |
|---|---|
| 2026-10-19 | Initial plan written (not executed). |
| 2026-10-19 | Recorded owner answers: Q-A, Q-B, Q-C, Q-F, Q-G, D-05 = middle option. Q-D (Immich app upload) and Q-E (relabel Cloudflare Tunnel as optional) answered; Task 7 gains an Immich Deviations row. Containers found on stray `192.168.15.x`; Task 5 and Task 6 Row 6 updated. Owner will run the tasks manually. |
