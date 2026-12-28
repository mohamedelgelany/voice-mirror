# VoiceMirror

A bilingual Arabic/English, mobile-first progressive web app for practicing presentations, interviews and spoken English. It analyzes real recordings locally with the Web Audio API and a transparent acoustic-energy algorithm. No backend, account, paid API or npm packages required.

## Features

- Record from the microphone (up to 3 minutes), or import a supported audio file (up to 30 MB and 5 minutes).
- Live microphone-level visualization and playback.
- Recording duration, estimated acoustic activity, internal quiet gaps of at least 0.6 s, mean/longest pause, RMS digital level (dBFS), and near-clipping percentage.
- Transcript-based word count, overall words per minute, potential fillers, and repeated words. Paste the actual transcript or use your phone keyboard dictation. Automatic transcription is **not included** in the local version.
- Three practice modes: university presentation, job interview, English speaking.
- Practical rule-based suggestions (not an AI model or personality/clinical score).
- Save the latest 100 numeric session summaries locally, view history and download a JSON summary. Audio and transcripts are not persisted by the app.
- PWA manifest, installation icons, offline app-shell caching, responsive RTL/LTR interface.

## النشر على GitHub Pages والآيفون

1. فك ضغط الملف.
2. أنشئ Repository جديد على GitHub باسم `voice-mirror`.
3. ارفع محتويات المشروع إلى جذر المستودع، بما فيها مجلد `icons` وملف `.nojekyll`.
4. افتح Settings → Pages، واختر Deploy from a branch، ثم `main` و `/ (root)`، واحفظ.
5. بعد النشر افتح الرابط الذي يعرضه GitHub Pages (مثال: `https://YOUR_USERNAME.github.io/voice-mirror/`) عبر Safari.
6. امنح إذن الميكروفون عند التسجيل. جرّب تسجيلًا قصيرًا ثم اضغط Analyze recording.
7. من Safari اضغط Share → Add to Home Screen ثم Add.
8. بعد أول تحميل ناجح وتخزين ملفات التطبيق، جرّب فتحه في وضع الطيران. التحليل المحلي لا يحتاج اتصالًا، لكن دعم التسجيل وملفات الصوت يعتمد على النظام والمتصفح.

## Local development

```bash
python3 -m http.server 8000
```

Visit `http://localhost:8000/` on the same computer. The microphone and PWA features require HTTPS or localhost. Plain HTTP over a LAN IP is usually not considered a secure context. Do not double-click the HTML file as a substitute for hosting.

## How analysis works

The audio file is decoded into PCM by Web Audio. Across all channels, the analyzer computes RMS energy in 25 ms frames, an adaptive threshold based on the 15th and 90th percentile energies (with a small absolute floor), a percentage of frames above the threshold, and internal runs below the threshold. Leading and trailing quiet are excluded from pause count. Internal gaps lasting at least 0.6 seconds count as pauses. Digital RMS dBFS and the fraction of near-clipping samples (absolute value >= 0.99) are calculated independently. The waveform report represents aggregated energy, not a transcript.

These are **proxies for acoustic activity**, not reliable voice activity detection. Music, background noise, automatic gain control, microphone differences, quiet speech, breathing, and room acoustics can skew results. The dBFS number is a digital recording level, not calibrated physical sound pressure level (dB SPL). No personality, emotion, medical, accent or confidence score is inferred.

Transcript word count uses Unicode tokenization with Arabic diacritic normalization. Overall WPM = transcript words / full recording minutes, including pauses. Potential fillers use a small Arabic/English dictionary; repeated words exclude a small common-word list. Words such as "يعني" can be meaningful, so interpret the lists in context. If no transcript is supplied, WPM and fillers are marked unavailable. The pace guidance uses broad practice heuristics, not universal standards.

## Privacy and technical limitations

- App source sends no recordings or transcripts to a server, and loads no external scripts, fonts or analytics. All analysis is in the browser. The host still receives normal web requests.
- Recordings are retained in page memory via Blob URLs until replaced, cleared or the page closes; saving results persists **only numeric summary information**. Memory erasure is not guaranteed. Clearing history removes its localStorage entry. Downloading JSON creates a separate local file.
- Keyboard dictation is optional and follows the OS's own privacy/network behavior. The app does not activate or implement cloud transcription.
- Browser microphone permission, MediaRecorder, supported output codec, Web Audio decoding, and offline storage policies vary. Use the import fallback if recording is unavailable. Export an iPhone Voice Memos file to Files and import if supported by Safari. Unsupported codecs or files above the limits are rejected.
- The app does not grade semantic accuracy, pronunciation, emotion, confidence, or interview correctness. Future optional ASR could be implemented with a licensed on-device model, or an explicit backend with user consent and disclosed privacy practices.

## Tests

Node.js 24+; no dependencies:

```bash
node --test tests/analysis.test.cjs
node --check app.js
node --check sw.js
```

Tests cover synthetic recording energy, internal and edge silence, short gaps, clipping, Arabic/English text features, missing transcripts, and invalid input.

### Manual iPhone smoke test

- Open HTTPS URL in Safari, switch language between Arabic and English.
- Choose a practice prompt and allow microphone access. Record 10–20 seconds with a quiet gap of two seconds.
- Stop and play the recording; add its matching transcript and analyze. Confirm WPM and pause results are plausible.
- Update the transcript, save a result, check history, export JSON, and clear the history.
- Import a 10-second audio file and repeat.
- Add to Home Screen and test initial caching, then try airplane mode.
- Test denied microphone permission and unsupported file format.

Physical-iPhone testing is not part of this delivery; browser support is not guaranteed.

## Files

- `index.html` – screen structure
- `style.css` – dark purple mobile UI
- `app.js` – recording, imports, UI, translations and state
- `analysis.js` – pure signal and text analysis
- `manifest.webmanifest`, `sw.js`, `icons/` – installable PWA support
- `tests/` – automated deterministic tests
