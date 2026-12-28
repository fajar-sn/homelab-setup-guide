# Step 6.11: Check All Traefik Routes

**Phase:** [Phase 6 — Core Services](README.md) · **Previous:** [Step 6.10: Set Up Obsidian in the Browser (Notes Web UI)](10-obsidian-browser.md) · **Next:** [Step 6.12: Test DNS & Access Services](12-test-dns-access-services.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Check that the receptionist (Traefik) knows where every app lives.

> **Goal:** Confirm the HTTPS routes added in each service step all work. Each route lives in its own file in `/opt/traefik/config/` on CT100.
> **Why file provider, not labels:** Traefik runs on CT100 and reads only its own Docker daemon. Labels on CT101 containers are on a completely separate Docker daemon — invisible to Traefik. The file provider (a YAML config file on disk) is the correct approach for cross-host routing.

## 6.11.1: Check every route file is there

> 🖥️ **Run on:** **CT100 `network-svc`** shell (`ssh root@192.168.6.100`, prompt `root@network-svc`).

Each service step above added its own route file. On CT100:

```bash
ssh root@192.168.6.100
ls /opt/traefik/config/
# Expected: immich.yml memos.yml obsidian.yml pdf.yml portainer.yml services.yml status.yml syncthing.yml vault.yml
grep -rn 'yourdomain.com' /opt/traefik/config/   # must print nothing
```

> **Followed an older version of this guide?** It put all routes in one `services.yml`. Do not keep the same router in both places: delete the old blocks from `services.yml` (leave the comment-only file from Phase 5) or skip the per-service files. A router defined twice is a conflict; what Traefik then does was not checked for this guide.

## 6.11.2: Verify routes are active

> 🖥️ **Run on:** **CT100 `network-svc`** shell (`ssh root@192.168.6.100`, prompt `root@network-svc`).

Check that Traefik picked up the new config without errors:

```bash
docker logs traefik 2>&1 | tail -20
# Look for: "Configuration loaded" or "Adding route"
# No errors = file was parsed correctly
```

## 6.11.3: Verify all routers appear in Traefik dashboard

> 🖥️ **Run on:** **your laptop's browser**.

From your laptop browser:
```
https://traefik.yourdomain.com
```

**Expected:** Traefik dashboard → **HTTP** → **Routers** → shows `vault`, `portainer`, `immich`, `pdf`, `status`, `syncthing`, `memos`, `obsidian` → all green

If a router is missing or red: check that service's file in `/opt/traefik/config/`. YAML indentation. YAML requires exactly 2 spaces per indentation level — no tabs. Fix and re-save; Traefik will reload within seconds.

## 6.11.4: How to add a future service

> 🖥️ **Run on:** **OPNsense web UI**, then **CT100 `network-svc`** shell (`ssh root@192.168.6.100`, prompt `root@network-svc`).

Repeat the "Route via Traefik" sub-step (for example [6.2.1](02-install-portainer.md#621-route-via-traefik-portaineryourdomaincom)) with the new name and port: an OPNsense override to `192.168.6.100`, then `/opt/traefik/config/NEW-NAME.yml` on CT100 with a router and service whose names are unique across all files.

The CT101 `docker-compose.yml` for the new service needs **no Traefik labels and no proxy network** — the service just needs to listen on `192.168.6.101:PORT`.

---

## Troubleshooting

### Problem: Traefik shows 502 Bad Gateway for a service URL

**Cause:** Service not running on CT101, wrong port in the service's route file, or a YAML syntax error in it

**Solutions:**
```bash
# 1. Verify the service is running on CT101
ssh root@192.168.6.101
docker ps | grep SERVICE_NAME

# 2. Test direct access (bypassing Traefik entirely)
curl http://192.168.6.101:PORT
# If this fails: the service itself is down, not a Traefik issue

# 3. Check the route file on CT100 has the correct port
ssh root@192.168.6.100
grep -rn -A3 'SERVICE_NAME' /opt/traefik/config/

# 4. Check Traefik picked up the config (no YAML parse errors)
docker logs traefik 2>&1 | tail -30 | grep -i "error\|warn"

# 5. Validate YAML syntax
python3 -c "import yaml; yaml.safe_load(open('/opt/traefik/config/SERVICE_NAME.yml'))"
# No output = valid YAML
```

### Problem: `*.yourdomain.com` URL loads but shows wrong service

**Cause:** OPNsense host override pointing to wrong IP, or Traefik label has wrong router name/hostname

**Solutions:**
1. `nslookup vault.yourdomain.com` → verify it returns `192.168.6.100` (Traefik host, not CT101 directly)
2. Check Traefik dashboard → **HTTP** → **Routers** → verify `vault` router rule shows `Host(\`vault.yourdomain.com\`)`
3. Check the route file on CT100: `cat /opt/traefik/config/vault.yml`
4. In OPNsense → Services → Unbound DNS → Overrides → all service entries should have Domain = `yourdomain.com` and IP = `192.168.6.100`


---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-6-core-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). This step's troubleshooting entries moved here from the phase README. |
