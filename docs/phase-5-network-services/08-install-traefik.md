# Step 5.8: Install Traefik

**Phase:** [Phase 5 — Network Services](README.md) · **Previous:** [Step 5.7: Check That Every Device Uses OPNsense for DNS](07-check-that-every-device-uses.md) · **Next:** [Phase 5 checklist](README.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Hire the receptionist: Traefik receives every visit, sends it to the right app, and renews the padlock certificates on its own.

> **Goal:** Docker-native reverse proxy that auto-discovers services via container labels and handles SSL.
> **Why Traefik instead of Nginx Proxy Manager:** Services declare their own routing in `docker-compose.yml` labels. No GUI clicking required. Every route change is a code change — reviewable in Git and consistent with how real DevOps environments work. CNCF-listed, 50k+ GitHub stars.

## 5.8.1: Install Docker in Network Services Container

SSH into container 100:

```bash
ssh root@192.168.6.100
```

> Enable `nesting` and `keyctl` on CT100 first — see [Step 5.5.2](05-create-core-services-container.md#552-enable-nesting-and-keyctl-docker-needs-both).

Bring the container's packages up to date, then install Docker from Docker's official apt repository:

```bash
apt update && apt full-upgrade -y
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

## 5.8.2: Verify Docker Works

```bash
docker --version
docker compose version
docker run --rm hello-world
```

**Expected:** Container runs and prints "Hello from Docker!"

## 5.8.3: Create the shared proxy network

All services that Traefik proxies must be on the same Docker network:

```bash
docker network create proxy
```

## 5.8.4: Get your Cloudflare API Token

Traefik uses the Cloudflare DNS-01 challenge to get Let's Encrypt certificates for your internal `*.yourdomain.com` names (no port 80 exposure needed; see [Phase 2 Step 2.9](../phase-2-opnsense-installation/09-trusted-certificate-opnsense-web-ui.md#step-29-trusted-certificate-for-the-opnsense-web-ui-optional) for what that means).

Give Traefik its **own** token, separate from the OPNsense and Proxmox ones, so you can revoke each alone.

1. Open **API Tokens** in the Cloudflare dashboard and click **Create Token**, as in [Phase 4 Step 4.9.1](../phase-4-proxmox-installation/09-enable-https-certificate.md#491-create-a-scoped-cloudflare-api-token). Name it `traefik-acme`.
2. **Permissions:** **Zone → DNS → Edit** *and* **Zone → Zone → Read**. Traefik's ACME library (lego) needs Zone Read to look up your domain's Zone ID; the **Edit zone DNS** template alone gives only the first ([lego — Cloudflare](https://go-acme.github.io/lego/dns/cloudflare/)).
3. **Zone Resources:** Include → Specific zone → `yourdomain.com`
4. Click **Continue to summary** → **Create Token**
5. Copy the token — you will only see it once

Store it in Vaultwarden once deployed, and also in `/opt/traefik/.env` now.

## 5.8.5: Create Traefik directory and config files

```bash
mkdir -p /opt/traefik/letsencrypt /opt/traefik/config
cd /opt/traefik
touch letsencrypt/acme.json
chmod 600 letsencrypt/acme.json
```

Create `/opt/traefik/.env`:

```bash
cat > .env << 'EOF'
CLOUDFLARE_API_TOKEN=your_cloudflare_api_token_here
EOF

chmod 600 .env
```

Create `/opt/traefik/.env.example` (safe to commit — documents required variables without real values):

```bash
cat > .env.example << 'EOF'
# Cloudflare API token for Let's Encrypt DNS-01 challenge
# Generate at: Cloudflare Dashboard → API Tokens (Phase 5 Step 5.8.4)
# Required permissions: Zone → DNS → Edit and Zone → Zone → Read (scoped to your domain)
CLOUDFLARE_API_TOKEN=your_cloudflare_api_token_here
EOF
```

Create `/opt/traefik/docker-compose.yml`:

> ⚠️ **Two placeholders to replace in this file** — the check in [5.8.6](#586-start-traefik) catches any you miss:
> - `you@example.com` → your real email (the Let's Encrypt account's contact address; Let's Encrypt no longer sends expiry emails, see [Phase 4 Step 4.9.3](../phase-4-proxmox-installation/09-enable-https-certificate.md#493-register-the-lets-encrypt-account)).
> - `yourdomain.com` → your actual domain. Left as is, Traefik asks for a certificate for `traefik.yourdomain.com`, a zone your Cloudflare token does not cover, and the challenge fails (see Troubleshooting).

```bash
cat > docker-compose.yml << 'EOF'
services:
  traefik:
    # Pinned to an exact release. Latest release when written: v3.8.3 (checked 2026-12-20, github.com/traefik/traefik/releases)
    image: traefik:v3.8.3
    container_name: traefik
    restart: unless-stopped
    command:
      - "--api.dashboard=true"
      - "--api.insecure=false"
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--providers.file.directory=/config"
      - "--providers.file.watch=true"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.web.http.redirections.entrypoint.to=websecure"
      - "--entrypoints.web.http.redirections.entrypoint.scheme=https"
      - "--entrypoints.websecure.address=:443"
      - "--certificatesresolvers.cloudflare.acme.dnschallenge=true"
      - "--certificatesresolvers.cloudflare.acme.dnschallenge.provider=cloudflare"
      # Ask public resolvers, not OPNsense, which zone the challenge name is in (see the note below)
      - "--certificatesresolvers.cloudflare.acme.dnschallenge.resolvers=1.1.1.1:53,1.0.0.1:53"
      - "--certificatesresolvers.cloudflare.acme.email=you@example.com"
      - "--certificatesresolvers.cloudflare.acme.storage=/letsencrypt/acme.json"
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./letsencrypt:/letsencrypt
      - ./config:/config
    environment:
      - CF_DNS_API_TOKEN=${CLOUDFLARE_API_TOKEN}
    networks:
      - proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.dashboard.rule=Host(`traefik.yourdomain.com`)"
      - "traefik.http.routers.dashboard.entrypoints=websecure"
      - "traefik.http.routers.dashboard.tls.certresolver=cloudflare"
      - "traefik.http.routers.dashboard.service=api@internal"
      # Restrict dashboard to your own networks (LAN 192.168.5.0/24 and the server subnet 192.168.6.0/24)
      # Do not add the IoT subnet to this list: IoT devices must not reach admin dashboards (design doc §12)
      - "traefik.http.routers.dashboard.middlewares=lan-only"
      - "traefik.http.middlewares.lan-only.ipallowlist.sourcerange=192.168.5.0/24,192.168.6.0/24"

networks:
  proxy:
    external: true
EOF
```

> **Why the `dnschallenge.resolvers` line:** before placing the challenge record, Traefik asks DNS which zone `_acme-challenge.traefik.yourdomain.com` belongs to (an SOA query). By default it asks CT100's resolver — OPNsense's Unbound — and on this build Unbound answered `SERVFAIL` while `1.1.1.1` answered correctly with the Cloudflare zone (tested 2026-12-20 with `dig`, see Troubleshooting). The option is Traefik's `acme.dnsChallenge.resolvers`, "DNS servers to resolve the FQDN authority" ([Traefik — ACME reference](https://doc.traefik.io/traefik/reference/install-configuration/tls/certificate-resolvers/acme/)). It only changes this lookup; everything else on CT100 still uses OPNsense. Why Unbound fails this query is **not confirmed**.

## 5.8.5b: Create initial services.yml (file provider config)

This file defines routes for services running on CT101. Traefik watches it and hot-reloads on every save — no restart needed.

```bash
cat > /opt/traefik/config/services.yml << 'EOF'
# Traefik file provider — cross-host routes for CT101 services
# Add a router + service block for each new service
# Changes here take effect immediately (watch=true)
EOF
```

> **Why a file instead of Docker labels?** Traefik's Docker provider can only discover containers on the **same Docker daemon** it's connected to. CT101 is a separate host with its own Docker daemon. Labels on CT101 containers are invisible to Traefik on CT100. The file provider is the correct approach for cross-host routing.

## 5.8.6: Start Traefik

First check that no placeholder is left. This must print **nothing**:

```bash
cd /opt/traefik
grep -rn -e 'yourdomain.com' -e 'you@example.com' docker-compose.yml config/
```

If it prints lines, replace them (put your own domain and email in place of `example.net` and `you@yourmail.com`), then run the check again:

```bash
sed -i -e 's/yourdomain\.com/example.net/g' -e 's/you@example\.com/you@yourmail.com/g' docker-compose.yml config/services.yml
```

Then start Traefik:

```bash
docker compose up -d
docker logs traefik
```

**Expected in logs (within 60 seconds):**
```
time="..." level=info msg="Configuration loaded from flags."
time="..." level=info msg="Starting provider aggregator"
```

No errors = Traefik is running. Certificate issuance happens automatically when the first service with a cert resolver is deployed in Phase 6.

## 5.8.7: Verify Traefik is listening

```bash
ss -tlnp | grep -E '80|443'
# Expected: 0.0.0.0:80 and 0.0.0.0:443 both listening
```

## 5.8.8: How to add a new service to Traefik (reference)

Services on CT101 run on a **different Docker daemon** — Traefik cannot read their container labels. Routes are files in `/opt/traefik/config/` on CT100: Traefik loads every file in that folder (`--providers.file.directory=/config`) and hot-reloads on every change — no restart required.

To route a new service, create one file per service, `/opt/traefik/config/SERVICE_NAME.yml`:

```yaml
http:
  routers:
    SERVICE_NAME:
      rule: "Host(`SERVICE_NAME.yourdomain.com`)"
      entryPoints: [websecure]
      tls:
        certResolver: cloudflare
      service: SERVICE_NAME-svc

  services:
    SERVICE_NAME-svc:
      loadBalancer:
        servers:
          - url: "http://192.168.6.101:PORT"
```

**Rules:**
- `SERVICE_NAME` must be unique across all routers and services, in all files
- `PORT` is the host port CT101 exposes (e.g. `8080` for Vaultwarden)
- The CT101 `docker-compose.yml` needs **no labels** and **no proxy network** — the service just needs to be accessible on `192.168.6.101:PORT`
- Each Phase 6 service step ends with its own "Route via Traefik" sub-step; Phase 6 Step 6.11 checks them all

✅ Traefik is running and ready. Add one route file per service in `config/` on CT100 — they go live immediately.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-5-network-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
