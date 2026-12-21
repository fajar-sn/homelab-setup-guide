# Step 2.9: Trusted Certificate for the OPNsense Web UI (Optional)

**Phase:** [Phase 2 — OPNsense Installation](README.md) · **Previous:** [Step 2.8: Move Your Domain's DNS to Cloudflare](08-move-domain-s-dns-cloudflare.md) · **Next:** [Step 2.10: SSH Access to OPNsense (Optional)](10-ssh-access-opnsense.md)  
**Created:** 2026-09-27 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Give the router's web page an official ID badge, so your browser shows a padlock instead of a scary warning.

> **Goal:** open OPNsense at `https://router.yourdomain.com` with no browser warning, using a Let's Encrypt certificate that renews itself.
>
> **Optional:** skipping this step is fine. FUTO's guide leaves the router's web UI on its self-signed certificate and calls that fine on a local network; the connection is still encrypted, you just click through the warning. Nothing later in this guide depends on this step.
>
> **Needs:** [Step 2.8](08-move-domain-s-dns-cloudflare.md#step-28-move-your-domains-dns-to-cloudflare) done (domain **Active** on Cloudflare).

**Certificates in plain language** (skip this if you already know what a certificate is; Phase 4 points back here):

*A story first.* You type `https://router.yourdomain.com` on your laptop. Before the login page appears, your browser asks the router: "prove you really are `router.yourdomain.com`." The router shows its **certificate**, a kind of digital ID card. The browser looks at who issued the card:

- **Right after installation, the router made its own card** (a *self-signed* certificate). It's like a visitor showing an ID card they printed at home: the browser can't tell it apart from a fake, so it shows "This Connection Is Not Private". The connection is still encrypted, so nobody can read what's sent. The browser just can't confirm *who* is on the other end.
- **After this step, the card comes from Let's Encrypt**, an issuer every browser already trusts. It's like a passport from a government office: the browser checks the signature, sees the name matches the address you typed, and shows the padlock with no warning.

*The words you'll see:*

| Term | What it means |
|---|---|
| **HTTPS** / the padlock | The web page travels encrypted between the device and your browser. |
| **SSL / TLS** | The encryption behind HTTPS. *SSL* is the old name that people still use; the protocol actually used today is *TLS*. "SSL certificate" and "TLS certificate" mean the same thing. |
| **Certificate** | The digital ID card. It holds a **name** (`router.yourdomain.com`), an **expiry date**, a public key used to set up the encryption, and the **signature** of whoever issued it. |
| **Certificate Authority (CA)** | An organization that browsers trust to issue certificates, like a passport office. |
| **Let's Encrypt** | A free CA run by a nonprofit, the Internet Security Research Group. Its certificates last **90 days** by default, so renewing must be automatic ([Let's Encrypt — FAQ](https://letsencrypt.org/docs/faq/)). |
| **ACME** | The standard way a machine asks a CA for a certificate with no human involved: request, prove, receive, and later renew ([Let's Encrypt — How It Works](https://letsencrypt.org/how-it-works/)). Think of it as an online renewal form instead of queuing at the office. |
| **ACME client** | The program that fills in that form for you. On OPNsense it's the ACME client plugin; on Proxmox (Phase 4) it's built into `pvenode`. |
| **DNS-01 challenge** | How you prove you own the domain. Let's Encrypt gives your machine a code, the machine publishes it as a temporary DNS record at `_acme-challenge.router.yourdomain.com`, and Let's Encrypt looks it up ([Let's Encrypt — Challenge Types](https://letsencrypt.org/docs/challenge-types/)). Only the domain's owner can edit its DNS, so a matching record is the proof. It's like proving you own a house by putting a sign with a given code in its front yard. |
| **Cloudflare API token** | A limited key that lets the machine create that DNS record at Cloudflare automatically, without your Cloudflare password. |

*Why this matters for your setup:*

- **Behind CGNAT this still works.** Let's Encrypt only checks the public DNS record at Cloudflare. It never connects to your house, so no port has to be open.
- **The certificate names a hostname, not an IP address.** That's why `https://router.yourdomain.com` gets the padlock, while `https://192.168.5.1` still shows a warning: the name on the card doesn't match what you typed. Let's Encrypt can't issue certificates for private addresses like `192.168.5.1`.
- **Renewal is automatic, but nobody warns you if it fails.** Step 2.9.10 says how to check it now and then.

**How it works:** the same way as the Proxmox certificate in [Phase 4 Step 4.9](../phase-4-proxmox-installation/09-enable-https-certificate.md#step-49-enable-https-certificate-optional-but-recommended). OPNsense's ACME client plugin proves you own the domain with the **DNS-01** challenge, by creating a temporary TXT record through Cloudflare's API. No inbound port is opened, so CGNAT doesn't matter. The web UI already runs on port 443, so no port redirect is needed.

> **Trade-offs:**
> 1. **The Cloudflare token lives on the router.** Anyone with root on OPNsense can use it to change your domain's DNS records. Give OPNsense its **own** token, not the one Proxmox uses later, so you can revoke either one alone, and scope it to one zone.
> 2. **The hostname becomes public.** Publicly trusted certificates are listed in public Certificate Transparency logs, so `router.yourdomain.com` becomes visible to anyone searching them. The private IP is not in the certificate.

> **Who can reach it:** the Tailscale ACL in [Phase 8 Step 8.7.3](../phase-8-remote-access/07-security-hardening.md#873-access-control-lists-acls--baseline) gives family devices only `192.168.5.1:53` (DNS). A name and a certificate don't change that: the web UI stays owner-only.

> **Sources:** OPNsense's documentation site has no page for the ACME client plugin. The menu paths and field labels below come from the plugin's source code ([opnsense/plugins — acme-client](https://github.com/opnsense/plugins/tree/master/security/acme-client), version 4.18). Labels marked *(unconfirmed)* were not found verbatim there, so check them on your screen.

## 2.9.1: Check That the Name Resolves

The wizard in Step 2.4.2 set the hostname to `router` and the domain to `yourdomain.com`. If you picked another hostname, use yours everywhere below.

From a laptop on the LAN:

```bash
nslookup router.yourdomain.com 192.168.5.1
```

- **Returns `192.168.5.1`** (possibly with other OPNsense addresses such as `192.168.6.1`): nothing to add. Unbound creates records for the router's own name unless **System A/AAAA records** is checked under **Services → Unbound DNS → General**; checking that option *stops* them ([OPNsense — Unbound DNS](https://docs.opnsense.org/manual/unbound.html)). Every address it returns is OPNsense, so any of them works.
- **Returns nothing (`NXDOMAIN`):** add a host override: **Services → Unbound DNS → Overrides** → add a host override with **Host** `router`, **Domain** `yourdomain.com`, **Type** `A`, **IP** `192.168.5.1`, **Description** `OPNsense web UI` → Save → Apply. Run `nslookup` again.

## 2.9.2: Create a Cloudflare API Token for OPNsense

Follow Cloudflare's [Create API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) steps:

1. Cloudflare dashboard → API tokens page:
   - **Settings layout:** profile icon → **Settings** → **User settings** → **API credentials** → **API tokens**
   - **Classic layout:** **My Profile** → **API Tokens**
2. **Create token** → **Token name:** `opnsense-acme-router`
3. Start from the **Edit zone DNS** template, and make sure the permissions are:
   - **Zone** → **DNS** → **Edit**
   - **Zone** → **Zone** → **Read** (add it if the template doesn't include it: the plugin's help text says the token needs "Read" on Zone.Zone and "Edit" on Zone.DNS)
4. **Zone Resources:** **Include** → **Specific zone** → `yourdomain.com`
5. **Client IP address filtering:** leave empty (your CGNAT public IP is shared and can change). **Token expiration:** **No expiration** is simplest; if you set one, renewals fail silently once it expires.
6. **Continue to summary** → **Create token** → copy the token now (Cloudflare shows it only once) into your password manager.
7. Copy the **Zone ID** and **Account ID**: **Domains** → `yourdomain.com` → **Overview** → **API** section, copy button next to each ([Find account and zone IDs](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/)).

## 2.9.3: Install the ACME Client Plugin

**System → Firmware → Plugins** → find **os-acme-client** → **Install**. (The plugin's source names it `acme-client`; OPNsense plugin packages carry the `os-` prefix, as `os-tailscale` does in Step 2.7.) Reload the page when it finishes; a new **Services → ACME Client** menu appears.

## 2.9.4: Enable the Plugin

**Services → ACME Client → Settings**:
- **Enable Plugin:** checked
- **Auto Renewal:** checked (adds the cron job that renews certificates)

Save / Apply.

## 2.9.5: Add the Let's Encrypt Account

**Services → ACME Client → Accounts** → add:

| Field | Value |
|---|---|
| **Enabled** | checked |
| **Name** | `letsencrypt` |
| **E-Mail Address** | your email (optional; Let's Encrypt no longer sends expiry emails, see Step 2.9.10) |
| **ACME CA** | **Let's Encrypt [default]** |

Save. The form warns that the settings below its note must not be changed after the account is registered, so pick the CA now. To test without touching production rate limits, you can create a second account with **ACME CA** = **Let's Encrypt Test CA** (staging; browsers won't trust its certificates).

## 2.9.6: Add the Cloudflare Challenge Type

**Services → ACME Client → Challenge Types** → add:

| Field | Value |
|---|---|
| **Enabled** | checked |
| **Name** | `cloudflare-dns` |
| **Challenge Type** | **DNS-01** |
| **DNS Service** | **CloudFlare.com** |
| **CF Account ID** | your Account ID (Step 2.9.2) |
| **CF API Token** | the token from Step 2.9.2 |
| **CF Zone ID (Optional)** | your Zone ID: it limits this challenge type to your one domain |
| **DNS Sleep Time** | `120` (**required with this guide's blocklists**, see below) |

Leave **E-Mail** and **Key** empty: they are for Cloudflare's global API key, which you are not using. Save.

> **Why DNS Sleep Time must be set:** with it empty, acme.sh checks that the TXT record is live by asking public DNS-over-HTTPS resolvers (`cloudflare-dns.com`, `dns.google`, `doh.pub`, `dns.alidns.com`). The **DoH/VPN/TOR/Proxy Bypass** blocklist from Step 2.6.4 (Entry 3) answers those names with `0.0.0.0` on purpose, so the check fails with `Error checking DNS` and the certificate shows "validation failed". Setting a sleep time makes acme.sh wait that many seconds and skip the check ([acme.sh source](https://github.com/acmesh-official/acme.sh/blob/master/acme.sh): the check only runs when `Le_DNSSleep` is empty). Don't allowlist those resolvers instead: that reopens the DoH bypass for every device on the network.

## 2.9.7: Add an Automation That Restarts the Web UI

The web UI only picks up a renewed certificate after it restarts.

**Services → ACME Client → Automations** → add:
- **Enabled:** checked
- **Name:** `restart-webui`
- **Run Command:** **Restart OPNsense Web UI** *(unconfirmed)*

Save.

## 2.9.8: Add and Issue the Certificate

**Services → ACME Client → Certificates** → add:

| Field | Value |
|---|---|
| **Enabled** | checked |
| **Common Name** | `router.yourdomain.com` |
| **Description** | `OPNsense web UI` |
| **Alt Names** | empty |
| **ACME Account** | `letsencrypt` |
| **Challenge Type** | `cloudflare-dns` |
| **Auto Renewal** | checked |
| **Automations** | `restart-webui` |

Leave **Key Length** and the other fields at their defaults. Save.

Then issue it from the **Commands** column of the certificates list (the plugin's help text calls it the "issue" button; exact label *(unconfirmed)*). Watch **Services → ACME Client → Log Files** → **ACME Log** tab until it reports success. The certificate is imported into OPNsense's certificate store with the suffix "ACME Client" in its name.

## 2.9.9: Use the Certificate for the Web UI

**System → Settings → Administration**, both fields on the same page ([OPNsense — Settings, Administration](https://docs.opnsense.org/manual/settingsmenu.html)):

| Field | Set to | Why |
|---|---|---|
| **SSL Certificate** | the ACME certificate for `router.yourdomain.com` | by default this field holds the self-signed certificate |
| **Alternate Hostnames** | `router.yourdomain.com` | documented as hostnames that avoid false positives in the referrer/DNS rebinding check. Without it, opening the UI by this name shows "A potential DNS Rebind attack has been detected" unless the system's hostname is exactly `router` (check **System → Settings → General**: a default install keeps `OPNsense`) |

Save. The web UI restarts. Reload the tab at `https://router.yourdomain.com`.

> **Don't disable the DNS rebind check** to get past that page. Adding the name to Alternate Hostnames fixes it while keeping the protection. If you're already locked out by name, open `https://192.168.5.1` (accept the name-mismatch warning once) and add the alternate hostname there.

## 2.9.10: Verify

1. Open `https://router.yourdomain.com`: no warning, and the padlock shows a certificate issued by Let's Encrypt.
2. Or from the laptop:
   ```bash
   echo | openssl s_client -connect router.yourdomain.com:443 -servername router.yourdomain.com 2>/dev/null | openssl x509 -noout -subject -issuer -dates
   # issuer should name Let's Encrypt; notAfter is about 90 days away
   ```
3. `https://192.168.5.1` still works, now with a name-mismatch warning, because the certificate is for the name. Keep it as your fallback if DNS is ever broken.

> **No expiry emails.** Let's Encrypt stopped sending expiration emails on 2025-06-04 ([announcement](https://letsencrypt.org/2025/01/22/ending-expiration-emails/)). If renewal fails, nothing warns you by email: re-run the `openssl` check now and then (`notAfter` should stay more than about 30 days away), and look at **Services → ACME Client → Log Files** if it doesn't.

✅ OPNsense web UI has a trusted certificate at `https://router.yourdomain.com`.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-2-opnsense-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
