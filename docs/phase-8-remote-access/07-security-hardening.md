# Step 8.7: Security Hardening

**Phase:** [Phase 8 — Remote Access via Tailscale](README.md) · **Previous:** [Step 8.6: Test Remote Access](06-test-remote-access.md) · **Next:** [Phase 8 checklist](README.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Lock things down: decide who may reach what, and make sure the tunnel comes back on its own after a power cut.

## 8.7.1: Understand What is Exposed

Nothing is publicly accessible. Verify:

| Attack surface | Status |
|---|---|
| Open inbound ports on OPNsense | ❌ None (no port forwarding added) |
| Public DNS records for `*.yourdomain.com` | ❌ None (Cloudflare has no A records for internal services) |
| Tailscale access | ✅ Requires account login on an approved device |
| Tailscale relay traffic | ✅ End-to-end WireGuard encrypted; Tailscale servers cannot decrypt it |

## 8.7.2: Verify OPNsense's Tailscale Service Survives Reboots

The `os-tailscale` plugin starts automatically with OPNsense — no separate service to enable. After any OPNsense reboot, confirm:

1. **VPN → Tailscale → Status → General** → `BackendState: Running`
2. **https://login.tailscale.com/admin/machines** → OPNsense shows **Connected**

## 8.7.3: Access Control Lists (ACLs) — Baseline

By default, all devices on your Tailscale account can reach all other devices. Tailscale's access rules "deny access by default" and the only action is `accept` ([policy syntax](https://tailscale.com/kb/1337/policy-syntax)), so once you save rules, anything not listed is blocked. This baseline gives you full access and gives family members only **DNS** and the **web proxy (Traefik)**; the admin pages of OPNsense and Proxmox stay owner-only.

1. Admin console → **https://login.tailscale.com/admin/acls**
2. Copy the current policy somewhere safe (so you can revert), then replace it with the policy below. It adapts Tailscale's own group-based sample ([ACL samples](https://tailscale.com/kb/1192/acl-samples)) and uses the `hosts` and CIDR/port destination forms from the [policy syntax page](https://tailscale.com/kb/1337/policy-syntax). **Replace the email addresses and the two IPs with yours — these are placeholders:**

```json
{
  "groups": {
    "group:owner":  ["owner@example.com"],
    "group:family": ["family@example.com"]
  },
  "hosts": {
    "opnsense-lan": "192.168.5.1",
    "traefik":      "192.168.6.100"
  },
  "acls": [
    {
      "action": "accept",
      "src": ["group:owner"],
      "dst": ["*:*"]
    },
    {
      "action": "accept",
      "src": ["group:family"],
      "dst": ["opnsense-lan:53", "traefik:80,443"]
    }
  ]
}
```

**What it means**
- **`group:owner`** reaches everything, including OPNsense (`https://router.yourdomain.com`) and Proxmox (`https://homelab.yourdomain.com`, port 8006).
- **`group:family`** reaches only OPNsense's DNS (port 53 — the Global nameserver from [Step 8.3](03-configure-dns-tailscale-admin.md#step-83-configure-dns-in-tailscale-admin) needs it) and Traefik on ports 80/443. Every web service you share is behind that one address.
- Leaving out `proto` allows both TCP and UDP, which DNS needs.
- Because all services share Traefik's IP and port, ACLs **cannot** separate one service from another. To keep a family member out of a specific service, restrict that service's router in Traefik, or do not give them an account.
- No tags are used: the destinations are subnet-routed addresses behind OPNsense (advertised in [Phase 2 Step 2.7.6](../phase-2-opnsense-installation/07-remote-access-tailscale.md#276-advertise-the-lan-route)), not tagged Tailscale devices.

**Test it** — from a family member's device on mobile data:
```bash
nc -vz 192.168.6.100 443      # should connect
nc -vz 192.168.6.10 8006      # Proxmox admin — should fail
nc -vz 192.168.5.1 443        # OPNsense admin — should fail
```
and from your own device all three should connect. Keep a way into the admin pages that does not depend on Tailscale (a wired laptop on the LAN) in case a rule is wrong.

## 8.7.4: Tailscale Free Tier Limits

Check current limits at **https://tailscale.com/pricing** before relying on a specific number here — plan tiers change over time and this guide can't guarantee it's current.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-8-remote-access.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
