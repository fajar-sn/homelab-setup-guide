# Step 8.5: Test Family Access

**Phase:** [Phase 8 — Remote Access via Tailscale](README.md) · **Previous:** [Step 8.4: Confirm Tailscale on Your Devices](04-confirm-tailscale-devices.md) · **Next:** [Step 8.6: Test Remote Access](06-test-remote-access.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Ask a family member to open one of your services from their own phone, to prove their invite works.

Family members should already be invited and connected — that's [Phase 2 Step 2.7.8](../phase-2-opnsense-installation/07-remote-access-tailscale.md#278-invite-family-members-optional-do-this-now-too), done before any of these services even existed. This step just confirms real services are now reachable for them too, and covers what to do if you skipped Step 2.7.8 until now.

## 8.5.1: If You Haven't Invited Them Yet

Go to [Phase 2 Step 2.7.8](../phase-2-opnsense-installation/07-remote-access-tailscale.md#278-invite-family-members-optional-do-this-now-too) and do that first — invite/share, their device approved, route accepted. Come back here once `ping 192.168.5.1` succeeds from their device.

## 8.5.2: Test a Real Service From Their Device

Have them try, from **outside your home Wi-Fi** (mobile data):
```
http://vault.yourdomain.com
```
If DNS doesn't resolve for them, fall back to the raw LAN IP (e.g. `http://192.168.6.100`) to confirm subnet routing itself still works, then troubleshoot DNS separately (see Troubleshooting below) — DNS config ([Step 8.3](03-configure-dns-tailscale-admin.md#step-83-configure-dns-in-tailscale-admin)) was configured after they were invited, so it's worth double-checking it reached them.

> **Access control note:** by default, every member of your tailnet can reach every other device on it — including OPNsense's admin UI and Proxmox's admin UI, not just the LAN services you meant to share. This guide's baseline is to restrict family members to DNS and the web proxy only: apply the ACL in [Step 8.7.3](07-security-hardening.md#873-access-control-lists-acls--baseline) before you invite anyone.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-8-remote-access.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
