# Step 2.5: Configure WAN

**Phase:** [Phase 2 — OPNsense Installation](README.md) · **Previous:** [Step 2.4: First Login & Setup Wizard](04-first-login-setup-wizard.md) · **Next:** [Step 2.6: Configure LAN & DHCP](06-configure-lan-dhcp.md)  
**Created:** 2026-09-27 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Connect the street side to your internet provider's box so the guard can reach the outside world.

1. **Interfaces → WAN**
2. Confirm **IPv4 Configuration Type: DHCP**
3. Under **Status → Interfaces**, confirm WAN shows an IP in the `192.168.100.x` range (or whatever range your ONT hands out)

> If the ONT is in router mode (not bridge mode) you'll get a private/CGNAT address here — that's expected and matches this guide's architecture (IndiHome CGNAT, no public IP). No port-forwarding will work from this WAN IP; that's why this guide uses Tailscale (an outbound-only mesh) instead of inbound port-forwards. A Cloudflare Tunnel is another outbound-only option, but it is optional and not part of this build.

> **VPN alternative to Tailscale:** OPNsense ships with OpenVPN, IPsec, and WireGuard built into core (no plugin required) under the **VPN** menu. A self-hosted OpenVPN/WireGuard server still needs an inbound-reachable endpoint, which the IndiHome CGNAT WAN above doesn't provide — that's the actual reason this guide uses Tailscale in [Phase 8 — Remote Access](../phase-8-remote-access/README.md) instead of a self-hosted VPN, not a limitation of OPNsense itself. Source: [OPNsense — Virtual Private Networking](https://docs.opnsense.org/manual/vpnet.html).

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-2-opnsense-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
