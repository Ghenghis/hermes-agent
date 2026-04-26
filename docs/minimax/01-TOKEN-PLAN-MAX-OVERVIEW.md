# MiniMax Token Plan — Max Tier ($80/mo) — Complete Blueprint

> **Source:** https://platform.minimax.io/docs/guides/pricing-token-plan  
> **Your current plan:** Max — $80/month, billed monthly  
> **API Key type:** Token Plan Key — `sk-cp-...` — this is your ONLY key  
> **API Host:** `https://api.minimax.io`  
> **CRITICAL:** You use the `anthropic` Python SDK but pointed at MiniMax. There is NO Anthropic API key. `MiniMax-M2.7-highspeed` replaces every `claude-*` model name everywhere.

---

## Plan Tiers Overview

```svg
<svg viewBox="0 0 900 380" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="900" height="380" fill="#0d1117" rx="12"/>
  <text x="450" y="30" text-anchor="middle" fill="#e6edf3" font-size="16" font-weight="bold">MiniMax Token Plan — Tier Comparison</text>

  <!-- Starter -->
  <rect x="20" y="50" width="200" height="290" fill="#161b22" rx="8" stroke="#30363d" stroke-width="1.5"/>
  <text x="120" y="75" text-anchor="middle" fill="#8b949e" font-size="13" font-weight="bold">Starter</text>
  <text x="120" y="97" text-anchor="middle" fill="#8b949e" font-size="20" font-weight="bold">$8</text>
  <text x="120" y="113" text-anchor="middle" fill="#6e7681" font-size="9">per month</text>
  <line x1="35" y1="122" x2="205" y2="122" stroke="#30363d" stroke-width="0.8"/>
  <text x="35" y="142" fill="#8b949e" font-size="10">1,500 req / 5 hours</text>
  <text x="35" y="160" fill="#8b949e" font-size="10">MiniMax-M2.7-highspeed</text>
  <text x="35" y="178" fill="#8b949e" font-size="10">web_search MCP</text>
  <text x="35" y="196" fill="#8b949e" font-size="10">understand_image MCP</text>
  <text x="35" y="214" fill="#8b949e" font-size="10">Coding tool compatible</text>

  <!-- Pro -->
  <rect x="235" y="50" width="200" height="290" fill="#161b22" rx="8" stroke="#30363d" stroke-width="1.5"/>
  <text x="335" y="75" text-anchor="middle" fill="#8b949e" font-size="13" font-weight="bold">Pro</text>
  <text x="335" y="97" text-anchor="middle" fill="#8b949e" font-size="20" font-weight="bold">$24</text>
  <text x="335" y="113" text-anchor="middle" fill="#6e7681" font-size="9">per month</text>
  <line x1="250" y1="122" x2="420" y2="122" stroke="#30363d" stroke-width="0.8"/>
  <text x="250" y="142" fill="#8b949e" font-size="10">4,500 req / 5 hours</text>
  <text x="250" y="160" fill="#8b949e" font-size="10">MiniMax-M2.7-highspeed</text>
  <text x="250" y="178" fill="#8b949e" font-size="10">web_search MCP</text>
  <text x="250" y="196" fill="#8b949e" font-size="10">understand_image MCP</text>
  <text x="250" y="214" fill="#8b949e" font-size="10">3x Starter plan usage</text>

  <!-- Ultra -->
  <rect x="450" y="50" width="200" height="290" fill="#161b22" rx="8" stroke="#30363d" stroke-width="1.5"/>
  <text x="550" y="75" text-anchor="middle" fill="#8b949e" font-size="13" font-weight="bold">Ultra</text>
  <text x="550" y="97" text-anchor="middle" fill="#8b949e" font-size="20" font-weight="bold">$40</text>
  <text x="550" y="113" text-anchor="middle" fill="#6e7681" font-size="9">per month</text>
  <line x1="465" y1="122" x2="635" y2="122" stroke="#30363d" stroke-width="0.8"/>
  <text x="465" y="142" fill="#8b949e" font-size="10">7,500 req / 5 hours</text>
  <text x="465" y="160" fill="#8b949e" font-size="10">MiniMax-M2.7-highspeed</text>
  <text x="465" y="178" fill="#8b949e" font-size="10">web_search MCP</text>
  <text x="465" y="196" fill="#8b949e" font-size="10">understand_image MCP</text>
  <text x="465" y="214" fill="#8b949e" font-size="10">5x Starter plan usage</text>

  <!-- MAX — highlighted -->
  <rect x="665" y="40" width="215" height="310" fill="#1c2128" rx="8" stroke="#ffa657" stroke-width="2.5"/>
  <rect x="745" y="30" width="75" height="22" fill="#ffa657" rx="4"/>
  <text x="782" y="45" text-anchor="middle" fill="#0d1117" font-size="10" font-weight="bold">TOP PICK ★</text>
  <text x="772" y="75" text-anchor="middle" fill="#ffa657" font-size="13" font-weight="bold">Max</text>
  <text x="772" y="97" text-anchor="middle" fill="#ffa657" font-size="20" font-weight="bold">$80</text>
  <text x="772" y="113" text-anchor="middle" fill="#8b949e" font-size="9">per month</text>
  <line x1="680" y1="122" x2="865" y2="122" stroke="#ffa657" stroke-width="0.8"/>
  <text x="680" y="142" fill="#e6edf3" font-size="10">15,000 req / 5 hours</text>
  <text x="680" y="160" fill="#3fb950" font-size="10">✓ MiniMax-M2.7-highspeed</text>
  <text x="680" y="178" fill="#3fb950" font-size="10">✓ ~100 TPS sustained</text>
  <text x="680" y="196" fill="#3fb950" font-size="10">✓ web_search MCP</text>
  <text x="680" y="214" fill="#3fb950" font-size="10">✓ understand_image MCP</text>
  <text x="680" y="232" fill="#3fb950" font-size="10">✓ Image understanding</text>
  <text x="680" y="250" fill="#3fb950" font-size="10">✓ All coding tools</text>
  <text x="680" y="268" fill="#3fb950" font-size="10">✓ 10x Starter usage</text>
  <text x="680" y="286" fill="#ffa657" font-size="10">→ YOUR CURRENT PLAN</text>

  <!-- req/5h scale bar -->
  <text x="450" y="358" text-anchor="middle" fill="#6e7681" font-size="10">Requests per 5-hour window: Starter 1,500 → Pro 4,500 → Ultra 7,500 → Max 15,000</text>
</svg>
```

---

## What the $80 Max Plan Gives You

| Feature                          | Included                 | Notes                                                                                                                     |
| -------------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| **Model**                        | `MiniMax-M2.7-highspeed` | ~100 TPS, 204,800 token context                                                                                           |
| **Requests**                     | 15,000 per 5-hour window | Resets every 5 hours                                                                                                      |
| **web_search MCP**               | ✅                        | Real-time web search in coding IDEs                                                                                       |
| **understand_image MCP**         | ✅                        | Image analysis in coding IDEs                                                                                             |
| **Image understanding (vision)** | ✅                        | Native multimodal in M2.7-highspeed                                                                                       |
| **All coding tool integrations** | ✅                        | Claude Code, Cursor, Windsurf, Kilo Code, Cline, OpenCode, OpenClaw, Hermes Agent, Mini-Agent, TRAE, Roo Code, Zed, Droid |
| **Tool use / function calling**  | ✅                        | Parallel tool calls supported                                                                                             |
| **Interleaved thinking**         | ✅                        | `reasoning_split: true` separates chain-of-thought                                                                        |
| **Streaming**                    | ✅                        | SSE streaming responses                                                                                                   |
| **OpenAI SDK compatible**        | ✅                        | Base URL: `https://api.minimax.io/v1`                                                                                     |
| **Anthropic SDK compatible**     | ✅                        | Base URL: `https://api.minimax.io/anthropic` (recommended)                                                                |

> **Note:** TTS, Video, Image Gen, Music are **Pay-as-you-go** — NOT included in the Token Plan. The Token Plan covers text generation and the MCP tools only.

---

## API Endpoints

```svg
<svg viewBox="0 0 860 220" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="860" height="220" fill="#0d1117" rx="12"/>
  <text x="430" y="28" text-anchor="middle" fill="#e6edf3" font-size="14" font-weight="bold">API Endpoint Reference — Token Plan Key</text>

  <!-- OpenAI compat -->
  <rect x="20" y="45" width="395" height="155" fill="#161b22" rx="8" stroke="#3fb950" stroke-width="1.5"/>
  <text x="217" y="68" text-anchor="middle" fill="#3fb950" font-size="12" font-weight="bold">OpenAI SDK Compatible</text>
  <text x="40" y="92" fill="#58a6ff" font-size="11" font-weight="bold">Base URL:</text>
  <text x="40" y="110" fill="#e6edf3" font-size="11">https://api.minimax.io/v1</text>
  <text x="40" y="132" fill="#58a6ff" font-size="11" font-weight="bold">Auth Header:</text>
  <text x="40" y="150" fill="#e6edf3" font-size="11">Authorization: Bearer YOUR_API_KEY</text>
  <text x="40" y="172" fill="#8b949e" font-size="10">Endpoints: /v1/chat/completions · /v1/models</text>
  <text x="40" y="188" fill="#8b949e" font-size="10">SDK: from openai import OpenAI</text>

  <!-- Anthropic compat -->
  <rect x="445" y="45" width="395" height="155" fill="#161b22" rx="8" stroke="#ffa657" stroke-width="1.5"/>
  <text x="642" y="68" text-anchor="middle" fill="#ffa657" font-size="12" font-weight="bold">Anthropic SDK Compatible (Recommended)</text>
  <text x="465" y="92" fill="#58a6ff" font-size="11" font-weight="bold">Base URL:</text>
  <text x="465" y="110" fill="#e6edf3" font-size="11">https://api.minimax.io/anthropic</text>
  <text x="465" y="132" fill="#58a6ff" font-size="11" font-weight="bold">Auth Header:</text>
  <text x="465" y="150" fill="#e6edf3" font-size="11">x-api-key: YOUR_API_KEY</text>
  <text x="465" y="172" fill="#8b949e" font-size="10">Endpoints: /anthropic/messages</text>
  <text x="465" y="188" fill="#ffa657" font-size="10">SDK: import anthropic — NO Anthropic key needed</text>
</svg>
```

---

## Quick-Start Authentication Test

```bash
# OpenAI-compatible test
curl -s https://api.minimax.io/v1/chat/completions \
  -H "Authorization: Bearer YOUR_TOKEN_PLAN_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"MiniMax-M2.7-highspeed","messages":[{"role":"user","content":"hi"}],"max_tokens":10}'

# Anthropic SDK compatible — MiniMax endpoint (NO real Anthropic key)
curl -s https://api.minimax.io/anthropic/messages \
  -H "x-api-key: YOUR_TOKEN_PLAN_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{"model":"MiniMax-M2.7-highspeed","messages":[{"role":"user","content":"hi"}],"max_tokens":10}'
```

## The Anthropic SDK Pattern (Used by all Hermes bots)

```python
# This is how every hermes bot, Mini-Agent, and agent script connects.
# The `anthropic` package is just a client library — the server is MiniMax.
import anthropic
import os

client = anthropic.Anthropic(
    base_url="https://api.minimax.io/anthropic",  # MiniMax endpoint
    api_key=os.environ["MINIMAX_API_KEY"],         # Your sk-cp-... key
)

response = client.messages.create(
    model="MiniMax-M2.7-highspeed",  # NOT claude-sonnet, NOT claude-opus
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}]
)
```

## Environment Variables — All Hermes Services

```bash
# Every container, every service, every script must use these:
MINIMAX_API_KEY=YOUR_MINIMAX_API_KEY...
ANTHROPIC_BASE_URL=https://api.minimax.io/anthropic
ANTHROPIC_API_KEY=sk-cp-...   # same key — some SDKs read this env var name
MINIMAX_BASE_URL=https://api.minimax.io/v1
HERMES_MODEL=MiniMax-M2.7-highspeed
HERMES_PROVIDER=minimax

# NEVER set these — you don't have them:
# ANTHROPIC_API_KEY=sk-ant-...  ← WRONG, does not exist
# HERMES_MODEL=claude-sonnet-4-5  ← WRONG, will fail
```

---

## See Also (this collection)

- `02-TEXT-MODELS.md` — M2.7 capabilities, tool use, vision, reasoning
- `03-TTS-VOICE.md` — Speech models, voice clone, WebSocket streaming
- `04-MCP-TOOLS.md` — web_search + understand_image configuration
- `05-CODING-TOOLS.md` — All IDE integrations
- `06-DEPLOY-LOCAL.md` — Homelab / local server
- `07-DEPLOY-VPS.md` — Hostinger VPS / cloud
- `08-DEPLOY-HERMES.md` — Hermes ecosystem integration
