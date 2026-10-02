# Self-Healing WebUI — Boot Integrity & Autonomous Repair System

> Complete blueprint: boot-time integrity → safemode → autonomous agent repair → auto-reload  
> All repair actions visible in real-time. Full internet + SSH + CLI access during repair.

---

## System Architecture Overview

```svg
<svg viewBox="0 0 980 680" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="980" height="680" fill="#0d1117" rx="12"/>
  <text x="490" y="28" text-anchor="middle" fill="#e6edf3" font-size="15" font-weight="bold">Self-Healing WebUI — Boot → Repair → Restore Flow</text>

  <!-- BOOT START -->
  <rect x="390" y="45" width="200" height="48" fill="#1c2128" rx="8" stroke="#58a6ff" stroke-width="2"/>
  <text x="490" y="65" text-anchor="middle" fill="#58a6ff" font-size="11" font-weight="bold">System Boot</text>
  <text x="490" y="83" text-anchor="middle" fill="#8b949e" font-size="9">hermes-watchdog.service starts</text>

  <line x1="490" y1="93" x2="490" y2="118" stroke="#58a6ff" stroke-width="1.5"/>

  <!-- INTEGRITY CHECK -->
  <rect x="310" y="118" width="360" height="80" fill="#1c2128" rx="8" stroke="#ffa657" stroke-width="2"/>
  <text x="490" y="138" text-anchor="middle" fill="#ffa657" font-size="11" font-weight="bold">Boot Integrity Check Layer</text>
  <text x="320" y="157" fill="#8b949e" font-size="9">□ Docker containers running (open-webui, hermes1-5, litellm)</text>
  <text x="320" y="172" fill="#8b949e" font-size="9">□ LiteLLM :4000 responds  □ MiniMax API reachable  □ DB not corrupted</text>
  <text x="320" y="187" fill="#8b949e" font-size="9">□ Nginx routing  □ Shiba Memory :18789  □ Agent-Brain :8080</text>

  <!-- OK branch -->
  <line x1="420" y1="198" x2="380" y2="230" stroke="#3fb950" stroke-width="1.5"/>
  <text x="360" y="222" fill="#3fb950" font-size="9" font-weight="bold">ALL OK</text>

  <!-- FAIL branch -->
  <line x1="560" y1="198" x2="600" y2="230" stroke="#f85149" stroke-width="1.5"/>
  <text x="605" y="222" fill="#f85149" font-size="9" font-weight="bold">FAIL</text>

  <!-- NORMAL BOOT -->
  <rect x="270" y="235" width="200" height="48" fill="#1c2128" rx="8" stroke="#3fb950" stroke-width="2"/>
  <text x="370" y="255" text-anchor="middle" fill="#3fb950" font-size="11" font-weight="bold">Normal WebUI</text>
  <text x="370" y="273" text-anchor="middle" fill="#8b949e" font-size="9">hermes.davea.tech → Open WebUI</text>

  <!-- SAFEMODE -->
  <rect x="510" y="235" width="200" height="48" fill="#1c2128" rx="8" stroke="#f85149" stroke-width="2"/>
  <text x="610" y="255" text-anchor="middle" fill="#f85149" font-size="11" font-weight="bold">SAFE MODE</text>
  <text x="610" y="273" text-anchor="middle" fill="#8b949e" font-size="9">Repair UI served on :7861</text>

  <line x1="610" y1="283" x2="610" y2="308" stroke="#f85149" stroke-width="1.5"/>

  <!-- REPAIR VISUALIZATION UI -->
  <rect x="460" y="308" width="450" height="130" fill="#1c2128" rx="8" stroke="#a371f7" stroke-width="2"/>
  <text x="685" y="328" text-anchor="middle" fill="#a371f7" font-size="11" font-weight="bold">Real-Time Repair Dashboard</text>
  <text x="470" y="347" fill="#8b949e" font-size="9">┌──────────────────────────────────────────────────────────────────────┐</text>
  <text x="470" y="361" fill="#3fb950" font-size="9">│ [■■■■■■░░░░░░░░] 42%  REPAIR IN PROGRESS                           │</text>
  <text x="470" y="375" fill="#ffa657" font-size="9">│ AGENT repair-alpha: downloading litellm==1.56.2 from PyPI...       │</text>
  <text x="470" y="389" fill="#58a6ff" font-size="9">│ AGENT repair-beta:  validating /opt/litellm/config.yaml syntax...  │</text>
  <text x="470" y="403" fill="#e6edf3" font-size="9">│ FILE MODIFIED: /opt/litellm/.env  → MINIMAX_API_KEY updated        │</text>
  <text x="470" y="417" fill="#6e7681" font-size="9">│ SSH: repair@hermes:22 connected  CLI: bash /tmp/repair.sh active   │</text>
  <text x="470" y="431" fill="#8b949e" font-size="9">└──────────────────────────────────────────────────────────────────────┘</text>

  <!-- REPAIR AGENTS -->
  <rect x="10" y="308" width="440" height="130" fill="#1c2128" rx="8" stroke="#ffa657" stroke-width="2"/>
  <text x="230" y="328" text-anchor="middle" fill="#ffa657" font-size="11" font-weight="bold">Autonomous Repair Agents</text>

  <rect x="20" y="338" width="128" height="90" fill="#21262d" rx="6" stroke="#3fb950" stroke-width="1"/>
  <text x="84" y="354" text-anchor="middle" fill="#3fb950" font-size="9" font-weight="bold">repair-alpha</text>
  <text x="84" y="368" text-anchor="middle" fill="#8b949e" font-size="8">Dependencies</text>
  <text x="84" y="381" text-anchor="middle" fill="#8b949e" font-size="8">pip/apt install</text>
  <text x="84" y="394" text-anchor="middle" fill="#8b949e" font-size="8">docker pull/build</text>
  <text x="84" y="407" text-anchor="middle" fill="#8b949e" font-size="8">git clone/pull</text>
  <text x="84" y="420" text-anchor="middle" fill="#6e7681" font-size="8">Full internet</text>

  <rect x="155" y="338" width="128" height="90" fill="#21262d" rx="6" stroke="#58a6ff" stroke-width="1"/>
  <text x="219" y="354" text-anchor="middle" fill="#58a6ff" font-size="9" font-weight="bold">repair-beta</text>
  <text x="219" y="368" text-anchor="middle" fill="#8b949e" font-size="8">Config Repair</text>
  <text x="219" y="381" text-anchor="middle" fill="#8b949e" font-size="8">YAML/env fix</text>
  <text x="219" y="394" text-anchor="middle" fill="#8b949e" font-size="8">API key validate</text>
  <text x="219" y="407" text-anchor="middle" fill="#8b949e" font-size="8">LiteLLM routes</text>
  <text x="219" y="420" text-anchor="middle" fill="#6e7681" font-size="8">SSH + SCP</text>

  <rect x="290" y="338" width="150" height="90" fill="#21262d" rx="6" stroke="#a371f7" stroke-width="1"/>
  <text x="365" y="354" text-anchor="middle" fill="#a371f7" font-size="9" font-weight="bold">repair-gamma</text>
  <text x="365" y="368" text-anchor="middle" fill="#8b949e" font-size="8">Service Restore</text>
  <text x="365" y="381" text-anchor="middle" fill="#8b949e" font-size="8">docker restart</text>
  <text x="365" y="394" text-anchor="middle" fill="#8b949e" font-size="8">systemctl restart</text>
  <text x="365" y="407" text-anchor="middle" fill="#8b949e" font-size="8">DB migrations</text>
  <text x="365" y="420" text-anchor="middle" fill="#6e7681" font-size="8">Health re-check</text>

  <!-- REPAIR TOOLS PANEL -->
  <rect x="10" y="450" width="960" height="100" fill="#161b22" rx="8" stroke="#30363d" stroke-width="1"/>
  <text x="490" y="470" text-anchor="middle" fill="#e6edf3" font-size="11" font-weight="bold">Multi-Protocol Repair Access Layer</text>

  <rect x="20" y="480" width="170" height="60" fill="#21262d" rx="6" stroke="#3fb950" stroke-width="1"/>
  <text x="105" y="498" text-anchor="middle" fill="#3fb950" font-size="9" font-weight="bold">SSH Server :2222</text>
  <text x="105" y="513" text-anchor="middle" fill="#8b949e" font-size="8">repair@hermes.davea.tech</text>
  <text x="105" y="527" text-anchor="middle" fill="#8b949e" font-size="8">Full shell · tmux session</text>

  <rect x="200" y="480" width="170" height="60" fill="#21262d" rx="6" stroke="#58a6ff" stroke-width="1"/>
  <text x="285" y="498" text-anchor="middle" fill="#58a6ff" font-size="9" font-weight="bold">SFTP / SCP :2222</text>
  <text x="285" y="513" text-anchor="middle" fill="#8b949e" font-size="8">File transfer during repair</text>
  <text x="285" y="527" text-anchor="middle" fill="#8b949e" font-size="8">Upload patches/configs</text>

  <rect x="380" y="480" width="170" height="60" fill="#21262d" rx="6" stroke="#ffa657" stroke-width="1"/>
  <text x="465" y="498" text-anchor="middle" fill="#ffa657" font-size="9" font-weight="bold">Repair REST API :7862</text>
  <text x="465" y="513" text-anchor="middle" fill="#8b949e" font-size="8">POST /repair/trigger</text>
  <text x="465" y="527" text-anchor="middle" fill="#8b949e" font-size="8">GET /repair/status  (WebSocket)</text>

  <rect x="560" y="480" width="170" height="60" fill="#21262d" rx="6" stroke="#a371f7" stroke-width="1"/>
  <text x="645" y="498" text-anchor="middle" fill="#a371f7" font-size="9" font-weight="bold">Web Terminal :7863</text>
  <text x="645" y="513" text-anchor="middle" fill="#8b949e" font-size="8">ttyd / Wetty in browser</text>
  <text x="645" y="527" text-anchor="middle" fill="#8b949e" font-size="8">Full CLI during safemode</text>

  <rect x="740" y="480" width="220" height="60" fill="#21262d" rx="6" stroke="#30363d" stroke-width="1"/>
  <text x="850" y="498" text-anchor="middle" fill="#e6edf3" font-size="9" font-weight="bold">Internet Access (full)</text>
  <text x="850" y="513" text-anchor="middle" fill="#8b949e" font-size="8">pip install / apt-get / curl</text>
  <text x="850" y="527" text-anchor="middle" fill="#8b949e" font-size="8">GitHub · PyPI · DockerHub</text>

  <!-- SUCCESS → RELOAD -->
  <line x1="490" y1="438" x2="490" y2="460" stroke="#3fb950" stroke-width="1.5"/>
  <rect x="340" y="560" width="300" height="50" fill="#1c2128" rx="8" stroke="#3fb950" stroke-width="2.5"/>
  <text x="490" y="580" text-anchor="middle" fill="#3fb950" font-size="12" font-weight="bold">✓ ALL CHECKS PASS</text>
  <text x="490" y="598" text-anchor="middle" fill="#8b949e" font-size="9">Auto-redirect → hermes.davea.tech (port 7860)</text>

  <line x1="490" y1="550" x2="490" y2="562" stroke="#3fb950" stroke-width="1.5"/>

  <!-- LEARN + PREVENT -->
  <rect x="10" y="560" width="320" height="100" fill="#161b22" rx="8" stroke="#30363d" stroke-width="1"/>
  <text x="170" y="580" text-anchor="middle" fill="#8b949e" font-size="10" font-weight="bold">Learn + Prevent</text>
  <text x="20" y="598" fill="#6e7681" font-size="9">• Log failure pattern to /opt/repair/knowledge.json</text>
  <text x="20" y="613" fill="#6e7681" font-size="9">• Apply preventive patch if same issue &gt;2x</text>
  <text x="20" y="628" fill="#6e7681" font-size="9">• Update boot checks to catch earlier next time</text>
  <text x="20" y="643" fill="#6e7681" font-size="9">• Notify Discord #hermes-alerts channel</text>

  <rect x="650" y="560" width="320" height="100" fill="#161b22" rx="8" stroke="#30363d" stroke-width="1"/>
  <text x="810" y="580" text-anchor="middle" fill="#8b949e" font-size="10" font-weight="bold">Watchdog Daemon</text>
  <text x="660" y="598" fill="#6e7681" font-size="9">• systemd hermes-watchdog.service</text>
  <text x="660" y="613" fill="#6e7681" font-size="9">• Runs every 60s health check</text>
  <text x="660" y="628" fill="#6e7681" font-size="9">• Triggers repair if 2 consecutive fails</text>
  <text x="660" y="643" fill="#6e7681" font-size="9">• Sends SSE events to WebUI repair dashboard</text>
</svg>
```

---

## Boot Integrity Checks — Full List

```svg
<svg viewBox="0 0 980 420" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="980" height="420" fill="#0d1117" rx="12"/>
  <text x="490" y="28" text-anchor="middle" fill="#e6edf3" font-size="14" font-weight="bold">Boot Integrity Check — 28 Validators</text>

  <!-- Col 1 -->
  <rect x="10" y="42" width="290" height="365" fill="#161b22" rx="8" stroke="#3fb950" stroke-width="1.5"/>
  <text x="155" y="62" text-anchor="middle" fill="#3fb950" font-size="10" font-weight="bold">INFRASTRUCTURE</text>
  <text x="20" y="80"  fill="#3fb950" font-size="9">✓ Docker daemon running</text>
  <text x="20" y="96"  fill="#3fb950" font-size="9">✓ open-webui container Up+healthy</text>
  <text x="20" y="112" fill="#3fb950" font-size="9">✓ hermes1-5 containers Up</text>
  <text x="20" y="128" fill="#3fb950" font-size="9">✓ litellm container/service Up</text>
  <text x="20" y="144" fill="#3fb950" font-size="9">✓ Nginx serving :80/:443</text>
  <text x="20" y="160" fill="#3fb950" font-size="9">✓ Redis running (if used)</text>
  <text x="20" y="176" fill="#3fb950" font-size="9">✓ Shiba Memory :18789 responds</text>
  <text x="20" y="192" fill="#3fb950" font-size="9">✓ Agent-Brain API :8080 responds</text>
  <text x="20" y="208" fill="#3fb950" font-size="9">✓ Open WebUI DB not corrupted</text>
  <text x="20" y="224" fill="#3fb950" font-size="9">✓ /opt/litellm/config.yaml valid YAML</text>
  <text x="20" y="240" fill="#ffa657" font-size="9">⚡ Disk free &gt; 2GB on /opt</text>
  <text x="20" y="256" fill="#ffa657" font-size="9">⚡ RAM available &gt; 512MB</text>

  <!-- Col 2 -->
  <rect x="310" y="42" width="290" height="365" fill="#161b22" rx="8" stroke="#ffa657" stroke-width="1.5"/>
  <text x="455" y="62" text-anchor="middle" fill="#ffa657" font-size="10" font-weight="bold">API CONNECTIVITY</text>
  <text x="320" y="80"  fill="#3fb950" font-size="9">✓ MiniMax /v1/models reachable</text>
  <text x="320" y="96"  fill="#3fb950" font-size="9">✓ MiniMax API key valid (200 OK)</text>
  <text x="320" y="112" fill="#3fb950" font-size="9">✓ SiliconFlow API reachable</text>
  <text x="320" y="128" fill="#3fb950" font-size="9">✓ SiliconFlow key valid</text>
  <text x="320" y="144" fill="#3fb950" font-size="9">✓ LiteLLM :4000 /health 200 OK</text>
  <text x="320" y="160" fill="#3fb950" font-size="9">✓ LiteLLM master key set</text>
  <text x="320" y="176" fill="#3fb950" font-size="9">✓ drop_params: false confirmed</text>
  <text x="320" y="192" fill="#ffa657" font-size="9">⚡ SF budget remaining &gt; $3</text>
  <text x="320" y="208" fill="#ffa657" font-size="9">⚡ MiniMax rate limit not exceeded</text>
  <text x="320" y="224" fill="#3fb950" font-size="9">✓ Local GPU endpoint (if configured)</text>
  <text x="320" y="240" fill="#3fb950" font-size="9">✓ ANTHROPIC_BASE_URL = MiniMax</text>
  <text x="320" y="256" fill="#3fb950" font-size="9">✓ No real ANTHROPIC_API_KEY set</text>

  <!-- Col 3 -->
  <rect x="610" y="42" width="360" height="365" fill="#161b22" rx="8" stroke="#a371f7" stroke-width="1.5"/>
  <text x="790" y="62" text-anchor="middle" fill="#a371f7" font-size="10" font-weight="bold">AGENT HEALTH + REPAIR TRIGGERS</text>
  <text x="620" y="80"  fill="#3fb950" font-size="9">✓ hermes1 model = MiniMax-M2.7-highspeed</text>
  <text x="620" y="96"  fill="#3fb950" font-size="9">✓ hermes2-5 models = SiliconFlow models</text>
  <text x="620" y="112" fill="#3fb950" font-size="9">✓ All bots have ANTHROPIC_BASE_URL set</text>
  <text x="620" y="128" fill="#f85149" font-size="9">✗ No claude-* model names anywhere</text>
  <text x="620" y="144" fill="#f85149" font-size="9">✗ No sk-ant-* Anthropic keys</text>
  <text x="620" y="160" fill="#3fb950" font-size="9">✓ Windsurf MCP minimax server enabled</text>
  <text x="620" y="176" fill="#3fb950" font-size="9">✓ Open WebUI has at least 1 model</text>
  <text x="620" y="192" fill="#3fb950" font-size="9">✓ ZeroClaw agents accessible</text>
  <text x="620" y="208" fill="#ffa657" font-size="9">⚡ Last successful chat &lt; 10 min ago</text>
  <line x1="620" y1="220" x2="960" y2="220" stroke="#30363d" stroke-width="0.8"/>
  <text x="790" y="240" text-anchor="middle" fill="#a371f7" font-size="9" font-weight="bold">AUTO-REPAIR TRIGGERS</text>
  <text x="620" y="258" fill="#f85149" font-size="9">❌ Container down → docker restart + verify</text>
  <text x="620" y="274" fill="#f85149" font-size="9">❌ API 401 → re-validate key, check .env</text>
  <text x="620" y="290" fill="#f85149" font-size="9">❌ LiteLLM config YAML invalid → restore backup</text>
  <text x="620" y="306" fill="#f85149" font-size="9">❌ DB corrupted → restore from /opt/backups/</text>
  <text x="620" y="322" fill="#f85149" font-size="9">❌ Wrong model name → patch env + restart</text>
  <text x="620" y="338" fill="#ffa657" font-size="9">⚠ Budget 90% → alert Discord + switch tier</text>
  <text x="620" y="354" fill="#ffa657" font-size="9">⚠ Rate limited → wait + retry with fallback</text>
  <text x="620" y="370" fill="#ffa657" font-size="9">⚠ Disk &lt; 1GB → cleanup /tmp + old logs</text>
  <text x="620" y="390" fill="#6e7681" font-size="8">Legend: ✓ Hard fail=safemode  ⚡ Soft fail=warning  ✗ Forbidden=patch</text>
</svg>
```
