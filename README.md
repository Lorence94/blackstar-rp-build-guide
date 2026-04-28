# Building Black Star RP — A Real Build Diary

**A complete step-by-step guide to setting up a FiveM Roleplay server from scratch, including every problem we hit and how we fixed it.**

> Built across two days, April 25–27, 2026 by Bright (JuiceDaddy), Director of oSecurity Ltd, with Claude (Anthropic) as build partner.

---

## Why This Guide Exists

Most FiveM tutorials show the happy path: type these commands, click these buttons, done. The reality is messier. This guide documents the **actual problems we hit** and **how we solved them**, so you don't have to spend hours debugging the same issues.

If you're building a FiveM server in 2026, this is the guide I wish I'd had.

---

## What We Built

**Black Star RP** — a Ghanaian-UK themed serious roleplay server, with:

- Custom cinematic loading screen with original artist music (JuiceDaddy)
- Full QBCore framework
- £-currency localisation (instead of $)
- Branded Discord server with bot integration
- Working whitelist application system via Ticket Tool

By the end, the server was running and ready to invite testers.

---

## Total Cost

| Item | Cost |
|---|---|
| VPS hosting (8GB Debian) | already had |
| FiveM server licence | Free |
| QBCore framework | Free |
| Loading screen (custom-built) | Free |
| Discord + bots | Free |
| Music (own artist track) | Free |
| **Total** | **£0 of new spend** |

Future paid additions (~£30–100): UK police vehicle pack, lb-phone, custom MLOs.

---

## Prerequisites

Before you start:

- **A VPS or dedicated server** running Debian 11/12 (8GB RAM minimum recommended; 4GB workable; 2GB will struggle)
- **A Cfx.re account** at https://portal.cfx.re/ (formerly keymaster)
- **A Discord account**
- **FiveM installed** on your gaming PC
- **Comfort with terminal commands** (we'll explain everything but you should be willing to copy-paste into a Linux terminal)
- **A password manager** (seriously — we got locked out twice without one)

---

# PART 1 — Server Infrastructure

## 1.1 VPS Setup (Debian)

We used a Debian VPS with:
- 8GB RAM
- Public IP `YOUR_VPS_IP`
- User `youruser`
- Remote desktop access

### Update System First

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget git screen xz-utils tar nano ufw
```

### Add Swap (Insurance Against Memory Spikes)

Even with 8GB, FiveM benefits from swap as a safety net. **2GB systems absolutely need it**:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### Open The Firewall

```bash
sudo ufw allow 22/tcp     # SSH
sudo ufw allow 30120/tcp  # FiveM game port
sudo ufw allow 30120/udp  # FiveM game port
sudo ufw allow 40120/tcp  # txAdmin web panel
sudo ufw --force enable
```

### Security Note: RDP Port

Our VPS exposed port 3389 (Remote Desktop) publicly. **This is a security risk.** If you don't strictly need it, close it:

```bash
sudo ufw deny 3389
```

If you DO need RDP, restrict it to your IP only:

```bash
sudo ufw allow from YOUR_HOME_IP to any port 3389
```

---

## 1.2 MariaDB Database Setup

QBCore needs a MySQL-compatible database. MariaDB is lighter than MySQL.

### Install

```bash
sudo apt install -y mariadb-server
sudo mysql_secure_installation
```

During `mysql_secure_installation`:
- Current root password: just press **Enter** (blank initially)
- Switch to unix_socket auth: **N**
- Change root password: **Y** — set strong password, **save it to your password manager**
- Remove anonymous users: **Y**
- Disallow root remote login: **Y**
- Remove test database: **Y**
- Reload privileges: **Y**

### Create FiveM Database

```bash
sudo mysql -u root -p
```

Inside the MariaDB prompt:

```sql
CREATE DATABASE fivem;
CREATE USER 'fivem'@'localhost' IDENTIFIED BY 'YourSecurePassword';
GRANT ALL PRIVILEGES ON fivem.* TO 'fivem'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### ⚠️ Problem We Hit: Special Characters In Passwords

We initially used a complex password with special characters (`!`, `@`, `#`, etc.). When this password got pasted into `server.cfg`, it broke the MySQL connection string parsing.

**Fix:** Use alphanumeric passwords only for database connection strings. Save the complex password elsewhere if you need it.

We ended up using `YourSecurePassword` — strong but no special characters.

---

## 1.3 FiveM Server Artifacts

### Get The Latest Build URL

1. On any device with a browser, visit: https://runtime.fivem.net/artifacts/fivem/build_proot_linux/master/
2. Find the latest **"recommended"** build (top of list, marked recommended)
3. Right-click the `fx.tar.xz` link → **Copy link address**

### Download To Debian

```bash
mkdir -p ~/server
cd ~/server
wget https://runtime.fivem.net/artifacts/fivem/build_proot_linux/master/PASTE-LINK/fx.tar.xz
tar xf fx.tar.xz
rm fx.tar.xz
ls
```

You should see `run.sh`, `FXServer`, `alpine/`, and other files.

### ⚠️ Problem We Hit: Tried To Wget A Windows Path

I initially tried `wget C:\Users\YourUsername\Downloads\fx.tar.xz` — that doesn't work. `wget` only downloads from `https://` URLs, NOT from local filesystem paths.

**Fix:** Either:
- Download the file directly on Debian (use the actual web URL), OR
- Use WinSCP/scp to transfer from Windows to Debian

We learned this lesson hard. Worth knowing the difference:
- `wget` = download from internet URL
- `scp` / WinSCP = transfer between two computers
- `cp` / `mv` = move within same computer

---

## 1.4 Cfx.re Server Registration Key

### Register Via Portal (NOT Keymaster)

⚠️ **Critical update:** Cfx.re has migrated key management to **portal.cfx.re**. The old `keymaster.fivem.net` is being phased out.

1. Visit https://portal.cfx.re/
2. Sign in with your Cfx.re account
3. Click **"Generate Key"** under Servers
4. Set Display Name (e.g., "Black Star RP")
5. Copy the key — looks like `cfxk_XXXXXXXXXXXXXXXXXXXXXX_XXXXXX`
6. **Save to your password manager immediately** — you can regenerate but it invalidates the old one

### ⚠️ Problem We Hit: Truncated Keys From Paste

When pasting the licence key into the terminal via a remote desktop session, the paste truncated to 32 characters. The full key was actually 32 chars but our paste-quality made us second-guess ourselves.

**Fix:**
- Use `read -s` for sensitive paste:
```bash
read -s LICENCE_KEY
# paste your key, press Enter
echo "Length: ${#LICENCE_KEY}"
```
- Or transfer via file: save key to a `.txt` on Windows, scp it to Debian, read with `cat`.

### ⚠️ Massive Problem: HTTP 429 Rate Limit

If your licence key is malformed (extra space, wrong character, wrong length), txAdmin's auto-restart loop will hammer Cfx.re's auth endpoint trying to validate. Within minutes you'll be **rate-limited (HTTP 429)** and locked out for an hour.

**What happened to us:** Bad key paste → restart loop → 50+ requests in 5 minutes → Cfx.re cooled us off for 90 minutes.

**Lesson:** Before testing config changes, **disable txAdmin's auto-restart**. One careful start, debug, fix, then re-enable auto-restart.

---

## 1.5 txAdmin (Web Management Panel)

txAdmin is the gold-standard web panel for managing FiveM servers. It comes bundled with the artifacts you already downloaded.

### Start txAdmin

```bash
cd ~/server
nohup bash run.sh > ~/txadmin.log 2>&1 &
```

`nohup` keeps it running after you log out. `&` runs it in background.

### First-Time Web Setup

Visit `http://YOUR_VPS_IP:40120` in browser.

txAdmin walks you through:
1. **Master account creation** — Cfx.re login (use your Cfx.re forum username)
2. **Server name and licence key**
3. **Recipe deployment** — pick **QBCore** for our Ghanaian-UK setup
4. **Database setup** — paste your `mysql://` connection string
5. **Server start**

### Process Management

```bash
# Check if running
ps aux | grep -E "FXServer|txAdmin" | grep -v grep

# Check port listening
ss -tlnp | grep 30120

# Stop forcefully
pkill -f FXServer

# Watch logs
tail -f ~/txadmin.log
```

---

# PART 2 — Configure The Server

## 2.1 server.cfg — The Main Config

Located at `/home/youruser/server/txData/QBCore_XXXXXX.base/server.cfg` (the random suffix differs for everyone).

### Key Branding Lines

```cfg
sv_hostname "Black Star RP | Ghanaian-UK Serious RP | Whitelisted"
sets sv_projectName "Black Star RP"
sets sv_projectDesc "Serious Roleplay | London + Accra | Whitelisted Community"
sets tags "roleplay, serious rp, whitelisted, uk, london, ghana, qbcore, drama, immersive"
sets locale "en-GB"
sv_maxclients 16
```

⚠️ **Note:** `sets` (with `s`) makes the value visible in the FiveM master server browser. `set` keeps it server-side only. **Use `sets` for branding fields.**

### ⚠️ Problem We Hit: Corrupted server.cfg From Repeated Edits

After multiple `sed` and `nano` edits over a few hours, our `server.cfg` accumulated:
- Missing quotes
- `sets` prefix dropped on some lines
- Duplicate entries
- Broken syntax

Server refused to start with cryptic errors.

**Fix:** Rewrote it cleanly using a heredoc:

```bash
cp /home/youruser/server/txData/QBCore_XXXXXX.base/server.cfg \
   /home/youruser/server/txData/QBCore_XXXXXX.base/server.cfg.backup-$(date +%H%M)

cat > /home/youruser/server/txData/QBCore_XXXXXX.base/server.cfg << 'EOF'
# (clean config goes here)
EOF
```

**Rule of thumb:** Always backup before editing config files. Especially before chained `sed` commands.

```bash
cp file file.bak-$(date +%H%M)
```

---

## 2.2 Resource Folder Structure

QBCore organises resources into bracketed folders:

```
resources/
├── [qb]/          # Core QBCore resources
│   ├── qb-core/
│   ├── qb-banking/
│   ├── qb-multicharacter/
│   ├── qb-loading/  ← we replace this
│   └── ... 90+ more
├── [standalone]/  # Third-party libs
│   ├── ox_lib/
│   ├── ox_target/
│   └── ox_inventory/
└── [bs]/          # ← OUR custom resources (Black Star)
    └── bs-loading/  # custom loading screen
```

Custom resources go in your own `[bs]/` (or whatever prefix you want). Keeps separation clean.

---

# PART 3 — Custom Loading Screen

This is where Black Star RP became **distinctive**. Players see this for 30–90 seconds every connect — it's prime real estate for branding.

## 3.1 Resource Structure

```
bs-loading/
├── fxmanifest.lua
└── html/
    ├── index.html      (122 lines)
    ├── style.css       (555 lines)
    ├── script.js       (164 lines)
    └── assets/
        └── audio/
            └── juicedaddy-condition.mp3
```

## 3.2 fxmanifest.lua

```lua
fx_version 'cerulean'
game 'gta5'

author 'Bright (oSecurity)'
description 'Black Star RP — custom loading screen'
version '1.0.1'

loadscreen 'html/index.html'
loadscreen_cursor 'yes'

files {
    'html/index.html',
    'html/style.css',
    'html/script.js',
    'html/assets/audio/*.mp3',
}
```

### ⚠️ Problem We Hit: `loadscreen_manual_shutdown 'yes'`

Initial manifest had `loadscreen_manual_shutdown 'yes'`. This tells FiveM that JavaScript will explicitly close the screen. **But our JS didn't have a shutdown call**, so the screen stuck at 95% forever.

**Fix:** Either remove the line entirely (defaults to `'no'` = FiveM auto-closes), or add a JS call like `window.invokeNative('loadingScreenLogout');`. We removed the line.

### ⚠️ Problem We Hit: `ui_page` Conflict

Manifest had:
```lua
ui_page 'html/index.html'
```

This kept the page visible AFTER loading completed (treating it as a UI overlay). **Result:** Loading screen visible during gameplay.

**Fix:** Removed `ui_page` line. Loading screen is NOT a UI page — it's a load screen.

---

## 3.3 Visual Design

We chose:
- **Sleek modern aesthetic** (dark + minimal, white/gold accents)
- **Palette:** Gold #FFD700, Red #B91C1C, Green #047857, Black #0a0a0a (Ghana flag)
- **Looping cinematic feel** with cultural rooting

### Cultural Elements

- **Kente pattern borders** — top + bottom, gold/red/green/black weave via repeating gradient
- **Gold floating particles** — drift upward like dust (CSS-only animation)
- **"Akwaaba"** greeting in big serif (Twi for "Welcome")
- **"Where London meets Accra 🇬🇭🇬🇧"** tagline
- **"NOW PLAYING: JuiceDaddy — Condition"** with animated equaliser bars

### Tips Rotator (every 7s)

Sample:
- "Walk before you run. Roleplay first, action second."
- "Akwaaba — every character has a story. What's yours?"
- "Speak the language. Pidgin, Twi, English — make it real."
- "Sankofa: go back and learn. Read the rules in Discord."
- "London meets Accra — both cultures matter here."

14 tips total. Cycle indefinitely.

---

## 3.4 Music: JuiceDaddy — Condition

### Legal Considerations

⚠️ **Important:** Don't use copyrighted music (Burna Boy, Wizkid, etc.) without rights. Three risks:

1. Streamer content ID strikes on Twitch/YouTube
2. Cfx.re takedown if rights holder reports you
3. Removal from FiveM server list

### Acceptable Sources

- **Your own music** (best — full rights)
- **Royalty-free** (Pixabay Music, Free Music Archive, YouTube Audio Library)
- **Custom commission** (~£50-150 on Fiverr for a custom loop)

In our case, JuiceDaddy is the server owner's artist alias — fully legal.

### File Optimisation

```bash
# Convert WAV → MP3 (smaller file, faster download)
ffmpeg -i condition.wav -b:a 128k juicedaddy-condition.mp3
```

Target: **3–5MB MP3 at 128kbps**. We hit 3.6MB — perfect.

### ⚠️ Problem We Hit: Double Extension

Windows hides extensions by default. After "Save as MP3" we ended up with `juicedaddy-condition.mp3.mp3` (double extension).

**Fix:** Show extensions in Windows Explorer (View → File name extensions), then rename properly.

```powershell
Rename-Item "C:\Users\YourUsername\Downloads\juicedaddy-condition.mp3.mp3" "juicedaddy-condition.mp3"
```

---

## 3.5 Deployment Workflow

```bash
# Create custom resource folder
mkdir -p /home/youruser/server/txData/QBCore_XXXXXX.base/resources/[bs]

# Upload tarball via scp (from Windows)
scp C:\Users\YourUsername\Downloads\bs-loading.tar.gz youruser@YOUR_VPS_IP:/tmp/
scp C:\Users\YourUsername\Downloads\juicedaddy-condition.mp3 youruser@YOUR_VPS_IP:/tmp/

# Extract on Debian
cd /home/youruser/server/txData/QBCore_XXXXXX.base/resources/[bs]
tar -xzf /tmp/bs-loading.tar.gz
mv /tmp/juicedaddy-condition.mp3 bs-loading/html/assets/audio/

# Update server.cfg
nano /home/youruser/server/txData/QBCore_XXXXXX.base/server.cfg
# Add: ensure [bs]
# Add: stop qb-loading

# Restart resource (faster than full server restart)
# In txAdmin Live Console:
# restart bs-loading
```

### ⚠️ Problem We Hit: Client Cache

Even after uploading the new resource and restarting, clients saw the OLD loading screen.

**Why:** FiveM aggressively caches resources locally on the player's PC.

**Fix:** Clear FiveM client cache:

1. Fully close FiveM (kill all processes including FiveM RGL subprocess)
2. Delete folders inside `%localappdata%\FiveM\FiveM.app\data\`:
   - `cache`
   - `server-cache`
   - `server-cache-priv`
3. Reopen FiveM and reconnect

Force re-download. Works reliably.

---

# PART 4 — Bug Fixes

## 4.1 qb-multicharacter Nil Value Error

QBCore's default `qb-multicharacter` resource has a known bug. When players don't have Discord linked to their FiveM account, you see this in console on every connect:

```
SCRIPT ERROR: @qb-multicharacter/server/main.lua:109: 
attempt to index a nil value
```

### The Buggy Code

Line 109 of `qb-multicharacter/server/main.lua`:

```lua
TriggerEvent('qb-log:server:CreateLog', 'joinleave', 'Loaded', 'green', 
    '**' .. GetPlayerName(src) .. '** (<@' .. 
    (QBCore.Functions.GetIdentifier(src, 'discord'):gsub('discord:', '') or 'unknown')
                                              ^^^^^^^^^^^^^
    -- problem: :gsub() called on nil if no Discord linked
```

The `or 'unknown'` is too late — by the time it executes, `:gsub()` has already crashed on nil.

### The Fix

Move `or 'unknown'` BEFORE `:gsub`:

```bash
sed -i "s|(QBCore.Functions.GetIdentifier(src, 'discord'):gsub('discord:', '') or 'unknown')|((QBCore.Functions.GetIdentifier(src, 'discord') or 'unknown'):gsub('discord:', ''))|" \
  /home/youruser/server/txData/QBCore_XXXXXX.base/resources/\[qb\]/qb-multicharacter/server/main.lua
```

Then in txAdmin live console:

```
restart qb-multicharacter
```

Error gone. The `or` now happens BEFORE `:gsub` — so if identifier is nil, it becomes the string `'unknown'`, then `:gsub` runs safely on a string.

---

## 4.2 Currency Localisation ($ → £)

QBCore defaults to `$` everywhere. For UK immersion, change to `£`.

### Files To Patch

The dollar sign is hardcoded in multiple files. Critically, **don't blindly find/replace `$`** — JavaScript uses `$.post()` and `${variable}`, Lua uses `$` for regex anchors. Targeted patching only.

### Fix qb-banking

Three patches:

```bash
# Locale strings
sed -i "s|'\\\$%s cash given'|'£%s cash given'|" \
  /home/youruser/server/txData/QBCore_XXXXXX.base/resources/\[qb\]/qb-banking/locales/en.lua
sed -i "s|'\\\$%s cash received'|'£%s cash received'|" \
  /home/youruser/server/txData/QBCore_XXXXXX.base/resources/\[qb\]/qb-banking/locales/en.lua

# Server log message
sed -i "s|deposit of \*\*\\\$%s\*\*|deposit of \*\*£%s\*\*|" \
  /home/youruser/server/txData/QBCore_XXXXXX.base/resources/\[qb\]/qb-banking/server.lua

# HTML balance display (changes >$ to >£, leaves ${} template literals alone)
sed -i 's|>\$|>£|g' \
  /home/youruser/server/txData/QBCore_XXXXXX.base/resources/\[qb\]/qb-banking/html/index.html
```

### Fix qb-multicharacter (character select screen)

```bash
sed -i 's|<span class="stat-value">\$|<span class="stat-value">£|g' \
  /home/youruser/server/txData/QBCore_XXXXXX.base/resources/\[qb\]/qb-multicharacter/html/index.html
```

### Restart Resources + Clear Client Cache

```
restart qb-banking
restart qb-multicharacter
```

Then **clear FiveM client cache** (same as before — see section 3.5).

### What's Still $ After Patching

| Location | Resource | Easy to fix? |
|---|---|---|
| Character select | qb-multicharacter | ✅ Done |
| Bank app | qb-banking | ✅ Done |
| HUD cash widget | qb-hud | TODO |
| Shop UIs | qb-shops | TODO |
| Phone wallet | qb-phone | TODO |
| Pause menu (BANK $0) | FiveM native | ❌ Can't fix — Rockstar's UI |

The pause menu's "BANK $0 CASH $0" is FiveM's native HUD — **don't waste time trying to fix it.** Players will ignore it.

---

## 4.3 In-Game Admin Permissions

After deployment, you'll want admin access to test things.

### Find Your License Identifier

Connect to the server. In txAdmin → **Players** tab → click your character → copy the `license:` identifier. Should look like:

```
license:YOUR_LICENSE_HASH_40_CHARS
```

40 characters of hex (SHA1 hash).

### Add To server.cfg

```cfg
add_principal identifier.license:YOUR_HASH_HERE qbcore.god
add_principal identifier.license:YOUR_HASH_HERE group.admin
```

### Verify The Hash Saved Correctly

```bash
awk '/add_principal identifier.license:/ {split($2, a, ":"); print "Length:", length(a[2])}' \
  /home/youruser/server/txData/QBCore_XXXXXX.base/server.cfg
```

Should print `Length: 40` for each line.

### **Critical: Restart The Server**

Permissions only load on server start. txAdmin → **Restart Server**. Wait 60-90 seconds for 🟢.

### Test In-Game

Press T in chat:

```
/admin                          # Open admin menu UI
/givemoney 3 cash 100000        # 3 = your server ID, NOT your citizen ID
/setjob 3 police 4              # rank 4 = boss/chief
/godmode                        # Toggle invincibility
/heal                           # Full health
/noclip                         # Walk through walls
/giveitem 3 phone 1             # Give yourself a phone
```

### ⚠️ Problem We Hit: "All arguments must be filled out"

This means the command IS recognised (good — your permissions work) but you typed wrong arguments.

QBCore commands need specific arguments:
- `/givemoney [serverID] [moneytype] [amount]` (NOT just `/cash`)
- `/setjob [serverID] [job] [grade]` (need server ID, NOT citizen ID)

### Find Your Server ID

In txAdmin → **Players** dropdown (top-right) → look for your name with a small number next to it. **That's your server ID.** It changes per session.

Yours might be 1, 2, 3, 5, 15… depends on connection order.

---

# PART 5 — Discord Setup

A FiveM server without a Discord is invisible. This is foundational community work.

## 5.1 Server Creation & Structure

### Create The Server

1. Discord → click `+` button (left sidebar) → **Create My Own** → **For a club or community**
2. Name: `Black Star RP`

### Recommended Channel Structure

```
📌 INFORMATION (read-only)
   #📜rules
   #📢announcements
   #ℹ️server-info
   #🆕updates
   #❓-faq

📋 ONBOARDING
   #-welcome
   #-apply
   #-tickets

🇬🇭 COMMUNITY
   #-street-chat
   #-memes
   #-music
   #GH-ghana-talk
   #GB-uk-talk

🎮 IN-GAME
   #-server-status     ← txAdmin bot posts here
   #-report-player
   #-jobs
   #-whips-market

🔊 VOICE
   General Voice
   🎤 Music Studio
   🚓 Police HQ
   🏥 EMS Base
   🌿 AFK

👑 STAFF
   #-staff-chat
   #-logs
   #-reports

🔒 STAFF ONLY
   #-admin-chat
   #-dev-chat

🎫 TICKETS (private)
   (auto-created by Ticket Tool)
```

### Security Settings

Server Settings → **Safety Setup**:
- **Verification Level:** High (must be member 10+ minutes)
- **Explicit Media Filter:** Scan all members
- **2FA Requirement for Moderation:** ON

These prevent bot raids and account compromises.

---

## 5.2 txAdmin Discord Bot

txAdmin includes Discord integration that posts auto-updating server status.

### Create The Bot Application

1. https://discord.com/developers/applications → **New Application**
2. Name: `Black Star RP txAdmin`
3. Bot tab → **Reset Token** → copy immediately (only shows once!)
4. Toggle ALL **Privileged Gateway Intents** ON:
   - ✅ Presence Intent
   - ✅ Server Members Intent (this is `GUILD_MEMBERS`)
   - ✅ Message Content Intent

### Generate Invite URL

1. OAuth2 → **URL Generator**
2. **Scopes:** tick `bot` and `applications.commands`
3. **Bot Permissions:** tick:
   - View Channels
   - Send Messages
   - Embed Links
   - Read Message History
   - Use Slash Commands
   - Mention @everyone
4. **DON'T tick** "Manage Messages" — txAdmin will refuse to start with this dangerous permission
5. Copy URL → paste in browser → authorise to your server

### Configure In txAdmin

txAdmin web panel → **Settings** → **Discord Bot**:
- **Enable Discord Bot:** ON
- **Bot Token:** paste
- **Guild ID:** right-click your Discord server → **Copy Server ID** (need Developer Mode enabled in Discord settings)
- **Status Embed Channel:** right-click `#-server-status` → **Copy Channel ID**

Save. Within 30 seconds the bot goes online and posts an auto-updating status embed.

### ⚠️ Problem We Hit: GUILD_MEMBERS Intent

txAdmin error: "This bot does not have a required privileged intent. The bot requires the GUILD_MEMBERS intent."

**Fix:** Discord Developer Portal → Bot tab → toggle **Server Members Intent** ON → Save.

### ⚠️ Problem We Hit: Manage Messages = Dangerous Permission

txAdmin error: "This bot has dangerous permissions (ManageMessages) and for your safety the bot has been disabled."

**Why:** If your bot token leaks, an attacker with `Manage Messages` can delete all messages in your server.

**Fix:** Server Settings → Roles → click the bot's role → Permissions → uncheck **Manage Messages**. txAdmin then starts.

---

## 5.3 Ticket Tool For Whitelist Applications

Industry-standard ticket bot. Players click "Apply Now" → private channel created → bot asks questions → staff review → approve/deny.

### Setup

1. Visit https://ticket.bot → **Add to Discord** → authorise to Black Star RP
2. Visit https://dashboard.ticket.bot (or via `tickettool.xyz`) → log in with Discord
3. Select Black Star RP server

### Configuration Steps

**Server Configs → General:**
- Default ticket category: **🎟️ TICKETS**
- Transcript Channel: `#black-star-applications` (where closed tickets archive)
- Log Channel: `#-logs`

**Panel Configs → Create Panel → Configure:**
- General → Support Roles: tick **Owner** (your role)
- Category → Open + Closed: **🎟️ TICKETS**
- Panel → Channel: `#-apply`
- Panel → Title: `🌟 BLACK STAR RP — APPLICATION 🇬🇭🇬🇧`
- Panel → Description: rules + requirements
- Buttons → Add Button → Label: `Apply Now`, Style: Green, Action: Open Ticket
- Logging → `#-logs`
- Transcript → `#black-star-applications`

### Send Panel To Discord

Click the **"Send"** button at top of panel page. Panel message appears in `#-apply` with the green "Apply Now" button.

### ⚠️ Problem We Hit: Category Permission Issues

Bot error: "Missing required permissions for @Ticket Tool: Category 🎟️ TICKETS is missing or blocking permissions: ViewChannel"

**Why:** Our TICKETS category was created with @everyone "View Channel" denied (correctly hiding tickets from regular members), but Ticket Tool wasn't explicitly given access.

**Fix:** Right-click TICKETS category → Edit Category → Permissions:
1. Click "Add Members or Roles" → add `Ticket Tool`
2. Set ALL these to ✅ for Ticket Tool:
   - View Channel
   - Manage Channels
   - Manage Permissions
   - Send Messages
   - Embed Links
   - Read Message History
   - Manage Messages
3. Keep @everyone View Channel ❌ (hides from regular members)
4. Save Changes

### ⚠️ Problem We Hit: Empty Ticket Channel After Creation

Bot creates channel but doesn't post welcome message. Same root cause: bot lacks Send Messages in the new channel.

**Fix:** Ensure the category permissions above include **Send Messages** for Ticket Tool. Channels inherit from category.

---

# PART 6 — Operational Lessons

## 6.1 Always Use A Password Manager

We got locked out twice during this build because of forgotten passwords. **Use Bitwarden (free) from day one** and save:

- Debian SSH/sudo password
- MariaDB root password
- MariaDB fivem user password
- txAdmin admin password
- Cfx.re portal account
- Cfx.re licence key
- Discord bot token
- Email accounts

Takes 15 minutes. Saves hours of recovery later.

## 6.2 Backup Before Editing Configs

```bash
cp file file.bak-$(date +%H%M)
```

Before any chained `sed` command, before any `nano` session, before any deployment. **Always.**

We corrupted our `server.cfg` once via accumulated edits. Without backups we'd have rebuilt from scratch.

## 6.3 Verify After Editing

```bash
# Did the patch actually save?
grep "expected_text" file
```

`sed` can fail silently due to escaping issues. Always verify.

## 6.4 One Careful Start, Then Debug

Auto-restart loops compound problems. Bad config → restart loop → rate limits → cool-off period.

When changing config, **disable txAdmin auto-restart**, do one start, debug, fix. Then re-enable.

## 6.5 Use `screen` Or `nohup` For Persistence

Never run FiveM in a foreground terminal session — when you log out, it dies.

```bash
# Option A: nohup (simple)
nohup bash run.sh > ~/server.log 2>&1 &

# Option B: screen (interactive)
screen -S fivem
bash run.sh
# Detach: Ctrl+A then D
# Reattach: screen -r fivem
```

## 6.6 File Transfer Methods

| Need | Tool |
|---|---|
| Transfer file Windows → Linux | WinSCP (GUI) or `scp` (PowerShell) |
| Edit file on Linux | `nano` (simple) or `vim` (advanced) |
| Move within Linux | `cp`, `mv`, `rsync` |
| Download from internet | `wget`, `curl` |
| Sensitive paste | `read -s VAR` then verify length |

## 6.7 Cache-Busting On The FiveM Client

Whenever you change loading screens, HUD elements, phone UIs, or any HTML/CSS/JS resource — clear FiveM client cache:

1. Close FiveM completely (Task Manager → end FiveM_GTAProcess.exe AND FiveM RGL subprocess)
2. Delete `%localappdata%\FiveM\FiveM.app\data\cache` AND `server-cache`
3. Reopen FiveM and reconnect

Without this, you'll see old cached versions despite server-side changes.

## 6.8 Two Different Admin Systems

Don't confuse:

| System | Where | What It Does |
|---|---|---|
| **txAdmin admins** | Web panel → Admins tab | Login to txAdmin web interface |
| **In-game QBCore admins** | server.cfg `add_principal` | Use `/admin`, `/car`, `/cash` etc. in-game |

You're already a master txAdmin admin. To use `/admin` in-game, you need to add yourself via `add_principal identifier.license:HASH qbcore.god` in server.cfg.

---

# PART 7 — Reference: Common Commands

## 7.1 Server Health Check

```bash
# Process running?
ps aux | grep -E "FXServer|txAdmin" | grep -v grep | wc -l
# Should return 4

# Port listening?
ss -tlnp | grep 30120

# Server status JSON
curl -s http://localhost:30120/dynamic.json | python3 -m json.tool
```

## 7.2 Watch Logs Live

```bash
# txAdmin master log
tail -f ~/txadmin.log

# Or via web panel: txAdmin → Live Console
```

## 7.3 Restart Just A Resource (vs Full Server)

In txAdmin Live Console (input box at bottom):

```
restart bs-loading
restart qb-banking
restart qb-multicharacter
```

5 seconds vs 60-90 seconds for full server restart.

## 7.4 In-Game Admin Cheat Sheet (QBCore)

| Command | Effect |
|---|---|
| `/admin` | Open admin menu |
| `/givemoney [id] cash [amount]` | Add money |
| `/setjob [id] [job] [grade]` | Change job |
| `/godmode` | Invincibility toggle |
| `/heal` | Full health |
| `/noclip` | Free-fly mode |
| `/giveitem [id] [item] [amount]` | Spawn item |
| `/announce [message]` | Broadcast to all |
| `/tpm` | Teleport to map waypoint |
| `/spectate` | Watch other players |

`[id]` = your server ID (not Citizen ID), find via txAdmin Players tab.

---

# PART 8 — What's Next After This Guide

Things you'd typically do AFTER initial setup:

| Task | Time | Cost |
|---|---|---|
| UK police vehicles pack | 1h | £30 (paid) or free (lower quality) |
| Custom server rules | 1h | Free |
| Server-side spawn customisation | 1h | Free |
| Custom MLOs (interiors) | 4h+ | £20-100 each |
| Black Star logo design | 2h | Free (Canva) or £20 (Fiverr) |
| Real social media URLs in loading screen | 30m | Free |
| TikTok content strategy | ongoing | Free |
| Ghanaian-themed businesses (jollof shop, etc.) | 2-4h | Free |
| Whitelist enforcement | 30m | Free |
| Background videos for loading screen | 1h | Free (Pexels royalty-free) |

---

# Appendix A: Black Star RP Final Specs

| Component | Value |
|---|---|
| Hosting | Debian VPS, 8GB RAM |
| FiveM artifacts | Latest recommended (build 3095) |
| Framework | QBCore (txAdmin recipe deployed) |
| Database | MariaDB 11.8 |
| Players capacity | 16 |
| Loading screen | bs-loading v1.0.1 (custom) |
| Music | JuiceDaddy — Condition (3.6MB MP3) |
| Discord | Black Star RP server |
| Bots | txAdmin (Discord), Ticket Tool |
| Server URL | `your-server-id.users.cfx.re` |

---

# Appendix B: Useful Resources

## Documentation
- FiveM Docs: https://docs.fivem.net
- QBCore Docs: https://docs.qbcore.org
- ox_lib Docs: https://overextended.dev

## Free Resources
- ox_lib, ox_target, ox_inventory, oxmysql: https://github.com/overextended
- QBCore: https://github.com/qbcore-framework
- FiveM Forums: https://forum.cfx.re

## Asset Sources
- Free vehicles: GTA5-Mods.com, FiveM forums
- Free MLOs: GitHub search "FiveM MLO free"
- Royalty-free music: Pixabay Music, Free Music Archive
- Free stock images/videos: Pexels.com, Unsplash.com

## Community
- QBCore Discord (search "QBCore official Discord")
- ox Discord
- FiveM Cfx.re Discord

---

# Final Reflection

This server went from "fresh Debian VPS" to "branded, working FiveM RP server" across two days of work. The path wasn't smooth — we hit:

- ✗ Rate limits from bad licence key paste
- ✗ Server.cfg corruption from chained edits
- ✗ Loading screen stuck at 95%
- ✗ Old loading screen showing despite restart
- ✗ qb-multicharacter nil errors
- ✗ Currency change cache issues
- ✗ Discord bot rejecting due to permissions
- ✗ Ticket Tool category permission failures

Each problem looked terminal in the moment. None actually were.

The cultural authenticity (Ghanaian-UK, JuiceDaddy soundtrack, Akwaaba greeting, Kente borders) is what makes Black Star RP genuinely distinctive. Most FiveM servers are NoPixel clones or generic Los Santos. **A server that respects and celebrates a specific culture properly stands out.**

If you're building something similar — your moat isn't your hosting or your script collection. It's your concept, your consistency, and your willingness to grind through the inevitable problems.

Good luck. 🇬🇭🇬🇧⭐

— Bright (JuiceDaddy), oSecurity Ltd
