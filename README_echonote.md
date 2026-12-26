# 🎙️ PhoenixFlix Echo Note — Live Meeting Transcriber & Summary Report

**Live Demo:** 👉 [PhoenixFlix.Vercel.App/echonote](https://PhoenixFlix.Vercel.App/echonote)  
**Author:** Ben Tran ([PhoenixWeaver](https://github.com/PhoenixWeaver))  
**Email:** ThePhoenixFlix@gmail.com | **Website:** https://phoenixflix.vercel.app  
**README:** `README_echonote.md`

---

## 📌 Project at a Glance

**PhoenixFlix Echo Note** is a lightweight, browser-based meeting listener, live transcriber, and summary report generator built for **2+ hour meetings**. It captures microphone audio in real time, keeps every timestamped line safe in browser local storage, and exports clean **Word (`.docx`)** or **Markdown (`.md`)** reports — **no account required**, with full **English & Vietnamese** support.

---


## 📸 Screenshots

### 1. English Live Transcript & Quick Summary
![English Quick Summary](https://phoenixflix.vercel.app/echonote/echonote_EN_QuickSummary.png)

### 2. Vietnamese Voice Recognition & Quick Summary (`🌐 VI`)
![Vietnamese Quick Summary](https://phoenixflix.vercel.app/echonote/echonote_VI_QuickSummary.png)

### 3. Zero-Key Gemini AI Workflow (Copy & Paste into Logged-In Gemini Chat)
![Copy and Paste to Gemini Chat](https://phoenixflix.vercel.app/echonote/echonote_Paste2Gemini.png)

### 4. Structured Gemini AI Summary Report
![Gemini AI Summary Report](https://phoenixflix.vercel.app/echonote/echonote_GeminiSummary.png)

### 5. Auto Gemini AI Setup & Direct Summary (With API Key)
![Auto Gemini AI Setup and Usage](https://phoenixflix.vercel.app/echonote/echonote_Auto_Gemini.png)

### 6. Label Speakers (Gemini) — Audio Transcription & Speaker Roles
![Label Speakers with Gemini](https://phoenixflix.vercel.app/echonote/echonote_SpeakerRoles_Gemini.png)

### 7. Screen Awake — Prevent Screen Blackout During Long Meetings
EchoNote requests a **screen wake lock** while listening so your screen stays on. It works well on **Safari for iPhone/iPad** (iOS native SpeechRecognition support).
![Start Listening Screen Awake Safari on iPhone](https://phoenixflix.vercel.app/echonote/echonote_mobile_StartListening_screenAWAKE_Safari.jpg)

If your Android phone still blacks out (common on Huawei / Xiaomi / OPPO / HyperOS), extend your screen timeout and add Chrome to battery **"No restrictions"**. The **"● Screen awake"** indicator appears next to the timer when the wake lock is active.
![Start Listening Screen Awake](https://phoenixflix.vercel.app/echonote/echonote_mobile_StartListening_screenAWAKE.jpg)

After tapping Stop Listening with a Gemini key, speaker-labeled transcript appears in the Live Transcript box. And then run the Summary Report using Gemini.
![Start Listening Screen Awake Gemini](https://phoenixflix.vercel.app/echonote/echonote_mobile_StartListening_screenAWAKE_Gemini.jpg)

### 8. (Alternative) Upload Audio — Transcribe Existing Recorded Files
![Upload Audio Mobile](https://phoenixflix.vercel.app/echonote/echonote_mobile_upload.jpg)

Tap **Upload Audio** in the Live Transcript header to open your phone's Media picker.
![Upload Audio Report](https://phoenixflix.vercel.app/echonote/echonote_mobile_upload_report.jpg)

Choose the saved `.webm` / `.mp3` / `.wav` file, then tap **Label Speakers (Gemini)** or **Diarize Recorded Audio** to transcribe it into the Live Transcript box.

### 9. Optional Speaker Diarization Provider & API-Key Sign-Up Links
![Optional Diarization Provider and API-Key Links](https://phoenixflix.vercel.app/echonote/echonote_DiarizationProvider_Optional.png)

### 10. One-Click Export to Microsoft Word (`.docx`)
![Exported Word Document](https://phoenixflix.vercel.app/echonote/echonote_Export2Docs.png)

## 🚀 Advantages (For Job Project Demo)

| # | Advantage | Why It Matters |
|---|-----------|----------------|
| 1 | **Zero Account / No Login** | Users can start transcribing immediately without registration, email, or password — zero friction onboarding. |
| 2 | **100% Client-Side Processing** | Speech-to-text runs in the browser (Web Speech API); Quick Summary works fully offline — no backend server required for core features. |
| 3 | **Built for Long Meetings (2+ Hours)** | Continuous live transcription with automatic seamless restart on browser silence/timeout pauses; crash-safe auto-save to localStorage means nothing is lost on refresh. |
| 4 | **Bilingual English & Vietnamese** | One-click `🌐 EN` / `🌐 VI` toggle switches both UI and microphone recognition (`en-US` / `vi-VN`) — addresses a gap where many tools struggle with Vietnamese voice recognition. |
| 5 | **Real `.docx` Export (Zero Dependencies)** | Generates a genuine Microsoft Word file containing Meeting Title, Summary Report, and Full Transcript — ready to email or archive, with no external libraries. |
| 6 | **Flexible AI Summary Modes** | **Quick Summary** (fully offline, no API key) + **AI Summary via Gemini** (auto mode with API key OR zero-key copy-paste mode for users without a key). |
| 7 | **Speaker Role Labeling** | Built-in **Label Speakers (Gemini)** replaces transcript with `[HH:MM:SS] [Speaker N]` lines; optional external providers **Deepgram** and **AssemblyAI** supported. |
| 8 | **Audio Backup & Upload Transcription** | Speech-optimized `.webm` audio backup (24 kbps, ~180 KB/min) saved by default; existing recordings can be uploaded and transcribed later. |
| 9 | **Screen Wake Lock** | Keeps screen awake during long meetings (works well on Safari for iPhone/iPad); prevents blackout on Android HyperOS with battery unrestriction. |
| 10 | **Privacy-First by Design** | All data (transcript, API keys, settings) stored in browser `localStorage` only — never sent to a PhoenixFlix server. |


---

## ⚡ Tech Advantages & Stack

### Core Technologies

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | HTML5 / CSS3 / Vanilla JavaScript | No framework dependency; runs anywhere a modern browser runs. |
| **Speech Recognition** | Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`) | Real-time microphone-to-text in Chrome & Edge. |
| **Audio Recording** | MediaRecorder API | Speech-optimized `.webm` capture at 24 kbps (~180 KB/min). |
| **Styling** | CSS Variables (dark/light themes) | Responsive, theme-aware UI with `backdrop-filter` and smooth scrolling. |
| **Markdown Rendering** | [marked.js](https://marked.js.org/) (CDN) | Converts embedded README/markdown to HTML client-side. |
| **Syntax Highlighting** | [highlight.js](https://highlightjs.org/) (CDN) | Code block styling in rendered output. |
| **Word Export** | Custom zero-dependency `.docx` generator | Real Office Open XML `.docx` output — no `docx` npm package needed. |
| **Clipboard** | `navigator.clipboard` + `execCommand("copy")` fallback | Reliable copy-to-clipboard across browsers. |
| **Screen Wake Lock** | Wake Lock API | Prevents screen dim/lock during active listening sessions. |
| **AI Integration** | Google Gemini (Flash / Flash-Lite / Pro) | AI-powered summaries and speaker labeling via direct browser API calls. |
| **Optional Diarization** | Deepgram (`nova-3`) & AssemblyAI | External speaker diarization providers with separate API keys. |
| **Storage** | Browser `localStorage` | Persists meeting title, transcript, summary, keys, and language settings locally. |

### Key Technical Highlights

- **Continuous Transcription with Auto-Restart:** The Web Speech API often pauses on silence or timeouts. Echo Note detects this and seamlessly restarts recognition so long meetings are not interrupted.
- **Crash-Safe Auto-Save:** Every transcript update is written to `localStorage` in real time. A page refresh or accidental close does not lose captured notes.
- **Speech-Optimized Audio Bitrate:** 24 kbps `.webm` (~180 KB/minute) keeps audio files small enough for inline Gemini uploads (up to ~15 MB / ~80 minutes) while remaining intelligible for diarization.
- **Tab/Meeting Audio Mixing (Headphone Mode):** Optional Chrome/Edge tab/window/screen capture mixes remote meeting audio with the local microphone — essential when participants wear headphones and mic-only capture misses remote voices.
- **Zero-Key Gemini Workflow:** Users without a Gemini API key can copy a structured prompt + transcript and paste it into a logged-in Gemini chat — AI summarization with no key management.
- **Direct Browser-to-Provider API Calls:** Gemini, Deepgram, and AssemblyAI are called directly from the browser. This keeps the architecture serverless and simple (note: a server-side proxy is recommended for production secret management).
- **Bilingual Language Mapping:** Vietnamese (`vi` / `vi-VN`), English US (`en-US` / `en-US`), and English UK (`en-GB` / `en_uk`) are mapped across Web Speech API, Deepgram, and AssemblyAI.

---

## 🎯 Who Is This For

- **Project teams & homies** in 2-hour syncs — every decision, deadline, and action item is captured with `HH:MM:SS` timestamps.
- **Vietnamese & bilingual speakers** — one of the few tools with solid `vi-VN` speech recognition and Vietnamese summaries.
- **Students** — capture lectures and group study sessions; turn them into structured study notes.
- **Teachers** — summarize classes, workshops, and parent-teacher meetings without manual note-taking.
- **Secretaries & executive assistants** — export formatted Word meeting minutes (Summary Report + Full Transcript) ready to email or archive.

---

## 📖 User Instruction Guide

### 1. Get Started

1. Open **[PhoenixFlix.Vercel.App/echonote](https://PhoenixFlix.Vercel.App/echonote)** in **Google Chrome** or **Microsoft Edge** (desktop recommended).
2. Enter a **Meeting Title** and choose `🌐 EN` or `🌐 VI` (or set **Microphone Language** manually).
3. **Save audio (.webm)** is checked by default — this gives you a downloadable audio backup and enables **Label Speakers (Gemini)** during or after listening.
4. For headphone meetings, optionally check **Capture Tab/Meeting Audio (for headphone meetings)** before starting; Chrome/Edge will ask which tab, window, or screen to share.

### 2. Start & Stop Listening

5. Click **🎤 Start Listening** and allow microphone access.
   - On mobile, confirm the **"● Screen awake"** indicator appears next to the timer. If it does not, tap Start Listening again.
6. Click **■ Stop Listening** when finished.
   - If you have a Gemini API key, you can click **Label Speakers (Gemini)** directly to get speaker-labeled output.

### 3. Transcribe an Existing Recording

7. Tap **Upload Audio** and choose a saved `.webm` / `.mp3` / `.wav` file from your device's media picker.
8. Tap **Label Speakers (Gemini)** or **Diarize Recorded Audio** to transcribe it into the Live Transcript box.

### 4. Speaker Diarization (Optional External Providers)

9. Expand **"Would you like to try Diarization Provider for Speaker Roles...?"**
10. Choose **Deepgram** or **AssemblyAI**, paste the provider API key, and click **Verify**.
11. Click **Diarize Recorded Audio** (available after you stop listening and the recording is finalized).

### 5. Generate a Summary Report

12. Choose one of two modes:
    - **⚡ Quick Summary** (100% offline, no API key): Extracts Key Topics, Key Highlights, Action Items & Next Steps, and Open Questions locally in the browser.
    - **✨ AI Summary (Gemini):**
      - **Auto mode (with API key):** Paste your Gemini key, click **Verify**, then click **AI Summary (Gemini)**. It sends the transcript to `gemini-3.5-flash-lite` and fills the Summary Report box directly.
      - **Zero-key mode (no API key):** Automatically copies the structured prompt + transcript and opens a "Ready to Paste into Gemini Chat" popup — press `Ctrl+V` in your already-logged-in Gemini chat.

### 6. Export & Share

13. Review or edit the text if needed, then click:
    - **Export Word (.docx)** — generates a real Word file with Meeting Title, Summary Report, and Full Transcript.
    - **Export .md** — download as Markdown.
    - **Copy** — copy transcript/summary to clipboard.


---

## 📱 Mobile Setup & Workarounds

Mobile browsers handle `SpeechRecognition` differently from desktop Chrome/Edge and always require **`https://`** for microphone access.

### If Live Transcript Shows No Text

- **Easiest workaround:** Tap inside the **Live Transcript (Editable)** box and use your phone's keyboard mic (Gboard on Android / Dictation mic on iPhone) to dictate live text directly into the editor, then run Quick Summary or Export Word.
- **Automatic fallback:** On some Android devices, if `SpeechRecognition` receives no audio for 4 seconds, the app automatically switches to `MediaRecorder` audio-recording mode. If you entered a Gemini/Deepgram/AssemblyAI key, tapping Stop Listening transcribes the recording automatically.

### Keep Screen Awake (Prevent Blackout)

1. Extend screen timeout: **Settings → Display → Screen timeout → 10 minutes** (or longer).
2. Unrestrict Chrome battery: **Settings → Apps → Manage apps → Chrome → Battery → No restrictions**.
3. Keep Echo Note in the foreground — do not switch apps while listening.
4. Watch for the **"● Screen awake"** indicator next to the timer; if it disappears, tap Start Listening again.

---

## 🔒 Data, Privacy & Browser Requirements

- **Local Storage Only:** Meeting title, transcript, summary, UI language, speech language, Gemini API key, diarization provider, and diarization API key are stored in browser `localStorage` — never on a PhoenixFlix server.
- **Browser Support:** Live microphone transcription requires **Google Chrome** or **Microsoft Edge** (over `https://` or `localhost`) with internet access for the browser's speech service. Firefox or Safari can still paste a transcript to summarize and export to Word.
- **Audio Backup:** Kept temporarily in browser memory; click **Download Audio** before closing or refreshing the tab.
- **Diarization Privacy:** Deepgram or AssemblyAI receives the full recorded audio only when you click **Diarize Recorded Audio**. API keys are stored in browser `localStorage` — do not use this direct-browser workflow on shared devices or for production secrets.

---

## 🛠️ Troubleshooting

| Issue | Fix |
|-------|-----|
| Microphone permission denied | Use Chrome/Edge over `https://` or `localhost`; choose **Allow while visiting the site** and reload. |
| Vietnamese recognition inaccurate | Confirm **Vietnamese (Tiếng Việt)** is selected (toggle `🌐 VI`) and restart listening. |
| Clipboard copy fails | Use the popup's **Copy Prompt** button (includes legacy fallback) or select and copy manually. |
| External `Diarize Recorded Audio` disabled | Ensure **Save audio (.webm)** is on (default), stop listening, then click **Diarize Recorded Audio**. |
| API key verification error | Confirm the key matches the selected provider and has active access; click **Verify** to test. |
| No speech detected | Click **Download Audio** and play `meeting_audio.webm` to confirm mic capture; verify selected language matches the meeting. |
| Upload size / CORS error | Use Chrome/Edge over `https://` or `localhost`. Gemini supports up to 15 MB inline (~80 min at 24 kbps); record shorter segments for longer meetings. |

---

## 📄 Disclaimer & Links

> **© 2026 PhoenixFlix Echo Note.** Built for homies, students, teachers, secretaries, and teams.

- 🌐 **Web App:** [PhoenixFlix.Vercel.App/echonote](https://PhoenixFlix.Vercel.App/echonote)
- 💻 **GitHub:** [PhoenixWeaver](https://github.com/PhoenixWeaver)
- 📧 **Email:** ThePhoenixFlix@gmail.com
