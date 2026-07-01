# 🎬 YouTube AI Pipeline

> **Fully automated YouTube content engine** — from topic idea to live video, zero manual steps.
> Built with Claude API · ElevenLabs · ffmpeg · Telegram · YouTube Data API

---

## 🚀 What This Does

This pipeline takes a **single topic prompt** and autonomously:

1. 📝 **Generates a script** — Claude API writes structured, engaging scripts with hooks, body, and CTA
2. 🎙️ **Produces voiceover** — ElevenLabs synthesizes multi-character narration from the script
3. 🎬 **Assembles the video** — ffmpeg stitches visuals, audio, captions, and transitions
4. 📤 **Publishes to YouTube** — YouTube Data API handles title, description, tags, thumbnail, and scheduling
5. 📱 **Notifies via Telegram** — Bot reports status, lets you trigger runs remotely

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     YOUTUBE AI PIPELINE                         │
└─────────────────────────────────────────────────────────────────┘

  [Telegram Bot] ──── trigger ────▶ [Orchestrator (Python)]
       │                                      │
       │ status/logs                          │
       ◀──────────────────────────────────────┤
                                              │
              ┌───────────────────────────────┼───────────────────┐
              │                               │                   │
              ▼                               ▼                   ▼
    ┌─────────────────┐           ┌──────────────────┐   ┌──────────────────┐
    │   SCRIPT ENGINE  │           │  VOICE ENGINE    │   │  VIDEO ENGINE    │
    │                 │           │                  │   │                  │
    │  Claude API     │──script──▶│  ElevenLabs API  │   │  ffmpeg          │
    │  (claude-3-5)   │           │  Multi-character │   │  - concat clips  │
    │                 │           │  TTS synthesis   │   │  - add captions  │
    │  Prompt chain:  │           │                  │   │  - transitions   │
    │  - Hook         │           │  Voice profiles: │   │  - music layer   │
    │  - Body (3-5)   │           │  - Narrator      │   │  - thumbnail gen │
    │  - CTA          │           │  - Expert voice  │   │                  │
    └─────────────────┘           └──────────────────┘   └──────────────────┘
                                           │                      │
                                     audio files            video output
                                           │                      │
                                           └──────────┬───────────┘
                                                      ▼
                                         ┌────────────────────────┐
                                         │   PUBLISH ENGINE       │
                                         │                        │
                                         │  YouTube Data API v3   │
                                         │  - Upload video        │
                                         │  - Set metadata        │
                                         │  - Schedule publish    │
                                         │  - Add to playlist     │
                                         └────────────────────────┘
                                                      │
                                              ┌───────▼───────┐
                                              │  Telegram Bot │
                                              │  "✅ Live!"   │
                                              └───────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **AI / LLM** | Claude API (`claude-sonnet-4-6`) | Script generation, hook writing, SEO title/description |
| **Voice** | ElevenLabs API | Multi-character TTS with natural prosody |
| **Video** | ffmpeg | Assembly, transitions, captions, compression |
| **Distribution** | YouTube Data API v3 | Upload, schedule, metadata, thumbnails |
| **Remote Control** | Telegram Bot API | Trigger runs, monitor status, receive alerts |
| **Orchestration** | Python 3.11+ | Pipeline coordination, retry logic, error handling |
| **Scheduling** | APScheduler / Cron | Automated daily/weekly publishing schedule |
| **Storage** | Local / S3 | Asset storage for clips, audio, rendered videos |

---

## 📁 Project Structure

```
youtube-ai-pipeline/
├── orchestrator.py          # Main pipeline controller
├── config.py                # API keys, voice IDs, channel settings
│
├── script_engine/
│   ├── generator.py         # Claude API script generation
│   ├── prompts.py           # Prompt templates (hook, body, CTA)
│   └── formatter.py         # Script → SSML / voice cue format
│
├── voice_engine/
│   ├── synthesizer.py       # ElevenLabs API wrapper
│   ├── voice_profiles.py    # Character voice configurations
│   └── audio_processor.py   # Normalization, silence trimming
│
├── video_engine/
│   ├── assembler.py         # ffmpeg pipeline wrapper
│   ├── caption_generator.py # Auto-captions from script
│   ├── thumbnail.py         # AI-generated thumbnail creation
│   └── templates/           # ffmpeg filter graph templates
│
├── publish_engine/
│   ├── youtube_uploader.py  # YouTube Data API v3 client
│   ├── metadata_builder.py  # Claude-generated SEO metadata
│   └── scheduler.py         # Publish queue and timing
│
├── telegram_bot/
│   ├── bot.py               # Telegram bot handler
│   ├── commands.py          # /run /status /schedule /cancel
│   └── notifier.py          # Status push notifications
│
├── assets/
│   ├── backgrounds/         # Stock video clips
│   ├── music/               # Royalty-free background tracks
│   └── fonts/               # Caption fonts
│
├── output/                  # Rendered videos (gitignored)
├── logs/                    # Pipeline execution logs
├── requirements.txt
└── .env.example
```

---

## ⚡ Quick Start

### 1. Clone & Install

```bash
git clone https://github.com/nit9451/youtube-ai-pipeline.git
cd youtube-ai-pipeline
pip install -r requirements.txt
```

### 2. Configure Environment

```bash
cp .env.example .env
```

```env
# AI
ANTHROPIC_API_KEY=your_key_here
CLAUDE_MODEL=claude-sonnet-4-6

# Voice
ELEVENLABS_API_KEY=your_key_here
ELEVENLABS_NARRATOR_VOICE_ID=your_voice_id
ELEVENLABS_EXPERT_VOICE_ID=your_voice_id

# YouTube
YOUTUBE_CLIENT_ID=your_client_id
YOUTUBE_CLIENT_SECRET=your_client_secret
YOUTUBE_CHANNEL_ID=your_channel_id

# Telegram
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_CHAT_ID=your_chat_id

# Storage
OUTPUT_DIR=./output
ASSETS_DIR=./assets
```

### 3. Run the Pipeline

```bash
# Single run with a topic
python orchestrator.py --topic "Top 5 AI tools for creators in 2026"

# Run via Telegram bot
python telegram_bot/bot.py

# Scheduled mode (runs daily at 9AM IST)
python orchestrator.py --scheduled
```

---

## 🤖 Telegram Commands

| Command | Description |
|---------|-------------|
| `/run <topic>` | Trigger a new video pipeline |
| `/status` | Check current pipeline stage |
| `/schedule` | View upcoming publish queue |
| `/cancel` | Cancel current run |
| `/logs` | Get last 20 log lines |

---

## 📊 Pipeline Performance

| Stage | Avg Time | API Cost |
|-------|----------|----------|
| Script generation (Claude) | ~8s | ~$0.02 |
| Voiceover (ElevenLabs) | ~45s | ~$0.15 |
| Video assembly (ffmpeg) | ~2–4 min | $0 (local) |
| YouTube upload | ~1–3 min | $0 (quota) |
| **Total per video** | **~7 min** | **~$0.17** |

---

## 🔄 Pipeline Flow

```
Topic Prompt
     │
     ▼
[Claude API] ──▶ Script (hook + 4 sections + CTA)
     │
     ▼
[ElevenLabs] ──▶ Audio files per section
     │
     ▼
[ffmpeg] ──▶ Assembled MP4 with captions + music
     │
     ▼
[YouTube API] ──▶ Scheduled upload with SEO metadata
     │
     ▼
[Telegram] ──▶ "✅ Video live: <link>"
```

---

## 🧠 Claude API Integration

The script engine uses a **3-stage prompt chain**:

```python
# Stage 1: Hook generation
hook = claude.generate(
    system="You are a YouTube hook specialist. Write hooks that stop scrollers.",
    user=f"Write 3 hook options for: {topic}"
)

# Stage 2: Full script with selected hook
script = claude.generate(
    system="You are a YouTube scriptwriter for faceless AI channels.",
    user=f"Write a 5-minute script using hook: {selected_hook}\nTopic: {topic}"
)

# Stage 3: SEO metadata
metadata = claude.generate(
    system="You are a YouTube SEO expert.",
    user=f"Generate title, description, and 10 tags for:\n{script[:500]}"
)
```

---

## 📈 Results

- ⏱️ **7 min** average end-to-end pipeline time
- 💰 **$0.17** average cost per video
- 📅 Runs **daily** on schedule with zero manual intervention
- 🤖 **100% automated** from topic to live YouTube video

---

## 🗺️ Roadmap

- [ ] A/B test multiple hooks per video
- [ ] Auto-generate shorts from long-form content
- [ ] Analytics feedback loop (views → topic scoring)
- [ ] Multi-channel support
- [ ] Web dashboard for pipeline monitoring

---

## 📄 License

MIT License — see [LICENSE](LICENSE)

---

## 👤 Author

**Nitish Purohit** — Senior AI Engineer  
[GitHub](https://github.com/nit9451) · [LinkedIn](https://linkedin.com/in/nitish-purohit-9a5232163)

> *Built as part of @pranitz.ai — AI content automation for creators*
