# MiniMax — Local / Homelab Deployment Blueprint

> MiniMax is a cloud API — no model weights run locally.  
> "Local deployment" means running a **local proxy** (LiteLLM) that routes to MiniMax API.  
> This enables any local tool (Open WebUI, LM Studio, Ollama frontends) to use MiniMax.

---

## Architecture Overview

```svg
<svg viewBox="0 0 900 400" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="900" height="400" fill="#0d1117" rx="12"/>
  <text x="450" y="28" text-anchor="middle" fill="#e6edf3" font-size="15" font-weight="bold">Homelab — MiniMax Integration Blueprint</text>

  <!-- Local machine box -->
  <rect x="15" y="45" width="510" height="330" fill="#0d1117" rx="8" stroke="#30363d" stroke-width="1" stroke-dasharray="6,3"/>
  <text x="270" y="65" text-anchor="middle" fill="#6e7681" font-size="11">LOCAL MACHINE / HOMELAB SERVER</text>

  <!-- Open WebUI -->
  <rect x="30" y="80" width="140" height="70" fill="#161b22" rx="6" stroke="#58a6ff" stroke-width="1.5"/>
  <text x="100" y="103" text-anchor="middle" fill="#58a6ff" font-size="11" font-weight="bold">Open WebUI</text>
  <text x="100" y="119" text-anchor="middle" fill="#8b949e" font-size="9">port 7860 or 3000</text>
  <text x="100" y="135" text-anchor="middle" fill="#8b949e" font-size="9">Chat interface</text>

  <!-- LM Studio / Ollama -->
  <rect x="30" y="175" width="140" height="70" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1.5"/>
  <text x="100" y="198" text-anchor="middle" fill="#8b949e" font-size="11" font-weight="bold">LM Studio</text>
  <text x="100" y="214" text-anchor="middle" fill="#8b949e" font-size="9">Local fallback</text>
  <text x="100" y="230" text-anchor="middle" fill="#8b949e" font-size="9">port 1234</text>

  <!-- IDE (Windsurf/Cursor) -->
  <rect x="30" y="270" width="140" height="70" fill="#161b22" rx="6" stroke="#ffa657" stroke-width="1.5"/>
  <text x="100" y="293" text-anchor="middle" fill="#ffa657" font-size="11" font-weight="bold">Windsurf IDE</text>
  <text x="100" y="309" text-anchor="middle" fill="#8b949e" font-size="9">MCP client</text>
  <text x="100" y="325" text-anchor="middle" fill="#8b949e" font-size="9">uvx MCP server</text>

  <!-- LiteLLM proxy -->
  <rect x="220" y="120" width="160" height="160" fill="#1c2128" rx="8" stroke="#ffa657" stroke-width="2"/>
  <text x="300" y="145" text-anchor="middle" fill="#ffa657" font-size="12" font-weight="bold">LiteLLM Proxy</text>
  <text x="300" y="163" text-anchor="middle" fill="#8b949e" font-size="9">port 4000</text>
  <text x="235" y="183" fill="#e6edf3" font-size="9">→ routes minimax-*</text>
  <text x="235" y="199" fill="#e6edf3" font-size="9">→ routes lmstudio-*</text>
  <text x="235" y="215" fill="#e6edf3" font-size="9">→ virtual model list</text>
  <text x="235" y="233" fill="#e6edf3" font-size="9">→ load balancing</text>
  <text x="235" y="249" fill="#e6edf3" font-size="9">→ TPS tracking</text>
  <text x="235" y="265" fill="#3fb950" font-size="9">config.yaml + .env</text>

  <!-- mini-agent / hermes-agent -->
  <rect x="395" y="120" width="110" height="70" fill="#161b22" rx="6" stroke="#3fb950" stroke-width="1.5"/>
  <text x="450" y="143" text-anchor="middle" fill="#3fb950" font-size="10" font-weight="bold">Hermes Agent</text>
  <text x="450" y="159" text-anchor="middle" fill="#8b949e" font-size="9">Terminal CLI</text>
  <text x="450" y="173" text-anchor="middle" fill="#8b949e" font-size="9">api.minimax.io direct</text>

  <rect x="395" y="210" width="110" height="70" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1.5"/>
  <text x="450" y="233" text-anchor="middle" fill="#e6edf3" font-size="10" font-weight="bold">Mini-Agent</text>
  <text x="450" y="249" text-anchor="middle" fill="#8b949e" font-size="9">uv tool install</text>
  <text x="450" y="265" text-anchor="middle" fill="#8b949e" font-size="9">api.minimax.io direct</text>

  <!-- Arrows: WebUI → LiteLLM -->
  <line x1="170" y1="115" x2="220" y2="175" stroke="#58a6ff" stroke-width="1.5" marker-end="url(#a)"/>
  <!-- LM Studio → LiteLLM -->
  <line x1="170" y1="210" x2="220" y2="210" stroke="#30363d" stroke-width="1.5" marker-end="url(#a)"/>

  <defs>
    <marker id="a" markerWidth="7" markerHeight="7" refX="5" refY="3.5" orient="auto">
      <path d="M0,0 L7,3.5 L0,7 Z" fill="#8b949e"/>
    </marker>
    <marker id="b" markerWidth="7" markerHeight="7" refX="5" refY="3.5" orient="auto">
      <path d="M0,0 L7,3.5 L0,7 Z" fill="#ffa657"/>
    </marker>
  </defs>

  <!-- LiteLLM → internet -->
  <line x1="380" y1="200" x2="540" y2="200" stroke="#ffa657" stroke-width="2" marker-end="url(#b)"/>

  <!-- Internet/MiniMax cloud -->
  <rect x="545" y="70" width="330" height="290" fill="#0d1117" rx="8" stroke="#30363d" stroke-width="1" stroke-dasharray="6,3"/>
  <text x="710" y="90" text-anchor="middle" fill="#6e7681" font-size="11">MINIMAX CLOUD (api.minimax.io)</text>

  <rect x="565" y="105" width="145" height="60" fill="#1c2128" rx="6" stroke="#ffa657" stroke-width="1.5"/>
  <text x="637" y="128" text-anchor="middle" fill="#ffa657" font-size="11">M2.7-highspeed</text>
  <text x="637" y="147" text-anchor="middle" fill="#8b949e" font-size="9">~100 TPS · vision · tools</text>
  <text x="637" y="160" text-anchor="middle" fill="#8b949e" font-size="9">/v1/chat/completions</text>

  <rect x="565" y="185" width="145" height="55" fill="#161b22" rx="6" stroke="#a371f7" stroke-width="1.5"/>
  <text x="637" y="208" text-anchor="middle" fill="#a371f7" font-size="11">MCP Server</text>
  <text x="637" y="227" text-anchor="middle" fill="#8b949e" font-size="9">web_search + understand_image</text>

  <rect x="565" y="260" width="145" height="55" fill="#161b22" rx="6" stroke="#3fb950" stroke-width="1.5"/>
  <text x="637" y="283" text-anchor="middle" fill="#3fb950" font-size="11">TTS / Voice</text>
  <text x="637" y="302" text-anchor="middle" fill="#8b949e" font-size="9">speech-2.8-hd/turbo</text>

  <rect x="730" y="185" width="125" height="55" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1.5"/>
  <text x="792" y="208" text-anchor="middle" fill="#8b949e" font-size="11">Voice Clone</text>
  <text x="792" y="227" text-anchor="middle" fill="#8b949e" font-size="9">Upload audio → voice_id</text>

  <rect x="730" y="260" width="125" height="55" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1.5"/>
  <text x="792" y="283" text-anchor="middle" fill="#8b949e" font-size="11">Image / Video</text>
  <text x="792" y="302" text-anchor="middle" fill="#8b949e" font-size="9">Pay-as-you-go</text>
</svg>
```

---

## LiteLLM Setup (Local)

### Install

```bash
pip install litellm[proxy]
# or with pipx for isolation:
pipx install 'litellm[proxy]'
```

### `/opt/litellm/config.yaml`

```yaml
model_list:
  # MiniMax — primary
  - model_name: minimax-fast
    litellm_params:
      model: openai/MiniMax-M2.7-highspeed
      api_base: https://api.minimax.io/v1
      api_key: os.environ/MINIMAX_API_KEY
      timeout: 60

  - model_name: minimax-quality
    litellm_params:
      model: openai/MiniMax-M2.7
      api_base: https://api.minimax.io/v1
      api_key: os.environ/MINIMAX_API_KEY
      timeout: 60

  - model_name: minimax-vision
    litellm_params:
      model: openai/MiniMax-M2.7-highspeed
      api_base: https://api.minimax.io/v1
      api_key: os.environ/MINIMAX_API_KEY
      timeout: 60

  # Local fallback
  - model_name: local-lmstudio
    litellm_params:
      model: openai/local-model
      api_base: http://localhost:1234/v1
      api_key: lmstudio
      timeout: 120

router_settings:
  routing_strategy: latency-based-routing
  num_retries: 2
  fallbacks:
    - {"minimax-fast": ["local-lmstudio"]}

litellm_settings:
  drop_params: false
  request_timeout: 60

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
```

### `/opt/litellm/.env`

```bash
MINIMAX_API_KEY=YOUR_TOKEN_PLAN_KEY_HERE
LITELLM_MASTER_KEY=sk-local-master-key-change-me
```

### Run

```bash
# Foreground (dev)
litellm --config /opt/litellm/config.yaml --port 4000

# Background with systemd
cat > /etc/systemd/system/litellm.service << 'EOF'
[Unit]
Description=LiteLLM Proxy
After=network.target

[Service]
Type=simple
User=root
EnvironmentFile=/opt/litellm/.env
ExecStart=/usr/local/bin/litellm --config /opt/litellm/config.yaml --port 4000
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now litellm
```

---

## Open WebUI Connection

```
Admin → Settings → Connections → Add OpenAI API Connection
  URL:     http://localhost:4000/v1
  API Key: sk-local-master-key-change-me
  Name:    MiniMax via LiteLLM
```

Verify models appear: `curl -s http://localhost:4000/v1/models | python3 -m json.tool`

---

## MCP Tools on Homelab

```bash
# Install uv locally
curl -LsSf https://astral.sh/uv/install.sh | sh

# Add to Windsurf MCP config
# File: ~/.codeium/windsurf/mcp_config.json
{
  "mcpServers": {
    "MiniMax": {
      "command": "uvx",
      "args": ["minimax-coding-plan-mcp"],
      "env": {
        "MINIMAX_API_KEY": "YOUR_TOKEN_PLAN_KEY",
        "MINIMAX_API_HOST": "https://api.minimax.io"
      }
    }
  }
}
```

---

## Fix: API Key Typo (applies to all environments)

```bash
# If your .env has cz0i8wp instead of cz0i9wp:
sed -i 's|cz0i8wp|cz0i9wp|g' /opt/litellm/.env

# Restart LiteLLM
pkill -9 -f litellm && sleep 3 && systemctl start litellm

# Verify
curl -s https://api.minimax.io/v1/chat/completions \
  -H "Authorization: Bearer $(grep MINIMAX_API_KEY /opt/litellm/.env | cut -d= -f2)" \
  -H "Content-Type: application/json" \
  -d '{"model":"MiniMax-M2.7-highspeed","messages":[{"role":"user","content":"hi"}],"max_tokens":5}'
```
