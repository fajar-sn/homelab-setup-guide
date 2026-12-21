# Step 2.8: Move Your Domain's DNS to Cloudflare

**Phase:** [Phase 2 — OPNsense Installation](README.md) · **Previous:** [Step 2.7: Remote Access via Tailscale (OPNsense Subnet Router)](07-remote-access-tailscale.md) · **Next:** [Step 2.9: Trusted Certificate for the OPNsense Web UI (Optional)](09-trusted-certificate-opnsense-web-ui.md)  
**Created:** 2026-09-27 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Move your domain name's "phone book entry" to Cloudflare. Later, this lets your server prove it owns the name and get padlock certificates.

> **Assumption:** You already own a domain from RumahWeb (you mentioned this).
> **Goal:** Point domain to Cloudflare DNS so it can manage your DNS records.
>
> **Do it early:** this step only needs a web browser and doesn't depend on the router. Nameserver changes take time to spread, so you can do it before Step 2.1 and let it settle while you install OPNsense. (Until 2026-12-18 this was Phase 3 Step 3.1.)

## 2.8.1: Log into RumahWeb

1. Go to **rumahweb.com** → **Login**
2. Navigate to **Domain Management** → select your domain
3. Under **Nameservers**, note the current nameserver IPs

## 2.8.2: Create Cloudflare Account

1. Go to **cloudflare.com** → **Sign up**
2. Enter your email + password
3. Confirm email
4. Select **Free Plan**

## 2.8.3: Add Domain to Cloudflare

1. In Cloudflare dashboard → **Add a domain**
2. Enter your domain name (e.g., `yourdomain.com`)
3. Cloudflare will scan existing DNS records (should find 0–3 from RumahWeb)
4. Cloudflare gives you 2 new nameservers:
   ```
   ns1.cloudflare.com
   ns3.cloudflare.com
   ```

## 2.8.4: Update Nameservers on RumahWeb

1. Return to **RumahWeb Domain Management**
2. Find **Nameserver settings**
3. Replace old nameservers with Cloudflare's:
   ```
   ns1.cloudflare.com
   ns3.cloudflare.com
   ```
4. **Save** (propagation takes 15 min–2 hours)

## 2.8.5: Verify in Cloudflare

1. Cloudflare dashboard → your domain
2. Wait for **Status: Active** (usually ~5 min)
3. You now control DNS for your domain ✅

**Why this matters:** Cloudflare now hosts your domain's DNS. Let's Encrypt certificates are issued through it with the DNS-01 challenge: for OPNsense in Step 2.9, for Proxmox in [Phase 4 Step 4.9](../phase-4-proxmox-installation/09-enable-https-certificate.md#step-49-enable-https-certificate-optional-but-recommended), and for Traefik in Phase 5. A Cloudflare Tunnel for public dev/staging URLs is **optional and not part of this build** — no phase sets it up (design doc §3).

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-2-opnsense-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
