# Step 4.9: Enable HTTPS Certificate (Optional but Recommended)

**Phase:** [Phase 4 — Proxmox Installation & Foundation](README.md) · **Previous:** [Step 4.8: Configure Networking for LXC Containers](08-configure-networking-lxc-containers.md) · **Next:** [Step 4.10: Proxmox CLI Essentials](10-proxmox-cli-essentials.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Give the server's web page an official ID badge (certificate), so your browser shows a padlock.

> **Goal:** Replace Proxmox's self-signed certificate with a Let's Encrypt certificate for `homelab.yourdomain.com`, so the dashboard opens at `https://homelab.yourdomain.com:8006` with no browser warning.
>
> **Optional:** skipping this step is fine. The self-signed certificate still encrypts the connection; you just click through the warning, as you did for OPNsense before [Phase 2 Step 2.9](../phase-2-opnsense-installation/09-trusted-certificate-opnsense-web-ui.md#step-29-trusted-certificate-for-the-opnsense-web-ui-optional). If you skip it, nothing later in the guide depends on it.

**In plain language:** a certificate is a digital ID card that proves to your browser that it's really talking to `homelab.yourdomain.com`. Right now Proxmox shows a card it made itself, so the browser warns you. This step gets Proxmox a card from Let's Encrypt, a free issuer every browser trusts. *ACME* is the automatic process that requests and renews that card. *DNS-01* is how you prove you own the domain: Proxmox puts a temporary code in your domain's DNS at Cloudflare for Let's Encrypt to check. If these words are new, [Phase 2 Step 2.9](../phase-2-opnsense-installation/09-trusted-certificate-opnsense-web-ui.md#step-29-trusted-certificate-for-the-opnsense-web-ui-optional) explains them with a story and a glossary (read that part even if you skipped the step).

**Why this works now, behind CGNAT and before Phase 5:**

- **Getting the certificate** uses the ACME **DNS-01** challenge: Proxmox puts a temporary TXT record in your Cloudflare zone through Cloudflare's API, and Let's Encrypt checks that record. No inbound port is opened and Let's Encrypt never connects to your server, so CGNAT does not matter. Port 80 is needed only for the `standalone` (HTTP) plugin, which this guide does not use ([Proxmox VE — Certificate Management](https://pve.proxmox.com/wiki/Certificate_Management)). Your domain has been on Cloudflare since [Phase 2 Step 2.8](../phase-2-opnsense-installation/08-move-domain-s-dns-cloudflare.md#step-28-move-your-domains-dns-to-cloudflare).
- **Using the certificate** needs `homelab.yourdomain.com` to resolve to `192.168.6.10` on your network. That is a host override in **OPNsense Unbound**, which has existed since Phase 2. Phase 5 puts all host overrides there too ([Phase 5 Step 5.6.2](../phase-5-network-services/06-local-dns-overrides-opnsense.md#562-configure-local-dns-overrides-in-opnsense)), so there is no reason to wait for it.

**What you need:**

- The Proxmox host's FQDN, set in the installer (Step 4.2): `homelab.yourdomain.com`
- Access to your Cloudflare dashboard
- An email address for the Let's Encrypt account (its contact address)

> **Two trade-offs to know about:**
> 1. **The Cloudflare token lives on the Proxmox host.** Anyone with root on Proxmox can read it and change your domain's DNS records. Scope it to DNS edits on this one zone (Step 4.9.1) so it cannot do anything else in your Cloudflare account.
> 2. **The hostname becomes public.** Every publicly trusted certificate is logged in public Certificate Transparency logs, so `homelab.yourdomain.com` becomes visible to anyone searching those logs. The private IP is not in the certificate. If you don't want the name to be public, skip this step.

> **Commands vs web UI:** the steps below use the `pvenode` command in the Proxmox **Shell**, because its syntax is documented in [pvenode(1)](https://pve.proxmox.com/pve-docs/pvenode.1.html). The same settings exist in the web UI: the ACME account and DNS plugin under **Datacenter** → **ACME**, and the domain and the order under the node → **Certificates** ([Certificate Management](https://pve.proxmox.com/wiki/Certificate_Management)). The exact button labels in those panels are not confirmed in the pages read.

## 4.9.1: Create a Scoped Cloudflare API Token

Steps follow Cloudflare's [Create API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) page. This creates a **user token**; Cloudflare also offers account-owned tokens, which this guide doesn't need. If you did [Phase 2 Step 2.9](../phase-2-opnsense-installation/09-trusted-certificate-opnsense-web-ui.md#step-29-trusted-certificate-for-the-opnsense-web-ui-optional), create a **new** token here rather than reusing OPNsense's, so each can be revoked alone.

1. Open the API tokens page in the Cloudflare dashboard. Depending on which dashboard layout you see:
   - **Settings layout:** profile icon → **Settings** → **User settings** → **API credentials** → **API tokens**
   - **Classic layout:** **My Profile** → **API Tokens**
2. Click **Create token**.
3. **Token name:** something that says what it is for, e.g. `proxmox-acme-homelab`.
4. Next to the **Edit zone DNS** template, click **Use template**. It sets the permission to **Zone** → **DNS** → **Edit**.
5. Under **Zone Resources**, choose **Include** → **Specific zone** → `yourdomain.com`. Do not pick "All zones".
6. Optional restrictions:
   - **Client IP address filtering:** leave empty. Your public IP behind CGNAT is shared and can change, so filtering on it would break renewals.
   - **Token expiration:** leaving **No expiration** is simplest. If you set one, renewals start failing silently once the token expires, so put a reminder in your calendar to replace it before then (see the troubleshooting entry for `pvenode acme cert order` on how to update the plugin).
7. Click **Continue to summary**, check the **Token Summary**, then click **Create token**.
8. Copy the token **now**: Cloudflare shows it only once. Store it in your password manager.
9. Optional, from your laptop: check that the token works:
   ```bash
   curl "https://api.cloudflare.com/client/v4/user/tokens/verify" \
     --header "Authorization: Bearer <API_TOKEN>"
   # Expect "success": true and "status": "active"
   ```
   Running this puts the token in your shell history. Clear that line afterwards, or skip this check and rely on Step 4.9.5.
10. Copy the **Zone ID**: **Domains** → select `yourdomain.com` → on its **Overview** page, scroll down to the **API** section → copy button next to **Zone ID** ([Find account and zone IDs](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/)).

The minimum permission for the acme.sh Cloudflare plugin (which Proxmox reuses) is **Zone → DNS → Edit** on the zones it manages. The global API key also works but is not recommended ([acme.sh — DNS API, Cloudflare](https://github.com/acmesh-official/acme.sh/wiki/dnsapi)).

## 4.9.2: Add the Host Override in OPNsense

1. Log into OPNsense at `https://router.yourdomain.com`
2. **Services** → **Unbound DNS** → **Overrides**. In the host overrides list, click **+** to add an entry.
3. Fill in:
   - **Host:** `homelab` (the name without the domain)
   - **Domain:** `yourdomain.com`
   - **Type:** `A` (IPv4)
   - **IP:** `192.168.6.10`
   - **Description:** `Proxmox management`
4. **Save**, then **Apply** so Unbound reloads with the new entry.

The menu and field names come from [OPNsense — Unbound DNS, Overrides](https://docs.opnsense.org/manual/unbound.html) (the page OPNsense 26.7 uses; older guides call this "Services → DNS Resolver → Host Overrides"). The docs don't name the add, save and apply buttons, so the labels above may differ slightly on your screen.

This is the same `homelab` row that [Phase 5 Step 5.6.2](../phase-5-network-services/06-local-dns-overrides-opnsense.md#562-configure-local-dns-overrides-in-opnsense) lists. If you add it here, skip that row in Phase 5.

**Verify from your laptop:**
```bash
nslookup homelab.yourdomain.com 192.168.5.1
# Should return 192.168.6.10
```

> **Over Tailscale:** if you set the tailnet's global nameserver to OPNsense ([Phase 2 Step 2.7.9](../phase-2-opnsense-installation/07-remote-access-tailscale.md#279-configure-dns-in-tailscale-admin-extends-ad-blocking-to-tailscale-clients)), the name also resolves on your devices away from home.

## 4.9.3: Register the Let's Encrypt Account

In the Proxmox **Shell**:

```bash
pvenode acme account register default you@example.com
```

When asked for the directory, choose **0** (`Let's Encrypt V2`, production). Then accept the Terms of Service with `y`.

> **Already have a Let's Encrypt account on OPNsense (Phase 2 Step 2.9)? Register a new one here anyway.** An ACME account is a key pair created on the machine that registers it; Let's Encrypt keeps only the public half, and there is no login to share. Reusing OPNsense's account would mean copying its private key (`account.key` under `/var/etc/acme-client/accounts/`) onto Proxmox, so a break-in on either machine would expose both. A second account is free and can use the same email. The weekly limit on certificates per domain applies however many accounts you have ([Let's Encrypt — Rate Limits](https://letsencrypt.org/docs/rate-limits/)), so sharing an account wouldn't buy anything. Same idea as the separate Cloudflare token in Step 4.9.1.

> **No expiry emails.** Let's Encrypt stopped sending certificate expiration emails on 2025-06-04 ([Let's Encrypt — Ending Support for Expiration Notification Emails](https://letsencrypt.org/2025/01/22/ending-expiration-emails/)). If renewal ever fails (an expired or revoked Cloudflare token, for example), nothing will warn you by email. Re-run the `openssl` check in Step 4.9.6 now and then; `notAfter` should never be less than about 30 days away. Let's Encrypt lists other monitoring options on its [monitoring options](https://letsencrypt.org/docs/monitoring-options/) page.

### Production or staging?

Let's Encrypt runs two separate environments. The `pvenode` prompt calls them **0** and **1**:

| | **Production** (choice 0) | **Staging** (choice 1) |
|---|---|---|
| ACME directory | `https://acme-v02.api.letsencrypt.org/directory` | `https://acme-staging-v02.api.letsencrypt.org/directory` |
| Certificate trusted by browsers? | ✅ yes | ❌ no: issued by roots such as "(STAGING) Pretend Pear X1" that no browser trusts |
| Failed validations allowed, per name per account | 5 per hour | 200 per hour |
| Certificates per registered domain (all accounts together) | 50 per 7 days | effectively unlimited |
| Use it for | the real certificate | testing the DNS plugin and token without using up production limits |

Sources: [Let's Encrypt — Staging Environment](https://letsencrypt.org/docs/staging-environment/), [Let's Encrypt — Rate Limits](https://letsencrypt.org/docs/rate-limits/). Proxmox also suggests staging for experiments ([Certificate Management](https://pve.proxmox.com/wiki/Certificate_Management)).

**Accounts don't cross over.** Let's Encrypt says accounts are scoped to each environment, so a staging account can't order production certificates and the other way round. That's why testing needs its own account name, such as `staging`, next to `default`.

**Same email for both? Yes.** Each account is its own key pair, and the email is only contact information. Nothing in Let's Encrypt's docs asks for a different address per account or per environment, so use the same one for `default`, `staging` and OPNsense's account.

**Which to use:**
- **One certificate, configured once (this guide):** go straight to production. Five failed attempts per hour is plenty if the token and Zone ID are right.
- **Production keeps failing at DNS validation:** switch to staging while you debug, so retries don't hit the hourly limit, then switch back.

**Testing on staging first, then switching:**

```bash
# 1. Register a staging account (choose 1 at the directory prompt)
pvenode acme account register staging you@example.com

# 2. After Step 4.9.4, order with the staging account instead of default
pvenode config set --acme account=staging --acmedomain0 homelab.yourdomain.com,plugin=cloudflare
pvenode acme cert order

# 3. Check the issuer: it should start with "(STAGING)". That proves the plugin and token work.
openssl x509 -in /etc/pve/local/pveproxy-ssl.pem -noout -issuer

# 4. Switch to the production account and order the real certificate
pvenode config set --acme account=default --acmedomain0 homelab.yourdomain.com,plugin=cloudflare
pvenode acme cert order --force
```

`--force` lets the order replace the staging certificate already installed. Once the production certificate is in, you can remove the test account with `pvenode acme account deactivate staging`.

## 4.9.4: Add the Cloudflare DNS Plugin

Write the credentials to a temporary file, one `KEY=VALUE` pair per line (the variable names come from the [acme.sh Cloudflare section](https://github.com/acmesh-official/acme.sh/wiki/dnsapi)):

```bash
umask 077
cat > /root/cf-acme.txt << 'EOF'
CF_Token=PASTE_YOUR_TOKEN_HERE
CF_Zone_ID=PASTE_YOUR_ZONE_ID_HERE
EOF
```

Add the plugin, then delete the temporary file:

```bash
pvenode acme plugin add dns cloudflare --api cf --data /root/cf-acme.txt
rm /root/cf-acme.txt
```

- `dns` is the challenge type, `cloudflare` is the plugin's name (your choice), and `cf` is the Cloudflare API provider ([pvenode(1)](https://pve.proxmox.com/pve-docs/pvenode.1.html)).
- Proxmox stores the plugin settings in `/etc/pve/priv/acme/plugins.cfg` ([Certificate Management](https://pve.proxmox.com/wiki/Certificate_Management)), so the temporary file is no longer needed.
- The default validation delay is 30 seconds (the wait between creating the TXT record and asking Let's Encrypt to check it). If validation fails because the record isn't visible yet, raise it with `pvenode acme plugin set cloudflare --validation-delay 120`.

## 4.9.5: Set the Domain and Order the Certificate

```bash
pvenode config set --acme account=default --acmedomain0 homelab.yourdomain.com,plugin=cloudflare
pvenode acme cert order
```

On success, the output ends with `Setting pveproxy certificate and key`, `Restarting pveproxy` and `Task OK`. The web UI restarts with the new certificate, so reload your browser tab.

## 4.9.6: Verify the Certificate and Auto-Renewal

1. Open `https://homelab.yourdomain.com:8006`. There should be no warning, and the padlock should show a certificate issued by Let's Encrypt.
2. Or check from your laptop:
   ```bash
   echo | openssl s_client -connect homelab.yourdomain.com:8006 -servername homelab.yourdomain.com 2>/dev/null | openssl x509 -noout -subject -issuer -dates
   # issuer should name Let's Encrypt; notAfter is about 90 days away
   ```
3. Check that the renewal timer is active:
   ```bash
   systemctl list-timers pve-daily-update.timer
   ```

Renewal is automatic: `pve-daily-update.service` renews the certificate when it has expired or will expire within 30 days ([Certificate Management](https://pve.proxmox.com/wiki/Certificate_Management)). Nothing else to schedule.

> **Use the name, not the IP.** The certificate is for `homelab.yourdomain.com`, so `https://192.168.6.10:8006` will now show a name-mismatch warning. Both still reach the same dashboard. If DNS is broken (e.g. OPNsense is down), the IP is your fallback: click through the warning.

✅ Proxmox web UI has a trusted certificate that renews itself.

## 4.9.7: Drop the `:8006` From the Address (Optional)

> **Goal:** open the dashboard at `https://homelab.yourdomain.com`, with no port.
>
> Browsers use port 443 for `https://` by default, but the Proxmox web server listens only on 8006. Its settings file (`/etc/default/pveproxy`) has options for the listen address, allowed clients and TLS, and no port option ([pveproxy(8)](https://pve.proxmox.com/pve-docs/pveproxy.8.html)). So this step adds one firewall rule on the host that sends connections for port 443 to 8006.

**Why a redirect on the host, not a route in Traefik:** Traefik's address (`192.168.6.100:443`) is the one Tailscale address family members are allowed to reach ([Phase 8 Step 8.7.3](../phase-8-remote-access/07-security-hardening.md#873-access-control-lists-acls--baseline)). The ACL only sees addresses and ports, not hostnames, so putting Proxmox behind Traefik would show its login page to every family device. The redirect keeps Proxmox on its own address (`192.168.6.10`), which family has no rule for on any port, so they stay blocked before any login page.

**1. Check that `iptables` is installed:**

```bash
command -v iptables || apt install -y iptables
```

**2. Add the rule now:**

```bash
iptables -t nat -C PREROUTING -i vmbr0 -d 192.168.6.10 -p tcp --dport 443 -j REDIRECT --to-ports 8006 2>/dev/null \
  || iptables -t nat -A PREROUTING -i vmbr0 -d 192.168.6.10 -p tcp --dport 443 -j REDIRECT --to-ports 8006
```

- `-C` checks whether the rule already exists, so running this twice does not add a duplicate.
- **`-d 192.168.6.10` matters.** Your containers' traffic also crosses `vmbr0`, including connections to Traefik on `192.168.6.100:443`. Limiting the rule to the host's own address keeps it from catching that traffic. Don't leave it out.
- Port 8006 keeps working as before. The redirect only adds 443.

**3. Make it survive reboots.** The rule above is lost on reboot. Add it to the `vmbr0` section of `/etc/network/interfaces`, the same `post-up`/`post-down` pattern Proxmox's docs use for NAT rules ([Network Configuration — Masquerading](https://pve.proxmox.com/wiki/Network_Configuration)):

```bash
nano /etc/network/interfaces
```

Add the last two lines to the end of the `iface vmbr0` block (keep your own NIC name on `bridge-ports`):

```
iface vmbr0 inet static
    address 192.168.6.10/24
    gateway 192.168.6.1
    dns-nameservers 192.168.6.1
    bridge-ports nic0
    bridge-stp off
    bridge-fd 0
    post-up   iptables -t nat -C PREROUTING -i vmbr0 -d 192.168.6.10 -p tcp --dport 443 -j REDIRECT --to-ports 8006 2>/dev/null || iptables -t nat -A PREROUTING -i vmbr0 -d 192.168.6.10 -p tcp --dport 443 -j REDIRECT --to-ports 8006
    post-down iptables -t nat -D PREROUTING -i vmbr0 -d 192.168.6.10 -p tcp --dport 443 -j REDIRECT --to-ports 8006 2>/dev/null || true
```

Save. You don't need `ifreload -a` now, because the rule from point 2 is already active. The new lines take effect at the next boot.

**4. Verify:**

```bash
# On Proxmox — the rule is listed once
iptables -t nat -S PREROUTING | grep 8006

# From your laptop — should show the Let's Encrypt issuer, same as Step 4.9.6
echo | openssl s_client -connect homelab.yourdomain.com:443 -servername homelab.yourdomain.com 2>/dev/null | openssl x509 -noout -issuer
```

Then open `https://homelab.yourdomain.com` in the browser: the Proxmox login page, no warning. Reboot once when convenient and check again, to confirm the `post-up` line works.

> **Limits of this step:**
> - **Plain `http://` still doesn't work.** Nothing answers on port 80, so type `https://` (or bookmark it).
> - **The Proxmox firewall is off by default** ([Proxmox VE Firewall](https://pve.proxmox.com/pve-docs/chapter-pve-firewall.html)). If you turn it on later: the redirect happens before the firewall's input rules run, so those rules should see port 8006, not 443 (my reading of how `REDIRECT` works, not stated in Proxmox's docs). Proxmox's docs don't say whether the classic `pve-firewall` service leaves hand-added `nat` rules alone; the newer nftables `proxmox-firewall` says it only touches its own tables. After turning either on, run the `iptables -t nat -S` check above again.

✅ Proxmox dashboard opens at `https://homelab.yourdomain.com`, and stays owner-only.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-4-proxmox-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
