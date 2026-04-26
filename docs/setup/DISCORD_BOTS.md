# Discord Bots — Configuration Reference

## DaveAI Server Info

| Property | Value |
|----------|-------|
| Server Name | DaveAI |
| Guild ID | `1490068195208331334` |
| Owner / Admin | Ghenghis |
| Admin Discord ID | `152902527518507008` |

---

## Bot Registry

### Bot 1 — Adam_Hermes_Bot

| Property | Value |
|----------|-------|
| **Application ID** | `1494078675690455171` |
| **Username** | Adam_Hermes_Bot#1336 |
| **Container** | hermes1 |
| **Home Channel** | #planning (`1494088574205952161`) |
| **Bot Token** | `${DISCORD_BOT_1_TOKEN}` (set via env / SecretStorage; never commit) |

---

### Bot 2 — Adam_Hermes2_Bot

| Property | Value |
|----------|-------|
| **Application ID** | `1494080340871090197` |
| **Username** | Adam_Hermes2_Bot#5289 |
| **Container** | hermes2 |
| **Home Channel** | #planning (`1494088574205952161`) |
| **Bot Token** | `${DISCORD_BOT_2_TOKEN}` (set via env / SecretStorage; never commit) |

---

### Bot 3 — Adam_Hermes3_Bot

| Property | Value |
|----------|-------|
| **Application ID** | `1494080703678382200` |
| **Username** | Adam_Hermes3_Bot#3436 |
| **Container** | hermes3 |
| **Home Channel** | #design (`1494088636180729978`) |
| **Bot Token** | `${DISCORD_BOT_3_TOKEN}` (set via env / SecretStorage; never commit) |

---

### Bot 4 — Adam_Hermes4_Bot

| Property | Value |
|----------|-------|
| **Application ID** | `1494081008138588220` |
| **Username** | Adam_Hermes4_Bot#1247 |
| **Container** | hermes4 |
| **Home Channel** | #issues (`1494088669009543188`) |
| **Bot Token** | `${DISCORD_BOT_4_TOKEN}` (set via env / SecretStorage; never commit) |

---

### Bot 5 — Adam_Hermes5_Bot

| Property | Value |
|----------|-------|
| **Application ID** | `1494081142230618262` |
| **Username** | Adam_Hermes5_Bot#3710 |
| **Container** | hermes5 |
| **Home Channel** | #problems (`1494088708348055652`) |
| **Bot Token** | `${DISCORD_BOT_5_TOKEN}` (set via env / SecretStorage; never commit) |

---

## Channel Map

| Channel Name | Channel ID | Bots Assigned |
|--------------|------------|----------------|
| #general | `1490068196223357241` | ⚠️ Blocked (see below) |
| #planning | `1494088574205952161` | hermes1, hermes2 |
| #design | `1494088636180729978` | hermes3 |
| #issues | `1494088669009543188` | hermes4 |
| #problems | `1494088708348055652` | hermes5 |
| #forum-discussion | `1494089818567610570` | (none assigned) |
| General (Voice) | `1490068196223357242` | (none) |

> **⚠️ #general is blocked for bots:** The channel has a permission overwrite that denies `VIEW_CHANNEL` for the `@everyone` role. Bots cannot read or receive messages there until this is fixed. See [TROUBLESHOOTING.md](./TROUBLESHOOTING.md).

---

## Discord Developer Portal Settings

Each bot must have these settings enabled in the [Discord Developer Portal](https://discord.com/developers/applications):

### Bot Tab → Privileged Gateway Intents

| Intent | Status Required |
|--------|----------------|
| Presence Intent | ✅ Enabled |
| Server Members Intent | ✅ Enabled |
| Message Content Intent | ✅ Enabled |

> **Important:** All 3 must be toggled ON and **Save Changes** clicked. Without Message Content Intent, bots connect but cannot read message text.

### OAuth2 → URL Generator — Scopes

- `bot`
- `applications.commands`

### OAuth2 → URL Generator — Bot Permissions

| Permission | Required For |
|------------|-------------|
| Read Messages / View Channels | Receiving messages |
| Send Messages | Replying to users |
| Read Message History | Context awareness |
| Add Reactions | ✅ reaction acknowledgement |
| Embed Links | Rich responses |
| Attach Files | File-based responses |
| Use Application Commands | /help and slash commands |

**Permission Integer Used:** `2147601472`

---

## Invite URLs

These are the OAuth2 invite URLs used to add each bot to DaveAI:

```
Bot 1: https://discord.com/oauth2/authorize?client_id=1494078675690455171&permissions=2147601472&scope=bot+applications.commands

Bot 2: https://discord.com/oauth2/authorize?client_id=1494080340871090197&permissions=2147601472&scope=bot+applications.commands

Bot 3: https://discord.com/oauth2/authorize?client_id=1494080703678382200&permissions=2147601472&scope=bot+applications.commands

Bot 4: https://discord.com/oauth2/authorize?client_id=1494081008138588220&permissions=2147601472&scope=bot+applications.commands

Bot 5: https://discord.com/oauth2/authorize?client_id=1494081142230618262&permissions=2147601472&scope=bot+applications.commands
```

---

## Allowed Users

Only Discord users whose IDs are listed in `DISCORD_ALLOWED_USERS` can interact with the bots.

| User | Discord ID |
|------|------------|
| Ghenghis (admin) | `152902527518507008` |

To add more users, edit each container's `.env`:

```bash
docker exec hermes1 sh -c 'sed -i "s/DISCORD_ALLOWED_USERS=.*/DISCORD_ALLOWED_USERS=152902527518507008,NEW_USER_ID/" /opt/data/.env'
docker restart hermes1
# Repeat for hermes2-5
```

---

## Key Environment Variables (per container)

```env
DISCORD_BOT_TOKEN=<bot-specific-token>
DISCORD_HOME_CHANNEL=<channel-id>
DISCORD_REQUIRE_MENTION=false
DISCORD_AUTO_THREAD=false
DISCORD_ALLOWED_USERS=152902527518507008
```

## Key config.yaml Settings (discord section)

```yaml
discord:
  require_mention: false
  free_response_channels: ''
  allowed_channels: ''
  auto_thread: false
  reactions: true
```

> **Note:** `config.yaml` takes precedence over `.env` for the `discord:` section. Both must be set correctly.

---

## How Bots Receive Messages

1. User sends a message in a channel the bot monitors
2. Bot receives the Discord `on_message` event (requires `guild_messages` intent)
3. `DISCORD_REQUIRE_MENTION=false` → bot responds without needing @mention
4. Bot checks if user's Discord ID is in `DISCORD_ALLOWED_USERS` → must match
5. Bot adds ✅ reaction to acknowledge the message
6. Bot calls MiniMax LLM API and generates a response
7. Bot posts the response as a reply in the channel
8. ✅ reaction is removed after response is sent
