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
  Best when the video must *sound* native. **It runs only with `confirm_cents`**, the most
  the user agreed to pay (see "Show the price before a full dub" below).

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
- **Show the price before a full dub.** A dub is priced by its lines, known only once
  the video is translated. Call `tool_translate(..., mode="full_dub", confirm_cents=0)`
  first (always send the 0: an app older than 2026-12-23 has no such argument and refuses
  the call, where a call without it would start the dub): nothing starts, and the
  answer's `price_cents` is a guess for this file that errs high. If that call is refused
  for the argument itself, the app is older: do not retry without it; tell the user the
  `tool_cost_estimate` figure for the same call and get their yes before running it. Tell the user, then call again with `confirm_cents` = the
  most they agree to pay. The job stops before any voice is bought if the real price is
  higher: it fails with `output.price_cents` (the real price), and a call with that
  figure makes the same dub. `captions_only` is a flat $0.03 and needs no confirm.
  The Library door (`run_tool_on_asset(tool="translate")`) makes captions only.
- The dub voice is Google Gemini 3.1 Flash TTS (legacy OpenAI voice names like
  `marin`/`cedar` still work as aliases, auto-mapped server-side); `captions_only`
  doesn't generate any voice.
- This localizes an existing render. To make a fresh video already in another language,
  just write the script in that language and use `generate_video_studio`.
