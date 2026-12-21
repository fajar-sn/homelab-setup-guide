# Step 6.2: Install Portainer (Docker Management UI)

**Phase:** [Phase 6 — Core Services](README.md) · **Previous:** [Step 6.1: Install Docker in Core Services Container](01-install-docker-core-services-container.md) · **Next:** [Step 6.3: Set Up Vaultwarden (Password Manager)](03-vaultwarden.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Add Portainer, a control panel in your browser that shows every app box and whether it is running.

> **Goal:** Web UI to manage Docker containers across all services. Access at port 9000.

SSH into container 101:

```bash
ssh root@192.168.6.101
```

Create Portainer directory and compose file:

```bash
mkdir -p /opt/portainer
cd /opt/portainer

cat > docker-compose.yml << 'EOF'
services:
  portainer:
    # Pinned. Latest release when written: 2.45.6 (checked 2026-12-21, Portainer's in-app update notice; github.com/portainer/portainer/releases)
    image: portainer/portainer-ce:2.45.6
    container_name: portainer
    restart: always
    ports:
      - "9000:9000"
      - "9443:9443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/data
    networks:
      - portainer-network

networks:
  portainer-network:
    driver: bridge
EOF
```

Start Portainer:

```bash
docker compose up -d
```

Access from laptop:
```
http://192.168.6.101:9000
```

**First-time setup:**
1. Get the one-time **setup token** from the log. Portainer 2.43 / 2.39.4 and newer ask for it before they let anyone create the first admin, so nobody else on the network can claim the instance first ([Portainer FAQ](https://docs.portainer.io/faqs/installing/setup-token)):
   ```bash
   docker logs portainer 2>&1 | grep setup_token=
   ```
2. Set admin username + password (min 12 chars), paste the value after `setup_token=` into **Setup token**, click **Create user**. Do this within **5 minutes** of the container starting (same FAQ); if you miss it, see Troubleshooting.
3. **Set up Edge Compute** screen → leave the toggle off → **Skip**. Edge Compute is for managing Docker hosts Portainer cannot reach directly (remote sites, behind NAT); CT101 is local, so you don't need it.
4. Choose **Get Started** (local Docker environment)
5. You'll see all running containers on CT101 ✅

## 6.2.1: Route via Traefik (`portainer.yourdomain.com`)

> 💬 **In plain words:** Tell the receptionist (Traefik) which room Portainer is in, so you can open it as `https://portainer.yourdomain.com`.

1. **DNS:** OPNsense web UI (`https://router.yourdomain.com`) → **Services** → **Unbound DNS** → **Overrides** → add **Host** `portainer`, **Domain** `yourdomain.com`, **Type** `A`, **IP** `192.168.6.100` (Traefik on CT100, not CT101), **Description** `Portainer via Traefik` → **Save** → **Apply**.
2. **Route:** on CT100, give the service its own file. Traefik loads every file in `/opt/traefik/config/` (`--providers.file.directory=/config`, Phase 5 Step 5.8.5) and reloads on save, so no restart is needed:
```bash
ssh root@192.168.6.100
cat > /opt/traefik/config/portainer.yml << 'EOF'
http:
  routers:
    portainer:
      rule: "Host(`portainer.yourdomain.com`)"
      entryPoints: [websecure]
      tls:
        certResolver: cloudflare
      service: portainer-svc
  services:
    portainer-svc:
      loadBalancer:
        servers:
          - url: "http://192.168.6.101:9000"
EOF
sed -i 's/yourdomain\.com/example.net/g' /opt/traefik/config/portainer.yml   # put your real domain in place of example.net
```
3. **Check:** open `https://portainer.yourdomain.com` on your laptop → Portainer loads with a padlock ✅. The first load can take a little longer while Traefik gets the certificate. If it fails: `docker logs traefik 2>&1 | tail -20` on CT100, and see Troubleshooting → "502 Bad Gateway".
4. **Applying changes:** you never need to restart Traefik for this file. It reloads on save; watch it with `docker logs -f traefik` (Ctrl+C to stop). A failed certificate is retried after a delay; to retry right away after a fix, run `cd /opt/traefik && docker compose up -d --force-recreate`. Only edits to `/opt/traefik/docker-compose.yml` or `.env` need that recreate (`docker restart` keeps the old `.env` values).

---

## Troubleshooting

### Problem: Portainer asks for a setup token, or says the instance timed out

**Cause:** New Portainer instances (2.43 / 2.39.4 and newer) require a one-time setup token from the server log, and the first admin must be created within 5 minutes of startup ([Portainer FAQ](https://docs.portainer.io/faqs/installing/setup-token)).

**Fix:**
```bash
docker logs portainer 2>&1 | grep setup_token=   # copy the value into "Setup token"
```
If the 5 minutes have passed, restart the container and finish the form right away (not confirmed against Portainer's timeout FAQ — verify if it still fails):
```bash
docker restart portainer
docker logs portainer 2>&1 | grep setup_token=
```
Do not use `--no-setup-token` here: the FAQ says it is only for a network you fully control, and your LAN has other devices on it.


---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-6-core-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). This step's troubleshooting entries moved here from the phase README. |
