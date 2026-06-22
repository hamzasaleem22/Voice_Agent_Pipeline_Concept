# LiveKit Voice Agent — Mukammal Architecture & Deep Explanation (Roman Urdu)

---

## 🏗️ PURI ARCHITECTURE EK NAZAR MEIN

```
User Phone Call
      ↓
  LiveKit Room (WebRTC)
      ↓
┌─────────────────────────────────────┐
│         PIPELINE                    │
│                                     │
│  Microphone Audio                   │
│       ↓                             │
│  ai_coustics (Noise Cancel)         │
│       ↓                             │
│  Silero VAD (Kya baat ho rahi hai?) │
│       ↓                             │
│  Deepgram STT (Speech → Text)       │
│       ↓                             │
│  GPT-4o-mini LLM (Soch ke jawab do) │
│       ↓                             │
│  Cal Tools (Booking/Availability)   │
│       ↓                             │
│  Cartesia TTS (Text → Speech)       │
│       ↓                             │
│  Speaker Audio → User               │
└─────────────────────────────────────┘
```

---

## 📦 SECTION 1 — IMPORTS & SETUP (Line by Line)

```python
import asyncio
```
> Ye Python ki **async library** hai. Matlab jab agent kisi tool ko call kare ya network request kare, tab tak **dusre kaam bhi chalte rahein** — user ko wait nahi karwana. Ye poori pipeline **async** hai.

```python
import logging
```
> **Logs likhne ke liye** — jaise LLM ne kitne tokens use kiye, TTS ne kitna time liya. Ye developer ke liye debugging tool hai.

```python
import os
```
> Environment variables padhne ke liye — jaise `COMPANY_NAME`, API keys etc.

```python
from datetime import datetime, timezone
```
> Aaj ki date automatically system se lene ke liye. Agent ko pata hona chahiye "aaj" kaun sa din hai taake bookings sahi date pe ho sakein.

```python
from dotenv import load_dotenv
```
> `.env.local` file se secret keys (API keys, tokens) load karta hai. Ye keys code mein directly nahi likhte — security ke liye.

---

## 📦 SECTION 2 — LIVEKIT IMPORTS

```python
from livekit import agents
from livekit.agents import (
    AgentServer,      # Server jo connections handle karta hai
    AgentSession,     # Ek user ke saath ek session
    Agent,            # Base class — iska extend karte hain
    BackgroundAudioPlayer,  # Holding music etc.
    JobProcess,       # Ek isolated process per call
    TurnHandlingOptions,    # Conversation turns control
    inference,        # STT/LLM/TTS ke liye
    room_io,          # Audio input/output options
)
```

> **LiveKit** ek open-source **WebRTC platform** hai. Ye real-time audio/video streaming handle karta hai. Iska agents framework voice AI banane ke liye specially design kiya gaya hai.

```python
from livekit.agents.beta.tools import EndCallTool
```
> Ye ek special tool hai jo agent ko allow karta hai ke **woh khud call khatam kar sake** — jaise jab patient ka kaam ho jaye.

```python
from livekit.agents.metrics import LLMMetrics, TTSMetrics
```
> Performance metrics — LLM ne kitna time liya, TTS ka response kitna fast tha — ye sab measure karta hai.

```python
from livekit.plugins import ai_coustics, silero
```
> - **ai_coustics** — noise cancellation plugin. Background ka shor hatata hai
> - **silero** — VAD (Voice Activity Detection) — detect karta hai kab user baat kar raha hai

```python
from livekit.plugins.turn_detector.multilingual import MultilingualModel
```
> Ye model detect karta hai kab user ne **apni baat khatam ki** — taake agent sahi time pe reply kare. Multilingual matlab multiple languages (Urdu/English dono) support karta hai.

```python
from cal_tools import CalToolset
```
> Ye **custom tool** hai jo Cal.com API se baat karta hai — appointments check karna, book karna, cancel karna etc.

---

## 📦 SECTION 3 — GLOBAL SETUP

```python
_clinic_name = os.environ.get("COMPANY_NAME", "Shifa Clinic")
```
> `.env.local` se clinic ka naam lata hai. Agar set nahi hai to default "Shifa Clinic" use karta hai. Ye naam agent ke instructions mein inject hota hai.

```python
_cal_tools: CalToolset | None = None

def get_cal_tools() -> CalToolset:
    global _cal_tools
    if _cal_tools is None:
        _cal_tools = CalToolset()
    return _cal_tools
```
> Ye **Singleton Pattern** hai. Matlab `CalToolset` sirf **ek baar** create hoti hai — har call pe nayi object nahi banate. Memory aur resources bachane ke liye.

---

## 📦 SECTION 4 — METRICS FUNCTIONS

```python
async def _display_tts_metrics(metrics: TTSMetrics) -> None:
    logger.info(
        "TTS | TTFB=%.4fs | duration=...",
        ...
    )
```

> **TTS Metrics** — jab agent bolta hai, ye function log karta hai:
> - `TTFB` = Time To First Byte — pehli awaaz aane mein kitna time laga
> - `audio_duration` = audio kitni lambi thi
> - `chars` = kitne characters the

```python
async def _display_llm_metrics(metrics: LLMMetrics) -> None:
```
> **LLM Metrics** — GPT response ke baare mein:
> - `TTFT` = Time To First Token
> - `prompt_tokens` / `completion_tokens` = kitne tokens use hue
> - `tokens_per_second` = speed

> Ye dono functions **performance monitoring** ke liye hain — production mein latency track karna zaroori hai.

---

## 📦 SECTION 5 — ASSISTANT CLASS (CORE)

```python
class Assistant(Agent):
    def __init__(self) -> None:
```
> `Agent` ko extend kar rahe hain. Ye class **agent ki identity, instructions, aur tools** define karti hai.

```python
        end_call = EndCallTool()
        _today = datetime.now(timezone.utc).strftime("%Y-%m-%d")
```
> - `EndCallTool` — agent khud call band kar sakta hai
> - `_today` — aaj ki date UTC mein — instructions mein inject ki jayegi

```python
        super().__init__(
            instructions=f"""...""",
            tools=[*end_call.tools, get_cal_tools()],
        )
```
> Parent class (`Agent`) ko initialize karo with:
> - **instructions** — ye pura system prompt hai jo agent ki personality, rules, aur behavior define karta hai
> - **tools** — agent ke paas kya kya tools hain (end call + calendar tools)

---

## 📦 SECTION 6 — SYSTEM PROMPT BREAKDOWN

System prompt mein yeh sab define hai:

| Section | Purpose |
|---|---|
| `## Identity` | Agent ka naam "Jassey", clinic receptionist |
| `## Output rules` | Voice ke liye rules — short replies, no raw IDs |
| `## SSML tags` | Natural pauses add karne ke tags — `<break time="300ms"/>` |
| `## Speech style` | Contractions, fillers, natural tone |
| `## During tool calls` | Tool call se pehle kya bolna hai |
| `## Goal` | Kya karna hai — bookings, cancellations |
| `## Conversation flow` | Kab kya poochna hai |
| `## Booking Tools` | Har tool ki description |
| `## Format rules` | Date/time format |
| `## Guardrails` | Kya nahi karna — jhoot nahi bolna |

---

## 📦 SECTION 7 — on_enter() FUNCTION

```python
async def on_enter(self) -> None:
    self.session.userdata = {}
```
> Jab session shuru ho, ek **khali dictionary** banao — user ka data store karne ke liye (naam, email etc.)

```python
    def _llm_metrics_wrapper(metrics: LLMMetrics):
        asyncio.create_task(_display_llm_metrics(metrics))

    self.session.llm.on("metrics_collected", _llm_metrics_wrapper)
```
> Jab bhi LLM response aaye, automatically metrics log ho — ye ek **event listener** hai.

```python
    await self.session.generate_reply(
        instructions="Greet the caller warmly..."
    )
```
> **Session shuru hote hi agent khud pehla message bolega** — patient ka wait nahi karta. Ye greeting generate karta hai aur TTS se bolta hai.

> ⚠️ Note: Code mein "Alfalha Hospital" likha hai greeting mein lekin `_clinic_name` variable mein "Shifa Clinic" — ye ek **inconsistency/bug** hai!

---

## 📦 SECTION 8 — _prewarm() FUNCTION

```python
def _prewarm(proc: JobProcess) -> None:
    proc.userdata["vad"] = silero.VAD.load(
        activation_threshold=0.5,
        min_silence_duration=0.3,
        prefix_padding_duration=0.3,
    )
```
> **Pre-warming** — jab koi call aane wali ho, **pehle se VAD model load** kar lo. Taake pehli call pe delay na ho.
>
> Parameters:
> - `activation_threshold=0.5` — 50% probability pe speech detect karo
> - `min_silence_duration=0.3` — 300ms silence ke baad speech khatam samjho
> - `prefix_padding_duration=0.3` — speech se 300ms pehle ka audio bhi include karo

---

## 📦 SECTION 9 — AgentServer & Main Session

```python
server = AgentServer(setup_fnc=_prewarm)

@server.rtc_session(agent_name="Clinics Receptionist")
async def my_agent(ctx: agents.JobContext):
```
> - `AgentServer` — LiveKit ka server jo incoming connections handle karta hai
> - `@server.rtc_session` — decorator jo batata hai ye function **har nayi call pe chalega**
> - `ctx` = Job Context — room info, process info etc.

```python
    await get_cal_tools().sync_event_type_names()
```
> Cal.com se **appointment types sync** karo — taake agent ko pata ho kaun se slots available hain.

```python
    tts_instance = inference.TTS(
        "cartesia/sonic-3",
        voice="9626c31c-bec5-4cca-baa8-f8ba9e84c8bc",
        language="en",
    )
```
> **Cartesia Sonic-3** TTS use karo — ek specific voice ID ke saath. Ye voice natural aur human-like lagti hai. Voice ID ek UUID hai jo specific voice clone identify karta hai.

```python
    session = AgentSession(
        stt=inference.STT(model="deepgram/nova-3", language="multi"),
```
> **Deepgram Nova-3** — Speech-to-Text. `language="multi"` matlab Urdu/English/mixed sab samjhe.

```python
        llm=inference.LLM(
            model="openai/gpt-4o-mini",
            inference_class="priority",
            extra_kwargs={"max_completion_tokens": 150},
        ),
```
> **GPT-4o-mini** — fast aur cheap. `max_completion_tokens=150` — sirf 150 tokens — isliye replies short rahein (voice ke liye zaroori).

```python
        vad=ctx.proc.userdata["vad"],
        min_consecutive_speech_delay=0.3,
```
> Pre-warmed VAD load karo. 300ms consecutive speech ke baad hi process karo.

```python
        turn_handling=TurnHandlingOptions(
            turn_detection=MultilingualModel(),
            endpointing={
                "mode": "dynamic",
                "min_delay": 0.3,
                "max_delay": 2.0,
            },
```
> **Turn Detection** — kab user ne baat khatam ki:
> - `dynamic` mode — context ke hisaab se decide karo
> - Min 300ms se Max 2 seconds wait karo

```python
            interruption={
                "enabled": True,
                "mode": "adaptive",
                "min_duration": 0.3,
                "min_words": 0,
                "backchannel_boundary": (0.5, 1.0),
                "false_interruption_timeout": 1.5,
            },
```
> **Interruption handling** — agar user agent ko beech mein rok de:
> - `enabled=True` — interruption allow hai
> - `adaptive` — samajhda hai kab real interruption hai kab sirf "haan", "okay" hai
> - `backchannel_boundary` — "hm", "okay" jaise words ko interruption mat samjho
> - `false_interruption_timeout=1.5s` — agar galti se interrupt hua, 1.5s mein recover karo

```python
            preemptive_generation={"preemptive_tts": True},
```
> **Preemptive TTS** — agent response generate karna shuru karo **TTS se pehle hi** — latency kam karne ke liye.

```python
    await session.start(
        room=ctx.room,
        agent=Assistant(),
        room_options=room_io.RoomOptions(
            audio_input=room_io.AudioInputOptions(
                noise_cancellation=ai_coustics.audio_enhancement(
                    model=ai_coustics.EnhancerModel.QUAIL_VF_S,
                ),
            ),
        ),
    )
```
> Session start karo:
> - `room` — LiveKit room jahan call ho rahi hai
> - `agent=Assistant()` — hamara assistant
> - `noise_cancellation` — ai_coustics ka QUAIL_VF_S model background noise hatata hai

```python
    bg = BackgroundAudioPlayer()
    await bg.start(room=ctx.room, agent_session=session)
```
> Jab agent tool call kare ya soch raha ho, **background music/hold music** chalay — silence awkward lagti hai.

---

## 🔄 CONVERSATION MEIN KYA HOTA HAI — STEP BY STEP

```
┌──────────────────────────────────────────────────────────────────┐
│                    CALL SHURU HOTI HAI                           │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│  1. USER PHONE KARTA HAI                                         │
│  LiveKit Room create hoti hai (WebRTC connection)                │
│  _prewarm() already VAD load kar chuka hai                       │
│  my_agent() function trigger hota hai                            │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│  2. SYNC & SESSION SETUP                                         │
│  Cal.com se appointment types sync hoti hain                     │
│  TTS, STT, LLM, VAD instances banate hain                        │
│  AgentSession configure hoti hai                                 │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│  3. on_enter() CHALTA HAI                                        │
│  userdata = {} initialize                                        │
│  metrics listener attach                                         │
│  generate_reply() — agent KHUD greeting bolta hai               │
│  "Hi, Jassey speaking, Shifa Clinic receptionist..."             │
│  TTS ye text audio mein convert karti hai                        │
│  Audio user ke phone pe jaata hai                                │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│  4. USER BOLTA HAI (e.g., "I want to book an appointment")       │
│                                                                  │
│  ai_coustics → Background noise remove                           │
│  Silero VAD → "Haan, speech detect hui"                          │
│  MultilingualModel → "User ne baat khatam ki"                    │
│  Deepgram STT → Audio → "I want to book an appointment"         │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│  5. LLM PROCESS KARTA HAI                                        │
│  GPT-4o-mini ko milta hai:                                       │
│  - System prompt (Jassey ki instructions)                        │
│  - User ka text                                                  │
│  - Available tools list                                          │
│  LLM decide karta hai: "check_availability call karni chahiye"   │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│  6. TOOL CALL + FILLER                                           │
│  Agent pehle bolta hai:                                          │
│  "Um<break/> let me check that for you<break/> one moment."     │
│  TTS ye audio mein convert karti hai → user sunta hai           │
│  Background audio play hoti hai (hold music)                     │
│  Simultaneously: CalToolset → Cal.com API call                  │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│  7. TOOL RESULT AATA HAI                                         │
│  Cal.com returns: available slots                                │
│  LLM ye result process karta hai                                 │
│  Response generate: "Okay<break/> I have slots at 9 AM          │
│  and 11 AM tomorrow<break/> which works for you?"               │
│  TTS → Audio → User                                              │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│  8. USER CONFIRM KARTA HAI                                       │
│  Ye loop repeat hota hai:                                        │
│  VAD → STT → LLM → (tool call if needed) → TTS → Audio         │
│  Jab sab details mil jayein:                                     │
│  create_booking() call hoti hai                                  │
│  Confirmation user ko milti hai                                  │
└──────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────────┐
│  9. CALL KHATAM                                                  │
│  Agent EndCallTool use karta hai YA user phone rakh deta hai    │
│  on_exit() chalta hai                                            │
│  Session cleanup                                                 │
│  Metrics final log hoti hain                                     │
└──────────────────────────────────────────────────────────────────┘
```

-