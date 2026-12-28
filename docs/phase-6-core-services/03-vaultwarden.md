# Step 6.3: Set Up Vaultwarden (Password Manager)

**Phase:** [Phase 6 — Core Services](README.md) · **Previous:** [Step 6.2: Install Portainer (Docker Management UI)](02-install-portainer.md) · **Next:** [Step 6.4: Set Up Backblaze B2 Backup for Vaultwarden](04-backblaze-b2-backup-vaultwarden.md)  
**Created:** 2026-05-01 · **Last updated:** 2026-12-28 (see [Changelog](#changelog))

> 💬 **In plain words:** Set up Vaultwarden, your own password safe, which works with the Bitwarden apps on your phone and laptop.

> **Goal:** Self-hosted password manager. Critical service — MUST be backed up to Backblaze B2.

## 6.3.1: Create Docker Compose for Vaultwarden

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
mkdir -p /opt/vaultwarden
cd /opt/vaultwarden
```

**Step A — Install argon2 and generate the admin token hash:**

> **Why argon2id?** Vaultwarden ≥1.28.0 recommends hashing the admin token with argon2id. If someone reads your `.env` file (e.g. a backup leak), a raw token is immediately usable — an argon2id hash is not. This is the approach documented in the [Vaultwarden Wiki: Enabling admin page](https://github.com/dani-garcia/vaultwarden/wiki/Enabling-admin-page).

```bash
apt install -y argon2
```

Choose a strong but **memorable** admin password — you will type this in the browser when accessing `/admin`. Do not use a random string; you need to remember it.

```bash
# Replace "YourStrongAdminPassword" with your chosen password
echo -n "YourStrongAdminPassword" | argon2 "$(openssl rand -base64 32)" -id -k 65540 -t 3 -p 4 -e
```

You will see output like:
```
$argon2id$v=19$m=65540,t=3,p=4$abc123...=$xyz789...=
```

Copy the entire `$argon2id$...` string — this is the **hash** you store, not the password itself.

**Step B — Create `.env` file for secrets (never committed to Git):**

> **Why `.env`?** Your `docker-compose.yml` is tracked in Git. Secrets inside a committed file are a credential leak — even in a private repo, a misconfigured repo setting or future fork exposes them. The `.env` file stays on disk only, with `chmod 600`. ([OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html))

```bash
cat > .env << 'EOF'
# Vaultwarden secrets — DO NOT commit this file to Git
# Single quotes are required to prevent $ signs in the argon2 hash from being misinterpreted
ADMIN_TOKEN='$argon2id$v=19$m=65540,t=3,p=4$paste_your_full_hash_here'
EOF

chmod 600 .env
```

Replace the placeholder with your actual `$argon2id$...` hash from Step A (keep the surrounding single quotes).

Create `/opt/vaultwarden/.env.example` (safe to commit — documents required variables without real values):

```bash
cat > .env.example << 'EOF'
# Vaultwarden admin panel token (argon2id hash — NOT the plaintext password)
# Generate with:
#   echo -n "YourAdminPassword" | argon2 "$(openssl rand -base64 32)" -id -k 65540 -t 3 -p 4 -e
# Then paste the full $argon2id$... output below (wrap in single quotes).
# Login at: https://vault.yourdomain.com/admin using your plaintext password.
ADMIN_TOKEN='$argon2id$v=19$m=65540,t=3,p=4$replace_this_with_your_hash'
EOF
```

**Step C — Add `.env` to `.gitignore`:**

```bash
echo ".env" >> .gitignore
echo "vw-data/" >> .gitignore
```

> `vw-data/` contains the SQLite database with all your passwords — it must never be committed. Backblaze B2 backup (Step 6.4) is its offsite copy.

**Step D — Create `docker-compose.yml` (no secrets inside):**

```bash
cat > docker-compose.yml << 'EOF'
services:
  vaultwarden:
    # Pinned. Latest release when written: 1.38.0 (checked 2026-12-21, github.com/dani-garcia/vaultwarden/releases)
    image: vaultwarden/server:1.38.0
    container_name: vaultwarden
    restart: always
    ports:
      - "8080:80"
    env_file:
      - .env                        # ← secrets loaded from .env, not hardcoded here
    environment:
      DOMAIN: https://vault.yourdomain.com
      SIGNUPS_ALLOWED: "true"       # ← enabled for first-time account creation only
      INVITATIONS_ORG_ALLOWED: "false"
      SHOW_PASSWORD_HINT: "false"
      LOG_LEVEL: info
      EXTENDED_LOGGING: "true"
    volumes:
      - ./vw-data:/data
    networks:
      - vw-network

networks:
  vw-network:
    driver: bridge
EOF
```

> Replace `yourdomain.com` with your actual domain. `docker-compose.yml` is safe to commit — it contains no secrets.

## 6.3.2: Start Vaultwarden

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
docker compose up -d
```

Wait ~10 seconds for startup.

## 6.3.3: Verify Vaultwarden Running

> 🖥️ **Run on:** **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

```bash
docker ps | grep vaultwarden
```

**Expected:** A line showing `vaultwarden` and status `Up X seconds` ✅

> ⚠️ **Do NOT access Vaultwarden via `http://192.168.6.101:8080` directly.** Vaultwarden requires a secure context (HTTPS) for its Web Crypto API — opening it over plain HTTP will show the error *"You need to enable HTTPS!"* and the UI will not function.
>
> The correct URL is `https://vault.yourdomain.com` — set it up in the next sub-step, 6.3.3b, before you create your account.

## 6.3.3b: Route via Traefik (`vault.yourdomain.com`)

> 🖥️ **Run on:** 1 in the **OPNsense web UI**, 2 on **CT100 `network-svc`** shell (`ssh root@192.168.6.100`, prompt `root@network-svc`), 3 in **your laptop's browser**. When done, type `exit` to leave CT100 — the next sub-step runs on CT101 again.

> 💬 **In plain words:** Tell the receptionist (Traefik) which room Vaultwarden is in, so you can open it as `https://vault.yourdomain.com`.

1. **DNS:** OPNsense web UI (`https://router.yourdomain.com`) → **Services** → **Unbound DNS** → **Overrides** → add **Host** `vault`, **Domain** `yourdomain.com`, **Type** `A`, **IP** `192.168.6.100` (Traefik on CT100, not CT101), **Description** `Vaultwarden via Traefik` → **Save** → **Apply**.
2. **Route:** on CT100, give the service its own file. Traefik loads every file in `/opt/traefik/config/` (`--providers.file.directory=/config`, Phase 5 Step 5.8.5) and reloads on save, so no restart is needed:
```bash
ssh root@192.168.6.100
cat > /opt/traefik/config/vault.yml << 'EOF'
http:
  routers:
    vault:
      rule: "Host(`vault.yourdomain.com`)"
      entryPoints: [websecure]
      tls:
        certResolver: cloudflare
      service: vault-svc
  services:
    vault-svc:
      loadBalancer:
        servers:
          - url: "http://192.168.6.101:8080"
EOF
sed -i 's/yourdomain\.com/example.net/g' /opt/traefik/config/vault.yml   # put your real domain in place of example.net
```
3. **Check:** open `https://vault.yourdomain.com` on your laptop → Vaultwarden loads with a padlock ✅. The first load can take a little longer while Traefik gets the certificate. If it fails: `docker logs traefik 2>&1 | tail -20` on CT100, and see Troubleshooting → "502 Bad Gateway".
4. **Applying changes:** you never need to restart Traefik for this file. It reloads on save; watch it with `docker logs -f traefik` (Ctrl+C to stop). A failed certificate is retried after a delay; to retry right away after a fix, run `cd /opt/traefik && docker compose up -d --force-recreate`. Only edits to `/opt/traefik/docker-compose.yml` or `.env` need that recreate (`docker restart` keeps the old `.env` values).

## 6.3.4: Create Your Account (First-Time Setup)

> 🖥️ **Run on:** **your laptop's browser**; the admin-page commands in it run on **CT101 `core-svc`** shell (`ssh root@192.168.6.101`, prompt `root@core-svc`).

> **Do this after Step 6.3.3b (Traefik route).** Vaultwarden only works over HTTPS.

**Step 1 — Create account via the web UI:**

1. Open `https://vault.yourdomain.com` in your browser
2. Click **Create account**
3. Fill in your email and a strong master password (min 12 chars; written here as `<your-strong-master-password>` — choose your own and record it off the server, see Step 6.4.5)
4. Click **Create account**

You are now logged in ✅

**Step 2 — Disable public signups:**

Once your account is created, prevent anyone else from registering:

```bash
ssh root@192.168.6.101
cd /opt/vaultwarden
```

Edit `docker-compose.yml` and change `SIGNUPS_ALLOWED` from `"true"` to `"false"`:

```bash
sed -i 's/SIGNUPS_ALLOWED: "true"/SIGNUPS_ALLOWED: "false"/' docker-compose.yml
docker compose up -d
```

Verify it took effect — the **Create account** link should no longer appear at `https://vault.yourdomain.com`.

**Step 3 — Verify admin panel access:**

The admin panel lets you manage users, check server status, and re-enable signups temporarily if you ever need to add another user:

```
https://vault.yourdomain.com/admin
```

Enter the **admin password** you chose in Step 6.3.1 (not the argon2 hash — the original plaintext password you typed). Vaultwarden verifies your input against the stored hash. You should see the Vaultwarden admin dashboard ✅

> The argon2 hash in `.env` is a one-way hash — Vaultwarden re-hashes what you type and compares. You never store or use the raw hash directly.

**Write down / store in a secure note:**
- Vaultwarden URL: `https://vault.yourdomain.com`
- Account email: your-email@gmail.com
- Master password: (your chosen password)
- Admin panel: `https://vault.yourdomain.com/admin` + your admin password (not the hash)

## 6.3.4b: Move Your Homelab Passwords into Vaultwarden

> 🖥️ **Run on:** **your laptop's browser** (`https://vault.yourdomain.com`) or the Bitwarden app/browser extension pointed at it ([Step 6.3.4c](#634c-use-vaultwarden-in-your-browsers-phones-and-computers)).

> 💬 **In plain words:** Now that the safe exists, put every key you made in the earlier phases into it, so they stop living on sticky notes and text files.

1. Log in and open **Vaults** in the left menu. Use the normal vault page, not `/admin`: the admin panel has no place to add passwords.
2. Create the folder once: click the blue **+ Add** button at the **top right** of the page (scroll up if you don't see it) → **Folder** → name it `Homelab` → **Save**.
3. For each row in the table below, open the form that matches its **Item type**:
   - **Login:** click **+ Add** (top right) → **Login**. In an empty folder you can also click the **Add item** button in the middle of the page: it shows no menu and opens the **Add login** form directly.
   - **Secure note:** click **+ Add** (top right) → **Note**. Don't use the middle **Add item** button for these, because it opens a login form.
4. Fill in the **Item name**, pick `Homelab` in the **Folder** dropdown, then:
   - **Login:** fill in the **Username**, **Password** and **Website (URI)** (the address you log in at).
   - **Secure note:** paste the token into the **Notes** field.
5. Click **Save**.

> **Note:** The item types under **Filters** only filter the list; they don't create anything. But if one is selected, the middle **Add item** button opens that type's form instead of a login. In the browser extension, open the **Vault** tab and click the **Add** icon instead. Labels are from Bitwarden's [web vault](https://bitwarden.com/help/getting-started-webvault/) and [browser extension](https://bitwarden.com/help/getting-started-browserext/) guides; the **Add item** behaviour is from the [web vault source, v2026.11.5](https://github.com/bitwarden/clients/blob/web-v2026.11.5/apps/web/src/app/vault/individual-vault/vault.component.html#L95-L103). Older versions call the button **New**, and other versions may show **Secure note** instead of **Note** in the menu.

| Secret | Created in | Item type | URI / note |
|---|---|---|---|
| OPNsense `root` password | Phase 2 Step 2.2.3 | Login | `https://router.yourdomain.com` |
| Cloudflare account login | Phase 2 | Login | `https://dash.cloudflare.com` |
| Cloudflare API token `opnsense-acme-router` | Phase 2 Step 2.9.2 | Secure note | which zone and permissions it has |
| The account you sign in to Tailscale with (e.g. Google) | Phase 2 Step 2.7 | Login | `https://accounts.google.com` (or your provider's address) |
| Proxmox `root` password | Phase 4 Step 4.2.5 | Login | `https://homelab.yourdomain.com` |
| Cloudflare API token for Proxmox ACME | Phase 4 Step 4.9.1 | Secure note | — |
| SSH key passphrase (only if you set one) | Phase 5 Step 5.1 | Secure note | the key's file name, e.g. `~/.ssh/id_ed25519` |
| CT100 and CT101 `root` passwords | Phase 5 Steps 5.4 and 5.5 | Login (one each) | `ssh root@192.168.6.100` / `.101` |
| Cloudflare API token for Traefik | Phase 5 Step 5.8.4 | Secure note | lives in `/opt/traefik/.env` on CT100 |
| Portainer `admin` password | Phase 6 Step 6.2 | Login | `https://portainer.yourdomain.com` |
| Vaultwarden admin-panel password (not the hash) | Phase 6 Step 6.3.1 | Login | `https://vault.yourdomain.com/admin` |

> **Why not a Tailscale password?** There isn't one: you sign in through another account, such as Google, and Tailscale's docs say ["there are no Tailscale passwords"](https://tailscale.com/kb/1013/sso-providers). Save that account instead (skip it if it's already in your vault), and write `Also used for Tailscale` in its **Notes**. Turn on 2-Step Verification for it, because whoever can sign in to it can sign in to your Tailscale.

**From here on, save each new login the moment you create it** — you will meet these later in this phase: Backblaze account and B2 application key (6.4.1, 6.4.3), restic password (6.4.5), Immich database password and your Immich account (6.5.1, 6.5.4), Uptime Kuma admin (6.7.3), Syncthing GUI password (6.8.4), Memos account (6.9.4) and the Obsidian web login (6.10.2).

> ⚠️ **Some secrets must also live outside Vaultwarden.** If the server dies, Vaultwarden dies with it, and you need these to bring it back: the **Vaultwarden master password**, the **restic password** and the **B2 application key**. Step 6.4.5 explains why and where (paper, plus a password manager you don't self-host — FUTO's advice). In my opinion the **Proxmox and OPNsense root passwords** belong on that off-server list too, because you need them to repair the box when the vault is down; the guide's sources don't say this. I would add the **password and backup codes of the account you use for Tailscale** (e.g. Google) for a similar reason: if you are away and get signed out of Tailscale, you need that account to get back in, but Vaultwarden is at home behind Tailscale.

When everything is saved, delete any plain-text notes you kept them in (only after you have checked each item opens and the password works).

## 6.3.4c: Use Vaultwarden in Your Browsers, Phones and Computers

> 🖥️ **Run on:** **each device you use** (laptop, desktop, phone). Nothing changes on the server.

> 💬 **In plain words:** Install the key-ring app on each device and tell it that your safe is at home, not at the Bitwarden company. After that it fills in passwords for you.

Vaultwarden has no apps of its own. You install the official **Bitwarden** apps and point them at your server.

**Step 1 — Install Bitwarden:**

| Where | What to install |
|---|---|
| **Chrome** (also Edge, Brave and other Chromium browsers; macOS, Windows, Linux) | [Bitwarden extension from the Chrome Web Store](https://chromewebstore.google.com/detail/bitwarden-password-manage/nngceckbapebfimnlniiiahkandclblb) |
| **Firefox** (macOS, Windows, Linux) | [Bitwarden add-on](https://addons.mozilla.org/en-US/firefox/addon/bitwarden-password-manager/) |
| **Safari** (macOS) | The [desktop app](https://apps.apple.com/app/bitwarden/id1352778147), which contains the extension. Open the app once, then **Safari** menu → **Settings** → **Extensions** → tick **Bitwarden** → **Turn on** |
| **iPhone / iPad** | [App Store](https://apps.apple.com/app/bitwarden/id1137397744) |
| **Android** | [Google Play](https://play.google.com/store/apps/details?id=com.x8bit.bitwarden) |
| **Windows / macOS desktop app** (optional) | [Bitwarden downloads page](https://bitwarden.com/download/) |
| **Linux desktop app** (optional) | [Flathub](https://flathub.org/apps/com.bitwarden.desktop), [Snap Store](https://snapcraft.io/bitwarden) or the [Bitwarden downloads page](https://bitwarden.com/download/) |

On Windows and Linux, the browser extension alone is enough to fill in website logins. The desktop app is for browsing the vault outside the browser.

**Step 2 — Connect it to your server** (the same in every app and extension):

1. Open Bitwarden, but **don't log in yet**.
2. On the login screen, open the **Logging in on** dropdown (the desktop app calls it **Accessing**) and choose **Self-hosted**.
3. In **Server URL**, enter `https://vault.yourdomain.com`, then save.
4. Log in with your **Vaultwarden** email and master password.

> ⚠️ If you skip the **Self-hosted** choice, the app looks for your account on Bitwarden's own servers and the login fails.

**Step 3 — Turn on autofill:**

- **Chrome:** click the **Extensions** (puzzle) icon → **Pin** next to Bitwarden. To stop Chrome offering to save passwords as well, open Bitwarden → **Settings** → **Autofill** → **Make Bitwarden your default password manager**.
- **Safari (Mac):** in Safari's menu bar, open **Safari** → **Settings** → **AutoFill** and untick **User names and passwords**. Otherwise Apple's own password list pops up on top of Bitwarden's. First make sure the logins you need from Apple's **Passwords** app are also in Vaultwarden.
- **iPhone / iPad:** iOS **Settings** → **General** → **AutoFill & Passwords** → turn on **AutoFill Passwords and Passkeys** → tap **Bitwarden**. This also covers Safari and Chrome on the phone, so no extension is needed.
- **Android:** Bitwarden → **Settings** → **Autofill** → **Autofill services** → choose **Bitwarden**. If you use Chrome, also turn on **Use Chrome autofill integration** on the same screen.

**Step 4 — Test it:** open `https://portainer.yourdomain.com` while signed out and click the username field or the Bitwarden icon. It should suggest the Portainer login you saved in Step 6.3.4b ✅

> **Does it also list Proxmox, OPNsense and your other homelab logins?** That's Bitwarden's default: it matches on the **base domain**, so every `*.yourdomain.com` login is offered on every `*.yourdomain.com` page. To see only the right one, edit each homelab login → click the gear icon in the **Website (URI)** field → set **Match detection** to **Host** → **Save**. iPhone keyboard suggestions always use the base domain, so they still list them all.

**Linux terminal (optional):** Bitwarden's command-line tool, [`bw`](https://bitwarden.com/help/cli/), works with your server too:

```bash
bw config server https://vault.yourdomain.com
bw login
bw sync
```

> **Away from home:** turn **Tailscale** on first (Step 2.7), otherwise the app can't reach your server to log in or sync.
>
> **New item missing on another device?** Sync by hand. Extension: **Settings** → **Vault options** → **Sync now**. Phone: **Settings** → **Other** → **Sync now**. Desktop: **File** → **Sync now**. This setup doesn't enable Vaultwarden's optional [mobile push notifications](https://github.com/dani-garcia/vaultwarden/wiki/Enabling-Mobile-Client-push-notification), so phones may not update instantly.

*Sources: Bitwarden — [connect clients to a self-hosted server](https://bitwarden.com/help/change-client-environment/), [browser extensions](https://bitwarden.com/help/getting-started-browserext/), [Safari extension](https://bitwarden.com/help/install-safari-app-extension/), [browser password manager](https://bitwarden.com/help/disable-browser-autofill/), [iOS autofill](https://bitwarden.com/help/auto-fill-ios/), [Android autofill](https://bitwarden.com/help/auto-fill-android/), [sync](https://bitwarden.com/help/vault-sync/), [URI match detection](https://bitwarden.com/help/uri-match-detection/). Menu names can change between versions.*

## 6.3.5: Offline USB Backup (Emergency Recovery)

> 🖥️ **Run on:** **your laptop's browser** (Vaultwarden web vault), then a USB drive on your laptop.

> **Why:** If Backblaze B2 is unavailable or the backup job fails, you need a physical backup accessible offline.

1. Log into Vaultwarden → click account name → **Account Settings**
2. Go to **Security** → **Export Vault**
3. Choose **Encrypted JSON** format
4. Enter master password → **Confirm Format** → **Export Vault**
5. Save the downloaded `.json` file to a **USB drive** (keep offline — not normally connected)
6. Label the USB drive clearly
7. Repeat monthly or after any major change

> **Store the USB drive securely.** The encrypted JSON is protected by your master password.
>
> **Restoring a SQLite copy:** the Vaultwarden wiki says that when restoring a `.backup` copy you must first delete any existing `db.sqlite3-wal` file, because a stale write-ahead file can corrupt the restored database.

---

## Changelog

| Date | Change |
|---|---|
| 2026-12-21 | Split out of `docs/phase-6-core-services.md` into its own file; earlier history is in the [phase changelog](README.md#changelog). |
| 2026-12-28 | Step 6.3.4b: replaced the outdated **New** button wording with **+ Add** (top right of the Vaults page) and split the instructions into numbered steps, including how to create the `Homelab` folder. |
| 2026-12-28 | Step 6.3.4b: explained that the **Add item** button in an empty folder opens the **Add login** form directly with no type menu, and corrected the menu entry for tokens to **Note**. |
| 2026-12-28 | Step 6.3.4b: replaced the Tailscale row with the account you sign in to Tailscale with (e.g. Google), because Tailscale has no password of its own, and added that account's password and backup codes to the off-server list. |
| 2026-12-28 | New Step 6.3.4c: install the Bitwarden apps and browser extensions (Chrome, Firefox, Safari, iPhone, Android, Windows, macOS, Linux), point them at Vaultwarden, turn on autofill and sync. |
| 2026-12-28 | Step 6.3.4c: added how to stop Apple's password popup covering Bitwarden's in Safari, and how to show only the matching homelab login (**Host** match detection). |
