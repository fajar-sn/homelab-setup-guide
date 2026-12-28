# Home Server & Remote Access Setup Guide
**Based on your situation: IndiHome CGNAT + HP EliteDesk 800 G4 SFF + OPNsense**
**Stack: DevOps-grade homelab with CI/CD, monitoring, and cloud staging**
**Current phase: drives and HBA installed; the ZFS pool on the Proxmox host is not created yet (see §14)**

**Created:** 2026-04-26 · **Last updated:** 2026-12-24 (see [Changelog](#changelog))

---

## Table of Contents
1. [Your Network Situation](#1-your-network-situation)
2. [CGNAT Explained](#2-cgnat-explained)
3. [Remote Access Solutions](#3-remote-access-solutions)
4. [Recommended Architecture](#4-recommended-architecture)
5. [Your Hardware: HP EliteDesk 800 G4 SFF](#5-your-hardware-hp-elitedesk-800-g4-sff)
6. [Storage Planning](#6-storage-planning)
7. [OS & Software Stack](#7-os--software-stack)
8. [App Stack — Full Decision Guide](#8-app-stack--full-decision-guide)
9. [CI/CD Pipeline Architecture](#9-cicd-pipeline-architecture)
10. [Cloud Staging: AWS/GCP with Terraform & Ansible](#10-cloud-staging-awsgcp-with-terraform--ansible)
11. [Monitoring Stack & Notifications](#11-monitoring-stack--notifications)
12. [IoT VLAN & Home Automation](#12-iot-vlan--home-automation)
13. [Full Roadmap](#13-full-roadmap)
14. [HDD Migration Plan](#14-hdd-migration-plan)
15. [Buying Guide (Indonesian E-Commerce)](#15-buying-guide-indonesian-e-commerce)

---

## ⚠️ NVMe-Only Compromises

> Read this section first. These are the trade-offs you accept until the ZFS pool exists.
>
> **Status 2026-10-19:** the two SAS drives and the HBA are installed, but no pool has been created. ZFS will run on the Proxmox host (no TrueNAS VM); the runbook is [§14](#14-hdd-migration-plan).

```
┌─────────────────────────────────────────────────────────────────────┐
│               COMPROMISES — NVMe Only (No HDD)                     │
├─────────────────────────┬───────────────────────────────────────────┤
│ Compromise              │ Impact & Mitigation                       │
├─────────────────────────┼───────────────────────────────────────────┤
│ No data redundancy      │ If NVMe dies → ALL data lost              │
│                         │ Mitigation: offsite backup is MANDATORY   │
├─────────────────────────┼───────────────────────────────────────────┤
│ Limited capacity        │ 256GB NVMe = ~150GB usable after OS       │
│                         │ 500GB NVMe = ~380GB usable after OS       │
│                         │ Immich library size is constrained        │
├─────────────────────────┼───────────────────────────────────────────┤
│ No ZFS mirror           │ No automatic drive failure protection     │
│                         │ No ZFS snapshots (Proxmox snapshots only) │
├─────────────────────────┼───────────────────────────────────────────┤
│ No NAS shares yet       │ No SMB/NFS shares to Windows/Mac natively │
│                         │ Mitigation: Samba/NFS on the host (§14.5) │
├─────────────────────────┼───────────────────────────────────────────┤
│ No NAS file sharing     │ Cannot browse files from Windows Explorer │
│                         │ or Mac Finder over the network            │
├─────────────────────────┼───────────────────────────────────────────┤
│ Vaultwarden risk ↑↑     │ Passwords on single unmirrored drive      │
│                         │ Mitigation: Backblaze B2 backup DAILY     │
│                         │ This is non-negotiable                    │
├─────────────────────────┼───────────────────────────────────────────┤
│ SonarQube history       │ Analysis history stored on NVMe only      │
│                         │ Lost if drive fails before HDD added      │
├─────────────────────────┼───────────────────────────────────────────┤
│ Jenkins artifacts       │ Build artifacts + job history on NVMe     │
│                         │ Regenerable — low risk                    │
├─────────────────────────┼───────────────────────────────────────────┤
│ Prometheus metrics      │ Limited retention (set max 30 days)       │
│                         │ to prevent NVMe from filling up           │
└─────────────────────────┴───────────────────────────────────────────┘
```

### What You GAIN Without HDD (Upside)

```
┌─────────────────────────────────────────────────────────────────┐
│ Benefit                │ Detail                                  │
├────────────────────────┼─────────────────────────────────────────┤
│ (superseded)           │ The drives and HBA are already bought   │
│ No NAS VM needed       │ No VM RAM cost → 16GB is enough (D-27)  │
│ Simpler architecture   │ No PCIe passthrough, no ZFS pool setup  │
│ Faster to start        │ Day 1 ready — no waiting for hardware   │
│ Learn the stack first  │ Master Proxmox + services before adding │
│                        │ storage complexity                      │
└────────────────────────┴─────────────────────────────────────────┘
```

### RAM Situation (no NAS VM)

```
┌─────────────────────────────────────────┬──────────┐
│  Component                              │  RAM     │
├─────────────────────────────────────────┼──────────┤
│  Proxmox OS                             │   2 GB   │
│  NAS VM: none (ZFS runs on the host)    │   0 GB   │
│  ZFS ARC (limit set in §14.3)           │  ~3.2 GB │
│  LXC: Core Services                     │   8 GB   │
│  LXC: Dev & CI/CD  (SonarQube = 4GB)   │   6 GB   │
│  LXC: Monitoring                        │   2 GB   │
│  LXC: Network Services                  │   1 GB   │
│  LXC: Tunnel/Access                     │   0.5 GB │
│  LXC: Media (Jellyfin, planned)         │   4 GB   │
│  Free for Staging / AI Stack + buffer   │  ~5.3 GB │
├─────────────────────────────────────────┼──────────┤
│  TOTAL                                  │  32 GB   │
└─────────────────────────────────────────┴──────────┘

Owner decision 2026-12-20: upgrade to 32GB (replaces "stay at 16GB until a need appears", D-27).
The need: Immich asks for more than 4GB, and Jellyfin is added.
   Max for this model: 64GB, 4 slots × 16GB (HP-branded datasheet, Crucial and HP Community —
   HP's own QuickSpecs not opened). Check what is fitted now before buying: `dmidecode -t memory`.
⚠️ Until the upgrade is fitted, this table does not fit: run Core Services at 4GB (Phase 5 Step 5.5.1),
   and do not deploy Jellyfin.
⚠️ ZFS ARC: ~3.2GB is the Proxmox default (10% of RAM) only if the installer wrote it — this host was
   installed on ext4, so set the limit yourself (§14.3).
⚠️ Core Services 8GB = Immich's recommended RAM ("Minimum 6GB, recommended 8GB" —
   docs.immich.app/install/requirements), shared with the other CT101 services.
⚠️ Media 4GB: Jellyfin says "at least 8GB is recommended for the average deployment" but
   "For a Linux server running without a GUI, 4GB may be enough"
   (jellyfin.org/docs/general/administration/hardware-selection). Measure and raise if needed.
⚠️ Syncthing + Memos add ~100MB to Core LXC — negligible.
⚠️ Obsidian in the browser (Phase 6 Step 6.10) is not in this table: LinuxServer publishes no RAM figure
   (not measured). It comes out of Core Services' 8GB; stop it when not in use if Immich needs the room.
⚠️ Optional FileBrowser Quantum (Phase 7 Step 7.8) is not in this table: its own chart says 512MB
   minimum (not measured). It would come out of Core Services' 8GB or the free buffer.
⚠️ sanoid and Samba run on the host (Phase 7) — small, but not measured.
⚠️ Home Assistant HaOS VM needs 2–4GB and is not in this table; it comes out of the free ~5.3GB.
⚠️ Not in this budget yet (planned 2026-12-20, sizes unknown — measure after deploying): the Staging LXC (CT103, own apps + cloudflared) and the AI Stack LXC (CT104, Open WebUI, 9Router, Hermes, Open Design; no local models). See README "Planned Additions".
```

---

## 1. Your Network Situation

### Current Topology

```
┌─────────────────────────────────────────────┐
│                  IndiHome ISP               │
│         CGNAT — shared public IP            │
└──────────────────────┬──────────────────────┘
                       │ WAN (100.x.x.x — CGNAT)
                       ▼
            ┌─────────────────────┐
            │  Huawei HG8145V5    │
            │  (ONT / Router)     │
            │  192.168.100.1      │
            └──────────┬──────────┘
                       │ LAN (192.168.100.x)
                       ▼
            ┌─────────────────────┐
            │  OPNsense            │  ← WAN: 192.168.100.x (from Huawei)
            │  (Firewall/Router)  │  ← LAN: 192.168.5.1, OPT1: 192.168.6.1
            │  Double NAT ⚠️      │
            └──────────┬──────────┘
                       │ LAN (192.168.5.x)        │ OPT1 (192.168.6.x)
          ┌────────────┴───┐                      ▼
          ▼                ▼                 Home Server
     Your Laptop       Your Phone            192.168.6.10
     192.168.5.x       192.168.5.x
```

### Problem: Double NAT + CGNAT
- IndiHome's WAN IP on your Huawei shows `100.x.x.x` → **you are behind CGNAT**
- CGNAT = Carrier-Grade NAT = IndiHome shares one public IP across hundreds of customers
- **You cannot port forward through CGNAT** — inbound connections from the internet are blocked

### How to Verify
| Check | Where | Expected |
|---|---|---|
| Huawei WAN IP | Login `192.168.100.1` → Status → WAN | Shows your ISP-assigned IP |
| Real public IP | whatismyip.com | Should match Huawei WAN IP |
| CGNAT confirmed | Huawei WAN starts with `100.x.x.x` | You are behind CGNAT ❌ |

### If You Want a Public IP
Call IndiHome **147**:
> *"Saya minta public IP / IP publik untuk koneksi saya"*

---

## 2. CGNAT Explained

### What CGNAT Does

```
┌─────────────────────────────────────────────────────────────────┐
│                    IndiHome Infrastructure                      │
│                                                                 │
│  You       (100.x.x.x) ──┐                                     │
│  Neighbor1 (100.x.x.x) ──┤──► IndiHome NAT ──► ONE Public IP  │
│  Neighbor2 (100.x.x.x) ──┤                     (shared)        │
│  Neighbor3 (100.x.x.x) ──┘                                     │
└─────────────────────────────────────────────────────────────────┘
```

### Security Trade-offs
| | Benefit | Explanation |
|---|---|---|
| ✅ | Natural firewall | Nobody can initiate inbound connections to you |
| ✅ | Invisible to scanners | Shodan/bots cannot find your router |
| ❌ | No self-hosting | Cannot expose services to internet directly |
| ❌ | Loss of sovereignty | Must rely on tunnel services |

### The Core Paradox
> **CGNAT makes you more secure against threats you didn't ask for, but removes the security you actively want to build yourself.**

---

## 3. Remote Access Solutions

### Why Tunnels Work Behind CGNAT

```
CGNAT Rule:
  ❌  Internet ──────────────────► You    (blocked — no door in)
  ✅  You      ──────────────────► Internet (always allowed out)

The Exploit — 3 steps:

  STEP 1: Your device dials OUT first (CGNAT allows outbound)
  ┌──────────┐                          ┌─────────────────┐
  │ OPNsense  │ ──── outbound conn ────► │ Relay Server    │
  └──────────┘                          │ (Tailscale/VPS) │
                                        └─────────────────┘

  STEP 2: Connection stays open permanently (keepalive)
  ┌──────────┐ ◄──── persistent tunnel ──► ┌─────────────────┐
  │ OPNsense  │                              │ Relay Server    │
  └──────────┘                              └─────────────────┘

  STEP 3: Remote traffic rides the existing pipe back in
  ┌───────────┐        ┌─────────────────┐        ┌──────────┐
  │Your Phone │ ──────►│ Relay Server    │ ──────►│ OPNsense  │
  └───────────┘        └─────────────────┘        └──────────┘
                       CGNAT never sees a NEW inbound connection ✅
```

---

### Option A: Tailscale (Free, Easiest)

```
  ┌────────────────┐         ┌──────────────────────┐
  │ Your Phone /   │         │ Tailscale             │
  │ Laptop         │◄───────►│ Coordination Server   │
  └────────────────┘         │ (brokers connection)  │
                             └──────────┬───────────┘
                                        │ P2P WireGuard
                                        ▼
                             ┌──────────────────────┐
                             │ OPNsense              │
                             │ (Tailscale installed)│
                             └──────────┬───────────┘
                                        │
                                        ▼
                                  Your LAN + Server
```

| | Detail |
|---|---|
| **Protocol** | WireGuard-based |
| **Free tier** | Check current limits at tailscale.com/pricing — sufficient for a personal homelab either way |
| **Best for** | Private access — services, SSH, OPNsense admin |

---

### Option B: Cloudflare Tunnel (Free, Public URLs)

> **Status (owner decision, 2026-12-20): planned for staging only (Phase 9).** It was optional (2026-10-19); it is now planned for one use: public test URLs for staging builds of your own apps in the **Staging LXC (CT103)**. `cloudflared` runs **inside CT103** and points only at the staging apps — **not at Traefik on CT100**, so no public traffic reaches the proxy that serves Vaultwarden and Immich, which stay private (Tailscale only). FUTO's guide opens no public ports for anything; the difference is recorded in README's "Deviations from FUTO" table.

```
  ┌───────────────┐        ┌──────────────────┐
  │ Anyone on     │        │ Cloudflare Edge  │
  │ Internet      │───────►│ (your domain     │
  └───────────────┘        │  points here)    │
                           └────────┬─────────┘
                                    │ pushes down existing pipe
                                    ▼
                           ┌──────────────────┐
                           │ cloudflared in   │◄── dials OUT to Cloudflare
                           │ CT103 (Staging)  │
                           └────────┬─────────┘
                                    │
                                    ▼
                           staging apps in CT103 only
                           (not Traefik, not CT101)
```

| | Detail |
|---|---|
| **Best for** | Public URLs — dev/staging environments |
| **Limitation** | All traffic through Cloudflare, no large media |

---

### Option C: VPS WireGuard Relay (Paid, Best Long-Term)

```
  ┌───────────────┐        ┌──────────────────────────┐
  │ Your Phone /  │        │ Hetzner VPS              │
  │ Anyone        │───────►│ Public IP                │
  └───────────────┘        │ ┌──────────┐ ┌─────────┐ │
                           │ │  Caddy   │ │WireGuard│ │
                           │ │ (SSL)    │ │ Server  │ │
                           │ └──────────┘ └────┬────┘ │
                           └──────────────────┼───────┘
                                              │ WireGuard tunnel
                                              ▼
                                    ┌──────────────────┐
                                    │ OPNsense          │
                                    │ WireGuard client │
                                    └────────┬─────────┘
                                             ▼
                                       Your LAN + Server
```

---

### Full Comparison

| Factor | Tailscale | Cloudflare Tunnel | VPS WireGuard |
|---|---|---|---|
| **Cost** | Free | Free | ~$5/month |
| **Works behind CGNAT** | ✅ | ✅ | ✅ |
| **Custom domain** | ❌ | ✅ | ✅ |
| **Traffic privacy** | ⚠️ | ⚠️ Cloudflare sees it | ✅ E2E |
| **Long-term viability** | ⚠️ | ⚠️ | ✅ |

---

## 4. Recommended Architecture

### Full Network Topology

```
                               INTERNET
                                  │
            ┌─────────────────────┼──────────────────────┐
            ▼                     ▼                       ▼
 ┌────────────────────┐  ┌─────────────────┐  ┌─────────────────────┐
 │   Hetzner VPS      │  │    Tailscale    │  │    AWS / GCP        │
 │   (Singapore)      │  │    Network      │  │    Cloud Staging    │
 │   from €7.99/month │  │    P2P mesh     │  │  Provisioned by     │
 │  ┌──────────────┐  │  └────────┬────────┘  │  Terraform +        │
 │  │ Caddy (SSL)  │  │           │            │  Ansible            │
 │  └──────┬───────┘  │           │            └─────────────────────┘
 │  ┌──────▼───────┐  │           │
 │  │  WireGuard   │  │           │
 │  │  Server      │  │           │
 │  └──────┬───────┘  │           │
 └─────────┼──────────┘           │
           │ WireGuard             │ WireGuard P2P
           │ (always-on tunnel)    │ (outbound from OPNsense)
           ▼                       ▼
┌──────────────────────────────────────────────────────────────┐
│                      YOUR HOME NETWORK                       │
│                                                              │
│   ┌──────────────────────────────────────────────────────┐  │
│   │  Huawei HG8145V5 ◄── IndiHome CGNAT (100.x.x.x)     │  │
│   └────────────────────────┬─────────────────────────────┘  │
│                            │                                 │
│   ┌────────────────────────▼─────────────────────────────┐  │
│   │  OPNsense (LAN 192.168.5.1 / OPT1 192.168.6.1)        │  │
│   │  ┌──────────────┐  ┌─────────────┐  ┌────────────┐  │  │
│   │  │ Kea DHCP     │  │  Tailscale  │  │ WireGuard  │  │  │
│   │  │ → Unbound IP │  │  subnet rtr │  │ Client     │  │  │
│   │  └──────────────┘  │  (Ph. 2 ✅) │  │ → VPS      │  │  │
│   │                     └─────────────┘  └────────────┘  │  │
│   └─────────────────────────┬────────────────────────────┘  │
│                             │ LAN 192.168.5.x (clients)      │
│          ┌──────────────────┼──────────────────┐             │
│          ▼                  ▼                  ▼             │
│     Your Laptop        Your Phone         Wife's Phone       │
│                                                              │
│                             │                                │
│                             ▼                                │
│          HP EliteDesk 800 G4 SFF (on OPT1, 192.168.6.x)     │
│                    192.168.6.10                              │
└──────────────────────────────────────────────────────────────┘
```

---

### Server Internal Architecture (NVMe-Only)

```
┌─────────────────────────────────────────────────────────────────────────┐
│               HP EliteDesk 800 G4 SFF                                   │
│       i5-8500 (6C/6T 3.0GHz) │ 16GB DDR4-2400 │ Intel UHD 630         │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                       PROXMOX VE                                  │  │
│  │                  192.168.6.10 : 8006                              │  │
│  │                                                                   │  │
│  │  ┌─────────────────────────────────────────────────────────────┐ │  │
│  │  │  PHYSICAL STORAGE (NVMe only — no HDD)                     │ │  │
│  │  │                                                             │ │  │
│  │  │  ┌────────────────────────────────────────────────────┐    │ │  │
│  │  │  │ M.2 NVMe SSD (500GB recommended)                   │    │ │  │
│  │  │  │                                                     │    │ │  │
│  │  │  │ Proxmox OS:        32 GB                           │    │ │  │
│  │  │  │ LXC rootfs (all):  ~100 GB                         │    │ │  │
│  │  │  │ Service data:      ~200 GB                         │    │ │  │
│  │  │  │ Proxmox backups:   ~100 GB                         │    │ │  │
│  │  │  │                   ──────────                        │    │ │  │
│  │  │  │ Total:            ~432 GB  ← fits in 500GB NVMe    │    │ │  │
│  │  │  └────────────────────────────────────────────────────┘    │ │  │
│  │  │                                                             │ │  │
│  │  │  NAS VM → none; ZFS runs on the Proxmox host (§14)        │ │  │
│  │  └─────────────────────────────────────────────────────────────┘ │  │
│  │                                                                   │  │
│  │  ┌───────────────────────┐  ┌────────────────────────────────┐   │  │
│  │  │  LXC: Core Services   │  │  LXC: Dev & CI/CD              │   │  │
│  │  │  RAM: 4GB [Docker]    │  │  RAM: 6GB [Docker]             │   │  │
│  │  │  ┌─────────────────┐  │  │  ┌──────────────────────────┐  │   │  │
│  │  │  │ Immich   :2283  │  │  │  │ GitHub (remote) :webhook │  │   │  │
│  │  │  │ Vaultwarden     │  │  │  │ Jenkins         :8080    │  │   │  │
│  │  │  │          :8080  │  │  │  │ SonarQube       :9000    │  │   │  │
│  │  │  │ Stirling-PDF    │  │  │  │  (4GB JVM heap)          │  │   │  │
│  │  │  │          :8081  │  │  │  └──────────────────────────┘  │   │  │
│  │  │  │ Uptime Kuma     │  │  │  Data on: /var/lib/docker/     │   │  │
│  │  │  │          :3001  │  │  │  (stored on NVMe directly)     │   │  │
│  │  │  │ Portainer:9000  │  │  └────────────────────────────────┘   │  │
│  │  │  └─────────────────┘  │                                       │  │
│  │  │  Data on: NVMe only   │  ┌────────────────────────────────┐   │  │
│  │  │  ⚠️ backup offsite    │  │  LXC: Monitoring               │   │  │
│  │  └───────────────────────┘  │  RAM: 2GB [Docker]             │   │  │
│  │                             │  ┌──────────────────────────┐  │   │  │
│  │                             │  │ Prometheus (30d retention)│  │   │  │
│  │                             │  │ node_exporter    :9100   │  │   │  │
│  │                             │  │ cAdvisor         :8080   │  │   │  │
│  │                             │  │ Grafana          :3000   │  │   │  │
│  │                             │  └──────────────────────────┘  │   │  │
│  │                             │  ⚠️ limit Prometheus retention  │   │  │
│  │                             │     to 30 days (disk guard)    │   │  │
│  │                             └────────────────────────────────┘   │  │
│  │                                                                   │  │
│  │  ┌───────────────────────────────┐  ┌───────────────────────┐    │  │
│  │  │  LXC: Network Services        │  │  LXC: Tunnel/Access   │    │  │
│  │  │  RAM: 1GB  [Mixed]            │  │  RAM: 0.5GB           │    │  │
│  │  │  ┌───────────────────────┐    │  │  Tailscale router     │    │  │
│  │  │  │ Traefik               │    │  │  → WireGuard (Ph.12)  │    │  │
│  │  │  │ (cloudflared → CT103) │    │  └───────────────────────┘    │  │
│  │  │  └───────────────────────┘    │                               │  │
│  │  │  DNS: Unbound Blocklist (OPNsense)   │                               │  │
│  │  └───────────────────────────────┘                               │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### Storage Layout on NVMe (500GB)

```
┌─────────────────────────────────────────────────────────┐
│  M.2 NVMe 500GB — Full Allocation                       │
├───────────────────────────────────┬─────────────────────┤
│  Proxmox OS + system              │  32 GB              │
├───────────────────────────────────┼─────────────────────┤
│  LXC: Core Services rootfs        │  20 GB              │
│    └── Immich library             │  100 GB  ⚠️ limited │
│    └── Vaultwarden data           │  2 GB               │
│    └── Stirling-PDF temp          │  5 GB               │
│    └── Syncthing data             │  2 GB               │
│    └── Memos data                 │  1 GB               │
├───────────────────────────────────┼─────────────────────┤
│  LXC: Dev & CI/CD rootfs          │  20 GB              │
│    └── SonarQube data + DB        │  30 GB              │
│    └── Jenkins home               │  30 GB              │
├───────────────────────────────────┼─────────────────────┤
│  LXC: Monitoring rootfs           │  10 GB              │
│    └── Prometheus TSDB (30d max)  │  30 GB              │
├───────────────────────────────────┼─────────────────────┤
│  LXC: Network Services rootfs     │  10 GB              │
│  LXC: Tunnel/Access rootfs        │  5 GB               │
├───────────────────────────────────┼─────────────────────┤
│  Proxmox backup storage           │  80 GB              │
├───────────────────────────────────┼─────────────────────┤
│  Free headroom                    │  ~100 GB            │
├───────────────────────────────────┼─────────────────────┤
│  TOTAL                            │  500 GB ✅          │
└───────────────────────────────────┴─────────────────────┘

⚠️  Immich limited to ~100GB until the ZFS pool exists
    = roughly 2–3 years of casual photos for 2 people
    = NOT enough for a full photo library migration
    → Until the pool exists, use Immich for NEW photos only
    → Migrate the old library once the pool is up (§14.10)
```

---

### Traffic Flow: Today → After Phase 13 (VPS Migration)

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TODAY (Free — Tailscale + Cloudflare)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Private access (Tailscale):
┌────────────┐     ┌──────────────────┐     ┌──────────────┐
│ Your Phone │────►│ Tailscale relay  │────►│ OPNsense      │
│ (anywhere) │     │ (or P2P direct)  │     │ → LAN 5.x    │
└────────────┘     └──────────────────┘     └──────┬───────┘
                                                   │
                           ┌───────────────────────┼──────────┐
                           ▼                       ▼          ▼
                        Immich               Vaultwarden  Proxmox
                        (photos)             (passwords)  :8006

Public URL access (Cloudflare Tunnel — planned, staging only, Phase 9):
┌────────────┐     ┌──────────────────┐     ┌──────────────────────┐
│  Browser   │────►│ Cloudflare Edge  │────►│ CT103 Staging LXC    │
│ (testers)  │     │ dev.domain.com   │     │ cloudflared          │
└────────────┘     └──────────────────┘     │   → staging apps     │
                                            │ (no Traefik in path) │
                                            └──────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 12 (Sovereign VPS — WireGuard + Caddy)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

┌────────────┐     ┌────────────────────────┐
│  Browser / │────►│  Hetzner VPS           │
│  Phone     │     │  yourdomain.com        │
└────────────┘     │  ┌─────────────────┐   │
                   │  │ Caddy (Auto SSL)│   │
                   │  └────────┬────────┘   │
                   │  ┌────────▼────────┐   │
                   │  │ WireGuard Server│   │
                   │  └────────┬────────┘   │
                   └───────────┼────────────┘
                               │ encrypted tunnel
                               ▼
                   ┌───────────────────────┐
                   │ OPNsense               │
                   │ Tailscale router ✅   │
                   └───────────┬───────────┘
                               ▼
                   Traefik → services
```

---

## 5. Your Hardware: HP EliteDesk 800 G4 SFF

*Based on official HP Maintenance and Service Guide (c06472102)*

### Physical Layout

```
┌──────────────────────────────────────────────────────┐
│           HP EliteDesk 800 G4 SFF — Inside           │
│                                                      │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────┐  │
│  │ CPU         │  │ RAM Slots    │  │ M.2 2280   │  │
│  │ i5-8500     │  │ 2x UDIMM     │  │ NVMe SSD   │  │
│  │ 6C/6T       │  │ 16GB (stay)  │  │ ← OS and   │  │
│  │ UHD 630     │  │              │  │   guests   │  │
│  └─────────────┘  └──────────────┘  └────────────┘  │
│                                                      │
│  PCIe slot : LSI SAS2008 HBA (low-profile cards only)│
│  Drive bays: two 3.5" and one 2.5"                   │
│  Data      : 2 x used 4 TB SAS drives on the HBA     │
└──────────────────────────────────────────────────────┘

Data path: HBA → SFF-8087 to 2 x SFF-8482 breakout cable → 2 x 4 TB SAS → ZFS mirror "tank" on the Proxmox host (§14)
Which slot and bays are used, and how the drives are powered: Phase 1 Step 1.5
```

### Confirmed Specs
| Component | Spec | Note |
|---|---|---|
| CPU | Intel Core i5-8500, 6C/6T, 3.0GHz | ✅ |
| iGPU | Intel UHD 630 | QuickSync is available; Immich hardware acceleration is not configured in this guide |
| RAM | 16GB DDR4 UDIMM: 2 × 8GB (Kingston KM0VW4-HYA in DIMM2, Adata AO2P26KC8T1-BXGSHC in DIMM4), both running at 2400 MT/s; DIMM1 and DIMM3 empty; board maximum 64GB, 4 slots (`dmidecode -t memory` on the host, 2026-12-20) | Fitted now |
| RAM (planned) | 32GB (owner decision 2026-12-20); max 64GB, 4 × 16GB — see §3 RAM Situation | Planned |
| Virtualization | VT-x + VT-d | ✅ |
| PSU | 250W | ✅ |

### Enable VT-x in BIOS
```
Power on → F10 → Advanced → Device Options
→ Enable Intel Virtualization Technology (VT-x)
→ Save and exit
(VT-d is not needed for the storage plan: no HBA passthrough — ZFS runs on the host, D-13)
```

---

## 6. Storage Planning

> **Status 2026-10-19:** two used SAS drives and an HBA are installed. The plan is **one ZFS 2-way mirror named `tank`, created on the Proxmox host** — no TrueNAS VM, no HBA passthrough, no encryption. The step-by-step runbook (pre-flight, burn-in, pool creation, NFS/Samba, alerts, scrub, replacement, wipe) is [§14](#14-hdd-migration-plan).
>
> **Why not a TrueNAS VM:** TrueNAS's own hardware guide says virtualizing it "is not safe for regular deployment… when storing production or critical data" and is "intended only for use as a development environment" (as recorded in the audit §6.3). Host-side ZFS needs no VM.

### NVMe-Only Storage Rules

```
  ┌────────────────────────────────────────────────────┐
  │  RULES for NVMe-only phase                        │
  │                                                    │
  │  1. Prometheus retention: max 30 days             │
  │     (prevents TSDB from growing unbounded)        │
  │                                                    │
  │  2. Jenkins: set build artifact retention         │
  │     Keep last 10 builds only                      │
  │                                                    │
  │  3. Immich: new photos only                       │
  │     Don't import your full historical library yet │
  │     Wait for the ZFS pool (§14)                   │
  │                                                    │
  │  4. Docker image cleanup: weekly                  │
  │     docker system prune -af --volumes             │
  │     (removes unused images + volumes)             │
  │                                                    │
  │  5. Uptime Kuma: monitor NVMe disk usage          │
  │     Alert at 70% — act before it's too late       │
  └────────────────────────────────────────────────────┘
```

### Backup Strategy (Non-Negotiable on NVMe)

```
Until the ZFS pool exists there are no ZFS snapshots, and even with the mirror the offsite backup stays mandatory (a mirror does not protect against deletion, ransomware or fire).

Tool:    restic  (NOT rclone — critical difference explained below)
Backend: Backblaze B2 through its S3-compatible API (restic recommends it over its b2: backend), Object Lock enabled

WHY restic, NOT rclone:
  rclone is a sync tool — it mirrors, it does NOT version:
    Local: vault.db corrupts at 11:58 PM
    rclone cron runs at midnight
    B2 bucket: vault.db (corrupted) — good copy OVERWRITTEN ❌

  restic is a backup tool — every run creates a new snapshot:
    Local: vault.db corrupts at 11:58 PM
    restic cron runs at midnight
    B2 bucket: snapshot-001 (healthy, yesterday) ← STILL EXISTS ✅
               snapshot-002 (corrupted, today)
    Restore: restic restore snapshot-001 → vault.db recovered ✅

WHY B2 Object Lock (ransomware + accidental delete protection) — PLANNED, UNTESTED with restic:
  Without Object Lock:
    Attacker steals B2 API key → deletes all snapshots → gone forever ❌
  With Object Lock (WORM — Write Once Read Many), per Backblaze's docs:
    Governance mode: locked objects can be changed or overridden only by an
      application key that has the bypassGovernance capability. Whether a
      "Read and Write" key has it is not confirmed (Phase 6 Step 6.4.3).
    Compliance mode: cannot be removed by any user (retention can only be extended).
  ⚠️ restic does not document Object Lock support (a maintainer wrote in 2023:
     "There's unfortunately no support for Object Locks in restic so far" — recheck
     the current restic). Enabling it locks nothing until a default retention is
     set. How `restic forget --prune` behaves on locked files is UNTESTED here;
     the test is the owner's (decision D-24). Do not rely on it until it has run.
     Details: Phase 6 Step 6.4.2.

┌──────────────────────────────────────────────────────────────────┐
│  What MUST be backed up offsite (B2 + Object Lock)               │
├──────────────────────────────────────────────────────────────────┤
│  Priority 1 — Vaultwarden /data/db.sqlite3                       │
│               → restic backup daily → B2 (Object Lock)          │
│               → If lost: all passwords gone forever             │
│               → restic policy: keep 30 daily, 12 monthly        │
├──────────────────────────────────────────────────────────────────┤
│  Priority 2 — Immich /library                                    │
│               → restic backup weekly → B2 (Object Lock)         │
│               → Photos are irreplaceable                        │
│               → restic dedup: only changed chunks upload        │
├──────────────────────────────────────────────────────────────────┤
│  Priority 3 — Vaultwarden offline backup (USB)                   │
│               → Monthly export: Vaultwarden Admin               │
│                 Panel → Export → encrypted JSON                 │
│               → Copy to USB drive → store securely offline      │
│               → Protects against: B2 outage, corruption,        │
│                 accidental cloud delete, ransomware             │
├──────────────────────────────────────────────────────────────────┤
│  Priority 4 — Proxmox LXC backup (vzdump)                        │
│               → Weekly job to the ZFS pool (tank-backups)       │
│               → Allows fast LXC restore without internet        │
└──────────────────────────────────────────────────────────────────┘

Backblaze B2 paid: ~$1.32/month (~Rp 24,300) at 200GB — see "Why Backblaze B2" below
B2 Object Lock:    enable per-bucket in B2 console; locks files only once a retention (Governance or Compliance) is set

restic quickstart (load the key and region first — Phase 6 Step 6.4.5):
  restic -r s3:https://s3.<region>.backblazeb2.com/your-bucket init                       ← create repo (one-time)
  restic -r s3:https://s3.<region>.backblazeb2.com/your-bucket backup /opt/vaultwarden/vw-data  ← backup (in practice back up a sqlite3 .backup copy, not the live file — Phase 6 Step 6.4.7)
  restic -r s3:https://s3.<region>.backblazeb2.com/your-bucket snapshots                  ← verify snapshots exist
  restic -r s3:https://s3.<region>.backblazeb2.com/your-bucket check                      ← integrity check
  restic -r s3:https://s3.<region>.backblazeb2.com/your-bucket restore latest --target /tmp/restore  ← test restore

Cron (crontab -e):
  0 2 * * *  restic -r s3:https://s3.<region>.backblazeb2.com/your-bucket backup /opt/vaultwarden/vw-data  ← daily 2AM
  0 3 * * 0  restic -r s3:https://s3.<region>.backblazeb2.com/your-bucket backup /opt/immich/library    ← weekly Sunday
  0 4 * * 0  restic -r s3:https://s3.<region>.backblazeb2.com/your-bucket forget --keep-daily 30 --keep-monthly 12 --prune
```

### Why Backblaze B2 (Offsite Provider Comparison)

An offsite backup is written every day and read almost never, so the price per stored GB matters most. Free downloads, the main selling point of Cloudflare R2, save almost nothing here.

Cost per month, before VAT. Prices checked 2026-12-21/22; converted at $1 = Rp 18,406 and €1 = Rp 19,700 ([open.er-api.com](https://open.er-api.com/v6/latest/USD), 2026-12-22).

| Provider | 200 GB | 1 TB | Limits |
|---|---|---|---|
| **[Backblaze B2](https://www.backblaze.com/cloud-storage/pricing)** (chosen) | $1.32 (~Rp 24,300) | $6.88 (~Rp 126,600) | $6.95/TB, first 10 GB free. Downloads are free up to 3× the stored amount, then $0.01/GB |
| [Cloudflare R2](https://developers.cloudflare.com/r2/pricing) Standard | $2.85 (~Rp 52,500) | $14.85 (~Rp 273,300) | $0.015/GB, first 10 GB free. Downloads are always free |
| Cloudflare R2 Infrequent Access | $2.00 (~Rp 36,800) | $10.00 (~Rp 184,100) | Plus $0.01/GB to read, which `restic check --read-data` and `prune` do; 30-day minimum storage |
| [Hetzner Storage Box BX11](https://www.hetzner.com/storage/storage-box/bx11/) | €3.20 (~Rp 63,000) | €3.20 (~Rp 63,000) | Flat price for 1 TB; may have a setup fee. Germany or Finland only |
| [IDrive e2](https://www.idrive.com/e2/pricing) | $4–6 (~Rp 73,600–110,400) | $4–6 (~Rp 73,600–110,400) | Bills at least 1 TB; IDrive's own pages disagree on the price of that minimum |
| [Wasabi](https://wasabi.com/pricing) | $7.99 (~Rp 147,100) | $7.99 (~Rp 147,100) | Bills [at least 1 TB](https://docs.wasabi.com/docs/how-does-wasabis-monthly-minimum-storage-charge-work), and deleted data for [at least 90 days](https://docs.wasabi.com/docs/how-does-wasabis-minimum-storage-duration-policy-work) |

- **B2 instead of R2:** B2 costs about half as much per GB, and its free download allowance already covers a full restore.
- **Delete protection does not decide it:** B2 has S3 Object Lock and R2 has its own [bucket locks](https://developers.cloudflare.com/r2/buckets/bucket-locks/). restic has to delete its own lock files and pruned data, so either one can get in its way. This is untested here (decision D-24).
- **Compare again at about 500 GB** (~Rp 63,000/month). Above that, the Hetzner Storage Box is cheaper than B2. Phase 7's device backups may push the total past it.
- **Hetzner's weak points:** the data sits [on a single host server](https://docs.hetzner.com/storage/storage-box/general/), and BX11 keeps at most 10 snapshots, with the oldest automatic one deleted first. Hetzner's docs do not say whether a stolen backup login can delete snapshots. It fits better as a second copy than as a replacement for B2.
- **FUTO** names no offsite provider, so there is no conflict.

---

## 7. OS & Software Stack

### Why Proxmox

| | Ubuntu Server | TrueNAS Scale | Proxmox VE |
|---|---|---|---|
| Virtualization | ✅ KVM + libvirt — a full hypervisor, driven from the command line or virt-manager (what FUTO uses) | ⚠️ Basic | ✅ Full hypervisor with a web UI |
| NAS capability | ⚠️ Samba/NFS configured by hand | ✅ Excellent | ✅ ZFS + Samba/NFS on the host |
| Dev/CI isolation | ✅ KVM VMs and Docker | ❌ Poor | ✅ Separate LXC per role |
| Snapshot/rollback | ⚠️ qcow2/libvirt snapshots, scripts you maintain | ✅ | ✅ Built in |
| Backup jobs | ⚠️ Scripts you own (FUTO ships one) | ✅ | ✅ `vzdump` jobs with a scheduler and retention |
| Expandable later | ⚠️ | ⚠️ | ✅ ZFS pool on the host (§14) |

> **Why Proxmox here (opinion):** one web UI for guests, snapshots and scheduled backup jobs suits an admin with little time. Ubuntu + KVM is a fully capable alternative — it is what FUTO uses — so the choice is about management tooling, not capability. Owner decision D-14 (stay on Proxmox); recorded in the README's Deviations table.

### Full Software Stack

| Layer | Software | Status |
|---|---|---|
| Hypervisor | Proxmox VE | ✅ Install now |
| Storage | ZFS on the Proxmox host (no storage VM) | ⏳ After pre-flight and burn-in (§14) |
| Container UI | Portainer | ✅ Install now |
| Photos | Immich | ✅ Install now (new photos only) |
| Password manager | Vaultwarden | ✅ Install now + backup immediately |
| PDF editor | Stirling-PDF | ✅ Install now |
| Uptime monitor | Uptime Kuma | ✅ Install now |
| Git hosting | GitHub (remote) | ✅ Use existing account |
| CI/CD (legacy) | Jenkins | ✅ Install now — learn enterprise Groovy DSL patterns |
| CI/CD (modern) | GitHub Actions self-hosted runner | ✅ Install now — zero RAM idle, portfolio-ready |
| Code quality | SonarQube | ✅ Install now |
| IaC | Terraform CLI | ✅ Install now |
| Config mgmt | Ansible CLI | ✅ Install now |
| Metrics | Prometheus + exporters | ✅ Install now (30d retention) |
| Dashboards | Grafana | ✅ Install now |
| DNS + ad blocking | Unbound Blocklist (OPNsense) | ✅ Already active — the network's only DNS server |
| Reverse proxy | Traefik | ✅ Install now |
| Remote (Phase 2) | Tailscale | ✅ Install now |
| Public URLs | Cloudflare Tunnel (inside CT103) | ⏳ Phase 9 — staging apps only |
| Remote (Phase 13) | WireGuard on VPS | ⏳ Month 3–6 |
| SMB/NFS shares | Samba + NFS on the Proxmox host | ⏳ After the pool exists (§14.5) |
| File sync | Syncthing | ✅ Install now — phone/device → server sync, replaces Google Drive |
| Quick notes | Memos | ✅ Install now — Google Keep replacement (~50MB RAM) |
| Knowledge mgmt | Obsidian (client) + Syncthing, plus Obsidian in the browser | ✅ Vault synced via Syncthing; a browser copy on CT101 (Phase 6 Step 6.10, LAN/Tailscale only, RAM not measured) |
| Home automation | Home Assistant (HaOS VM) | ⏳ After the IoT VLAN setup (16GB is enough alone; plan 32GB if it runs with heavier services) |
| Media server | Jellyfin (own LXC, iGPU transcoding) | ⏳ After the 32GB upgrade and the ZFS pool — videos on `tank/media` |
| Office suite | OnlyOffice | ⏳ Run on-demand, not 24/7 — plan 32GB if it runs alongside the HAOS VM and heavier services |
| File sharing (LAN) | Samba | ⏳ After the pool exists — serve files from the ZFS pool (§14.5) |
| IoT network isolation | OPNsense VLAN + managed switch | ⏳ Before Home Assistant — mandatory security step |
| System alerts | Grafana → Telegram bot + Email | ✅ Set up in Phase 10 monitoring |

---

## 8. App Stack — Full Decision Guide

### Final Decisions

| App | Decision | Reasoning |
|---|---|---|
| **Docker** | ✅ Keep | Core runtime |
| **SonarQube** | ✅ Keep | Needs 4GB RAM — run on-demand if memory pressure |
| **Ansible** | ✅ Keep | CLI tool — no RAM cost when idle |
| **Terraform** | ✅ Keep | CLI tool — no RAM cost when idle |
| **Tracetest** | ❌ Skip | Needs full OpenTelemetry stack. Revisit later |
| **Stirling-PDF** | ✅ Keep | Lightweight, Docker-native |
| **Tailscale** | ✅ Phase 2 | Replace with WireGuard in Phase 13 |
| **Vaultwarden** | ✅ Keep | 50MB RAM. **Backup daily — non-negotiable** |
| **Cloudflare Tunnel** | ⏳ Phase 9 | Public URLs for staging builds only; `cloudflared` runs in the Staging LXC (CT103), not through Traefik |
| **Traefik** | ✅ Replace NPM | Docker-native auto-discovery, CNCF-listed, GitOps-compatible |
| **AdGuard Home** | ❌ Skip | A "backup" DNS can't help: when OPNsense is down, LAN devices can't reach the server subnet, and devices pointed at it lose the internal names (Phase 5 Step 5.6.1) |
| **Unbound Blocklist** | ✅ Already active | The only DNS blocking, on OPNsense |
| **Grafana + Prometheus** | ✅ Keep | 30-day retention on NVMe |
| **Uptime Kuma** | ✅ Keep | Monitor disk usage alert at 70% |
| **Teleport** | ❌ Replace | Tailscale SSH handles this at zero cost |
| **Gitea** | ❌ Skip | Using GitHub instead — saves 20GB disk + RAM |
| **Jenkins** | ✅ Add | Legacy CI/CD — learn Groovy DSL + enterprise patterns |
| **GitHub Actions runner** | ✅ Add | Modern CI/CD — YAML-native, GitHub-integrated, zero RAM when idle |
| **Syncthing** | ✅ Add | ~50MB RAM idle. P2P encrypted file sync (phone → server). Replaces Google Drive/iCloud for files. BSD-licensed, no central server |
| **Memos** | ✅ Add | ~50MB RAM. Google Keep replacement. Docker-native, clean UI, active development. No heavy stack |
| **Obsidian** | ✅ Client + browser copy | PKM/markdown notes on your devices, vault synced via Syncthing. The LinuxServer `obsidian` image streams the desktop app to a browser on the same vault (owner decision 2026-12-21: chosen over Docmost, AFFiNE, SiYuan, Trilium, SilverBullet and Flatnotes because it is the real app on plain Markdown files). Never public: its web desktop gives root inside the container |
| **Home Assistant** | ⏳ After the IoT VLAN | HaOS VM (2–4GB; plan 32GB RAM if it runs with heavier services). Home automation standard. IoT VLAN + managed switch required first |
| **OnlyOffice** | ⏳ On-demand | Run on-demand (plan 32GB RAM if it runs alongside the HAOS VM). 2–4GB RAM. Google Docs/Sheets replacement. Not urgent |
| **Samba** | ⏳ After the pool exists | SMB file sharing from the ZFS pool, served from the Proxmox host (§14.5) |
| **Nextcloud (full)** | ❌ Skip | Too heavy (~1.5GB RAM) for notes-only use. Use Memos + Obsidian instead |
| **Bitwarden (official)** | ❌ Skip | Vaultwarden IS the Bitwarden server — all official Bitwarden clients connect to it natively |

---

### Traefik Setup & NPM → Traefik Migration

**Why Traefik over Nginx Proxy Manager:**

```
NPM (GUI-first):
  Deploy new container
  → open NPM UI
  → click "Add Proxy Host"
  → type hostname, upstream IP, toggle SSL
  → done
  Config lives in a SQLite DB — not in files, not in Git.
  Every new service = manual click. Zero GitOps compatibility.

Traefik (code-first):
  Deploy new container with labels in docker-compose.yml:
    labels:
      - "traefik.http.routers.myapp.rule=Host(`myapp.yourdomain.com`)"
      - "traefik.http.services.myapp.loadbalancer.server.port=8080"
  → Traefik auto-discovers container, auto-provisions route
  Config lives in docker-compose.yml alongside the service.
  Git commit = config change. Reviewable, rollback-able. ✅
```

**Traefik docker-compose.yml (Network Services LXC):**
```yaml
# /opt/traefik/docker-compose.yml
services:
  traefik:
    image: traefik:v3.8.3   # pinned; checked 2026-12-21
    container_name: traefik
    restart: unless-stopped
    command:
      - "--api.dashboard=true"
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
      # Let's Encrypt via Cloudflare DNS challenge (certificates for *.yourdomain.com)
      - "--certificatesresolvers.cloudflare.acme.dnschallenge=true"
      - "--certificatesresolvers.cloudflare.acme.dnschallenge.provider=cloudflare"
      - "--certificatesresolvers.cloudflare.acme.email=you@example.com"
      - "--certificatesresolvers.cloudflare.acme.storage=/letsencrypt/acme.json"
    ports:
      - "80:80"
      - "443:443"
      - "8080:8080"        # Traefik dashboard (restrict to LAN only)
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./letsencrypt:/letsencrypt
    environment:
      - CF_API_TOKEN=${CLOUDFLARE_API_TOKEN}   # stored in .env file
    networks:
      - proxy

networks:
  proxy:
    external: true
```

**Adding a service to Traefik (example: Vaultwarden):**
```yaml
# in Vaultwarden's docker-compose.yml — add labels block:
services:
  vaultwarden:
    image: vaultwarden/server:1.38.0   # pinned; checked 2026-12-21
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.vault.rule=Host(`vault.yourdomain.com`)"
      - "traefik.http.routers.vault.entrypoints=websecure"
      - "traefik.http.routers.vault.tls.certresolver=cloudflare"
      - "traefik.http.services.vault.loadbalancer.server.port=80"
    networks:
      - proxy   # must be on the same network as Traefik

networks:
  proxy:
    external: true
```
Apply the same label pattern to: Immich, Stirling-PDF, Uptime Kuma, Portainer, Grafana, Jenkins, SonarQube.

> **In this build Traefik runs in CT100 and the apps in CT101 — two Docker daemons.** Traefik's Docker provider only sees containers on its own daemon, so the routes are defined in a file on CT100 (Phase 5 Step 5.8), and the label pattern above applies only to services that run next to Traefik.

**Migration steps from NPM to Traefik:**
```
[ ] Step 1 — Deploy Traefik alongside NPM (both running, no downtime)
    cd /opt/traefik && docker compose up -d
    Access Traefik dashboard: http://[Network LXC IP]:8080

[ ] Step 2 — Migrate services one at a time
    For each service:
      a. Add Traefik labels to its docker-compose.yml
      b. Connect it to the "proxy" Docker network
      c. docker compose up -d --force-recreate [service]
      d. Test: curl -H "Host: service.yourdomain.com" http://[Traefik IP]
      e. Once confirmed working, remove the NPM proxy host for it

[ ] Step 3 — (No longer applies, 2026-12-20) cloudflared does not point at Traefik:
    it runs inside the Staging LXC (CT103) and points only at the staging apps.

[ ] Step 4 — Stop and remove NPM
    docker compose down   (in NPM directory)
    NPM is fully replaced. ✅

⚠️  Do NOT remove NPM until all services are confirmed working in Traefik.
    Run both in parallel during migration (NPM on port 81 admin, Traefik on 80/443).
```

### DNS Setup — Unbound + Blocklist on OPNsense, No Second Resolver
```
OPNsense Unbound is the network's ONLY DNS server. DHCP hands it out on every subnet.

DNS chain:
OPNsense Unbound  → resolves all client queries
Unbound Blocklist → intercepts and blocks ads + malicious domains (Phase 2 Step 2.6.4, refreshed daily by cron)
Unbound Overrides → answers the internal *.yourdomain.com names (Phase 5 Step 5.6)
                 → forwards clean queries upstream via DNS over TLS to 1.1.1.1 / 9.9.9.9 (Phase 2 Step 2.6.6 — encrypted, not plain port 53)

Why no backup resolver (AdGuard Home / Pi-hole in a container):
  - OPNsense is also the router between the LAN (192.168.5.x) and the server subnet (192.168.6.x).
    If it's down, LAN devices can't reach a resolver on the server subnet anyway.
  - A device pointed at a second resolver loses the internal names and uses different blocklists.
  - FUTO's guide also runs a single blocker on the router.
  Removed from this guide on 2026-12-20.

Local overrides → add in OPNsense (Phase 5 Step 5.6.2), using your real domain, not a .lan name:
  Services → Unbound DNS → Overrides
  homelab.yourdomain.com    → 192.168.6.10    (Proxmox)
  vault / immich / pdf / status / portainer / syncthing / memos / traefik .yourdomain.com
                            → 192.168.6.100   (Traefik — the "front door" for every service)
```

---

### Notes Stack — Memos + Obsidian + Syncthing

**Why NOT Nextcloud for notes?**
```
Nextcloud full stack (just for notes):
  MariaDB      ~400MB RAM
  Redis        ~100MB RAM
  PHP-FPM      ~300MB RAM
  nginx        ~50MB RAM
  Nextcloud    ~400MB RAM
  ──────────────────────
  Total:       ~1.2–1.5GB RAM   (just for sticky notes)

Memos (same result):  ~50MB RAM
Obsidian (client):    0 MB server RAM
Obsidian (browser):   not published, not measured (optional, can be stopped)
Syncthing (vault):    ~50MB RAM (already running for photos)
─────────────────────────────────────
Total:                ~50–100MB RAM, plus the browser copy if it runs
```

**Three-layer notes architecture:**

```
┌─────────────────────────────────────────────────────────────────┐
│  Layer 1 — Quick capture (Google Keep replacement)              │
│  Memos :5230 → memos.yourdomain.com (via Traefik)              │
│  Use case: quick thoughts, links, shopping lists, reminders     │
│  Mobile: Memos PWA or official app (F-Droid)                   │
├─────────────────────────────────────────────────────────────────┤
│  Layer 2 — Long-form knowledge (Notion/Obsidian replacement)    │
│  Obsidian (client app on phone, laptop, desktop)               │
│  Vault: ~/Documents/ObsidianVault/ (synced via Syncthing)      │
│  Browser: obsidian.yourdomain.com (CT101, LAN/Tailscale only)  │
│  = the desktop app streamed to a browser, same vault           │
│  Plugin ecosystem: Dataview, Excalidraw, Calendar, etc.        │
├─────────────────────────────────────────────────────────────────┤
│  Layer 3 — File sync backbone (Google Drive replacement)        │
│  Syncthing :8384 (admin UI, LAN only)                          │
│  Syncs: ObsidianVault/ + Documents/ (photos use the Immich app)│
│  E2E encrypted, no central server, works offline               │
└─────────────────────────────────────────────────────────────────┘
```

**Syncthing setup quick-start:**
```bash
# docker-compose.yml for Core Services LXC
syncthing:
  image: lscr.io/linuxserver/syncthing:v2.2.0-ls241   # pinned; checked 2026-12-21
  container_name: syncthing
  environment:
    - PUID=1000
    - PGID=1000
  volumes:
    - ./syncthing/config:/config
    - /data/syncthing:/data   # mount your sync folder
  ports:
    - 8384:8384   # web UI (restrict to LAN)
    - 22000:22000 # sync protocol
    - 21027:21027/udp # discovery
  restart: unless-stopped
```
Install Syncthing on Android via F-Droid → pair via device ID → sync begins automatically.

---

## 9. CI/CD Pipeline Architecture

### Jenkins vs GitHub Actions — Why You Need Both

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Run BOTH — each serves a different purpose                             │
├──────────────────────────────────────┬──────────────────────────────────┤
│  Jenkins (Path A)                    │  GitHub Actions runner (Path B)  │
│  ─── Legacy CI/CD learning ───       │  ─── Modern industry standard ── │
├──────────────────────────────────────┼──────────────────────────────────┤
│  Groovy DSL (Jenkinsfile)            │  YAML (.github/workflows/*.yml)  │
│  ~4GB RAM running 24/7               │  ~50MB idle, only runs on push   │
│  Plugin ecosystem (650+ plugins)     │  Native GitHub integration       │
│  Used by: banks, telecoms, legacy    │  Used by: Shopify, Vercel, most  │
│  enterprise running Jenkins pre-2018 │  modern companies since 2020     │
│  Stack Overflow 2024: declining      │  Stack Overflow 2024: #1 CI/CD   │
│  Learn to understand legacy systems  │  Use for real projects/portfolio │
│  you'll encounter at enterprise jobs │  Skills transfer to any job      │
└──────────────────────────────────────┴──────────────────────────────────┘

RAM impact on your 16GB setup:
  Jenkins always on:      4GB consumed even with zero builds running
  GHA runner idle:        ~50MB — activates only when GitHub dispatches a job
  → Run SonarQube + Jenkins on-demand when RAM pressure hits
  → GHA runner can stay on 24/7 at negligible cost
```

---

### Path A: Jenkins Pipeline Flow

```
  Developer pushes code
         │
         ▼
  ┌──────────────┐
  │ GitHub       │
  │ (remote)     │
  └──────┬───────┘
         │ webhook (push / pull request)
         ▼
  ┌──────────────────────────────────────────────────┐
  │  Jenkins                                         │
  │                                                  │
  │  Stage 1: Checkout                               │
  │  Stage 2: Build                                  │
  │  Stage 3: Test                                   │
  │  Stage 4: SonarQube Scan ──────────────────────┐ │
  │                                                │ │
  │                          ┌─────────────────────┘ │
  │                          ▼                       │
  │                    SonarQube                     │
  │                    Quality Gate                  │
  │                    ┌──────┴──────┐               │
  │                   PASS          FAIL             │
  │                    │             │               │
  │                    ▼             ▼               │
  │  Stage 5: Deploy  ✅      Notify + abort ✋      │
  └──────────┬───────────────────────────────────────┘
             │
      ┌──────┴──────────┐
      ▼                 ▼
  Terraform         Ansible
  apply             deploy.yml
  (provision        (configure
   EC2/GCE)         + deploy app)
      └──────┬──────────┘
             ▼
     staging.yourdomain.com ✅
```

### Jenkinsfile Sample
```groovy
pipeline {
  agent any
  stages {
    stage('Build') {
      steps { sh 'mvn clean package -DskipTests' }
    }
    stage('Test') {
      steps { sh 'mvn test' }
    }
    stage('SonarQube Analysis') {
      steps {
        withSonarQubeEnv('SonarQube') {
          sh 'mvn sonar:sonar'
        }
      }
    }
    stage('Quality Gate') {
      steps {
        timeout(time: 1, unit: 'HOURS') {
          waitForQualityGate abortPipeline: true
        }
      }
    }
    stage('Deploy to Staging') {
      when { branch 'main' }
      steps {
        sh 'ansible-playbook -i inventory/staging deploy.yml'
      }
    }
  }
}
```

---

### Path B: GitHub Actions Self-Hosted Runner Flow

```
  Developer pushes code
         │
         ▼
  ┌──────────────┐
  │ GitHub       │
  │ (remote)     │
  └──────┬───────┘
         │ triggers .github/workflows/ci.yml
         ▼
  ┌──────────────────────────────────────────────────────────┐
  │  GitHub Actions (cloud-side orchestration)               │
  │  reads workflow YAML → routes job to self-hosted label   │
  └──────────────────────────┬───────────────────────────────┘
                             │ job dispatched to your server
                             ▼
  ┌──────────────────────────────────────────────────────────┐
  │  GHA Self-Hosted Runner (Dev & CI/CD LXC)                │
  │  (~50MB idle — only active when job dispatched)          │
  │                                                          │
  │  Step 1: Checkout                                        │
  │  Step 2: Build                                           │
  │  Step 3: Test                                            │
  │  Step 4: SonarQube Scan                                  │
  │          SONAR_TOKEN → stored as GitHub repo secret ✅   │
  │          Quality Gate: PASS → continue / FAIL → abort   │
  │  Step 5: Deploy (only on push to main)                   │
  └──────────────────────────┬───────────────────────────────┘
                             │
                    ┌────────┴────────┐
                    ▼                 ▼
                Terraform         Ansible
                apply             deploy.yml
                    └────────┬────────┘
                             ▼
                   staging.yourdomain.com ✅
```

### GitHub Actions Workflow Sample
```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build-test-scan:
    runs-on: self-hosted        # routes to your homelab runner
    steps:
      - uses: actions/checkout@v4

      - name: Build
        run: mvn clean package -DskipTests

      - name: Test
        run: mvn test

      - name: SonarQube Scan
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: http://192.168.6.x:9000   # internal LXC IP
        run: mvn sonar:sonar -Dsonar.login=$SONAR_TOKEN

  deploy:
    needs: build-test-scan
    if: github.ref == 'refs/heads/main'
    runs-on: self-hosted
    steps:
      - name: Deploy to Staging
        run: ansible-playbook -i inventory/staging deploy.yml
```

---

## 10. Cloud Staging: AWS/GCP with Terraform & Ansible

### IaC Flow

```
  Jenkins pipeline
       │
       ├── terraform apply
       │     └── provisions: EC2/GCE, VPC, SG, DNS record
       │
       └── ansible-playbook deploy.yml
             └── configures: runtime, Docker image, env vars, start app
```

### Terraform Scope
```
  ├── Hetzner VPS    → server, firewall, DNS records (yourdomain.com → VPS IP)
  ├── AWS Staging    → EC2 t3.micro, VPC, SG, Route53
  └── GCP Staging    → GCE e2-micro, VPC firewall, Cloud DNS

  State: Terraform Cloud (free tier)
  ⚠️  Never store state locally — contains secrets
```

### Ansible Scope
```
  ├── Homelab LXCs   → post-creation config, Docker install
  ├── Hetzner VPS    → WireGuard, Caddy, SSH hardening
  └── Staging servers → runtime, Docker image, env vars

  Secrets: ansible-vault (vault password stored in Vaultwarden)
```

---

## 11. Monitoring Stack & Notifications

### What Gets Monitored

```
  ┌──────────────────────────────────────────────────────────────┐
  │  Prometheus scrape targets                                   │
  │                                                              │
  │  node_exporter  ──► host CPU/RAM/disk/network               │
  │  cAdvisor       ──► per-container metrics                   │
  │  OPNsense Telegraf──► network throughput, DNS queries        │
  │                      │                                       │
  │                       └──► all → Prometheus TSDB            │
  │                                   (30 day max on NVMe)      │
  │                                        │                    │
  │                                        ▼                    │
  │                                    Grafana                  │
  │                                    Dashboards:              │
  │                                    ├── Proxmox overview     │
  │                                    ├── Docker containers    │
  │                                    ├── OPNsense network      │
  │                                    ├── NVMe disk usage ⚠️   │
  │                                    └── Jenkins CI metrics   │
  └──────────────────────────────────────────────────────────────┘
```

### Critical Alert: Disk Usage

```
⚠️  On NVMe-only setup, disk is your scarcest resource.

Grafana alert rules (mandatory):
  🔴 CRITICAL: NVMe usage > 85% → immediate action
  🟡 WARNING:  NVMe usage > 70% → plan cleanup
  🔴 CRITICAL: Vaultwarden unreachable > 5 min
  🟡 WARNING:  Any service down > 5 min
```

### Notification Channels — Telegram + Email

**Use BOTH:** different failure modes require different channels.

```
┌─────────────────────────────────────────────────────────┐
│  Telegram Bot — primary, instant, interactive           │
│  ✅ Works in Indonesia (no Google account needed)       │
│  ✅ < 5 min to set up                                   │
│  ✅ Rich alerts: emoji, markdown, service buttons       │
│  ✅ Works even if home server is unreachable            │
│     (sent via Telegram's API from Grafana)              │
├─────────────────────────────────────────────────────────┤
│  Email — backup, delivery guaranteed                    │
│  ✅ Permanent audit log (Gmail search for old alerts)   │
│  ✅ Works when Telegram is blocked or down              │
│  ✅ Required for critical security alerts               │
│  Use: SMTP relay (Gmail + App Password or Mailgun free) │
└─────────────────────────────────────────────────────────┘

Rule: WARNING → Telegram only
      CRITICAL → Telegram + Email
```

**Telegram bot setup (5 minutes):**
```
1. Open Telegram → search @BotFather → /newbot
2. Name it (e.g. HomelabBot) → get TOKEN
3. Start a chat with your bot → get your CHAT_ID:
   curl https://api.telegram.org/bot<TOKEN>/getUpdates
4. In Grafana → Alerting → Contact points → Add Telegram
   Bot token: <TOKEN>
   Chat ID:   <CHAT_ID>
5. Test → you'll get "Test alert" message instantly
```

**Email (Gmail App Password) setup:**
```
Gmail → Settings → Security → 2FA on → App Passwords → Generate
In Grafana → Alerting → Contact points → Add Email
  SMTP host:     smtp.gmail.com:587
  From address:  your@gmail.com
  SMTP user:     your@gmail.com
  SMTP password: [16-char app password]
```

---

## 12. IoT VLAN & Home Automation

### Why IoT VLAN is Mandatory Before Home Assistant

```
⚠️  Smart devices (lights, plugs, cameras) have poor security:
    - hardcoded credentials
    - unpatched firmware
    - phone-home to vendor servers
    - some have known backdoors

  Putting them on your main LAN = they can reach your server at
  192.168.6.10, your NAS, your OPNsense admin UI.

  IoT VLAN solution:
    IoT devices get their own subnet (192.168.50.x)
    Firewall rules BLOCK them from reaching any private address (an RFC1918 alias)
    Home Assistant (on the trusted side) CAN reach IoT devices
    IoT devices CANNOT reach HA or any server, except the few ports you open on purpose
```

### Where Does the VLAN Config Actually Live? (OPNsense vs. Switch vs. AP)

VLAN isolation isn't one setting in one place — it's three separate layers, each on different hardware:

| Layer | Device | What it does |
|---|---|---|
| VLAN definition, DHCP scope, firewall isolation rules | **OPNsense** | Creates the VLAN 10 interface, assigns `192.168.50.0/24`, runs Kea DHCP for it, and enforces the ALLOW/BLOCK rules below. **This is the actual security boundary** — it's non-negotiable and doesn't depend on switch/AP brand. |
| VLAN trunk to physical ports | **Managed switch** (TP-Link TL-SG108E) | Carries VLAN 1 (untagged) and VLAN 10 (tagged) together on the uplink back to OPNsense's LAN port, and hands VLAN 10 out to whichever port the IoT AP or a wired IoT device plugs into. |
| SSID → VLAN tagging for WiFi clients | **A VLAN-capable AP** (TP-Link Omada EAP225/EAP610) | Broadcasts a separate `HomeIoT` SSID and tags every client that joins it with VLAN 10, so OPNsense's firewall rules actually apply to it. |

### Can Your Deco E4 Mesh Do This Instead of Buying a New AP?

**No.** I checked rather than assume, since it would save you a purchase if the Deco mesh could do it.

- Deco access points, when run in **AP mode behind another router** (which is what your Deco E4 would be, with OPNsense as the actual router), do not support 802.1Q VLAN tagging per-SSID. TP-Link's own community forum has repeated, consistent reports of this across the Deco line — e.g. the [Deco XE75 Pro thread](https://www.bestbuy.com/site/questions/tp-link-deco-xe75-pro-axe5400-tri-band-wi-fi-6e-whole-home-mesh-system-3-pack-white/6508223/question/4bd23655-278c-39ef-a111-cfd765e90a0d) and the [Deco M9 VLAN thread](https://community.tp-link.com/en/home/forum/topic/154489) both confirm SSIDs on Deco APs stay untagged.
- Some newer Deco models expose an **"IoT Network"** toggle, but per [TP-Link's own community post describing it](https://community.tp-link.com/en/home/stories/detail/501928), that feature is **not a real VLAN** — it's an isolated-but-untagged network. Because OPNsense's firewall rules match on VLAN tag, a device on Deco's "IoT Network" wouldn't actually be blocked from reaching the private ranges (`192.168.5.x`, `192.168.6.x`) at the router — it's guest-network-style client isolation at the Deco layer only, not the router-enforced segmentation this section builds.
- I don't have Deco E4-specific confirmation it even has the IoT Network toggle — it's an older/budget AC1200 model, and the feature requires up-to-date firmware on newer models. Worth checking your Deco app under **More → IoT Network** (if present) yourself, but even if it's there, the point above still applies: it isn't a substitute for a VLAN-tagged SSID.

**What this means for your setup:** keep the Deco E4 mesh exactly as-is, serving your main "trusted" WiFi (VLAN 1) — nothing changes for it, and it does **not** need to be reconfigured or replaced. Add one small, separate, VLAN-capable AP (Omada EAP225/EAP610) whose only job is broadcasting the `HomeIoT` SSID on VLAN 10, plugged into the managed switch's VLAN-10 port. The Deco mesh and the new AP coexist — they don't replace each other.

### Hardware Required

| Item | Product | Est. Price (Rp) | Notes |
|---|---|---|---|
| Managed switch | TP-Link TL-SG108E | 350,000–450,000 | 8-port gigabit, 802.1Q VLAN |
| VLAN-capable AP | TP-Link EAP225 | 400,000–600,000 (used) | Multiple SSIDs + VLAN tagging — this is *in addition to* the Deco mesh, not a replacement for it |

> Your current unmanaged switch, the Huawei HG8145V5's own WiFi, and your Deco E4 mesh all cannot do VLAN tagging (see above for Deco specifically).
> The Huawei ONT must stay for GPON/IndiHome, but its WiFi can be disabled once you have a proper AP. The Deco E4 mesh keeps running unchanged as your trusted-network WiFi.

### VLAN Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│  OPNsense (LAN 192.168.5.1, OPT1 192.168.6.1)                   │
│  ├─ LAN    (trusted)   192.168.5.x/24   — your devices, mesh   │
│  ├─ OPT1   (servers)   192.168.6.x/24   — Proxmox, HA, LXCs   │
│  └─ VLAN 10 (IoT)      192.168.50.x/24  — smart plugs, cameras│
├─────────────────────────────────────────────────────────────────┤
│  OPNsense firewall rules on the IoT interface (192.168.50.x):  │
│  (top to bottom; the first matching rule wins)                 │
│  PASS    IoT → OPNsense, DNS (53) and NTP (123)                │
│  PASS    IoT → Home Assistant, only the ports you need         │
│  BLOCK   IoT → RFC1918 alias (every private range)             │
│  PASS    IoT → any            (internet: firmware, cloud APIs) │
│  Home Assistant → IoT needs no rule here: traffic it starts    │
│  is allowed back in (the firewall tracks connection state)     │
└─────────────────────────────────────────────────────────────────┘

WiFi SSIDs:
  Deco E4 mesh (existing, unchanged)      → VLAN 1  (trusted) — your phone, laptop
  New Omada EAP225/EAP610 (dedicated AP)  → VLAN 10 (IoT)     — smart devices only
```

> **This is the "middle option", not FUTO-style default deny (owner decision, 2026-10-19).** IoT devices may reach the internet and the few things they need, and nothing private. Because the last rule allows the whole internet, **a compromised device can still send data out** — default deny would list only the destinations each device needs. If you want that, tightening to per-device internet rules is the next step. The deviation is recorded in the README.
>
> **How to build it in OPNsense:**
> 1. **Firewall → Aliases**, new alias of type *Network(s)* named `RFC1918` with the entries `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` (Network aliases take CIDR entries and can be used as a rule destination — [OPNsense aliases](https://docs.opnsense.org/manual/aliases.html); a built-in RFC1918 alias is **not confirmed**, so create your own).
> 2. **Firewall → Rules → IoT**, add the four rules above in that order. OPNsense rules are first-match when "quick" is on, which is the default for interface rules ([OPNsense firewall docs](https://docs.opnsense.org/manual/firewall.html)), so the BLOCK must sit above the internet PASS.
> 3. **IoT → IoT** devices on the same VLAN talk to each other without passing the router, so no firewall rule can block it. If you want that isolation, look for a client-isolation option on the AP (the setting's name on the Omada APs is **not confirmed**).

### Home Assistant Setup (after the IoT VLAN is done)

```
Verification before installing HA:
  [ ] RAM headroom checked (16GB is enough alone; plan 32GB if the VM runs with heavier services)
  [ ] Managed switch in place, VLAN tagging working
  [ ] IoT SSID exists and IoT devices cannot ping 192.168.6.10
  [ ] OPNsense VLAN 10 firewall rules verified

Install Home Assistant OS (HaOS) as Proxmox VM:
  CPU:  2 cores
  RAM:  4096 MB
  Disk: Import HaOS QCOW2 from github.com/home-assistant/operating-system
  Net:  vmbr0 (the server network, OPT1 — 192.168.6.0/24); the firewall rules in §12 let HA reach the IoT devices

Post-install:
  Address:  give the HAOS VM a DHCP reservation in OPNsense (Services → Kea DHCP → Reservations,
            by the VM's MAC address), outside the DHCP pool, e.g. 192.168.6.20 — an address that
            never changes (FUTO's guide also fixes Home Assistant's address, but inside Home Assistant)
  Access:   http://<HA-IP>:8123 — use the IP, not the .local name. FUTO notes the
            .local URL Home Assistant prints is wrong when your router uses another
            local domain; in the mobile app, enter the IP URL by hand
  Remote:   no Tailscale add-on in Home Assistant — OPNsense is already the Tailscale subnet router
            (Phase 2 Step 2.7), so HA is reachable by its LAN IP over Tailscale
  Discovery: mDNS is link-local multicast and does not cross subnets by itself; discovery across the
            IoT VLAN may need an mDNS repeater on OPNsense (not confirmed here). If discovery
            fails, add devices by IP address
  Enable integrations for your specific smart lights/plugs
  Set up automations: lights on sunset, away mode, etc.
```

> **FUTO comparison:** FUTO's guide also uses Home Assistant, installed as a virtual machine
> on Ubuntu/KVM, and gives it a fixed IP address; the page mentions IoT isolation only in passing in
> its router chapter. This guide differs: HAOS runs on Proxmox, the address is a DHCP reservation
> rather than a setting inside Home Assistant, and the IoT VLAN uses the internet-only firewall above
> (see the README's Deviations table).

---

## 13. Full Roadmap

> **Phase 2 (router setup) lives in its own doc:** `docs/phase-2-opnsense-installation/` covers OPNsense
> installation, interface assignment, LAN/OPT1/OPT2 + Kea DHCP, Unbound DNSBL ad-blocking, and — as of this
> writing — Tailscale-on-OPNsense (subnet router), family invites, and ad-blocking extended to Tailscale
> clients, all as optional early steps. The phases below assume OPNsense is already installed and reachable
> at `192.168.5.1`.
>
> **Phase 1 (hardware selection) also lives in its own doc:** `docs/phase-1-hardware-selection/` (draft skeleton).
> That is why the roadmap below starts at Phase 3.

### Phase 3 — Preparation (Day 1)
```
[ ] Set up your domain (bought from RumahWeb):
    Option A — Transfer DNS management to Cloudflare (recommended):
      RumahWeb Client Area → Domains → Manage → Nameservers
      → Change to: lara.ns.cloudflare.com / sid.ns.cloudflare.com
      → Then manage all DNS records from Cloudflare dashboard
      → Benefit: free SSL, Cloudflare Tunnel, DDoS protection, fast CDN
    Option B — Keep DNS on RumahWeb:
      Add DNS records manually via RumahWeb cPanel → Zone Editor
      → Less flexible, cannot use Cloudflare Tunnel without NS transfer

    Domain usage plan:
      yourdomain.com          → main site (future)
      dev.yourdomain.com      → staging apps in CT103 (Cloudflare Tunnel, Phase 9)
      vault.yourdomain.com    → Vaultwarden (Tailscale-only, not public)
      immich.yourdomain.com   → Immich (Tailscale-only, not public)
      status.yourdomain.com   → Uptime Kuma (optional public)
      *.yourdomain.com        → Phase 13: all services via Caddy on Hetzner VPS

    ⚠️  Vaultwarden + Immich should NOT be public-facing via Cloudflare Tunnel.
        Keep them private — accessible only via Tailscale.
        Only dev/staging and public-safe services get public subdomains.

[ ] Enable VT-x in HP EliteDesk BIOS (F10 on boot)
[ ] Download Proxmox VE ISO from proxmox.com
[ ] Flash ISO to USB (Balena Etcher)
[ ] Buy 500GB M.2 NVMe SSD if not owned (see Section 14)
```

### Phase 4 — Proxmox Foundation (Day 1–2)
```
[ ] Install Proxmox VE on M.2 NVMe SSD
[ ] Configure networking (bridge to OPNsense LAN)
[ ] Set static IP: 192.168.6.10
[ ] Access Proxmox UI: https://192.168.6.10:8006
[ ] Update Proxmox, configure no-subscription repo
[ ] Configure Proxmox backup dir on NVMe (/var/lib/vz/dump)
```

### Phase 5 — Network Services (Day 2)
```
[ ] Create Network Services LXC (1GB RAM)
[ ] Install Traefik (Docker) — see NPM → Traefik guide in Section 8
[ ] Add local DNS overrides in OPNsense:
    Services → Unbound DNS → Overrides
    → homelab.yourdomain.com  → 192.168.6.10
    → vault.yourdomain.com    → [Traefik LXC IP]
    → immich.yourdomain.com   → [Traefik LXC IP]
    → pdf.yourdomain.com      → [Traefik LXC IP]
    → status.yourdomain.com   → [Traefik LXC IP]
[ ] Point your domain subdomains in Cloudflare DNS:
    → homelab.yourdomain.com  → (not exposed — Tailscale only; a Cloudflare Tunnel is optional)
    → dev.yourdomain.com      → CI/CD staging preview
    → vault.yourdomain.com    → Vaultwarden (Tailscale-only, not public)
    Note: Unbound Blocklist handles primary DNS blocking on OPNsense
```

### Phase 6 — Core Services (Day 2–3)
```
[ ] Create Core Services LXC (4GB RAM)
[ ] Install Docker + Portainer
[ ] Deploy Vaultwarden
[ ] ⚠️ IMMEDIATELY set up restic → Backblaze B2 (Object Lock) backup for Vaultwarden
    restic -r s3:https://s3.<region>.backblazeb2.com/vault-bucket init
    restic -r s3:https://s3.<region>.backblazeb2.com/vault-bucket backup /opt/vaultwarden/vw-data
    restic -r s3:https://s3.<region>.backblazeb2.com/vault-bucket snapshots   ← verify it worked
[ ] ⚠️ Set up monthly offline backup for Vaultwarden:
    Vaultwarden Admin Panel → Export Vault → Encrypted JSON
    → Copy exported file to USB drive → store securely offline
[ ] Deploy Immich (new photos only — do NOT import full library yet)
[ ] Deploy Stirling-PDF
[ ] Deploy Uptime Kuma
[ ] Add Uptime Kuma disk usage monitor (alert at 70%)

[ ] Deploy Syncthing (file sync from phone/devices to server)
    Port: 8384 (admin UI — restrict to LAN only in Traefik/firewall)
    Install Syncthing on Android: F-Droid or Play Store
    Add your server as a device → share the folders you want synced
    → Photos are uploaded with the Immich mobile app, not through Syncthing
    Also sync: ObsidianVault/ folder for note-taking

[ ] Deploy Memos (quick notes — Google Keep replacement)
    Port: 5230
    Add a Traefik route for memos.yourdomain.com (file provider — Phase 5 Step 5.8)
    Add OPNsense DNS override: memos.yourdomain.com → [Traefik LXC IP]

[ ] Install Obsidian on all your devices (phone, laptop, desktop)
    Create vault folder in Syncthing shared directory: ~/Documents/ObsidianVault/
    Open Obsidian → Open folder as vault → point to ObsidianVault/
    Zero server config needed — Syncthing handles all sync

[ ] Optional: Obsidian in the browser (Phase 6 Step 6.10)
    Share ObsidianVault with the server in Syncthing (/data/ObsidianVault)
    LinuxServer obsidian image, port 3000, login on, Traefik route obsidian.yourdomain.com
    LAN and Tailscale only — never through the Cloudflare Tunnel

[ ] Configure Traefik Docker labels for:
    vault, immich, pdf, status, memos .yourdomain.com
    (this build uses a routes file on CT100, not labels — Phase 5 Step 5.8 and Phase 6 Step 6.11)

[ ] Add OPNsense DNS overrides for new services:
    Services → Unbound DNS → Overrides
    memos.yourdomain.com     → [Traefik LXC IP]
    syncthing.yourdomain.com → [Traefik LXC IP]
    obsidian.yourdomain.com  → [Traefik LXC IP]
```

### Phase 7 — Storage & Device Backup (Day 3–4)
```
[ ] Create the pool and datasets (§14.1–§14.4), then tank/clients/<person>-tm, -win and tank/syncthing
[ ] sanoid: automatic snapshots with keep rules
[ ] Samba on the host: per-person Time Machine / File History shares, read-only files share
[ ] Mac → Time Machine; Windows → File History; Linux laptop + Android → Syncthing (Send Only) with server-side versioning
[ ] Open the shares from each device's file manager over Tailscale; FileBrowser Quantum only if wanted
[ ] Host-side restic → B2 from ZFS snapshots; restore test per device
```
See docs/phase-7-storage-device-backup/.

### Phase 8 — Remote Access (Day 4–5)
```
[x] Install Tailscale on OPNsense           — done in Phase 2, see docs/phase-2-opnsense-installation/ Step 2.7
[x] Enable subnet routing (192.168.5.0/24, 192.168.6.0/24)  — done in Phase 2, Step 2.7.6 (Advertised Routes)
[x] Invite wife's Tailscale account          — done in Phase 2, Step 2.7.8 (nothing to reach yet at that point, but the account/device mechanics were already set up)
[x] Configure global DNS + ad-blocking over Tailscale — done in Phase 2, Step 2.7.9 (Unbound/DNSBL applies to Tailscale clients since Phase 2, not just the home LAN)
[x] Install Tailscale on your own devices — done in Phase 2, Step 2.7.7 (now a required step)
[ ] Test remote access: Vaultwarden + Immich via Tailscale (yours and wife's devices — she was already invited in Phase 2)
```

### Phase 9 — Dev & CI/CD (Week 2)
```
[ ] Create Dev & CI/CD LXC (6GB RAM)
[ ] Create Staging LXC (CT103) for your own apps' staging builds (size TBD)
[ ] Deploy cloudflared inside CT103; point dev.yourdomain.com → staging apps only (not Traefik)
[ ] Block CT103 → rest of the server subnet in OPNsense (it is the only public-facing container)
[ ] Deploy SonarQube + PostgreSQL (Docker Compose)

[ ] --- Path A: Jenkins (legacy CI/CD learning) ---
[ ] Deploy Jenkins
[ ] Configure Jenkins → GitHub integration:
    Jenkins → Manage Jenkins → Plugins → GitHub plugin
    Create GitHub Personal Access Token → add to Jenkins credentials
    Configure webhook on GitHub repo → http://[Jenkins IP]:8080/github-webhook/
[ ] Connect Jenkins → SonarQube (SonarQube Scanner plugin)
[ ] Create first Jenkinsfile pipeline: build → test → scan → quality gate
[ ] Set Jenkins artifact retention: keep last 10 builds only

[ ] --- Path B: GitHub Actions self-hosted runner (modern CI/CD) ---
[ ] In Dev LXC, create dedicated runner user:
    useradd -m github-runner && su - github-runner
[ ] Download + install runner (GitHub: repo → Settings → Actions → Runners → New self-hosted runner)
    mkdir actions-runner && cd actions-runner
    curl -o actions-runner-linux-x64.tar.gz -L [URL from GitHub UI]
    tar xzf actions-runner-linux-x64.tar.gz
[ ] Register runner:
    ./config.sh --url https://github.com/[user]/[repo] --token [TOKEN from GitHub UI]
[ ] Install + start as service (run as root):
    ./svc.sh install github-runner
    ./svc.sh start
[ ] Add SONAR_TOKEN as GitHub repo secret:
    Repo → Settings → Secrets and variables → Actions → New repository secret
[ ] Add .github/workflows/ci.yml to repo (see Section 9 GHA sample)
[ ] Verify: push a commit → Actions tab → runner picks up job ✅

[ ] Install Terraform CLI + Ansible CLI
[ ] Test: Terraform plan, Ansible ping
```

### Phase 10 — Monitoring (Week 2)
```
[ ] Create Monitoring LXC (2GB RAM)
[ ] Deploy Prometheus (set --storage.tsdb.retention.time=30d)
[ ] Deploy node_exporter, cAdvisor, Grafana
[ ] Install Telegraf on OPNsense
[ ] Import Grafana dashboards (Proxmox, Docker, OPNsense)
[ ] Set up Grafana alerts → Telegram bot
[ ] Add NVMe disk usage alert at 70%
```

### Phase 11 — Hardening (Week 3)
```
[ ] Change all default passwords
[ ] Enable 2FA: Proxmox, Jenkins, SonarQube, Vaultwarden
[ ] SSH: key-based auth only
[x] DNSSEC — done in Phase 2, Step 2.4.2/2.6.4 (Services → Unbound DNS → General → Enable DNSSEC Support)
    → Unbound + Unbound Blocklist support DNSSEC natively — no conflict
[ ] OPNsense firewall: restrict unnecessary rules
[ ] Verify restic backup is running:
    restic -r s3:https://s3.<region>.backblazeb2.com/vault-bucket snapshots   ← must show at least one snapshot
    restic -r s3:https://s3.<region>.backblazeb2.com/vault-bucket check       ← verify integrity, must show no errors
[ ] Test restore (dry run — non-destructive):
    restic -r s3:https://s3.<region>.backblazeb2.com/vault-bucket restore latest --target /tmp/vault-restore
    ls /tmp/vault-restore   ← must show db.sqlite3 file
```

### Phase 12 — Cloud Staging (Month 2)
```
[ ] Create AWS/GCP free tier account
[ ] Write Terraform code for staging environment
[ ] Store state in Terraform Cloud (free)
[ ] Write Ansible deploy.yml
[ ] Add to Jenkins pipeline: deploy to AWS/GCP after quality gate
[ ] Add to GHA workflow: deploy job triggered on push to main (see Section 9 GHA sample)
[ ] Test: staging.yourdomain.com → your app ✅
```

### Phase 13 — VPS Migration (Month 3–6)
```
[ ] Rent a Hetzner VPS: pick the plan and location first (options in §15 Priority 5)
[ ] Terraform: provision VPS
[ ] Ansible: install WireGuard + Caddy on VPS
[ ] Replace Tailscale with WireGuard on OPNsense
[ ] Replace cloudflared with Caddy on VPS
[ ] Update DNS: yourdomain.com → VPS IP
```

### Phase 13 — IoT VLAN & Home Automation (lowest priority — do when buying smart devices)
```
💡 Only start this phase when you actually plan to buy smart home devices.
   If you have no IoT devices, skip entirely — there is nothing to isolate.

   Prerequisite order:
     buy IoT hardware + switch/AP → configure VLAN → install Home Assistant
   RAM: 16GB is enough alone; plan 32GB if the HAOS VM runs with heavier services.

--- Optional now: Pre-configure OPNsense (no hardware required) ---
[ ] Configure VLANs in OPNsense (do anytime, costs nothing):
    Interfaces → VLANs → Add
      LAN  (trusted):     192.168.5.x   — your devices, OPNsense
      OPT1 (servers):     192.168.6.x   — Proxmox, Home Assistant, LXCs
      VLAN 10 (IoT):      192.168.50.x  — smart lights, plugs, cameras
    Assign VLAN 10 as new interface → enable DHCP for 192.168.50.0/24

[ ] OPNsense firewall rules for IoT VLAN interface (192.168.50.x), in this order (first match wins):
    PASS    IoT → OPNsense   DNS (53), NTP (123)
    PASS    IoT → Home Assistant, only the ports it needs
    BLOCK   IoT → RFC1918 alias (every private range; create the alias first — see Section 12)
    PASS    IoT → any        (internet: firmware updates, cloud APIs)
    (Home Assistant → IoT needs no rule on this interface — the firewall tracks connection state;
     IoT → IoT on the same VLAN cannot be blocked by the firewall — use AP client isolation)

--- Buy when ready for smart home devices (alongside RAM upgrade) ---
[ ] Buy managed switch (TP-Link TL-SG108E ~Rp 400,000)
    Must support 802.1Q VLAN tagging
    Connect: ONT → OPNsense WAN port
              OPNsense LAN port → managed switch (LAN clients and the EAP225 AP)
              The server stays on OPNsense OPT1 (igb2), not on this switch — Phase 2 Step 2.6.3

[ ] Buy a dedicated VLAN-capable WiFi AP (TP-Link EAP225 or EAP610 ~Rp 500,000 used)
    This is IN ADDITION to your existing Deco E4 mesh, not a replacement —
    the Deco E4 cannot tag SSIDs to VLANs (see Section 12 for why), so a
    second, small AP is needed purely to broadcast the IoT SSID
    Disable WiFi on Huawei HG8145V5 once this AP is working (Deco E4 keeps running)

[ ] Configure the new EAP225/EAP610 AP via Omada or standalone mode:
    SSID: "HomeIoT" → VLAN 10 (IoT only) — smart devices
    (leave "HomeNet"/your trusted SSID on the Deco E4 exactly as it is today —
    do not try to recreate it on the new AP)

[ ] Move all smart devices to HomeIoT SSID

[ ] Verify isolation:
    From IoT device: ping 192.168.6.10 → should FAIL ✅
    From your laptop: ping 192.168.50.x IoT device → should work
    From IoT device: ping 8.8.8.8 → should work (internet access)

--- Then install Home Assistant (16GB is enough alone; plan 32GB with heavier services) ---
[ ] Download HaOS QCOW2 → create Proxmox VM (see Section 12 for full steps)
[ ] Access http://<HA-IP>:8123 (the reserved address from Section 12 — not the .local name)
[ ] Install integrations for your smart devices
```

---

## 14. HDD Migration Plan

> **Status (2026-10-19):** the two used SAS drives and the HBA are installed (see [Phase 1 Step 1.5](phase-1-hardware-selection/05-actual-build.md#step-15-your-actual-build)). **No pool exists yet and nothing below has been run.** ZFS runs on the **Proxmox host** — there is no TrueNAS VM and no HBA passthrough. Anything marked ⚠️ **DESTRUCTIVE** erases data and comes only after the pre-flight and burn-in sections.
>
> **Sources** used for this section: OpenZFS man pages `zpoolprops(7)`, `zpool-create(8)`, `zfsprops(7)`, `zed(8)`, `zpool-scrub(8)`, `zpool-replace(8)`; the [Proxmox ZFS on Linux wiki](https://pve.proxmox.com/wiki/ZFS_on_Linux); `smartd.conf(5)`; `sg_format(8)` and `sg_sanitize(8)` (sg3_utils); `exports(5)`; the [Proxmox Linux Container wiki](https://pve.proxmox.com/wiki/Linux_Container) (bind mounts). Where a flag or value was not on those pages, the text says **not confirmed**.

### Decisions this runbook follows

| Topic | Decision |
|---|---|
| Where ZFS runs | On the Proxmox host; Samba and NFS are served from the host. No storage VM. |
| Pool layout | One 2-way **mirror** of both installed drives, created from the start (no single-disk stage). |
| Encryption | **None.** A drive-retirement wipe procedure replaces it (§14.9). A failed drive cannot be wiped — that is the accepted cost. |
| RAM | 32 GB planned (2026-12-20; was "stay at 16 GB"). See the ARC note in §14.3. |
| Offsite backup | Still mandatory (restic → Backblaze B2). A mirror protects against one failed drive, not against deletion, ransomware or fire. |

**Why not a TrueNAS VM** (TrueNAS hardware guide, as recorded in the audit §6.3): virtualizing TrueNAS "is not safe for regular deployment… when storing production or critical data" and is "intended only for use as a development environment". It also lists 8 GB as the minimum RAM. Host-side ZFS needs no VM and, with a mirror on both drives, nothing is passed through.

---

### 14.1 Pre-flight (read-only)

Run on the Proxmox host. The host needs internet access to install the tools: `apt install -y smartmontools sg3-utils tmux fio`.

```bash
lspci -nn | grep -i -E 'sas|lsi|broadcom'      # HBA present
dmesg | grep -i mpt2sas                        # firmware / capabilities line (IT vs IR, see Phase 1 Step 1.4)
lsblk -d -o NAME,SIZE,MODEL,TRAN,ROTA          # both drives visible individually
lsblk -f                                       # existing signatures
wipefs -n /dev/sda; wipefs -n /dev/sdb         # -n = dry run, erases nothing
sg_readcap -l /dev/sda; sg_readcap -l /dev/sdb # PROT_EN and block length
smartctl -x /dev/sda; smartctl -x /dev/sdb     # SMART baseline — save the output
```

**Gates — all must be true before anything below:**
- The HBA is in **IT mode** (Phase 1 Step 1.4 explains how to tell and what is only community-documented).
- `sg_readcap -l` shows **`prot_en=0`** and a **512-byte** logical block length for both drives. *(Recorded on 2026-10-19: both drives passed.)* If a drive ever shows `prot_en=1`, **stop**: `sg_format` re-formats the whole drive and destroys its data. The Seagate manual records about 7.6 h for the format without verify and 15.3 h with verify — *for the ST4000NM0023; these drives identify as `DKS2E-H4R0SS`, so the figure may not apply.* Per `sg_format(8)`, interrupting a format can leave the drive "format corrupt".
- Both drives currently show four partitions each with no recognised signature. **Decide that nothing on them is wanted** before §14.2 or §14.3 overwrites them.
- The SMART baseline is saved: health status, **grown defect list**, **uncorrected errors**, **power-on hours**. Recorded owner-reported on 2026-10-19: about 55,540 hours each; one drive with 2 grown defects, the other 0.

---

### 14.2 Burn-in plan (the owner agrees before running)

> Run only after §14.1 and only on drives whose contents you have decided to lose.
> ⚠️ `badblocks -w` is **DESTRUCTIVE**: it overwrites every sector. The original guide's time estimate is 8–16 hours for a 4 TB drive (**not verified** for these SAS drives). Plan overnight, one tmux window per drive.

Use `/dev/disk/by-id/` names, not `/dev/sdX`, so a reboot cannot swap the drives under you. The two identifiers below are derived from `smartctl -i`'s "Logical Unit id" and are **not confirmed** — check them with `ls -l /dev/disk/by-id/`.

```bash
DRIVE_A=/dev/disk/by-id/wwn-0x5000c500589d18df    # sda at the time of writing
DRIVE_B=/dev/disk/by-id/wwn-0x5000c50058c33eff    # sdb at the time of writing
```

**2a — Extended SMART self-test** (re-run now that the drives are seated and warm)

```bash
smartctl -t long "$DRIVE_A"; smartctl -t long "$DRIVE_B"
# later:
smartctl -l selftest "$DRIVE_A"      # expect: Completed without error
```

**2b — Full surface scan** ⚠️ DESTRUCTIVE

```bash
tmux new -s burnin-a
badblocks -wsv "$DRIVE_A" 2>&1 | tee /root/badblocks-a-$(date +%Y%m%d).log
# detach: Ctrl-B then D   |   reattach: tmux attach -t burnin-a
```

Expected final line: `Pass completed, 0 bad blocks found.` Any bad block → do not use that drive. Block-size options for `badblocks` are **not confirmed** here — read `badblocks(8)` before relying on the default.

**2c — Temperature while it runs** (thresholds are the original guide's, **not verified** against the drive manual)

```bash
watch -n 60 "smartctl -A $DRIVE_A | grep -i temp"     # original guide: 30–55 °C normal; pause at ≥ 58 °C
```

**2d — Throughput check (read-only)**

```bash
fio --name=seqread --rw=read --direct=1 --ioengine=libaio \
    --bs=1M --numjobs=1 --size=10G --runtime=60 \
    --group_reporting --filename="$DRIVE_A"
# original guide: 150–250 MB/s expected for a 7200 rpm drive, investigate below 80 MB/s (not verified)
```

**2e — Post-burn-in SMART**

```bash
smartctl -x "$DRIVE_A" | grep -i -E 'health status|grown defect|uncorrected'
```

**Burn-in gate — all must pass before §14.3, for both drives:**
```
[ ] Extended SMART self-test:  Completed without error
[ ] badblocks:                 0 bad blocks
[ ] Temperature:               stayed within the limits you accepted
[ ] Throughput:                sequential read in the range you accepted
[ ] Post-burn-in SMART:        Health OK, uncorrected errors 0,
                               grown defect list not higher than the baseline you saved
```

---

### 14.3 Pool creation ⚠️ DESTRUCTIVE

Create the pool only after the gates in §14.1 and §14.2 pass. This makes one 2-way mirror named `tank` from both drives, with no encryption (D-03):

```bash
zpool create -o ashift=12 \
  -O compression=lz4 -O atime=off \
  tank mirror \
  /dev/disk/by-id/wwn-0x5000c500589d18df \
  /dev/disk/by-id/wwn-0x5000c50058c33eff
zpool status tank
zfs get compression,atime tank
```

Why each part (sources in the box at the top of this section):
- **`mirror`** with both drives: the `zpool-create(8)` example form is `zpool create tank mirror sda sdb …`; `/dev/disk/by-id/` paths are used so the pool survives device renaming (the Proxmox wiki's example uses device names; the by-id choice is this guide's, **not confirmed** against a source).
- **`-o ashift=12`:** `zpoolprops(7)` says `ashift` is the pool sector-size exponent (valid 9–16, default 0 = auto-detect) and that changing it later "will not modify any existing vdev, not even on disk replacement". The Proxmox wiki says the ashift should be "the same sector-size … or larger" than the disk. Your drives report **512-byte** physical sectors (`sg_readcap`: exponent 0), so 9 is the minimum; 12 (4096) is chosen so a future 4K-sector replacement disk can join the same vdev. Costing some space on small files is the usual trade-off (**not confirmed** here).
- **`-O compression=lz4`:** `zfsprops(7)`: `compression=on` selects the default algorithm, which is lz4 when the `lz4_compress` feature is enabled; naming it explicitly avoids depending on that default.
- **`-O atime=off`:** `zfsprops(7)`: turning `atime` off "avoids producing write traffic when reading files". The alternative is `relatime` (applies when `atime=on`).
- **No `-f`:** if `zpool create` refuses because the disks still contain partitions, that is the moment to confirm you want them erased. `-f` overrides the check (the Proxmox wiki's example uses it); do not add it by reflex.
- **No encryption option:** the pool cannot be encrypted later (the audit §6.3 records `zfsprops(7)`: encryption "must be specified at dataset creation time"). Reason for none: the Proxmox wiki calls native ZFS encryption "experimental" with "checksum errors when using Snapshots or ZVOLs".
- **Mount point:** `zpool-create(8)`: the default mount point is `/pool`, so the pool mounts at `/tank`.

**ARC note.** The Proxmox wiki says ZFS uses 10 % of host memory, clamped to 16 GiB, for the ARC by default (about 1.6 GiB on 16 GB, 3.2 GiB after the planned 32 GB upgrade) and that this value "is written to /etc/modprobe.d/zfs.conf during installation"; before Proxmox VE 8.1 the limit was not set and ZFS's own default applied, "62.5% starting on ZFS 2.3.0 or 50% for older versions". This host was installed on ext4 (Phase 4), so I am **guessing** the installer wrote no `zfs.conf` — **check before creating the pool:** `cat /etc/modprobe.d/zfs.conf; cat /sys/module/zfs/parameters/zfs_arc_max` (a value of `0` means ZFS's own default, up to about half of RAM — 8–10 GB here, which the RAM table in §3 does not budget). The wiki recommends "2 GiB Base + 1 GiB/TiB-Storage" — about 5.6 GiB for ~3.6 TiB. If the limit is `0`, set one: `options zfs zfs_arc_max=<bytes>` in `/etc/modprobe.d/zfs.conf`, then `update-initramfs -u -k all` and reboot (the initramfs step is **not confirmed** — follow the wiki's "Limit ZFS Memory Usage" steps). This guide picks no number: measure first, but do not leave it unset.

**Proxmox backup target.** Create the datasets in §14.4, then add a directory storage so `vzdump` writes to the pool:

```bash
pvesm add dir tank-backups --path /tank/backups --content backup
```

The name `tank-backups` is this guide's choice (storage IDs are arbitrary — [Proxmox Storage wiki](https://pve.proxmox.com/wiki/Storage)). The `pvesm add dir` syntax and a mount-point guard option were **not confirmed** on the pages read; use the GUI (Datacenter → Storage → Add → Directory) if the command rejects the flags. If `/tank` is not mounted when a backup runs, a backup can be written onto the boot disk instead — check `zfs get mounted tank` before relying on it.

---

### 14.4 Datasets

Names are kept from the original plan.

```bash
for d in immich vaultwarden sonarqube jenkins prometheus backups archive media; do
  zfs create tank/$d
done
chmod 700 /tank/backups        # backups: root only
zfs list -r tank
```

`zfsprops(7)` also provides `quota` and `refquota`; set them if one dataset must not be able to fill the pool (no sizes are chosen here).

---

### 14.5 NFS and Samba on the host

**NFS — restrict each export to the specific container that mounts it.** Install `nfs-kernel-server` on the host (package name **not confirmed**). `exports(5)` allows a client to be a single IP address, so list single container addresses, not the whole subnet:

```
# /etc/exports  — on the Proxmox host (192.168.6.10); core-svc is CT101
/tank/immich       192.168.6.101(rw,sync,no_subtree_check)
# Vaultwarden is bind-mounted, not exported (see the container-side note below)
# add sonarqube / jenkins / prometheus later, one line each, to the address of the CT that uses it
```

- **`tank/backups` is not exported at all.** `vzdump` writes to it locally on the host through `tank-backups`.
- `exports(5)` makes root squashing the default; do not add `no_root_squash`.
- Apply and check: `exportfs -ra && exportfs -v`.
- Restrict the NFS port on the host firewall to the same container addresses as defence in depth (exact ports **not confirmed**).
- **Container side — Vaultwarden (an SQLite database): use a bind mount, not NFS.** `pct set 101 -mp0 /tank/vaultwarden,mp=/opt/vaultwarden/vw-data` ([Proxmox Linux Container wiki](https://pve.proxmox.com/wiki/Linux_Container)). The mount point must be `/opt/vaultwarden/vw-data`: Phase 6 keeps the data there and the backup script reads that path, so a different path would leave the script backing up a stale copy. The wiki warns of permission problems from user mapping in unprivileged containers (check ownership after mounting), no ACLs, and that bind-mount contents are **not included in `vzdump` backups** — they need their own backup (restic). SQLite on NFS is a locking and corruption risk (general knowledge — sqlite.org "How To Corrupt An SQLite Database File"; not re-read this session), which is why the vault does not use the NFS export.
- **Container side — Immich photo library (files, not a database): NFS.** Mount with `192.168.6.10:/tank/immich /opt/immich/library nfs defaults,_netdev 0 0`. Whether an **unprivileged** LXC may mount NFS is **not confirmed**; the bind-mount form above works for this dataset too. The Immich database stays on local disk (`/opt/immich/postgres`).

**Samba — on the host** (FUTO also serves Samba from the host OS). The full setup — per-person Time Machine and File History shares, a read-only view of the Syncthing data, the `archive` share, and the reasons for each parameter — is in [Phase 7 Step 7.3](phase-7-storage-device-backup/03-samba-shares-host.md#step-73-samba-shares-on-the-host). Never expose SMB (port 445) to the internet; reach it remotely only through Tailscale.

---

### 14.6 Alerts (D-04)

**ZFS events (ZED).** Edit `/etc/zfs/zed.d/zed.rc` and set `ZED_EMAIL_ADDR="root"`. The Proxmox wiki says ZED "can also send emails on ZFS events like pool errors" and that Proxmox VE forwards mail for root to the address configured for the root user. (`ZED_EMAIL_ADDR` is not described in `zed(8)`; it comes from the Proxmox wiki.) Then restart `zfs-zed`.

**Drive health (smartd).** In `/etc/smartd.conf`, one line per drive, before any `DEVICESCAN` line (`smartd.conf(5)`: after `DEVICESCAN` the rest of the file is ignored):

```
/dev/disk/by-id/wwn-0x5000c500589d18df -d scsi -a -m root -M test -s S/../.././02
/dev/disk/by-id/wwn-0x5000c50058c33eff -d scsi -a -m root -M test -s S/../.././02
```

- `-a` turns on health, error-log and self-test-log checks; `-m` mails on failure; `-s S/../.././02` runs a short self-test at 02:00 daily (the man page's own example). A weekly long test: read the `-s` examples in `smartd.conf(5)` — not confirmed here.
- `-M test` sends **one test email at every smartd start**. That is the test: restart `smartd` and confirm the mail arrives, then change `-M test` to `-M daily`.
- Whether `smartd` accepts `by-id` paths is **not confirmed**; if it refuses, use `/dev/sdX` and re-check after each reboot.

**Mail relay — open item.** Both tools hand mail to the host's mail system. **No relay is configured in this guide yet** (audit D-26); until one is, alerts stay on the box. How to test ZED itself is **not confirmed**: a sound check is that `systemctl status zfs-zed` is active, and that the first completed scrub produces mail (not confirmed that scrub-finish events mail by default).

---

### 14.7 Scrub

`zpool-scrub(8)`: `zpool scrub` does not run by itself; on Debian "a periodic scrub is additionally run for all online pools on the second Sunday of each month", and systemd timers can be enabled instead. Do not assume the Proxmox host does this — verify:

```bash
systemctl list-timers | grep -i zfs
cat /etc/cron.d/zfsutils-linux 2>/dev/null
zpool scrub tank        # run one by hand to prove it works
zpool status -v tank    # progress and result; `zpool scrub -w tank` waits for completion
```

---

### 14.8 Replace a failed drive

```bash
zpool status tank                                  # which device is FAULTED/UNAVAIL
zpool replace tank <old-device> <new-device>       # new-device by /dev/disk/by-id/
zpool status -v tank                               # watch the resilver
```

`zpool-replace(8)`: equivalent to attaching the new device, waiting for it to resilver, then detaching the old one. The Proxmox wiki's example is `zpool replace -f <pool> <old-device> <new-device>`; add `-f` only if the new device appears "in use" (`zpool-replace(8)`). Run §14.1 on the replacement drive first. Power-off before swapping: hot-plug on this HBA/bay is **not confirmed**. No resilver time is estimated here.

---

### 14.9 Drive-retirement wipe (D-03) ⚠️ DESTRUCTIVE

Because the pool is not encrypted, a drive that leaves your hands (sale, RMA, disposal) must be wiped first.

- **Working drives only.** A dead drive cannot be wiped — **this is the accepted cost of having no encryption.** Physically destroy dead drives rather than binning them (opinion).
- **Steps:** remove the drive from the pool first (`zpool replace`, or `zpool destroy` for the whole pool), then run one `sg_sanitize` operation from `sg3_utils` (per `sg_sanitize(8)`): `--crypto` (overwrites an internal key; "could potentially be very quick"), `--block` (block erase; takes about as long as a format), or `--overwrite` with `--zero`. Per the man page, once the command starts "user data from that disk is no longer available" and it continues after a power cycle until complete.
- **Not confirmed:** whether this drive supports SANITIZE and which of the three modes. Check before relying on it. The fallback is `sg_format --format` (`sg_format(8)`: destroys all data, 15-second countdown, and an interrupted format can leave the drive "format corrupt").
- **Verification of a wipe:** not confirmed; do not skip the step of writing down what you ran and its exit status.

---

### 14.10 Move data from the NVMe onto the pool

> ⚠️ Verify the offsite backup ran **today** before touching any service. Do this only after §14.3–§14.7.

For each service, in this order (most critical first): stop the container's service → `rsync -av` its data directory to the matching `tank/<dataset>` mount → point the compose volume at the mounted path → start it → check it works. The datasets and the containers that use them:

```
Vaultwarden  → tank/vaultwarden     check: log in
Immich       → tank/immich          check: photos visible (the Immich compose itself is rewritten in Phase 6)
SonarQube    → tank/sonarqube       (Phase 9)
Jenkins      → tank/jenkins         (Phase 9)
Prometheus   → tank/prometheus      (Phase 10)
```

Wait 24 hours with everything stable before deleting the old copies on the NVMe. Once the mirror exists, the NVMe-only retention limits can be raised (Prometheus to 365 days, Jenkins to the last 30 builds) — decide the numbers when you get there.

**Snapshots — decided 2026-12-21: sanoid.** Set up in [Phase 7 Step 7.2](phase-7-storage-device-backup/02-automatic-snapshots-sanoid.md#step-72-automatic-snapshots-with-sanoid) (Debian 13 package 2.2.0-2, a systemd timer every 15 minutes, keep rules per dataset). Manual snapshots still work for one-off moments, such as before a risky change: `zfs snapshot tank/vaultwarden@$(date +%F)` and `zfs list -t snapshot`.

**Home Assistant:** the HAOS VM steps that used to sit in this section are in [§12 IoT VLAN & Home Automation](#12-iot-vlan--home-automation).

---

### Capacity

```
2 x 4 TB (4,000,787,030,016 bytes each = about 3.64 TiB), mirrored → about 3.6 TiB usable before ZFS overhead.
A mirror uses the second drive entirely for redundancy, not extra space.

┌────────────────────────┬──────────────┬──────────────────┐
│  Dataset               │  NVMe only   │  Pool (mirror)   │
├────────────────────────┼──────────────┼──────────────────┤
│  Immich library        │  ~100 GB     │  ~2 TB           │
│  Vaultwarden           │  2 GB        │  2 GB            │
│  SonarQube             │  30 GB       │  200 GB          │
│  Jenkins               │  30 GB       │  200 GB          │
│  Prometheus retention  │  30 days     │  365 days        │
│  Backups               │  80 GB       │  ~1 TB           │
├────────────────────────┼──────────────┼──────────────────┤
│  Redundancy            │  ❌ None     │  ✅ Mirror       │
└────────────────────────┴──────────────┴──────────────────┘
(allocation targets carried over from the original guide)
```

---

## 15. Buying Guide (Indonesian E-Commerce)

*Tokopedia / Shopee / Lazada*

### Priority 1 (Buy Now): M.2 NVMe SSD

> Get 500GB — not 256GB. Your full stack needs the headroom.

| Product | Capacity | Est. Price (Rp) | Notes |
|---|---|---|---|
| WD Blue SN570 | 500GB | 450,000–550,000 | ⭐ Recommended — reliable, good value |
| Samsung 980 | 500GB | 550,000–650,000 | Premium option |
| Kingston NV2 | 500GB | 380,000–480,000 | Budget option, acceptable |

**⚠️ Why 500GB and not 256GB:**
```
256GB NVMe allocation:
  Proxmox OS:   32 GB
  All LXC data: ~150 GB
  Backups:      ~50 GB
  ─────────────────────
  Free:         ~24 GB ← dangerously tight

500GB NVMe allocation:
  Proxmox OS:   32 GB
  All LXC data: ~200 GB
  Backups:      ~80 GB
  ─────────────────────
  Free:         ~188 GB ← comfortable headroom
```

**Search:** `SSD NVMe M.2 2280 500GB`, `WD Blue SN570 500GB`

---

### Priority 2 (Optional): RAM

> **Planned (owner decision 2026-12-20):** upgrade to 32GB so Immich gets 8GB and Jellyfin fits (see §3 RAM Situation). Check what is fitted first (`dmidecode -t memory`): if both slots of a 2 × 8GB set are used, adding a 2 × 8GB kit in the free slots also reaches 32GB; the model has 4 slots and takes up to 16GB per slot (HP Community, HP-branded datasheet — QuickSpecs not opened).

**Spec if you do buy:** DDR4, UDIMM (desktop), non-ECC, 2 × 8GB for the empty DIMM1 and DIMM3 slots → 32GB (or 2 × 16GB → 48GB). The fitted RAM runs at 2400 MT/s (the Adata is rated 2667 but runs at the Kingston's 2400 — `dmidecode -t memory` on the host, 2026-12-20), so 2400 MT/s (PC4-19200) or faster is enough.
**Search:** `RAM DDR4 2400 8GB UDIMM desktop`, `memori DDR4 PC4-2400`

---

### Priority 3 (Already bought): Data drives

> Two used 4 TB SAS drives are installed (see [Phase 1 Step 1.5](phase-1-hardware-selection/05-actual-build.md#step-15-your-actual-build)). Nothing to buy. For a replacement later: same capacity or larger, CMR (not shingled), rated for 24/7 use — run the pre-flight in [§14.1](#141-pre-flight-read-only) on it first.

---

### Priority 4 (Already bought): HBA and cable

> An LSI SAS2008 HBA and an SFF-8087 → 2 x SFF-8482 breakout cable are installed (see [Phase 1 Step 1.5](phase-1-hardware-selection/05-actual-build.md#step-15-your-actual-build)). No PCIe SATA card or external enclosure is needed.

---

### Priority 5: Domain + VPS

| Item | Cost | Where |
|---|---|---|
| Domain already bought | — | RumahWeb → nameservers → Cloudflare |
| Hetzner VPS CPX02, Singapore (1 vCPU, 1 GB RAM, 0.5 TB traffic) | €7.99/month (~Rp 157,400) | [hetzner.com](https://www.hetzner.com/cloud/regular-performance/) → Singapore |
| Hetzner VPS CPX12, Singapore (1 vCPU, 2 GB RAM, 0.5 TB traffic) | €15.99/month (~Rp 315,000) | same page |
| Hetzner VPS CAX11, Europe only (2 vCPU, 4 GB RAM) | from €6.49/month (~Rp 127,900) | [hetzner.com](https://www.hetzner.com/cloud/cost-optimized/) → Germany or Finland; listed as "not available" on 2026-12-22 |

> **Earlier versions of this guide listed CAX11 in Singapore for ~€3.29/month. That plan cannot be ordered:** Hetzner sells its Ampere (CAX) servers [only in its European locations](https://docs.hetzner.com/cloud/general/locations/). Which plan to rent is still open, to be decided in Phase 13. A server in Europe would add a long round trip for traffic from Indonesia.
>
> Prices are before VAT, checked 2026-12-22, converted at €1 = Rp 19,700.

---

### Priority 6: IoT VLAN Hardware (lowest priority — buy alongside RAM upgrade, only when getting IoT devices)

| Product | Est. Price (Rp) | Notes |
|---|---|---|
| TP-Link TL-SG108E (managed switch) | 350,000–450,000 | 8-port gigabit, 802.1Q VLAN tagging |
| TP-Link EAP225 or EAP610 (WiFi AP) | 400,000–600,000 (used) | Multi-SSID + VLAN tagging per SSID |

> **Only buy these when you plan to get smart home devices.** Zero IoT devices = zero risk on your current setup.
> OPNsense VLAN rules can be pre-configured for free at any time — the hardware only matters when IoT devices physically arrive.

---

### Budget Summary

```
┌────────────────────────────────────────┬──────────────────────────┐
│  Phase                                 │  Est. Cost (Rp)          │
├────────────────────────────────────────┼──────────────────────────┤
│  NOW: M.2 NVMe 500GB                   │  380,000–650,000         │
│  PLANNED: 32GB RAM kit (used)          │  400,000–700,000         │
│  DONE: 2 SAS drives (already bought)   │  —                       │
│  DONE: HBA + cable (already bought)    │  —                       │
│  LATER: IoT VLAN hardware (switch+AP)  │  750,000–1,050,000       │
│  ONGOING: Hetzner VPS (Phase 13)       │  from ~157,400/month     │
├────────────────────────────────────────┼──────────────────────────┤
│  Start today (NVMe only)               │  Rp 380,000–650,000 ✅   │
│  Remaining optional: RAM kit + IoT     │  see the lines above     │
└────────────────────────────────────────┴──────────────────────────┘
```

---

## Quick Reference Cheat Sheet

```
Network:        IndiHome CGNAT → Huawei HG8145V5 → OPNsense → LAN
Server:         HP EliteDesk 800 G4 SFF (i5-8500, 16GB RAM — stay, D-27)
Hypervisor:     Proxmox VE (bare metal)

Storage:        500GB M.2 NVMe (OS + guests) + 2x 4TB SAS (installed) → ZFS mirror "tank" on the Proxmox host
                Until the pool exists: no redundancy. Runbook in Section 14.
                Offsite backup via restic → Backblaze B2 (Object Lock) is MANDATORY

Services:
  Core:         Immich (new photos only), Vaultwarden, Stirling-PDF, Uptime Kuma
                Syncthing (file sync from phone/devices)
                Memos (quick notes — Google Keep replacement, :5230)
  Notes PKM:    Obsidian client + Syncthing vault sync; Obsidian in the browser on CT101 (LAN/Tailscale only)
  Dev/CI:       GitHub (remote) + Jenkins (legacy) + GHA runner (modern) + SonarQube (on-demand)
  IaC:          Terraform CLI, Ansible CLI (no RAM cost when idle)
  Monitoring:   Prometheus (30d retention), Grafana
                Alerts: Telegram bot (primary) + Email/Gmail (backup)
  DNS/Blocking: Unbound + Blocklist on OPNsense (the only DNS server)
  Proxy:        Traefik (Docker-native auto-discovery, CNCF-listed)

Deferred (IoT VLAN setup first; plan 32GB RAM if the HAOS VM runs with heavier services):
  Home Automation: Home Assistant HaOS VM (4GB RAM) — add the IoT VLAN first (Phase 13)
  File sharing:    Samba on the Proxmox host (serves the ZFS pool) — after the pool exists
  Office suite:    OnlyOffice (on-demand only) — not urgent

Remote (now):   Tailscale (private); a Cloudflare Tunnel is optional and not part of this build
Remote (Ph.12): WireGuard VPS relay → sovereignty

Cloud Staging:  AWS t3.micro / GCP e2-micro
                Terraform provisions → Ansible configures → Jenkins deploys

Domain:         RumahWeb (bought) → Cloudflare (DNS manager)
VPS:            Hetzner Singapore (from €7.99/month, ~Rp 157,400) — Phase 13, plan not chosen yet

⚠️  NVMe-only rules:
    → Prometheus max 30-day retention
    → Jenkins keep last 10 builds only
    → Immich: new photos only until the ZFS pool exists
    → Uptime Kuma disk alert at 70%
    → Vaultwarden backed up to B2 daily — non-negotiable
```

---

*Guide compiled based on your specific setup: IndiHome CGNAT + HP EliteDesk 800 G4 SFF + OPNsense LAN*
*HP hardware specs sourced from official HP Maintenance and Service Guide (Document: c06472102)*
*Stack profile: Solo developer, DevOps-grade homelab, CI/CD + cloud staging, family photo/password management*
*Current phase: drives and HBA installed; ZFS pool on the Proxmox host created after pre-flight and burn-in (§14)*

---

## Changelog

| Date | Change |
|---|---|
| 2026-04-26 | Initial comprehensive homelab setup guide written. |
| 2026-05-01 | Updated drive health check and burn-in procedures. |
| 2026-05-02 | Replaced Nginx Proxy Manager with Traefik for service management and auto-discovery. |
| 2026-05-04 | Added Syncthing and Memos for file sync/note-taking; enhanced monitoring stack section; clarified IoT VLAN setup requirements. |
| 2026-09-29 | Migrated router references from pfSense to OPNsense and renumbered phases (new Phase 0 for OPNsense install); fixed stale "Phase 2"/"Phase 3" labels for Tailscale, Cloudflare Tunnel, and VPS WireGuard to match current numbering; fixed the Recommended Architecture diagram (Kea DHCP hands out OPNsense's own IP for DNS, not AdGuard's); added a "Where Does the VLAN Config Actually Live?" subsection with a researched, cited explanation of why a TP-Link Deco E4 mesh can't do per-SSID VLAN tagging. |
| 2026-10-19 | Renumbered setup-phase references (+2) to make room for the new Phase 1 (Hardware Selection): the roadmap section now runs Phase 3–13 (Phases 1–2 have their own docs). |
| 2026-10-19 | Replaced the legacy remote-access labels (`Phase 1/2/3`, `Ph.2`, `Ph.10`, `Phase 4.5`) with the real phase numbers they refer to (Cloudflare Tunnel → Phase 7, OpenVPN alternative → Phase 7, VPS/WireGuard → Phase 12, IoT VLAN → Phase 13); renamed the traffic-flow heading. |
| 2026-10-19 | Storage plan moved to host-side ZFS (owner decisions D-13, D-27, D-03, D-25): §14 rewritten as a runbook (pre-flight, burn-in, pool creation, NFS/Samba, alerts, scrub, replacement, retirement wipe); TrueNAS VM, Stage A/B and the 32 GB RAM requirement removed from the compromises section, §§4–8, §§12–15 and the cheat sheet; §15 Priorities 2–4 now say the drives, HBA and cable are already bought. |
| 2026-10-19 | Backup priorities: the vzdump line now points at the scheduled `tank-backups` job; the restic quickstart notes that the database must be backed up from a `sqlite3 .backup` copy. |
| 2026-10-19 | IoT VLAN firewall rewritten as the owner-chosen "middle option" (DNS/NTP and Home Assistant ports, block the RFC1918 alias, then allow the internet) with build steps and an explicit note that it is not FUTO-style default deny; Home Assistant now uses a DHCP reservation and its IP address (not the `.local` name), no Tailscale add-on, and the "FUTO-aligned" label was replaced by an accurate comparison. |
| 2026-10-19 | Compose snippets pinned to exact image tags (Traefik, Vaultwarden, Syncthing); photos now go to Immich through its mobile app, so Syncthing no longer carries DCIM; the iGPU row no longer implies Immich acceleration is configured. |
| 2026-10-19 | Server-side addresses moved to the OPT1 subnet (`192.168.6.x`): the network diagrams, the VLAN architecture box, the roadmap and the Tailscale route line now show LAN `192.168.5.x` (clients) and OPT1 `192.168.6.x` (servers). |
| 2026-10-19 | Documentation-drift fixes: the Ubuntu comparison is fair (KVM is a full hypervisor); Object Lock wording matches Phase 6 and says untested with restic; the DNS section matches Phase 5 (CT100, systemd, DoH upstreams, real domain instead of `.lan`); Cloudflare Tunnel is marked optional and not part of this build; the OpenVPN comparison row, diagram entries and roadmap line were removed (D-17). |
| 2026-10-19 | Final review fixes: Vaultwarden is bind-mounted at `/opt/vaultwarden/vw-data` (matches Phase 6) instead of NFS, NFS kept for the Immich library only; ARC note corrected (check `zfs_arc_max`, the 10% default applies only if the installer wrote it); HA VM and switch wiring now match the server being on OPT1. |
| 2026-12-18 | OPNsense menu path updated to Services → Unbound DNS → Overrides (was "DNS Resolver → Host Overrides"). |
| 2026-12-20 | AdGuard Home removed as a backup DNS: the decision tables now say skip and why, the DNS Setup section describes OPNsense as the only DNS server, and the `adguard` override, checklist and stack lines are gone. |
| 2026-12-20 | Cloudflare Tunnel is now planned for staging only (Phase 8): `cloudflared` runs inside the Staging LXC (CT103) and points at the staging apps, not at Traefik. Updated the Option B status and diagram, the traffic-flow diagram, the status tables, the domain plan, and the Phase 7/8 checklists; the NPM→Traefik "migrate cloudflared" step no longer applies; the RAM budget notes the Staging and AI Stack LXCs are not in it yet. |
| 2026-12-20 | RAM budget: noted that the Core Services LXC's 4 GB is below Immich's stated 6 GB minimum (4 GB only with machine learning disabled); the owner keeps 4 GB. |
| 2026-12-20 | RAM plan changed to 32 GB (owner decision, replaces D-27's "stay at 16 GB"): §3 RAM table rebudgeted (Core Services 8 GB per Immich's recommendation, a planned 4 GB Jellyfin LXC, the ZFS ARC as its own row), with what to run until the upgrade is fitted; Confirmed Specs, Priority 2, budget summary, §14 decisions and the ARC note updated; Jellyfin added to the services table. |
| 2026-12-20 | RAM spec corrected from the host's `dmidecode` output: 2 × 8 GB (DIMM2, DIMM4) running at 2400 MT/s, not DDR4-2666; DIMM1 and DIMM3 empty; board maximum 64 GB. The buying spec is now 2 × 8 GB for the empty slots. |
| 2026-12-21 | A new Phase 7 — Storage & Device Backup is inserted; Remote Access becomes Phase 8 and the planned phases 8–12 become 9–13 (roadmap, tables and diagrams renumbered; past changelog rows keep the old numbers). §14.5's Samba paragraph now points to Phase 7 Step 7.3; §14.10's snapshot open item is closed (sanoid, Phase 7 Step 7.2); §3 notes the optional FileBrowser Quantum and the host-side sanoid/Samba; the roadmap gets a Phase 7 block, and "Install Tailscale on your own devices" is marked done in Phase 2. |
| 2026-12-21 | Obsidian gets a browser copy (owner decision): the LinuxServer `obsidian` image on CT101, on the Syncthing vault, LAN/Tailscale only (Phase 6 Step 6.10). Updated the services and decision tables, the notes-stack RAM comparison and diagram, the RAM-budget notes (RAM not published or measured), the Phase 6 roadmap checklist and DNS list, and the budget summary; the Traefik-routes pointer is now Phase 6 Step 6.11. |
| 2026-12-21 | Example pins bumped to the latest releases: Traefik v3.8.3, Vaultwarden 1.38.0, Syncthing v2.2.0-ls241. |
| 2026-12-21 | Phase docs moved into folders (`docs/phase-N-<slug>/README.md` plus one file per step); links and path mentions updated. |
| 2026-12-22 | Backup section: new "Why Backblaze B2" comparison (B2, Cloudflare R2, Hetzner Storage Box, IDrive e2, Wasabi) with USD/EUR and IDR prices; the B2 estimate is now ~$1.32 (~Rp 24,300) at 200 GB. Hetzner VPS corrected: CAX11 is not sold in Singapore, so the ~€3.29 (~Rp 57,000) figure is replaced by current plans from €7.99 (~Rp 157,400); the plan choice stays open for Phase 13. |
| 2026-12-24 | restic commands use B2's S3-compatible API, which restic recommends, instead of the `b2:` backend; Object Lock text corrected (nothing is locked until a retention is set). |
