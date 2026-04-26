# VPS & Docker Setup

## VPS Details

| Property | Value |
|----------|-------|
| **Provider** | Hostinger |
| **IP Address** | `YOUR_VPS_IP` |
| **OS** | Linux (Ubuntu) |
| **SSH User** | root |
| **RAM** | 16 GB (15 GiB) |
| **Disk** | 193 GB total / ~30 GB free |
| **Docker Image** | `nousresearch/hermes-agent:latest` |

### SSH Access

```bash
ssh root@YOUR_VPS_IP
```

---

## Docker Container Architecture

5 containers run in parallel, each fully isolated with its own data directory.

```
/root/
├── hermes1/          # Volume: /opt/data inside container
│   ├── .env
│   ├── config.yaml
│   └── logs/
├── hermes2/
├── hermes3/
├── hermes4/
└── hermes5/
```

### Container Launch Commands

Each container was launched with this pattern (adjust number and port):

```bash
# hermes1
docker run -d \
  --name hermes1 \
  --restart unless-stopped \
  --memory=2g \
  -v /root/hermes1:/opt/data \
  -p 8641:8642 \
  nousresearch/hermes-agent:latest \
  gateway run

# hermes2
docker run -d \
  --name hermes2 \
  --restart unless-stopped \
  --memory=2g \
  -v /root/hermes2:/opt/data \
  -p 8643:8642 \
  nousresearch/hermes-agent:latest \
  gateway run

# hermes3
docker run -d \
  --name hermes3 \
  --restart unless-stopped \
  --memory=2g \
  -v /root/hermes3:/opt/data \
  -p 8644:8642 \
  nousresearch/hermes-agent:latest \
  gateway run

# hermes4
docker run -d \
  --name hermes4 \
  --restart unless-stopped \
  --memory=2g \
  -v /root/hermes4:/opt/data \
  -p 8645:8642 \
  nousresearch/hermes-agent:latest \
  gateway run

# hermes5
docker run -d \
  --name hermes5 \
  --restart unless-stopped \
  --memory=2g \
  -v /root/hermes5:/opt/data \
  -p 8646:8642 \
  nousresearch/hermes-agent:latest \
  gateway run
```

---

## Environment File (.env) Per Container

Each container has `/opt/data/.env`. Template:

```env
# Telegram
TELEGRAM_BOT_TOKEN=<telegram-token>
TELEGRAM_ALLOWED_USERS=8673559746

# Discord
DISCORD_BOT_TOKEN=<discord-bot-token>
DISCORD_HOME_CHANNEL=<discord-channel-id>
DISCORD_REQUIRE_MENTION=false
DISCORD_AUTO_THREAD=false
DISCORD_ALLOWED_USERS=152902527518507008

# LLM Provider
MINIMAX_API_KEY=YOUR_MINIMAX_API_KEY
MINIMAX_BASE_URL=https://api.minimax.io/anthropic

# Terminal
TERMINAL_ENV=local
TERMINAL_TIMEOUT=120
```

### Per-Container Differences

| Container | DISCORD_BOT_TOKEN (first 20 chars) | DISCORD_HOME_CHANNEL |
|-----------|-------------------------------------|----------------------|
| hermes1 | `${DISCORD_BOT_1_TOKEN}` | `1494088574205952161` (#planning) |
| hermes2 | `${DISCORD_BOT_2_TOKEN}` | `1494088574205952161` (#planning) |
| hermes3 | `${DISCORD_BOT_3_TOKEN}` | `1494088636180729978` (#design) |
| hermes4 | `${DISCORD_BOT_4_TOKEN}` | `1494088669009543188` (#issues) |
| hermes5 | `${DISCORD_BOT_5_TOKEN}` | `1494088708348055652` (#problems) |

---

## config.yaml — Key Sections

Located at `/opt/data/config.yaml` inside each container.

### Model Configuration

```yaml
model:
  default: MiniMax-M2.7-highspeed
  provider: minimax
  base_url: https://api.minimax.io/anthropic
```

### Discord Section (Critical)

```yaml
discord:
  require_mention: false      # Allow response without @mention
  free_response_channels: ''
  allowed_channels: ''
  auto_thread: false          # Don't create threads for each message
  reactions: true             # Add ✅ reaction when processing
```

> **Warning:** The `discord:` section in `config.yaml` **overrides** `.env` variables. Both must be configured correctly.

### Agent Settings

```yaml
agent:
  max_turns: 90
  gateway_timeout: 1800
  restart_drain_timeout: 60
  tool_use_enforcement: auto
```

### Logging

```yaml
logging:
  level: INFO
  max_size_mb: 5
  backup_count: 3
```

### Terminal Backend

```yaml
terminal:
  backend: local
  timeout: 180
  docker_image: nikolaik/python-nodejs:python3.11-nodejs20
  persistent_shell: true
```

### Memory & Context

```yaml
memory:
  memory_enabled: true
  user_profile_enabled: true
  memory_char_limit: 2200

context:
  engine: compressor
```

---

## Common Docker Commands

### View Logs

```bash
# Last 50 lines
docker logs hermes1 --tail 50

# Live follow
docker logs hermes1 -f

# Since N minutes ago
docker logs hermes1 --since 5m
```

### Container Management

```bash
# Status of all containers
docker ps

# Restart a single bot
docker restart hermes1

# Restart all bots
for i in 1 2 3 4 5; do docker restart hermes$i; done

# Stop all bots
for i in 1 2 3 4 5; do docker stop hermes$i; done

# Pull latest image and restart
docker pull nousresearch/hermes-agent:latest
for i in 1 2 3 4 5; do docker restart hermes$i; done
```

### Edit Configuration

```bash
# Edit .env (restart required)
docker exec -it hermes1 nano /opt/data/.env
docker restart hermes1

# Edit config.yaml (restart required)
docker exec -it hermes1 nano /opt/data/config.yaml
docker restart hermes1

# Quick sed edit (no interactive needed)
docker exec hermes1 sed -i 's/DISCORD_REQUIRE_MENTION=true/DISCORD_REQUIRE_MENTION=false/' /opt/data/.env
docker restart hermes1
```

### Inspect Running Container

```bash
# Get all env vars seen by process
docker exec hermes1 env | grep DISCORD

# View gateway state (Discord connection status)
docker exec hermes1 cat /opt/data/gateway_state.json

# Check which Python processes are running
docker exec hermes1 ps aux | grep python
```

---

## Upgrading Hermes

```bash
# Pull the latest image
docker pull nousresearch/hermes-agent:latest

# Recreate each container (volumes are preserved)
for i in 1 2 3 4 5; do
  docker stop hermes$i
  docker rm hermes$i
done

# Re-run the docker run commands above for each container
# Data in /root/hermes1..5 is safe - it's on the host filesystem
```

---

## VPS Resource Usage

| Resource | Total | Used | Available |
|----------|-------|------|-----------|
| RAM | 16 GB | ~4 GB | ~11 GB |
| Swap | 4 GB | ~1 MB | ~4 GB |
| Disk | 193 GB | ~163 GB | ~30 GB |

> **⚠️ Disk Warning:** Only ~30 GB free (85% used). Monitor with `df -h` and clean old Docker images with `docker image prune` if needed.

Each Hermes container uses approximately 2 GB RAM limit (set via `--memory=2g`).

---

## Telegram Setup (Pre-existing)

The original single Hermes container for Telegram is still running:

```bash
docker run -d \
  --name hermes \
  --restart unless-stopped \
  --memory=2g \
  -v /root/.hermes:/opt/data \
  -p 8642:8642 \
  nousresearch/hermes-agent:latest \
  gateway run
```

- **Bot:** `t.me/Adamxor_bot`
- **Telegram Token:** `${TELEGRAM_BOT_1_TOKEN}`
- **Allowed Telegram User:** `8673559746`
- **Data directory:** `/root/.hermes`
