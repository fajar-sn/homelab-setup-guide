# Plan: FUTO Guide as Source of Truth — Audit, Fact-Check & Decision Register
**Date:** October 11, 2026
**Status:** Draft / Open decisions — **no guide content has been changed yet** (only `README.md` and `CLAUDE.md` source-of-truth edits). Updated later on 2026-10-11 with hardware results, the OPT1 network decision, the planned AI stack, and a resume checklist — see [§16](#16-update-log--hardware-results--network-decision)–[§18](#18-resume-checklist-pending-items-in-order). **Session paused; see `2026-10-11-21-13-plan-session-handoff.md` for the entry point.** **Update 2026-10-19:** the guide was renumbered (+2), five pre-existing broken references were fixed, and the owner answered several decisions — see [§19](#19-decision-log--2026-10-19).

> **Numbering note (2026-10-19):** this document was written before the phases were renumbered and uses the **old** numbers. Mapping — old → new: Phase 0→2 (OPNsense Installation), 1→3 (Preparation), 2→4 (Proxmox Installation), 3→5 (Network Services), 4→6 (Core Services), 5→7 (Remote Access), planned 6–10→8–12; the new Phase 1 is Hardware Selection. Files: `phase-0-opnsense-installation.md`→`phase-2-…`, `phase-1-preparation.md`→`phase-3-…`, `phase-2-proxmox-installation.md`→`phase-4-…`, `phase-3-network-services.md`→`phase-5-…`, `phase-4-core-services.md`→`phase-6-…`, `phase-5-remote-access.md`→`phase-7-…`. Step numbers shift the same way (Step 0.7 → Step 2.7, Step 3.11 → Step 5.11).

---

## Table of Contents
1. [Purpose, Scope & Method](#1-purpose-scope--method)
2. [Owner Context & Decisions So Far](#2-owner-context--decisions-so-far)
3. [Audit A — Networking vs FUTO](#3-audit-a--networking-vs-futo)
4. [Audit B — Server, Storage & Backups vs FUTO](#4-audit-b--server-storage--backups-vs-futo)
5. [Audit C — Application Services vs FUTO](#5-audit-c--application-services-vs-futo)
6. [Fact-Check Results (primary sources)](#6-fact-check-results-primary-sources)
7. [Audit Claims Revised by the Fact-Check](#7-audit-claims-revised-by-the-fact-check)
8. [Host OS Comparison: Proxmox vs Ubuntu Server vs Debian](#8-host-os-comparison-proxmox-vs-ubuntu-server-vs-debian)
9. [Encryption-at-Rest Options](#9-encryption-at-rest-options)
10. [New Hardware: Drives & HBA Verification Checklist](#10-new-hardware-drives--hba-verification-checklist)
11. [Documentation Drift (Not FUTO-Derived)](#11-documentation-drift-not-futo-derived)
12. [Decision Register](#12-decision-register)
13. [Still Unconfirmed — Tests to Run](#13-still-unconfirmed--tests-to-run)
14. [Proposed Work Order & Files to Change](#14-proposed-work-order--files-to-change)
15. [Sources](#15-sources)
16. [Update Log — Hardware Results & Network Decision](#16-update-log--hardware-results--network-decision)
17. [Planned AI Stack (Open WebUI, Hermes, 9Router, Open Design)](#17-planned-ai-stack-open-webui-hermes-9router-open-design)
18. [Resume Checklist (Pending Items, In Order)](#18-resume-checklist-pending-items-in-order)
19. [Decision Log — 2026-10-19](#19-decision-log--2026-10-19)

---

## 1. Purpose, Scope & Method

**Purpose.** The owner asked that the [FUTO Self-Managed Guide](https://wiki.futo.org/index.php/Introduction_to_a_Self_Managed_Life:_a_13_hour_%26_28_minute_presentation_by_FUTO_software) be treated as a source of truth for this repo. This document records every finding from comparing the repo to that guide, plus a primary-source fact-check of every claim that was made from memory during the work.

**Method.**
1. The FUTO page (≈710K characters; wiki footer dated 30 July 2026; "content is available under Creative Commons Attribution") was downloaded and split into three slices: networking, server/storage/backups, application services.
2. One read-only agent per slice compared FUTO against the repo docs and produced a verdict per topic.
3. Five further read-only agents fact-checked the unconfirmed claims against official documentation, vendor datasheets and project source code.
4. Findings below were spot-checked by the main session against the repo (restic password location, Object Lock wording, NFS export scope, Google DNS on CT100, Traefik allowlist, `docker.io`/`docker-compose` install) — all six were accurate.

**Verdict labels (audit tables).**

| Label | Meaning |
|---|---|
| ALIGNED | Our docs match FUTO's principle/practice |
| CONFLICT | Our docs contradict FUTO's principle (or contradict themselves) |
| GAP-in-ours | FUTO covers it; our docs don't |
| TOOL-SUBSTITUTION | Different product, same principle (e.g. OPNsense for pfSense) |
| OURS-ADDS | We do more than FUTO |

**Evidence labels (fact-check tables).** **D** = official documentation, **S** = project source code, **V** = vendor datasheet/manual, **C** = community post (forum/blog), **I** = inference (no source states it). "Confirmed / Partial / Refuted / Not stated" describe how far the primary source supports the claim.

**Caveats.**
- Repo line numbers (`file:line`) are as of 2026-10-11 (HEAD `cd9df3f` plus uncommitted README/CLAUDE.md edits) and will drift.
- FUTO is cited by section heading, not line number (line numbers in the working copy are not reproducible).
- Several fact-check agents read pages through a summarizing fetch tool; quotes are not guaranteed verbatim. Seagate, HP, Broadcom, sg3_utils and smartmontools sources were read directly.
- Product swaps (OPNsense for pfSense, Proxmox for Ubuntu + libvirt, Tailscale for OpenVPN) are **intentional** and recorded in the README. They are only listed here where the underlying *practice* is or isn't preserved.
- FUTO itself says "There is NO one 'right way'" and invites other distros; being different from FUTO is not by itself wrong.
- FUTO has internal inconsistencies (noted in the tables where found).

---

## 2. Owner Context & Decisions So Far

**Instructions given (2026-10-11).**
- Make FUTO a source of truth: attribution in README + rule in CLAUDE.md + audit + reconcile.
- **When FUTO and this guide disagree, discuss with the owner first; the owner decides.** (Encoded in `CLAUDE.md`.)

**Already done.**
- `README.md`: added "Sources & Acknowledgements" and a placeholder "Deviations from FUTO" table; bumped *Last updated*; added changelog row.
- `CLAUDE.md`: added the "FUTO guide is the source of truth" convention.

**Hardware facts reported by the owner (not independently verified).**
- Two **used SAS 4 TB Seagate Constellation ES.3 (ST4000NM0023)** drives — *not* the WD Red Plus assumed throughout the docs.
- An **HBA, its cable, and both drives are already installed**.
- RAM is **16 GB**; the owner believes it is enough for now. (The docs say 32 GB is mandatory before a TrueNAS VM — see §6, §7, D-13.)
- HBA and drive checks (§10) have been **partly run**; results are in §16.1. The protection-format check is still pending, and the owner has not chosen an encryption option (§9).
- The Proxmox host is cabled to OPNsense's **OPT1** port, not LAN (LAN carries the TP-Link mesh) — see §16.2.
- The owner is leaning toward **Debian** over Ubuntu *if* leaving Proxmox (§8).

**Consequence of owning the drives.** Several items that were "before the HDDs arrive" are now urgent: ZFS location (D-13), encryption (D-03), drive-health alerting (D-04), NFS scope (D-06). The pool cannot be encrypted after creation (§6.3), so D-03 must be settled before the pool exists. Burn-in of used drives takes a day or more, which is the real deadline.

---

## 3. Audit A — Networking vs FUTO

FUTO never mentions Tailscale, WireGuard or Cloudflare Tunnel, and has no CGNAT guidance beyond one IPv6 aside. "FUTO would prefer X" below is inference from its single-port-VPN principle, not a quote.

| # | Topic | FUTO says (section) | Our docs say | Verdict | Notes |
|---|---|---|---|---|---|
| A1 | Own your router vs ISP combo | "Why Build Your Own Router?" — dedicated x86 box, firmware updates; names OPNsense as acceptable | `phase-0:32-57`; README swap note | ALIGNED / TOOL-SUBSTITUTION | FUTO explicitly allows OPNsense. Rationale for the swap lives in README only, not in the Deviations table. |
| A2 | Router NIC choice | "Choosing the Right NICs" — Intel I350/X540; "Avoid Realtek at all costs" | `phase-0:146-153` (HPE 366FLR = Intel I350 `igb`; onboard Realtek `re0` unassigned) | ALIGNED | Router hardware (Futro S940) appears only in phase-0, not in README's architecture diagram. |
| A3 | LAN subnet | "Changing the LAN IP" — `192.168.5.1/24`, avoid 192.168.1.x (VPN overlap) | `phase-0:191,253,268-270` (same subnet, same reason, FUTO-quoted) | ALIGNED | Key row. |
| A4 | DHCP pool & static mappings | Pool `.2–.254`, statics via ARP table + static mapping | `phase-0:295-313` (pool `.150–.254`; `.2–.149` reserved for statics); static IPs set on-device (`phase-2:722`) | OURS-ADDS | Our split pool is safer. **No Kea reservations are documented anywhere** — `phase-0:313` says "when you reach that phase" and no later phase does. |
| A5 | DHCP product & lease→DNS registration | "Why ISC DHCP Matters in pfSense" — keeps ISC because it registers leases/static maps in the resolver → `host.home.arpa` | `phase-0:293-296`: says ISC removed in 25.x, uses Kea; Kea does not register leases in Unbound; manual Host Overrides only (`phase-3:517-532`) | TOOL-SUBSTITUTION (loses a feature) | **Premise revised by fact-check (§7.1): ISC was not removed; Dnsmasq is the default and does register leases.** FUTO uses `home.arpa` (`phase-0:231` offers `yourdomain.com` or `home.arpa`). |
| A6 | Stale DHCP UI in Phase 3 | n/a | `phase-3:565-579` still says "Services → DHCP Server → LAN / Static Mappings"; `phase-0:294` says that menu no longer exists | CONFLICT (internal) | Matters because FUTO's static-mapping workflow is what this step copies. |
| A7 | WAN DNS override off | "Initial Web Setup Wizard" | `phase-0:235` (Override DNS unchecked, with rationale) | ALIGNED | |
| A8 | DNS ad-blocking at router | pfBlockerNG DNSBL (Unbound mode) + IP blocklists, "Deny Both"; "More isn't better" | `phase-0:362-417` (Unbound DNSBL: Hagezi Multi + ThreatFox + DoH-bypass + Fake + Pop-Up); `phase-0:409` quotes FUTO | TOOL-SUBSTITUTION / OURS-ADDS | Principle preserved; ours adds Tailscale allowlist fix and DoH-bypass blocking. See A9 for the missing half. |
| A9 | IP-address blocklists | "We'll use two methods: IP blocking + domain blocking"; IP feeds Deny Both; WAN inbound Block, LAN/VPN outbound Reject | None. Only DNSBL (`phase-0:362-393`) | GAP-in-ours | OPNsense can do this with URL-table aliases or a plugin; the exact feature was not verified. |
| A10 | Upstream DNS | Forward to AdGuard DNS `94.140.14.14/15` over plain port 53 ("Step 9–10") | `phase-0:234,441-465` (Unbound with DoT to 1.1.1.1/9.9.9.9, DNSSEC, harden); `phase-3:489-490` AdGuard Home with DoH upstreams | OURS-ADDS / TOOL-SUBSTITUTION | Stronger on privacy; filters locally with Hagezi instead of a cloud filter. |
| A11 | Hardcoded Google DNS bypasses router | FUTO uses 8.8.8.8 only temporarily in the wizard; all DNS via the router | `phase-2:140-155,770` (Proxmox host DNS 8.8.8.8/8.8.4.4; note says "change later to AdGuard Home in Phase 3", never done); `phase-3:315` "Keep defaults (DNS: 8.8.8.8, 8.8.4.4)" for CT100 | CONFLICT (internal, principle) | Host and CTs skip the Unbound DNSBL and split-DNS; contradicts `phase-3:561`. Phase 2 note is stale. |
| A12 | AdGuard Home placement & drift | Not FUTO | `homelab-setup-guide:884` "Docker in Core Services LXC" vs `phase-3:378-383` systemd in CT100; `:885` plain upstreams vs `phase-3:489-490` DoH; `:891-900` `.lan` vs `yourdomain.com` | CONFLICT (internal) | `phase-3:478` prints a realistic-looking admin password literal — replace with a placeholder per CLAUDE.md. |
| A13 | Single-port VPN / no open ports | "OpenVPN: Only 1 Port to open"; "Not opening ports for ANYTHING except mail" | `phase-5:7,311` zero open ports; Tailscale (`phase-0:279-282`, `phase-5:39-79`) | TOOL-SUBSTITUTION | Principle preserved and stronger (zero inbound). Tailscale control plane is third-party (`phase-5:86`); inferred FUTO would see that as a sovereignty trade-off. |
| A14 | Optional self-hosted OpenVPN section | RSA/DH **4096**, SHA-512, AES-256-GCM, UDP **1195**, tunnel 192.168.6.0/24, Redirect Gateway ON, inter-client OFF, IPv4 only | `phase-5:464-551`: key length "2048+" (`:501`), port **1194** (`:509`), tunnel 10.8.0.0/24 (`:510`), DMZ-all on the ONT (`:491`), WAN allow 1194/UDP (`:522-527`); needs a real public IP | CONFLICT (params) / CONTRADICTION (internal) | Weaker params than FUTO; contradicts "zero open ports" (`phase-5:7,311`); `phase-5:551` itself says delete under CGNAT. FUTO's DH 4096 may not matter on current OpenVPN (uncertain). |
| A15 | Full tunnel + DNS through VPN | "Redirect IPv4 Gateway: Checked" + push DNS; mobile ad-block/DNS-leak verification | `phase-5:202` (Tailscale not full tunnel); `phase-0:501` (exit node unchecked); `phase-0:574-577` (global nameserver set; verified with nslookup) | PARTIAL / OURS-ADDS | DNS over VPN preserved; full tunnel (protects on hostile Wi-Fi) not offered; no leak-test step. |
| A16 | VPN access scope | Per-user cert + `vpnusers` group; inter-client OFF | `phase-0:513` (Tailscale net → any); `phase-0:559`, `phase-5:222,323-330` default accept-all; ACLs "optional" | GAP-in-ours | Every tailnet member (incl. family) can reach OPNsense and Proxmox admin. Fact-check confirms new tailnets default to allow-all (§6.4). |
| A17 | Dynamic DNS | "Dynamic DNS: Setting Up FreeDNS" — needed to reach the router; "break it first, then verify" | No DDNS anywhere; CGNAT makes it moot; Cloudflare hosts DNS (`phase-1:25-69`) | TOOL-SUBSTITUTION (N/A under CGNAT) | Becomes a gap only if a public IP is obtained and the OpenVPN section is kept (`phase-5:487-551` has no hostname/DDNS step). The "break it first" test is a good pattern for Phase 5. |
| A18 | WAN default-deny / bogons | Inbound WAN Block; port forwards only for mail | `phase-0:246-247` (bogons on, RFC1918 block off with reason); `phase-5:495` | ALIGNED / OURS-ADDS | FUTO's mail NAT/alias lessons are N/A (no mail server; CGNAT blocks inbound). |
| A19 | Firewall aliases | "Lesson 1: Aliases" — rules by alias, not raw IPs | No aliases anywhere; rules use raw nets (`homelab-setup-guide:1338-1343`, `phase-0:347-352`) | GAP-in-ours | Low priority now; relevant to IoT rules and any RFC1918 block (A21). |
| A20 | Trusted vs untrusted via VLAN | "WiFi: trusted & untrusted" — VLAN on LAN parent, block-all rule, per-device allow above it | `homelab-setup-guide:1279-1348,1587-1638` (VLAN 10 / 192.168.50.0/24, TL-SG108E, Omada EAP225/610, Deco E4 kept trusted); `phase-0:155` defers VLAN | ALIGNED (design) | Plan only, not a phase doc; README phase table has no VLAN row. Deco limitation is OURS-ADDS (`:1310-1318`). |
| A21 | IoT firewall rule shape | `Block all` on the untrusted interface; allow only specific device↔server pairs above it (FUTO's own text also says untrusted "can still access the internet", contradicting its block-all rule) | `ALLOW IoT→WAN`, `ALLOW 5.x→IoT`, `BLOCK IoT→192.168.5.x`, `BLOCK IoT→IoT` (`homelab-setup-guide:1338-1343,1603-1607`) | CONFLICT (default-deny weaker) | **Guess from the rules as written:** IoT→any would also reach the ONT (192.168.100.1), OPT1/OPT2, the 100.x range and OPNsense's own IoT address, because only 192.168.5.x is blocked. No DNS rule is given for IoT clients. |
| A22 | IoT range in Traefik allowlist | n/a | `phase-3:709` `lan-only` = `192.168.5.0/24,192.168.50.0/24,192.168.15.0/24`; comment at `:707` "add VLANs later"; `phase-3:508` uses `192.168.15.100` (typo) | CONFLICT (internal) | 192.168.50.0/24 is the IoT subnet A21 says must not reach servers; 192.168.15.0/24 is a stray. |
| A23 | VLAN switch/AP hardware | Netgear GS308 or TP-Link Omada SG3218XP-M2, EAP610, Omada controller on a VM | `homelab-setup-guide:1322-1328`: TL-SG108E + EAP225; Omada controller or "standalone mode" (`:1622`) | TOOL-SUBSTITUTION | FUTO's "GS308 supports VLAN tags" appears to mean the GS308**E** (§6.5). No Omada controller install documented; EAP225 standalone support verified generically (§6.5). |
| A24 | IoT mDNS & Home Assistant | FUTO runs HA on the main LAN | `homelab-setup-guide:1367,1949`: "HA discovers devices via mDNS on IoT VLAN" with HA on VLAN 1 and IoT blocked | GAP-in-ours | **Guess:** mDNS does not cross VLANs without a relay/reflector; the plan doesn't mention one. |
| A25 | IPv6 | Not used; VPN "IPv4 only" ("IPv4 vs IPv4+IPv6 & VPN nightmares") | `phase-0:194` "doesn't matter, this guide doesn't use IPv6"; never actually disabled or filtered | GAP-in-ours (minor) | **Guess, unverified:** if IndiHome hands out IPv6, clients could use IPv6 DNS/paths that bypass the Unbound blocklist. |
| A26 | Default credentials / HTTPS | "Change the default password"; keep HTTPS | `phase-0:132-136` sets root password in installer; `phase-0:218-219` then lists default `root/opnsense`; `phase-3:508,513,515` use `http://192.168.5.1` | CONFLICT (internal, minor) | `phase-0:218-219` contradicts the installer step; `http://` router URLs against FUTO's HTTPS advice. |
| A27 | Cloudflare Tunnel / public exposure | "Not opening ports for ANYTHING" | Planned for dev/staging (`homelab-setup-guide:247-270,1400,1498`); Vaultwarden/Immich kept private (`:1401-1408`); `phase-1:69` says Phase 5 uses it; `phase-4:1486-1490` stale ("Phase 5 not written, Cloudflare Access, Nginx PM") | CONFLICT (principle) + stale docs | No ports opened, but it's a new public path via a third party. `phase-5` as written has no Cloudflare Tunnel; docs disagree on whether it exists. |
| A28 | Verify-first discipline | "Assume nothing works; break then verify" | `phase-0:419-439,575-577` (DNS tester before browser; nslookup) | ALIGNED | |

*Skipped as N/A:* FUTO mail NAT port-forward rules, pfSense click-paths, Intel NUC hardware advice.

---

## 4. Audit B — Server, Storage & Backups vs FUTO

FUTO never states "3-2-1" (grep for 3-2-1/offsite found nothing); it only says redundancy is not a backup. It installs `smartmontools` for manual checks only (no smartd/scheduled SMART mail). Its "Plan regular scrub schedule" is never implemented. FUTO inconsistencies: text says "keeps five backups" but the script uses `RETENTION_DAYS=56`; the ARC section is headed "Max ARC 50% of RAM" but the sysctl lines set only swappiness/`min_free_kbytes`/`watermark_scale_factor` (no `zfs_arc_max`).

| # | Topic | FUTO says (section) | Our docs say | Verdict | Notes |
|---|---|---|---|---|---|
| B1 | Encryption at rest — OS disk | "Installing Ubuntu Server with RAID 1, LVM, and LUKS Encryption"; passphrase typed at each boot; recovery key discouraged | Proxmox ext4, no encryption (`phase-2:101`); no LUKS anywhere | GAP-in-ours | LUKS = manual passphrase after every reboot, conflicting with the headless restart checklist (README). B2 backups already encrypted by restic. |
| B2 | Encryption at rest — data pool | "ZFS Encryption": pool-wide `aes-256-gcm`, passphrase, `keylocation=prompt`; "BACKUP YOUR POOL PASSWORD… password manager that you don't self-host" | Pool creation has no encryption step (`homelab-setup-guide:1825-1840`) | GAP-in-ours | **Must be decided at pool creation** (§6.3, §9). A passphrase pool needs manual unlock; NFS-mounted LXCs would sit empty until then. |
| B3 | Where the backup key lives | "Store it in a password manager (that you don't self-host)" | `RESTIC_PASSWORD` "store in Vaultwarden. If lost, backups are permanently unreadable" (`phase-4:419,427`) | **CONFLICT** | Circular: restic protects Vaultwarden's data; if Vaultwarden is lost, so is the key. USB export (`phase-4:338-350`) doesn't contain the restic password. Clearest FUTO conflict. |
| B4 | OS drive redundancy | "RAID 1 for boot drive", two SSDs, mdadm | Single NVMe, no RAID; admitted at `README:380` | GAP-in-ours | Known and documented. Hardware likely can't take a second boot drive (the SFF has two M.2 2280 slots per HP's service guide — see §6.2 — so this may be feasible; not evaluated). |
| B5 | RAID/ZFS is not a backup | "RAID IS NOT A BACKUP!" ×3 | `homelab-setup-guide:2036-2040` (mirror ≠ B2; "do not remove B2") | ALIGNED | Ours is stronger (offsite + Object Lock). |
| B6 | Offsite / 3-2-1 | Not stated; only an OS-drive clone and local VM backups | restic→B2 with Object Lock, monthly USB export, local vzdump (`phase-4:1230-1256`, `homelab-setup-guide:606-660`) | OURS-ADDS | Gap: Immich has only a "weekly (planned)" B2 job (`phase-4:1239`); nothing local-and-separate holds photos until Stage B. Decide whether to claim "3-2-1". |
| B7 | Drive-failure alerting | "Have your server email you when a hard drive is dying": ZFS health script + mdadm script, every 15 min, via Postfix | Only disk-usage and service-down alerts to Telegram/email (`homelab-setup-guide:1219-1229,1545-1546`); Phase 7 unwritten; no SMART/`zpool status`/NVMe-health alert; Phase 2 sets only a root email (`phase-2:163-203`) | GAP-in-ours | Principle not preserved: alerts cover usage, not health. Options: smartd, TrueNAS/ZED mail, or a smartctl exporter. No MTA/relay is configured anywhere. |
| B8 | ZFS scrub schedule | "Plan regular scrub schedule" only | Monthly TrueNAS scrub, Stage B only (`homelab-setup-guide:2014-2016`) | OURS-ADDS | Stage A (single disk) has checksums but no scrub/snapshot tasks; consider adding scrub in Stage A. |
| B9 | Drive selection | "Step 1: Choose Hard Drives…" using Backblaze data: AFR <1% great, 1–2% ok, >2% no; want 1,000+ samples; disparages Seagate Exos/Rosewood | WD Red Plus 4TB CMR or IronWolf; avoid non-Plus Red and SMR (`homelab-setup-guide:2129-2138`); "MUST match Stage A drive exactly" (`:1963`) | CONFLICT (soft) | **Superseded by purchase:** the owner bought used Constellation ES.3 SAS drives. FUTO's AFR method isn't in our docs. FUTO notes same-batch drives fail together. Matching-model rule is probably stricter than ZFS needs (§6.3). |
| B10 | Burn-in | None; post-hoc `smartctl` only | Extended SMART + destructive `badblocks`, thermal, speed (`homelab-setup-guide:1708-1797`) | OURS-ADDS | Commands assume SATA; SAS needs a variant (§10). |
| B11 | ZFS redundancy | RAIDZ2 on 6 drives; mirror explained | Single-disk stripe (Stage A) → 2×4TB mirror (`homelab-setup-guide:1829-1831,1956+`) | TOOL-SUBSTITUTION | Mirror is a valid FUTO option; survives one failure vs FUTO's two. Stage A has no redundancy. Single→mirror via `zpool attach` is documented (§6.3). |
| B12 | ARC sizing / RAM | "Max ARC 50% of RAM" heading (not implemented); "~1GB RAM per 1TB" | TrueNAS VM 8192 MB; 32 GB "mandatory" (`homelab-setup-guide:1814`, `README:398`); no ARC limit documented | GAP-in-ours (minor) | **Rules revised by fact-check (§7):** TrueNAS docs don't state 1 GB/TB; Proxmox ARC default is 10% of RAM, capped at 16 GiB. |
| B13 | Boot drive separate from pool | "Use separate boot drive from ZFS pool" | NVMe holds Proxmox + TrueNAS boot disk; HDDs on a separate controller (`homelab-setup-guide:1808-1818`) | ALIGNED | |
| B14 | VM-level backup | "Idiotproof backups": one qcow2 + one XML; weekly Sunday 1 AM; VM shut down; kept 56 days; root-only dataset | `vzdump` is manual, "before major changes" (`phase-4:1244-1256`, `phase-2:871-875`); `README:110` and `homelab-setup-guide:655` say "Weekly" | CONFLICT (internal) | README/design doc claim weekly; phase doc has no scheduled job and no retention. |
| B15 | Backups on same disk | VMs back up to a separate HDD pool | vzdump target `/var/lib/vz/dump` on the same NVMe (`phase-2:616-648`); moves to TrueNAS NFS only at Stage A Step 9 (`homelab-setup-guide:1905-1908`) | GAP-in-ours | Until then, Proxmox backups die with the OS disk. Offsite covers only Vaultwarden and Immich data. |
| B16 | Backup consistency | VM stopped so databases are consistent; restore easier than live Docker backups | restic backs up live `vw-data` SQLite with no stop/`sqlite3 .backup` (`phase-4:456-459`); Immich Postgres at `./db` (`:564`) but planned B2 job names only `library/` (`:1239`) | GAP-in-ours | Vaultwarden's own wiki recommends `sqlite3 .backup` (§6.4). A hot copy of SQLite/Postgres can be inconsistent. |
| B17 | Restore docs & testing | "A BACKUP PLAN IS ONLY AS GOOD AS HOW EASY IT IS TO RESTORE" — basic + complex restore | restic restore test included (`phase-4:489-505`); no `pct restore`/vzdump restore anywhere | GAP-in-ours | Full-host-loss rebuild not documented. |
| B18 | OS-drive physical clone | `ddrescue` clone of OS SSD, "back up in 90 seconds" | No equivalent; `/etc/pve` not backed up | GAP-in-ours | More important with a single NVMe. |
| B19 | VMs vs containers | VMs per service group, Docker inside; VM mandatory for HAOS and FreePBX | LXC with Docker inside (CT101) (`README:63-67,73-76`); HAOS planned as a VM; no nesting/keyctl documented | TOOL-SUBSTITUTION | **Revised (§7.2):** Proxmox docs *require `keyctl`* for Docker in unprivileged LXC; a VM is recommended only for maximum isolation. |
| B20 | NFS data path | Pool on VM host; Samba authenticated; backup dataset root-only 700 | All TrueNAS datasets (incl. `tank/vaultwarden`, `tank/backups`) NFS-exported to `192.168.5.0/24` (`homelab-setup-guide:1842-1858`) | **CONFLICT** | NFS here is authorised by network only: any LAN host can read the backups and the password database. Immich's example `.env` also says network shares aren't supported for its database (§6.5). |
| B21 | SMB exposure | Samba authenticated; "All traffic is unencrypted — use VPN" | "via Tailscale VPN only — NEVER expose SMB (port 445)" (`homelab-setup-guide:1920`) | ALIGNED | |
| B22 | Retention | Five copies or 56 days (inconsistent) | restic 30 daily + 12 monthly (`phase-4:464-468`); vzdump none | OURS-ADDS | vzdump needs a retention number. |
| B23 | Object Lock claim | Not in FUTO | Design doc: B2 refuses deletes "including the account owner" (`homelab-setup-guide:628`); phase doc: Governance mode, owner can unlock (`phase-4:370`); then runs `restic forget --prune` (`phase-4:465`) | OURS-ADDS (with a flaw) | Docs contradict each other. Fact-check: owner wording unverified; restic has no Object Lock support (§6.4). |

---

## 5. Audit C — Application Services vs FUTO

README already records the intentional substitutions; they are not re-listed.

| # | Topic | FUTO says (section) | Our docs say | Verdict | Notes |
|---|---|---|---|---|---|
| C1 | Self-hosting a password manager | "Self-Hosted Bitwarden Password manager: **This is a bad idea.**" (beginner, key to your life, no cost saving); still walks through official Bitwarden, grouped with mailcow | Vaultwarden "✅ Install now" (`README:97`, `homelab-setup-guide:698,740`, `phase-4:163`); official Bitwarden "❌ Skip" only because Vaultwarden works with its clients (`:758`); warning never mentioned | CONFLICT (stance) + TOOL-SUBSTITUTION | Owner should decide knowingly. No HIBP key and no SMTP set for Vaultwarden (both supported — §6.4); FUTO configures SMTP. |
| C2 | Recovery secrets circular dependency | ZFS key: password manager you don't self-host + paper | `RESTIC_PASSWORD` (`phase-4:419,427`), B2 keys (`:389`), `.env` values (`README:366`), Traefik token (`phase-3:633`) all stored in Vaultwarden | CONFLICT | Same root cause as B3. Needs an off-box copy of the vault master password, `RESTIC_PASSWORD` and B2 key. |
| C3 | Vaultwarden backup | Weekly whole-VM backup to local ZFS; no offsite tool anywhere in FUTO | Daily restic→B2 w/ Object Lock (`phase-4:354-503`), monthly encrypted JSON to USB, 30d/12m retention | OURS-ADDS | Stronger than FUTO, with three defects: live SQLite copy (`:457`); `forget --prune` vs Governance lock (`:468`); Object Lock wording contradiction (`:370` vs `homelab-setup-guide:626`). |
| C4 | Docker in VM vs LXC | Services grouped into VMs, each running Docker ("Why I Used Virtual Machines Instead of Docker") | Docker in LXC CT101 with defaults (`phase-3:350-366`); "nesting/keyctl/unprivileged" appear nowhere | TOOL-SUBSTITUTION | See §7.2 — LXC is supported but needs the `keyctl` feature documented. Everything shares one CT (4 GB, `phase-3:61`), unlike FUTO's grouped VMs. |
| C5 | Docker install method | Official `get.docker.com` script, never snap; Compose v2 (`docker compose`); Docker ≥24, Compose ≥2 | `apt install docker.io docker-compose` (`phase-4:89`); all commands v1-style `docker-compose up -d`; `version: '3.8'` | CONFLICT | Compose v1 is EOL (§6.4). Note FUTO's `get.docker.com` is itself documented by Docker as not for production; the **apt repository** is the supported route. "Docker 24.x" expectation (`phase-4:99`) is unsourced. |
| C6 | Image pinning & updates | Immich: use the current release's compose; update via `down`, `pull`, `up -d` with backup + release notes; Frigate pinned to 0.13.2 | `:latest` on Portainer, Vaultwarden, Immich, Stirling-PDF, Uptime Kuma, Syncthing (`phase-4:125,242,534,648,704,809`); no update procedure; Memos on `:stable` | CONFLICT | Greatest risk: Immich (breaking changes) and Vaultwarden (holds the vault). Immich docs: pinning is optional ("can pin"); downgrading is unsupported (§6.5). |
| C7 | Immich compose & version | Download release `docker-compose.yml` + `example.env`; leave compose as is; `DB_PASSWORD` letters and digits only (A–Z, a–z, 0–9) | Hand-written 3-container compose (`phase-4:530-575`), `DB_PASSWORD` inline twice (`:542,561`), `pgvecto-rs:pg16-v0.2.0` (`:556`), port `2283:3001` (`:538`), no ML container, "v1.91+" (`:515`) | CONFLICT | **Confirmed stale against current docs (v3.3.1) — §6.5.** README:98 says "Intel QuickSync ML" and `phase-4:1386` troubleshoots "ML containers", but none is deployed. Secrets inline for Immich, in `.env` for Vaultwarden. |
| C8 | Immich library model | Deliberately **not** the Immich app: Syncthing (send-only) writes to `androidbackup/DCIM`, Immich reads it as an External Library; library watching, hourly scan, transcode "All videos" CRF 28 | `homelab-setup-guide:942,1467` claim ingestion from `/data/syncthing/DCIM/`; compose mounts only `./library` (`phase-4:538-550`); Syncthing folder is `/data/phone-camera` (`:883`); no external-library step | CONFLICT (undocumented wiring) | Syncthing→Immich path is described but never configured; the two paths disagree. Choose FUTO's model, or Immich-app upload + Syncthing for other files (the "two tools" setup FUTO avoids). |
| C9 | Read-only archive share | Second read-only Samba share of `/mediapool/archive` mounted `:ro` into Immich | Post-HDD `tank/immich` is an NFS mount at `/opt/immich/library` (`homelab-setup-guide:1857`); "import historical library" copies into Immich storage (`:1879`); Samba `archive` share is read-write (`:1912`) | CONFLICT (post-HDD design) | FUTO leaves old photos in place; ours duplicates them. Immich docs mount external libraries `:ro` by default (§6.5). |
| C10 | Immich backup completeness | Whole-VM backup; "backup everything before upgrade" | restic backs up only `library/` (weekly, "planned") (`phase-4:1239`, `homelab-setup-guide:672`); Postgres `/opt/immich/db` (`phase-4:552-555`) in no backup | OURS-ADDS (incomplete) | Albums/faces/search metadata live in the DB. A defect in ours rather than a FUTO conflict. |
| C11 | Syncthing install/GUI/discovery | apt + systemd; GUI password + HTTPS; global discovery OFF, local ON; phone via fixed IP/hostname because local discovery "works once via QR then fails across subnets or VPN" | `linuxserver/syncthing` in Docker (`phase-4:806-830`); ports 22000 and 21027/udp published; GUI password step present (`:864-870`); global discovery default; pairing LAN-only (`:869-888`) | CONFLICT (discovery) | **Guess (untested):** the phone usually arrives via the Tailscale subnet route and will hit FUTO's failure. Add: device address `tcp://<static IP>:22000`, global discovery off. HTTPS for the GUI is covered by Traefik. |
| C12 | Syncthing folder types / sync ≠ backup | DCIM Send Only; Documents/audiobooks Send & Receive; "INSPECT WHAT YOU EXPECT" | Folder creation (`phase-4:878-890`) sets no type → default Send & Receive (server deletions can propagate to phone); Syncthing data in no restic/B2 job (`:1236-1240`) | GAP-in-ours | Highest-value small fix: camera folder Send Only; add a verification step; back up Syncthing and Memos data. |
| C13 | Notes app | Nextcloud Notes only (MariaDB 10.11 + Redis); calls Nextcloud "horrible" apart from notes; suggests Joplin | Memos + Obsidian vault + Syncthing; Nextcloud rejected on RAM (`homelab-setup-guide:760,909-933`) | TOOL-SUBSTITUTION | Consistent with FUTO's caveats. Memos stores SQLite, not plain files; Memos data is in no backup. |
| C14 | Office suite | ONLYOFFICE Workspace Community + WsgiDAV for local files | One roadmap row, "after 32GB RAM, run on-demand, 2–4GB" (`homelab-setup-guide:754,722`); no steps | GAP-in-ours (docs only) | The "2–4 GB" figure is unsourced; no RAM figure found in FUTO. |
| C15 | Home Assistant install | HAOS qcow2 as a VM; UEFI (not SECBOOT) firmware; 2 GB/2 CPU; `virsh autostart` ("missing autostart means the house stops after a reboot") | HAOS VM via `qm importdisk`; 2 cores, 4096 MB (`homelab-setup-guide:1353-1360,1932-1944`) | ALIGNED (method) | HA docs confirm UEFI + 2 GB/2 vCPU minimum (§6.4). Ours doesn't say to set OVMF/UEFI or "Start at boot"; autostart is not in official HA docs. |
| C16 | HA static IP & addressing | Static IP inside HA (192.168.5.4) **and** a DHCP static mapping; `homeassistant.local` "is wrong"; phone app uses `http://IP:8123` over VPN | No static IP or reservation step; uses `http://homeassistant.local:8123` (`homelab-setup-guide:1366,1636,1947`); adds a Tailscale add-on in HA (`:1951`) though OPNsense already advertises the subnet route | CONFLICT | `.local` mDNS name probably won't resolve over Tailscale (no official statement; inference). Add-on is redundant. Section is labelled "FUTO-aligned" (`:1373`). |
| C17 | IoT isolation for HA | Flat network, HA and thermostat on the same LAN | VLAN-10 IoT with firewall rules (`homelab-setup-guide:1279-1376`), incl. `BLOCK IoT→192.168.5.x` (`:1344`) | OURS-ADDS | Stricter than FUTO. Caveat as A24: mDNS discovery across VLANs. |
| C18 | Cameras / NVR | Hikvision RTSP/ONVIF, H.264 not H.265; Frigate 0.13.2; phone alerts via HA blueprint; Frigate behind nginx + iptables; storage on a separate drive | Cameras appear only as an IoT device class; no NVR | GAP-in-ours | Blocked on RAM and HDD; the 500 GB NVMe would be worn by video (FUTO says the same). Candidate for the optional list. |
| C19 | Calendar & contacts | mailcow/SoGo + DAVx5 + Fossify Calendar (4 GB, 2 vCPU, 25 GB VM); works without public email | None (no CalDAV/SoGo/Radicale in repo) | GAP-in-ours | Plausibly wanted ("replace Google…"). Works under CGNAT if VPN-only (guess). Mailcow is heavy; Radicale is a lighter alternative (auditor's suggestion, not FUTO's). |
| C20 | Self-hosted email | "Don't do this" (for beginners); needs Postmark relay, port-25 forward, SPF/DKIM/DMARC, rspamd | No mail server | ALIGNED (not doing) | Inbound port 25 can't be forwarded under IndiHome CGNAT; record as an explicit "not doing". |
| C21 | Outbound SMTP relay for alerts | Postfix + Postmark relay as the single outbound path (mailcow, FreePBX, ZFS alerts, Vaultwarden) | Grafana via Gmail app password or Mailgun (`homelab-setup-guide:1248-1274`); Proxmox alerts to a personal email (`phase-2:178`); nothing for Vaultwarden/Uptime Kuma | GAP-in-ours | No single relay; Gmail adds a Google dependency. Owner chooses relay vs Gmail. Postmark pricing not checked. |
| C22 | Hostnames & TLS | `home.arpa` overrides; self-signed certs, extension pointed at `https://bitwarden.home.arpa:444` | Real domain, Traefik wildcard cert (Let's Encrypt via Cloudflare DNS challenge), OPNsense split-DNS (`phase-3:526-537`) | OURS-ADDS | Better UX/valid certs; adds a dependency on a registered domain and Cloudflare. |
| C23 | Services with no FUTO counterpart | None (grep: portainer, stirling, uptime kuma, traefik, memos, grafana, prometheus, jenkins, tailscale → 0 hits) | Portainer, Stirling-PDF, Uptime Kuma, Traefik, Prometheus/Grafana, Jenkins, restic/B2 (`README:97-110`) | OURS-ADDS | Outside "FUTO as source of truth"; nothing to reconcile. |

---

## 6. Fact-Check Results (primary sources)

Checked 2026-10-11. Product versions seen: Proxmox VE admin guide 9.2.13; TrueNAS docs "TrueNAS 28 (Early)" with 25.10/25.04 pages; OPNsense 26.7 release notes; Immich v3.3.1.

### 6.1 Proxmox / Debian / Ubuntu

| Claim | Verdict | Evidence & nuance |
|---|---|---|
| Proxmox VE can be installed on plain Debian; PVE 9 = Debian 13 (Trixie) | **Confirmed** (D) | *Install Proxmox VE on Debian 13 Trixie* wiki; Roadmap ("Based on Debian Trixie (13)", PVE 9.0 released 5 Aug 2025). ISO installer is the supported route; the wiki says you must remove the Debian kernel; admin guide warns it "is not trivial, especially when LVM or ZFS is used". |
| Proxmox ships ZFS, no DKMS | **Confirmed** (D) | Admin guide §3.9: "There is no need for manually compile ZFS modules - all packages are included." Applies to the Proxmox kernel, not a Debian-on-top install that keeps the Debian kernel. PVE 9.2 ships ZFS 2.4. |
| Proxmox recommends Docker in a VM, not LXC | **Partial** (D) | No such sentence in the LXC chapter. The OCI/"Application Containers" section says nesting inside a QEMU VM "remains a recommended practice" for maximum isolation / live migration. Config reference: `keyctl` "is required to use docker inside a container" (unprivileged only; default 0); `nesting` "will expose procfs and sysfs contents of the host to the guest". Admin guide: "not recommended to run docker directly on your Proxmox VE host." Older doc versions not checked. |
| Proxmox installer has no root-disk LUKS; Debian installer does | **Partial** (D/C) | Debian half confirmed (*Debian installer guide*: "create them using encrypted LVM"). Proxmox half: no official statement found, only absence; forum (community, 2024): "There is no official way to encrypt PVE/PBS." Admin guide: native ZFS encryption "is experimental"; no GRUB boot from encrypted pools. |
| Debian OpenZFS = `zfs-dkms` from contrib | **Confirmed** (D) | OpenZFS *Getting Started — Debian*. "Rebuilt on every kernel update" is an inference from DKMS behaviour. |
| Ubuntu packages ZFS with its kernel (no DKMS) | **Confirmed, dated** (C/vendor blog) | Ubuntu 19.10 blog (2019): "no DKMS is involved." No current Ubuntu doc could be fetched. |
| Lifecycle | **Partial** (D) | Debian: 5 years (3 full + 2 LTS); Trixie standard EOL 2028-08-09, LTS 2030-06-30. Ubuntu LTS: 5 years standard, up to 10 with Pro/ESM. Proxmox: supported about as long as Debian security support (~3 years); **PVE 8 reached end-of-life Aug 2026**; major upgrades are manual via apt (*Upgrade from 8 to 9*). Debian release cadence not verified. |
| Proxmox memory requirements | **Partial** (D) | Minimum 1 GB (evaluation only); recommended 2 GB for OS/services plus guests; ZFS: "~1 GB per TB of used storage" (system requirements) vs "4 GB plus 1 GB per TB raw" (ZFS chapter) — **the two pages disagree**. No idle-RAM figure published. |

### 6.2 Drives, HBA & hardware

| Claim | Verdict | Evidence & nuance |
|---|---|---|
| ST4000NM0023 = Constellation ES.3, 4 TB, 7200 rpm, SAS 6 Gb/s, 128 MB cache | **Confirmed** (V) | Seagate Product Manual 100671510 Rev F (Sept 2016) and datasheet DS1769.3. Datasheet: sectors 512/520/528, MTBF 2.0 M h, AFR 0.44%, 8760 power-on h/yr; manual: workload <550 TB/yr. |
| Recording is CMR (not shingled) | **Not stated** (V/I) | Manual says "perpendicular recording"; no mention of "shingled". CMR is inferred from the drive's age. |
| Power draw | **Confirmed** (V) | Datasheet (SAS 4 TB): idle 7.80 W, typical operating (random read) 11.86 W. (SATA ES.3 figures are lower — not applicable.) AFR/MTBF are vendor ratings, not field data. |
| Drives can be PI-formatted | **Confirmed** (V) | Datasheet lists "Protection Information (T10 DIF): Yes"; manual §9.8: PI Types 1 and 2 (no Type 3), 520-byte physical sectors; standard models ship 512-byte. **Check your drives before burn-in.** |
| `mpt3sas` prints "Raid" only on IR firmware | **Partial** (S) | Linux `mpt3sas_base.c` prints it only if IOC facts advertise integrated RAID. No vendor/kernel doc states "IT firmware omits Raid". |
| `sas2flash -list` shows "(IT)"/"(IR)" | **Community-only** (C) | Broadcom guides don't document that output line; TrueNAS forum and a blog show it (SAS2008/SAS2116). No SAS3008 sample found. `sas2flash` = SAS2 cards, `sas3flash` = SAS3. |
| Hardware RAID cards unsuitable for ZFS | **Confirmed** (D) | OpenZFS *Hardware*: "Hardware RAID controllers should not be used with ZFS." TrueNAS hardware guide: use HBA/passthrough/JBOD, flash IT firmware. Proxmox ZFS wiki: use HBA/IT mode. |
| `sg_format` is the fix for PI/520-byte formatting | **Partial** (D/C) | sg_format(8): destroys all data; PI change requires re-format; check `P_TYPE`/`PROT_EN` via `sg_readcap --long`. PI-only removal: `sg_format --format --fmtpinfo=0` (do **not** add `--size` for PI-only). TrueNAS forum: run PI removal and sector-size change as separate steps (C). Runtime on 4 TB: 7.6 h (455 min) without verify, 15.3 h (917 min) with verify (Seagate manual). **"Linux/ZFS can't use PI drives" is community-only.** |
| `smartctl -x` on SAS shows health status, grown defects, uncorrected errors, power-on time | **Confirmed** (S) | smartmontools `scsiprint.cpp`: "SMART Health Status", "Elements in grown defect list", error counter log (read/write/verify "Total uncorrected errors"), "Accumulated power on time, hours:minutes" (label is hours:minutes). smartctl man page does not list the labels. |
| i5-8500 supports AES-NI and VT-d | **Confirmed** (V) | Intel ARK (via summary). ECC: No. |
| HP EliteDesk 800 G4 SFF expansion & power | **Confirmed** (V) | Maintenance & Service Guide c06472102: one x16, one x16 downshifted to x4, two x1 — **low-profile cards only**; **250 W PSU** (80 PLUS Platinum); two 3.5" bays, one 2.5", slim optical; three SATA 3.0 ports; two M.2 2280 + one M.2 2230 WLAN. Guide gives no HBA cooling or cable-routing advice. |

### 6.3 ZFS / TrueNAS

| Claim | Verdict | Evidence & nuance |
|---|---|---|
| ZFS encryption cannot be enabled on an existing dataset | **Confirmed** (D) | OpenZFS `zfsprops(7)`: "encryption must be specified at dataset creation time and it cannot be changed afterwards." TrueNAS: "You cannot add encryption to an existing dataset!" The send/recv migration workaround isn't stated in the pages read. |
| TrueNAS key mode auto-unlocks at boot (key stored in config DB) | **Not confirmed** (D) / **community-only** (C) | Docs: key-encrypted datasets cannot be locked/unlocked; passphrase datasets can and need manual unlock; "If your system loses power or you restart the system, all encrypted datasets and zvols automatically lock" (**ambiguous — may cover key mode too**). Pool-level encryption is key-based; export the key/JSON ("Losing one key makes the entire pool inaccessible"). Forum posts say keys are in `freenas-v1.db` on the boot pool. Boot-device-loss recovery not documented. **Test before relying on it (§13).** |
| TrueNAS minimum RAM; "1 GB per TB" | **Partial / Refuted** (D) | Hardware guide: **8 GB** minimum, "add 1 GB for each drive added after eight", ~1 GB per 50 GB L2ARC, ECC "strongly" recommended. **No "1 GB per TB" rule.** |
| TrueNAS in a VM: vendor guidance | **Confirmed — and stricter than assumed** (D/vendor blog) | Hardware guide: virtualizing "is not safe for regular deployment… when storing production or critical data", "intended only for use as a development environment", "not a supported configuration"; "Pass hardware disks or the entire storage controller… if possible". TrueNAS blog (2023-04): controller via PCI passthrough; avoid virtual disks and hardware RAID; "consider assigning a minimum of 16GB". |
| Proxmox ZFS ARC default | **Refuted (50%)** (D) | Proxmox ZFS wiki: default ARC = 10% of host RAM, clamped to 16 GiB (earlier versions reportedly 50%/62.5% — unverified). Set with `options zfs zfs_arc_max=<bytes>` in `/etc/modprobe.d/zfs.conf`. |
| Proxmox native ZFS encryption | **Caveat** (D) | "Native ZFS encryption in Proxmox VE is experimental"; known limitations (replication; checksum errors with snapshots/ZVOLs); manual unlock after boot recommended. |
| ZED emails on pool errors; scheduled scrub | **Confirmed / Partial** (D) | ZED via `zed.rc` `ZED_EMAIL_ADDR` (not in `zed(8)`); Debian default: scrub on the second Sunday of each month (Debian packaging; Proxmox side verified only through a 2021 patch). Upstream's monthly timer is opt-in. |
| Mirror members need not be the same model | **Partial** (D) | No man-page requirement for identical models; a size mismatch is refused at creation unless `-f`. "Capacity = smallest member" is true in practice but no quote found. |
| Single disk → mirror via `zpool attach` | **Confirmed** (D) | `zpool-attach(8)`: a non-mirrored vdev "automatically transforms into a two-way mirror"; resilver starts. |

### 6.4 Backups, Docker, apps

| Claim | Verdict | Evidence & nuance |
|---|---|---|
| B2 Object Lock modes | **Confirmed** (D) | Governance: "modified or overridden by clients with appropriate app key capabilities" — needs the `bypassGovernance` capability and flag; Compliance: "cannot be removed by any user, but retention dates can be extended". Docs name no "account owner" — **that wording is unverified**. |
| restic `forget --prune` vs Object Lock | **Partial** (C) | restic's official docs don't cover Object Lock. Maintainer (forum, 2023-09-05): "There's unfortunately no support for Object Locks in restic so far." Prune failing on locked packs is very likely but undocumented. Three years old — recheck current restic. |
| Compose v1 EOL; `version:` key | **Confirmed** (D) | Docker's v1 branch: "Compose V1 is officially End of Life." `version:` is "only informative" (not literally "obsolete"). The EOL month is from secondary sources only. |
| Docker install guidance | **Partial** (D) | apt repository is the primary method; `docker.io`/`docker-compose` are listed as unofficial packages to remove. `get.docker.com` "not recommended for production environments". **No official Docker statement about snap** was found. |
| HAOS in a VM | **Confirmed** (D) | "Home Assistant requires UEFI to boot"; non-secureboot OVMF; minimums 2 GB RAM, 2 vCPU, 32 GB disk. Autostart/"Start at boot" not mentioned in official docs. |
| Vaultwarden `HIBP_API_KEY`, SMTP vars | **Confirmed** (S/D) | `HIBP_API_KEY` is in the repo's `.env.template` (not the wiki). SMTP: wiki lists `SMTP_HOST/FROM/PORT/SECURITY/USERNAME/PASSWORD`; `SMTP_FROM` required with `SMTP_HOST`. |
| Vaultwarden SQLite backup | **Confirmed** (D) | Wiki: use `.backup` in `sqlite3` ("the best way to back up a database file that may be in active use"); plain copying only if the DB is not in use, and include the `-wal` file. |
| mDNS doesn't traverse Tailscale subnet routers | **Partial** (I) | No official mDNS/Bonjour statement; Tailscale docs say multicast/broadcast "might behave differently". Use an IP or DNS name. |
| Tailscale defaults | **Confirmed** (D) | Default policy lets all devices access all others; subnet routes need approval unless `autoApprovers` covers them. |

### 6.5 Network & apps

| Claim | Verdict | Evidence & nuance |
|---|---|---|
| ISC DHCP "removed in 25.x"; Kea default | **Refuted** (D) | 25.1 release notes: ISC "still be around… in 25.7 but likely moves to plugins for 26.1"; 25.7: default DHCP switched from ISC to **Dnsmasq**; 26.1: "ISC-DHCP moves to a plugin" (auto-installed on upgrade); manual: "ISC DHCP is end-of-life". Kea is for larger setups (>1000 clients); **Dnsmasq is the default**. 26.7 notes show no removal. Repo line is `phase-0:293` (the auditor cited 294). |
| Kea does not register hostnames in Unbound | **Confirmed** (D) | OPNsense Kea manual: "not possible to register hostnames dynamically between KEA and Unbound, only static reservations… on an Unbound service restart." Kea supports RFC2136 DDNS to external servers only. |
| Dnsmasq does DHCP + DNS with lease registration | **Confirmed, with wording caveat** (D) | Dnsmasq manual lists "Register DHCP Static Mappings" and a domain override; the lease option is labelled "Register ISC DHCP4 Leases" on that page (looks like copy-paste; live UI label unconfirmed). |
| GS308 unmanaged / no VLAN; GS308E and TL-SG108E have 802.1Q | **Confirmed** (V) | Netgear GS308 page "Unmanaged Essentials Switch" (no VLAN mention — absence inferred); GS308E "Easy Smart Managed", 64 VLANs per Netgear page (a community snippet said 32 — unverified); TL-SG108E: "IEEE 802.1q", "up to 32 VLANs". FUTO's "GS308" most likely means GS308E. |
| EAP225/EAP610 standalone with VLAN per SSID | **Partial** (D) | Generic Omada EAP standalone docs: up to 8 SSIDs per band, VLAN per SSID; TP-Link standalone configuration guide lists EAP225 v3 but **not EAP610**. Captive portal/scheduling need a controller. |
| Immich compose current state | **Confirmed; repo stale** (D) | Docs (updated 2026-10-08, v3.3.1): services `immich-server`, `immich-machine-learning`, `redis` (Valkey), `database` (custom Postgres 14 with VectorChord + pgvecto.rs); port `2283:2283`; `.env` with `IMMICH_VERSION`, `DB_PASSWORD`, `UPLOAD_LOCATION`, `DB_DATA_LOCATION`; `example.env`: "Network shares are not supported for the database." Repo mismatches: `phase-4:538` (3001), `:556` (pgvecto-rs pg16), `:515,:1504` ("v1.91+"), `:1291` ("3 containers"), `:latest`, `version: '3.8'`, no `.env`. |
| Immich external library & pinning | **Confirmed** (D) | External libraries are mounted `:ro`; remove `:ro` only if Immich should delete files/write XMP sidecars. `IMMICH_VERSION` "can" be pinned (optional); read release notes before upgrading; downgrades unsupported. |

---

## 7. Audit Claims Revised by the Fact-Check

These statements were made during the audit or the discussion and are now corrected. They matter because the earlier versions may already have shaped a decision.

1. **"ISC DHCP removed in 25.x, so Kea loses lease registration; Dnsmasq was rejected" (A5/A6, `phase-0:293-296`).** ISC was deprecated, not removed; **Dnsmasq became the default in 25.7 and registers leases**. D-20 must be re-evaluated; Phase 0 needs correcting. The OPNsense version the owner runs is unconfirmed (repo says 25.x; 26.7 exists).
2. **"Proxmox recommends Docker in a VM, not an LXC" (C4/B19).** Overstated. `keyctl` is *required* for Docker in unprivileged LXC; a VM is advised for maximum isolation. Running Docker on the Proxmox *host* is what's discouraged.
3. **"TrueNAS stores the key in its config and auto-unlocks" (encryption option C).** Not supported by primary docs (community-only, ambiguous docs). Option C's key benefit is unproven.
4. **"8 GB TrueNAS VM is fine / 1 GB per TB rule met" (B12).** TrueNAS docs don't state 1 GB/TB; they discourage virtualizing for critical data and a TrueNAS-authored blog suggests ≥16 GB for a production VM.
5. **"ZFS ARC default 50% of RAM" (FUTO heading).** Proxmox's current default is 10% (max 16 GiB); FUTO's own scripts never set it.
6. **"FUTO says use the `get.docker.com` script" (C5).** True of FUTO, but Docker documents that script as not for production; use the apt repository.
7. **Object Lock "including the account owner" (B23).** Unverified wording; Governance needs a `bypassGovernance` key, Compliance blocks everyone.
8. **"PSU is 180/200 W" (agent assumption).** HP's guide says 250 W.

---

## 8. Host OS Comparison: Proxmox vs Ubuntu Server vs Debian

**Real question.** Proxmox VE *is* Debian plus the Proxmox kernel, KVM/LXC tooling and web UI (§6.1). The choice is whether to keep the Proxmox layer, and if not, which plain base to use.

**Is Proxmox "industry standard"?** *Opinion, no source:* not "the" standard — enterprise standards are VMware, Hyper-V and the KVM stacks behind the big clouds. Proxmox is a mature open-source KVM/LXC platform used by SMBs with paid support, and a solid mainstream choice for a multi-VM homelab.

**FUTO's position.** FUTO picks Ubuntu for beginner-friendliness and community, then says "If you wish to use another distro, GO FOR IT!" — Debian is explicitly allowed. FUTO uses Ubuntu + libvirt VMs, i.e. closer to "plain distro + KVM" than to Proxmox.

| | Proxmox VE | Ubuntu Server | Debian |
|---|---|---|---|
| What it is | Debian + hypervisor + web UI | Debian-derived, beginner-friendly | The base the others build on |
| Pros | Web UI for VMs/containers; snapshots and `vzdump` built in; ZFS included in its kernel; LXC isolation; fits the HAOS/TrueNAS plans | FUTO's commands match exactly; newer hardware kernels; biggest community; ZFS packaged without DKMS | Minimal and stable; no snap; lowest RAM use; full control at install (incl. LUKS root) |
| Cons | Heavier (docs budget 2 GB); native ZFS encryption "experimental"; manual major upgrades; admin UI on :8006; Docker-in-LXC needs `keyctl` | Snap push (FUTO warns about snap Docker); no built-in VM management or backups | Most manual (libvirt, backups, snapshots are yours); ZFS via DKMS; stable can carry older kernels |
| Fit for this stack | Already documented (Phases 2–4) and, per the docs, deployed | Closest to FUTO | Closest to FUTO's idea; everything rebuilt |

**Doc correction.** The "Why Proxmox" table (`homelab-setup-guide:682-688`) marks Ubuntu "❌ Limited" for virtualization. That's unfair — Ubuntu with KVM/libvirt is a full hypervisor, and it is what FUTO uses.

**Recommendation (opinion).** Stay on Proxmox; if ever leaving it, choose Debian over Ubuntu (no snap, more minimal; Ubuntu's one real edge is that FUTO's commands work unchanged).
1. Switching cost is real (Phases 2–4 rewritten, running services migrated).
2. Manageability: snapshots, backup jobs and a UI matter with many services and little admin time; the audit shows backups are already the weak spot. On Debian/Ubuntu these are scripts you own (FUTO's backup script is ~300 lines).
3. Honest cost: on 16 GB, plain Debian with Docker on the host would be lighter. That is the real argument against Proxmox here.

**What would flip it:** wanting the smallest footprint and fewest layers, and accepting maintenance of libvirt and backup scripts → Debian directly. Not FUTO alignment alone.

Side note: a Debian install with LUKS root and Proxmox added on top is a community workaround for OS-disk encryption (§6.1) — relevant only if OS-disk encryption (B1) is wanted. Not currently recommended.

---

## 9. Encryption-at-Rest Options

*Decision is time-boxed: the pool must be created encrypted or not (§6.3). Threat model assumed (not confirmed with the owner): the realistic risk is a drive leaving the house (RMA, disposal, theft of a single drive), not burglary of the whole PC. If whole-PC theft matters, choose B.*

| Option | Pros | Cons |
|---|---|---|
| **A. No encryption** (current docs) | Everything starts after a reboot; simplest | Anyone holding a drive can read it, including a failed drive thrown away or returned — and a dead drive can't be wiped |
| **B. Passphrase, typed at boot** (FUTO: `aes-256-gcm`, `keylocation=prompt`) | Strongest; protects even if the whole PC is stolen | After every reboot/power cut the pool stays locked until unlocked; NFS-mounted services sit empty (remote unlock via Tailscale is possible); restart checklist must be rewritten; forgotten passphrase = total loss |
| **C. Key stored on the system** (TrueNAS key mode) | Intended to auto-unlock at boot; protects a drive leaving the house | **Auto-unlock not confirmed in official docs** (§6.3, §7.3); key lives on the NVMe in the same box (no protection against whole-PC theft); if the NVMe dies the exported key is the only way in |

**Rules that apply to every encrypted option.**
- Export the key/passphrase and store it **off the box, not in self-hosted Vaultwarden** (this is the circular dependency B3/C2).
- A single-key loss makes the whole pool inaccessible (TrueNAS docs).
- On **Proxmox-native ZFS**, encryption is documented as *experimental* with known limitations (§6.3). On a **TrueNAS VM**, encryption is documented and supported — but the VM itself is vendor-unsupported for critical data. Putting LUKS *beneath* ZFS is a possible middle path that has **not** been verified.

**Previous recommendation:** C. **Status: on hold** until the auto-unlock test (§13) passes and D-13 is decided.

---

## 10. New Hardware: Drives & HBA Verification Checklist

**Facts (see §6.2).** ES.3 SAS, 7200 rpm, 7.8 W idle / 11.86 W operating each, designed for 24/7. Two used drives of the same model are likely to have many power-on hours and may share a batch; the mirror survives one failure, so the B2 backup matters more. The HP SFF has exactly two 3.5" bays, one low-profile x16 slot (HBA) and spare x4/x1 slots for a NIC; PSU is 250 W; the case has limited airflow (guess about drive heat — measure it).

**Commands to run on the Proxmox host (unrun — owner to paste output).**

```bash
# 1. What is the card, and which driver owns it?
lspci -nn | grep -i -E 'sas|lsi|broadcom|raid'
dmesg | grep -i -E 'mpt2sas|mpt3sas|megaraid'

# 2. Do the drives show as SAS, with 512-byte sectors?
lsblk -d -o NAME,SIZE,MODEL,TRAN,ROTA,LOG-SEC,PHY-SEC

# 3. Is IOMMU on, and is the HBA alone in its group? (needed only for passthrough to a VM)
cat /proc/cmdline
dmesg | grep -i -E 'DMAR|IOMMU' | head
find /sys/kernel/iommu_groups/ -type l | grep -i <HBA pci address from step 1>

# 4. Drive health (SAS reports differently) — per drive
apt install -y smartmontools sg3-utils
smartctl -x /dev/sdX
sg_readcap -l /dev/sdX
```

**How to read it.**
- Driver `mpt2sas`/`mpt3sas` = HBA; `megaraid_sas` = hardware RAID card (needs IT/JBOD first — §6.2).
- Definitive IT vs IR check: `sas2flash -list` (SAS2xxx) or `sas3flash -list` (SAS3xxx); the dmesg "Raid" capability token is a good but undocumented indicator.
- `TRAN` = `sas` for both drives confirms they go through the HBA.
- `smartctl -x`: want `SMART Health Status: OK`, grown defect list 0 or very low, uncorrected errors 0 (read/write/verify); note power-on hours.
- `sg_readcap -l`: `prot_en=1` means PI-formatted → reformat with `sg_format --format --fmtpinfo=0` (**destroys data**; 7.6–15.3 h per drive; do not pass `--size` for PI-only). 520/528-byte logical sectors would need a separate size change.

**Order of operations.**
1. Verify HBA (steps 1–3). 2. Read drive health and PI status (step 4) — **before** any destructive test. 3. Fix PI/sector format if needed. 4. Burn-in (SAS variant of `homelab-setup-guide:1708-1797`: `badblocks -w` works; SMART attributes differ). 5. Decide D-13/D-03. 6. Create the pool.

---

## 11. Documentation Drift (Not FUTO-Derived)

Internal inconsistencies found along the way. These do not need a FUTO conflict decision; the owner has been asked to approve fixing them.

| Item | Location | Problem |
|---|---|---|
| ISC DHCP "removed" claim | `phase-0:293-296` | Wrong (§6.5, §7.1) |
| Stale DHCP menu path | `phase-3:565-579` | Menu doesn't exist (per `phase-0:294`) |
| Default creds vs installer password | `phase-0:218-219` vs `:132-136` | Contradiction |
| `http://` router URLs | `phase-3:508,513,515` | Should be HTTPS |
| Realistic-looking AdGuard admin password literal | `phase-3:478` | Replace with a placeholder (CLAUDE.md placeholder convention) |
| Stray `192.168.15.x` | `phase-3:508,709` | Typo/stray subnet |
| IoT subnet in Traefik allowlist | `phase-3:709` | 192.168.50.0/24 should not reach servers |
| AdGuard placement/upstreams/domain drift | `homelab-setup-guide:884-900` vs `phase-3` | Docker vs systemd; plain vs DoH; `.lan` vs real domain |
| Google DNS note | `phase-2:140-155,770`; `phase-3:315` | Stale "change later" note (A11) |
| vzdump "Weekly" vs manual | `README:110`, `homelab-setup-guide:655` vs `phase-4:1244-1256` | No schedule exists |
| Object Lock wording | `homelab-setup-guide:626-628` vs `phase-4:370` | Contradiction |
| Immich ML/ingestion claims | `README:98`, `phase-4:1386`, `homelab-setup-guide:942,1467` | Describe containers/paths that aren't configured |
| Cloudflare Tunnel status | `phase-1:69`, `phase-4:1486-1490`, `homelab-setup-guide:247-270` | Docs disagree whether it exists; stale "Nginx PM"/"Phase 5 not written" |
| Ubuntu "Limited" virtualization | `homelab-setup-guide:682-688` | Unfair; Ubuntu + KVM is a full hypervisor |
| TrueNAS/HDD assumptions | `README:122,397-409`, `homelab-setup-guide:49-52,388,695,715,1700-1920` | Written for WD Red Plus on a SATA card, NAS "blocked until HDD added"; now SAS drives + HBA are installed |
| OPT1/OPT2 "no defined purpose" | `phase-0:317` | The owner's Proxmox host lives on OPT1 (§16.2); Step 0.6.3 can no longer be optional |
| "FUTO-aligned" Home Assistant label | `homelab-setup-guide:1372-1374` | Section diverges (no static IP, `.local`, VLAN mDNS) |

---

## 12. Decision Register

Every FUTO conflict needs the owner's decision (fix / accept / defer). **Statuses as of 2026-10-19 are in the table below the register** (the register itself is the original text). "Recommendation" is the author's opinion with reasoning; "Updated by fact-check" notes changes since first presented.

| ID | Decision | FUTO / evidence | Options | Recommendation | Updated by fact-check |
|---|---|---|---|---|---|
| D-01 | Backup-key location (B3/C2) | FUTO: key in a non-self-hosted manager + paper | Paper / hosted manager / both | **Fix** — put `RESTIC_PASSWORD`, B2 key and vault master password off-box; if the NVMe/CT101 dies the vault and the key to its backup are lost together | — |
| D-02 | Self-hosting a password manager (C1) | FUTO: "This is a bad idea" | Keep Vaultwarden / hosted manager / Vaultwarden + second copy | Keep if wanted, but document the risk and the D-01 recovery path | Vaultwarden supports HIBP key and SMTP (§6.4) |
| D-03 | Encryption at rest (B1/B2, §9) | FUTO: LUKS + encrypted ZFS | A / B / C | Was C; **on hold** pending auto-unlock test and D-13 | Option C's premise unconfirmed (§7.3); Proxmox-native encryption "experimental" |
| D-04 | Drive-failure alerts (B7) | FUTO: 15-min cron + Postfix mail | smartd / ZED / TrueNAS alert mail / smartctl exporter | **Fix before real data lands**; also name the mail relay (D-26) | ZED email is documented (`zed.rc`); Debian scrubs monthly by default |
| D-05 | IoT firewall rule shape (A21/A22/A19) | FUTO: default deny + allow-list | Default deny / keep allow-WAN + block RFC1918 alias + DNS-to-gateway allow | Adopt default deny, or widen the block to an RFC1918 alias; remove 192.168.50.0/24 from `lan-only` | — |
| D-06 | NFS export scope (B20) | FUTO: backup dataset root-only | Restrict to specific LXC IPs / keep backups off NFS | **Fix** — restrict exports | Immich docs: DB can't be on a network share |
| D-07 | Docker install (C5) | FUTO: Compose v2, official install | apt repo + `docker compose` | **Fix** — official apt repository + Compose v2 (not `get.docker.com`, not `docker.io`) | Compose v1 EOL confirmed; `get.docker.com` not for production |
| D-08 | Image pinning/update (C6) | FUTO pins Frigate; Immich release compose | Pin versions + update procedure | **Fix**, Immich and Vaultwarden first | Immich: pinning optional; downgrades unsupported |
| D-09 | Immich photo model (C7–C10) | FUTO: Syncthing + external library + read-only archive | FUTO model / Immich app upload + Syncthing for files | Owner's pick; either way rewrite the Immich step on the current release compose, move secrets to `.env`, back up the Postgres dir | **Compose confirmed stale (v3.3.1)** |
| D-10 | Docker in LXC vs VM (C4/B19) | FUTO: Docker in VMs | Keep LXC + document `keyctl`/nesting / move Docker to a VM | Keep LXC, add the `keyctl` step and the nesting security note | **Revised (§7.2): LXC is supported** |
| D-11 | HA addressing (C16) | FUTO: static IP + DHCP reservation; no `.local` | Reservation + IP in app | **Fix** — reservation plus IP; drop the redundant Tailscale add-on | mDNS over Tailscale: inferred, no official statement; HA docs confirm UEFI/2 GB |
| D-12 | Hardcoded Google DNS (A11) | FUTO: all DNS via router | Point host/CTs at `192.168.5.1` / document exception | **Fix** | — |
| D-13 | ZFS location | FUTO: native ZFS + Samba on host OS | TrueNAS VM (and 16 vs 32 GB) / ZFS on Proxmox host | Leaning ZFS-on-host on 16 GB (saves the VM RAM, no passthrough) — **but weigh**: TrueNAS VM is vendor-unsupported for critical data and wants ~16 GB; Proxmox-native encryption is experimental | **Materially changed by §6.3** |
| D-14 | Host OS (§8) | FUTO: Ubuntu, other distros allowed | Proxmox / Debian / Ubuntu | **Stay on Proxmox**; Debian over Ubuntu if leaving | PVE 8 is EOL — confirm you run PVE 9 |
| D-15 | Tailscale ACL baseline (A16) | FUTO: per-user scope | Baseline ACLs / leave optional | **Fix** — family members shouldn't reach OPNsense/Proxmox admin | Default allow-all confirmed |
| D-16 | Cloudflare Tunnel (A27) | FUTO: no public exposure | Dev/staging only / drop | Owner's pick; reconcile three docs either way | — |
| D-17 | Optional OpenVPN section (A14) | FUTO params | Delete / align with FUTO | Delete (contradicts "zero open ports", needs a public IP) | — |
| D-18 | IP-level blocklists (A9) | FUTO: dual IP + domain blocking | Add / record as omission | Owner's pick | — |
| D-19 | Full-tunnel exit node (A15) | FUTO: Redirect Gateway | Add exit-node option / record omission | Owner's pick | — |
| D-20 | DHCP→DNS registration (A5/A6) | FUTO: `hostname.home.arpa` via ISC | Kea (manual overrides) / Dnsmasq DHCP+DNS | **Re-evaluate** — Dnsmasq is OPNsense's default and registers leases | **Premise refuted (§7.1)** |
| D-21 | Syncthing hardening (C11/C12) | FUTO: global discovery off, fixed address, DCIM Send Only | Adopt / defer | **Fix** (small, high value) | — |
| D-22 | vzdump schedule/retention/location (B14/B15/B18) | FUTO: weekly job, 56 days, separate pool | Add a scheduled job + retention + target / drop the "weekly" claim | Add the job; back up `/etc/pve` | — |
| D-23 | Backup consistency (B16/C3/C10) | FUTO: stop VM for consistency | Stop-or-dump step (`sqlite3 .backup`; Postgres dump) + include Immich DB | **Fix** | Vaultwarden wiki confirms `.backup` |
| D-24 | Object Lock / restic (B23) | n/a | Test `forget --prune`; choose Compliance vs Governance; reconcile wording | **Test first** (§13) | restic has no Object Lock support (2023 maintainer) |
| D-25 | Drive choice / AFR check (B9) | FUTO: Backblaze AFR method | n/a now | **Superseded** — drives already bought; document used-SAS caveats and rely on B2 | Datasheet AFR 0.44% is vendor spec |
| D-26 | Scope additions | FUTO covers calendar/contacts, ONLYOFFICE, Frigate, SMTP relay; self-hosted email infeasible under CGNAT | Add to roadmap / "not doing" each | Owner's pick; record email as "not doing" | — |
| D-27 | RAM | Docs: 32 GB mandatory with TrueNAS VM | Buy 32 GB / run lean on 16 GB / ZFS on host | The docs' own table is full at 16 GB without a NAS VM (`homelab-setup-guide:88-101`) | TrueNAS 8 GB min; blog suggests ≥16 GB for a VM |
| D-28 | Server network = OPT1 (`192.168.6.0/24`), not LAN (§16.2) | LAN is used by the TP-Link mesh (owner) | — | **Decided by owner (2026-10-11):** make the host's move to OPT1 permanent, static IP. Proposed address `192.168.6.10/24`, gateway `192.168.6.1` (outside the DHCP pool `.150–.254`); exact address awaiting owner confirmation | New finding; implications in §16.2 |
| D-29 | OPT1 firewall rule shape | FUTO: trusted/untrusted, default deny + allow-list | Keep "allow OPT1 net → any" (`phase-0:343-354`) / restrict OPT1→LAN (mesh) | Open — the doc's rule lets servers reach the mesh LAN; consider blocking OPT1→LAN except what's needed | New |
| D-30 | Docs rewrite scope for the new subnet | ~360 references to `192.168.5.x` across 8 files (§16.2) | Case-by-case rewrite / leave and add an override note | Case-by-case: only server-side hosts move; OPNsense LAN (`192.168.5.1`) and mesh clients stay | Proposed; owner has not approved the rewrite |


### Status after the docs fixes (2026-10-19)

The work order [`2026-10-19-17-20-plan-docs-fixes-work-order.md`](2026-10-19-17-20-plan-docs-fixes-work-order.md) was executed on `main` (not pushed). Commits: Task 1 `a367a4a`/`7be6c18`, Task 2 `ba942bd`, Task 3 `f4a44ee`, Task 4 `ad9f900`, Task 5 `5e6eced`, Task 6 `de679b5`, Task 7 `74a82f2`.

| Status | IDs | Where |
|---|---|---|
| **Done** | D-13, D-27, D-14, D-03 (option A), D-25, D-04, D-06 | Task 1 (host-side ZFS, 16 GB, no encryption + wipe procedure, alerts and NFS scope in design doc §14) |
| **Done** | D-01, D-22, D-23 | Task 2 (off-box key, scheduled vzdump, consistent DB backups) |
| **Done** | D-12, D-15, D-05, D-11 | Task 3 (DNS via OPNsense, Tailscale ACL baseline, IoT middle option, HA addressing) |
| **Done** | D-10, D-07, D-08, D-21, D-09 | Task 4 (Docker, pinned images, Immich on the release compose with app upload, Syncthing) |
| **Done** | D-28, D-30, D-29 | Task 5 (server subnet `192.168.6.x`; owner kept "allow OPT1 net → any", recorded as a deviation) |
| **Done** | D-17, D-16, D-02 | Task 6 (OpenVPN removed; Cloudflare Tunnel relabelled optional; Vaultwarden kept alongside a hosted manager) |
| **Open** | D-18, D-19, D-20, D-24, D-26 | Owner's decision or test still pending (D-20 DHCP service, D-24 restic/Object Lock test, D-26 scope and mail relay) |

Deviations accepted from these decisions are recorded in README's "Deviations from FUTO" table (`74a82f2` and the follow-up row).

---

## 13. Still Unconfirmed — Tests to Run

| Item | How to settle it |
|---|---|
| TrueNAS key-mode auto-unlock at boot | On the empty pool: create a key-encrypted test dataset, reboot the TrueNAS VM, check whether it is unlocked; note what the UI shows |
| Whether Linux/ZFS can't use PI-formatted drives | Run `sg_readcap -l` on both drives first; if `prot_en=0` and 512-byte sectors, moot |
| ES.3 is CMR (explicit wording) | Ask Seagate support or find a spec stating recording method; low risk given age and "perpendicular recording" |
| Proxmox installer lacks root LUKS | Absence in docs only; confirm on a test install if OS-disk encryption becomes wanted |
| `restic forget --prune` on a Governance-locked bucket | Test on a throwaway bucket with a short retention; re-read current restic docs |
| IT vs IR indicator | `sas2flash -list` / `sas3flash -list` output from the owner's HBA |
| EAP610 standalone VLAN-per-SSID | TP-Link model-specific page or a test |
| Debian release cadence; Ubuntu current ZFS docs | Low priority; neither is load-bearing |
| mDNS over Tailscale subnet routing | Test `homeassistant.local` from a remote client |
| Which OPNsense version is installed | `System → Firmware` on the router (decides D-20) |
| IoT can reach ONT/OPNsense (A21) | Test from an IoT-VLAN client once the VLAN exists |
| IPv6 bypass of DNSBL (A25) | Check whether IndiHome delivers IPv6 (`ping6`/test site) |

---

## 14. Proposed Work Order & Files to Change

**Nothing below has been done.** It starts only after the owner answers the decision register.

1. **Before creating the pool (urgent).** Verify HBA/drives (§10) → decide D-13, D-03 → SAS burn-in variant → pool creation steps. Touches `docs/homelab-setup-guide.md` (HDD migration plan, §§ 7, 12 "Stage A") and README's storage rows.
2. **Security/backup fixes.** D-01, D-06, D-22, D-23, D-24 → `phase-4-core-services.md`, `homelab-setup-guide.md`.
3. **Network fixes.** D-05, D-11, D-12, D-15, D-20 → `phase-0`, `phase-2`, `phase-3`, `phase-5`, VLAN section of `homelab-setup-guide.md`.
4. **Docker/Immich.** D-07–D-10 → `phase-3` (CT101 creation: `keyctl`/nesting), `phase-4`.
5. **Docs drift (§11).** Fix the standalone inconsistencies.
6. **Deviations table.** Fill README's "Deviations from FUTO" with every *accepted* difference (topic, FUTO, this guide, why) — Proxmox/LXC/Tailscale/OPNsense/Traefik/Vaultwarden plus each D-xx accepted.
7. **Housekeeping.** Each edited guide file gets its `Last updated` date and an appended changelog row (CLAUDE.md convention). Commit messages follow `type(scope): description`.

---

## 15. Sources

**FUTO.** [Introduction to a Self Managed Life](https://wiki.futo.org/index.php/Introduction_to_a_Self_Managed_Life:_a_13_hour_%26_28_minute_presentation_by_FUTO_software) — content under Creative Commons Attribution.

**Proxmox / Debian / Ubuntu.**
- https://pve.proxmox.com/wiki/Install_Proxmox_VE_on_Debian_13_Trixie
- https://pve.proxmox.com/pve-docs/pve-admin-guide.html (v9.2.13)
- https://pve.proxmox.com/pve-docs/chapter-pct.html
- https://pve.proxmox.com/wiki/Roadmap
- https://pve.proxmox.com/wiki/FAQ
- https://pve.proxmox.com/wiki/Upgrade_from_8_to_9
- https://pve.proxmox.com/wiki/ZFS_on_Linux
- https://pve.proxmox.com/wiki/System_Requirements
- https://openzfs.github.io/openzfs-docs/Getting%20Started/Debian/index.html
- https://www.debian.org/releases/stable/amd64/ch06s03.en.html
- https://www.debian.org/releases/
- https://ubuntu.com/about/release-cycle
- https://ubuntu.com/blog/enhancing-our-zfs-support-on-ubuntu-19-10-an-introduction

**Drives / HBA / hardware.**
- Seagate Constellation ES.3 SAS Product Manual 100671510 Rev F: https://www.seagate.com/www-content/product-content/enterprise-hdd-fam/enterprise-capacity-3-5-hdd/constellation-es-3/en-us/docs/100671510f.pdf
- Seagate datasheet: https://www.seagate.com/www-content/product-content/constellation-fam/constellation-es/constellation-es-3/_shared/docs/constellation-es-3-ds1769-3-1502us.pdf
- HP EliteDesk 800 G4 Maintenance & Service Guide c06472102: https://h10032.www1.hp.com/ctg/Manual/c06472102.pdf
- Linux `mpt3sas_base.c`: https://raw.githubusercontent.com/torvalds/linux/master/drivers/scsi/mpt3sas/mpt3sas_base.c
- sg_format(8): https://manpages.debian.org/testing/sg3-utils/sg_format.8.en.html ; sg_readcap(8): https://manpages.debian.org/testing/sg3-utils/sg_readcap.8.en.html
- smartmontools `scsiprint.cpp`: https://raw.githubusercontent.com/smartmontools/smartmontools/master/smartmontools/scsiprint.cpp
- OpenZFS hardware guidance: https://openzfs.github.io/openzfs-docs/Performance%20and%20Tuning/Hardware.html
- Broadcom SAS2Flash guide: https://docs.broadcom.com/doc/12353205 ; SAS3 Flash utility guide: https://docs.broadcom.com/doc/DB13-000507-01
- Community: TrueNAS forum on 9211-8i flashing (IT/IR output), TrueNAS forum on SAS format warnings

**ZFS / TrueNAS.**
- https://openzfs.github.io/openzfs-docs/man/master/7/zfsprops.7.html
- https://openzfs.github.io/openzfs-docs/man/master/8/zpool-attach.8.html
- https://openzfs.github.io/openzfs-docs/man/master/8/zpool-create.8.html
- https://raw.githubusercontent.com/openzfs/zfs/master/cmd/zed/zed.d/zed.rc
- https://www.truenas.com/docs/scale/datasets/encryption/encryptingdatasets/
- https://www.truenas.com/docs/scale/gettingstarted/tnhardwareguide/
- https://www.truenas.com/blog/yes-you-can-virtualize-freenas/
- Debian ZFS README: https://metadata.ftp-master.debian.org/changelogs/contrib/z/zfs-linux/zfs-linux_2.3.9-0+deb13u1_README.Debian

**Backups / Docker / apps.**
- https://www.backblaze.com/docs/cloud-storage-object-lock
- https://www.backblaze.com/docs/cloud-storage-enable-object-lock-with-the-native-api
- https://forum.restic.net/t/backblaze-object-lock-ransomware-protection/6651 (maintainer post, 2023-09-05)
- https://github.com/docker/compose/tree/v1
- https://docs.docker.com/engine/install/debian/ ; https://docs.docker.com/reference/compose-file/version-and-name/
- https://www.home-assistant.io/installation/alternative/ ; https://www.home-assistant.io/installation/linux/
- https://raw.githubusercontent.com/dani-garcia/vaultwarden/main/.env.template ; https://github.com/dani-garcia/vaultwarden/wiki/Backing-up-your-vault ; https://github.com/dani-garcia/vaultwarden/wiki/SMTP-Configuration
- https://tailscale.com/kb/1192/acl-samples ; https://tailscale.com/kb/1019/subnets ; https://tailscale.com/docs/concepts/tailscale-osi

**Network / apps.**
- https://docs.opnsense.org/releases/CE_25.1.html ; …/CE_25.7.html ; …/CE_26.1.html ; …/CE_26.7.html
- https://docs.opnsense.org/manual/dhcp.html ; …/manual/kea.html ; …/manual/dnsmasq.html ; …/manual/unbound.html
- https://www.netgear.com/business/wired/switches/unmanaged/gs308/ ; https://netgear.com/business/products/switches/web-managed/gs308e.aspx
- https://www.tp-link.com/us/business-networking/easy-smart-switch/tl-sg108e/
- https://www.tp-link.com/us/configuration-guides/configuring_eap_standalone_eap/?configurationId=18698
- https://docs.immich.app/install/docker-compose ; https://docs.immich.app/guides/external-library ; https://docs.immich.app/install/upgrading

---

## 16. Update Log — Hardware Results & Network Decision

Recorded later on 2026-10-11. Values below were **typed by the owner** from the Proxmox console (the console machine is separate), not pasted as raw output.

### 16.1 Hardware verification results

**HBA**

| Check | Owner reported | Reading |
|---|---|---|
| Driver | `mpt2sas_cm0`; no `megaraid_sas` | Plain HBA driver, not a hardware RAID card — ZFS can use the disks directly (§6.2) |
| `dmesg` capabilities | No `Raid` token | Most likely IT firmware. Strong evidence, not proof (no vendor doc states it; kernel source supports it, §6.2) |
| Chip generation | Driver is `mpt2sas` | Suggests a SAS2-generation chip (inference; `lspci -nn` would confirm) |
| `sas2flash` / `sas3flash` | Not installed | Expected: Broadcom flashing tools, not part of Proxmox. Not needed; skipped |
| `lsblk` | Both drives `TRAN=sas`; `LOG-SEC`/`PHY-SEC` and sizes as expected (512; ~3.6T) | Both drives are visible individually through the HBA |
| IOMMU lines | Not run | Only needed if ZFS goes in a TrueNAS VM (D-13a) |

**Drives (baseline before any burn-in)**

| | sda | sdb |
|---|---|---|
| SMART health status | OK | OK |
| Elements in grown defect list | **2** | 0 |
| Total uncorrected errors (read / write / verify) | 0 / 0 / 0 | 0 / 0 / 0 |
| Accumulated power-on time | 55540:00 h:m | 55539:39 h:m |
| Temperature | 47 °C | 47 °C |
| Serial | Z1Z4CMNE00009445CGPN | Z1Z42NA900009441PXZP |

**Reading**
- Neither drive is failing; both are **old**: 55540 h is about 6.3 years of continuous running (55540 ÷ 8760).
- **Power-on time is 21 minutes apart and the serials share the prefix `Z1Z4`.** Inference: they ran together for their whole life, probably as a pair in one machine, and likely come from the same batch. FUTO warns same-batch drives tend to fail close together; a mirror covers one failure, not two, so the B2 backup matters more.
- **Warranty:** the Seagate datasheet lists a 5-year limited warranty (3 years for some units shipped Dec 2011–Jun 2012). Manufacture date unknown; at 6.3 years it has probably expired (inference). Seagate has a warranty lookup page.
- **Temperature:** the Seagate manual gives a maximum operating case temperature of **60 °C** and rates MTBF at a sustained **40 °C** case temperature. 47 °C is within the limit but above the MTBF reference; re-check under burn-in load.
- **2 grown defects on sda:** the drive found and remapped two bad spots. I have no source for a pass/fail threshold. Opinion: record 2 as the baseline, re-check after burn-in, reject sda if the count grows.
- Drives pulled from servers may carry old RAID/ZFS signatures; the destructive burn-in will wipe them.

**Still pending:** `sg_readcap -l` (needs `sg3-utils`, which could not be installed because the host had no internet — §16.2). Fallbacks, both unconfirmed from memory: `cat /sys/block/sdX/integrity/format` and `smartctl -i /dev/sdX | grep -i -E 'protection|formatted|logical block'`.

**Versions**
- Proxmox: `pve-manager/9.1.9`, running kernel `7.0.0-3-pve`. PVE 9 is supported; the docs fetched show 9.2.x exists, so a minor update is available (not urgent, not part of this work).
- OPNsense: `26.7.4_1`. The repo's Phase 0 was written for 25.x. In 26.x Dnsmasq is the default DHCP service and ISC DHCP is a plugin (§6.5); other 25.x → 26.x differences in Phase 0 have **not** been checked.
- Which DHCP service the router runs (Kea / Dnsmasq / ISC plugin) is **unanswered** — it decides D-20.

### 16.2 Network finding: the Proxmox host is on OPT1

**Symptom.** The Proxmox host could not reach the internet, so `apt install sg3-utils` failed.

**Diagnosis (not yet confirmed by command output).**
- Phase 2 configures Proxmox as `192.168.5.10/24`, gateway `192.168.5.1` (`phase-2:138-153`, `:722-728`).
- The cable is actually in OPNsense's **OPT1** port because LAN carries the TP-Link mesh (owner). Phase 0 Step 0.6.3 defines OPT1 as `192.168.6.1/24`, Kea pool `192.168.6.150–.254`, with an "allow OPT1 net → any" rule (`phase-0:321-354`). The host's address and gateway are therefore on the wrong network for the port it uses.
- Whether the router actually has Step 0.6.3 configured is not confirmed. A runtime-only test was given to the owner (add `192.168.6.10/24` to `vmbr0`, set the default route via `192.168.6.1`, ping `192.168.6.1`, `1.1.1.1`, `deb.debian.org`); its result has not been reported.

**Owner decision (2026-10-11).** Make the change permanent: the Proxmox host moves to the OPT1 network and stays **static** (DHCP would put it in the `.150–.254` pool and break everything pointing at `.10`). Proposed: `192.168.6.10/24`, gateway `192.168.6.1`.

**Router-side requirements (Step 0.6.3 stops being optional).** OPT1 enabled as `192.168.6.1/24`; an allow rule on OPT1; outbound NAT covering OPT1 (automatic mode normally does; unverified for this router); Unbound must answer queries from `192.168.6.0/24`; Kea on OPT1 only matters for DHCP clients.

**Host-side changes (permanent).** `/etc/network/interfaces` address and gateway; `/etc/hosts` hostname entry (`phase-2:357`) so the hostname resolves to the new IP; DNS later (D-12: point the host at `192.168.6.1` once Unbound allows it).

**Ripple effects on the guide.**

| Area | Impact |
|---|---|
| Tailscale | OPNsense advertises only `192.168.5.0/24` (`phase-0:517-518`). Remote access to Proxmox and anything on OPT1 needs `192.168.6.0/24` advertised **and approved** in the admin console, plus a firewall rule from the Tailscale net to OPT1 (`phase-0:513` says Tailscale → any). |
| Access from the mesh LAN | Clients on the mesh (`192.168.5.x`) reach `https://192.168.6.10:8006` through OPNsense; LAN's default allow rule should permit it (unconfirmed for this router). |
| LXC containers / VMs | Anything on `vmbr0` joins OPT1: CT100/CT101 expect `192.168.5.100/101` (`phase-3`, `phase-4`) and would need `192.168.6.x`. **Whether they already exist, and with which IPs, is unknown (asked).** |
| DNS / Traefik | Split-DNS Host Overrides, AdGuard and Traefik `lan-only` allowlist (`phase-3:709`) reference `192.168.5.x`. |
| NFS exports | Future TrueNAS/NFS exports are scoped to `192.168.5.0/24` (`homelab-setup-guide:1844-1850`) → the server network. |
| Docs volume | **360 references** to `192.168.5.x`: README 40, `homelab-setup-guide` 43, phase-0 47, phase-1 3, phase-2 39, phase-3 61, phase-4 74, phase-5 53. Not all move: the OPNsense LAN gateway `192.168.5.1` and mesh clients stay on `192.168.5.0/24`; only server-side hosts move. |
| Firewall posture | The documented "allow OPT1 → any" rule lets servers reach the mesh LAN and the router admin UI — D-29. |

**Opinion.** Putting servers on their own OPNsense interface, separate from the mesh LAN, is a legitimate segmentation design and fits FUTO's trusted/untrusted principle. It just isn't what the guide currently describes.

### 16.3 Decisions status

| Item | Status |
|---|---|
| Treat FUTO as source of truth; attribution in README; rule in CLAUDE.md; audit + reconcile | **Done / instructed** |
| FUTO vs repo conflicts: discuss with the owner first, owner decides | **Standing instruction** |
| Host network on OPT1, static IP, permanent change (D-28) | **Decided** (exact address pending confirmation) |
| D-01 … D-27 | **All open**; the owner has not yet answered the fix/accept/defer list or the Step 3 questions (D-13, D-27, D-03, D-14, D-02, D-09, D-16, D-18, D-19, D-26) |
| Fix the §11 documentation inconsistencies | **Awaiting yes/no** |
| Docs rewrite for the new subnet (D-30) | **Awaiting approval** |

### 16.4 Open questions for the owner

> Superseded by the ordered checklist in [§18](#18-resume-checklist-pending-items-in-order); kept for history.

1. Result of the runtime connectivity test (`192.168.6.1`, `1.1.1.1`, `deb.debian.org`).
2. Do CT100/CT101 (or any other guests) already exist, and with which IPs?
3. Which DHCP service runs on the router (Kea, Dnsmasq, ISC plugin)?
4. `sg_readcap` results (`prot_en`, `p_type`, logical block length) once the host is online.
5. Confirm `192.168.6.10/24` as the host address.
6. The Step 3 decisions and the fix/accept/defer replies from the original to-do list.

### 16.5 Proxmox vs Debian — re-assessment with the owner's data

**Owner-reported data (2026-10-11).**
- Nothing is stored yet, so migration cost is zero; only "some installed stuff" exists.
- `free -h` on the Proxmox host: **1.5 GiB used**, swap unused.
- `pct list`: containers `network-svc` and `core-svc` are installed but unused. `qm list`: **empty** (no VMs).
- The owner sees backups/recovery as Proxmox's main benefit and RAM as Debian's, and notes RAM prices are high (not verified here).

**Assessment (opinion).**
- With migration cost at zero, the choice is features vs RAM. The RAM saving from Debian is capped below 1.5 GiB (the host's entire current use), under 10% of 16 GiB; the realistic saving is smaller. The big RAM decisions are guests (TrueNAS VM, Home Assistant OS, the AI stack), not the host OS.
- Backups, snapshots and rollback are the audit's weakest area (B14–B18) and Proxmox provides the tooling, though no job is scheduled yet.
- **Recommendation: stay on Proxmox.** My guess, not data: roughly three in four that it is still the right call a year from now.
- What could still favor Debian: if the owner will **never run a VM** (no Home Assistant OS), Proxmox mostly wraps Docker in containers, and Proxmox's docs advise against Docker on the host itself.
- Hedge: design for portability (compose files and `.env` backed up off-box, data on ZFS datasets); OpenZFS pools are generally portable (general knowledge, not checked here), so either choice is reversible.
- **D-14 status: owner has not yet confirmed.** A final yes is on the checklist (§18).

---

## 17. Planned AI Stack (Open WebUI, Hermes, 9Router, Open Design)

**Source and reliability.** This section is based on a **summary the owner pasted** of a separate Claude chat (the share link could not be fetched). Nothing in it has been independently verified here: product names, model names and versions, pricing, the DeepInfra and "free tier" claims, and the "must share a host with Hermes CLI" constraint are all secondhand. Treat it as the owner's plan, not as fact.

**The planned stack (owner's summary).**

| Piece | Role | Notes from the summary |
|---|---|---|
| Open WebUI | Everyday chat interface | Memory, artifacts, theming |
| Hermes Agent | Agent behind the UI | Persistent cross-session memory; also drives the design tool |
| 9Router | Model gateway | Routes across a subscription tier, a cheap tier and a free tier; per-combo effort levels |
| DeepInfra | Hosted model provider | Per-token pricing; self-serve |
| Open Design | Self-hosted design tool | Must run in the **same container/host as Hermes CLI** so it can spawn Hermes and inherit its 9Router connection |

The summary suggests building incrementally: Open WebUI + 9Router + DeepInfra first, then Hermes, then Open Design.

**What this answers.**
- **9Router** is a model gateway. **Hermes** is a general agent (chat engine, memory, design driver) — and also the agent from `docs/plans/2026-09-29-20-00-plan-hermes-opnsense-api-access.md`.
- **No local LLMs are planned** (models are hosted). The 16 GB host is therefore not pressured by model weights; the five apps' own RAM use is **unknown** (no verified figures; measure after deploying).

**Implications for the host decision (D-14, opinion).** The stack strengthens the case for Proxmox: an agent with broad tool access benefits from its own container or VM with snapshot-before-change and rollback, and Open Design + Hermes CLI must share one container/host, which maps cleanly to one LXC. It is neutral on RAM.

**Risks and concerns (opinion unless stated).**
1. **Credential blast radius.** The OPNsense plan gives Hermes full read-write API access (the plan calls it the highest-blast-radius integration in the lab). The same Hermes is now planned as a general chat/research/coding engine that ingests web content and skills. Content-borne instructions (prompt injection) could then reach a firewall-admin credential. Recommended: **do not put the OPNsense API key in the general-purpose Hermes**; use a separate instance or a narrow, scripted tool with a dedicated API user and per-change config backups (the existing plan's safety net).
2. **Secrets concentration.** 9Router will hold keys/tokens for several providers. Keep them in `.env` files with `chmod 600`, off-repo, backed up off-box, and **not only in self-hosted Vaultwarden** (the circular dependency in B3/C2).
3. **Provider terms.** The summary routes a consumer subscription (Claude Pro) and a "free tier" through a gateway. **I have not verified** whether those providers' terms allow that; check each provider's current terms before relying on it, since account restrictions are possible.
4. **Exposure.** Keep Open WebUI, 9Router and Hermes reachable only over the LAN/Tailscale; no public ports (consistent with A13/A27).
5. **Maintenance load.** Five independently maintained projects; pin versions and keep compose files off-box (C6/D-08).

**Placement suggestion (proposal, not decided).** A new container (the plan documents mention a future CT102) for the AI stack on the OPT1 network (§16.2), with Hermes CLI and Open Design in the same container, snapshotted before upgrades. Whether Open WebUI and 9Router share it or sit in their own container is open.

### 17.1 Open questions, elaborated

**Q1. Should Hermes keep full control of OPNsense?**

*Why it matters.* A bad firewall change could cut LAN, DNS and Tailscale at once, because all three live on the router; console access may be the only way back (Hermes plan §2). If Hermes runs behind the router it manages, a bad change can also cut its own recovery path.

| Option | What it means | Risk | Cost |
|---|---|---|---|
| A. Separate OPNsense-only agent | A second Hermes instance or a small script for router tasks only; no web, chat or skill packs | Low — untrusted content never reaches it | One more thing to run |
| B. Same Hermes, scoped API user | One Hermes with a dedicated `svc-hermes` OPNsense user limited to chosen privileges | Medium — the credential sits next to untrusted input | Cheapest |
| C. Propose-only | Hermes drafts changes; the owner applies them | Lowest while useful | Owner stays in the loop; whether Hermes has a confirm mode is unknown (the Hermes plan says so too) |
| D. No OPNsense access | Drop the integration | None | Lose the automation |

*Opinion.* Start with A and read-only (config download, diffs, reviews); add write permission only after watching it work. For speed, B with the plan's safety net (dedicated API user, config backup before every write). OPNsense can also restrict who may reach its admin page and API by source address (general knowledge, not checked) — useful with either option.
*Needed from the owner:* which tasks Hermes should do on OPNsense (the Hermes plan lists blocklist upkeep, rule review, full config-as-code), because that sets the scope.

**Q2. Provider terms.** None of this is verified, and the assistant's knowledge may predate current policy.

| Tier | What to find out |
|---|---|
| Claude Pro subscription via a gateway | Whether the consumer terms allow using a subscription login through third-party tools or only the official apps; otherwise the account could be restricted. Check Anthropic's Consumer Terms and Help Center pages on using subscriptions with other tools |
| "Free tier" (Kiro AI) | How it is accessed: if the gateway reuses a login token from an official client instead of an official API, that is a terms-of-service risk and fragile |
| DeepInfra (pay per token) | Normal API use; check data retention/training policy and whether spend limits exist |

*Privacy.* A gateway sends content to every provider it routes to; career-coaching and personal research would go to whichever tier handles it. Decide which tier may see which data. *Opinion:* use official API keys for anything that matters; treat subscription and free routes as optional extras the stack must not depend on.

**Q3. Placement and access.**
- *VM or LXC.* LXC is lighter but shares the host kernel, and Docker inside needs `keyctl` and nesting (§6.1); nesting exposes the host's procfs/sysfs. A VM gives kernel-level isolation (Proxmox's docs call a VM a recommended practice "for maximum isolation") at a few hundred MB more (guess, unmeasured); about 14 GiB is free. *Opinion:* a **VM** for Hermes + Open Design (the part that executes things); Open WebUI and 9Router can share it at first. Start near 4 GB (guess) and adjust after measuring.
- *Network.* Simplest start: OPT1 with the host. Phase 0 defines a spare OPT2 (`192.168.7.1/24`) that could isolate the AI VM from the servers, but that needs a second connection on the Proxmox host (second NIC or VLANs); whether the host has one is unknown. Decide later.
- *Access.* LAN and Tailscale only, no public ports. Remote access needs `192.168.6.0/24` advertised in Tailscale (§16.2). Disable open sign-up in Open WebUI if it has that setting (check its docs).

**Q4. When to document it.** Wait: the summary's own build order is Open WebUI + 9Router + DeepInfra, then Hermes, then Open Design. Add a README "Planned Additions" line now; write a phase doc after storage and backups are solid.

---

## 18. Resume Checklist (Pending Items, In Order)

Tags: **[blocks]** = later steps depend on it. Run commands on the Proxmox console unless stated; the owner types results back (the console machine is separate).

### A. Get the host online [blocks]
1. **Runtime test** (reverts on reboot):
   ```bash
   ip addr add 192.168.6.10/24 dev vmbr0
   ip route replace default via 192.168.6.1
   ping -c 2 192.168.6.1
   ping -c 2 1.1.1.1
   ping -c 2 deb.debian.org
   ```
   Report which pings worked. If `vmbr0` is not the interface carrying the cable, `ip -br link` shows which one is.
2. **If `192.168.6.1` does not answer or `1.1.1.1` fails:** in OPNsense confirm Interfaces → Overview shows OPT1 as `192.168.6.1/24` and Firewall → Rules → OPT1 has the allow rule (`phase-0:321-354`).
3. **Confirm `192.168.6.10/24`** as the permanent host address.
4. **Make it permanent** (only after step 1 works):
   ```bash
   cp /etc/network/interfaces /root/interfaces.bak
   grep -n '192.168.5' /etc/network/interfaces /etc/hosts
   sed -i 's#192\.168\.5\.10/24#192.168.6.10/24#; s#gateway 192\.168\.5\.1$#gateway 192.168.6.1#' /etc/network/interfaces
   diff /root/interfaces.bak /etc/network/interfaces      # STOP and show the diff
   sed -i 's#192\.168\.5\.10#192.168.6.10#' /etc/hosts
   ifreload -a        # if it errors, a reboot applies the file
   ip -br addr; ip route; hostname -I; ping -c 2 1.1.1.1
   ```
   Then test `https://192.168.6.10:8006` from a mesh client. For remote access, advertise `192.168.6.0/24` in Tailscale and approve it (`phase-0:517-518`).

### B. Finish the hardware checks [blocks burn-in]
5. `apt install -y sg3-utils`, then `sg_readcap -l /dev/sda` and `/dev/sdb`. Report `prot_en`, `p_type` and `Logical block length` per drive. (Fallbacks, unconfirmed: `cat /sys/block/sdX/integrity/format`; `smartctl -i /dev/sdX | grep -i -E 'protection|formatted|logical block'`.)
6. Which DHCP service OPNsense runs (Kea DHCP, Dnsmasq, or the ISC plugin) — decides D-20.
7. `pct config 100 | grep -E 'hostname|memory|net0'` and the same for 101 (use the real IDs from `pct list`) — tells whether the containers need new `192.168.6.x` addresses.

### C. Decisions
8. **D-14** — confirm staying on Proxmox.
9. Will Home Assistant OS be run? (the main reason for any VM)
10. **D-13** (ZFS on the Proxmox host vs a TrueNAS VM), **D-27** (RAM), **D-03** (encryption A/B/C; option C's auto-unlock is untested — §13).
11. Fix / accept / defer for D-01, D-04–D-08, D-10–D-12, D-15, D-17, D-20–D-24 (recommendations in §12), or "take recommendations".
12. Fix the §11 documentation inconsistencies? yes/no.
13. Approve the docs rewrite for the new subnet (D-30)? The assistant would do it case by case.
14. AI stack: Q1 OPNsense scope for Hermes, Q2 provider terms checked, Q3 placement (§17.1).

### Not allowed yet
`badblocks -w`, `sg_format` and ZFS pool creation stay off until steps 5 and 10 are done and a burn-in plan is agreed.

### Reply template
```
A1: ping results: 192.168.6.1 ___  1.1.1.1 ___  deb.debian.org ___
A3: 192.168.6.10/24 ok? ___
B5: sda prot_en=__ p_type=__ block=__ ; sdb prot_en=__ p_type=__ block=__
B6: DHCP service: ___
B7: CT100: ___ ; CT101: ___
C8: stay on Proxmox? ___   C9: HAOS? ___
C10: D-13 ___  D-27 ___  D-03 ___
C11: take recommendations (except ___)
C12: fix drift? ___   C13: approve rewrite? ___
C14: Hermes OPNsense scope ___ ; terms checked ___ ; VM or LXC ___
```

---

## 19. Decision Log — 2026-10-19

Owner answers from the question rounds on 2026-10-19. Phase numbers here are the **new** numbering (Phase 1 = Hardware Selection). Register IDs refer to §12.

| ID | Decision | Owner's answer | Consequence for the docs |
|---|---|---|---|
| D-13 | ZFS location | **ZFS on the Proxmox host** | No TrueNAS VM and no HBA passthrough. The README/design-doc TrueNAS and "blocked until HDD" assumptions (§11 row "TrueNAS/HDD assumptions") must be rewritten for host-side ZFS. Samba/NFS and ZED alert email are configured on the host (Samba in an LXC with a bind mount is a possible variant — unverified). D-04 (drive-failure alerts) now means ZED + `smartd` on the host. |
| D-27 | RAM | **Stay at 16 GB; upgrade only when needed** | Replace "32 GB mandatory with a TrueNAS VM" with: 16 GB is fine without a NAS VM; plan 32 GB if the Home Assistant OS VM and heavier services run together. |
| D-14 | Host OS | **Stay on Proxmox** | No change to Phase 4. |
| — | Home Assistant OS | **Yes, planned** | Keep the HAOS VM in the roadmap (Phase 13); HA docs minimum is 2 GB RAM / 2 vCPU / 32 GB disk (§6.4); the design doc budgets 4 GB. |
| D-01, D-04–D-08, D-10–D-12, D-15, D-17, D-21–D-23 | Fix list | **Take all recommendations** | To be fixed in the docs in the §14 order. D-20 (re-evaluate) and D-24 (test first) are **not** included. |
| Phase 1 scope | Prices/shop links in Phase 1? | **No — criteria + actual build only** | Prices and Indonesian shop links stay in design doc §15; Phase 1 links there. |
| D-03 | Encryption at rest | First answered "decide after the auto-unlock test" — that test (§13 row 1) was about *TrueNAS* key mode and is obsolete with D-13 = host-side ZFS. Re-asked for Proxmox-native ZFS: **A — no encryption, plus a written drive-retirement wipe procedure** | Create the pool unencrypted. **Deviation from FUTO** — add a row to README's "Deviations from FUTO" (topic, FUTO: LUKS/encrypted ZFS, this guide: none, why: Proxmox-native ZFS encryption is experimental, with checksum errors reported with snapshots; offsite B2/restic backups are encrypted). Needs a drive-retirement wipe procedure in the docs (a dead drive cannot be wiped). The options table below is kept for the record; revisit if Proxmox drops "experimental". |
| D-30 | Docs rewrite for the new server subnet | **Yes, case by case** | Only server-side hosts move to `192.168.6.x` (Proxmox, CT100, CT101 and what depends on them: Tailscale routes, split-DNS, Traefik allowlist, NFS scope). OPNsense LAN `192.168.5.1` and mesh clients stay. Show the diff before and after. |
| §11 | Standalone documentation inconsistencies | **Yes, fix all** | Fix every row of §11. The "TrueNAS/HDD assumptions" row is answered by D-13 and is rewritten for host-side ZFS. |

### D-03 re-framed for Proxmox-native ZFS (owner chose A)

Facts (read directly from the [Proxmox VE ZFS on Linux wiki](https://pve.proxmox.com/wiki/ZFS_on_Linux), 2026-10-19):
- "Native ZFS encryption in Proxmox VE is experimental."
- "There is currently no support for booting from pools with encrypted datasets using GRUB" and "only limited support for automatically unlocking encrypted datasets on boot".
- "It is recommended to either unlock storage datasets manually after booting, or to write a custom unit to pass the key material needed for unlocking on boot to zfs load-key."
- Known limitations: "Replication with encrypted datasets" and "checksum errors when using Snapshots or ZVOLs."
- Default ARC: 10% of host memory, clamped to 16 GiB.

From search-result summaries of the OpenZFS docs (pages not read in full): `keylocation` accepts `prompt`, a `file://` path or an http(s) URL, and `zfs load-key -a` loads the keys of all encryption roots ([zfs-load-key(8)](https://openzfs.github.io/openzfs-docs/man/master/8/zfs-load-key.8.html), [zfsprops(7)](https://openzfs.github.io/openzfs-docs/man/v2.3/7/zfsprops.7.html)). Encryption must be chosen at dataset creation (OpenZFS `zfsprops(7)`, §6.3).

Options on the Proxmox host:

| Option | What it is | Cost |
|---|---|---|
| A | No encryption | A discarded/RMA'd drive is readable. Needs a wipe-on-retire procedure (cannot wipe a dead drive). **Deviates from FUTO** — would need a row in README's "Deviations from FUTO". |
| B | Passphrase (`keylocation=prompt`), unlock manually after each boot | Strongest; pool stays locked after every reboot until unlocked (NFS-mounted services empty). |
| C′ | Key file on the NVMe (`keylocation=file://`) + a custom systemd unit running `zfs load-key -a` | Auto-unlocks, protects a drive leaving the house; key sits in the same box (no protection against whole-PC theft); Proxmox itself says only "limited support". |

Assistant's opinion (a guess, ~55/45) was **A + a written drive-retirement wipe procedure**, because the wiki lists checksum errors with snapshots under native encryption and this pool is meant to use snapshots; revisit when Proxmox drops the "experimental" label. **The owner chose A on 2026-10-19.**

### Also done on 2026-10-19 (not decisions)
- Guide renumbered +2 with a new Phase 1 skeleton (see handoff).
- Five pre-existing broken references fixed: README links to design doc §13/§14; the three wrong-phase step references; the eight dangling step references; Phase 7's "Next" pointer; the legacy remote-access labels in the design doc (replaced with real phase numbers).
