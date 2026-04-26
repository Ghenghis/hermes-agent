# Azure Speech Services Integration
## Voice I/O for Hermes Chat Interface

## Overview

Integrate Azure Speech Services to provide voice input/output capabilities for both users and agents, with agent-specific voices that reflect their personalities.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                      Voice I/O Layer                               │
├─────────────────────────────────────────────────────────────────────┤
│  User Voice Input (STT)    │    Agent Voice Output (TTS)          │
│  - Azure Speech-to-Text     │    - Azure Text-to-Speech              │
│  - Toggle voice/text mode   │    - Agent-specific voices            │
│  - Real-time streaming      │    - 100+ voice selection             │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Voice Management Layer                           │
├─────────────────────────────────────────────────────────────────────┤
│  Voice Configuration Manager                                        │
│  - Agent voice assignments                                          │
│  - Voice switching logic                                             │
│  - Voice quality settings                                            │
│  - Language detection                                                │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Agent Gateway Layer                               │
├─────────────────────────────────────────────────────────────────────┤
│  Agent Router + Voice Coordinator                                   │
│  - Route voice to text                                               │
│  - Route text to voice                                               │
│  - Agent voice selection                                             │
│  - Conversation state management                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## Azure Speech Services Configuration

### API Key (Already Available)
```
AZURE_SPEECH_KEY=YOUR_AZURE_SPEECH_KEY
AZURE_SPEECH_REGION=eastus
```

### Supported Features
- **Speech-to-Text (STT):** Real-time transcription
- **Text-to-Speech (TTS):** 100+ neural voices
- **Languages:** 100+ languages and dialects
- **Voice Styles:** Conversational, Newscast, Customer Service, etc.
- **SSML Support:** Advanced speech synthesis markup
- **Custom Neural Voices:** Create custom voices (optional)

## Agent Voice Assignments

### hermes1 - Planning Strategist (FEMALE)
**Voice:** Female, authoritative, calm
**Azure Voice:** `en-GB-MaisieNeural`
**Voice Style:** `customerservice` or `calm`
**Pitch:** Medium
**Rate:** Medium (1.0)

**Rationale:** Professional, strategic thinking requires a steady, authoritative voice that commands respect while being approachable. Maisie's natural, warm British accent conveys wisdom and leadership.

---

### hermes2 - Creative Brainstormer (FEMALE)
**Voice:** Female, enthusiastic, energetic
**Azure Voice:** `en-AU-CarlyNeural`
**Voice Style:** `cheerful` or `friendly`
**Pitch:** Slightly higher
**Rate:** Faster (1.1)

**Rationale:** Creative brainstorming requires energy and enthusiasm. Carly's casual, relaxed Australian voice brings a fresh perspective to idea generation.

---

### hermes3 - System Architect (FEMALE)
**Voice:** Female, technical, precise
**Azure Voice:** `en-KE-AsiliaNeural`
**Voice Style:** `newscast` or `calm`
**Pitch:** Medium
**Rate:** Steady (0.95)

**Rationale:** System architecture requires precision and clarity. Asilia's warm, expressive Kenyan English voice provides a unique, articulate perspective on technical design.

---

### hermes4 - Bug Triage Specialist (MALE)
**Voice:** Male, analytical, methodical
**Azure Voice:** `en-US-TonyNeural` or `en-US-BrianNeural`
**Voice Style:** `empathetic` or `calm`
**Pitch:** Medium
**Rate:** Methodical (0.9)

**Rationale:** Bug triage requires careful analysis. A methodical, empathetic male voice helps communicate findings clearly and provides a different perspective.

---

### hermes5 - Root Cause Analyst (MALE)
**Voice:** Male, investigative, deep
**Azure Voice:** `en-US-ChristopherNeural` or `en-US-DavisNeural`
**Voice Style:** `serious` or `calm`
**Pitch:** Lower
**Rate:** Deliberate (0.85)

**Rationale:** Root cause analysis requires deep thinking. A deliberate, serious male voice conveys thorough investigation and provides a grounding presence.

---

## User Voice Configuration

### Default User Voice
**Voice:** User's choice (configurable)
**Options:** Any of Azure's 100+ voices
**Default:** `en-US-JennyNeural` (neutral female) or `en-US-GuyNeural` (neutral male)

### Voice Toggle Modes
1. **Text Only:** No voice, text chat only
2. **Voice Input Only:** User speaks, agent responds with text
3. **Voice Output Only:** User types, agent responds with voice
4. **Full Voice:** User speaks, agent responds with voice

## Implementation Components

### 1. Azure Speech Service Wrapper

```python
# app/azure_speech.py
import azure.cognitiveservices.speech as speechsdk
from typing import Optional, Dict
import io

class AzureSpeechService:
    def __init__(self, api_key: str, region: str):
        self.speech_config = speechsdk.SpeechConfig(
            subscription=api_key,
            region=region
        )
        self.audio_config = speechsdk.audio.AudioConfig(
            use_default_speaker=True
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
        
        # SSML for advanced control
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

---

### 2. Voice Configuration Manager

```python
# app/voice_config.py
from typing import Dict, Optional

AGENT_VOICE_CONFIG = {
    'hermes1': {
        'voice': 'en-US-GuyNeural',
        'style': 'customerservice',
        'rate': '1.0',
        'pitch': 'medium',
        'description': 'Planning Strategist - Authoritative, calm'
    },
    'hermes2': {
        'voice': 'en-US-AriaNeural',
        'style': 'cheerful',
        'rate': '1.1',
        'pitch': '+10%',
        'description': 'Creative Brainstormer - Enthusiastic, energetic'
    },
    'hermes3': {
        'voice': 'en-US-TonyNeural',
        'style': 'calm',
        'rate': '0.95',
        'pitch': '-5%',
        'description': 'System Architect - Technical, precise'
    },
    'hermes4': {
        'voice': 'en-US-EmmaNeural',
        'style': 'empathetic',
        'rate': '0.9',
        'pitch': 'medium',
        'description': 'Bug Triage Specialist - Analytical, methodical'
    },
    'hermes5': {
        'voice': 'en-US-ChristopherNeural',
        'style': 'serious',
        'rate': '0.85',
        'pitch': '-10%',
        'description': 'Root Cause Analyst - Investigative, deep'
    }
}

USER_VOICE_CONFIG = {
    'default_voice': 'en-US-JennyNeural',
    'default_language': 'en-US',
    'mode': 'text_only',  # text_only, voice_input, voice_output, full_voice
    'auto_detect_language': True
}

class VoiceConfigManager:
    def __init__(self):
        self.agent_config = AGENT_VOICE_CONFIG
        self.user_config = USER_VOICE_CONFIG
    
    def get_agent_voice(self, agent_id: str) -> Dict:
        """Get voice configuration for agent"""
        return self.agent_config.get(agent_id, self.agent_config['hermes1'])
    
    def set_agent_voice(self, agent_id: str, voice: str, style: str = None):
        """Update agent voice configuration"""
        if agent_id in self.agent_config:
            self.agent_config[agent_id]['voice'] = voice
            if style:
                self.agent_config[agent_id]['style'] = style
    
    def get_user_voice(self) -> Dict:
        """Get user voice configuration"""
        return self.user_config
    
    def set_user_voice_mode(self, mode: str):
        """Set user voice mode"""
        valid_modes = ['text_only', 'voice_input', 'voice_output', 'full_voice']
        if mode in valid_modes:
            self.user_config['mode'] = mode
    
    def list_available_voices(self) -> Dict[str, list]:
        """List available Azure voices by language"""
        AVAILABLE_VOICES = {
            'en-GB': [
                {'id': 'en-GB-MaisieNeural', 'gender': 'Female', 'description': 'Natural, warm British accent'},
                {'id': 'en-GB-SoniaNeural', 'gender': 'Female', 'description': 'Clear, professional British voice'},
                {'id': 'en-GB-LibbyNeural', 'gender': 'Female', 'description': 'Friendly, approachable British voice'},
                {'id': 'en-GB-AbbiNeural', 'gender': 'Female', 'description': 'Young, lively British voice'},
                {'id': 'en-GB-BellaNeural', 'gender': 'Female', 'description': 'Soft, gentle British voice'},
                {'id': 'en-GB-HollieNeural', 'gender': 'Female', 'description': 'Bright, energetic British voice'},
                {'id': 'en-GB-OliviaNeural', 'gender': 'Female', 'description': 'Elegant, refined British voice'},
                {'id': 'en-GB-MiaNeural', 'gender': 'Female', 'description': 'Cheerful, modern British voice'},
                {'id': 'en-GB-RyanNeural', 'gender': 'Male', 'description': 'Warm, conversational British male'},
                {'id': 'en-GB-AlfieNeural', 'gender': 'Male', 'description': 'Youthful British male voice'},
                {'id': 'en-GB-ElliotNeural', 'gender': 'Male', 'description': 'Calm, articulate British male'},
                {'id': 'en-GB-EthanNeural', 'gender': 'Male', 'description': 'Confident, clear British male'},
                {'id': 'en-GB-NoahNeural', 'gender': 'Male', 'description': 'Friendly, natural British male'},
                {'id': 'en-GB-OliverNeural', 'gender': 'Male', 'description': 'Warm, polished British male'},
                {'id': 'en-GB-ThomasNeural', 'gender': 'Male', 'description': 'Mature, authoritative British male'}
            ],
            'en-US': [
                {'id': 'en-US-AvaNeural', 'gender': 'Female', 'description': 'Natural, expressive American voice'},
                {'id': 'en-US-AndrewNeural', 'gender': 'Male', 'description': 'Warm, natural American male'},
                {'id': 'en-US-EmmaNeural', 'gender': 'Female', 'description': 'Clear, friendly American voice'},
                {'id': 'en-US-BrianNeural', 'gender': 'Male', 'description': 'Deep, confident American male'},
                {'id': 'en-US-JennyNeural', 'gender': 'Female', 'description': 'Versatile, conversational American voice'},
                {'id': 'en-US-GuyNeural', 'gender': 'Male', 'description': 'Casual, newscast-style American male'},
                {'id': 'en-US-AriaNeural', 'gender': 'Female', 'description': 'Expressive, multi-style American voice'},
                {'id': 'en-US-DavisNeural', 'gender': 'Male', 'description': 'Rich, versatile American male'},
                {'id': 'en-US-AmberNeural', 'gender': 'Female', 'description': 'Warm, soothing American voice'},
                {'id': 'en-US-AnaNeural', 'gender': 'Female', 'description': 'Young, child-like American voice'},
                {'id': 'en-US-AshleyNeural', 'gender': 'Female', 'description': 'Bright, youthful American voice'},
                {'id': 'en-US-BrandonNeural', 'gender': 'Male', 'description': 'Strong, clear American male'},
                {'id': 'en-US-ChristopherNeural', 'gender': 'Male', 'description': 'Professional, steady American male'},
                {'id': 'en-US-CoraNeural', 'gender': 'Female', 'description': 'Calm, composed American voice'},
                {'id': 'en-US-ElizabethNeural', 'gender': 'Female', 'description': 'Elegant, refined American voice'},
                {'id': 'en-US-EricNeural', 'gender': 'Male', 'description': 'Friendly, approachable American male'},
                {'id': 'en-US-JacobNeural', 'gender': 'Male', 'description': 'Young, energetic American male'},
                {'id': 'en-US-JaneNeural', 'gender': 'Female', 'description': 'Mature, professional American voice'},
                {'id': 'en-US-JasonNeural', 'gender': 'Male', 'description': 'Confident, dynamic American male'},
                {'id': 'en-US-MichelleNeural', 'gender': 'Female', 'description': 'Warm, nurturing American voice'},
                {'id': 'en-US-MonicaNeural', 'gender': 'Female', 'description': 'Smooth, pleasant American voice'},
                {'id': 'en-US-NancyNeural', 'gender': 'Female', 'description': 'Articulate, polished American voice'},
                {'id': 'en-US-RogerNeural', 'gender': 'Male', 'description': 'Deep, broadcast-quality American male'},
                {'id': 'en-US-RyanNeural', 'gender': 'Male', 'description': 'Casual, relatable American male'},
                {'id': 'en-US-SaraNeural', 'gender': 'Female', 'description': 'Sweet, gentle American voice'},
                {'id': 'en-US-SteffanNeural', 'gender': 'Male', 'description': 'Calm, measured American male'},
                {'id': 'en-US-TonyNeural', 'gender': 'Male', 'description': 'Lively, engaging American male'},
                {'id': 'en-US-AlloyNeural', 'gender': 'Male', 'description': 'Balanced, neutral American voice'},
                {'id': 'en-US-EchoNeural', 'gender': 'Male', 'description': 'Smooth, resonant American male'},
                {'id': 'en-US-FableNeural', 'gender': 'Male', 'description': 'Storytelling, narrative American male'},
                {'id': 'en-US-NovaNeural', 'gender': 'Female', 'description': 'Modern, bright American voice'},
                {'id': 'en-US-OnyxNeural', 'gender': 'Male', 'description': 'Deep, authoritative American male'},
                {'id': 'en-US-ShimmerNeural', 'gender': 'Female', 'description': 'Light, sparkling American voice'},
                {'id': 'en-US-BlueNeural', 'gender': 'Female', 'description': 'Fresh, contemporary American voice'},
                {'id': 'en-US-KaiNeural', 'gender': 'Male', 'description': 'Modern, youthful American male'},
                {'id': 'en-US-LunaNeural', 'gender': 'Female', 'description': 'Soft, dreamy American voice'}
            ],
            'en-AU': [
                {'id': 'en-AU-NatashaNeural', 'gender': 'Female', 'description': 'Clear, professional Australian voice'},
                {'id': 'en-AU-WilliamNeural', 'gender': 'Male', 'description': 'Warm, friendly Australian male'},
                {'id': 'en-AU-AnnetteNeural', 'gender': 'Female', 'description': 'Bright, cheerful Australian voice'},
                {'id': 'en-AU-CarlyNeural', 'gender': 'Female', 'description': 'Casual, relaxed Australian voice'},
                {'id': 'en-AU-DarrenNeural', 'gender': 'Male', 'description': 'Strong, confident Australian male'},
                {'id': 'en-AU-DuncanNeural', 'gender': 'Male', 'description': 'Deep, mature Australian male'},
                {'id': 'en-AU-ElsieNeural', 'gender': 'Female', 'description': 'Gentle, soothing Australian voice'},
                {'id': 'en-AU-FreyaNeural', 'gender': 'Female', 'description': 'Youthful, vibrant Australian voice'},
                {'id': 'en-AU-JoanneNeural', 'gender': 'Female', 'description': 'Warm, motherly Australian voice'},
                {'id': 'en-AU-KenNeural', 'gender': 'Male', 'description': 'Easygoing, natural Australian male'},
                {'id': 'en-AU-KimNeural', 'gender': 'Female', 'description': 'Polished, professional Australian voice'},
                {'id': 'en-AU-NeilNeural', 'gender': 'Male', 'description': 'Calm, steady Australian male'},
                {'id': 'en-AU-TimNeural', 'gender': 'Male', 'description': 'Energetic, upbeat Australian male'},
                {'id': 'en-AU-TinaNeural', 'gender': 'Female', 'description': 'Friendly, approachable Australian voice'}
            ],
            'en-CA': [
                {'id': 'en-CA-ClaraNeural', 'gender': 'Female', 'description': 'Clear, pleasant Canadian voice'},
                {'id': 'en-CA-LiamNeural', 'gender': 'Male', 'description': 'Friendly, natural Canadian male'}
            ],
            'en-IE': [
                {'id': 'en-IE-ConnorNeural', 'gender': 'Male', 'description': 'Warm, melodic Irish male'},
                {'id': 'en-IE-EmilyNeural', 'gender': 'Female', 'description': 'Soft, charming Irish voice'}
            ],
            'en-IN': [
                {'id': 'en-IN-NeerjaNeural', 'gender': 'Female', 'description': 'Clear, professional Indian English voice'},
                {'id': 'en-IN-PrabhatNeural', 'gender': 'Male', 'description': 'Warm, articulate Indian English male'},
                {'id': 'en-IN-AaravNeural', 'gender': 'Male', 'description': 'Young, energetic Indian English male'},
                {'id': 'en-IN-AashiNeural', 'gender': 'Female', 'description': 'Bright, lively Indian English voice'},
                {'id': 'en-IN-AnanyaNeural', 'gender': 'Female', 'description': 'Gentle, pleasant Indian English voice'},
                {'id': 'en-IN-KavyaNeural', 'gender': 'Female', 'description': 'Smooth, melodic Indian English voice'},
                {'id': 'en-IN-KunalNeural', 'gender': 'Male', 'description': 'Confident, clear Indian English male'},
                {'id': 'en-IN-RehaanNeural', 'gender': 'Male', 'description': 'Calm, composed Indian English male'}
            ],
            'en-NZ': [
                {'id': 'en-NZ-MitchellNeural', 'gender': 'Male', 'description': 'Friendly, natural New Zealand male'},
                {'id': 'en-NZ-MollyNeural', 'gender': 'Female', 'description': 'Warm, inviting New Zealand voice'}
            ],
            'en-SG': [
                {'id': 'en-SG-LunaNeural', 'gender': 'Female', 'description': 'Clear, modern Singaporean voice'},
                {'id': 'en-SG-WayneNeural', 'gender': 'Male', 'description': 'Professional Singaporean English male'}
            ],
            'en-ZA': [
                {'id': 'en-ZA-LeahNeural', 'gender': 'Female', 'description': 'Warm, distinctive South African voice'},
                {'id': 'en-ZA-LukeNeural', 'gender': 'Male', 'description': 'Strong, clear South African male'}
            ],
            'en-HK': [
                {'id': 'en-HK-SamNeural', 'gender': 'Male', 'description': 'Professional Hong Kong English male'},
                {'id': 'en-HK-YanNeural', 'gender': 'Female', 'description': 'Clear, articulate Hong Kong English voice'}
            ],
            'en-KE': [
                {'id': 'en-KE-AsiliaNeural', 'gender': 'Female', 'description': 'Warm, expressive Kenyan English voice'},
                {'id': 'en-KE-ChilembaNeural', 'gender': 'Male', 'description': 'Rich, resonant Kenyan English male'}
            ],
            'en-NG': [
                {'id': 'en-NG-AbeoNeural', 'gender': 'Male', 'description': 'Strong, vibrant Nigerian English male'},
                {'id': 'en-NG-EzinneNeural', 'gender': 'Female', 'description': 'Bright, lively Nigerian English voice'}
            ],
            'en-PH': [
                {'id': 'en-PH-JamesNeural', 'gender': 'Male', 'description': 'Friendly, clear Philippine English male'},
                {'id': 'en-PH-RosaNeural', 'gender': 'Female', 'description': 'Warm, pleasant Philippine English voice'}
            ],
            'en-TZ': [
                {'id': 'en-TZ-ElimuNeural', 'gender': 'Male', 'description': 'Clear, composed Tanzanian English male'},
                {'id': 'en-TZ-ImaniNeural', 'gender': 'Female', 'description': 'Gentle, warm Tanzanian English voice'}
            ]
        }
        return AVAILABLE_VOICES
```

---

### 3. Voice Coordinator

```python
# app/voice_coordinator.py
from .azure_speech import AzureSpeechService
from .voice_config import VoiceConfigManager

class VoiceCoordinator:
    def __init__(self, azure_key: str, azure_region: str):
        self.azure_speech = AzureSpeechService(azure_key, azure_region)
        self.voice_config = VoiceConfigManager()
    
    async def process_user_input(self, audio_data: bytes, mode: str) -> str:
        """Process user input based on voice mode"""
        if mode in ['voice_input', 'full_voice']:
            # Convert speech to text
            text = self.azure_speech.speech_to_text(audio_data)
            return text
        else:
            # Text mode - audio not processed
            return None
    
    async def generate_agent_response(
        self,
        text: str,
        agent_id: str,
        mode: str
    ) -> Optional[bytes]:
        """Generate agent voice response based on mode"""
        if mode in ['voice_output', 'full_voice']:
            # Get agent voice configuration
            voice_config = self.voice_config.get_agent_voice(agent_id)
            
            # Convert text to speech
            audio = self.azure_speech.text_to_speech(
                text=text,
                voice=voice_config['voice'],
                style=voice_config['style'],
                rate=voice_config['rate'],
                pitch=voice_config['pitch']
            )
            return audio
        else:
            # Text mode - no audio generated
            return None
    
    async def switch_agent_voice(self, agent_id: str, new_voice: str):
        """Switch agent voice"""
        self.voice_config.set_agent_voice(agent_id, new_voice)
    
    async def switch_user_mode(self, mode: str):
        """Switch user voice mode"""
        self.voice_config.set_user_voice_mode(mode)
```

---

## Frontend Integration

### Voice Controls UI Component

```typescript
// src/components/VoiceControls.tsx
import { useState } from 'react';

export function VoiceControls() {
  const [voiceMode, setVoiceMode] = useState('text_only');
  const [selectedAgent, setSelectedAgent] = useState('hermes1');
  const [agentVoice, setAgentVoice] = useState('en-US-GuyNeural');
  
  const voiceModes = [
    { id: 'text_only', label: 'Text Only', icon: '📝' },
    { id: 'voice_input', label: 'Voice Input', icon: '🎤' },
    { id: 'voice_output', label: 'Voice Output', icon: '🔊' },
    { id: 'full_voice', label: 'Full Voice', icon: '💬' }
  ];
  
  const agentVoices = {
    'hermes1': 'en-US-GuyNeural',
    'hermes2': 'en-US-AriaNeural',
    'hermes3': 'en-US-TonyNeural',
    'hermes4': 'en-US-EmmaNeural',
    'hermes5': 'en-US-ChristopherNeural'
  };
  
  const handleVoiceModeChange = async (mode: string) => {
    await fetch('/api/voice/mode', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ mode })
    });
    setVoiceMode(mode);
  };
  
  const handleAgentVoiceChange = async (agentId: string, voice: string) => {
    await fetch('/api/voice/agent', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ agent_id: agentId, voice })
    });
    setAgentVoice(voice);
  };
  
  return (
    <div className="voice-controls">
      <div className="voice-mode-selector">
        <h3>Voice Mode</h3>
        {voiceModes.map(mode => (
          <button
            key={mode.id}
            className={voiceMode === mode.id ? 'active' : ''}
            onClick={() => handleVoiceModeChange(mode.id)}
          >
            <span>{mode.icon}</span>
            <span>{mode.label}</span>
          </button>
        ))}
      </div>
      
      <div className="agent-voice-selector">
        <h3>Agent Voices</h3>
        <select
          value={selectedAgent}
          onChange={(e) => setSelectedAgent(e.target.value)}
        >
          <option value="hermes1">hermes1 - Planning Strategist</option>
          <option value="hermes2">hermes2 - Creative Brainstormer</option>
          <option value="hermes3">hermes3 - System Architect</option>
          <option value="hermes4">hermes4 - Bug Triage Specialist</option>
          <option value="hermes5">hermes5 - Root Cause Analyst</option>
        </select>
        
        <select
          value={agentVoice}
          onChange={(e) => handleAgentVoiceChange(selectedAgent, e.target.value)}
        >
          <option value="en-US-GuyNeural">Guy (Male, Authoritative)</option>
          <option value="en-US-AriaNeural">Aria (Female, Cheerful)</option>
          <option value="en-US-TonyNeural">Tony (Male, Technical)</option>
          <option value="en-US-EmmaNeural">Emma (Female, Analytical)</option>
          <option value="en-US-ChristopherNeural">Christopher (Male, Deep)</option>
          <option value="en-US-JennyNeural">Jenny (Female, Neutral)</option>
          <option value="en-US-EricNeural">Eric (Male, Neutral)</option>
          {/* Add more voices as needed */}
        </select>
      </div>
      
      {voiceMode !== 'text_only' && (
        <div className="voice-preview">
          <button onClick={() => {/* Test voice */}}>
            🔊 Test Voice
          </button>
        </div>
      )}
    </div>
  );
}
```

---

## WebSocket Integration

### Voice Streaming Endpoint

```python
# app/main.py
from .voice_coordinator import VoiceCoordinator

voice_coordinator = VoiceCoordinator(
    azure_key=os.getenv('AZURE_SPEECH_KEY'),
    azure_region=os.getenv('AZURE_SPEECH_REGION')
)

@app.websocket("/ws/voice")
async def voice_websocket(websocket: WebSocket):
    await websocket.accept()
    
    while True:
        # Receive audio data or mode change
        data = await websocket.receive_json()
        
        if data['type'] == 'audio':
            # Process user speech
            text = await voice_coordinator.process_user_input(
                audio_data=data['audio'],
                mode=data['mode']
            )
            
            # Get agent response
            response = await chat(data['agent_id'], text)
            
            # Generate agent voice
            audio = await voice_coordinator.generate_agent_response(
                text=response['response'],
                agent_id=data['agent_id'],
                mode=data['mode']
            )
            
            # Send audio back
            await websocket.send_json({
                'type': 'audio',
                'audio': audio,
                'text': response['response']
            })
        
        elif data['type'] == 'mode_change':
            await voice_coordinator.switch_user_mode(data['mode'])
            await websocket.send_json({'type': 'mode_changed', 'mode': data['mode']})
        
        elif data['type'] == 'voice_change':
            await voice_coordinator.switch_agent_voice(
                data['agent_id'],
                data['voice']
            )
            await websocket.send_json({
                'type': 'voice_changed',
                'agent_id': data['agent_id'],
                'voice': data['voice']
            })
```

---

## Configuration

### Environment Variables
```bash
# Add to .env
AZURE_SPEECH_KEY=YOUR_AZURE_SPEECH_KEY
AZURE_SPEECH_REGION=eastus
```

### Dependencies
```bash
# Add to requirements.txt
azure-cognitiveservices-speech==1.34.0
```

---

## Cost Estimation

### Azure Speech Services Pricing (East US)
- **Speech-to-Text:** $1.00 per hour of audio
- **Text-to-Speech:** $15.00 per 1M characters (Neural voices)
- **Free Tier:** 5 hours/month STT, 0.5M characters/month TTS

### Estimated Monthly Usage
- **User Input:** 10 hours/month = $10
- **Agent Output:** 500K characters/month = $7.50
- **Total:** ~$17.50/month (within free tier limits initially)

---

## Testing

### Test Speech-to-Text
```python
# test_azure_stt.py
from app.azure_speech import AzureSpeechService

azure = AzureSpeechService(api_key, region)
with open('test_audio.wav', 'rb') as f:
    audio_data = f.read()
text = azure.speech_to_text(audio_data)
print(f"Transcribed: {text}")
```

### Test Text-to-Speech
```python
# test_azure_tts.py
from app.azure_speech import AzureSpeechService

azure = AzureSpeechService(api_key, region)
audio = azure.text_to_speech(
    text="Hello, this is a test.",
    voice="en-US-AriaNeural",
    style="cheerful"
)
with open('test_output.wav', 'wb') as f:
    f.write(audio)
```

---

## Benefits

1. **Natural Interaction:** Voice makes conversations more natural
2. **Accessibility:** Helps users with visual impairments or typing difficulties
3. **Agent Personalization:** Each agent has a distinct voice matching their personality
4. **Flexibility:** Users can toggle between voice and text modes
5. **High Quality:** Azure's neural voices are among the best available
6. **Multilingual:** Support for 100+ languages
7. **Cost Effective:** Free tier covers initial usage
