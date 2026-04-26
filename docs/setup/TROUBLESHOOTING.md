# Troubleshooting — Issues & Fixes

This document covers every problem encountered during the Hermes Discord bot setup and how each was resolved.

---

## Issue 1 — Slash Command Sync Failure (Non-Breaking)

### Symptom
Every container logs this warning on startup:

```
WARNING gateway.platforms.discord: [Discord] Slash command sync failed:
Failed to upload commands to Discord (HTTP status 400, error code 50035)
In group 'skill' defined in module 'gateway.platforms.discord'
  Command exceeds maximum size (8000)
```

### Root Cause
Hermes registers its full skill library as Discord slash commands. The combined metadata for the `skill` command group exceeds Discord's 8,000-character limit per command.

### Impact
**Cosmetic only.** The error occurs during `_run_post_connect_initialization()` which runs after the Discord WebSocket is established. Slash commands (`/skill`) are unavailable, but:
- Normal message handling works ✅
- Reactions work ✅
- All text responses work ✅

### Fix
No fix required. This is a known Discord API size limit. If slash commands are needed in future, skills would need to be split into sub-groups.

---

## Issue 2 — Bots Connected But Not Responding

### Symptom
All 5 bots showed as online in Discord (green dot). Messages sent in `#general` received no response and no logs appeared.

### Diagnosis Steps
1. Checked `gateway_state.json` → showed `discord: connected` ✓
2. Looked at Docker logs → only saw slash command sync error, nothing message-related
3. Enabled DEBUG logging temporarily → still no message events logged
4. Called Discord REST API from VPS: `GET /users/@me/guilds` → bot IS in DaveAI guild ✓
5. Called `GET /channels/{general_id}` → **`{"message": "Missing Access", "code": 50001}`** ❌

### Root Cause
`#general` channel has a permission overwrite:
```json
{
  "id": "1490068195208331334",
  "type": 0,
  "allow": "8515703330568273",
  "deny": "1024"
}
```

The role ID `1490068195208331334` matches the Guild ID — meaning it's the `@everyone` role.  
`deny: "1024"` = `VIEW_CHANNEL` permission bit denied.

**Bots only have the `@everyone` role, so they cannot see or receive any messages in `#general`.**  
The `on_message` Discord event never fires because the bot has no access to the channel.

### Fix
Moved `hermes1` home channel from `#general` to `#planning`:

```bash
docker exec hermes1 sed -i \
  's/DISCORD_HOME_CHANNEL=1490068196223357241/DISCORD_HOME_CHANNEL=1494088574205952161/' \
  /opt/data/.env
docker restart hermes1
```

**Channels `#planning`, `#design`, `#issues`, `#problems` have no permission overwrites** and are accessible to all bots by default.

### Permanent Fix (To Do)
In Discord: Right-click `#general` → **Edit Channel** → **Permissions** → click `@everyone` → change **View Channel** from ❌ Deny to ✅ Allow → **Save Changes**.

---

## Issue 3 — config.yaml Overriding .env Settings

### Symptom
Even after setting `DISCORD_REQUIRE_MENTION=false` in `.env`, bots still required an @mention to respond.

### Root Cause
Hermes loads settings from both `.env` and `config.yaml`. The `discord:` section in `config.yaml` **takes precedence** over environment variables.

Default `config.yaml` had:
```yaml
discord:
  require_mention: true    # ← Was overriding .env
  auto_thread: true        # ← Was creating unwanted threads
```

### Fix
Patched `/opt/data/config.yaml` on all 5 containers via `sed`:

```bash
for i in 1 2 3 4 5; do
  docker exec hermes$i python3 -c "
import yaml
with open('/opt/data/config.yaml', 'r') as f:
    cfg = yaml.safe_load(f)
if 'discord' not in cfg:
    cfg['discord'] = {}
cfg['discord']['require_mention'] = False
cfg['discord']['auto_thread'] = False
with open('/opt/data/config.yaml', 'w') as f:
    yaml.dump(cfg, f)
"
  docker restart hermes$i
done
```

**Result:** Both `config.yaml` and `.env` now agree: `require_mention: false`, `auto_thread: false`.

---

## Issue 4 — Unauthorized User: Ghenghis

### Symptom
Bots received messages (reacted with ✅), but never sent a text response. The container logs showed:

```
WARNING gateway.run: Unauthorized user: 152902527518507008 (Ghenghis) on discord
```

### Root Cause
The `gateway.run` module performs a global allowed-user check before passing messages to the LLM. The `.env` only had:
```env
TELEGRAM_ALLOWED_USERS=8673559746
```

This is the **Telegram** user ID. The Discord user "Ghenghis" has a completely different ID: `152902527518507008`. Since `DISCORD_ALLOWED_USERS` was not set, Hermes fell back to rejecting the Discord user.

### Fix
Added `DISCORD_ALLOWED_USERS` with the correct Discord user ID to all 5 containers:

```bash
for i in 1 2 3 4 5; do
  docker exec hermes$i sh -c \
    "grep -q 'DISCORD_ALLOWED_USERS' /opt/data/.env || \
     echo 'DISCORD_ALLOWED_USERS=152902527518507008' >> /opt/data/.env"
  docker exec hermes$i sed -i \
    's/DISCORD_ALLOWED_USERS=.*/DISCORD_ALLOWED_USERS=152902527518507008/' \
    /opt/data/.env
  docker restart hermes$i
done
```

**Result:** All 5 bots responded successfully after restart. ✅

---

## Issue 5 — Docker Daemon Missing (Historical)

### Symptom
When first setting up the VPS, `docker` commands failed because only `docker-ce-cli` was installed — the actual daemon (`dockerd`) was missing.

### Fix
1. Disabled broken `udev` initramfs hook temporarily
2. Completed pending `dpkg` configuration
3. Installed `docker-ce` and `containerd.io`
4. Started and enabled Docker daemon

---

## Debugging Playbook

### Check if a bot is receiving messages

```bash
# Enable DEBUG logging temporarily
docker exec hermes1 sed -i 's/  level: INFO/  level: DEBUG/' /opt/data/config.yaml
docker restart hermes1
sleep 20
# Send a test message in Discord
sleep 30
docker logs hermes1 --tail 80
# Reset logging
docker exec hermes1 sed -i 's/  level: DEBUG/  level: INFO/' /opt/data/config.yaml
```

### Check if a bot can access a channel

```bash
TOKEN="<bot-token>"
CHANNEL="<channel-id>"
curl -s -H "Authorization: Bot $TOKEN" \
  https://discord.com/api/v10/channels/$CHANNEL
# Should return channel info, not {"message":"Missing Access"}
```

### Check what guilds a bot is in

```bash
TOKEN="<bot-token>"
curl -s -H "Authorization: Bot $TOKEN" \
  https://discord.com/api/v10/users/@me/guilds
```

### Send a test message as the bot via REST API

```bash
TOKEN="<bot-token>"
CHANNEL="<channel-id>"
curl -s -X POST \
  -H "Authorization: Bot $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"content":"Test message from bot"}' \
  https://discord.com/api/v10/channels/$CHANNEL/messages
```

### Check allowed users in .env

```bash
for i in 1 2 3 4 5; do
  echo "=== hermes$i ==="
  docker exec hermes$i grep DISCORD /opt/data/.env
done
```

### Check gateway state (is bot connected to Discord?)

```bash
docker exec hermes1 cat /opt/data/gateway_state.json
```

---

## Error Reference

| Error | Meaning | Fix |
|-------|---------|-----|
| `error code 50035` | Slash command too large | Known issue, non-breaking |
| `{"message":"Missing Access","code":50001}` | Bot can't see channel | Fix channel permissions or change home channel |
| `Unauthorized user: X on discord` | Discord user ID not in allowed list | Add ID to `DISCORD_ALLOWED_USERS` |
| `PrivilegedIntentsRequired` | Intents not enabled in Developer Portal | Enable all 3 privileged intents and save |
| Bot online but no ✅ reaction | Bot not receiving messages at all | Check channel permissions with REST API |
| Bot reacts ✅ but no text response | LLM call failing or user unauthorized | Check logs for error after ✅ reaction |
