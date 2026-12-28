# Step 5.3: Download LXC Template

**Phase:** [Phase 5 — Network Services](README.md) · **Previous:** [Step 5.2: Add SSH Key to Proxmox](02-add-ssh-key-proxmox.md) · **Next:** [Step 5.4: Create Network Services Container (ID: 100)](04-create-network-services-container.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Download a ready-made floor plan (template) for a basic Linux system. Every container starts from it.

A container is built from a **template**: a ready-made, minimal copy of an operating system. A fresh Proxmox install has none, and the **Template** step of the Create CT wizard only lists templates already downloaded to a storage, so download one first ([Proxmox VE — Linux Container, Container Images](https://pve.proxmox.com/pve-docs/chapter-pct.html)).

**Which one: Debian 13 (trixie).** It's Debian's current stable release (13.0 on 2025-08-09; latest point release 13.8 on 2026-11-21, [Debian releases](https://www.debian.org/releases/)), and the same base as Proxmox VE 9 itself. Debian 12 has been superseded and only gets Long Term Support until 2028-06-30 ([Debian 12](https://www.debian.org/releases/bookworm/)).

**In the web UI:**
1. Left sidebar → **homelab** (your node) → **local** storage → **CT Templates**
2. Click the **Templates** button (top of content area)
3. In the search box type: `debian-13`
4. Select **debian-13-standard** (pick the newest version shown) → click **Download**
5. Wait for the download to finish (progress in the Task Log at the bottom)

**Or from the Proxmox shell** (commands from the same Proxmox page):
```bash
pveam update
pveam available --section system | grep debian-13
# Download the newest one listed, for example:
pveam download local debian-13-standard_13.6-1_amd64.tar.zst
```

> The version in the file name changes as Proxmox rebuilds the template; `13.6-1` was the newest on 2026-12-20. Updating the packages inside the container (Step 5.8.1) brings it to the current point release anyway.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-5-network-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
