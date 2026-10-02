# Hermes Agent Discord Bots — DaveAI Server Setup

> **Status: ✅ FULLY OPERATIONAL** — All 5 bots responding in DaveAI Discord server as of April 15, 2026.

## Overview

This documents the complete setup of 5 Hermes AI agent bots deployed on a Hostinger VPS, integrated into the **DaveAI** Discord server. Each bot runs in its own Docker container and uses MiniMax as the LLM provider.

---

## Architecture

```
Hostinger VPS (YOUR_VPS_IP)
├── Docker Container: hermes1  →  Adam_Hermes_Bot   (Discord)
├── Docker Container: hermes2  →  Adam_Hermes2_Bot  (Discord)
├── Docker Container: hermes3  →  Adam_Hermes3_Bot  (Discord)
├── Docker Container: hermes4  →  Adam_Hermes4_Bot  (Discord)
└── Docker Container: hermes5  →  Adam_Hermes5_Bot  (Discord)

Each container also has a Telegram bot token configured.

LLM Provider: MiniMax (MiniMax-M2.7-highspeed)
  └── Endpoint: https://api.minimax.io/anthropic
```

---

## Quick Reference

| Bot | Container | Discord Channel | Bot ID |
|-----|-----------|-----------------|--------|
| Adam_Hermes_Bot | hermes1 | #planning | 1494078675690455171 |
| Adam_Hermes2_Bot | hermes2 | #planning | 1494080340871090197 |
| Adam_Hermes3_Bot | hermes3 | #design | 1494080703678382200 |
| Adam_Hermes4_Bot | hermes4 | #issues | 1494081008138588220 |
| Adam_Hermes5_Bot | hermes5 | #problems | 1494081142230618262 |

**Allowed Discord User:** Ghenghis — ID `152902527518507008`

---

## Documents in This Folder

| File | Description |
|------|-------------|
| [DISCORD_BOTS.md](./DISCORD_BOTS.md) | Bot tokens, IDs, invite URLs, Developer Portal settings |
| [VPS_DOCKER_SETUP.md](./VPS_DOCKER_SETUP.md) | VPS info, Docker commands, container configuration |
| [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) | All issues encountered and their fixes |
| [CURRENT_STATE.md](./CURRENT_STATE.md) | Live configuration snapshot of all 5 containers |

---

## Setup Summary (Start to Finish)

### Phase 1 — VPS & Docker
1. Hostinger VPS provisioned at `YOUR_VPS_IP` (root access via SSH)
2. Docker installed and fixed (dockerd binary was missing — resolved)
3. 5 Hermes containers launched from `nousresearch/hermes-agent:latest`
4. Each container mounts its own data volume at `/opt/data`

### Phase 2 — Telegram (Pre-existing)
- Telegram bot already working via `t.me/Adamxor_bot`
- Single hermes container was running for Telegram at `/root/.hermes`
- Expanded to 5 containers for Discord integration

### Phase 3 — Discord Bot Creation
1. Created 5 applications in [Discord Developer Portal](https://discord.com/developers/applications)
2. Named: Adam_Hermes_Bot, Adam_Hermes2_Bot, Adam_Hermes3_Bot, Adam_Hermes4_Bot, Adam_Hermes5_Bot
3. Enabled **all 3 Privileged Gateway Intents** on each bot:
   - Presence Intent
   - Server Members Intent
   - Message Content Intent
4. Generated bot tokens and recorded Application IDs
5. Generated OAuth2 invite URLs and invited all bots to DaveAI server

### Phase 4 — Bot Configuration
1. Added `DISCORD_BOT_TOKEN` and `DISCORD_HOME_CHANNEL` to each container's `.env`
2. Set `DISCORD_REQUIRE_MENTION=false` — bots respond without needing @mention
3. Set `DISCORD_AUTO_THREAD=false` — prevents auto-thread creation
4. Patched `config.yaml` `discord:` section to match `.env` settings
5. Added `DISCORD_ALLOWED_USERS=152902527518507008` (Ghenghis's Discord ID)

### Phase 5 — Debugging & Fixes
Three root causes blocked bot responses (see [TROUBLESHOOTING.md](./TROUBLESHOOTING.md)):
1. `config.yaml` was overriding `.env` — forcing `require_mention: true`
2. `#general` channel blocked bots (`deny VIEW_CHANNEL for @everyone`)
3. Ghenghis's Discord ID was not in the allowed users list

### Phase 6 — Verified Working
- All 5 bots responded to "hello" in `#planning`
- Bots react ✅ to acknowledge the message, then reply with text
- Adam_Hermes_Bot gives personalised "Hey! 👋 How's it going?" responses

---

## SSH Access

```bash
ssh root@YOUR_VPS_IP
# Password: stored in admin credentials
```

### Useful Commands

```bash
# View logs for all bots
docker logs hermes1 --tail 50
docker logs hermes2 --tail 50

# Restart all bots
for i in 1 2 3 4 5; do docker restart hermes$i; done

# Check all containers running
docker ps

# Edit a bot's config
docker exec -it hermes1 nano /opt/data/.env
docker restart hermes1
```

---

## Optional Next Steps

- [ ] Fix `#general` channel permissions (remove @everyone VIEW_CHANNEL deny) so bots can monitor it
- [ ] Move hermes1 back to `#general` after permissions fixed
- [ ] Add more Discord users to `DISCORD_ALLOWED_USERS` as needed (comma-separated IDs)
- [ ] Customize each bot's personality via `config.yaml` `display.personality`
- [ ] Configure fallback model in `config.yaml` for resilience
