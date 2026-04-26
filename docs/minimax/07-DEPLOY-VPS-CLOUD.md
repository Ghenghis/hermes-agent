# MiniMax — VPS / Cloud Deployment Blueprint

> **Your VPS:** Hostinger, `YOUR_VPS_IP`, root access via SSH alias `daveai`  
> **Current services:** LiteLLM :4000, Open WebUI :7860, 5x Hermes Discord bots, Shiba memory :18789  
> **This doc:** Exact commands for your live VPS.

---

## VPS Service Map

```svg
<svg viewBox="0 0 900 460" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="900" height="460" fill="#0d1117" rx="12"/>
  <text x="450" y="28" text-anchor="middle" fill="#e6edf3" font-size="15" font-weight="bold">VPS YOUR_VPS_IP — Full Service Architecture</text>

  <!-- VPS box -->
  <rect x="10" y="40" width="880" height="400" fill="#0d1117" rx="8" stroke="#30363d" stroke-width="1" stroke-dasharray="6,3"/>
  <text x="450" y="60" text-anchor="middle" fill="#6e7681" font-size="10">HOSTINGER VPS · YOUR_VPS_IP · Ubuntu · 14GB RAM · 130GB disk</text>

  <!-- Open WebUI -->
  <rect x="25" y="75" width="145" height="65" fill="#161b22" rx="6" stroke="#58a6ff" stroke-width="1.5"/>
  <text x="97" y="96" text-anchor="middle" fill="#58a6ff" font-size="11" font-weight="bold">Open WebUI</text>
  <text x="97" y="112" text-anchor="middle" fill="#8b949e" font-size="9">Docker · port 7860</text>
  <text x="97" y="127" text-anchor="middle" fill="#8b949e" font-size="9">→ LiteLLM :4000</text>

  <!-- Hermes 1-5 -->
  <rect x="25" y="160" width="145" height="85" fill="#161b22" rx="6" stroke="#3fb950" stroke-width="1.5"/>
  <text x="97" y="180" text-anchor="middle" fill="#3fb950" font-size="11" font-weight="bold">Hermes 1–5</text>
  <text x="97" y="196" text-anchor="middle" fill="#8b949e" font-size="9">Docker containers</text>
  <text x="97" y="212" text-anchor="middle" fill="#8b949e" font-size="9">Discord bots</text>
  <text x="97" y="228" text-anchor="middle" fill="#ffa657" font-size="9">→ api.minimax.io direct</text>
  <text x="97" y="242" text-anchor="middle" fill="#ffa657" font-size="9">M2.5-highspeed ✅</text>

  <!-- Shiba Memory -->
  <rect x="25" y="265" width="145" height="65" fill="#161b22" rx="6" stroke="#a371f7" stroke-width="1.5"/>
  <text x="97" y="286" text-anchor="middle" fill="#a371f7" font-size="11" font-weight="bold">Shiba Memory</text>
  <text x="97" y="302" text-anchor="middle" fill="#8b949e" font-size="9">shiba-gateway :18789</text>
  <text x="97" y="318" text-anchor="middle" fill="#8b949e" font-size="9">postgres :5499</text>

  <!-- LiteLLM -->
  <rect x="220" y="95" width="175" height="200" fill="#1c2128" rx="8" stroke="#ffa657" stroke-width="2"/>
  <text x="307" y="118" text-anchor="middle" fill="#ffa657" font-size="12" font-weight="bold">LiteLLM Proxy</text>
  <text x="307" y="135" text-anchor="middle" fill="#8b949e" font-size="9">systemd · port 4000</text>
  <text x="307" y="155" text-anchor="middle" fill="#8b949e" font-size="9">/opt/litellm/config.yaml</text>
  <text x="307" y="172" text-anchor="middle" fill="#8b949e" font-size="9">/opt/litellm/.env</text>
  <line x1="245" y1="190" x2="305" y2="190" stroke="#30363d" stroke-width="0.5"/>
  <text x="235" y="208" fill="#e6edf3" font-size="9">minimax-fast</text>
  <text x="235" y="224" fill="#e6edf3" font-size="9">minimax-quality</text>
  <text x="235" y="240" fill="#e6edf3" font-size="9">minimax-vision ← NEW</text>
  <text x="235" y="256" fill="#8b949e" font-size="9">lmstudio fallback</text>
  <text x="235" y="275" fill="#3fb950" font-size="9">drop_params: false ← fix</text>

  <!-- Edge TTS -->
  <rect x="25" y="350" width="145" height="65" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1.5"/>
  <text x="97" y="371" text-anchor="middle" fill="#8b949e" font-size="11" font-weight="bold">edge-tts-server</text>
  <text x="97" y="387" text-anchor="middle" fill="#8b949e" font-size="9">port 5050 · Docker</text>
  <text x="97" y="402" text-anchor="middle" fill="#6e7681" font-size="9">→ replace with MiniMax TTS</text>

  <!-- Arrows: services → LiteLLM -->
  <line x1="170" y1="107" x2="220" y2="150" stroke="#58a6ff" stroke-width="1.5"/>
  <line x1="170" y1="202" x2="220" y2="202" stroke="#3fb950" stroke-width="1"/>

  <!-- LiteLLM → MiniMax cloud -->
  <line x1="395" y1="195" x2="455" y2="195" stroke="#ffa657" stroke-width="2"/>

  <!-- MiniMax Cloud -->
  <rect x="460" y="75" width="400" height="355" fill="#0d1117" rx="8" stroke="#ffa657" stroke-width="1" stroke-dasharray="5,3"/>
  <text x="660" y="97" text-anchor="middle" fill="#ffa657" font-size="11">api.minimax.io — CLOUD</text>

  <rect x="475" y="110" width="170" height="65" fill="#1c2128" rx="6" stroke="#ffa657" stroke-width="2"/>
  <text x="560" y="132" text-anchor="middle" fill="#ffa657" font-size="11" font-weight="bold">M2.7-highspeed</text>
  <text x="560" y="150" text-anchor="middle" fill="#8b949e" font-size="9">Token Plan · ~100 TPS</text>
  <text x="560" y="166" text-anchor="middle" fill="#8b949e" font-size="9">vision · tools · thinking</text>

  <rect x="475" y="195" width="170" height="55" fill="#161b22" rx="6" stroke="#3fb950" stroke-width="1.5"/>
  <text x="560" y="218" text-anchor="middle" fill="#3fb950" font-size="11">MCP Tools</text>
  <text x="560" y="236" text-anchor="middle" fill="#8b949e" font-size="9">web_search · understand_image</text>

  <rect x="475" y="270" width="170" height="55" fill="#161b22" rx="6" stroke="#a371f7" stroke-width="1.5"/>
  <text x="560" y="293" text-anchor="middle" fill="#a371f7" font-size="11">TTS / Voice</text>
  <text x="560" y="311" text-anchor="middle" fill="#8b949e" font-size="9">speech-2.8-hd · turbo</text>

  <rect x="475" y="345" width="170" height="55" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1.5"/>
  <text x="560" y="368" text-anchor="middle" fill="#8b949e" font-size="11">Video / Image / Music</text>
  <text x="560" y="386" text-anchor="middle" fill="#8b949e" font-size="9">PayGo · Hailuo-2.3</text>

  <rect x="665" y="110" width="175" height="125" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1.5"/>
  <text x="752" y="130" text-anchor="middle" fill="#8b949e" font-size="11" font-weight="bold">Model m2.5 → m2.7</text>
  <text x="675" y="150" fill="#8b949e" font-size="9">Hermes bots: m2.5 ✅</text>
  <text x="675" y="166" fill="#ffa657" font-size="9">LiteLLM: m2.7 pending fix</text>
  <text x="675" y="186" fill="#3fb950" font-size="9">→ Fix key typo first</text>
  <text x="675" y="202" fill="#3fb950" font-size="9">→ Then update bots to m2.7</text>
  <text x="675" y="222" fill="#8b949e" font-size="9">base: api.minimaxi.chat/v1</text>
</svg>
```

---

## Critical Fixes — Apply These Now

### 1. Fix API Key Typo

```bash
ssh daveai
sed -i 's|cz0i8wp|cz0i9wp|g' /opt/litellm/.env
grep MINIMAX_API_KEY /opt/litellm/.env   # verify
```

### 2. Update LiteLLM Config

```bash
cat > /opt/litellm/config.yaml << 'EOF'
model_list:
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

  - model_name: siliconflow-fast
    litellm_params:
      model: openai/Qwen/Qwen2.5-7B-Instruct
      api_base: https://api.siliconflow.com/v1
      api_key: os.environ/SILICONFLOW_API_KEY
      timeout: 30

  - model_name: local-fallback
    litellm_params:
      model: openai/local
      api_base: http://100.117.190.97:1234/v1
      api_key: lmstudio
      timeout: 120

router_settings:
  routing_strategy: latency-based-routing
  num_retries: 2
  fallbacks:
    - {"minimax-fast": ["siliconflow-fast", "local-fallback"]}
    - {"minimax-quality": ["minimax-fast", "local-fallback"]}

litellm_settings:
  drop_params: false
  request_timeout: 60

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
EOF
```

### 3. Restart LiteLLM Clean

```bash
pkill -9 -f litellm
sleep 3
systemctl start litellm
sleep 8

# Verify models
curl -s http://localhost:4000/v1/models \
  -H "Authorization: Bearer $(grep LITELLM_MASTER_KEY /opt/litellm/.env | cut -d= -f2)" \
  | python3 -m json.tool | grep '"id"'

# Test MiniMax chat
curl -s http://localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer $(grep LITELLM_MASTER_KEY /opt/litellm/.env | cut -d= -f2)" \
  -H "Content-Type: application/json" \
  -d '{"model":"minimax-fast","messages":[{"role":"user","content":"hi"}],"max_tokens":10}'
```

### 4. Install MCP Tools on VPS

```bash
# Install uv
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc

# Test MCP package
MINIMAX_API_KEY=$(grep MINIMAX_API_KEY /opt/litellm/.env | cut -d= -f2) \
MINIMAX_API_HOST=https://api.minimax.io \
uvx minimax-coding-plan-mcp --help
```

> The MCP server on VPS is useful when running Mini-Agent or headless coding agents on the VPS itself, not for IDE use.

---

## Hermes Bots — Update to M2.7

Currently bots use `MiniMax-M2.5-highspeed` via `api.minimaxi.chat/v1`. After LiteLLM fix confirmed working, update all 5 containers:

```bash
# Update each Hermes container's .env
for i in 1 2 3 4 5; do
  docker exec hermes${i} sh -c '
    sed -i "s|MiniMax-M2.5-highspeed|MiniMax-M2.7-highspeed|g" /opt/data/.env
    sed -i "s|api.minimaxi.chat|api.minimax.io|g" /opt/data/.env
  '
  docker restart hermes${i}
done
```

---

## Nginx Reverse Proxy (Optional — expose LiteLLM externally)

```nginx
# /etc/nginx/sites-available/litellm
server {
    listen 443 ssl;
    server_name llm.yourdomain.com;
    ssl_certificate /etc/letsencrypt/live/llm.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/llm.yourdomain.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:4000;
        proxy_set_header Authorization $http_authorization;
        proxy_set_header Content-Type $http_content_type;
        proxy_buffering off;
        proxy_read_timeout 120s;
    }
}
```
