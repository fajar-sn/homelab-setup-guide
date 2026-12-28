# Step 8.2: Confirm the Subnet Router Is Active

**Phase:** [Phase 8 — Remote Access via Tailscale](README.md) · **Previous:** [Step 8.1: Confirm Your Tailscale Account](01-confirm-tailscale-account.md) · **Next:** [Step 8.3: Configure DNS in Tailscale Admin](03-configure-dns-tailscale-admin.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Check that the router from Phase 2 is still on duty and still lets tunnel members into your home networks.

OPNsense is already doing the subnet-router work from Phase 2. Before moving on, confirm it's still healthy rather than redoing it:

1. OPNsense: **VPN → Tailscale → Status → General** → `BackendState` should read `Running`
2. OPNsense: **VPN → Tailscale → Settings** → **Advertised Routes** lists `192.168.5.0/24` and `192.168.6.0/24`
3. **https://login.tailscale.com/admin/machines** → find the OPNsense machine → should show **Connected** and **Subnets: 192.168.5.0/24, 192.168.6.0/24**
4. Same row → confirm it shows a **No expiry** badge (this was set in Phase 2 Step 2.7's key-expiry note). If it doesn't: **`...`** → **Disable key expiry** → confirm. Without this, the subnet route disappears every 180 days until someone re-authenticates OPNsense in person.

If any of these don't match, go back to [Phase 2 Step 2.7](../phase-2-opnsense-installation/07-remote-access-tailscale.md#step-27-remote-access-via-tailscale-opnsense-subnet-router) rather than reinstalling Tailscale elsewhere.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-8-remote-access.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
