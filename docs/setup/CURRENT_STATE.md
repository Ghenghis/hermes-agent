# Current State — Live Configuration Snapshot

> **Last Updated:** April 15, 2026  
> **Status:** ✅ All 5 bots operational and responding in DaveAI Discord server

---

## Container Status

| Container | Status | Discord Bot | Home Channel | Responding? |
|-----------|--------|-------------|--------------|-------------|
| hermes1 | ✅ Running | Adam_Hermes_Bot | #planning | ✅ Yes |
| hermes2 | ✅ Running | Adam_Hermes2_Bot | #planning | ✅ Yes |
| hermes3 | ✅ Running | Adam_Hermes3_Bot | #design | ✅ Yes |
| hermes4 | ✅ Running | Adam_Hermes4_Bot | #issues | ✅ Yes |
| hermes5 | ✅ Running | Adam_Hermes5_Bot | #problems | ✅ Yes |

---

## hermes1 — Adam_Hermes_Bot

### .env
```env
TELEGRAM_BOT_TOKEN=${TELEGRAM_BOT_1_TOKEN}
TELEGRAM_ALLOWED_USERS=8673559746
DISCORD_BOT_TOKEN=${DISCORD_BOT_1_TOKEN}
DISCORD_HOME_CHANNEL=1494088574205952161
DISCORD_REQUIRE_MENTION=false
DISCORD_AUTO_THREAD=false
MINIMAX_API_KEY=YOUR_MINIMAX_API_KEY
MINIMAX_BASE_URL=https://api.minimax.io/anthropic
TERMINAL_ENV=local
TERMINAL_TIMEOUT=120
DISCORD_ALLOWED_USERS=152902527518507008
```

---

## hermes2 — Adam_Hermes2_Bot

### .env
```env
TELEGRAM_BOT_TOKEN=${TELEGRAM_BOT_2_TOKEN}
TELEGRAM_ALLOWED_USERS=8673559746
DISCORD_BOT_TOKEN=${DISCORD_BOT_2_TOKEN}
DISCORD_HOME_CHANNEL=1494088574205952161
DISCORD_REQUIRE_MENTION=false
DISCORD_AUTO_THREAD=false
MINIMAX_API_KEY=YOUR_MINIMAX_API_KEY
MINIMAX_BASE_URL=https://api.minimax.io/anthropic
TERMINAL_ENV=local
TERMINAL_TIMEOUT=120
DISCORD_ALLOWED_USERS=152902527518507008
```

---

## hermes3 — Adam_Hermes3_Bot

### .env
```env
TELEGRAM_BOT_TOKEN=${TELEGRAM_BOT_3_TOKEN}
TELEGRAM_ALLOWED_USERS=8673559746
DISCORD_BOT_TOKEN=${DISCORD_BOT_3_TOKEN}
DISCORD_HOME_CHANNEL=1494088636180729978
DISCORD_REQUIRE_MENTION=false
DISCORD_AUTO_THREAD=false
MINIMAX_API_KEY=YOUR_MINIMAX_API_KEY
MINIMAX_BASE_URL=https://api.minimax.io/anthropic
TERMINAL_ENV=local
TERMINAL_TIMEOUT=120
DISCORD_ALLOWED_USERS=152902527518507008
```

---

## hermes4 — Adam_Hermes4_Bot

### .env
```env
TELEGRAM_BOT_TOKEN=${TELEGRAM_BOT_4_TOKEN}
TELEGRAM_ALLOWED_USERS=8673559746
DISCORD_BOT_TOKEN=${DISCORD_BOT_4_TOKEN}
DISCORD_HOME_CHANNEL=1494088669009543188
DISCORD_REQUIRE_MENTION=false
DISCORD_AUTO_THREAD=false
MINIMAX_API_KEY=YOUR_MINIMAX_API_KEY
MINIMAX_BASE_URL=https://api.minimax.io/anthropic
TERMINAL_ENV=local
TERMINAL_TIMEOUT=120
DISCORD_ALLOWED_USERS=152902527518507008
```

---

## hermes5 — Adam_Hermes5_Bot

### .env
```env
TELEGRAM_BOT_TOKEN=${TELEGRAM_BOT_5_TOKEN}
TELEGRAM_ALLOWED_USERS=8673559746
DISCORD_BOT_TOKEN=${DISCORD_BOT_5_TOKEN}
DISCORD_HOME_CHANNEL=1494088708348055652
DISCORD_REQUIRE_MENTION=false
DISCORD_AUTO_THREAD=false
MINIMAX_API_KEY=YOUR_MINIMAX_API_KEY
MINIMAX_BASE_URL=https://api.minimax.io/anthropic
TERMINAL_ENV=local
TERMINAL_TIMEOUT=120
DISCORD_ALLOWED_USERS=152902527518507008
```

---

## Shared config.yaml — discord section (all containers)

```yaml
discord:
  require_mention: false
  free_response_channels: ''
  allowed_channels: ''
  auto_thread: false
  reactions: true
```

---

## Shared config.yaml — model section (all containers)

```yaml
model:
  default: MiniMax-M2.7-highspeed
  provider: minimax
  base_url: https://api.minimax.io/anthropic
```

---

## VPS Resource State

| Resource | Total | Used | Free |
|----------|-------|------|------|
| RAM | 16 GiB | ~4 GiB | ~11 GiB |
| Swap | 4 GiB | ~1 MB | ~4 GiB |
| Disk (/) | 193 GB | 163 GB | 30 GB |

> ⚠️ Disk is at 85% used. Run `docker system prune` periodically to free space.

---

## Discord Channel Permissions State

| Channel | Bots Can Access? | Notes |
|---------|-----------------|-------|
| #general | ❌ No | `@everyone` has `VIEW_CHANNEL` denied |
| #planning | ✅ Yes | No restricting overwrites |
| #design | ✅ Yes | No restricting overwrites |
| #issues | ✅ Yes | No restricting overwrites |
| #problems | ✅ Yes | No restricting overwrites |

---

## Known Issues / Pending Actions

| # | Issue | Priority | Action Needed |
|---|-------|----------|---------------|
| 1 | `#general` blocks bots | Medium | Fix in Discord: Edit Channel → Permissions → @everyone → View Channel → Allow |
| 2 | Slash commands fail to sync | Low | Non-breaking; no action needed |
| 3 | hermes1 & hermes2 both monitor #planning | Low | Separate to different channels once #general is fixed |
| 4 | Disk at 85% | Medium | Run `docker system prune` on VPS, check large files |

---

## Files Created During Setup

Located in `C:\Users\Admin\Downloads\VPS\`:

| Script | Purpose |
|--------|---------|
| `configure_discord.py` | Writes Discord env vars to all 5 containers |
| `fix_config_yaml.py` | Patches config.yaml discord section on all containers |
| `fix_discord_users.py` | Adds DISCORD_ALLOWED_USERS to all containers |
| `reassign_channels.py` | Moves hermes1 home channel from #general to #planning |
| `verify_bot_vps.py` | Checks bot guild membership via REST API |
| `test_bot_send.py` | Sends test message to a channel via bot token |
| `check_after_message.py` | Reads recent logs from all 5 containers |
| `generate_invite_urls.py` | Generates OAuth2 invite URLs for all bots |
| `debug_discord.py` | Reads logs + .env + gateway state for hermes1 |
| `inspect_on_message.py` | Inspects discord.py on_message handler code |
