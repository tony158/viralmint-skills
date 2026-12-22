---
name: viralmint-clone-my-voice
description: Clone the user's voice from a 10-30s reference clip, or design a new voice from a description, and narrate videos or voiceovers in it with ViralMint — spoken on-device (VoxCPM), a reference clip never leaves the machine. Use when the user wants "my voice" (or a voice of their own making) on a video without recording every script. Requires the ViralMint MCP server + the Voice Cloning engine (Windows / macOS Apple Silicon / Linux, 8 GB of memory).
---

# Clone My Voice (local, on-device)

When the user wants videos narrated in THEIR voice without recording every take,
register a cloned voice once, then use it anywhere a TTS voice is picked.
Everything runs on-device via VoxCPM — the reference clip is never uploaded.

## Platform gate (check first)

Voice cloning runs on **Windows (x64), macOS (Apple Silicon) and Linux** — not on Intel Macs — and needs the
Voice Cloning engine installed (Settings → Voice Cloning, ~1.5 GB one-time) on a
computer with **at least 8 GB of memory**: below that the app refuses the install
and says so. The engine speaks 30 languages; an install from before mid-December
2026 keeps the older engine (Chinese and English only) until the user presses
Update in Settings → Voice Cloning.
If a voxcpm call errors with a not-installed/unsupported message, tell the user
exactly that — don't retry.

## 1. Register the voice (once)

First ask the user to confirm the clip is their OWN voice, or that they have the
speaker's permission. Only after a yes:

`create_cloned_voice(name=<label>, consent=true, audio_path=<local clip>, transcript="")`
- `consent=true` is required — the tool refuses without it. Never pass it on your
  own judgment.
- The reference clip should be **10–30 s of ONE person speaking clearly**, no
  music or crosstalk. A video file works too — the audio is extracted.
- Alternatively pass `library_ref` to clone from a Library video's audio.
- Leave `transcript` empty and Whisper fills it automatically; pass `language`
  for non-English clips.
- Returns the voice's `id` (a uuid). `list_cloned_voices()` shows what's
  already registered — check it before creating duplicates.

### Or design a voice from a description (no recording)

When the user has no clip, or wants a voice that is not theirs or any real
person's: `voice_design_start(description=<the voice in words: age, tone,
accent, pace>, confirm_cents=<the price>)` — $0.01 for two samples, made in the
cloud from the description (call it with `confirm_cents=0` to learn the price;
never describe a real person). `voice_design_get` returns the two samples'
links for the user to LISTEN to; after they pick,
`voice_design_keep(draft_id=<id>, sample=<1 or 2>, name=<label>)` saves it
(free). The kept voice shows in `list_cloned_voices()` with kind "designed" and
is used exactly like a cloned one below, spoken on this computer.

## 2. Use the voice

- **Standalone voiceover:** `tool_voiceover(text=<script>, provider="voxcpm",
  voice_id=<the voice's id>)` → mp3.
- **Narrated video:** `generate_video_studio(script=<script>,
  tts_provider="voxcpm", tts_voice=<the voice's id>, ...)` — the whole
  Video Studio pipeline (captions, b-roll, music) narrated in the cloned voice.
- Works the same in `generate_from_downloaded` overrides
  (`tts_provider` / `tts_voice`).

## Notes
- **Synthesis is slow on CPU** (a 30 s voiceover takes 2–4 min).
  Always run via the returned `job_id` + `wait_for_job(timeout_seconds=900)`;
  warn the user long scripts take minutes.
- Pricing: registering a cloned voice is free; designing one is $0.01. Speaking
  in either: `tts:voxcpm` bills 2.5¢/1K characters **capped at 10¢ per
  generation** — synthesis itself is local. Quote with `tool_cost_estimate`.
- Consent matters: clone the user's OWN voice or a voice they have permission
  to use. Don't clone public figures.
- Manage the library: `list_cloned_voices()` / `delete_cloned_voice(voice_id)`.
  Deleting the engine keeps the clips (`cloned_voices/` survives uninstall).
