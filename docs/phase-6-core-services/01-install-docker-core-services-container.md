# Step 6.1: Install Docker in Core Services Container

**Phase:** [Phase 6 — Core Services](README.md) · **Next:** [Step 6.2: Install Portainer (Docker Management UI)](02-install-portainer.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Install Docker, the system that runs each app in its own sealed box.

SSH into container 101:

```bash
ssh root@192.168.6.101
```

> `nesting` and `keyctl` must already be enabled on CT101 ([Phase 5 Step 5.5.2](../phase-5-network-services/05-create-core-services-container.md#552-enable-nesting-and-keyctl-docker-needs-both)); without them Docker will not run in this container.

Install Docker from Docker's official apt repository:

```bash
apt update
apt install -y ca-certificates curl
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker
```

> These are the commands from Docker's own page ([Install Docker Engine on Debian](https://docs.docker.com/engine/install/debian/), read 2026-10-19; `sudo` dropped because you are root in the container). It supports Debian 12 (bookworm) and 13. The Compose plugin gives you `docker compose` (Compose v2) — use that, not the old `docker-compose` command. Docker's page warns that ports published by Docker bypass `ufw`/`firewalld` rules, so do not rely on a container-level firewall to hide a published port.

Verify:

```bash
docker --version
docker compose version
docker run --rm hello-world
```

**Expected:** a Docker version line, a Compose version line, and `Hello from Docker!` from the test container ✅

---

## Troubleshooting

### Problem: Docker out of disk space on CT101

**Cause:** Unused Docker images accumulating

**Solutions:**
```bash
docker system prune -f        # Remove stopped containers + unused images + networks
docker volume prune -f        # ⚠️ Only if volumes are truly unused
df -h /var/lib/docker         # Check space
```


---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-6-core-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). This step's troubleshooting entries moved here from the phase README. |
