# MiniMax MCP Tools — web_search + understand_image

> **Included in:** Token Plan (all tiers — Starter, Pro, Ultra, Max)  
> **Source:** https://platform.minimax.io/docs/token-plan/mcp-guide  
> **Package:** `uvx minimax-coding-plan-mcp` (Python, via uv/uvx)  
> **Requires:** Token Plan API Key + `uvx` installed

---

## What These Tools Do

```svg
<svg viewBox="0 0 860 260" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="860" height="260" fill="#0d1117" rx="12"/>
  <text x="430" y="28" text-anchor="middle" fill="#e6edf3" font-size="14" font-weight="bold">MiniMax MCP Tools — Token Plan Exclusive</text>

  <rect x="20" y="45" width="400" height="195" fill="#161b22" rx="8" stroke="#3fb950" stroke-width="2"/>
  <text x="220" y="70" text-anchor="middle" fill="#3fb950" font-size="13" font-weight="bold">web_search</text>
  <text x="40" y="95" fill="#e6edf3" font-size="11">Real-time web search during coding sessions</text>
  <text x="40" y="115" fill="#8b949e" font-size="10">• Searches the live internet</text>
  <text x="40" y="131" fill="#8b949e" font-size="10">• Returns structured results with sources</text>
  <text x="40" y="147" fill="#8b949e" font-size="10">• Works inside any MCP-compatible IDE</text>
  <text x="40" y="163" fill="#8b949e" font-size="10">• Claude Code, Cursor, Windsurf, OpenCode, Zed</text>
  <text x="40" y="183" fill="#ffa657" font-size="10">Hermes use: research during agentic tasks</text>
  <text x="40" y="199" fill="#ffa657" font-size="10">Windsurf use: search docs while coding NOW</text>
  <text x="40" y="218" fill="#3fb950" font-size="10">→ Available at no extra cost on your $80 plan</text>

  <rect x="440" y="45" width="400" height="195" fill="#161b22" rx="8" stroke="#58a6ff" stroke-width="2"/>
  <text x="640" y="70" text-anchor="middle" fill="#58a6ff" font-size="13" font-weight="bold">understand_image</text>
  <text x="460" y="95" fill="#e6edf3" font-size="11">Image analysis inside IDE via MCP protocol</text>
  <text x="460" y="115" fill="#8b949e" font-size="10">• Analyze screenshots, UI mockups, diagrams</text>
  <text x="460" y="131" fill="#8b949e" font-size="10">• Read charts, error screenshots</text>
  <text x="460" y="147" fill="#8b949e" font-size="10">• Backed by M2.7-highspeed vision model</text>
  <text x="460" y="163" fill="#8b949e" font-size="10">• Same MCP server as web_search</text>
  <text x="460" y="183" fill="#ffa657" font-size="10">Hermes use: analyze images in agent tasks</text>
  <text x="460" y="199" fill="#ffa657" font-size="10">Windsurf use: explain screenshots of bugs</text>
  <text x="460" y="218" fill="#58a6ff" font-size="10">→ Native multimodal — M2.7-highspeed</text>
</svg>
```

---

## Prerequisites

```bash
# Install uv (Linux/macOS/WSL)
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc   # or ~/.zshrc

# Install uv (Windows PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# Verify
uvx --version
```

---

## Configuration Per IDE

```svg
<svg viewBox="0 0 860 380" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="860" height="380" fill="#0d1117" rx="12"/>
  <text x="430" y="28" text-anchor="middle" fill="#e6edf3" font-size="14" font-weight="bold">MCP Configuration — IDE Matrix</text>

  <!-- Windsurf -->
  <rect x="20" y="45" width="400" height="140" fill="#161b22" rx="8" stroke="#ffa657" stroke-width="2"/>
  <text x="220" y="65" text-anchor="middle" fill="#ffa657" font-size="12" font-weight="bold">Windsurf (this IDE) ★ Priority</text>
  <text x="35" y="85" fill="#8b949e" font-size="10">File: ~/.codeium/windsurf/mcp_config.json</text>
  <text x="35" y="103" fill="#3fb950" font-size="9">{ "mcpServers": { "MiniMax": {</text>
  <text x="35" y="118" fill="#3fb950" font-size="9">  "command": "uvx",</text>
  <text x="35" y="133" fill="#3fb950" font-size="9">  "args": ["minimax-coding-plan-mcp"],</text>
  <text x="35" y="148" fill="#3fb950" font-size="9">  "env": { "MINIMAX_API_KEY": "sk-cp-...",</text>
  <text x="35" y="163" fill="#3fb950" font-size="9">          "MINIMAX_API_HOST": "https://api.minimax.io" } } } }</text>

  <!-- Claude Code -->
  <rect x="440" y="45" width="400" height="140" fill="#161b22" rx="8" stroke="#58a6ff" stroke-width="1.5"/>
  <text x="640" y="65" text-anchor="middle" fill="#58a6ff" font-size="12" font-weight="bold">Claude Code (CLI)</text>
  <text x="455" y="85" fill="#8b949e" font-size="10">One-liner install:</text>
  <text x="455" y="103" fill="#3fb950" font-size="9">claude mcp add -s user MiniMax \</text>
  <text x="455" y="118" fill="#3fb950" font-size="9">  --env MINIMAX_API_KEY=sk-cp-... \</text>
  <text x="455" y="133" fill="#3fb950" font-size="9">  --env MINIMAX_API_HOST=https://api.minimax.io \</text>
  <text x="455" y="148" fill="#3fb950" font-size="9">  -- uvx minimax-coding-plan-mcp -y</text>
  <text x="455" y="168" fill="#8b949e" font-size="9">Verify: /mcp → check web_search + understand_image</text>

  <!-- Cursor -->
  <rect x="20" y="200" width="400" height="140" fill="#161b22" rx="8" stroke="#30363d" stroke-width="1.5"/>
  <text x="220" y="220" text-anchor="middle" fill="#8b949e" font-size="12" font-weight="bold">Cursor</text>
  <text x="35" y="240" fill="#8b949e" font-size="10">Cursor → Preferences → Settings → Tools &amp; Integrations → MCP</text>
  <text x="35" y="258" fill="#8b949e" font-size="10">Add to mcp.json:</text>
  <text x="35" y="276" fill="#3fb950" font-size="9">{ "mcpServers": { "MiniMax": {</text>
  <text x="35" y="291" fill="#3fb950" font-size="9">  "command": "uvx", "args": ["minimax-coding-plan-mcp"],</text>
  <text x="35" y="306" fill="#3fb950" font-size="9">  "env": { "MINIMAX_API_KEY": "sk-cp-...",</text>
  <text x="35" y="321" fill="#3fb950" font-size="9">          "MINIMAX_API_HOST": "https://api.minimax.io",</text>
  <text x="35" y="336" fill="#3fb950" font-size="9">          "MINIMAX_MCP_BASE_PATH": "/tmp/minimax-output" } } } }</text>

  <!-- OpenCode -->
  <rect x="440" y="200" width="400" height="140" fill="#161b22" rx="8" stroke="#30363d" stroke-width="1.5"/>
  <text x="640" y="220" text-anchor="middle" fill="#8b949e" font-size="12" font-weight="bold">OpenCode / Mini-Agent</text>
  <text x="455" y="240" fill="#8b949e" font-size="10">File: ~/.config/opencode/opencode.json</text>
  <text x="455" y="258" fill="#3fb950" font-size="9">{ "mcp": { "servers": { "minimax": {</text>
  <text x="455" y="273" fill="#3fb950" font-size="9">  "command": "uvx",</text>
  <text x="455" y="288" fill="#3fb950" font-size="9">  "args": ["minimax-coding-plan-mcp"],</text>
  <text x="455" y="303" fill="#3fb950" font-size="9">  "env": { "MINIMAX_API_KEY": "sk-cp-...",</text>
  <text x="455" y="318" fill="#3fb950" font-size="9">          "MINIMAX_API_HOST": "https://api.minimax.io" } } } } }</text>
  <text x="455" y="336" fill="#8b949e" font-size="9">Mini-Agent: same via ~/.mini-agent/config/config.yaml</text>
</svg>
```

---

## Environment Variables

| Variable | Value | Required |
|---|---|---|
| `MINIMAX_API_KEY` | Your Token Plan key (`sk-cp-...`) | ✅ |
| `MINIMAX_API_HOST` | `https://api.minimax.io` | ✅ |
| `MINIMAX_MCP_BASE_PATH` | Local dir for file output (e.g. `/tmp/minimax`) | Optional |
| `MINIMAX_API_RESOURCE_MODE` | `url` (default) or `local` | Optional |

---

## Install on VPS / Headless Server

```bash
# Install uv on VPS (as root or service user)
curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc

# Test the MCP package directly
MINIMAX_API_KEY=sk-cp-YOUR_KEY \
MINIMAX_API_HOST=https://api.minimax.io \
uvx minimax-coding-plan-mcp --help
```

> On the VPS the MCP server runs only when an IDE or agent invokes it via stdio — it is not a daemon. No port required.
