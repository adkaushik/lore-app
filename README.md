# Lore — Local Recorder for macOS

> **Preview build · early access**

Lore records your meetings, transcribes them locally, summarizes them with
an on-device LLM, and lets you ask questions of any past meeting. Audio
never leaves your Mac. Transcripts never leave your Mac. AI runs on your
Mac.

🌐 **Full feature tour and walkthrough:** <https://project-renyj.vercel.app/>

---

## Download

Grab the latest preview DMG from the [**Releases page →**](https://github.com/adkaushik/lore-app/releases/latest)

| Requirement | What you need |
|---|---|
| macOS | 14.0 (Sonoma) or later |
| CPU | **Apple Silicon only** — M1, M2, M3, M4. Intel Macs are not supported (the LLM uses MLX). |
| Disk | ~20 MB for the app, ~1 GB total after first-run model downloads |
| RAM | Comfortable on 8 GB Macs |

---

## Install

The app isn't notarized by Apple yet (notarization needs a $99/year Apple
Developer account). macOS will block the first launch unless you opt in
explicitly. **Don't double-click the first time.**

1. Open `Lore.dmg` and drag **Lore** into your **Applications** folder. Eject the DMG.
2. In Applications, **right-click Lore.app → Open** (NOT double-click).
3. Click **Open** in the *"developer cannot be verified"* dialog. The default *Move to Trash* button is what blocks you — pick **Open**.
4. Subsequent launches: just double-click as normal.

If the right-click menu doesn't show **Open**, fall back to:
**System Settings → Privacy & Security**, scroll to the bottom — you'll see *"Lore.app was blocked"* with an **Open Anyway** button next to it.

---

## Permissions

Lore needs two permissions, granted on first recording attempt (`⌘R`):

- **Microphone** — captures your voice. Required.
- **Screen & System Audio Recording** — captures the audio playing through your speakers (the other people on the call). Required for full meetings; without it Lore only records you.

If you accidentally denied either, fix in:
**System Settings → Privacy & Security → Microphone** *(and Screen & System Audio Recording)* → flip Lore's toggle on, quit and relaunch.

---

## What it does

- 🎙 **Dual-channel capture** — mic + system audio recorded simultaneously, mixed cleanly with neural echo cancellation (DTLN-aec on the Apple Neural Engine).
- ✍ **On-device transcription** — Whisper (`tiny.en` / `base.en` / `small.en`, your pick).
- ✨ **AI summaries** — Llama 3.2 1B (4-bit) generates structured notes the moment a transcript lands.
- 💬 **Q&A** — ask questions about any meeting. Conversation history persists.
- 🔍 **Cross-meeting search** — `⌘K` from anywhere; SQLite FTS5 ranks results by relevance and jumps to the matching segment.
- 🎵 **Word-level karaoke** — transcript highlights the current word as audio plays. Click any word to seek there.

---

## Privacy

- Audio: stays on disk
- Transcripts: stay on disk
- Summaries / Q&A: generated locally, never sent anywhere
- Network usage: only on first run, to download the Whisper and Llama models from Hugging Face. After that, fully offline.

Everything Lore stores lives at:
```
~/Library/Application Support/Lore/
```
Delete that folder and it's like Lore was never installed.

---

## Reporting issues

- Notice something broken, weird, or surprising? Open an [issue](https://github.com/adkaushik/lore-app/issues), or message me directly however you got the link to this build.
- Helpful info: macOS version, Mac model (e.g. *MacBook Air M2*), what you were doing, screenshot if visual.

---

## What's *not* in this build yet

This is a preview, so a few rough edges are deliberate:

- Not notarized — requires the Gatekeeper bypass on first launch (see install steps above).
- Whisper model selector is in the post-recording panel; pre-selecting in Settings ahead of time isn't surfaced everywhere yet.
- Auto-update isn't wired up — every new preview build needs a manual download + drag-replace.

Future builds will tighten these up.
