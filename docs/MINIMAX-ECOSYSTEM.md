# MiniMax Platform — Hermes Ecosystem Integration

> **API Base:** `https://api.minimax.io/v1` (OpenAI SDK) · `https://api.minimax.io/anthropic` (Anthropic SDK, Recommended)  
> **Auth:** `Authorization: Bearer YOUR_API_KEY` (OpenAI) · `x-api-key: YOUR_API_KEY` (Anthropic)

---

## 1. Platform Overview

```svg
<svg viewBox="0 0 900 520" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <!-- Background -->
  <rect width="900" height="520" fill="#0d1117" rx="12"/>

  <!-- Title -->
  <text x="450" y="38" text-anchor="middle" fill="#e6edf3" font-size="18" font-weight="bold">MiniMax Platform — Full Capability Map</text>

  <!-- TEXT MODELS block -->
  <rect x="30" y="60" width="200" height="220" fill="#161b22" rx="8" stroke="#238636" stroke-width="1.5"/>
  <text x="130" y="82" text-anchor="middle" fill="#3fb950" font-size="13" font-weight="bold">TEXT MODELS</text>
  <line x1="50" y1="90" x2="210" y2="90" stroke="#238636" stroke-width="0.8"/>
  <text x="50" y="112" fill="#e6edf3" font-size="11">MiniMax-M2.7-highspeed</text>
  <text x="50" y="112" fill="#ffa657" font-size="9" dy="14">~100 tps · 204k ctx</text>
  <text x="50" y="148" fill="#e6edf3" font-size="11">MiniMax-M2.7</text>
  <text x="50" y="148" fill="#8b949e" font-size="9" dy="14">~60 tps · 204k ctx</text>
  <text x="50" y="184" fill="#e6edf3" font-size="11">MiniMax-M2.5-highspeed</text>
  <text x="50" y="184" fill="#ffa657" font-size="9" dy="14">~100 tps · 204k ctx</text>
  <text x="50" y="220" fill="#e6edf3" font-size="11">MiniMax-M2.5</text>
  <text x="50" y="220" fill="#8b949e" font-size="9" dy="14">~60 tps · 204k ctx</text>
  <text x="50" y="256" fill="#8b949e" font-size="11">M2.1 · M2.1-highspeed · M2</text>
  <text x="50" y="256" fill="#6e7681" font-size="9" dy="14">legacy</text>

  <!-- SPEECH block -->
  <rect x="250" y="60" width="200" height="220" fill="#161b22" rx="8" stroke="#1f6feb" stroke-width="1.5"/>
  <text x="350" y="82" text-anchor="middle" fill="#58a6ff" font-size="13" font-weight="bold">SPEECH / TTS</text>
  <line x1="270" y1="90" x2="430" y2="90" stroke="#1f6feb" stroke-width="0.8"/>
  <text x="270" y="112" fill="#e6edf3" font-size="11">speech-2.8-hd</text>
  <text x="270" y="112" fill="#ffa657" font-size="9" dy="14">Latest HD · Highest quality</text>
  <text x="270" y="148" fill="#e6edf3" font-size="11">speech-2.8-turbo</text>
  <text x="270" y="148" fill="#ffa657" font-size="9" dy="14">Latest Turbo · Fastest</text>
  <text x="270" y="184" fill="#e6edf3" font-size="11">speech-2.6-hd / turbo</text>
  <text x="270" y="184" fill="#8b949e" font-size="9" dy="14">40 languages · stable</text>
  <text x="270" y="220" fill="#8b949e" font-size="11">300+ system voices</text>
  <text x="270" y="220" fill="#8b949e" font-size="9" dy="14">Voice cloning · Design</text>
  <text x="270" y="256" fill="#8b949e" font-size="11">mp3 · pcm · flac · wav</text>
  <text x="270" y="256" fill="#6e7681" font-size="9" dy="14">streaming supported</text>

  <!-- VIDEO block -->
  <rect x="470" y="60" width="200" height="220" fill="#161b22" rx="8" stroke="#a371f7" stroke-width="1.5"/>
  <text x="570" y="82" text-anchor="middle" fill="#a371f7" font-size="13" font-weight="bold">VIDEO / IMAGE</text>
  <line x1="490" y1="90" x2="650" y2="90" stroke="#a371f7" stroke-width="0.8"/>
  <text x="490" y="112" fill="#e6edf3" font-size="11">MiniMax-Hailuo-2.3</text>
  <text x="490" y="112" fill="#a371f7" font-size="9" dy="14">Text-to-Video · Latest</text>
  <text x="490" y="148" fill="#e6edf3" font-size="11">Hailuo-2.3-Fast</text>
  <text x="490" y="148" fill="#8b949e" font-size="9" dy="14">Image-to-Video · Fast</text>
  <text x="490" y="184" fill="#e6edf3" font-size="11">Hailuo-02</text>
  <text x="490" y="184" fill="#8b949e" font-size="9" dy="14">1080P · 10s · Stable</text>
  <text x="490" y="220" fill="#e6edf3" font-size="11">image-01</text>
  <text x="490" y="220" fill="#8b949e" font-size="9" dy="14">T2I + I2I generation</text>
  <text x="490" y="256" fill="#8b949e" font-size="11">Video Agent Templates</text>

  <!-- MUSIC block -->
  <rect x="690" y="60" width="185" height="220" fill="#161b22" rx="8" stroke="#f0883e" stroke-width="1.5"/>
  <text x="782" y="82" text-anchor="middle" fill="#f0883e" font-size="13" font-weight="bold">MUSIC / FILE</text>
  <line x1="710" y1="90" x2="858" y2="90" stroke="#f0883e" stroke-width="0.8"/>
  <text x="710" y="112" fill="#e6edf3" font-size="11">music-2.6</text>
  <text x="710" y="112" fill="#f0883e" font-size="9" dy="14">Lyrics + prompt → song</text>
  <text x="710" y="148" fill="#e6edf3" font-size="11">File Management</text>
  <text x="710" y="148" fill="#8b949e" font-size="9" dy="14">100GB · pdf/docx/mp3</text>
  <text x="710" y="184" fill="#e6edf3" font-size="11">Official MCP Servers</text>
  <text x="710" y="184" fill="#8b949e" font-size="9" dy="14">Python + JavaScript</text>
  <text x="710" y="220" fill="#8b949e" font-size="11">Token Plan Keys</text>
  <text x="710" y="220" fill="#6e7681" font-size="9" dy="14">Pay-as-you-go keys</text>

  <!-- HERMES ECOSYSTEM bar -->
  <rect x="30" y="310" width="845" height="60" fill="#1c2128" rx="8" stroke="#30363d" stroke-width="1"/>
  <text x="450" y="335" text-anchor="middle" fill="#8b949e" font-size="11">HERMES ECOSYSTEM LAYER</text>
  <text x="130" y="357" text-anchor="middle" fill="#3fb950" font-size="10">heavy-coder / fast-agent</text>
  <text x="350" y="357" text-anchor="middle" fill="#58a6ff" font-size="10">Phase 4 Voice Gateway</text>
  <text x="570" y="357" text-anchor="middle" fill="#a371f7" font-size="10">Future: Media Pipeline</text>
  <text x="782" y="357" text-anchor="middle" fill="#f0883e" font-size="10">Hermes MCP Integration</text>

  <!-- Arrows down -->
  <line x1="130" y1="280" x2="130" y2="310" stroke="#3fb950" stroke-width="1.5" marker-end="url(#ag)"/>
  <line x1="350" y1="280" x2="350" y2="310" stroke="#58a6ff" stroke-width="1.5" marker-end="url(#ab)"/>
  <line x1="570" y1="280" x2="570" y2="310" stroke="#a371f7" stroke-width="1.5" marker-end="url(#ap)"/>
  <line x1="782" y1="280" x2="782" y2="310" stroke="#f0883e" stroke-width="1.5" marker-end="url(#ao)"/>

  <!-- Arrow markers -->
  <defs>
    <marker id="ag" markerWidth="8" markerHeight="8" refX="4" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#3fb950"/></marker>
    <marker id="ab" markerWidth="8" markerHeight="8" refX="4" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#58a6ff"/></marker>
    <marker id="ap" markerWidth="8" markerHeight="8" refX="4" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#a371f7"/></marker>
    <marker id="ao" markerWidth="8" markerHeight="8" refX="4" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#f0883e"/></marker>
  </defs>

  <!-- LiteLLM proxy box -->
  <rect x="30" y="400" width="400" height="90" fill="#1c2128" rx="8" stroke="#238636" stroke-width="1.5"/>
  <text x="230" y="422" text-anchor="middle" fill="#3fb950" font-size="12" font-weight="bold">LiteLLM Proxy :4000</text>
  <text x="230" y="443" text-anchor="middle" fill="#8b949e" font-size="10">minimax-m2.7-highspeed · minimax-m2.7</text>
  <text x="230" y="460" text-anchor="middle" fill="#8b949e" font-size="10">minimax-m2.5-highspeed · heavy-coder · fast-agent</text>
  <text x="230" y="477" text-anchor="middle" fill="#6e7681" font-size="9">api_base: https://api.minimax.io/v1</text>

  <!-- Open WebUI box -->
  <rect x="460" y="400" width="415" height="90" fill="#1c2128" rx="8" stroke="#1f6feb" stroke-width="1.5"/>
  <text x="667" y="422" text-anchor="middle" fill="#58a6ff" font-size="12" font-weight="bold">hermes.daveai.tech</text>
  <text x="667" y="443" text-anchor="middle" fill="#8b949e" font-size="10">Open WebUI → LiteLLM → MiniMax</text>
  <text x="667" y="460" text-anchor="middle" fill="#8b949e" font-size="10">Phase 4: TTS via speech-2.8-hd per agent</text>
  <text x="667" y="477" text-anchor="middle" fill="#6e7681" font-size="9">Maisie · Carly · Asilia → MiniMax voice IDs</text>

  <!-- connect line -->
  <line x1="430" y1="445" x2="460" y2="445" stroke="#30363d" stroke-width="1.5" stroke-dasharray="4,3"/>
</svg>
```

---

## 2. Text Models — Speed vs Context Comparison

```svg
<svg viewBox="0 0 820 340" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="820" height="340" fill="#0d1117" rx="12"/>
  <text x="410" y="30" text-anchor="middle" fill="#e6edf3" font-size="15" font-weight="bold">Text Models — TPS Speed vs Capability Tier</text>

  <!-- Axes -->
  <line x1="100" y1="280" x2="760" y2="280" stroke="#30363d" stroke-width="1.5"/>
  <line x1="100" y1="60" x2="100" y2="280" stroke="#30363d" stroke-width="1.5"/>
  <text x="430" y="310" text-anchor="middle" fill="#8b949e" font-size="11">Model</text>
  <text x="30" y="170" text-anchor="middle" fill="#8b949e" font-size="11" transform="rotate(-90,30,170)">Output Speed (tps)</text>

  <!-- Y axis labels -->
  <text x="90" y="284" text-anchor="end" fill="#6e7681" font-size="10">0</text>
  <text x="90" y="230" text-anchor="end" fill="#6e7681" font-size="10">25</text>
  <text x="90" y="176" text-anchor="end" fill="#6e7681" font-size="10">50</text>
  <text x="90" y="122" text-anchor="end" fill="#6e7681" font-size="10">75</text>
  <text x="90" y="68" text-anchor="end" fill="#6e7681" font-size="10">100</text>
  <line x1="98" y1="68" x2="760" y2="68" stroke="#21262d" stroke-width="0.8" stroke-dasharray="4,3"/>
  <line x1="98" y1="122" x2="760" y2="122" stroke="#21262d" stroke-width="0.8" stroke-dasharray="4,3"/>
  <line x1="98" y1="176" x2="760" y2="176" stroke="#21262d" stroke-width="0.8" stroke-dasharray="4,3"/>
  <line x1="98" y1="230" x2="760" y2="230" stroke="#21262d" stroke-width="0.8" stroke-dasharray="4,3"/>

  <!-- Bars: highspeed=100tps (212px tall), normal=60tps (127px tall) -->
  <!-- M2.7-highspeed -->
  <rect x="130" y="68" width="70" height="212" fill="#ffa657" rx="4" opacity="0.9"/>
  <text x="165" y="60" text-anchor="middle" fill="#ffa657" font-size="10" font-weight="bold">100</text>
  <text x="165" y="295" text-anchor="middle" fill="#e6edf3" font-size="9">M2.7-hs</text>

  <!-- M2.7 -->
  <rect x="220" y="153" width="70" height="127" fill="#3fb950" rx="4" opacity="0.9"/>
  <text x="255" y="145" text-anchor="middle" fill="#3fb950" font-size="10">~60</text>
  <text x="255" y="295" text-anchor="middle" fill="#e6edf3" font-size="9">M2.7</text>

  <!-- M2.5-highspeed -->
  <rect x="330" y="68" width="70" height="212" fill="#ffa657" rx="4" opacity="0.75"/>
  <text x="365" y="60" text-anchor="middle" fill="#ffa657" font-size="10" font-weight="bold">100</text>
  <text x="365" y="295" text-anchor="middle" fill="#e6edf3" font-size="9">M2.5-hs</text>

  <!-- M2.5 -->
  <rect x="420" y="153" width="70" height="127" fill="#3fb950" rx="4" opacity="0.75"/>
  <text x="455" y="145" text-anchor="middle" fill="#3fb950" font-size="10">~60</text>
  <text x="455" y="295" text-anchor="middle" fill="#e6edf3" font-size="9">M2.5</text>

  <!-- M2.1-highspeed -->
  <rect x="530" y="68" width="70" height="212" fill="#ffa657" rx="4" opacity="0.55"/>
  <text x="565" y="60" text-anchor="middle" fill="#ffa657" font-size="10">100</text>
  <text x="565" y="295" text-anchor="middle" fill="#8b949e" font-size="9">M2.1-hs</text>

  <!-- M2.1 -->
  <rect x="620" y="153" width="70" height="127" fill="#3fb950" rx="4" opacity="0.55"/>
  <text x="655" y="145" text-anchor="middle" fill="#8b949e" font-size="10">~60</text>
  <text x="655" y="295" text-anchor="middle" fill="#8b949e" font-size="9">M2.1</text>

  <!-- Legend -->
  <rect x="640" y="80" width="14" height="14" fill="#ffa657" rx="2"/>
  <text x="660" y="92" fill="#e6edf3" font-size="10">Highspeed (~100 tps)</text>
  <rect x="640" y="104" width="14" height="14" fill="#3fb950" rx="2"/>
  <text x="660" y="116" fill="#e6edf3" font-size="10">Standard (~60 tps)</text>

  <!-- Context label -->
  <text x="410" y="248" text-anchor="middle" fill="#58a6ff" font-size="10">All models: 204,800 token context window</text>
</svg>
```

---

## 3. Speech / TTS Pipeline (Phase 4 Integration)

```svg
<svg viewBox="0 0 860 400" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="860" height="400" fill="#0d1117" rx="12"/>
  <text x="430" y="30" text-anchor="middle" fill="#e6edf3" font-size="15" font-weight="bold">MiniMax TTS → Hermes Voice Pipeline</text>

  <defs>
    <marker id="arr" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto">
      <path d="M0,0 L8,4 L0,8 Z" fill="#58a6ff"/>
    </marker>
  </defs>

  <!-- Step 1: User -->
  <rect x="30" y="160" width="110" height="60" fill="#161b22" rx="8" stroke="#30363d" stroke-width="1.5"/>
  <text x="85" y="186" text-anchor="middle" fill="#e6edf3" font-size="11" font-weight="bold">User</text>
  <text x="85" y="203" text-anchor="middle" fill="#8b949e" font-size="10">hermes.daveai.tech</text>

  <!-- Arrow -->
  <line x1="140" y1="190" x2="180" y2="190" stroke="#58a6ff" stroke-width="1.5" marker-end="url(#arr)"/>

  <!-- Step 2: Open WebUI -->
  <rect x="180" y="150" width="130" height="80" fill="#161b22" rx="8" stroke="#1f6feb" stroke-width="1.5"/>
  <text x="245" y="178" text-anchor="middle" fill="#58a6ff" font-size="11" font-weight="bold">Open WebUI</text>
  <text x="245" y="195" text-anchor="middle" fill="#8b949e" font-size="10">selects agent</text>
  <text x="245" y="210" text-anchor="middle" fill="#8b949e" font-size="10">triggers TTS</text>

  <!-- Arrow -->
  <line x1="310" y1="190" x2="350" y2="190" stroke="#58a6ff" stroke-width="1.5" marker-end="url(#arr)"/>

  <!-- Step 3: Voice Gateway -->
  <rect x="350" y="130" width="160" height="120" fill="#161b22" rx="8" stroke="#3fb950" stroke-width="1.5"/>
  <text x="430" y="155" text-anchor="middle" fill="#3fb950" font-size="11" font-weight="bold">Voice Gateway :8001</text>
  <text x="430" y="173" text-anchor="middle" fill="#8b949e" font-size="10">agent → voice mapping</text>
  <text x="430" y="189" text-anchor="middle" fill="#ffa657" font-size="10">Maisie → voice_id_A</text>
  <text x="430" y="205" text-anchor="middle" fill="#ffa657" font-size="10">Carly → voice_id_B</text>
  <text x="430" y="221" text-anchor="middle" fill="#ffa657" font-size="10">Asilia → voice_id_C</text>

  <!-- Arrow -->
  <line x1="510" y1="190" x2="555" y2="190" stroke="#58a6ff" stroke-width="1.5" marker-end="url(#arr)"/>

  <!-- Step 4: MiniMax TTS -->
  <rect x="555" y="120" width="175" height="140" fill="#161b22" rx="8" stroke="#58a6ff" stroke-width="1.5"/>
  <text x="642" y="145" text-anchor="middle" fill="#58a6ff" font-size="11" font-weight="bold">MiniMax TTS API</text>
  <text x="642" y="163" text-anchor="middle" fill="#8b949e" font-size="10">api.minimax.io/v1/t2a_v2</text>
  <text x="642" y="183" text-anchor="middle" fill="#3fb950" font-size="10">speech-2.8-hd  ← best quality</text>
  <text x="642" y="199" text-anchor="middle" fill="#ffa657" font-size="10">speech-2.8-turbo  ← fastest</text>
  <text x="642" y="219" text-anchor="middle" fill="#8b949e" font-size="10">40 languages · 300+ voices</text>
  <text x="642" y="237" text-anchor="middle" fill="#8b949e" font-size="10">streaming mp3 / pcm</text>

  <!-- Arrow back down -->
  <line x1="642" y1="260" x2="642" y2="300" stroke="#3fb950" stroke-width="1.5" marker-end="url(#arr)"/>

  <!-- Audio output -->
  <rect x="555" y="300" width="175" height="55" fill="#161b22" rx="8" stroke="#3fb950" stroke-width="1"/>
  <text x="642" y="323" text-anchor="middle" fill="#3fb950" font-size="11">Audio Stream</text>
  <text x="642" y="341" text-anchor="middle" fill="#8b949e" font-size="10">→ browser audio player</text>

  <!-- Side note: Why better than Azure -->
  <rect x="30" y="300" width="290" height="80" fill="#1c2128" rx="8" stroke="#f0883e" stroke-width="1"/>
  <text x="175" y="320" text-anchor="middle" fill="#f0883e" font-size="11" font-weight="bold">MiniMax TTS vs Azure TTS</text>
  <text x="175" y="338" text-anchor="middle" fill="#e6edf3" font-size="10">✅ 300+ voices vs Azure ~150</text>
  <text x="175" y="354" text-anchor="middle" fill="#e6edf3" font-size="10">✅ Voice cloning + custom design</text>
  <text x="175" y="370" text-anchor="middle" fill="#e6edf3" font-size="10">✅ Unified billing with chat models</text>
</svg>
```

---

## 4. Hermes Ecosystem Integration Map

```svg
<svg viewBox="0 0 900 560" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="900" height="560" fill="#0d1117" rx="12"/>
  <text x="450" y="30" text-anchor="middle" fill="#e6edf3" font-size="15" font-weight="bold">Hermes Full Ecosystem — MiniMax Integration Points</text>

  <defs>
    <marker id="fw" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto">
      <path d="M0,0 L8,4 L0,8 Z" fill="#30363d"/>
    </marker>
    <marker id="fmm" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto">
      <path d="M0,0 L8,4 L0,8 Z" fill="#58a6ff"/>
    </marker>
  </defs>

  <!-- MiniMax Platform (center-right) -->
  <rect x="580" y="200" width="280" height="200" fill="#161b22" rx="10" stroke="#58a6ff" stroke-width="2"/>
  <text x="720" y="225" text-anchor="middle" fill="#58a6ff" font-size="13" font-weight="bold">MiniMax Platform</text>
  <text x="720" y="225" fill="#58a6ff" font-size="9" dy="18" text-anchor="middle">api.minimax.io</text>
  <rect x="598" y="252" width="120" height="30" fill="#1c2128" rx="4" stroke="#3fb950" stroke-width="1"/>
  <text x="658" y="272" text-anchor="middle" fill="#3fb950" font-size="10">Text: M2.7-highspeed</text>
  <rect x="730" y="252" width="115" height="30" fill="#1c2128" rx="4" stroke="#58a6ff" stroke-width="1"/>
  <text x="787" y="272" text-anchor="middle" fill="#58a6ff" font-size="10">TTS: speech-2.8-hd</text>
  <rect x="598" y="292" width="120" height="30" fill="#1c2128" rx="4" stroke="#3fb950" stroke-width="1"/>
  <text x="658" y="312" text-anchor="middle" fill="#3fb950" font-size="10">Text: M2.5-highspeed</text>
  <rect x="730" y="292" width="115" height="30" fill="#1c2128" rx="4" stroke="#a371f7" stroke-width="1"/>
  <text x="787" y="312" text-anchor="middle" fill="#a371f7" font-size="10">Video: Hailuo-2.3</text>
  <rect x="598" y="332" width="120" height="30" fill="#1c2128" rx="4" stroke="#f0883e" stroke-width="1"/>
  <text x="658" y="352" text-anchor="middle" fill="#f0883e" font-size="10">MCP: Official Server</text>
  <rect x="730" y="332" width="115" height="30" fill="#1c2128" rx="4" stroke="#f0883e" stroke-width="1"/>
  <text x="787" y="352" text-anchor="middle" fill="#f0883e" font-size="10">Music: music-2.6</text>
  <text x="720" y="383" text-anchor="middle" fill="#6e7681" font-size="9">OpenAI SDK · Anthropic SDK · MCP</text>

  <!-- LiteLLM -->
  <rect x="310" y="220" width="200" height="80" fill="#161b22" rx="8" stroke="#238636" stroke-width="1.5"/>
  <text x="410" y="245" text-anchor="middle" fill="#3fb950" font-size="12" font-weight="bold">LiteLLM :4000</text>
  <text x="410" y="263" text-anchor="middle" fill="#8b949e" font-size="10">heavy-coder · fast-agent</text>
  <text x="410" y="279" text-anchor="middle" fill="#8b949e" font-size="10">minimax-m2.7-highspeed</text>
  <line x1="510" y1="260" x2="578" y2="280" stroke="#3fb950" stroke-width="1.5" marker-end="url(#fmm)"/>

  <!-- Open WebUI -->
  <rect x="310" y="100" width="200" height="70" fill="#161b22" rx="8" stroke="#1f6feb" stroke-width="1.5"/>
  <text x="410" y="125" text-anchor="middle" fill="#58a6ff" font-size="12" font-weight="bold">Open WebUI :7860</text>
  <text x="410" y="143" text-anchor="middle" fill="#8b949e" font-size="10">hermes.daveai.tech</text>
  <text x="410" y="158" text-anchor="middle" fill="#8b949e" font-size="10">chat · model select</text>
  <line x1="410" y1="170" x2="410" y2="220" stroke="#1f6feb" stroke-width="1.5" marker-end="url(#fmm)"/>

  <!-- Voice Gateway -->
  <rect x="60" y="220" width="200" height="80" fill="#161b22" rx="8" stroke="#58a6ff" stroke-width="1.5"/>
  <text x="160" y="245" text-anchor="middle" fill="#58a6ff" font-size="12" font-weight="bold">Voice Gateway :8001</text>
  <text x="160" y="263" text-anchor="middle" fill="#8b949e" font-size="10">TTS/STT per agent</text>
  <text x="160" y="279" text-anchor="middle" fill="#ffa657" font-size="10">→ MiniMax speech-2.8</text>
  <line x1="260" y1="260" x2="308" y2="260" stroke="#58a6ff" stroke-width="1.5" marker-end="url(#fmm)"/>
  <line x1="310" y1="260" x2="262" y2="260" stroke="#58a6ff" stroke-width="1" stroke-dasharray="3,3"/>

  <!-- Hermes Discord Bots -->
  <rect x="60" y="100" width="200" height="80" fill="#161b22" rx="8" stroke="#a371f7" stroke-width="1.5"/>
  <text x="160" y="125" text-anchor="middle" fill="#a371f7" font-size="12" font-weight="bold">Hermes Bots ×5</text>
  <text x="160" y="143" text-anchor="middle" fill="#8b949e" font-size="10">Discord · api.minimaxi.chat</text>
  <text x="160" y="158" text-anchor="middle" fill="#3fb950" font-size="10">MiniMax M2.5 ✅ active</text>
  <line x1="260" y1="140" x2="308" y2="140" stroke="#a371f7" stroke-width="1.5" marker-end="url(#fmm)"/>
  <line x1="310" y1="140" x2="262" y2="140" stroke="#a371f7" stroke-width="1" stroke-dasharray="3,3"/>

  <!-- Agent Gateway -->
  <rect x="310" y="360" width="200" height="80" fill="#161b22" rx="8" stroke="#f0883e" stroke-width="1.5"/>
  <text x="410" y="385" text-anchor="middle" fill="#f0883e" font-size="12" font-weight="bold">Agent Gateway :8000</text>
  <text x="410" y="403" text-anchor="middle" fill="#8b949e" font-size="10">Phase 2 · model routing</text>
  <text x="410" y="419" text-anchor="middle" fill="#8b949e" font-size="10">TPS budget · personas</text>
  <line x1="410" y1="360" x2="410" y2="302" stroke="#f0883e" stroke-width="1.5" marker-end="url(#fmm)"/>
  <line x1="510" y1="400" x2="578" y2="360" stroke="#f0883e" stroke-width="1" stroke-dasharray="3,3" marker-end="url(#fmm)"/>

  <!-- Future: MCP Integration -->
  <rect x="60" y="390" width="200" height="80" fill="#1c2128" rx="8" stroke="#f0883e" stroke-width="1" stroke-dasharray="6,3"/>
  <text x="160" y="415" text-anchor="middle" fill="#f0883e" font-size="11" font-weight="bold">MiniMax MCP Server</text>
  <text x="160" y="433" text-anchor="middle" fill="#8b949e" font-size="10">Future Phase</text>
  <text x="160" y="450" text-anchor="middle" fill="#8b949e" font-size="10">TTS · Video · Music via MCP</text>
  <text x="160" y="465" text-anchor="middle" fill="#6e7681" font-size="9">github.com/MiniMax-AI/MiniMax-MCP</text>

  <!-- SiliconFlow (secondary) -->
  <rect x="580" y="430" width="280" height="80" fill="#161b22" rx="8" stroke="#30363d" stroke-width="1"/>
  <text x="720" y="455" text-anchor="middle" fill="#8b949e" font-size="12" font-weight="bold">SiliconFlow (fallback)</text>
  <text x="720" y="473" text-anchor="middle" fill="#8b949e" font-size="10">DeepSeek-V3 · Qwen2.5-72B · Qwen2.5-7B</text>
  <text x="720" y="491" text-anchor="middle" fill="#6e7681" font-size="10">api.siliconflow.com/v1</text>
  <line x1="720" y1="430" x2="720" y2="402" stroke="#30363d" stroke-width="1" stroke-dasharray="3,3"/>

  <!-- Legend -->
  <rect x="310" y="470" width="240" height="70" fill="#1c2128" rx="6"/>
  <line x1="325" y1="490" x2="355" y2="490" stroke="#3fb950" stroke-width="2"/>
  <text x="365" y="494" fill="#8b949e" font-size="10">Active / primary path</text>
  <line x1="325" y1="510" x2="355" y2="510" stroke="#30363d" stroke-width="1.5" stroke-dasharray="4,3"/>
  <text x="365" y="514" fill="#8b949e" font-size="10">Fallback / future path</text>
  <rect x="325" y="523" width="12" height="12" fill="none" stroke="#f0883e" stroke-width="1" stroke-dasharray="3,2" rx="2"/>
  <text x="345" y="533" fill="#8b949e" font-size="10">Planned future feature</text>
</svg>
```

---

## 5. Token Plan — Exclusive Features (YOUR CURRENT PLAN: $80/mo Max)

```svg
<svg viewBox="0 0 860 300" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="860" height="300" fill="#0d1117" rx="12"/>
  <text x="430" y="30" text-anchor="middle" fill="#e6edf3" font-size="15" font-weight="bold">Token Plan "Max" — Exclusive MCP Tools ($80/mo · 15,000 req/5h)</text>

  <!-- web_search tool -->
  <rect x="30" y="55" width="380" height="110" fill="#161b22" rx="8" stroke="#3fb950" stroke-width="2"/>
  <text x="220" y="80" text-anchor="middle" fill="#3fb950" font-size="13" font-weight="bold">🔍 web_search MCP Tool</text>
  <text x="50" y="103" fill="#e6edf3" font-size="11">Real-time web search during coding sessions</text>
  <text x="50" y="121" fill="#8b949e" font-size="10">• Works in Claude Code, Cursor, Windsurf</text>
  <text x="50" y="138" fill="#8b949e" font-size="10">• Package: uvx minimax-coding-plan-mcp</text>
  <text x="50" y="155" fill="#ffa657" font-size="10">→ Add to Windsurf MCP config NOW — uses your key</text>

  <!-- understand_image tool -->
  <rect x="450" y="55" width="380" height="110" fill="#161b22" rx="8" stroke="#58a6ff" stroke-width="2"/>
  <text x="640" y="80" text-anchor="middle" fill="#58a6ff" font-size="13" font-weight="bold">🖼 understand_image MCP Tool</text>
  <text x="470" y="103" fill="#e6edf3" font-size="11">Image understanding / vision in coding tools</text>
  <text x="470" y="121" fill="#8b949e" font-size="10">• Analyze screenshots, diagrams, UI mockups</text>
  <text x="470" y="138" fill="#8b949e" font-size="10">• Same MCP package as web_search</text>
  <text x="470" y="155" fill="#ffa657" font-size="10">→ M2.7-highspeed has native multimodal vision</text>

  <!-- MCP config snippet -->
  <rect x="30" y="185" width="800" height="90" fill="#1c2128" rx="8" stroke="#30363d" stroke-width="1"/>
  <text x="430" y="205" text-anchor="middle" fill="#8b949e" font-size="11" font-weight="bold">Windsurf MCP Config (~/.codeium/windsurf/mcp_config.json)</text>
  <text x="50" y="225" fill="#3fb950" font-size="10">{ "mcpServers": { "MiniMax": { "command": "uvx", "args": ["minimax-coding-plan-mcp"],</text>
  <text x="50" y="242" fill="#3fb950" font-size="10">    "env": { "MINIMAX_API_KEY": "sk-cp-...", "MINIMAX_API_HOST": "https://api.minimax.io" } } } }</text>
  <text x="50" y="262" fill="#ffa657" font-size="10">⚡ This gives Windsurf (this IDE) web search + image understanding powered by your MiniMax plan</text>
</svg>
```

---

## 6. Tool Use / Function Calling + Interleaved Thinking

```svg
<svg viewBox="0 0 860 260" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="860" height="260" fill="#0d1117" rx="12"/>
  <text x="430" y="28" text-anchor="middle" fill="#e6edf3" font-size="14" font-weight="bold">M2.7 Agentic Features — Tool Use + Reasoning</text>

  <defs>
    <marker id="ta" markerWidth="7" markerHeight="7" refX="5" refY="3.5" orient="auto">
      <path d="M0,0 L7,3.5 L0,7 Z" fill="#ffa657"/>
    </marker>
  </defs>

  <!-- Tool Use -->
  <rect x="30" y="48" width="240" height="180" fill="#161b22" rx="8" stroke="#ffa657" stroke-width="1.5"/>
  <text x="150" y="70" text-anchor="middle" fill="#ffa657" font-size="12" font-weight="bold">Tool Use / Function Call</text>
  <text x="50" y="92" fill="#e6edf3" font-size="10">Parallel tool calls ✅</text>
  <text x="50" y="110" fill="#e6edf3" font-size="10">tools[] array (OpenAI format)</text>
  <text x="50" y="128" fill="#8b949e" font-size="10">tool_choice: auto/required/none</text>
  <text x="50" y="146" fill="#8b949e" font-size="10">Works with LiteLLM passthrough</text>
  <text x="50" y="164" fill="#ffa657" font-size="10">→ Agent Gateway can pass tools</text>
  <text x="50" y="182" fill="#ffa657" font-size="10">→ Hermes bots can use tools</text>
  <text x="50" y="200" fill="#8b949e" font-size="10">drop_params: false for tool use</text>

  <!-- Interleaved Thinking -->
  <rect x="310" y="48" width="240" height="180" fill="#161b22" rx="8" stroke="#a371f7" stroke-width="1.5"/>
  <text x="430" y="70" text-anchor="middle" fill="#a371f7" font-size="12" font-weight="bold">Interleaved Thinking</text>
  <text x="330" y="92" fill="#e6edf3" font-size="10">reasoning_split: true → separate</text>
  <text x="330" y="110" fill="#e6edf3" font-size="10">thinking in reasoning_details[]</text>
  <text x="330" y="128" fill="#8b949e" font-size="10">Without it: &lt;think&gt; tags in content</text>
  <text x="330" y="146" fill="#8b949e" font-size="10">extra_body={"reasoning_split":true}</text>
  <text x="330" y="164" fill="#a371f7" font-size="10">→ heavy-coder agent benefits most</text>
  <text x="330" y="182" fill="#a371f7" font-size="10">→ Show reasoning in WebUI</text>
  <text x="330" y="200" fill="#8b949e" font-size="10">LiteLLM: drop_params: true strips it</text>

  <!-- Vision / Image Input -->
  <rect x="590" y="48" width="240" height="180" fill="#161b22" rx="8" stroke="#58a6ff" stroke-width="1.5"/>
  <text x="710" y="70" text-anchor="middle" fill="#58a6ff" font-size="12" font-weight="bold">Vision / Image Input</text>
  <text x="610" y="92" fill="#e6edf3" font-size="10">M2.7 + M2.7-highspeed: multimodal</text>
  <text x="610" y="110" fill="#e6edf3" font-size="10">image_url in messages content[]</text>
  <text x="610" y="128" fill="#8b949e" font-size="10">Standard OpenAI vision format</text>
  <text x="610" y="146" fill="#8b949e" font-size="10">base64 or URL both work</text>
  <text x="610" y="164" fill="#58a6ff" font-size="10">→ Open WebUI image upload → M2.7</text>
  <text x="610" y="182" fill="#58a6ff" font-size="10">→ Add vision model to LiteLLM config</text>
  <text x="610" y="200" fill="#8b949e" font-size="10">model_name: minimax-vision</text>
</svg>
```

---

## 8. Phase 4 — MiniMax TTS Voice Assignment

| Agent Persona                | Suggested Voice         | MiniMax Model      | Style            |
| ---------------------------- | ----------------------- | ------------------ | ---------------- |
| **Maisie** (fast, energetic) | `Friendly_Female_1`     | `speech-2.8-turbo` | Young, upbeat    |
| **Carly** (analytical)       | `Professional_Female_2` | `speech-2.8-hd`    | Clear, precise   |
| **Asilia** (creative)        | `Warm_Female_3`         | `speech-2.8-hd`    | Warm, expressive |
| **Heavy-coder**              | `Professional_Male_1`   | `speech-2.8-turbo` | Technical, calm  |
| **Fast-agent**               | `Neutral_1`             | `speech-2.8-turbo` | Fast, neutral    |

> Voice IDs confirmed by browsing [MiniMax Voice Library](https://platform.minimax.io/user-center/voice/voice-lib) — replace with actual IDs from dashboard.
