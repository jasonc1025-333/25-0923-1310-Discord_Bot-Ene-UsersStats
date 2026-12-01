# Discord Analytics Bot — Setup & User Guide

# IMPORTANT NOTES
- jwc 25-1115-2100 For 'news_main', '!stats' failed to retrieve full_history, 
  - so needed to increase 'History Scan Limit' from 1,000 to 10,000 and deleting '12-DiscordBot-Users_Stats-DataReport_Output.json' to force a new full-rescan  

A Discord analytics bot that tracks user activity (messages, emoji reactions given/received) in real-time and generates reports.

---

## 📋 Two Scripts — What They Do

| Script | Purpose | How It Runs |
|--------|---------|-------------|
| `11-DiscordBot-Users_Stats-RunMe-ForDiscordUsers.py` | **Live Discord bot** — responds to `!stats` commands in Discord channels | Runs 24/7 as a systemd service (auto-starts on boot) |
| `01-DiscordBot-Users_Stats-RunMe-ForAdminExternalConsole.py` | **Admin report** — one-time scan, outputs stats to terminal | Run manually when needed |

---

## 🎮 Discord Bot Commands

Type these in any Discord channel where the bot has access:

| Command | Description |
|---------|-------------|
| `!stats_help` | Show all available commands |
| `!stats` | Top 50% leaderboard (messages, reactions given/received) |
| `!stats 25` | Top 25% of users |
| `!stats 100` | All users |
| `!stats_mini` | Channel summary (total messages, reactions, active users) |
| `!stats_user` | Your own stats |
| `!stats_user @someone` | Another user's stats |
| `!stats_range 2025-01-01 2025-12-31` | Leaderboard for a date range |
| `!stats_range 2025-06-01` | Leaderboard from a date to now |
| `!stats_user_range 2025-01-01 2025-12-31` | Your stats for a date range |
| `!stats_user_range 2025-01-01 2025-12-31 @user` | User's stats for a date range |
| `!stats_server` | Server-wide leaderboard (ALL channels) |
| `!stats_server 2025-01-01 2025-12-31` | Server-wide for a date range |
| `!stats_server 2025-06-01` | Server-wide from a date to now |
| `!find_emoji 👍` | Find messages with a specific emoji reaction |
| `!find_emoji ⭐ 10` | Find up to 10 messages with ⭐ (max: 50) |

### What's Tracked
- **Messages** posted per user, per channel
- **Reactions Given** — emoji reactions each user gives to others' messages
- **Reactions Received** — emoji reactions each user's messages receive
- Tracking happens in **real-time** as users post and react
- Bot messages are excluded from analytics
- Data stored in `12-DiscordBot-Users_Stats-DataReport_Output.json`

### Smart Scanning
The first time you run a stats command in a channel, the bot **automatically scans** up to 10,000 recent messages to build historical data. After that, everything is tracked in real-time.

### Debug Commands (only when DEBUG_MODE=true in .env)
| Command | Description |
|---------|-------------|
| `!debug_data` | Show current analytics data structure |
| `!debug_reactions` | Post a test message with reactions |
| `!debug_clear` | ⚠️ Clear ALL analytics data |

---

## 🔧 Setup Instructions

### 1. Create a Discord Bot

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications)
2. Click "New Application" and give it a name
3. Go to the **"Bot"** section in the left sidebar (NOT "General Information")
4. Click "Add Bot" if you haven't already
5. Under the "Token" section, click "Reset Token" or "Copy" to get your bot token
   - **Important**: This is NOT the Application ID or Public Key from "General Information"
   - The bot token is a long string that looks like: `MTQ...Z_0`
         - 25-1109-1100 `MTQ...Z_0`
         - 25-1110-2030 'MTQ...f7E'
         - 25-1110-2100 For Render.com, Move to its 'Environment Variable: DISCORD_BOT_TOKEN' 
            - *** For Security, if keep in GitHub, have repository be private.

   - You may need to click "Reset Token" to generate a new one if this is your first time
6. Copy this token (you'll need this for the .env file)

### 2. ⚠️ CRITICAL: Enable Privileged Gateway Intents

In the Discord Developer Portal, go to your bot's **"Bot"** section and enable:

- ✅ **Message Content Intent** — Required for reading message content and `!` commands
- ✅ **Server Members Intent** — Required for accessing member information

**Without these, the bot will connect but commands will NOT work.**

### 3. Set Bot Permissions and Invite Bot to Server

In the Discord Developer Portal, go to **"OAuth2" > "URL Generator"**:

1. **Select Scopes:** Check the `bot` checkbox

2. **Select Bot Permissions:**
   - ✅ `View Channels` — **CRITICAL: Bot cannot see or respond in channels without this**
   - ✅ `Send Messages`
   - ✅ `Read Message History`
   - ✅ `Embed Links`
   - ✅ `Add Reactions`
   - ✅ `Use External Emojis`
   - ✅ `Use Slash Commands`

3. **Copy the Generated URL** at the bottom of the page
   - Our bot's URL: `https://discord.com/oauth2/authorize?client_id=1437143803046793378&permissions=2147829824&integration_type=0&scope=bot`
         - 25-1110-1030 https://discord.com/oauth2/authorize?client_id=1437143803046793378&permissions=2147829824&integration_type=0&scope=bot
      - Click the "Copy" button next to this URL

4. **Paste the URL into your browser**, select your Discord server, and click **"Authorize"**

5. **Verify:** The bot should appear in your server's member list (offline until the bot code is running)

**Important:** You must have "Manage Server" or administrator permissions to invite bots.

### 4. 🔒 For Private Channels — Add Bot Access

By default, the bot can only see public channels. **For private channels, you must manually grant access:**

1. Right-click the private channel → **Edit Channel**
2. Go to the **Permissions** tab
3. Click **+ Add members or roles**
4. Search for and add **Bot-Ene-UsersStats** (the bot's auto-created role)
5. Set these to ✅ (green checkmark):
   - **View Channel** — Bot must have this or it cannot see the channel at all
   - **Send Messages**
   - **Read Message History**
   - **Embed Links**

**⚠️ If the bot shows "offline" in a channel or doesn't respond to commands, check that "View Channel" is enabled for the bot's role in that channel.**

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure Environment Variables

```bash
# Copy the template
cp .env.TEMPLATE-BLANK .env-SecretDiscordBotToken-NotPublishToGithub

# Edit and add your bot token
nano .env-SecretDiscordBotToken-NotPublishToGithub
```

Add this content:
```
DISCORD_BOT_TOKEN=your_actual_bot_token_here
DEBUG_MODE=true
RENDER_DOT_COM__WEB_SERVICE=false
```

### 7. Run the Bot

**Option A: As a systemd service (recommended — auto-starts on boot):**
```bash
sudo systemctl start discord-bot-usersstats.service
sudo systemctl enable discord-bot-usersstats.service
```
See `00c-README-Stage_03-Setup_AutoStart_on_Boot.md` for full setup.

**Option B: Manually:**
```bash
venv/bin/python 11-DiscordBot-Users_Stats-RunMe-ForDiscordUsers.py
```

**Option C: Admin console report (one-time):**
```bash
venv/bin/python 01-DiscordBot-Users_Stats-RunMe-ForAdminExternalConsole.py
# With date filters:
venv/bin/python 01-DiscordBot-Users_Stats-RunMe-ForAdminExternalConsole.py --start=2025-01-01 --end=2025-12-31
```

---

## ⚙️ Service Management

```bash
sudo systemctl status discord-bot-usersstats.service    # Check if running
sudo systemctl restart discord-bot-usersstats.service   # Restart after code changes
sudo systemctl stop discord-bot-usersstats.service      # Stop the bot
sudo journalctl -u discord-bot-usersstats.service -f    # Live logs
sudo journalctl -u discord-bot-usersstats.service -n 50 # Last 50 log lines
```

---

## 🔑 Bot Role vs. Bot Member

When you invite a bot, Discord creates **both automatically**:

| | **Role** (e.g., "Bot-Ene-UsersStats") | **Member** |
|---|---|---|
| **What it is** | A set of permissions | The bot's account in the server |
| **Where to configure** | Server Settings → Roles | Auto-managed by Discord |
| **Relationship** | Controls what the bot can do | The bot itself — always has at least @everyone role |

They work together — you configure the **role** to control the bot's **permissions**, and the **member** is the bot's presence in the server.

---

## 🛠️ Troubleshooting

### Bot is online but doesn't respond to commands
- **Most common cause:** "View Channels" permission is OFF for the bot's role in that channel
- Fix: Right-click channel → Edit Channel → Permissions → Add bot role → Enable "View Channel"
- Also verify **Message Content Intent** is enabled in [Discord Developer Portal](https://discord.com/developers/applications) → Bot section

### Bot shows offline
- Check if the service is running: `sudo systemctl status discord-bot-usersstats.service`
- If not running, start it: `sudo systemctl start discord-bot-usersstats.service`
- Check logs for errors: `sudo journalctl -u discord-bot-usersstats.service -n 50`

### Bot crashes with JSONDecodeError
- The data file `12-DiscordBot-Users_Stats-DataReport_Output.json` may be corrupted or empty
- Fix: Delete it and restart: `rm 12-DiscordBot-Users_Stats-DataReport_Output.json && sudo systemctl restart discord-bot-usersstats.service`
- The bot will recreate the file and rebuild data via smart scanning

### Script fails with "privileged intents" error
- Go to Discord Developer Portal → Your Bot → Bot section
- Enable "Message Content Intent" and "Server Members Intent"
- Save changes and restart the bot

### Bot token errors
- Verify the bot token is correct in `.env-SecretDiscordBotToken-NotPublishToGithub`
- Make sure you're using the bot token from the "Bot" section, not Application ID
- Try regenerating the bot token if needed

---

## 📊 Admin Console Report

The standalone admin report (`01-DiscordBot-Users_Stats-RunMe-ForAdminExternalConsole.py`) runs once and generates:

- **Summary Statistics**: Total users, channels, messages, and reactions
- **Top 10 Leaderboards**: Message senders, reaction givers, and reaction receivers
- **Detailed User Reports**: Complete stats for each user in alphabetical order
- **Emoji Analysis**: Top emojis given and received per user
- **Channel Activity**: Number of channels each user is active in
- **Data Export**: Saved to `02-DiscordBot-Users_Stats-DataReport_Output.json`

### How It Works

1. Connects to Discord using your bot token
2. Scans ALL channels in ALL servers the bot has access to
3. Analyzes ALL historical messages and reactions
4. Generates a comprehensive terminal report
5. Saves data to JSON
6. Automatically terminates when complete

### Sample Output

```
📊 DISCORD ANALYTICS - COMPREHENSIVE ADMIN REPORT

📈 SUMMARY STATISTICS
Total Users Tracked: 42
Total Channels: 8
Total Messages: 2,847

🏆 TOP 10 LEADERBOARDS
💬 Top Message Senders:
   1. Alice    287 messages
   2. Bob      234 messages

👥 DETAILED USER STATISTICS
📊 Alice (ID: 123456789)
   💬 Messages: 287
   👍 Reactions Given: 145
   ⭐ Reactions Received: 423
   🎯 Top Emojis Given: 👍(67), ❤️(34), 😂(23)
```

---

## 📂 Project Files

```
25-0923-1310-Discord_Bot-Ene-UsersStats/
├── 00a-README-Stage_01-Setup_DiscordBot.md        # This file
├── 00b-README-Stage_02-Setup_LinuxOs.md           # Linux setup guide
├── 00c-README-Stage_03-Setup_AutoStart_on_Boot.md # Systemd auto-start setup
├── 01-...-ForAdminExternalConsole.py              # Admin report (run manually)
├── 11-...-ForDiscordUsers.py                      # Live Discord bot (runs 24/7)
├── 12-...-DataReport_Output.json                  # Bot's analytics data (auto-created)
├── requirements.txt                                # Python dependencies
├── .env-SecretDiscordBotToken-NotPublishToGithub  # Bot token (secret, not in git)
├── .env.TEMPLATE-BLANK                            # Template for .env file
├── venv/                                           # Python virtual environment
├── logs/                                           # Bot log files
└── 10-SetupFileFor-etc_systemd_system/            # Systemd service file
```

---

## 🔐 Privacy & Security

- ✅ Bot token stored in `.env` file (excluded from git)
- ✅ Admin reports only appear in your terminal
- ✅ Data stored locally on your machine
- ✅ Bot messages excluded from analytics

---

**Bot:** Bot-Ene-UsersStats  
**Server:** EnE  
**GitHub:** https://github.com/jasonc1025-333/25-0923-1310-Discord_Bot-Ene-UsersStats  
**Last Updated:** November 30, 2026
