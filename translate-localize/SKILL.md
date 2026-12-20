---
name: viralmint-translate-localize
description: Translate or dub a video into another language with ViralMint — translated burned-in captions, or a full AI voice dub. Use when the user wants to localize a video / reach a new-language audience (Spanish, Japanese, Arabic, etc.). Requires the ViralMint MCP server.
---

# Translate / Localize a Video

When the user wants their video in another language, use `tool_translate`. Decide
captions vs. full dub up front — the cost and feel are very different.

## Get the file path

`tool_translate` takes a local `file_path`:
- A file on disk → use it directly.
- A ViralMint-generated video → `get_video(video_id=<id>)` → use its `video_path`.

## Translate

`tool_translate(file_path=<path>, target_language=<code>, mode=<mode>)` → returns a
`job_id`.

- **`mode="captions_only"`** (default, cheaper) — keeps the original audio, burns
  translated word-by-word captions over it. Best when the user just needs the new
  audience to *read* along.
- **`mode="full_dub"`** — translated captions **plus** an AI voice dub in the target
  language; the music and other sound under the speech are kept (up to 30 minutes). Bills the translate
  action **and** TTS (per ~1K characters). Pass `voice_id` for the dub voice — defaults
  to `"Kore"` (Gemini 3.1 Flash TTS); `"Puck"` is the recommended male alternative.
  Best when the video must *sound* native.

## Which one

- **Captions** — the viewer should still hear the real person; quickest and cheapest.
- **`full_dub` here** — one voice for everyone, no review: right for a single narrator
  when the user wants it done in one call.
- **The desktop app's Voice Studio → Dub** — to review the translation or give each
  speaker a voice (or keep a speaker's own). The user reads and corrects every line
  before paying and sees the price on the button. Several people talking, or a
  translation that must be right, belongs there: tell the user to open it rather than
  running `full_dub`.

`target_language` is a 2-letter code — supported: `en es fr de it pt nl pl ru ja ko zh
ar hi tr sv da no fi id vi`. Tune the caption look with `caption_style` and `emoji_style`.

Then `wait_for_job(job_id, timeout_seconds=600)` → the localized mp4 is at
`output_path`.

## Multiple languages

Loop one call per language (each is an independent render and bill). Confirm the set
and the rough cost before firing several.

## Notes
- **Show the price before a full dub.** Call
  `tool_cost_estimate(tool="tool_translate", arguments={"file_path": ..., "mode": "full_dub", "target_language": ...})`
  first — full_dub adds TTS per 1K characters on top of the translate fee.
  `captions_only` is much cheaper.
- The dub voice is Google Gemini 3.1 Flash TTS (legacy OpenAI voice names like
  `marin`/`cedar` still work as aliases, auto-mapped server-side); `captions_only`
  doesn't generate any voice.
- This localizes an existing render. To make a fresh video already in another language,
  just write the script in that language and use `generate_video_studio`.
