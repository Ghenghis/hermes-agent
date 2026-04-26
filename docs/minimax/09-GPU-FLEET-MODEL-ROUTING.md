# GPU Fleet & Model Routing Architecture

> Complete blueprint: SiliconFlow $25 budget → MiniMax Token Plan → Local GPU fleet  
> ZeroClaw agents = SiliconFlow primary. All fallbacks automatic via LiteLLM budget router.

---

## GPU Fleet Overview

```svg
<svg viewBox="0 0 980 620" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="980" height="620" fill="#0d1117" rx="12"/>
  <text x="490" y="28" text-anchor="middle" fill="#e6edf3" font-size="15" font-weight="bold">Hermes GPU Fleet — Full Hardware Map</text>

  <!-- ══ VPS (Cloud) ══ -->
  <rect x="10" y="42" width="220" height="190" fill="#1c2128" rx="8" stroke="#58a6ff" stroke-width="2"/>
  <text x="120" y="62" text-anchor="middle" fill="#58a6ff" font-size="11" font-weight="bold">☁ VPS — Hostinger</text>
  <text x="120" y="78" text-anchor="middle" fill="#6e7681" font-size="9">YOUR_VPS_IP</text>
  <rect x="20" y="86" width="200" height="22" fill="#161b22" rx="4"/>
  <text x="120" y="101" text-anchor="middle" fill="#8b949e" font-size="9">CPU-only · No local GPU</text>
  <text x="20" y="124" fill="#3fb950" font-size="9">✓ Open WebUI :7860</text>
  <text x="20" y="139" fill="#3fb950" font-size="9">✓ LiteLLM Proxy :4000</text>
  <text x="20" y="154" fill="#3fb950" font-size="9">✓ Hermes bots 1-5</text>
  <text x="20" y="169" fill="#3fb950" font-size="9">✓ Shiba Memory :18789</text>
  <text x="20" y="184" fill="#3fb950" font-size="9">✓ Agent-Brain API :8080</text>
  <text x="20" y="199" fill="#6e7681" font-size="9">RAM: VPS spec · No VRAM</text>
  <text x="20" y="216" fill="#58a6ff" font-size="9">→ Routes to SiliconFlow/MiniMax/Local</text>

  <!-- ══ Home Lab Server 1 — AMD ══ -->
  <rect x="245" y="42" width="220" height="190" fill="#1c2128" rx="8" stroke="#ffa657" stroke-width="2"/>
  <text x="355" y="62" text-anchor="middle" fill="#ffa657" font-size="11" font-weight="bold">🖥 Home Lab — AMD</text>
  <text x="355" y="78" text-anchor="middle" fill="#6e7681" font-size="9">100.117.190.97 (Tailscale)</text>
  <rect x="255" y="86" width="200" height="22" fill="#161b22" rx="4"/>
  <text x="355" y="101" text-anchor="middle" fill="#ffa657" font-size="9">32GB RAM · Ryzen 7800X3D</text>
  <!-- GPU 1 -->
  <rect x="255" y="114" width="200" height="36" fill="#21262d" rx="4" stroke="#ffa657" stroke-width="1"/>
  <text x="355" y="128" text-anchor="middle" fill="#ffa657" font-size="10" font-weight="bold">AMD RX 7800XT</text>
  <text x="355" y="143" text-anchor="middle" fill="#e6edf3" font-size="9">16GB VRAM — PRIMARY</text>
  <!-- Optional GPU 2 -->
  <rect x="255" y="156" width="200" height="36" fill="#161b22" rx="4" stroke="#30363d" stroke-width="1" stroke-dasharray="3,2"/>
  <text x="355" y="170" text-anchor="middle" fill="#6e7681" font-size="10">Tesla P40 (optional add)</text>
  <text x="355" y="185" text-anchor="middle" fill="#6e7681" font-size="9">24GB VRAM — via PCIe</text>
  <text x="255" y="212" fill="#3fb950" font-size="9">→ LM Studio :1234 via LM Link</text>
  <text x="255" y="224" fill="#8b949e" font-size="9">Models: Qwen2.5-32B · Mistral-24B</text>

  <!-- ══ Main Workstation ══ -->
  <rect x="480" y="42" width="240" height="250" fill="#1c2128" rx="8" stroke="#a371f7" stroke-width="2"/>
  <text x="600" y="62" text-anchor="middle" fill="#a371f7" font-size="11" font-weight="bold">🖥 Main Workstation</text>
  <text x="600" y="78" text-anchor="middle" fill="#6e7681" font-size="9">Windows · 128GB RAM</text>
  <rect x="490" y="86" width="220" height="22" fill="#161b22" rx="4"/>
  <text x="600" y="101" text-anchor="middle" fill="#a371f7" font-size="9">Intel/AMD · 128GB DDR5</text>
  <!-- GPU 1 - RTX 3090 Ti -->
  <rect x="490" y="114" width="220" height="40" fill="#21262d" rx="4" stroke="#a371f7" stroke-width="1.5"/>
  <text x="600" y="130" text-anchor="middle" fill="#a371f7" font-size="10" font-weight="bold">RTX 3090 Ti</text>
  <text x="600" y="146" text-anchor="middle" fill="#e6edf3" font-size="9">24GB GDDR6X — PRIMARY</text>
  <!-- GPU 2 optional -->
  <rect x="490" y="160" width="220" height="40" fill="#161b22" rx="4" stroke="#30363d" stroke-width="1" stroke-dasharray="3,2"/>
  <text x="600" y="176" text-anchor="middle" fill="#6e7681" font-size="10">RTX 3060 Ti Phoenix V2</text>
  <text x="600" y="192" text-anchor="middle" fill="#6e7681" font-size="9">12GB GDDR6 — optional add</text>
  <!-- GPU 3 optional -->
  <rect x="490" y="206" width="220" height="40" fill="#161b22" rx="4" stroke="#30363d" stroke-width="1" stroke-dasharray="3,2"/>
  <text x="600" y="222" text-anchor="middle" fill="#6e7681" font-size="10">Tesla P40</text>
  <text x="600" y="238" text-anchor="middle" fill="#6e7681" font-size="9">24GB VRAM — optional add</text>
  <text x="490" y="270" fill="#3fb950" font-size="9">→ Ollama :11434 / LM Studio :1234</text>
  <text x="490" y="283" fill="#8b949e" font-size="9">Models: DeepSeek-R1-70B · Llama-3.3-70B</text>

  <!-- ══ Tesla P40 Server ══ -->
  <rect x="735" y="42" width="235" height="190" fill="#1c2128" rx="8" stroke="#3fb950" stroke-width="2"/>
  <text x="852" y="62" text-anchor="middle" fill="#3fb950" font-size="11" font-weight="bold">🖥 Tesla P40 Cluster</text>
  <text x="852" y="78" text-anchor="middle" fill="#6e7681" font-size="9">Dedicated inference server</text>
  <rect x="745" y="86" width="215" height="22" fill="#161b22" rx="4"/>
  <text x="852" y="101" text-anchor="middle" fill="#3fb950" font-size="9">2x Tesla P40 · 48GB total VRAM</text>
  <rect x="745" y="114" width="215" height="36" fill="#21262d" rx="4" stroke="#3fb950" stroke-width="1.5"/>
  <text x="852" y="128" text-anchor="middle" fill="#3fb950" font-size="10" font-weight="bold">Tesla P40 #1</text>
  <text x="852" y="143" text-anchor="middle" fill="#e6edf3" font-size="9">24GB VRAM — fp16 inference</text>
  <rect x="745" y="156" width="215" height="36" fill="#21262d" rx="4" stroke="#3fb950" stroke-width="1.5"/>
  <text x="852" y="170" text-anchor="middle" fill="#3fb950" font-size="10" font-weight="bold">Tesla P40 #2</text>
  <text x="852" y="185" text-anchor="middle" fill="#e6edf3" font-size="9">24GB VRAM — model sharding</text>
  <text x="745" y="212" fill="#3fb950" font-size="9">→ 70B+ models at fp16 quality</text>
  <text x="745" y="224" fill="#8b949e" font-size="9">Ollama tensor_parallel · vLLM</text>

  <!-- ══ VRAM Summary Bar ══ -->
  <rect x="10" y="248" width="450" height="55" fill="#161b22" rx="6" stroke="#30363d" stroke-width="1"/>
  <text x="235" y="266" text-anchor="middle" fill="#8b949e" font-size="10" font-weight="bold">VRAM CAPACITY SUMMARY</text>
  <text x="20" y="283" fill="#ffa657" font-size="9">AMD Home Lab:    7800XT 16GB  +  P40 24GB (opt)  =  16–40GB</text>
  <text x="20" y="297" fill="#a371f7" font-size="9">Workstation:     3090Ti 24GB  +  3060Ti 12GB (opt)  +  P40 24GB (opt)  =  24–60GB</text>

  <!-- ══ MODEL FIT TABLE ══ -->
  <rect x="10" y="315" width="960" height="290" fill="#161b22" rx="8" stroke="#30363d" stroke-width="1"/>
  <text x="490" y="335" text-anchor="middle" fill="#e6edf3" font-size="12" font-weight="bold">Model Fit by VRAM Config</text>

  <!-- Headers -->
  <rect x="20" y="342" width="940" height="22" fill="#21262d" rx="3"/>
  <text x="130" y="357" text-anchor="middle" fill="#8b949e" font-size="9" font-weight="bold">Model</text>
  <text x="290" y="357" text-anchor="middle" fill="#8b949e" font-size="9" font-weight="bold">Size</text>
  <text x="390" y="357" text-anchor="middle" fill="#8b949e" font-size="9" font-weight="bold">VRAM Need</text>
  <text x="510" y="357" text-anchor="middle" fill="#8b949e" font-size="9" font-weight="bold">7800XT 16GB</text>
  <text x="625" y="357" text-anchor="middle" fill="#8b949e" font-size="9" font-weight="bold">3090Ti 24GB</text>
  <text x="745" y="357" text-anchor="middle" fill="#8b949e" font-size="9" font-weight="bold">P40×2 48GB</text>
  <text x="870" y="357" text-anchor="middle" fill="#8b949e" font-size="9" font-weight="bold">3090Ti+P40 48GB</text>

  <!-- Rows -->
  <text x="30" y="379" fill="#e6edf3" font-size="9">Qwen2.5-7B-Instruct</text>
  <text x="290" y="379" text-anchor="middle" fill="#8b949e" font-size="9">7B</text>
  <text x="390" y="379" text-anchor="middle" fill="#8b949e" font-size="9">~5GB q4</text>
  <text x="510" y="379" text-anchor="middle" fill="#3fb950" font-size="9">✓ fast</text>
  <text x="625" y="379" text-anchor="middle" fill="#3fb950" font-size="9">✓ fast</text>
  <text x="745" y="379" text-anchor="middle" fill="#3fb950" font-size="9">✓</text>
  <text x="870" y="379" text-anchor="middle" fill="#3fb950" font-size="9">✓</text>

  <text x="30" y="397" fill="#e6edf3" font-size="9">Mistral-Small-24B</text>
  <text x="290" y="397" text-anchor="middle" fill="#8b949e" font-size="9">24B</text>
  <text x="390" y="397" text-anchor="middle" fill="#8b949e" font-size="9">~14GB q4</text>
  <text x="510" y="397" text-anchor="middle" fill="#3fb950" font-size="9">✓ q4</text>
  <text x="625" y="397" text-anchor="middle" fill="#3fb950" font-size="9">✓ q4/q8</text>
  <text x="745" y="397" text-anchor="middle" fill="#3fb950" font-size="9">✓ fp16</text>
  <text x="870" y="397" text-anchor="middle" fill="#3fb950" font-size="9">✓ fp16</text>

  <text x="30" y="415" fill="#e6edf3" font-size="9">Qwen2.5-32B-Instruct</text>
  <text x="290" y="415" text-anchor="middle" fill="#8b949e" font-size="9">32B</text>
  <text x="390" y="415" text-anchor="middle" fill="#8b949e" font-size="9">~19GB q4</text>
  <text x="510" y="415" text-anchor="middle" fill="#ffa657" font-size="9">⚠ tight</text>
  <text x="625" y="415" text-anchor="middle" fill="#3fb950" font-size="9">✓ q4</text>
  <text x="745" y="415" text-anchor="middle" fill="#3fb950" font-size="9">✓ fp16</text>
  <text x="870" y="415" text-anchor="middle" fill="#3fb950" font-size="9">✓ fp16</text>

  <text x="30" y="433" fill="#e6edf3" font-size="9">DeepSeek-R1-Distill-70B</text>
  <text x="290" y="433" text-anchor="middle" fill="#8b949e" font-size="9">70B</text>
  <text x="390" y="433" text-anchor="middle" fill="#8b949e" font-size="9">~42GB q4</text>
  <text x="510" y="433" text-anchor="middle" fill="#f85149" font-size="9">✗</text>
  <text x="625" y="433" text-anchor="middle" fill="#f85149" font-size="9">✗ alone</text>
  <text x="745" y="433" text-anchor="middle" fill="#3fb950" font-size="9">✓ split</text>
  <text x="870" y="433" text-anchor="middle" fill="#3fb950" font-size="9">✓ split</text>

  <text x="30" y="451" fill="#e6edf3" font-size="9">Llama-3.3-70B-Instruct</text>
  <text x="290" y="451" text-anchor="middle" fill="#8b949e" font-size="9">70B</text>
  <text x="390" y="451" text-anchor="middle" fill="#8b949e" font-size="9">~42GB q4</text>
  <text x="510" y="451" text-anchor="middle" fill="#f85149" font-size="9">✗</text>
  <text x="625" y="451" text-anchor="middle" fill="#f85149" font-size="9">✗ alone</text>
  <text x="745" y="451" text-anchor="middle" fill="#3fb950" font-size="9">✓</text>
  <text x="870" y="451" text-anchor="middle" fill="#3fb950" font-size="9">✓</text>

  <text x="30" y="469" fill="#e6edf3" font-size="9">Qwen2.5-72B-Instruct</text>
  <text x="290" y="469" text-anchor="middle" fill="#8b949e" font-size="9">72B</text>
  <text x="390" y="469" text-anchor="middle" fill="#8b949e" font-size="9">~44GB q4</text>
  <text x="510" y="469" text-anchor="middle" fill="#f85149" font-size="9">✗</text>
  <text x="625" y="469" text-anchor="middle" fill="#f85149" font-size="9">✗</text>
  <text x="745" y="469" text-anchor="middle" fill="#3fb950" font-size="9">✓</text>
  <text x="870" y="469" text-anchor="middle" fill="#3fb950" font-size="9">✓</text>

  <text x="30" y="487" fill="#ffa657" font-size="9">MiniMax-M2.7-highspeed</text>
  <text x="290" y="487" text-anchor="middle" fill="#ffa657" font-size="9">Cloud</text>
  <text x="390" y="487" text-anchor="middle" fill="#ffa657" font-size="9">API only</text>
  <text x="510" y="487" text-anchor="middle" fill="#ffa657" font-size="9">→ api.minimax.io</text>
  <text x="625" y="487" text-anchor="middle" fill="#ffa657" font-size="9">→ api.minimax.io</text>
  <text x="745" y="487" text-anchor="middle" fill="#ffa657" font-size="9">→ api.minimax.io</text>
  <text x="870" y="487" text-anchor="middle" fill="#ffa657" font-size="9">→ api.minimax.io</text>

  <!-- footnote -->
  <text x="490" y="515" text-anchor="middle" fill="#6e7681" font-size="8">q4 = 4-bit quantized · fp16 = half precision · split = tensor parallel across GPUs via Ollama/vLLM</text>
  <text x="490" y="530" text-anchor="middle" fill="#6e7681" font-size="8">LM Link tunnels local GPU inference to VPS without exposing port · Tailscale VPN for direct LAN routing</text>

  <!-- LM Link note -->
  <rect x="20" y="540" width="450" height="55" fill="#1c2128" rx="6" stroke="#58a6ff" stroke-width="1"/>
  <text x="245" y="557" text-anchor="middle" fill="#58a6ff" font-size="10" font-weight="bold">LM Link — Local GPU to VPS Bridge</text>
  <text x="30" y="573" fill="#8b949e" font-size="9">LM Studio → LM Link → Tailscale tunnel → VPS LiteLLM → hermes bots</text>
  <text x="30" y="587" fill="#8b949e" font-size="9">No port-forward needed · Secure · Auto-reconnect · URL: http://100.117.190.97:1234/v1</text>

  <!-- Ollama note -->
  <rect x="490" y="540" width="460" height="55" fill="#1c2128" rx="6" stroke="#3fb950" stroke-width="1"/>
  <text x="720" y="557" text-anchor="middle" fill="#3fb950" font-size="10" font-weight="bold">Ollama — Multi-GPU Config</text>
  <text x="500" y="573" fill="#8b949e" font-size="9">OLLAMA_NUM_GPU_LAYERS=-1  CUDA_VISIBLE_DEVICES=0,1  ollama serve</text>
  <text x="500" y="587" fill="#8b949e" font-size="9">Tensor parallel: P40×2 → 48GB unified · expose :11434 via Tailscale</text>
</svg>
```

---

## Model Routing Priority — Budget-Aware

```svg
<svg viewBox="0 0 980 380" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="980" height="380" fill="#0d1117" rx="12"/>
  <text x="490" y="28" text-anchor="middle" fill="#e6edf3" font-size="14" font-weight="bold">Budget-Aware Model Routing — ZeroClaw + Hermes Agents</text>

  <!-- Tier 1: SiliconFlow -->
  <rect x="10" y="45" width="230" height="200" fill="#1c2128" rx="8" stroke="#3fb950" stroke-width="2.5"/>
  <rect x="70" y="35" width="110" height="20" fill="#3fb950" rx="4"/>
  <text x="125" y="49" text-anchor="middle" fill="#0d1117" font-size="10" font-weight="bold">TIER 1 — PRIMARY</text>
  <text x="125" y="72" text-anchor="middle" fill="#3fb950" font-size="12" font-weight="bold">SiliconFlow</text>
  <text x="125" y="89" text-anchor="middle" fill="#e6edf3" font-size="10">$25 monthly budget</text>
  <text x="125" y="106" text-anchor="middle" fill="#6e7681" font-size="9">ZeroClaw agents primary</text>
  <line x1="20" y1="115" x2="230" y2="115" stroke="#30363d" stroke-width="0.8"/>
  <text x="20" y="131" fill="#e6edf3" font-size="9">• DeepSeek-V3 (hermes2)</text>
  <text x="20" y="147" fill="#e6edf3" font-size="9">• Qwen2.5-72B (hermes3)</text>
  <text x="20" y="163" fill="#e6edf3" font-size="9">• Qwen2.5-Coder-32B (hermes4)</text>
  <text x="20" y="179" fill="#e6edf3" font-size="9">• DeepSeek-R1 (hermes5)</text>
  <text x="20" y="195" fill="#e6edf3" font-size="9">• ZeroClaw all agents</text>
  <rect x="20" y="208" width="210" height="28" fill="#0d1117" rx="4"/>
  <text x="125" y="220" text-anchor="middle" fill="#ffa657" font-size="8">Budget tracker: /opt/litellm/budget.json</text>
  <text x="125" y="232" text-anchor="middle" fill="#6e7681" font-size="8">Auto-failover at $22 (90% of $25)</text>

  <!-- Arrow 1→2 -->
  <text x="250" y="145" fill="#f85149" font-size="9" font-weight="bold">BUDGET</text>
  <text x="250" y="158" fill="#f85149" font-size="9" font-weight="bold">EXHAUST</text>
  <line x1="243" y1="140" x2="310" y2="140" stroke="#f85149" stroke-width="1.5" marker-end="url(#arr)"/>

  <!-- Tier 2: MiniMax -->
  <rect x="315" y="45" width="230" height="200" fill="#1c2128" rx="8" stroke="#ffa657" stroke-width="2.5"/>
  <rect x="375" y="35" width="110" height="20" fill="#ffa657" rx="4"/>
  <text x="430" y="49" text-anchor="middle" fill="#0d1117" font-size="10" font-weight="bold">TIER 2 — CLOUD AI</text>
  <text x="430" y="72" text-anchor="middle" fill="#ffa657" font-size="12" font-weight="bold">MiniMax Token Plan</text>
  <text x="430" y="89" text-anchor="middle" fill="#e6edf3" font-size="10">$80/mo · 15k req / 5hr</text>
  <text x="430" y="106" text-anchor="middle" fill="#6e7681" font-size="9">Hermes1 primary model</text>
  <line x1="325" y1="115" x2="535" y2="115" stroke="#30363d" stroke-width="0.8"/>
  <text x="325" y="131" fill="#e6edf3" font-size="9">• MiniMax-M2.7-highspeed</text>
  <text x="325" y="147" fill="#e6edf3" font-size="9">• ~100 TPS sustained</text>
  <text x="325" y="163" fill="#e6edf3" font-size="9">• 204,800 token context</text>
  <text x="325" y="179" fill="#e6edf3" font-size="9">• Vision + Tool use</text>
  <text x="325" y="195" fill="#e6edf3" font-size="9">• Anthropic SDK compat</text>
  <rect x="325" y="208" width="210" height="28" fill="#0d1117" rx="4"/>
  <text x="430" y="220" text-anchor="middle" fill="#ffa657" font-size="8">ANTHROPIC_BASE_URL=https://api.minimax.io/anthropic</text>
  <text x="430" y="232" text-anchor="middle" fill="#6e7681" font-size="8">No real Anthropic key. MiniMax key only.</text>

  <!-- Arrow 2→3 -->
  <text x="555" y="145" fill="#f85149" font-size="9" font-weight="bold">RATE</text>
  <text x="555" y="158" fill="#f85149" font-size="9" font-weight="bold">LIMIT</text>
  <line x1="548" y1="140" x2="615" y2="140" stroke="#f85149" stroke-width="1.5"/>

  <!-- Tier 3: Local GPU -->
  <rect x="620" y="45" width="350" height="200" fill="#1c2128" rx="8" stroke="#a371f7" stroke-width="2.5"/>
  <rect x="720" y="35" width="150" height="20" fill="#a371f7" rx="4"/>
  <text x="795" y="49" text-anchor="middle" fill="#0d1117" font-size="10" font-weight="bold">TIER 3 — LOCAL GPU</text>
  <text x="795" y="72" text-anchor="middle" fill="#a371f7" font-size="12" font-weight="bold">Ollama / LM Studio</text>
  <text x="795" y="89" text-anchor="middle" fill="#e6edf3" font-size="10">Free · Private · Low latency</text>
  <text x="795" y="106" text-anchor="middle" fill="#6e7681" font-size="9">via LM Link tunnel or Tailscale</text>
  <line x1="630" y1="115" x2="960" y2="115" stroke="#30363d" stroke-width="0.8"/>
  <!-- Two sub-columns -->
  <text x="680" y="131" fill="#ffa657" font-size="9" font-weight="bold">AMD 7800XT 16GB</text>
  <text x="630" y="147" fill="#e6edf3" font-size="9">• Mistral-24B q4</text>
  <text x="630" y="163" fill="#e6edf3" font-size="9">• Qwen2.5-14B fp16</text>
  <text x="630" y="179" fill="#e6edf3" font-size="9">• Phi-4 14B fp16</text>
  <text x="855" y="131" fill="#a371f7" font-size="9" font-weight="bold">3090Ti 24GB</text>
  <text x="820" y="147" fill="#e6edf3" font-size="9">• Qwen2.5-32B q4</text>
  <text x="820" y="163" fill="#e6edf3" font-size="9">• DeepSeek-R1-32B q4</text>
  <text x="820" y="179" fill="#e6edf3" font-size="9">• Llama3.3-70B w/P40</text>
  <rect x="630" y="208" width="330" height="28" fill="#0d1117" rx="4"/>
  <text x="795" y="220" text-anchor="middle" fill="#a371f7" font-size="8">LiteLLM local-fallback → http://100.117.190.97:1234/v1</text>
  <text x="795" y="232" text-anchor="middle" fill="#6e7681" font-size="8">Timeout 300s · No cost · Full privacy</text>

  <!-- Flow description -->
  <rect x="10" y="260" width="960" height="110" fill="#161b22" rx="8" stroke="#30363d" stroke-width="1"/>
  <text x="490" y="280" text-anchor="middle" fill="#e6edf3" font-size="11" font-weight="bold">AUTOMATIC ROUTING FLOW</text>

  <!-- Flow boxes -->
  <rect x="20" y="290" width="140" height="70" fill="#21262d" rx="6" stroke="#58a6ff" stroke-width="1"/>
  <text x="90" y="310" text-anchor="middle" fill="#58a6ff" font-size="9" font-weight="bold">Request Arrives</text>
  <text x="90" y="326" text-anchor="middle" fill="#8b949e" font-size="8">Agent / WebUI / Discord</text>
  <text x="90" y="342" text-anchor="middle" fill="#8b949e" font-size="8">→ LiteLLM :4000</text>

  <line x1="162" y1="325" x2="185" y2="325" stroke="#58a6ff" stroke-width="1.5"/>

  <rect x="187" y="290" width="160" height="70" fill="#21262d" rx="6" stroke="#3fb950" stroke-width="1"/>
  <text x="267" y="310" text-anchor="middle" fill="#3fb950" font-size="9" font-weight="bold">Budget Check</text>
  <text x="267" y="326" text-anchor="middle" fill="#8b949e" font-size="8">SF remaining &gt; $3?</text>
  <text x="267" y="342" text-anchor="middle" fill="#3fb950" font-size="8">YES → SiliconFlow</text>
  <text x="267" y="354" text-anchor="middle" fill="#f85149" font-size="8">NO → next tier</text>

  <line x1="349" y1="325" x2="372" y2="325" stroke="#ffa657" stroke-width="1.5"/>

  <rect x="374" y="290" width="160" height="70" fill="#21262d" rx="6" stroke="#ffa657" stroke-width="1"/>
  <text x="454" y="310" text-anchor="middle" fill="#ffa657" font-size="9" font-weight="bold">MiniMax Check</text>
  <text x="454" y="326" text-anchor="middle" fill="#8b949e" font-size="8">Rate limit OK?</text>
  <text x="454" y="342" text-anchor="middle" fill="#ffa657" font-size="8">YES → MiniMax M2.7</text>
  <text x="454" y="354" text-anchor="middle" fill="#f85149" font-size="8">NO → local GPU</text>

  <line x1="536" y1="325" x2="559" y2="325" stroke="#a371f7" stroke-width="1.5"/>

  <rect x="561" y="290" width="160" height="70" fill="#21262d" rx="6" stroke="#a371f7" stroke-width="1"/>
  <text x="641" y="310" text-anchor="middle" fill="#a371f7" font-size="9" font-weight="bold">Local GPU</text>
  <text x="641" y="326" text-anchor="middle" fill="#8b949e" font-size="8">LM Studio / Ollama</text>
  <text x="641" y="342" text-anchor="middle" fill="#8b949e" font-size="8">via Tailscale / LM Link</text>
  <text x="641" y="354" text-anchor="middle" fill="#a371f7" font-size="8">Always available</text>

  <line x1="723" y1="325" x2="746" y2="325" stroke="#3fb950" stroke-width="1.5"/>

  <rect x="748" y="290" width="210" height="70" fill="#21262d" rx="6" stroke="#3fb950" stroke-width="1"/>
  <text x="853" y="310" text-anchor="middle" fill="#3fb950" font-size="9" font-weight="bold">Response + Telemetry</text>
  <text x="853" y="326" text-anchor="middle" fill="#8b949e" font-size="8">Log: model used, cost, latency</text>
  <text x="853" y="342" text-anchor="middle" fill="#8b949e" font-size="8">Update budget tracker</text>
  <text x="853" y="354" text-anchor="middle" fill="#8b949e" font-size="8">Alert if SF &gt; 90% budget</text>
</svg>
```

---

## LiteLLM Budget-Aware Config

```yaml
# /opt/litellm/config.yaml — Budget-aware routing
# SiliconFlow $25 cap → MiniMax → Local GPU

model_list:

  # ── TIER 1: SiliconFlow (ZeroClaw primary, hermes2-5) ──────────────────────
  - model_name: sf-deepseek-v3
    litellm_params:
      model: openai/deepseek-ai/DeepSeek-V3
      api_base: https://api.siliconflow.com/v1
      api_key: os.environ/SILICONFLOW_API_KEY
      timeout: 60
      budget_limit: 25.0          # hard cap $25
      time_period: monthly

  - model_name: sf-qwen72b
    litellm_params:
      model: openai/Qwen/Qwen2.5-72B-Instruct
      api_base: https://api.siliconflow.com/v1
      api_key: os.environ/SILICONFLOW_API_KEY
      timeout: 60
      budget_limit: 25.0
      time_period: monthly

  - model_name: sf-qwen-coder
    litellm_params:
      model: openai/Qwen/Qwen2.5-Coder-32B-Instruct
      api_base: https://api.siliconflow.com/v1
      api_key: os.environ/SILICONFLOW_API_KEY
      timeout: 60
      budget_limit: 25.0
      time_period: monthly

  - model_name: sf-deepseek-r1
    litellm_params:
      model: openai/deepseek-ai/DeepSeek-R1
      api_base: https://api.siliconflow.com/v1
      api_key: os.environ/SILICONFLOW_API_KEY
      timeout: 90
      budget_limit: 25.0
      time_period: monthly

  # ── TIER 2: MiniMax (hermes1 primary, SF fallback) ────────────────────────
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
      timeout: 90

  - model_name: minimax-vision
    litellm_params:
      model: openai/MiniMax-M2.7-highspeed
      api_base: https://api.minimax.io/v1
      api_key: os.environ/MINIMAX_API_KEY
      timeout: 60

  - model_name: MiniMax-M2.7-highspeed
    litellm_params:
      model: openai/MiniMax-M2.7-highspeed
      api_base: https://api.minimax.io/v1
      api_key: os.environ/MINIMAX_API_KEY
      timeout: 60

  # ── TIER 3: Local GPU (via LM Link / Tailscale) ───────────────────────────
  - model_name: local-7800xt
    litellm_params:
      model: openai/local-model
      api_base: http://100.117.190.97:1234/v1   # AMD home lab LM Studio
      api_key: lm-studio
      timeout: 300

  - model_name: local-3090ti
    litellm_params:
      model: openai/local-model
      api_base: http://100.117.190.97:11434/v1   # Workstation Ollama (Tailscale)
      api_key: ollama
      timeout: 300

  - model_name: local-p40-cluster
    litellm_params:
      model: openai/local-model
      api_base: http://100.117.190.97:11435/v1   # Tesla P40×2 vLLM
      api_key: p40
      timeout: 300

  # ── SMART GROUPS (agent-aware routing) ────────────────────────────────────
  - model_name: zeroclaw-agent         # ZeroClaw: SF first → MiniMax → local
    litellm_params:
      model: openai/deepseek-ai/DeepSeek-V3
      api_base: https://api.siliconflow.com/v1
      api_key: os.environ/SILICONFLOW_API_KEY
      timeout: 60

  - model_name: zeroclaw-agent
    litellm_params:
      model: openai/MiniMax-M2.7-highspeed
      api_base: https://api.minimax.io/v1
      api_key: os.environ/MINIMAX_API_KEY
      timeout: 60

  - model_name: zeroclaw-agent
    litellm_params:
      model: openai/local-model
      api_base: http://100.117.190.97:1234/v1
      api_key: lm-studio
      timeout: 300

router_settings:
  routing_strategy: cost-based-routing      # lowest cost first within budget
  num_retries: 3
  retry_after: 2
  allowed_fails: 2
  cooldown_time: 30
  fallbacks:
    - sf-deepseek-v3: [minimax-fast, local-7800xt]
    - sf-qwen72b: [minimax-fast, local-3090ti]
    - sf-qwen-coder: [minimax-fast, local-7800xt]
    - sf-deepseek-r1: [minimax-quality, local-p40-cluster]
    - minimax-fast: [sf-deepseek-v3, local-7800xt]
    - zeroclaw-agent: [minimax-fast, local-7800xt]

litellm_settings:
  drop_params: false
  request_timeout: 60
  set_verbose: false
  budget_duration: monthly

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  completion_model: MiniMax-M2.7-highspeed
  background_health_checks: false
  alerting:
    - slack
  alerting_threshold: 22.0       # Alert at $22 SF spend (90% of $25)
```

---

## Local GPU Setup Commands

```bash
# ── AMD Home Lab (7800XT) — LM Studio ─────────────────────────────────────
# LM Studio: load Mistral-Small-24B-Q4 or Qwen2.5-14B-fp16
# Enable server: Settings → Server → Start on port 1234
# LM Link: Tools → LM Link → Connect (generates tunnel URL for VPS)

# ── Workstation (RTX 3090 Ti) — Ollama ────────────────────────────────────
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Pull models that fit 3090 Ti (24GB VRAM)
ollama pull qwen2.5:32b-instruct-q4_K_M
ollama pull deepseek-r1:32b-q4_K_M
ollama pull llama3.3:70b-instruct-q2_K   # 2-bit fits with 24GB

# Serve on Tailscale interface
OLLAMA_HOST=0.0.0.0:11434 ollama serve

# ── Tesla P40×2 — Multi-GPU Ollama ─────────────────────────────────────────
CUDA_VISIBLE_DEVICES=0,1 OLLAMA_NUM_PARALLEL=2 OLLAMA_HOST=0.0.0.0:11435 ollama serve
# Then pull 70B models - both cards = 48GB unified
ollama pull llama3.3:70b-instruct-q4_K_M  # fits in 48GB

# ── Add RTX 3060 12GB to workstation ───────────────────────────────────────
# With 3090Ti (24GB) + 3060 (12GB) = 36GB total for tensor parallel
CUDA_VISIBLE_DEVICES=0,1 ollama pull qwen2.5:32b-instruct-fp16  # fp16 in 34GB
```

---

## Agent-to-Model Assignment Table

| Agent | Model | Provider | Tier | Notes |
|---|---|---|---|---|
| **hermes1** | `MiniMax-M2.7-highspeed` | MiniMax | T2 | Anthropic SDK → MiniMax endpoint |
| **hermes2** | `deepseek-ai/DeepSeek-V3` | SiliconFlow | T1 | General reasoning |
| **hermes3** | `Qwen/Qwen2.5-72B-Instruct` | SiliconFlow | T1 | Long context |
| **hermes4** | `Qwen/Qwen2.5-Coder-32B-Instruct` | SiliconFlow | T1 | Code specialist |
| **hermes5** | `deepseek-ai/DeepSeek-R1` | SiliconFlow | T1 | Deep reasoning |
| **ZeroClaw** | `DeepSeek-V3` → MiniMax → local | SF→MM→GPU | T1→T2→T3 | Budget-aware cascade |
| **Open WebUI** | `minimax-fast` via LiteLLM | MiniMax | T2 | Vision + tools |
| **agent-brain** | `minimax-fast` via LiteLLM | MiniMax | T2 | API :8080 |

> SiliconFlow $25 budget reset: monthly. Auto-alert at $22. Auto-failover to MiniMax at $24.50.
