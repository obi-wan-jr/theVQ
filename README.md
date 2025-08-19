# 📖 Bible TTS & Video Generator

A modern web app for generating **text-to-speech audio** and **videos** from Bible passages using custom voice models via [Fish.audio](https://fish.audio). Built for Raspberry Pi with a sleek dark theme.

🎯 Features:
- Text-to-speech with user-defined voice models
- Bible passage fetching (via [bible-api.com](https://bible-api.com))
- Audio & video output (image/video background + voiceover)
- Batch job queue with progress tracking
- Persistent memory bank (Cline/Cursor-compatible)
- Dark "midnight" UI (TailwindCSS)
- Hosted on Raspberry Pi via PM2

🔧 Built with:
- Node.js + Express (backend)
- Vanilla JavaScript + TailwindCSS (frontend)
- Fish.audio API (TTS)
- FFmpeg (video merging)
- PM2 (process management)

---

## 🚀 Quick Start

### 1. Clone the repo
```bash
git clone https://github.com/your-username/bible-tts-app.git
cd bible-tts-app
