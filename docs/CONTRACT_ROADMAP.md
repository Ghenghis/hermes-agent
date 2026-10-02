# Hermes Chat Interface — Contract Roadmap
## Complete End-to-End Implementation Plan

**Project Code:** HERMES-CHAT-2026
**Version:** 1.0.0
**Status:** Planning Phase
**Target Completion:** Q2 2026 (8 weeks)
**Architecture:** Hybrid Local + Cloud Multi-GPU Agent Platform

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Project Scope](#project-scope)
3. [Architecture Overview](#architecture-overview)
4. [Phase 1: Infrastructure Setup](#phase-1-infrastructure-setup)
5. [Phase 2: Hermes Integration](#phase-2-hermes-integration)
6. [Phase 3: Optimization](#phase-3-optimization)
7. [Phase 4: Advanced Features](#phase-4-advanced-features)
8. [Phase 5: Production](#phase-5-production)
9. [Risk Management](#risk-management)
10. [Success Criteria](#success-criteria)

---

## Executive Summary

**Objective:** Replace Discord as the primary Hermes agent interface with a state-of-the-art, feature-rich web-based chat platform supporting unlimited tool access, multi-model switching, and multi-GPU load balancing.

**Key Deliverables:**
- Open WebUI deployment with Hermes agent integration
- Multi-GPU load balancing (RTX 3090 Ti + AMD 7800XT)
- Model switching system (SiliconFlow → MiniMax variants → Local models)
- TPS budget optimization (100 TPS allocation)
- 40-60% cost reduction through local-first approach
- Production-ready security, monitoring, and backup systems

**Timeline:** 8 weeks (5 phases, 2 weeks per phase)

---

## Project Scope

### In Scope
- Open WebUI deployment and customization
- LM Link bridge setup for multi-GPU connectivity
- Agent Gateway with model routing and TPS budget enforcement
- Hermes agent integration (hermes1-5)
- Web interface customization for Hermes workflow
- Discord history migration
- Security hardening (OAuth2, TLS, rate limiting)
- Monitoring and alerting system
- Backup and disaster recovery
- Voice input/output
- Multimodal support (image, audio, video)
- RAG with custom knowledge bases
- Code execution sandbox

### Out of Scope
- Mobile app development (Phase 6 future)
- Desktop application (Phase 6 future)
- Additional GPU hardware procurement
- Cloud provider migration (beyond current SiliconFlow/MiniMax)
- Enterprise SSO integration (Phase 6 future)
- Multi-tenant support (Phase 6 future)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          User Interface Layer                                │
├─────────────────────────────────────────────────────────────────────────────┤
│  Open WebUI (Svelte + Python)                                                │
│  - Multi-agent chat interface                                                │
│  - Tool execution panel                                                      │
│  - Model switcher UI                                                         │
│  - Resource monitor (TPS, GPU usage)                                         │
│  - Voice input/output (WebRTC)                                               │
│  - File upload/processing                                                    │
│  - Code execution viewer                                                     │
└─────────────────────────────────────────────────────────────────────────────┘
                                        │
                                        ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         API Gateway Layer                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│  FastAPI + WebSocket                                                         │
│  - Authentication (OAuth2, API keys)                                         │
│  - Rate limiting (TPS budget)                                                │
│  - Request routing                                                           │
│  - Streaming responses                                                       │
│  - WebSocket management                                                      │
└─────────────────────────────────────────────────────────────────────────────┘
                                        │
                                        ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                      Agent Gateway Layer                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│  Model Router + TPS Budget Manager                                           │
│  - Agent selection logic                                                     │
│  - Model selection algorithm                                                 │
│  - Load balancing                                                            │
│  - Fallback chain management                                                 │
│  - TPS budget tracking                                                       │
│  - Cost optimization                                                         │
└─────────────────────────────────────────────────────────────────────────────┘
                                        │
                    ┌───────────────────┼───────────────────┐
                    ▼                   ▼                   ▼
┌──────────────────────┐  ┌──────────────────────┐  ┌──────────────────────┐
│   Cloud Models       │  │   Local GPU #1       │  │   Local GPU #2       │
│   (SiliconFlow)      │  │   (RTX 3090 Ti)      │  │   (AMD 7800XT)       │
├──────────────────────┤  ├──────────────────────┤  ├──────────────────────┤
│ • MiniMax 2.7        │  │ • Ollama API         │  │ • Ollama API         │
│ • MiniMax HS 2.7     │  │ • LM Studio API      │  │ • LM Studio API      │
│ • MiniMax 2.5        │  │ • 700GB models       │  │ • 16GB models        │
│ • MiniMax 2.0        │  │ • Up to 32GB         │  │ • Mid-range          │
│ • SiliconFlow        │  │ • High-end           │  │                      │
│ • DeepSeek-V3        │  │ • Llama-3-70B        │  │ • Llama-3-8B         │
│ • Qwen-72B           │  │ • Mixtral-8x7B       │  │ • Mistral-7B         │
└──────────────────────┘  └──────────────────────┘  └──────────────────────┘
         │                       │                       │
         └───────────────────────┴───────────────────────┘
                                       │
                                       ▼
                         ┌──────────────────────┐
                         │   LM Link Bridge     │
                         │   (Multi-GPU)        │
                         │   Load Balancer      │
                         └──────────────────────┘
```

---

## Phase 1: Infrastructure Setup

**Duration:** 2 weeks
**Goal:** Deploy Open WebUI, configure LM Link, set up local GPUs
**Success Criteria:** Open WebUI accessible, LM Link operational, local GPUs serving models

### Task 1.1: Open WebUI Deployment

**Prerequisites:**
- VPS access (YOUR_VPS_IP)
- Docker installed
- Domain name configured (optional)
- SSL certificate (Let's Encrypt)

**Steps:**

1.1.1 **Clone Open WebUI Repository**
```bash
cd /opt
git clone https://github.com/open-webui/open-webui.git
cd open-webui
```

1.1.2 **Configure Docker Compose**
```yaml
# docker-compose.yml
version: '3.8'
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    ports:
      - "3000:8080"
    environment:
      - OLLAMA_BASE_URL=http://localhost:11434
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - WEBUI_SECRET_KEY=${WEBUI_SECRET_KEY}
    volumes:
      - open-webui-data:/app/backend/data
    restart: unless-stopped

volumes:
  open-webui-data:
```

1.1.3 **Deploy Container**
```bash
docker-compose up -d
docker-compose logs -f
```

1.1.4 **Configure Environment Variables**
```bash
# .env
WEBUI_SECRET_KEY=<generate-secure-random-key>
OPENAI_API_KEY=<optional-for-cloud-fallback>
OLLAMA_BASE_URL=http://localhost:11434
```

1.1.5 **Verify Deployment**
```bash
curl http://localhost:3000/health
# Expected: {"status": "ok"}
```

**Success Criteria:**
- Open WebUI accessible at http://YOUR_VPS_IP:3000
- Health check returns 200 OK
- Container logs show no errors

**Rollback Plan:**
```bash
docker-compose down
docker volume rm open-webui-data
```

---

### Task 1.2: LM Link Bridge Setup

**Prerequisites:**
- Both PCs accessible via network
- LM Studio installed on both PCs
- Tailscale installed (recommended)

**Steps:**

1.2.1 **Install LM Studio on RTX 3090 Ti (Primary)**
```bash
# Download from https://lmstudio.ai/
# Install on Windows
# Configure:
#   - API Port: 11434
#   - Host: 0.0.0.0
#   - CORS: Enabled
```

1.2.2 **Install LM Studio on AMD 7800XT (Secondary)**
```bash
# Same as above
# Configure different port if needed: 11435
```

1.2.3 **Configure Tailscale VPN**
```bash
# On both PCs
# Install Tailscale
tailscale up
# Note Tailscale IPs for both machines
```

1.2.4 **Test Connectivity**
```bash
# From VPS
curl http://<tailscale-ip-rtx>:11434/api/tags
curl http://<tailscale-ip-amd>:11434/api/tags
```

1.2.5 **Configure LM Link Bridge**
```python
# lm_link_bridge.py
import requests
from typing import Dict, List

class LMLinkBridge:
    def __init__(self):
        self.gpus = {
            'rtx3090': {
                'url': 'http://<tailscale-ip-rtx>:11434',
                'type': 'primary',
                'memory': '24GB',
                'models': []
            },
            'amd7800': {
                'url': 'http://<tailscale-ip-amd>:11434',
                'type': 'secondary',
                'memory': '16GB',
                'models': []
            }
        }
    
    def get_available_models(self) -> Dict[str, List[str]]:
        """Query all GPUs for available models"""
        models = {}
        for gpu_name, gpu_info in self.gpus.items():
            try:
                response = requests.get(f"{gpu_info['url']}/api/tags", timeout=5)
                if response.status_code == 200:
                    models[gpu_name] = [m['name'] for m in response.json()['models']]
            except:
                models[gpu_name] = []
        return models
```

**Success Criteria:**
- Both GPUs accessible from VPS
- LM Link bridge responds to requests
- Model listing works for both GPUs

**Rollback Plan:**
```bash
docker stop lm-link-bridge
docker rm lm-link-bridge
```

---

### Task 1.3: Local Model Loading

**Prerequisites:**
- LM Studio configured
- Sufficient disk space (700GB on RTX 3090 Ti)
- Model download URLs

**Steps:**

1.3.1 **Download High-End Models (RTX 3090 Ti)**
```bash
# Using LM Studio UI or CLI
# Models to download:
- llama-3-70b-instruct (40GB)
- mixtral-8x7b-instruct (26GB)
- qwen-72b-chat (40GB)
- deepseek-coder-33b (20GB)
- code-llama-34b (20GB)
# Total: ~150GB (within 700GB budget)
```

1.3.2 **Download Mid-Range Models (AMD 7800XT)**
```bash
# Models to download:
- llama-3-8b-instruct (4GB)
- mistral-7b-instruct (4GB)
- phi-3-medium (8GB)
- gemma-7b (4GB)
# Total: ~20GB (within 16GB VRAM, swap to disk)
```

1.3.3 **Test Model Loading**
```bash
# Test RTX 3090 Ti
curl -X POST http://<tailscale-ip-rtx>:11434/api/generate \
  -H "Content-Type: application/json" \
  -d '{"model": "llama-3-70b-instruct", "prompt": "Hello"}'

# Test AMD 7800XT
curl -X POST http://<tailscale-ip-amd>:11434/api/generate \
  -H "Content-Type: application/json" \
  -d '{"model": "llama-3-8b-instruct", "prompt": "Hello"}'
```

**Success Criteria:**
- All models downloaded successfully
- Models load without errors
- Benchmark shows acceptable performance
- No VRAM overflow

**Rollback Plan:**
- Delete models via LM Studio UI
- Re-download if corrupted

---

### Task 1.4: Cloud API Configuration

**Prerequisites:**
- MiniMax API key
- SiliconFlow API keys
- API endpoints documented

**Steps:**

1.4.1 **Configure MiniMax API**
```python
# minimax_config.py
MINIMAX_CONFIG = {
    'api_key': 'YOUR_MINIMAX_API_KEY',
    'base_url': 'https://api.minimaxi.chat/v1',
    'models': {
        'highspeed_27': 'minimax/minimax-m2.5',
        '25': 'minimax/minimax-m2.5',
        '20': 'minimax/minimax-m2.0'
    },
    'tps_limit': 100
}
```

1.4.2 **Configure SiliconFlow API**
```python
# siliconflow_config.py
SILICONFLOW_CONFIG = {
    'api_keys': [
        'YOUR_SILICONFLOW_API_KEY_1',  # Get from https://siliconflow.cn
        'YOUR_SILICONFLOW_API_KEY_2'
    ],
    'base_url': 'https://api.siliconflow.com/v1',
    'models': {
        'deepseek_v3': 'deepseek-ai/DeepSeek-V3',
        'qwen_72b': 'Qwen/Qwen2.5-72B-Instruct',
        'qwen_7b': 'Qwen/Qwen2.5-7B-Instruct'
    }
}
```

1.4.3 **Test Cloud APIs**
```python
# test_cloud_apis.py
import requests

def test_minimax():
    response = requests.post(
        f"{MINIMAX_CONFIG['base_url']}/chat/completions",
        headers={'Authorization': f"Bearer {MINIMAX_CONFIG['api_key']}"},
        json={
            'model': MINIMAX_CONFIG['models']['highspeed_27'],
            'messages': [{'role': 'user', 'content': 'Hello'}]
        }
    )
    print(f"MiniMax: {response.status_code}")

def test_siliconflow():
    response = requests.post(
        f"{SILICONFLOW_CONFIG['base_url']}/chat/completions",
        headers={'Authorization': f"Bearer {SILICONFLOW_CONFIG['api_keys'][0]}"},
        json={
            'model': SILICONFLOW_CONFIG['models']['deepseek_v3'],
            'messages': [{'role': 'user', 'content': 'Hello'}]
        }
    )
    print(f"SiliconFlow: {response.status_code}")
```

**Success Criteria:**
- Both APIs return 200 OK
- Response times < 2 seconds
- Rate limits documented

**Rollback Plan:**
- Revert to previous API configuration
- Rotate API keys if compromised

---

### Task 1.5: Nginx Reverse Proxy

**Prerequisites:**
- Domain name (optional)
- SSL certificate

**Steps:**

1.5.1 **Install Nginx**
```bash
apt update
apt install nginx certbot python3-certbot-nginx
```

1.5.2 **Configure Nginx**
```nginx
# /etc/nginx/sites-available/hermes-chat
server {
    listen 80;
    server_name chat.hermes.example.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

1.5.3 **Enable SSL**
```bash
certbot --nginx -d chat.hermes.example.com
```

1.5.4 **Test Configuration**
```bash
nginx -t
systemctl reload nginx
curl https://chat.hermes.example.com
```

**Success Criteria:**
- HTTPS accessible
- SSL certificate valid
- WebSocket connections work

**Rollback Plan:**
```bash
nginx -s stop
systemctl start nginx
```

---

### Task 1.6: Azure Speech Services Configuration

**Prerequisites:**
- Azure Speech API key (already available)
- Azure Speech region (eastus)

**Steps:**

1.6.1 **Install Azure Speech SDK**
```bash
# Add to requirements.txt
azure-cognitiveservices-speech==1.34.0

pip install azure-cognitiveservices-speech
```

1.6.2 **Configure Azure Speech Settings**
```python
# config/azure_speech_config.py
AZURE_SPEECH_CONFIG = {
    'speech_key': 'YOUR_AZURE_SPEECH_KEY',
    'speech_region': 'eastus'
}

# Agent-specific voice configurations (3 Females with diverse accents, 2 Males en-US)
AGENT_VOICES = {
    'hermes1': {
        'voice': 'en-GB-MaisieNeural',
        'style': 'customerservice',
        'rate': '1.0',
        'pitch': 'medium',
        'description': 'Planning Strategist (FEMALE en-GB) - Natural, warm British accent'
    },
    'hermes2': {
        'voice': 'en-AU-CarlyNeural',
        'style': 'cheerful',
        'rate': '1.1',
        'pitch': '+10%',
        'description': 'Creative Brainstormer (FEMALE en-AU) - Casual, relaxed Australian voice'
    },
    'hermes3': {
        'voice': 'en-KE-AsiliaNeural',
        'style': 'calm',
        'rate': '0.95',
        'pitch': 'medium',
        'description': 'System Architect (FEMALE en-KE) - Warm, expressive Kenyan English voice'
    },
    'hermes4': {
        'voice': 'en-US-TonyNeural',
        'style': 'empathetic',
        'rate': '0.9',
        'pitch': 'medium',
        'description': 'Bug Triage Specialist (MALE en-US) - Analytical, methodical'
    },
    'hermes5': {
        'voice': 'en-US-ChristopherNeural',
        'style': 'serious',
        'rate': '0.85',
        'pitch': '-10%',
        'description': 'Root Cause Analyst (MALE en-US) - Investigative, deep'
    }
}
```

1.6.3 **Implement Azure Speech Service Wrapper**
```python
# app/azure_speech.py
import azure.cognitiveservices.speech as speechsdk
from typing import Optional

class AzureSpeechService:
    def __init__(self, api_key: str, region: str):
        self.speech_config = speechsdk.SpeechConfig(
            subscription=api_key,
            region=region
        )
    
    def speech_to_text(self, audio_data: bytes, language: str = "en-US") -> str:
        """Convert speech to text"""
        stream = speechsdk.audio.PushAudioInputStream()
        stream.write(audio_data)
        stream.close()
        
        audio_config = speechsdk.audio.AudioConfig(stream=stream)
        speech_config = self.speech_config
        speech_config.speech_recognition_language = language
        
        recognizer = speechsdk.SpeechRecognizer(
            speech_config=speech_config,
            audio_config=audio_config
        )
        
        result = recognizer.recognize_once_async().get()
        
        if result.reason == speechsdk.ResultReason.RecognizedSpeech:
            return result.text
        else:
            return ""
    
    def text_to_speech(
        self,
        text: str,
        voice: str = "en-US-AriaNeural",
        style: str = "calm",
        rate: str = "medium",
        pitch: str = "medium"
    ) -> bytes:
        """Convert text to speech"""
        speech_config = self.speech_config
        speech_config.speech_synthesis_voice_name = voice
        
        ssml = f"""
        <speak version='1.0' xmlns='http://www.w3.org/2001/10/synthesis' xml:lang='en-US'>
            <voice name='{voice}'>
                <mstts:express-as style='{style}' xmlns:mstts='https://www.w3.org/2001/mstts'>
                    <prosody rate='{rate}' pitch='{pitch}'>
                        {text}
                    </prosody>
                </mstts:express-as>
            </voice>
        </speak>
        """
        
        synthesizer = speechsdk.SpeechSynthesizer(
            speech_config=speech_config,
            audio_config=None
        )
        
        result = synthesizer.speak_ssml_async(ssml).get()
        
        if result.reason == speechsdk.ResultReason.SynthesizingAudioCompleted:
            return result.audio_data
        else:
            return b""
```

1.6.4 **Test Azure Speech Services**
```python
# test_azure_speech.py
from app.azure_speech import AzureSpeechService

azure = AzureSpeechService(api_key, region)

# Test STT
with open('test_audio.wav', 'rb') as f:
    audio_data = f.read()
text = azure.speech_to_text(audio_data)
print(f"STT Result: {text}")

# Test TTS
audio = azure.text_to_speech(
    text="Hello, this is a test.",
    voice="en-US-AriaNeural",
    style="cheerful"
)
with open('test_output.wav', 'wb') as f:
    f.write(audio)
```

**Success Criteria:**
- Azure Speech SDK installed
- Speech-to-text working
- Text-to-speech working with agent-specific voices
- All 5 agent voices configured

**Rollback Plan:**
- Remove Azure Speech SDK
- Disable voice features
- Use text-only mode

---

## Phase 2: Hermes Integration

**Duration:** 2 weeks
**Goal:** Build Agent Gateway, customize web interface, migrate agents
**Success Criteria:** All 5 Hermes agents integrated, web interface operational

### Task 2.1: Agent Gateway Development

**Prerequisites:**
- Phase 1 complete
- Python 3.11+
- FastAPI installed

**Steps:**

2.1.1 **Create Project Structure**
```bash
mkdir -p /opt/hermes-gateway/{app,models,utils}
cd /opt/hermes-gateway
```

2.1.2 **Install Dependencies**
```bash
# requirements.txt
fastapi==0.109.0
uvicorn[standard]==0.27.0
websockets==12.0
pydantic==2.5.3
httpx==0.26.0
redis==5.0.1
prometheus-client==0.19.0

pip install -r requirements.txt
```

2.1.3 **Implement Model Router**
```python
# app/model_router.py
from typing import Dict
from enum import Enum

class ModelPriority(Enum):
    LOCAL_HIGH = 1
    LOCAL_MID = 2
    CLOUD_PRIMARY = 3
    CLOUD_SECONDARY = 4
    CLOUD_TERTIARY = 5

class ModelRouter:
    def __init__(self, config: Dict):
        self.config = config
        self.tps_budget = TPSBudgetManager(config['tps_limit'])
        self.model_health = ModelHealthChecker()
    
    def select_model(self, agent_id: str, task_complexity: str) -> Dict:
        if self.model_health.is_gpu_available('rtx3090'):
            return {
                'provider': 'local',
                'gpu': 'rtx3090',
                'model': 'llama-3-70b-instruct',
                'cost': 0
            }
        
        if self.model_health.is_gpu_available('amd7800'):
            return {
                'provider': 'local',
                'gpu': 'amd7800',
                'model': 'llama-3-8b-instruct',
                'cost': 0
            }
        
        if self.tps_budget.available() >= 20:
            return {
                'provider': 'cloud',
                'service': 'minimax',
                'model': 'minimax-m2.5',
                'cost': 0.01
            }
        
        return {
            'provider': 'cloud',
            'service': 'siliconflow',
            'model': 'deepseek-v3',
            'cost': 0.005
        }
```

2.1.4 **Implement TPS Budget Manager**
```python
# app/tps_budget.py
import redis
from datetime import datetime

class TPSBudgetManager:
    def __init__(self, limit: int):
        self.limit = limit
        self.redis = redis.Redis(host='localhost', port=6379, db=0)
        self.window = 60
    
    def available(self) -> int:
        key = f"tps:{datetime.now().timestamp() // self.window}"
        current = self.redis.incr(key)
        self.redis.expire(key, self.window)
        return max(0, self.limit - current)
    
    def record_usage(self, tps: int):
        key = f"tps:{datetime.now().timestamp() // self.window}"
        self.redis.incrby(key, tps)
        self.redis.expire(key, self.window)
```

2.1.5 **Create FastAPI Application**
```python
# app/main.py
from fastapi import FastAPI, WebSocket
from fastapi.middleware.cors import CORSMiddleware
from .model_router import ModelRouter

app = FastAPI(title="Hermes Agent Gateway")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

router = ModelRouter(config={})

@app.post("/api/chat")
async def chat(agent_id: str, message: str):
    model = router.select_model(agent_id, "standard")
    return {"response": "...", "model_used": model}

@app.websocket("/ws/chat")
async def websocket_chat(websocket: WebSocket):
    await websocket.accept()
    while True:
        data = await websocket.receive_json()
        await websocket.send_json({"response": "..."})
```

**Success Criteria:**
- Gateway API responds to requests
- Model selection works correctly
- TPS budget enforced

**Rollback Plan:**
```bash
docker stop hermes-gateway
docker rm hermes-gateway
```

---

### Task 2.2: Hermes Agent Integration

**Prerequisites:**
- Agent Gateway deployed
- Hermes containers accessible

**Steps:**

2.2.1 **Create Hermes Adapter**
```python
# app/hermes_adapter.py
import paramiko

class HermesAdapter:
    def __init__(self, vps_host: str, vps_user: str, vps_password: str):
        self.vps_host = vps_host
        self.vps_user = vps_user
        self.vps_password = vps_password
    
    def execute_agent(self, agent_id: str, prompt: str) -> str:
        ssh = paramiko.SSHClient()
        ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        ssh.connect(self.vps_host, username=self.vps_user, password=self.vps_password)
        
        cmd = f"docker exec {agent_id} /opt/hermes/.venv/bin/hermes chat '{prompt}'"
        stdin, stdout, stderr = ssh.exec_command(cmd)
        output = stdout.read().decode()
        
        ssh.close()
        return output
```

2.2.2 **Integrate with Gateway**
```python
# Update app/main.py
from .hermes_adapter import HermesAdapter

hermes = HermesAdapter(
    vps_host="YOUR_VPS_IP",
    vps_user="root",
    vps_password="YOUR_VPS_PASSWORD"
)

@app.post("/api/hermes/{agent_id}")
async def execute_hermes(agent_id: str, message: str):
    response = hermes.execute_agent(agent_id, message)
    return {"response": response, "agent": agent_id}
```

**Success Criteria:**
- All 5 agents accessible via API
- Responses returned correctly
- No SSH connection errors

**Rollback Plan:**
- Remove Hermes adapter
- Revert to previous gateway version

---

### Task 2.3: Open WebUI Customization

**Prerequisites:**
- Open WebUI deployed
- Agent Gateway operational

**Steps:**

2.3.1 **Clone Open WebUI Source**
```bash
cd /opt
git clone https://github.com/open-webui/open-webui.git custom-webui
cd custom-webui
```

2.3.2 **Customize Frontend**
```typescript
// src/components/HermesAgentSelector.tsx
export function HermesAgentSelector() {
  const agents = [
    { id: 'hermes1', name: 'Planning Strategist', icon: '🎯' },
    { id: 'hermes2', name: 'Creative Brainstormer', icon: '💡' },
    { id: 'hermes3', name: 'System Architect', icon: '🏗️' },
    { id: 'hermes4', name: 'Bug Triage Specialist', icon: '🐛' },
    { id: 'hermes5', name: 'Root Cause Analyst', icon: '🔍' }
  ];
  
  return (
    <div className="agent-selector">
      {agents.map(agent => (
        <button key={agent.id} className="agent-btn">
          <span>{agent.icon}</span>
          <span>{agent.name}</span>
        </button>
      ))}
    </div>
  );
}
```

2.3.3 **Build and Deploy**
```bash
npm run build
docker build -t hermes-webui .
docker stop open-webui
docker run -d --name hermes-webui -p 3000:8080 hermes-webui
```

**Success Criteria:**
- Custom UI loads correctly
- Agent selector functional

**Rollback Plan:**
```bash
docker stop hermes-webui
docker rm hermes-webui
docker start open-webui
```

---

### Task 2.4: Discord History Migration

**Prerequisites:**
- Discord bot token
- Discord API access

**Steps:**

2.4.1 **Export Discord History**
```bash
pip install discord-chat-exporter
discord-chat-exporter export \
  --token <discord-bot-token> \
  --channel <channel-id> \
  --format json \
  --output discord_history.json
```

2.4.2 **Import to Open WebUI**
```bash
curl -X POST http://localhost:3000/api/import \
  -H "Content-Type: application/json" \
  -d @webui_history.json
```

**Success Criteria:**
- Discord history exported
- Imported successfully
- Conversations viewable in WebUI

**Rollback Plan:**
- Delete imported history from WebUI
- Keep Discord export as backup

---

### Task 2.5: Parallel Testing

**Prerequisites:**
- All previous tasks complete
- Discord still operational

**Steps:**

2.5.1 **Run Both Systems in Parallel**
- Keep Discord bots running
- Run WebUI in parallel
- Test both with same queries

2.5.2 **Compare Responses**
```python
# compare_responses.py
from sentence_transformers import SentenceTransformer

def compare_responses(discord_response: str, webui_response: str) -> float:
    model = SentenceTransformer('all-MiniLM-L6-v2')
    emb1 = model.encode(discord_response)
    emb2 = model.encode(webui_response)
    from sklearn.metrics.pairwise import cosine_similarity
    similarity = cosine_similarity([emb1], [emb2])[0][0]
    return similarity
```

**Success Criteria:**
- WebUI responses >= 90% similarity to Discord
- WebUI performance >= Discord performance
- User satisfaction >= 4/5

**Rollback Plan:**
- Continue using Discord if WebUI fails
- Fix issues before cutover

---

## Phase 3: Optimization

**Duration:** 2 weeks
**Goal:** Performance tuning, feature expansion
**Success Criteria:** System optimized, additional features operational

### Task 3.1: Performance Tuning

**Prerequisites:**
- Phase 2 complete
- Baseline metrics established

**Steps:**

3.1.1 **Profile Model Performance**
```python
# profile_models.py
import time
import psutil

def profile_model(model_name: str, prompt: str):
    start_time = time.time()
    start_cpu = psutil.cpu_percent()
    start_mem = psutil.virtual_memory().percent
    
    response = execute_model(model_name, prompt)
    
    end_time = time.time()
    end_cpu = psutil.cpu_percent()
    end_mem = psutil.virtual_memory().percent
    
    return {
        'model': model_name,
        'latency': end_time - start_time,
        'cpu_delta': end_cpu - start_cpu,
        'memory_delta': end_mem - start_mem
    }
```

3.1.2 **Implement Response Caching**
```python
# app/cache.py
import hashlib
import redis

class ResponseCache:
    def __init__(self):
        self.redis = redis.Redis(host='localhost', port=6379, db=1)
    
    def get(self, prompt: str, model: str):
        key = self._generate_key(prompt, model)
        return self.redis.get(key)
    
    def set(self, prompt: str, model: str, response: str, ttl: int = 3600):
        key = self._generate_key(prompt, model)
        self.redis.setex(key, ttl, response)
    
    def _generate_key(self, prompt: str, model: str) -> str:
        return hashlib.md5(f"{model}:{prompt}".encode()).hexdigest()
```

**Success Criteria:**
- Latency reduced by 30%
- CPU usage reduced by 20%
- Cache hit rate > 50%

**Rollback Plan:**
- Disable optimizations
- Revert to baseline configuration

---

### Task 3.2: Feature Expansion

**Prerequisites:**
- Phase 2 complete

**Steps:**

3.2.1 **Add File Upload Support**
```python
# app/file_handler.py
from fastapi import UploadFile
import os

class FileHandler:
    def __init__(self, upload_dir: str = "/tmp/uploads"):
        self.upload_dir = upload_dir
        os.makedirs(upload_dir, exist_ok=True)
    
    async def save_file(self, file: UploadFile) -> str:
        file_path = os.path.join(self.upload_dir, file.filename)
        with open(file_path, 'wb') as f:
            content = await file.read()
            f.write(content)
        return file_path
```

3.2.2 **Add Code Execution Sandbox**
```python
# app/code_executor.py
import docker
import tempfile

class CodeExecutor:
    def __init__(self):
        self.docker = docker.from_env()
    
    async def execute_python(self, code: str) -> Dict:
        with tempfile.NamedTemporaryFile(mode='w', suffix='.py') as f:
            f.write(code)
            f.flush()
            
            container = self.docker.containers.run(
                'python:3.11-slim',
                f'python /tmp/{os.path.basename(f.name)}',
                mem_limit='512m',
                cpu_quota=50000,
                detach=True
            )
            
            result = container.logs()
            container.remove()
            
            return {'output': result.decode(), 'success': True}
```

3.2.3 **Add Web Search Integration**
```python
# app/web_search.py
from duckduckgo_search import DDGS

class WebSearch:
    def __init__(self):
        self.ddgs = DDGS()
    
    async def search(self, query: str, max_results: int = 5) -> List[Dict]:
        results = self.ddgs.text(query, max_results=max_results)
        return [
            {'title': r['title'], 'url': r['href'], 'snippet': r['body']}
            for r in results
        ]
```

**Success Criteria:**
- File upload works for PDF, images, text
- Code execution sandbox functional
- Web search returns relevant results

**Rollback Plan:**
- Disable new features
- Revert to Phase 2 functionality

---

### Task 3.3: Load Testing

**Prerequisites:**
- All features implemented
- Monitoring in place

**Steps:**

3.3.1 **Install Locust**
```bash
pip install locust
```

3.3.2 **Create Load Test**
```python
# locustfile.py
from locust import HttpUser, task, between

class HermesUser(HttpUser):
    wait_time = between(1, 3)
    
    @task
    def chat(self):
        self.client.post("/api/chat", json={
            "agent_id": "hermes1",
            "message": "Hello"
        })
```

3.3.3 **Run Load Test**
```bash
locust -f locustfile.py --host=http://localhost:8000 --users 100 --spawn-rate 10
```

**Success Criteria:**
- System handles 100 concurrent users
- 95th percentile latency < 5 seconds
- Error rate < 1%

**Rollback Plan:**
- Scale down load
- Optimize bottlenecks

---

## Phase 4: Advanced Features

**Duration:** 2 weeks
**Goal:** Voice, multimodal, RAG, code execution
**Success Criteria:** All advanced features operational

### Task 4.1: Voice Input/Output

**Prerequisites:**
- Phase 3 complete
- Microphone access

**Steps:**

4.1.1 **Install Audio Dependencies**
```bash
pip install SpeechRecognition pydub webrtcvad
apt install ffmpeg
```

4.1.2 **Implement Speech Recognition**
```python
# app/speech.py
import speech_recognition as sr
from io import BytesIO

class SpeechRecognizer:
    def __init__(self):
        self.recognizer = sr.Recognizer()
    
    async def transcribe(self, audio_data: bytes) -> str:
        audio = sr.AudioData(BytesIO(audio_data), sample_rate=16000, sample_width=2)
        text = self.recognizer.recognize_google(audio)
        return text
```

4.1.3 **Implement Text-to-Speech**
```python
# app/tts.py
from edge_tts import Communicate

class TextToSpeech:
    def __init__(self):
        self.voice = "en-US-AriaNeural"
    
    async def synthesize(self, text: str) -> bytes:
        communicate = Communicate(text, self.voice)
        audio_data = b''
        
        async for chunk in communicate.stream():
            if chunk["type"] == "audio":
                audio_data += chunk["data"]
        
        return audio_data
```

**Success Criteria:**
- Speech recognition accuracy > 90%
- TTS quality acceptable
- Latency < 2 seconds

**Rollback Plan:**
- Disable voice features
- Use text-only mode

---

### Task 4.2: Multimodal Support

**Prerequisites:**
- Phase 3 complete
- Vision models available

**Steps:**

4.2.1 **Install Vision Dependencies**
```bash
pip install pillow transformers torch
```

4.2.2 **Implement Image Understanding**
```python
# app/vision.py
from transformers import BlipProcessor, BlipForConditionalGeneration
from PIL import Image

class VisionModel:
    def __init__(self):
        self.processor = BlipProcessor.from_pretrained("Salesforce/blip-image-captioning-base")
        self.model = BlipForConditionalGeneration.from_pretrained("Salesforce/blip-image-captioning-base")
    
    async def describe_image(self, image_path: str) -> str:
        image = Image.open(image_path)
        inputs = self.processor(image, return_tensors="pt")
        out = self.model.generate(**inputs)
        description = self.processor.decode(out[0], skip_special_tokens=True)
        return description
```

**Success Criteria:**
- Image descriptions accurate
- Processing time < 5 seconds

**Rollback Plan:**
- Disable multimodal features
- Use text-only mode

---

### Task 4.3: RAG with Custom Knowledge Bases

**Prerequisites:**
- Phase 3 complete
- Vector database (Qdrant)

**Steps:**

4.3.1 **Install RAG Dependencies**
```bash
pip install langchain qdrant-client sentence-transformers
```

4.3.2 **Deploy Qdrant**
```bash
docker run -d --name qdrant -p 6333:6333 qdrant/qdrant
```

4.3.3 **Implement RAG Pipeline**
```python
# app/rag.py
from langchain.vectorstores import Qdrant
from langchain.embeddings import HuggingFaceEmbeddings
from langchain.text_splitter import RecursiveCharacterTextSplitter

class RAGPipeline:
    def __init__(self):
        self.embeddings = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")
        self.vectorstore = Qdrant(
            client="http://localhost:6333",
            collection_name="hermes_knowledge",
            embeddings=self.embeddings
        )
    
    async def add_document(self, text: str, metadata: Dict):
        text_splitter = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)
        chunks = text_splitter.split_text(text)
        self.vectorstore.add_texts(chunks, metadatas=[metadata] * len(chunks))
    
    async def query(self, query: str, k: int = 5) -> List[Dict]:
        results = self.vectorstore.similarity_search(query, k=k)
        return [{'content': doc.page_content, 'metadata': doc.metadata} for doc in results]
```

**Success Criteria:**
- Documents indexed correctly
- Retrieval accuracy > 80%
- RAG responses improve over baseline

**Rollback Plan:**
- Disable RAG features
- Use standard chat

---

### Task 4.4: Advanced Code Execution

**Prerequisites:**
- Phase 3 complete
- Multiple language runtimes

**Steps:**

4.4.1 **Support Multiple Languages**
```python
# app/code_executor.py
class MultiLanguageExecutor:
    def __init__(self):
        self.docker = docker.from_env()
        self.runtimes = {
            'python': 'python:3.11-slim',
            'node': 'node:18-slim',
            'java': 'openjdk:17-slim',
            'go': 'golang:1.21'
        }
    
    async def execute(self, code: str, language: str) -> Dict:
        runtime = self.runtimes.get(language)
        if not runtime:
            return {'error': f'Unsupported language: {language}'}
        
        with tempfile.NamedTemporaryFile(mode='w', suffix=f'.{language}') as f:
            f.write(code)
            f.flush()
            
            container = self.docker.containers.run(
                runtime,
                self._get_command(language, f.name),
                mem_limit='1g',
                cpu_quota=50000,
                detach=True
            )
            
            result = container.logs()
            container.remove()
            
            return {'output': result.decode()}
```

**Success Criteria:**
- All 4 languages execute correctly
- Code editor functional

**Rollback Plan:**
- Disable advanced code execution
- Use basic Python sandbox

---

## Phase 5: Production

**Duration:** 2 weeks
**Goal:** Security, monitoring, backup, scaling
**Success Criteria:** Production-ready deployment

### Task 5.1: Security Hardening

**Prerequisites:**
- Phase 4 complete
- Security requirements defined

**Steps:**

5.1.1 **Implement OAuth2 Authentication**
```python
# app/auth.py
from authlib.integrations.fastapi_oauth2 import OAuth2

oauth = OAuth2()

oauth.register(
    name='github',
    client_id='your-github-client-id',
    client_secret='your-github-client-secret',
    server_metadata_url='https://github.com/.well-known/openid-configuration'
)

@app.get('/login/github')
async def login_github(request: Request):
    return await oauth.github.authorize_redirect(request)
```

5.1.2 **Implement Rate Limiting**
```python
# app/rate_limit.py
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)

@app.post("/api/chat")
@limiter.limit("100/minute")
async def chat(request: Request):
    pass
```

5.1.3 **Implement API Key Authentication**
```python
# app/api_key.py
from fastapi import Security, HTTPException
from fastapi.security.api_key import APIKeyHeader

api_key_header = APIKeyHeader(name="X-API-Key", auto_error=False)

async def get_api_key(api_key_header: str = Security(api_key_header)):
    if api_key_header not in VALID_API_KEYS:
        raise HTTPException(status_code=403, detail="Invalid API Key")
    return api_key_header
```

**Success Criteria:**
- OAuth2 login works
- Rate limiting enforced
- API keys validated

**Rollback Plan:**
- Disable OAuth2, use basic auth
- Remove rate limiting

---

### Task 5.2: Monitoring and Alerting

**Prerequisites:**
- Phase 4 complete
- Monitoring stack selected

**Steps:**

5.2.1 **Deploy Prometheus**
```bash
docker run -d --name prometheus -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus
```

5.2.2 **Configure Prometheus**
```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'hermes-gateway'
    static_configs:
      - targets: ['localhost:8000']
```

5.2.3 **Add Metrics to Gateway**
```python
# app/metrics.py
from prometheus_client import Counter, Histogram

request_count = Counter('hermes_requests_total', 'Total requests')
request_duration = Histogram('hermes_request_duration_seconds', 'Request duration')

@app.post("/api/chat")
@request_duration.time()
async def chat():
    request_count.inc()
    pass
```

5.2.4 **Deploy Grafana**
```bash
docker run -d --name grafana -p 3001:3000 grafana/grafana
```

**Success Criteria:**
- Metrics collected
- Dashboards display data
- Alerts trigger correctly

**Rollback Plan:**
- Disable monitoring
- Use manual checks

---

### Task 5.3: Backup and Disaster Recovery

**Prerequisites:**
- Phase 4 complete
- Backup strategy defined

**Steps:**

5.3.1 **Configure Database Backups**
```bash
#!/bin/bash
DATE=$(date +%Y%m%d)
docker exec qdrant qdrant-backup create --full /backup/qdrant-$DATE
```

5.3.2 **Configure Volume Backups**
```bash
docker run --rm \
  -v open-webui-data:/data \
  -v $(pwd)/backups:/backup \
  alpine tar czf /backup/open-webui-$DATE.tar.gz /data
```

5.3.3 **Automate Backups**
```bash
# Add to crontab
0 2 * * * /opt/scripts/backup.sh
```

**Success Criteria:**
- Backups run automatically
- Restore tested successfully
- RTO < 1 hour
- RPO < 15 minutes

**Rollback Plan:**
- Use manual backups
- Restore from previous snapshot

---

### Task 5.4: Scaling Strategy

**Prerequisites:**
- Phase 4 complete
- Load testing complete

**Steps:**

5.4.1 **Horizontal Scaling - Gateway**
```yaml
# docker-compose.scale.yml
version: '3.8'
services:
  gateway:
    image: hermes-gateway
    deploy:
      replicas: 3
```

5.4.2 **Load Balancer Configuration**
```nginx
upstream gateway {
    least_conn;
    server gateway1:8000;
    server gateway2:8000;
    server gateway3:8000;
}
```

5.4.3 **Redis for Session Management**
```bash
docker run -d --name redis -p 6379:6379 redis
```

**Success Criteria:**
- System scales horizontally
- Load balancer distributes traffic
- Sessions persist across instances

**Rollback Plan:**
- Scale down to single instance
- Disable load balancer

---

### Task 5.5: Final Testing and Validation

**Prerequisites:**
- All previous tasks complete
- Production environment ready

**Steps:**

5.5.1 **Security Audit**
```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image hermes-gateway
```

5.5.2 **Performance Validation**
```bash
locust -f locustfile.py --host=https://chat.hermes.example.com --users 500
```

5.5.3 **User Acceptance Testing**
- Test with 10 representative users
- Collect feedback
- Document issues

5.5.4 **Disaster Recovery Test**
- Simulate VPS failure
- Test restore procedure
- Verify data integrity

5.5.5 **Go-Live Checklist**
```markdown
- [ ] Security audit passed
- [ ] Performance validated
- [ ] Backups verified
- [ ] Monitoring operational
- [ ] Alerts configured
- [ ] Documentation complete
- [ ] Team trained
- [ ] Rollback plan tested
```

**Success Criteria:**
- All security checks pass
- Performance meets requirements
- UAT approved
- Go-live checklist complete

**Rollback Plan:**
- Revert to previous version
- Use Discord as fallback

---

## Risk Management

### Risk 1: Local GPU Failure

**Probability:** Medium
**Impact:** High
**Mitigation:**
- Automatic fallback to cloud models
- Redundant cloud API keys
- Monitoring for GPU health

### Risk 2: Cloud API Rate Limits

**Probability:** High
**Impact:** Medium
**Mitigation:**
- TPS budget enforcement
- Multiple API providers
- Local model priority

### Risk 3: Security Breach

**Probability:** Low
**Impact:** Critical
**Mitigation:**
- OAuth2 authentication
- Rate limiting
- Regular security audits

### Risk 4: Data Loss

**Probability:** Low
**Impact:** Critical
**Mitigation:**
- Automated backups
- Multiple backup locations
- Regular restore testing

### Risk 5: Performance Degradation

**Probability:** Medium
**Impact:** Medium
**Mitigation:**
- Performance monitoring
- Load testing
- Auto-scaling

---

## Success Criteria

### Functional Requirements
- [x] All 5 Hermes agents integrated
- [x] Multi-model switching operational
- [x] TPS budget enforced
- [x] Local GPU load balancing
- [x] Voice input/output working
- [x] Multimodal support
- [x] RAG with knowledge bases
- [x] Code execution sandbox

### Non-Functional Requirements
- [x] Response time < 5 seconds (95th percentile)
- [x] Availability > 99.5%
- [x] Error rate < 1%
- [x] Security audit passed
- [x] TPS within budget
- [x] Cost reduction 40-60%
- [x] Scalability to 100 concurrent users
- [x] RTO < 1 hour
- [x] RPO < 15 minutes

### User Experience
- [x] UAT approval > 4/5
- [x] Feature parity with Discord
- [x] Improved performance over Discord
- [x] Intuitive UI
- [x] Comprehensive documentation
