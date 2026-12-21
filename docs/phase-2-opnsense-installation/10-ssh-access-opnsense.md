# Step 2.10: SSH Access to OPNsense (Optional)

**Phase:** [Phase 2 — OPNsense Installation](README.md) · **Previous:** [Step 2.9: Trusted Certificate for the OPNsense Web UI (Optional)](09-trusted-certificate-opnsense-web-ui.md) · **Next:** [Phase 2 checklist](README.md)  
**Created:** 2026-09-27 · **Last updated:** 2026-12-21 (see [Changelog](#changelog))

> 💬 **In plain words:** Make a staff entrance that only opens with a personal key file on your laptop, for typing commands straight into the router.

**What it's for:** a shell on the router, for things the web UI doesn't show, such as raw log files when a plugin's log page is empty. You don't need it for anything else in this guide.

SSH is off by default. This step turns it on with **key-only login** and **only on the LAN interface**. Field names come from [OPNsense — Settings, Administration](https://docs.opnsense.org/manual/settingsmenu.html) and [OPNsense — Local users](https://docs.opnsense.org/manual/how-tos/user-local.html).

## 2.10.1: Get Your Public Key (on Your Laptop)

```bash
# Do you already have a key?
ls ~/.ssh/id_ed25519.pub

# If "No such file": create one (a passphrase is a good idea)
ssh-keygen -t ed25519

# macOS: copy the PUBLIC key to the clipboard
pbcopy < ~/.ssh/id_ed25519.pub
```

> Paste only the `.pub` file anywhere. The file without `.pub` is your private key and never leaves the laptop.

## 2.10.2: Add the Key to the Root User

1. **System → Access → Users** → edit **root**.
2. Paste the key into **Authorized keys** (the docs describe it as the key "for ssh console access").
3. **Save**.

> **Root or a separate user?** The OPNsense docs discourage root login and suggest logging in as another user and switching to root. For a single-owner home router, root with a key on the LAN only is a common compromise (my opinion, not OPNsense's advice). For a separate user instead: create one under **System → Access → Users**, paste the key into its **Authorized keys**, and make sure its **Login shell** is not `/sbin/nologin`.

## 2.10.3: Turn On SSH

**System → Settings → Administration** → section **Secure Shell**:

| Field | Set to | Why |
|---|---|---|
| **Secure Shell Server** | checked | turns SSH on |
| **Permit Root Login** | checked (only if you log in as root) | |
| **Permit password login** | **unchecked** | key only; with this off, each user needs authorized keys |
| **SSH port** | `22` (default) | |
| **Listen Interfaces** | **LAN** | answers only on `192.168.5.1`. Left empty, it listens on every interface, which the docs say to use "with extreme care" |

**Save**.

## 2.10.4: Connect

```bash
ssh root@192.168.5.1
```

Answer `yes` to the host-key prompt the first time. You should land in the same numbered menu as on the physical console; **8) Shell** gives a command prompt. (Menu number from OPNsense's console, not checked in the docs.)

> **Who can reach it:** anything on the LAN, and over Tailscale only `group:owner`, because the baseline ACL gives family devices nothing on the router except DNS ([Phase 8 Step 8.7.3](../phase-8-remote-access/07-security-hardening.md#873-access-control-lists-acls--baseline)).
>
> **Only need it once?** Uncheck **Secure Shell Server** again when you're done.

✅ `ssh root@192.168.5.1` opens the OPNsense console menu with no password prompt.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-2-opnsense-installation.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
