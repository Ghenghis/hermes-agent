# MiniMax Documentation Collection

> Complete technical blueprint for MiniMax Token Plan (Max — $80/mo) integration.  
> All facts sourced directly from platform.minimax.io. No speculation.

---

## Files in This Collection

| File | Description |
|---|---|
| `01-TOKEN-PLAN-MAX-OVERVIEW.md` | Plan tiers, what $80 includes, API endpoints, auth |
| `02-TEXT-MODELS.md` | All text models, M2.7 capabilities, tool use, vision, thinking |
| `03-TTS-VOICE.md` | TTS models, voice clone, voice design, WebSocket streaming |
| `04-MCP-TOOLS.md` | web_search + understand_image — all IDE configs |
| `05-CODING-TOOLS.md` | Hermes Agent, OpenCode, OpenClaw, Kilo Code, Cline, Mini-Agent, Windsurf |
| `06-DEPLOY-LOCAL-HOMELAB.md` | Local / homelab LiteLLM proxy setup |
| `07-DEPLOY-VPS-CLOUD.md` | Hostinger VPS exact commands — fixes + full config |
| `08-DEPLOY-HERMES-ECOSYSTEM.md` | Full Hermes E2E integration map + fix script |

---

## Quick Status

| Item | Status |
|---|---|
| Hermes bots 1–5 (M2.5-highspeed) | ✅ Working |
| LiteLLM MiniMax chat | ⚠️ Fix key typo: `i8wp → i9wp` |
| Windsurf MCP (web_search + vision) | ❌ Add `04-MCP-TOOLS.md` config |
| Open WebUI vision (image upload) | ❌ Add `minimax-vision` to LiteLLM |
| Tool use / function calling | ⚠️ Set `drop_params: false` in LiteLLM |
| TTS / Voice per agent | 🔵 Phase 4 |
| Video / Image / Music | 🔵 Future (PayGo) |

---

## API Reference

| Item | Value |
|---|---|
| Token Plan key prefix | `sk-cp-...` |
| OpenAI base URL | `https://api.minimax.io/v1` |
| Anthropic base URL | `https://api.minimax.io/anthropic` |
| Primary model (Token Plan) | `MiniMax-M2.7-highspeed` |
| TPS | ~100 sustained |
| Context | 204,800 tokens |
| MCP package | `uvx minimax-coding-plan-mcp` |
