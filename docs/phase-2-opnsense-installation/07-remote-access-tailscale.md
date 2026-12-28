# Step 2.7: Remote Access via Tailscale (OPNsense Subnet Router)

**Phase:** [Phase 2 — OPNsense Installation](README.md) · **Previous:** [Step 2.6: Configure LAN & DHCP](06-configure-lan-dhcp.md) · **Next:** [Step 2.8: Move Your Domain's DNS to Cloudflare](08-move-domain-s-dns-cloudflare.md)  
**Created:** 2026-09-27 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Give yourself and your family a private key card, so your phone can reach home from anywhere through an invite-only tunnel, without opening the gate to strangers.

**Required.** Later phases depend on it: [Phase 7](../phase-7-storage-device-backup/README.md) uses it for backups and file access from outside the home, and [Phase 8](../phase-8-remote-access/README.md) tests remote access to every service. It is also what lets you manage the rest of this guide from anywhere.

**Why here, and not wait for Phase 8:** Proxmox doesn't exist yet at this point in the guide, and OPNsense is architecturally the right place for the subnet router anyway — it's the first thing that exists, it's always-on, and it already has full visibility of the LAN. Setting it up here means every later phase that's just SSH/HTTPS configuration work (most of Phase 5 and Phase 6) can genuinely be done from anywhere, the moment each device gets an IP on `192.168.5.0/24` — the only things that still require being physically present are the truly physical steps (racking hardware, flashing/booting USB installers, plugging cables). [Phase 8](../phase-8-remote-access/README.md) doesn't repeat this setup on Proxmox — one subnet router is enough (see the correction below) — it checks split-DNS, tests family access and sets the access rules (ACLs) instead.

**Correction (this used to say "do both, it's free redundancy" — that overstated the case):** Tailscale's subnet-router HA failover requires the standby node to still have its own working connection to Tailscale's control plane — "if a subnet router is disconnected from the control plane for more than 15 seconds, traffic will be routed to another subnet router" ([Tailscale — Subnet Router HA](https://tailscale.com/kb/1115/high-availability)). In this topology Proxmox has no path to the internet other than through OPNsense's own routing/NAT, so the specific example this section used to give — "if OPNsense is mid-reboot, Proxmox's route keeps you connected" — is wrong: during an OPNsense reboot, Proxmox loses its own path to the control plane at the same moment, so it can't fail over either. Running Tailscale on both OPNsense and Proxmox only helps against a narrower failure (the `os-tailscale` plugin/process crashing on OPNsense while OPNsense's actual routing/firewall keeps working) — not against OPNsense itself being down. For a single-router home LAN where you have physical access to fix OPNsense yourself, that narrow case usually isn't worth a second subnet router's added complexity (a second node's Tailscale keys/attack surface to maintain). **Recommendation: do this step here in Phase 2, and skip installing Tailscale on Proxmox in [Phase 8](../phase-8-remote-access/README.md) — one subnet router is enough.**

## Before you start: Create a Tailscale Account

1. Open **https://tailscale.com** → **Get started**
2. Sign in with a **Google**, **GitHub** or **Microsoft** account — your personal one, the one you'll use on all your own devices
3. Choose the **Free** plan (check current limits at [tailscale.com/pricing](https://tailscale.com/pricing) — enough for a personal homelab)
4. You land on the admin console, **https://login.tailscale.com/admin/machines**. You'll come back here to see devices, approve subnet routes, configure DNS and invite family.

> **Important:** every device you sign in yourself (OPNsense, laptop, phone) must use **the same Tailscale account** to be on the same private network. Family members get their own accounts instead — see Step 2.7.8.

**Requires OPNsense 25.1.1 or later** (matches what you're already running, given Step 2.6.2's Kea/Dnsmasq situation).

## 2.7.1: Install the Tailscale Plugin

**System → Firmware → Plugins** → check **Show community plugins** (if the list looks empty/short) → find **os-tailscale** → **Install**.

## 2.7.2: Authenticate

1. In a browser: **https://login.tailscale.com/admin/settings/keys** → **Generate auth key** — leave **Reusable** off (only authenticating this one node), **Ephemeral** off (OPNsense is permanent, don't auto-remove it if briefly offline), **Tags** off (not needed) → **Generate key** → copy it
2. OPNsense: **VPN → Tailscale → Authentication** → toggle **advanced mode** on (top-left of the page, next to the gear icon) — **Pre-authentication Key** is hidden by default and only appears once advanced mode is on → paste the key there → **Apply**
3. Continue through Step 2.7.3 (enable the service) and Step 2.7.4 (assign/enable the interface), then check **VPN → Tailscale → Status → General**. **Don't assume the pre-auth key alone finished the job** — in practice this plugin can still leave `BackendState` as `NeedsLogin` with an `AuthURL` provided, even with a key set. If you see that, open the `AuthURL` shown there in any browser and approve the login — that's what actually completes registration. Refresh the Status page afterward; `BackendState` should read `Running` once it's done, and the machine will then appear in the Tailscale admin console.
   - If the `AuthURL` link itself errors out (the single-use key it was tied to may have gotten consumed by an earlier failed attempt — e.g. if DNSBL was still blocking `login.tailscale.com`/`controlplane.tailscale.com` at the time, see Step 2.6.4 Entry 3), generate a fresh key and repeat step 2, then check Status again for a new `AuthURL`.

## 2.7.3: Enable the Service

**VPN → Tailscale → Settings**:
- Check **Enabled**
- **Uncheck "Accept DNS"** (it's checked by default — turn it off). This lets Tailscale's control plane push its own DNS settings onto the host, overriding what it resolves through; OPNsense's own Unbound needs to stay the one source of truth for OPNsense's own DNS. This checkbox is the GUI equivalent of Tailscale's `--accept-dns=false` CLI flag.
- Leave **Listen Port** (`41641`), **Advertise Exit Node** (unchecked), **Use Exit Node** (`None`), and **Accept Subnet Routes** (unchecked) at their defaults — none of those are relevant to this guide's setup (OPNsense is advertising a route here, not consuming one, and isn't meant to be an exit node for other tailnet traffic)
- **Apply**

## 2.7.4: Assign the Tailscale Interface

This is two separate pages, not one — easy to miss since nothing on the first page hints you need the second:

1. **Interfaces → Assignments** → **+** → in the **Edit Assignment** dialog: **Device** should already show `tailscale0` selected, set **Description** to `Tailscale`, leave **Lock** checked, leave **Identifier** blank (auto-assigned, e.g. `opt4`) → **Save**
2. The **Enable Interface** checkbox is *not* on that dialog. Instead, go to the left sidebar: **Interfaces → [Tailscale]** (a new entry that now appears there, named after the Description you just set) → check **Enable Interface** (Lock/Identifier/Device are already filled in from step 1) → leave **IPv4/IPv6 Configuration Type** both set to `None` (this interface gets its address from the Tailscale daemon itself, not from OPNsense's normal interface IP assignment) → **Save**

## 2.7.5: Add a Firewall Rule

**Firewall → Rules → Tailscale** (new tab, appears after Step 2.7.4) → **+ Add** → Action **Pass**, Source: **Tailscale net**, Destination: **any** → Description: `Allow Tailscale to LAN` → **Save** → **Apply**

## 2.7.6: Advertise the LAN Route

1. **VPN → Tailscale → Settings → Advertised Routes** → **+ Add** → enter `192.168.5.0/24` → optional description → **Save**
2. **If you did [Step 2.6.3](06-configure-lan-dhcp.md#263-configure-opt1--opt2-static-ip--dhcp), add the OPT subnets too** — repeat step 1 once per entry for `192.168.6.0/24` (OPT1) and `192.168.7.0/24` (OPT2), or whichever subnets you picked there. Tailscale only routes the exact subnets that are advertised: with just `192.168.5.0/24` listed, the router itself (`192.168.5.1`) still answers over Tailscale, but anything cabled to OPT1/OPT2 (e.g. the Proxmox host on `192.168.6.10`) does not.
3. **Click Apply** at the bottom of the Settings page. **Save** alone only stores the entry — in practice the new routes don't reach Tailscale, and don't show up in the admin console in the next step, until you Apply.
4. **https://login.tailscale.com/admin/machines** → find this OPNsense machine → **`...`** → **Edit route settings** → check the box next to **each** advertised subnet (`192.168.5.0/24`, plus `192.168.6.0/24` and `192.168.7.0/24` if you added them) → **Save**. Approving one subnet doesn't approve the others — every new route needs its own tick.

## 2.7.7: Install Tailscale on Your Devices and Test

Install Tailscale on every device of your own that should reach home: laptop, desktop and phone. Sign in with **the same account** on each.

| Device | Install |
|---|---|
| **Windows** | **https://tailscale.com/download/windows** → run the installer → tray icon (bottom-right near the clock) → **Log in** |
| **macOS** | **https://tailscale.com/download/mac** → install → menu-bar icon → **Log in** |
| **Linux** | **https://tailscale.com/download/linux** → run the install command for your distribution → `sudo tailscale up` and open the login link it prints |
| **Android** | Play Store → **Tailscale** (developer: Tailscale Inc.) → sign in → allow the VPN permission → toggle **ON** |
| **iPhone** | App Store → **Tailscale** (developer: Tailscale Inc.) → sign in → **Allow** the VPN configuration → toggle **ON** |

**Accepting the subnet routes.** Tailscale's [subnet router docs](https://tailscale.com/kb/1019/subnets) say Android, iOS, macOS, tvOS and Windows "automatically pick up your new subnet routes", while Linux devices "only discover Tailscale IP addresses" by default. So:
- **Linux** — run `sudo tailscale set --accept-routes` once (the command from that page).
- **Everyone else** — nothing to enable. If a Windows client still can't reach `192.168.6.x`, check the tray menu for a **Use subnet routes** option (older clients had one; not confirmed for current versions).

> **Mobile note:** Tailscale uses the phone's VPN slot, so only one VPN can be active at a time. Normal browsing still goes out directly — only traffic for your home subnets goes through the tunnel (no exit node is set up).

Then, from **outside your home network** (mobile data, or a different Wi-Fi):

```bash
ping 192.168.5.1
```

Expected: replies from OPNsense. From here on, any device you bring onto `192.168.5.0/24` or `192.168.6.0/24` (the Proxmox host, LXC containers and Docker services are on OPT1) is reachable the same way, automatically — no per-device Tailscale config needed, since the whole subnet is already routed.

> **Disable key expiry now** (this is also what [Phase 8 Step 8.2](../phase-8-remote-access/02-confirm-subnet-router-is-active.md#step-82-confirm-the-subnet-router-is-active) checks for later): **https://login.tailscale.com/admin/machines** → find this machine → **`...`** → **Disable key expiry**. If it expires while you're away, you lose remote access to your only router until you're physically there again.

## 2.7.8: Invite Family Members (Optional, Do This Now Too)

There's nothing behind the LAN yet except OPNsense itself, but the account-level mechanics of adding another person — invite, their own login, their device approved, their client accepting the subnet route — don't depend on any later phase. Doing it now means every service you add from Phase 6 onward is reachable to them automatically, with zero extra setup per-service, since the whole subnet is already routed to them.

**Two ways to add someone, depending on trust level:**

| | Invite as tailnet member | Share just the OPNsense node |
|---|---|---|
| **Where** | Admin console → **Settings → Users** → **Invite member** | Admin console → **Machines** → OPNsense node → **`...`** → **Share** |
| **Scope** | Full tailnet — reaches every device you ever add | Only the OPNsense node, plus (if you tick the box) its advertised subnet |
| **Good for** | Spouse/kids — people you'd trust with LAN-wide access anyway | Someone who should only reach one specific future service, nothing else |

For immediate family, invite as a tailnet member:

1. **https://login.tailscale.com/admin/users** → **Invite member** → their email
2. They accept the invite email and sign in with **their own** account (not yours)
3. They install Tailscale from **https://tailscale.com/download** and sign in with that account
4. **https://login.tailscale.com/admin/machines** → their new device may need approval → click it → **Approve**
5. They enable route acceptance the same way you just did in Step 2.7.7 (Linux: `sudo tailscale set --accept-routes`; other platforms: automatic)
6. From outside your home Wi-Fi, they test: `ping 192.168.5.1` — should reply from OPNsense

That's all there is to do at this point — there's nothing else on the LAN yet for them to reach. [Phase 8 Step 8.5](../phase-8-remote-access/05-test-family-access.md#step-85-test-family-access) picks this back up once real services (Vaultwarden, Immich, etc.) exist, to actually test they can use them.

> **Access control note:** by default every tailnet member reaches every other device on it, including OPNsense's own admin UI and, later, Proxmox's. This guide's baseline restricts family members to DNS and the web proxy — apply the ACL in [Phase 8 Step 8.7.3](../phase-8-remote-access/07-security-hardening.md#873-access-control-lists-acls--baseline) before you invite anyone to services.

## 2.7.9: Configure DNS in Tailscale Admin (Extends Ad-Blocking to Tailscale Clients)

Like Step 2.7.8, this doesn't depend on Proxmox or any later phase — it only needs OPNsense's Tailscale (this step) and Unbound/DNSBL (Step 2.6.4) to already be running, both already true at this point. Doing it now means every Tailscale-connected device — yours and any family member's from Step 2.7.8 — gets the same ad/tracker blocking as devices on the home LAN, from day one, instead of only once you get to Phase 8.

**Two ways to configure this, with a real trade-off between them:**

| | Domain-restricted (only if your Tailscale plan/version offers it) | Global + Override DNS servers |
|---|---|---|
| `*.yourdomain.com` resolves over Tailscale once Phase 5/4 set it up | ✅ | ✅ |
| DNSBL ad-blocking applies to Tailscale clients | ❌ — only domain-matching queries go to OPNsense; ad domains resolve via the client's own local network DNS instead, bypassing Unbound entirely | ✅ — every query goes through OPNsense's Unbound, same as on the home LAN |
| Normal browsing if OPNsense/Unbound is ever down | Unaffected — falls through to normal internet DNS | Breaks until Unbound is back up or the device disconnects from Tailscale |
| Recommended for this guide | No — this is what breaks ad-blocking over Tailscale | **Yes** — ad-blocking working everywhere is the whole point of the Step 2.6.4 investment |

1. **https://login.tailscale.com/admin/dns** — you'll see a **Nameservers** section with one row already there: the tailnet's own MagicDNS resolver (`100.100.100.100`), locked/system-managed, not something you edit. Below it, a separate **Global nameservers** box with an **Override DNS servers** toggle (greyed out until something is added) and an **Add nameserver** button.
2. Click **Add nameserver** → **Custom** → enter `192.168.5.1` → confirm/save. It lands in the **Global nameservers** box, not the MagicDNS row.
3. The **Override DNS servers** toggle should now be clickable — turn it **on**. Per [Tailscale's own DNS docs](https://tailscale.com/kb/1054/dns): without it, "devices in your tailnet prefer their local DNS settings and only use the tailnet's DNS servers when needed" — a laptop with its own working local Wi-Fi DNS would just keep using that, silently skipping the blocklist even with the nameserver added.
4. **Verify:** the DNS page shows `192.168.5.1` under **Global nameservers**, Override DNS servers on. Then, from a Tailscale-connected device outside your home Wi-Fi: `nslookup g.doubleclick.net` should return `NXDOMAIN`/`0.0.0.0`, the same as it does on the LAN (Step 2.6.5).

> **If you'd rather keep ad-blocking home-LAN-only and never risk losing all DNS resolution over Tailscale if OPNsense goes down:** leave Override DNS servers off, and use a domain-restricted entry for `yourdomain.com` instead if your Tailscale plan/version's add-nameserver flow offers that option — the safer, more limited alternative. This guide defaults to the global option above.

> **Do NOT enable MagicDNS** for your own domain. MagicDNS is Tailscale's own `*.ts.net` hostname system and is separate — it doesn't conflict with the `192.168.5.1` nameserver above.

Sources: [Tailscale — Using OPNsense with Tailscale](https://tailscale.com/docs/install/opnsense), [Ryan Van Massenhoven — Setting up Tailscale on OPNSense in 2025](https://ryanvanmassenhoven.com/posts/Setting-up-tailscale-on-OPNSense/), [Ryan Van Massenhoven — Tailscale Subnet Routing on OPNSense](https://ryanvanmassenhoven.com/posts/Subnet-routing-OPNSense/), [Tailscale — Set up high availability](https://tailscale.com/docs/how-to/set-up-high-availability), [Tailscale — Sharing](https://tailscale.com/kb/1084/sharing), [Tailscale — DNS](https://tailscale.com/kb/1054/dns).

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-2-opnsense-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
