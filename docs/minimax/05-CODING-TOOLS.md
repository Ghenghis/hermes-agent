# MiniMax Coding Tools — All IDE & Agent Integrations

> All tools use `MiniMax-M2.7-highspeed` via Token Plan key.  
> **API Host (global):** `https://api.minimax.io`  
> **Anthropic base:** `https://api.minimax.io/anthropic`  
> **OpenAI base:** `https://api.minimax.io/v1`

---

## Integration Map

```svg
<svg viewBox="0 0 900 480" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="900" height="480" fill="#0d1117" rx="12"/>
  <text x="450" y="28" text-anchor="middle" fill="#e6edf3" font-size="15" font-weight="bold">MiniMax M2.7 — Coding Tool Integrations</text>

  <!-- Center: MiniMax API -->
  <rect x="350" y="190" width="200" height="70" fill="#1c2128" rx="8" stroke="#ffa657" stroke-width="2"/>
  <text x="450" y="218" text-anchor="middle" fill="#ffa657" font-size="12" font-weight="bold">MiniMax API</text>
  <text x="450" y="236" text-anchor="middle" fill="#e6edf3" font-size="10">api.minimax.io</text>
  <text x="450" y="252" text-anchor="middle" fill="#8b949e" font-size="9">M2.7-highspeed · ~100 TPS</text>

  <defs>
    <marker id="arr" markerWidth="7" markerHeight="7" refX="5" refY="3.5" orient="auto">
      <path d="M0,0 L7,3.5 L0,7 Z" fill="#30363d"/>
    </marker>
  </defs>

  <!-- Hermes Agent - top left -->
  <rect x="20" y="45" width="145" height="72" fill="#161b22" rx="6" stroke="#3fb950" stroke-width="1.5"/>
  <text x="92" y="65" text-anchor="middle" fill="#3fb950" font-size="11" font-weight="bold">Hermes Agent</text>
  <text x="30" y="83" fill="#8b949e" font-size="9">Terminal agent</text>
  <text x="30" y="97" fill="#8b949e" font-size="9">Anthropic SDK</text>
  <text x="30" y="111" fill="#ffa657" font-size="9">★ Native MiniMax</text>
  <line x1="165" y1="81" x2="350" y2="210" stroke="#30363d" stroke-width="1" stroke-dasharray="4,3" marker-end="url(#arr)"/>

  <!-- OpenClaw - top center-left -->
  <rect x="200" y="45" width="145" height="72" fill="#161b22" rx="6" stroke="#58a6ff" stroke-width="1.5"/>
  <text x="272" y="65" text-anchor="middle" fill="#58a6ff" font-size="11" font-weight="bold">OpenClaw</text>
  <text x="210" y="83" fill="#8b949e" font-size="9">Browser + terminal</text>
  <text x="210" y="97" fill="#8b949e" font-size="9">OAuth sign-in</text>
  <text x="210" y="111" fill="#8b949e" font-size="9">Image MCP built-in</text>
  <line x1="310" y1="81" x2="400" y2="190" stroke="#30363d" stroke-width="1" stroke-dasharray="4,3" marker-end="url(#arr)"/>

  <!-- Claude Code - top center -->
  <rect x="380" y="45" width="145" height="72" fill="#161b22" rx="6" stroke="#a371f7" stroke-width="1.5"/>
  <text x="452" y="65" text-anchor="middle" fill="#a371f7" font-size="11" font-weight="bold">Claude Code</text>
  <text x="390" y="83" fill="#8b949e" font-size="9">CLI coding agent</text>
  <text x="390" y="97" fill="#8b949e" font-size="9">Anthropic compat</text>
  <text x="390" y="111" fill="#8b949e" font-size="9">MCP native</text>
  <line x1="450" y1="117" x2="450" y2="190" stroke="#30363d" stroke-width="1" stroke-dasharray="4,3" marker-end="url(#arr)"/>

  <!-- Cursor - top right -->
  <rect x="560" y="45" width="145" height="72" fill="#161b22" rx="6" stroke="#f0883e" stroke-width="1.5"/>
  <text x="632" y="65" text-anchor="middle" fill="#f0883e" font-size="11" font-weight="bold">Cursor</text>
  <text x="570" y="83" fill="#8b949e" font-size="9">IDE w/ AI chat</text>
  <text x="570" y="97" fill="#8b949e" font-size="9">OpenAI compat</text>
  <text x="570" y="111" fill="#8b949e" font-size="9">MCP via settings</text>
  <line x1="580" y1="81" x2="550" y2="210" stroke="#30363d" stroke-width="1" stroke-dasharray="4,3" marker-end="url(#arr)"/>

  <!-- OpenCode - mid left -->
  <rect x="20" y="170" width="145" height="72" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1.5"/>
  <text x="92" y="190" text-anchor="middle" fill="#e6edf3" font-size="11" font-weight="bold">OpenCode</text>
  <text x="30" y="208" fill="#8b949e" font-size="9">Terminal IDE</text>
  <text x="30" y="222" fill="#8b949e" font-size="9">Anthropic SDK</text>
  <text x="30" y="236" fill="#8b949e" font-size="9">npm install</text>
  <line x1="165" y1="206" x2="350" y2="225" stroke="#30363d" stroke-width="1" stroke-dasharray="4,3" marker-end="url(#arr)"/>

  <!-- Mini-Agent - mid right -->
  <rect x="735" y="170" width="145" height="72" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1.5"/>
  <text x="807" y="190" text-anchor="middle" fill="#e6edf3" font-size="11" font-weight="bold">Mini-Agent</text>
  <text x="745" y="208" fill="#8b949e" font-size="9">Minimal loop</text>
  <text x="745" y="222" fill="#8b949e" font-size="9">15 built-in skills</text>
  <text x="745" y="236" fill="#8b949e" font-size="9">MCP + memory</text>
  <line x1="735" y1="206" x2="550" y2="225" stroke="#30363d" stroke-width="1" stroke-dasharray="4,3" marker-end="url(#arr)"/>

  <!-- Kilo Code - bottom left -->
  <rect x="20" y="320" width="145" height="72" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1.5"/>
  <text x="92" y="340" text-anchor="middle" fill="#e6edf3" font-size="11" font-weight="bold">Kilo Code</text>
  <text x="30" y="358" fill="#8b949e" font-size="9">VS Code ext</text>
  <text x="30" y="372" fill="#8b949e" font-size="9">OpenAI + Anthropic</text>
  <text x="30" y="386" fill="#8b949e" font-size="9">MiniMax endpoint</text>
  <line x1="165" y1="356" x2="350" y2="260" stroke="#30363d" stroke-width="1" stroke-dasharray="4,3" marker-end="url(#arr)"/>

  <!-- Cline - bottom center -->
  <rect x="200" y="320" width="145" height="72" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1.5"/>
  <text x="272" y="340" text-anchor="middle" fill="#e6edf3" font-size="11" font-weight="bold">Cline</text>
  <text x="210" y="358" fill="#8b949e" font-size="9">VS Code ext</text>
  <text x="210" y="372" fill="#8b949e" font-size="9">OpenAI compat</text>
  <text x="210" y="386" fill="#8b949e" font-size="9">Multi-file agentic</text>
  <line x1="310" y1="340" x2="390" y2="260" stroke="#30363d" stroke-width="1" stroke-dasharray="4,3" marker-end="url(#arr)"/>

  <!-- Roo Code - bottom center -->
  <rect x="380" y="320" width="145" height="72" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1.5"/>
  <text x="452" y="340" text-anchor="middle" fill="#e6edf3" font-size="11" font-weight="bold">Roo Code</text>
  <text x="390" y="358" fill="#8b949e" font-size="9">VS Code ext</text>
  <text x="390" y="372" fill="#8b949e" font-size="9">OpenAI compat</text>
  <text x="390" y="386" fill="#8b949e" font-size="9">Boomerang tasks</text>
  <line x1="450" y1="320" x2="450" y2="260" stroke="#30363d" stroke-width="1" stroke-dasharray="4,3" marker-end="url(#arr)"/>

  <!-- Windsurf - bottom right -->
  <rect x="560" y="320" width="145" height="72" fill="#161b22" rx="6" stroke="#ffa657" stroke-width="2"/>
  <text x="632" y="340" text-anchor="middle" fill="#ffa657" font-size="11" font-weight="bold">Windsurf ★</text>
  <text x="570" y="358" fill="#8b949e" font-size="9">Current IDE</text>
  <text x="570" y="372" fill="#8b949e" font-size="9">MCP via config</text>
  <text x="570" y="386" fill="#ffa657" font-size="9">Add MCP NOW</text>
  <line x1="580" y1="340" x2="510" y2="260" stroke="#ffa657" stroke-width="1.5" stroke-dasharray="4,3" marker-end="url(#arr)"/>

  <!-- Zed + Droid - far right -->
  <rect x="735" y="320" width="145" height="72" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1.5"/>
  <text x="807" y="340" text-anchor="middle" fill="#e6edf3" font-size="11" font-weight="bold">Zed / Droid</text>
  <text x="745" y="358" fill="#8b949e" font-size="9">Zed: fast editor</text>
  <text x="745" y="372" fill="#8b949e" font-size="9">Droid: mobile</text>
  <text x="745" y="386" fill="#8b949e" font-size="9">OpenAI compat</text>
  <line x1="735" y1="356" x2="550" y2="260" stroke="#30363d" stroke-width="1" stroke-dasharray="4,3" marker-end="url(#arr)"/>

  <text x="450" y="458" text-anchor="middle" fill="#6e7681" font-size="10">All tools → api.minimax.io · Auth: Bearer (OpenAI) or x-api-key (Anthropic)</text>
</svg>
```

---

## Tool Configuration Reference

### Hermes Agent (Nous Research)

```bash
# Install
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash

# Configure MiniMax
hermes model
# → Select "MiniMax (global endpoint)"
# → Enter Token Plan API Key
# → Select MiniMax-M2.7

# Run
hermes
hermes doctor   # verify setup
```

---

### OpenClaw

```bash
# Install
curl -fsSL https://openclaw.ai/install.sh | bash

# Setup wizard → QuickStart Mode
# → Select MiniMax → Sign in OAuth → Select M2.7
# Web UI opens at minimax-portal

# Image Understanding MCP is auto-configured via Token Plan sign-in
```

---

### Claude Code (Anthropic CLI tool — uses MiniMax backend)

> Claude Code is Anthropic's CLI tool but you use it with **MiniMax** via their
> Anthropic-compatible API. You do NOT need an Anthropic account or key.

```bash
# Install Claude Code
npm install -g @anthropic-ai/claude-code

# Set env vars — point at MiniMax, use your Token Plan key
export ANTHROPIC_BASE_URL=https://api.minimax.io/anthropic
export ANTHROPIC_API_KEY=sk-cp-YOUR_MINIMAX_TOKEN_PLAN_KEY

# Model will be resolved to MiniMax-M2.7-highspeed
# When prompted for model, type: MiniMax-M2.7-highspeed

# Verify it works (should return MiniMax response, not Anthropic)
claude -p "Say: I am MiniMax M2.7"
```

```bash
# Persistent config in ~/.claude.json
{
  "apiUrl": "https://api.minimax.io/anthropic",
  "apiKey": "sk-cp-YOUR_MINIMAX_TOKEN_PLAN_KEY"
}
```

---

### OpenCode

```bash
# Install
curl -fsSL https://opencode.ai/install | bash
# or: npm i -g opencode-ai

# Authenticate
opencode auth login
# → Select MiniMax → Enter Token Plan key

# Manual config: ~/.config/opencode/opencode.json
```

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "minimax": {
      "npm": "@ai-sdk/anthropic",
      "options": {
        "baseURL": "https://api.minimax.io/anthropic/v1",
        "apiKey": "YOUR_TOKEN_PLAN_KEY"
      },
      "models": {
        "MiniMax-M2.7": { "name": "MiniMax-M2.7" }
      }
    }
  }
}
```

---

### Mini-Agent (MiniMax Official)

```bash
# Install uv first
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install Mini-Agent
uv tool install git+https://github.com/MiniMax-AI/Mini-Agent.git

# Configure
curl -fsSL https://raw.githubusercontent.com/MiniMax-AI/Mini-Agent/main/scripts/setup-config.sh | bash

# Edit ~/.mini-agent/config/config.yaml:
# api_key: "YOUR_TOKEN_PLAN_KEY"
# api_base: "https://api.minimax.io"
# model: "MiniMax-M2.7"

# Run
mini-agent
mini-agent --workspace /path/to/project
```

**Mini-Agent features:**
- Agent execution loop with file system + shell tools
- Persistent memory via Session Note Tool
- Context auto-summarization for unlimited task length
- 15 built-in professional skills (doc processing, design, testing, dev)
- MCP protocol support (web_search, knowledge graphs)
- ACP protocol + Zed editor integration

---

### Kilo Code (VS Code Extension)

1. VS Code → Extensions → search "Kilo Code" → Install
2. Settings → API Provider → **MiniMax**
3. MiniMax Entrypoint: `api.minimax.io` (international)
4. MiniMax API Key: `YOUR_TOKEN_PLAN_KEY`
5. Model: `MiniMax-M2.7`

---

### Cline (VS Code Extension)

1. VS Code → Extensions → search "Cline" → Install
2. Cline Settings → API Provider → **OpenAI Compatible**
3. Base URL: `https://api.minimax.io/v1`
4. API Key: `YOUR_TOKEN_PLAN_KEY`
5. Model: `MiniMax-M2.7-highspeed`

---

### Windsurf (Current IDE) — MCP Only

Windsurf uses its own Cascade AI — MiniMax integrates via MCP tools only.

```json
// File: ~/.codeium/windsurf/mcp_config.json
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

After adding: Windsurf → Settings → MCP → Refresh → confirm `web_search` and `understand_image` appear.
