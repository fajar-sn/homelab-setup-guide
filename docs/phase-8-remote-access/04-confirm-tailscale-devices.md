# Step 8.4: Confirm Tailscale on Your Devices

**Phase:** [Phase 8 — Remote Access via Tailscale](README.md) · **Previous:** [Step 8.3: Configure DNS in Tailscale Admin](03-configure-dns-tailscale-admin.md) · **Next:** [Step 8.5: Test Family Access](05-test-family-access.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Check that every device you use away from home has the Tailscale app and is signed in.

The app was installed on your own devices in [Phase 2 Step 2.7.7](../phase-2-opnsense-installation/07-remote-access-tailscale.md#277-install-tailscale-on-your-devices-and-test) (Windows, macOS, Linux, Android, iPhone — with the one extra command Linux needs to accept the subnet routes). For any device you've added since, follow that step.

**Check:** **https://login.tailscale.com/admin/machines** lists each of your devices as **Connected**, all under your own account.

> **Mobile note:** Tailscale uses the device's VPN slot. Only one VPN can be active at a time. When Tailscale is on, your homelab is reachable. Regular internet browsing still works normally through Tailscale (it's not a full tunnel by default — only LAN traffic goes through the subnet).

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-8-remote-access.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
