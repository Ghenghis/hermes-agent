# MiniMax — Hermes Ecosystem Integration Blueprint

> Full end-to-end schematic of how MiniMax connects into every layer of the Hermes system.  
> **VPS:** YOUR_VPS_IP · **LiteLLM:** :4000 · **Open WebUI:** :7860 · **Bots:** hermes1–5

---

## Full Ecosystem Map

```svg
<svg viewBox="0 0 940 600" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="940" height="600" fill="#0d1117" rx="12"/>
  <text x="470" y="28" text-anchor="middle" fill="#e6edf3" font-size="15" font-weight="bold">Hermes Ecosystem — MiniMax Integration E2E</text>

  <!-- ===== LAYER 1: Users ===== -->
  <text x="470" y="52" text-anchor="middle" fill="#6e7681" font-size="10" font-weight="bold">── USER INTERFACES ──</text>

  <rect x="20" y="62" width="120" height="52" fill="#161b22" rx="6" stroke="#58a6ff" stroke-width="1.5"/>
  <text x="80" y="82" text-anchor="middle" fill="#58a6ff" font-size="10" font-weight="bold">Open WebUI</text>
  <text x="80" y="97" text-anchor="middle" fill="#8b949e" font-size="8">port 7860</text>
  <text x="80" y="109" text-anchor="middle" fill="#8b949e" font-size="8">Chat + Image upload</text>

  <rect x="155" y="62" width="120" height="52" fill="#161b22" rx="6" stroke="#a371f7" stroke-width="1.5"/>
  <text x="215" y="82" text-anchor="middle" fill="#a371f7" font-size="10" font-weight="bold">Discord</text>
  <text x="215" y="97" text-anchor="middle" fill="#8b949e" font-size="8">5 channels</text>
  <text x="215" y="109" text-anchor="middle" fill="#8b949e" font-size="8">hermes1–5 bots</text>

  <rect x="290" y="62" width="120" height="52" fill="#161b22" rx="6" stroke="#ffa657" stroke-width="1.5"/>
  <text x="350" y="82" text-anchor="middle" fill="#ffa657" font-size="10" font-weight="bold">Windsurf IDE</text>
  <text x="350" y="97" text-anchor="middle" fill="#8b949e" font-size="8">MCP client</text>
  <text x="350" y="109" text-anchor="middle" fill="#ffa657" font-size="8">web_search + vision</text>

  <rect x="425" y="62" width="120" height="52" fill="#161b22" rx="6" stroke="#3fb950" stroke-width="1.5"/>
  <text x="485" y="82" text-anchor="middle" fill="#3fb950" font-size="10" font-weight="bold">Hermes Agent</text>
  <text x="485" y="97" text-anchor="middle" fill="#8b949e" font-size="8">Terminal CLI</text>
  <text x="485" y="109" text-anchor="middle" fill="#8b949e" font-size="8">NousResearch</text>

  <rect x="560" y="62" width="120" height="52" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1.5"/>
  <text x="620" y="82" text-anchor="middle" fill="#e6edf3" font-size="10" font-weight="bold">Mini-Agent</text>
  <text x="620" y="97" text-anchor="middle" fill="#8b949e" font-size="8">uv tool</text>
  <text x="620" y="109" text-anchor="middle" fill="#8b949e" font-size="8">MCP + memory</text>

  <rect x="695" y="62" width="120" height="52" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1.5"/>
  <text x="755" y="82" text-anchor="middle" fill="#e6edf3" font-size="10" font-weight="bold">Telegram Bot</text>
  <text x="755" y="97" text-anchor="middle" fill="#8b949e" font-size="8">@Adamxor_bot</text>
  <text x="755" y="109" text-anchor="middle" fill="#8b949e" font-size="8">port 8642</text>

  <!-- ===== LAYER 2: Routing ===== -->
  <text x="470" y="138" text-anchor="middle" fill="#6e7681" font-size="10" font-weight="bold">── ROUTING / PROXY LAYER ──</text>

  <rect x="200" y="148" width="200" height="75" fill="#1c2128" rx="8" stroke="#ffa657" stroke-width="2"/>
  <text x="300" y="170" text-anchor="middle" fill="#ffa657" font-size="12" font-weight="bold">LiteLLM Proxy</text>
  <text x="300" y="186" text-anchor="middle" fill="#8b949e" font-size="9">port 4000 · systemd</text>
  <text x="300" y="202" text-anchor="middle" fill="#3fb950" font-size="9">minimax-fast · quality · vision</text>
  <text x="300" y="216" text-anchor="middle" fill="#8b949e" font-size="9">siliconflow · local-fallback</text>

  <rect x="530" y="148" width="200" height="75" fill="#161b22" rx="8" stroke="#a371f7" stroke-width="1.5"/>
  <text x="630" y="170" text-anchor="middle" fill="#a371f7" font-size="12" font-weight="bold">Shiba Memory</text>
  <text x="630" y="186" text-anchor="middle" fill="#8b949e" font-size="9">shiba-gateway :18789</text>
  <text x="630" y="202" text-anchor="middle" fill="#8b949e" font-size="9">postgres :5499</text>
  <text x="630" y="216" text-anchor="middle" fill="#8b949e" font-size="9">/remember · /recall</text>

  <!-- arrows from UIs to LiteLLM -->
  <line x1="80" y1="114" x2="260" y2="148" stroke="#58a6ff" stroke-width="1" stroke-dasharray="4,3"/>
  <line x1="485" y1="114" x2="380" y2="148" stroke="#3fb950" stroke-width="1" stroke-dasharray="4,3"/>
  <line x1="755" y1="114" x2="400" y2="148" stroke="#30363d" stroke-width="1" stroke-dasharray="4,3"/>

  <!-- Discord bots direct to MiniMax -->
  <line x1="215" y1="114" x2="215" y2="310" stroke="#a371f7" stroke-width="1.5" stroke-dasharray="4,3"/>
  <!-- Windsurf direct MCP -->
  <line x1="350" y1="114" x2="530" y2="310" stroke="#ffa657" stroke-width="1" stroke-dasharray="4,3"/>
  <!-- Mini-Agent direct -->
  <line x1="620" y1="114" x2="620" y2="310" stroke="#30363d" stroke-width="1" stroke-dasharray="4,3"/>

  <!-- ===== LAYER 3: MiniMax Cloud ===== -->
  <text x="470" y="252" text-anchor="middle" fill="#ffa657" font-size="10" font-weight="bold">── MINIMAX CLOUD (api.minimax.io) ──</text>

  <rect x="20" y="262" width="150" height="70" fill="#1c2128" rx="6" stroke="#ffa657" stroke-width="2"/>
  <text x="95" y="283" text-anchor="middle" fill="#ffa657" font-size="11" font-weight="bold">M2.7-highspeed</text>
  <text x="95" y="299" text-anchor="middle" fill="#8b949e" font-size="9">Token Plan · ~100 TPS</text>
  <text x="95" y="314" text-anchor="middle" fill="#8b949e" font-size="9">vision · tools · thinking</text>
  <text x="95" y="327" text-anchor="middle" fill="#3fb950" font-size="8">/v1/chat/completions</text>

  <rect x="185" y="262" width="150" height="70" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1.5"/>
  <text x="260" y="283" text-anchor="middle" fill="#e6edf3" font-size="11" font-weight="bold">M2.7 (quality)</text>
  <text x="260" y="299" text-anchor="middle" fill="#8b949e" font-size="9">Deep reasoning</text>
  <text x="260" y="314" text-anchor="middle" fill="#8b949e" font-size="9">Interleaved thinking</text>
  <text x="260" y="327" text-anchor="middle" fill="#8b949e" font-size="8">reasoning_split: true</text>

  <rect x="350" y="262" width="150" height="70" fill="#161b22" rx="6" stroke="#3fb950" stroke-width="1.5"/>
  <text x="425" y="283" text-anchor="middle" fill="#3fb950" font-size="11" font-weight="bold">MCP Tools</text>
  <text x="425" y="299" text-anchor="middle" fill="#8b949e" font-size="9">web_search</text>
  <text x="425" y="314" text-anchor="middle" fill="#8b949e" font-size="9">understand_image</text>
  <text x="425" y="327" text-anchor="middle" fill="#8b949e" font-size="8">uvx minimax-coding-plan-mcp</text>

  <rect x="515" y="262" width="150" height="70" fill="#161b22" rx="6" stroke="#a371f7" stroke-width="1.5"/>
  <text x="590" y="283" text-anchor="middle" fill="#a371f7" font-size="11" font-weight="bold">TTS / Voice</text>
  <text x="590" y="299" text-anchor="middle" fill="#8b949e" font-size="9">speech-2.8-hd</text>
  <text x="590" y="314" text-anchor="middle" fill="#8b949e" font-size="9">speech-2.8-turbo</text>
  <text x="590" y="327" text-anchor="middle" fill="#8b949e" font-size="8">wss:// WebSocket</text>

  <rect x="680" y="262" width="240" height="70" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1.5"/>
  <text x="800" y="283" text-anchor="middle" fill="#8b949e" font-size="11" font-weight="bold">PayGo Modalities</text>
  <text x="690" y="299" fill="#6e7681" font-size="9">Image Gen · image-01</text>
  <text x="690" y="314" fill="#6e7681" font-size="9">Video Gen · Hailuo-2.3</text>
  <text x="690" y="329" fill="#6e7681" font-size="9">Music Gen · music-2.6</text>

  <!-- LiteLLM → M2.7 -->
  <line x1="300" y1="223" x2="95" y2="262" stroke="#ffa657" stroke-width="2"/>
  <line x1="300" y1="223" x2="260" y2="262" stroke="#ffa657" stroke-width="1.5"/>

  <!-- ===== LAYER 4: Future Phases ===== -->
  <text x="470" y="360" text-anchor="middle" fill="#6e7681" font-size="10" font-weight="bold">── PLANNED PHASES ──</text>

  <rect x="20" y="370" width="200" height="90" fill="#161b22" rx="6" stroke="#f0883e" stroke-width="1" stroke-dasharray="4,3"/>
  <rect x="21" y="371" width="198" height="88" fill="none" rx="5" stroke="#f0883e" stroke-width="0.5" stroke-dasharray="2,2"/>
  <text x="120" y="390" text-anchor="middle" fill="#f0883e" font-size="11" font-weight="bold">Phase 4 — Voice Gateway</text>
  <text x="35" y="408" fill="#8b949e" font-size="9">FastAPI voice_gateway.py :5051</text>
  <text x="35" y="424" fill="#8b949e" font-size="9">MiniMax TTS per agent persona</text>
  <text x="35" y="440" fill="#8b949e" font-size="9">Maisie · Carly · Asilia voices</text>
  <text x="35" y="456" fill="#8b949e" font-size="9">WebSocket real-time streaming</text>

  <rect x="235" y="370" width="200" height="90" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1" stroke-dasharray="4,3"/>
  <text x="335" y="390" text-anchor="middle" fill="#8b949e" font-size="11" font-weight="bold">Phase 5 — MCP Full Server</text>
  <text x="250" y="408" fill="#8b949e" font-size="9">minimax-mcp Python package</text>
  <text x="250" y="424" fill="#8b949e" font-size="9">All modalities via MCP tools</text>
  <text x="250" y="440" fill="#8b949e" font-size="9">TTS · Video · Image from agents</text>
  <text x="250" y="456" fill="#8b949e" font-size="9">GitHub: MiniMax-AI/MiniMax-MCP</text>

  <rect x="450" y="370" width="200" height="90" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1" stroke-dasharray="4,3"/>
  <text x="550" y="390" text-anchor="middle" fill="#8b949e" font-size="11" font-weight="bold">Phase 6 — Eigent</text>
  <text x="465" y="408" fill="#8b949e" font-size="9">Multi-agent cowork framework</text>
  <text x="465" y="424" fill="#8b949e" font-size="9">M2.7 as coordinator model</text>
  <text x="465" y="440" fill="#8b949e" font-size="9">Complex parallel tasks</text>
  <text x="465" y="456" fill="#8b949e" font-size="9">docs/solutions/eigent</text>

  <rect x="665" y="370" width="255" height="90" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1" stroke-dasharray="4,3"/>
  <text x="792" y="390" text-anchor="middle" fill="#8b949e" font-size="11" font-weight="bold">Phase 7 — Voice Clone</text>
  <text x="680" y="408" fill="#8b949e" font-size="9">Clone Maisie/Carly/Asilia voices</text>
  <text x="680" y="424" fill="#8b949e" font-size="9">Upload audio → voice_id (7-day TTL)</text>
  <text x="680" y="440" fill="#8b949e" font-size="9">Voice design: text → voice_id</text>
  <text x="680" y="456" fill="#8b949e" font-size="9">Persist via prompt audio upload</text>

  <!-- Legend -->
  <rect x="20" y="475" width="900" height="110" fill="#161b22" rx="6" stroke="#30363d" stroke-width="0.8"/>
  <text x="470" y="494" text-anchor="middle" fill="#8b949e" font-size="10" font-weight="bold">STATUS LEGEND</text>
  <rect x="30" y="502" width="10" height="10" fill="#3fb950" rx="2"/>
  <text x="46" y="512" fill="#e6edf3" font-size="9">Active / Working</text>
  <rect x="160" y="502" width="10" height="10" fill="#ffa657" rx="2"/>
  <text x="176" y="512" fill="#e6edf3" font-size="9">Needs key fix (i8wp→i9wp)</text>
  <rect x="320" y="502" width="10" height="10" fill="#58a6ff" rx="2"/>
  <text x="336" y="512" fill="#e6edf3" font-size="9">Ready to configure</text>
  <rect x="460" y="502" width="10" height="10" fill="none" stroke="#f0883e" stroke-width="1" stroke-dasharray="3,2" rx="2"/>
  <text x="476" y="512" fill="#e6edf3" font-size="9">Phase 4 (planned)</text>
  <rect x="590" y="502" width="10" height="10" fill="none" stroke="#30363d" stroke-width="1" stroke-dasharray="3,2" rx="2"/>
  <text x="606" y="512" fill="#8b949e" font-size="9">Future</text>

  <text x="30" y="535" fill="#f85149" font-size="9">❌ BROKEN: Hermes bots set to claude-sonnet-4-5 + anthropic provider — no Anthropic key exists</text>
  <text x="30" y="551" fill="#ffa657" font-size="9">⚠ Fix: Set HERMES_MODEL=MiniMax-M2.7-highspeed · ANTHROPIC_BASE_URL=https://api.minimax.io/anthropic · restart all 5</text>
  <text x="30" y="567" fill="#3fb950" font-size="9">✅ Working: Shiba Memory · Open WebUI UI · Discord bot infra · LiteLLM proxy (after key+URL fix)</text>
</svg>
```

---

## Phase Status Table

> **Root cause of all bot failures:** `HERMES_MODEL=claude-sonnet-4-5` + `HERMES_PROVIDER=anthropic`  
> requires a real Anthropic key (`sk-ant-...`) which does NOT exist. Must use MiniMax.

| Phase | Component            | Required Fix                                                                                  | Status              |
| ----- | -------------------- | --------------------------------------------------------------------------------------------- | ------------------- |
| **1** | LiteLLM Proxy        | `api.minimaxi.chat` → `api.minimax.io` + key fix                                              | ⚠️ Fix URL+key       |
| **1** | Open WebUI → LiteLLM | Chat completions routing                                                                      | ⚠️ After LiteLLM fix |
| **1** | Hermes bots 1–5      | `HERMES_MODEL=MiniMax-M2.7-highspeed` + `ANTHROPIC_BASE_URL=https://api.minimax.io/anthropic` | ❌ **BROKEN**        |
| **2** | Agent Gateway        | `drop_params: false` in LiteLLM                                                               | ⚠️ Tool use broken   |
| **2** | Vision in Open WebUI | Add `minimax-vision` model to LiteLLM                                                         | ❌ Missing           |
| **3** | Windsurf MCP         | `uvx minimax-coding-plan-mcp` config                                                          | ✅ Configured        |
| **4** | Voice Gateway        | `speech-2.8-hd` per agent persona                                                             | 🔵 Phase 4           |
| **5** | Full MCP server      | All modalities via MCP protocol                                                               | 🔵 Phase 5           |
| **6** | Eigent multi-agent   | M2.7 as coordinator                                                                           | 🔵 Future            |

---

## Complete Fix Script — All Services

> Run via: `scp fix.sh root@YOUR_VPS_IP:/tmp/ && ssh root@YOUR_VPS_IP bash /tmp/fix.sh`

```bash
#!/bin/bash
# hermes-full-minimax-fix.sh
# Fixes ALL services to use MiniMax M2.7 via Anthropic SDK endpoint.
# No Anthropic key is needed or used anywhere in this system.
set -e

MINIMAX_KEY="YOUR_MINIMAX_API_KEY"
MINIMAX_OPENAI_BASE="https://api.minimax.io/v1"
MINIMAX_ANTHROPIC_BASE="https://api.minimax.io/anthropic"
MINIMAX_MODEL="MiniMax-M2.7-highspeed"

# ── 1. Fix LiteLLM .env ──────────────────────────────────────────────────────
echo "=== 1. Fix LiteLLM .env ==="
sed -i 's|cz0i8wp|cz0i9wp|g' /opt/litellm/.env
sed -i "s|MINIMAX_API_KEY=.*|MINIMAX_API_KEY=${MINIMAX_KEY}|g" /opt/litellm/.env
grep -q "MINIMAX_API_KEY" /opt/litellm/.env || echo "MINIMAX_API_KEY=${MINIMAX_KEY}" >> /opt/litellm/.env
echo "  Key prefix: $(grep MINIMAX_API_KEY /opt/litellm/.env | cut -c1-30)..."

# ── 2. Rewrite LiteLLM config ────────────────────────────────────────────────
echo "=== 2. Rewrite LiteLLM config.yaml ==="
LITELLM_MASTER=$(grep LITELLM_MASTER_KEY /opt/litellm/.env | cut -d= -f2 || echo "sk-hermes-master")
SF_KEY=$(grep SILICONFLOW_API_KEY /opt/litellm/.env | cut -d= -f2 || echo "")

cat > /opt/litellm/config.yaml << YAML
model_list:

  - model_name: minimax-fast
    litellm_params:
      model: openai/MiniMax-M2.7-highspeed
      api_base: ${MINIMAX_OPENAI_BASE}
      api_key: os.environ/MINIMAX_API_KEY
      timeout: 60

  - model_name: minimax-quality
    litellm_params:
      model: openai/MiniMax-M2.7
      api_base: ${MINIMAX_OPENAI_BASE}
      api_key: os.environ/MINIMAX_API_KEY
      timeout: 90

  - model_name: minimax-vision
    litellm_params:
      model: openai/MiniMax-M2.7-highspeed
      api_base: ${MINIMAX_OPENAI_BASE}
      api_key: os.environ/MINIMAX_API_KEY
      timeout: 60

  - model_name: MiniMax-M2.7-highspeed
    litellm_params:
      model: openai/MiniMax-M2.7-highspeed
      api_base: ${MINIMAX_OPENAI_BASE}
      api_key: os.environ/MINIMAX_API_KEY
      timeout: 60

  - model_name: deepseek-v3
    litellm_params:
      model: openai/deepseek-ai/DeepSeek-V3
      api_base: https://api.siliconflow.com/v1
      api_key: os.environ/SILICONFLOW_API_KEY
      timeout: 60

  - model_name: qwen2.5-72b
    litellm_params:
      model: openai/Qwen/Qwen2.5-72B-Instruct
      api_base: https://api.siliconflow.com/v1
      api_key: os.environ/SILICONFLOW_API_KEY
      timeout: 60

  - model_name: local-fallback
    litellm_params:
      model: openai/local-model
      api_base: http://100.117.190.97:1234/v1
      api_key: lm-studio
      timeout: 300

router_settings:
  routing_strategy: latency-based-routing
  num_retries: 2
  retry_after: 2
  fallbacks:
    - minimax-fast: [deepseek-v3, local-fallback]
    - minimax-quality: [deepseek-v3, local-fallback]

litellm_settings:
  drop_params: false
  request_timeout: 60

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  completion_model: MiniMax-M2.7-highspeed
  background_health_checks: false
YAML
echo "  LiteLLM config written."

# ── 3. Restart LiteLLM ───────────────────────────────────────────────────────
echo "=== 3. Restart LiteLLM ==="
pkill -9 -f "litellm" 2>/dev/null || true
sleep 3
if systemctl is-enabled litellm &>/dev/null; then
  systemctl restart litellm
else
  cd /opt/litellm && nohup litellm --config config.yaml --port 4000 >> /var/log/litellm.log 2>&1 &
fi
sleep 10
curl -sf http://localhost:4000/health && echo "  LiteLLM healthy" || echo "  LiteLLM not yet ready"

# ── 4. Fix all hermes bot docker-compose / env files ────────────────────────
echo "=== 4. Fix hermes bots 1-5 (MiniMax via Anthropic SDK endpoint) ==="

# Find docker-compose files
for i in 1 2 3 4 5; do
  echo "--- hermes${i} ---"
  # Update running container env — rebuild approach: update compose file then recreate
  COMPOSE_FILE=$(find /opt -name "docker-compose*.yml" -o -name "docker-compose*.yaml" 2>/dev/null | xargs grep -l "hermes${i}" 2>/dev/null | head -1)
  if [ -n "$COMPOSE_FILE" ]; then
    echo "  Compose: $COMPOSE_FILE"
    sed -i "s|HERMES_MODEL=claude-[a-z0-9._-]*|HERMES_MODEL=${MINIMAX_MODEL}|g" "$COMPOSE_FILE"
    sed -i "s|HERMES_PROVIDER=anthropic|HERMES_PROVIDER=minimax|g" "$COMPOSE_FILE"
    sed -i "s|ANTHROPIC_BASE_URL=https://api.anthropic.com.*|ANTHROPIC_BASE_URL=${MINIMAX_ANTHROPIC_BASE}|g" "$COMPOSE_FILE"
    grep -q "ANTHROPIC_BASE_URL" "$COMPOSE_FILE" || \
      sed -i "/HERMES_MODEL=/a\\      - ANTHROPIC_BASE_URL=${MINIMAX_ANTHROPIC_BASE}" "$COMPOSE_FILE"
    sed -i "s|api.minimaxi.chat|api.minimax.io|g" "$COMPOSE_FILE"
  fi

  # Also patch running container directly (takes effect until next restart)
  docker exec hermes${i} bash -c "
    ENV_FILES=\$(find /opt /root -name '.env' -maxdepth 5 2>/dev/null)
    for F in \$ENV_FILES; do
      sed -i 's|HERMES_MODEL=claude-.*|HERMES_MODEL=${MINIMAX_MODEL}|g' \$F 2>/dev/null || true
      sed -i 's|HERMES_PROVIDER=anthropic|HERMES_PROVIDER=minimax|g' \$F 2>/dev/null || true
      sed -i 's|api.minimaxi.chat|api.minimax.io|g' \$F 2>/dev/null || true
      grep -q 'ANTHROPIC_BASE_URL' \$F || echo 'ANTHROPIC_BASE_URL=${MINIMAX_ANTHROPIC_BASE}' >> \$F
      sed -i 's|ANTHROPIC_BASE_URL=.*|ANTHROPIC_BASE_URL=${MINIMAX_ANTHROPIC_BASE}|g' \$F 2>/dev/null || true
      grep -q 'MINIMAX_API_KEY' \$F || echo 'MINIMAX_API_KEY=${MINIMAX_KEY}' >> \$F
      sed -i 's|MINIMAX_API_KEY=.*|MINIMAX_API_KEY=${MINIMAX_KEY}|g' \$F 2>/dev/null || true
    done
    echo 'Env patched in container'
  " 2>&1 | tail -3 || echo "  hermes${i}: container exec failed (try restart)"
done

# ── 5. Restart hermes containers ─────────────────────────────────────────────
echo "=== 5. Restart hermes containers ==="
COMPOSE_DIR=$(find /opt -name "docker-compose*.yml" -o -name "docker-compose*.yaml" 2>/dev/null | xargs grep -l "hermes1" 2>/dev/null | head -1 | xargs dirname 2>/dev/null)
if [ -n "$COMPOSE_DIR" ]; then
  cd "$COMPOSE_DIR"
  docker compose restart hermes1 hermes2 hermes3 hermes4 hermes5 2>/dev/null || \
    docker-compose restart hermes1 hermes2 hermes3 hermes4 hermes5 2>/dev/null || true
else
  for i in 1 2 3 4 5; do
    docker restart hermes${i} 2>/dev/null && echo "  hermes${i} restarted" || echo "  hermes${i} restart failed"
  done
fi
sleep 8

# ── 6. Test MiniMax endpoint directly ────────────────────────────────────────
echo "=== 6. Test MiniMax direct (Anthropic SDK endpoint) ==="
python3 - << PYEOF
import urllib.request, json, os

url = "https://api.minimax.io/anthropic/messages"
headers = {
    "x-api-key": "${MINIMAX_KEY}",
    "anthropic-version": "2023-06-01",
    "content-type": "application/json"
}
body = json.dumps({
    "model": "${MINIMAX_MODEL}",
    "max_tokens": 20,
    "messages": [{"role": "user", "content": "Reply with: MINIMAX OK"}]
}).encode()

req = urllib.request.Request(url, body, headers)
try:
    with urllib.request.urlopen(req, timeout=30) as r:
        resp = json.loads(r.read())
        print("  DIRECT TEST:", resp.get("content", [{}])[0].get("text", "no text"))
except Exception as e:
    print(f"  DIRECT TEST FAILED: {e}")
PYEOF

# ── 7. Test via LiteLLM proxy ─────────────────────────────────────────────────
echo "=== 7. Test via LiteLLM proxy ==="
MASTER=$(grep LITELLM_MASTER_KEY /opt/litellm/.env | cut -d= -f2 2>/dev/null || echo "sk-hermes-master")
curl -sf http://localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer ${MASTER}" \
  -H "Content-Type: application/json" \
  -d "{\"model\":\"minimax-fast\",\"messages\":[{\"role\":\"user\",\"content\":\"Reply: LITELLM OK\"}],\"max_tokens\":10}" \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print('  LITELLM TEST:', d['choices'][0]['message']['content'])" \
  2>/dev/null || echo "  LITELLM TEST: failed - check /var/log/litellm.log"

echo ""
echo "=== DONE — All services updated to MiniMax-M2.7-highspeed ==="
echo "=== NO Anthropic API key needed or used anywhere ==="
```
