# MiniMax Text Models — Complete Technical Reference

> **Source:** https://platform.minimax.io/docs/guides/text-generation  
> **Tool Use:** https://platform.minimax.io/docs/guides/text-m2-function-call  
> **All models accessible via Token Plan key at:** `https://api.minimax.io`

---

## Model Lineup

```svg
<svg viewBox="0 0 900 460" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="900" height="460" fill="#0d1117" rx="12"/>
  <text x="450" y="30" text-anchor="middle" fill="#e6edf3" font-size="15" font-weight="bold">MiniMax Text Models — Full Specification</text>

  <!-- Headers -->
  <rect x="20" y="45" width="860" height="28" fill="#161b22" rx="4"/>
  <text x="110" y="63" text-anchor="middle" fill="#8b949e" font-size="10" font-weight="bold">MODEL</text>
  <text x="300" y="63" text-anchor="middle" fill="#8b949e" font-size="10" font-weight="bold">CONTEXT</text>
  <text x="420" y="63" text-anchor="middle" fill="#8b949e" font-size="10" font-weight="bold">OUTPUT TPS</text>
  <text x="560" y="63" text-anchor="middle" fill="#8b949e" font-size="10" font-weight="bold">VISION</text>
  <text x="660" y="63" text-anchor="middle" fill="#8b949e" font-size="10" font-weight="bold">TOOL USE</text>
  <text x="790" y="63" text-anchor="middle" fill="#8b949e" font-size="10" font-weight="bold">PLAN</text>

  <!-- M2.7-highspeed — PRIMARY -->
  <rect x="20" y="76" width="860" height="48" fill="#1c2128" rx="4" stroke="#ffa657" stroke-width="1"/>
  <text x="110" y="96" text-anchor="middle" fill="#ffa657" font-size="11" font-weight="bold">MiniMax-M2.7-highspeed</text>
  <text x="110" y="112" text-anchor="middle" fill="#ffa657" font-size="9">★ Token Plan Primary</text>
  <text x="300" y="105" text-anchor="middle" fill="#e6edf3" font-size="11">204,800 tokens</text>
  <text x="420" y="100" text-anchor="middle" fill="#3fb950" font-size="12" font-weight="bold">~100 TPS</text>
  <text x="420" y="116" text-anchor="middle" fill="#8b949e" font-size="9">sustained</text>
  <text x="560" y="105" text-anchor="middle" fill="#3fb950" font-size="12">✓ Yes</text>
  <text x="660" y="105" text-anchor="middle" fill="#3fb950" font-size="12">✓ Yes</text>
  <text x="790" y="105" text-anchor="middle" fill="#ffa657" font-size="10">Token Plan + PayGo</text>

  <!-- M2.7 -->
  <rect x="20" y="127" width="860" height="40" fill="#161b22" rx="4"/>
  <text x="110" y="147" text-anchor="middle" fill="#e6edf3" font-size="11">MiniMax-M2.7</text>
  <text x="300" y="147" text-anchor="middle" fill="#e6edf3" font-size="11">204,800 tokens</text>
  <text x="420" y="147" text-anchor="middle" fill="#8b949e" font-size="11">~60 TPS</text>
  <text x="560" y="147" text-anchor="middle" fill="#3fb950" font-size="12">✓ Yes</text>
  <text x="660" y="147" text-anchor="middle" fill="#3fb950" font-size="12">✓ Yes</text>
  <text x="790" y="147" text-anchor="middle" fill="#8b949e" font-size="10">Token Plan + PayGo</text>

  <!-- M2.5-highspeed -->
  <rect x="20" y="170" width="860" height="40" fill="#161b22" rx="4"/>
  <text x="110" y="190" text-anchor="middle" fill="#e6edf3" font-size="11">MiniMax-M2.5-highspeed</text>
  <text x="300" y="190" text-anchor="middle" fill="#e6edf3" font-size="11">204,800 tokens</text>
  <text x="420" y="190" text-anchor="middle" fill="#ffa657" font-size="11">~100 TPS</text>
  <text x="560" y="190" text-anchor="middle" fill="#8b949e" font-size="11">—</text>
  <text x="660" y="190" text-anchor="middle" fill="#3fb950" font-size="12">✓ Yes</text>
  <text x="790" y="190" text-anchor="middle" fill="#8b949e" font-size="10">PayGo</text>

  <!-- M2.5 -->
  <rect x="20" y="213" width="860" height="40" fill="#161b22" rx="4"/>
  <text x="110" y="233" text-anchor="middle" fill="#e6edf3" font-size="11">MiniMax-M2.5</text>
  <text x="300" y="233" text-anchor="middle" fill="#e6edf3" font-size="11">204,800 tokens</text>
  <text x="420" y="233" text-anchor="middle" fill="#8b949e" font-size="11">~60 TPS</text>
  <text x="560" y="233" text-anchor="middle" fill="#8b949e" font-size="11">—</text>
  <text x="660" y="233" text-anchor="middle" fill="#3fb950" font-size="12">✓ Yes</text>
  <text x="790" y="233" text-anchor="middle" fill="#8b949e" font-size="10">PayGo</text>

  <!-- M2.1-highspeed -->
  <rect x="20" y="256" width="860" height="40" fill="#161b22" rx="4"/>
  <text x="110" y="276" text-anchor="middle" fill="#6e7681" font-size="11">MiniMax-M2.1-highspeed</text>
  <text x="300" y="276" text-anchor="middle" fill="#6e7681" font-size="11">204,800 tokens</text>
  <text x="420" y="276" text-anchor="middle" fill="#6e7681" font-size="11">~100 TPS</text>
  <text x="560" y="276" text-anchor="middle" fill="#6e7681" font-size="11">—</text>
  <text x="660" y="276" text-anchor="middle" fill="#3fb950" font-size="12">✓ Yes</text>
  <text x="790" y="276" text-anchor="middle" fill="#6e7681" font-size="10">PayGo</text>

  <!-- M2.1 -->
  <rect x="20" y="299" width="860" height="40" fill="#161b22" rx="4"/>
  <text x="110" y="319" text-anchor="middle" fill="#6e7681" font-size="11">MiniMax-M2.1</text>
  <text x="300" y="319" text-anchor="middle" fill="#6e7681" font-size="11">204,800 tokens</text>
  <text x="420" y="319" text-anchor="middle" fill="#6e7681" font-size="11">~60 TPS</text>
  <text x="560" y="319" text-anchor="middle" fill="#6e7681" font-size="11">—</text>
  <text x="660" y="319" text-anchor="middle" fill="#3fb950" font-size="12">✓ Yes</text>
  <text x="790" y="319" text-anchor="middle" fill="#6e7681" font-size="10">PayGo</text>

  <!-- M2 -->
  <rect x="20" y="342" width="860" height="40" fill="#161b22" rx="4"/>
  <text x="110" y="362" text-anchor="middle" fill="#6e7681" font-size="11">MiniMax-M2</text>
  <text x="300" y="362" text-anchor="middle" fill="#6e7681" font-size="11">204,800 tokens</text>
  <text x="420" y="362" text-anchor="middle" fill="#6e7681" font-size="11">—</text>
  <text x="560" y="362" text-anchor="middle" fill="#6e7681" font-size="11">—</text>
  <text x="660" y="362" text-anchor="middle" fill="#3fb950" font-size="12">✓ Yes</text>
  <text x="790" y="362" text-anchor="middle" fill="#6e7681" font-size="10">PayGo</text>

  <text x="450" y="425" text-anchor="middle" fill="#6e7681" font-size="10">Token Plan = subscription key · PayGo = pay-as-you-go key · Both use api.minimax.io</text>
  <text x="450" y="443" text-anchor="middle" fill="#ffa657" font-size="10">★ Max Plan ($80/mo) uses MiniMax-M2.7-highspeed as the Token Plan model</text>
</svg>
```

---

## M2.7 Key Capabilities

```svg
<svg viewBox="0 0 900 280" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="900" height="280" fill="#0d1117" rx="12"/>
  <text x="450" y="28" text-anchor="middle" fill="#e6edf3" font-size="14" font-weight="bold">MiniMax-M2.7 — Capability Map</text>

  <rect x="20" y="44" width="130" height="210" fill="#161b22" rx="8" stroke="#3fb950" stroke-width="1.5"/>
  <text x="85" y="65" text-anchor="middle" fill="#3fb950" font-size="11" font-weight="bold">Coding</text>
  <text x="30" y="85" fill="#e6edf3" font-size="9">Real engineering tasks</text>
  <text x="30" y="101" fill="#e6edf3" font-size="9">Multi-file edits</text>
  <text x="30" y="117" fill="#e6edf3" font-size="9">Code understanding</text>
  <text x="30" y="133" fill="#e6edf3" font-size="9">Debugging</text>
  <text x="30" y="149" fill="#e6edf3" font-size="9">Multi-language</text>
  <text x="30" y="165" fill="#e6edf3" font-size="9">Agentic code loops</text>

  <rect x="163" y="44" width="130" height="210" fill="#161b22" rx="8" stroke="#58a6ff" stroke-width="1.5"/>
  <text x="228" y="65" text-anchor="middle" fill="#58a6ff" font-size="11" font-weight="bold">Vision</text>
  <text x="173" y="85" fill="#e6edf3" font-size="9">Image URL or base64</text>
  <text x="173" y="101" fill="#e6edf3" font-size="9">Screenshot analysis</text>
  <text x="173" y="117" fill="#e6edf3" font-size="9">Diagram reading</text>
  <text x="173" y="133" fill="#e6edf3" font-size="9">UI/UX review</text>
  <text x="173" y="149" fill="#e6edf3" font-size="9">Document images</text>
  <text x="173" y="165" fill="#e6edf3" font-size="9">OpenAI vision format</text>

  <rect x="306" y="44" width="130" height="210" fill="#161b22" rx="8" stroke="#ffa657" stroke-width="1.5"/>
  <text x="371" y="65" text-anchor="middle" fill="#ffa657" font-size="11" font-weight="bold">Tool Use</text>
  <text x="316" y="85" fill="#e6edf3" font-size="9">tools[] array</text>
  <text x="316" y="101" fill="#e6edf3" font-size="9">Parallel tool calls</text>
  <text x="316" y="117" fill="#e6edf3" font-size="9">tool_choice: auto</text>
  <text x="316" y="133" fill="#e6edf3" font-size="9">Function arguments JSON</text>
  <text x="316" y="149" fill="#e6edf3" font-size="9">Multi-turn tool loops</text>
  <text x="316" y="165" fill="#e6edf3" font-size="9">OpenAI + Anthropic fmt</text>

  <rect x="449" y="44" width="130" height="210" fill="#161b22" rx="8" stroke="#a371f7" stroke-width="1.5"/>
  <text x="514" y="65" text-anchor="middle" fill="#a371f7" font-size="11" font-weight="bold">Reasoning</text>
  <text x="459" y="85" fill="#e6edf3" font-size="9">Interleaved thinking</text>
  <text x="459" y="101" fill="#e6edf3" font-size="9">reasoning_split: true</text>
  <text x="459" y="117" fill="#e6edf3" font-size="9">reasoning_details[]</text>
  <text x="459" y="133" fill="#e6edf3" font-size="9">Separates CoT output</text>
  <text x="459" y="149" fill="#e6edf3" font-size="9">Long task handling</text>
  <text x="459" y="165" fill="#e6edf3" font-size="9">Complex multi-step</text>

  <rect x="592" y="44" width="130" height="210" fill="#161b22" rx="8" stroke="#f0883e" stroke-width="1.5"/>
  <text x="657" y="65" text-anchor="middle" fill="#f0883e" font-size="11" font-weight="bold">Context</text>
  <text x="602" y="85" fill="#e6edf3" font-size="9">204,800 max tokens</text>
  <text x="602" y="101" fill="#e6edf3" font-size="9">Input + output combined</text>
  <text x="602" y="117" fill="#e6edf3" font-size="9">Multi-turn conversation</text>
  <text x="602" y="133" fill="#e6edf3" font-size="9">System prompt support</text>
  <text x="602" y="149" fill="#e6edf3" font-size="9">Streaming SSE</text>
  <text x="602" y="165" fill="#e6edf3" font-size="9">stop sequences</text>

  <rect x="735" y="44" width="145" height="210" fill="#161b22" rx="8" stroke="#30363d" stroke-width="1.5"/>
  <text x="807" y="65" text-anchor="middle" fill="#8b949e" font-size="11" font-weight="bold">Parameters</text>
  <text x="745" y="85" fill="#e6edf3" font-size="9">temperature</text>
  <text x="745" y="101" fill="#e6edf3" font-size="9">top_p</text>
  <text x="745" y="117" fill="#e6edf3" font-size="9">max_tokens</text>
  <text x="745" y="133" fill="#e6edf3" font-size="9">stream: true/false</text>
  <text x="745" y="149" fill="#e6edf3" font-size="9">stop: []</text>
  <text x="745" y="165" fill="#e6edf3" font-size="9">reasoning_split: true</text>
  <text x="745" y="181" fill="#8b949e" font-size="9">drop_params must be</text>
  <text x="745" y="197" fill="#ffa657" font-size="9">false for tool use</text>
</svg>
```

---

## Tool Use — Request/Response Schema

```python
# OpenAI SDK — Tool Use with MiniMax M2.7
from openai import OpenAI

client = OpenAI(
    base_url="https://api.minimax.io/v1",
    api_key="YOUR_TOKEN_PLAN_KEY"
)

tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Get current weather",
        "parameters": {
            "type": "object",
            "properties": {
                "location": {"type": "string"}
            },
            "required": ["location"]
        }
    }
}]

response = client.chat.completions.create(
    model="MiniMax-M2.7-highspeed",
    messages=[{"role": "user", "content": "What's the weather in London?"}],
    tools=tools,
    tool_choice="auto"
)
# response.choices[0].message.tool_calls[0].function.name
# response.choices[0].message.tool_calls[0].function.arguments
```

---

## Interleaved Thinking — LiteLLM Config

```yaml
# In /opt/litellm/config.yaml
# IMPORTANT: drop_params must be false to pass reasoning_split and tools
litellm_settings:
  drop_params: false    # changed from true — enables tool use + thinking
  request_timeout: 60
```

```python
# Anthropic SDK — pointed at MiniMax (NO real Anthropic key needed)
# ANTHROPIC_BASE_URL and MINIMAX_API_KEY must be set in env
import anthropic, os

client = anthropic.Anthropic(
    base_url=os.environ.get("ANTHROPIC_BASE_URL", "https://api.minimax.io/anthropic"),
    api_key=os.environ["MINIMAX_API_KEY"],   # sk-cp-... Token Plan key
)

response = client.messages.create(
    model="MiniMax-M2.7-highspeed",   # MiniMax model — NOT claude-*
    max_tokens=2000,
    messages=[{"role": "user", "content": "Solve this step by step: ..."}],
    extra_body={"reasoning_split": True}
)
# response.content[0].type == "thinking"  -> chain of thought
# response.content[1].type == "text"      -> final answer
```

---

## Vision — Image Input Format

```python
# OpenAI SDK — Image input (M2.7 and M2.7-highspeed only)
response = client.chat.completions.create(
    model="MiniMax-M2.7-highspeed",
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "What is in this image?"},
            {
                "type": "image_url",
                "image_url": {"url": "https://example.com/image.png"}
                # OR base64: {"url": "data:image/png;base64,<base64_string>"}
            }
        ]
    }]
)
```

---

## LiteLLM Config — Full MiniMax Text Model Block

```yaml
# /opt/litellm/config.yaml — MiniMax text models
model_list:

  - model_name: minimax-m2.7-highspeed
    litellm_params:
      model: openai/MiniMax-M2.7-highspeed
      api_base: https://api.minimax.io/v1
      api_key: os.environ/MINIMAX_API_KEY
      timeout: 60

  - model_name: minimax-m2.7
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

litellm_settings:
  drop_params: false    # Must be false for tool use + reasoning_split
  request_timeout: 60
```
