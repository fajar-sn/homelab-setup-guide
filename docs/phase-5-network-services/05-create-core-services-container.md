# Step 5.5: Create Core Services Container (ID: 101)

**Phase:** [Phase 5 — Network Services](README.md) · **Previous:** [Step 5.4: Create Network Services Container (ID: 100)](04-create-network-services-container.md) · **Next:** [Step 5.6: Local DNS Overrides in OPNsense (Split DNS)](06-local-dns-overrides-opnsense.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Build the second, bigger container, where all your personal apps move in during Phase 6.

## 5.5.1: Repeat Container Creation

1. Proxmox web UI → **Nodes** → **homelab** → **Create CT**
2. Follow the same steps as 5.4.1–5.4.8, but change:

| Field | Value |
|---|---|
| Hostname | `core-svc` |
| CT ID | `101` |
| Size | `50` GB if you have hard drives, `130` GB if not — see below |
| Cores | `4` |
| Memory | `8192` MB with 32 GB in the host; `4096` MB while it still has 16 GB — see below |
| IP Address | `192.168.6.101/24` |

Everything else stays the same (swap `512`).

> **Why the disk size depends on your drives:** Immich's photo library is the only large thing in CT101. With hard drives installed, the library goes on the ZFS pool and CT101's disk only holds the system, Docker images and the Immich database ("typically between 1-3 GB" — [Immich — Requirements](https://docs.immich.app/install/requirements)), so `50` GB is enough. Without drives, the library lives on this disk until drives are added: `130` GB is the design doc's NVMe plan for Core Services (20 GB system + 100 GB Immich + 2 Vaultwarden + 5 Stirling-PDF + 2 Syncthing + 1 Memos — [Storage Layout on NVMe](../homelab-setup-guide.md#storage-layout-on-nvme-500gb)). The choice is explained in [Phase 6 Step 6.5.0](../phase-6-core-services/05-immich.md#650-choose-your-storage-path-hdd-or-no-hdd).
>
> **Why 4 cores:** Immich's requirements are "Minimum 2 cores, recommended 4 cores" ([Immich — Requirements](https://docs.immich.app/install/requirements)), and CT101 runs four other services beside it. Cores are a limit, not a reservation (see 5.4.4), so 4 costs the other containers nothing while CT101 is idle.
>
> **Why 8 GB:** Immich states "Minimum 6GB, recommended 8GB" ([Immich — Requirements](https://docs.immich.app/install/requirements)), and CT101 shares that with Vaultwarden, Stirling-PDF and the rest. 8 GB fits only after the planned upgrade to 32 GB (owner decision 2026-12-20 — budget in [design doc §3](../homelab-setup-guide.md#ram-situation-no-nas-vm)).
>
> **⚠️ Still on 16 GB?** Use `4096` MB for now: the 16 GB budget has no room for 8. That is below Immich's minimum — Immich says "For systems with only 4GB of RAM, Immich can be run with machine learning features disabled" — so expect smart search and face recognition to be slow or to need turning off. After fitting the new RAM, raise CT101's memory to `8192` (`pct set 101 --memory 8192`, the `memory` option in [pct(1)](https://pve.proxmox.com/pve-docs/pct.1.html)).

## 5.5.2: Enable Nesting and keyctl (Docker needs both)

Docker runs inside this unprivileged container, which needs two container features turned on. **Nesting** was already checked in the wizard (Step 5.4.1); **keyctl** isn't on the General tab, so set both from the Proxmox host shell (the `pct set` option is from [pct(1)](https://pve.proxmox.com/pve-docs/pct.1.html); the GUI route is container → **Options** → **Features**, an UI path not confirmed in the pages read):

```bash
pct set 101 --features keyctl=1,nesting=1
pct reboot 101        # restart so the features apply (whether a running container picks them up is not confirmed)
```

- **`nesting`** exposes `procfs` and `sysfs` so nested containers (Docker) work; **`keyctl`** enables the keyctl syscalls and is for unprivileged containers (pct(1)).
- **Security note:** unprivileged is Proxmox's default and the safer choice, and Proxmox supports unprivileged + nesting. pct(1) warns that nesting "should be carefully considered" because it exposes kernel interfaces normally hidden from containers. For maximum isolation, Proxmox's own container documentation recommends running Docker inside a VM instead.
- **CT100 needs the same** (Traefik runs in Docker there, Step 5.8): `pct set 100 --features keyctl=1,nesting=1` before you install Docker in it.
- The check that it works is in Phase 6 Step 6.1: `docker run --rm hello-world` must succeed inside the container.

## 5.5.3: Start Container 101

```bash
pct status 101
# Expected: running
```

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-5-network-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
