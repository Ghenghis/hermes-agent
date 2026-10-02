# MiniMax TTS & Voice — Technical Reference

> **Pay-as-you-go** — NOT included in Token Plan. Billed separately per character.  
> **WebSocket endpoint:** `wss://api.minimax.io/ws/v1/t2a_v2`  
> **REST endpoint:** `https://api.minimax.io/v1/t2a_v2`  
> **Auth:** `Authorization: Bearer YOUR_PAYGO_KEY`

---

## TTS Models

```svg
<svg viewBox="0 0 860 260" xmlns="http://www.w3.org/2000/svg" font-family="monospace,sans-serif">
  <rect width="860" height="260" fill="#0d1117" rx="12"/>
  <text x="430" y="28" text-anchor="middle" fill="#e6edf3" font-size="14" font-weight="bold">MiniMax Speech Models</text>

  <rect x="20" y="45" width="195" height="190" fill="#161b22" rx="8" stroke="#ffa657" stroke-width="2"/>
  <text x="117" y="68" text-anchor="middle" fill="#ffa657" font-size="12" font-weight="bold">speech-2.8-hd</text>
  <text x="117" y="84" text-anchor="middle" fill="#ffa657" font-size="9">★ Best Quality</text>
  <text x="35" y="104" fill="#e6edf3" font-size="10">Highest quality output</text>
  <text x="35" y="120" fill="#e6edf3" font-size="10">40 languages</text>
  <text x="35" y="136" fill="#e6edf3" font-size="10">300+ system voices</text>
  <text x="35" y="152" fill="#e6edf3" font-size="10">Voice cloning support</text>
  <text x="35" y="168" fill="#e6edf3" font-size="10">WebSocket streaming</text>
  <text x="35" y="184" fill="#8b949e" font-size="10">mp3 · pcm · flac · wav</text>
  <text x="35" y="200" fill="#8b949e" font-size="9">Use for: Maisie, Carly, Asilia</text>

  <rect x="230" y="45" width="195" height="190" fill="#161b22" rx="8" stroke="#3fb950" stroke-width="2"/>
  <text x="327" y="68" text-anchor="middle" fill="#3fb950" font-size="12" font-weight="bold">speech-2.8-turbo</text>
  <text x="327" y="84" text-anchor="middle" fill="#3fb950" font-size="9">★ Fastest</text>
  <text x="245" y="104" fill="#e6edf3" font-size="10">Lowest latency</text>
  <text x="245" y="120" fill="#e6edf3" font-size="10">40 languages</text>
  <text x="245" y="136" fill="#e6edf3" font-size="10">300+ system voices</text>
  <text x="245" y="152" fill="#e6edf3" font-size="10">Real-time streaming</text>
  <text x="245" y="168" fill="#e6edf3" font-size="10">10,000 char/request max</text>
  <text x="245" y="184" fill="#8b949e" font-size="10">mp3 · pcm · flac · wav</text>
  <text x="245" y="200" fill="#8b949e" font-size="9">Use for: fast-agent, heavy-coder</text>

  <rect x="440" y="45" width="195" height="190" fill="#161b22" rx="8" stroke="#58a6ff" stroke-width="1.5"/>
  <text x="537" y="68" text-anchor="middle" fill="#58a6ff" font-size="12" font-weight="bold">speech-2.6-hd</text>
  <text x="537" y="84" text-anchor="middle" fill="#58a6ff" font-size="9">Stable / Previous Gen</text>
  <text x="455" y="104" fill="#e6edf3" font-size="10">Proven stable</text>
  <text x="455" y="120" fill="#e6edf3" font-size="10">40 languages</text>
  <text x="455" y="136" fill="#e6edf3" font-size="10">300+ voices</text>
  <text x="455" y="152" fill="#8b949e" font-size="10">Good fallback option</text>
  <text x="455" y="168" fill="#8b949e" font-size="10">Same format support</text>

  <rect x="650" y="45" width="190" height="190" fill="#161b22" rx="8" stroke="#a371f7" stroke-width="1.5"/>
  <text x="745" y="68" text-anchor="middle" fill="#a371f7" font-size="12" font-weight="bold">Async Long TTS</text>
  <text x="745" y="84" text-anchor="middle" fill="#a371f7" font-size="9">speech-2.8-hd</text>
  <text x="665" y="104" fill="#e6edf3" font-size="10">Up to 1M chars/request</text>
  <text x="665" y="120" fill="#e6edf3" font-size="10">Background processing</text>
  <text x="665" y="136" fill="#e6edf3" font-size="10">Job polling model</text>
  <text x="665" y="152" fill="#8b949e" font-size="10">For long documents</text>
  <text x="665" y="168" fill="#8b949e" font-size="10">Audiobooks, lectures</text>
</svg>
```

---

## Voice Features

| Feature | API | Notes |
|---|---|---|
| **System voices** | `GET /v1/voices` | 300+ voices, browse at platform.minimax.io/user-center/voice/voice-lib |
| **Voice clone** | `POST /v1/voice_clone` | Upload audio → get `voice_id`, expires after 7 days if unused |
| **Voice design** | `POST /v1/voice_design` | Describe voice in text → get `voice_id` |
| **Upload prompt audio** | `POST /v1/voice_clone/upload_prompt` | Improves clone quality |
| **WebSocket TTS** | `wss://api.minimax.io/ws/v1/t2a_v2` | Real-time streaming, up to 10k chars |
| **Async TTS** | `POST /v1/t2a_v2/async` | Up to 1M chars, polling job |

---

## WebSocket TTS — Minimal Python

```python
import asyncio, websockets, json, os

async def tts_stream(text: str, voice_id: str = "English_expressive_narrator"):
    url = "wss://api.minimax.io/ws/v1/t2a_v2"
    headers = {"Authorization": f"Bearer {os.environ['MINIMAX_API_KEY']}"}

    async with websockets.connect(url, additional_headers=headers) as ws:
        # Confirm connection
        await ws.recv()

        # Start task
        await ws.send(json.dumps({
            "event": "task_start",
            "model": "speech-2.8-hd",
            "voice_setting": {
                "voice_id": voice_id,
                "speed": 1, "vol": 1, "pitch": 0
            },
            "audio_setting": {
                "sample_rate": 32000,
                "bitrate": 128000,
                "format": "mp3",
                "channel": 1
            }
        }))
        await ws.recv()  # task_started ack

        # Send text
        await ws.send(json.dumps({"event": "task_continue", "text": text}))

        # Collect audio chunks
        audio = b""
        async for msg in ws:
            data = json.loads(msg)
            if "data" in data and "audio" in data["data"]:
                audio += bytes.fromhex(data["data"]["audio"])
            if data.get("is_final"):
                break

        await ws.send(json.dumps({"event": "task_finish"}))
        return audio  # mp3 bytes
```

---

## Phase 4 Hermes Agent Voice Assignments

| Agent | MiniMax Model | Voice Style |
|---|---|---|
| Maisie (Planning Strategist) | `speech-2.8-hd` | Young professional female |
| Carly (Creative Brainstormer) | `speech-2.8-hd` | Warm expressive female |
| Asilia (System Architect) | `speech-2.8-turbo` | Clear precise female |
| Heavy-coder | `speech-2.8-turbo` | Technical neutral |
| Fast-agent | `speech-2.8-turbo` | Fast neutral |

> Get actual voice IDs: `curl -s https://api.minimax.io/v1/voices -H "Authorization: Bearer KEY"`
