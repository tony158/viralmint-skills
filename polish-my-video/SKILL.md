---
name: viralmint-polish-my-video
description: Polish a raw or existing video into a post-ready short with ViralMint — auto-reframe to vertical, clean the audio, cut dead air, burn animated captions, add b-roll, watermark. Use when the user ALREADY HAS a video (a local file or a ViralMint-generated one) and wants it cleaned up / made TikTok-ready, not generated from a script. Requires the ViralMint MCP server.
---

# Polish My Video

When the user has a video already and wants it to look professional, don't
re-generate it — run it through ViralMint's editing tools. The fastest path is one
`tool_chain` call with a preset; reach for individual tools only for one-off needs.

## Get the file path

The editing tools take a local `file_path`:
- A file on disk → use that path directly.
- A ViralMint-generated video → `get_video(video_id=<id>)` (or `list_videos`) and use
  its `video_path`.
- A file not yet in ViralMint → it still works by path; only `import_local_video` if
  you also want it in the library for generation/clipping.

## One-call polish (preferred) — `tool_chain`

`tool_chain(file_path=<path>, preset=<preset>)` runs several tools in the right order
and returns a `job_id`. Pick the preset that matches the source:

| Preset | Does | Use for |
|---|---|---|
| `tiktok_ready` | reframe → audio_enhance → captions | A landscape talking-head you want vertical, clean and captioned |
| `studio_polish` | audio_enhance → remove_silence → captions | Already-vertical footage that needs tightening + captions |
| `podcast_to_short` | reframe → remove_silence → captions | A long talking clip → a tight vertical short |
| `brand_kit` | audio_enhance → watermark | Brand a clip — **requires a logo in Settings → Brand Kit** (else 400) |

Custom order instead of a preset:
`tool_chain(file_path=<path>, steps=["reframe","audio_enhance","remove_silence","captions","watermark"])`
(canonical order is enforced regardless of how you list them). Pass `caption_style`
("pop" / "viral" / "classic" / "bold" — `list_caption_styles` has every id) and `emoji_style` to tune the captions step.

Then `wait_for_job(job_id, timeout_seconds=600)` → the finished mp4 is at the
terminal payload's `output_path` (no `tool_download_result` needed).

## Individual tools (one-off needs)

All take `file_path` and return a `job_id` (→ `wait_for_job` → `output_path`):
- `tool_reframe` — 16:9 → 9:16 with face/motion tracking
- `tool_audio_enhance` — denoise + normalize loudness to broadcast level
- `tool_remove_silence` — cut gaps/dead air between spoken words
- `tool_captions` — word-by-word animated captions (`style`, `emoji_style`)
- `tool_auto_broll` — overlay stock cutaways on a talking-head (`density`)
- `tool_auto_zoom` — subtle zoom pulses on spoken words
- `tool_sfx` — sound effects on the video's cuts and the speech's numbers, exclamations and pauses, any language (`style`)
- `tool_watermark` — burn a logo (`logo_path`, `position`, `opacity`, `size_pct`)
- `tool_speed` — speed up / slow down (`speed` 0.25–4.0, `keep_pitch`)
- `tool_gif` — export a GIF (`fps`, `width`, `start_seconds`, `duration_seconds`)
- `tool_metadata` — SEO title / description / tags / TikTok caption (read `output.metadata`
  after `wait_for_job`)
- `tool_auto_chapters` — YouTube chapter markers for long-form (read `output.chapters`)
- `tool_ai_thumbnail` / `thumbnail_from_frame` — a thumbnail (the frame-based one uses a
  real frame; pick the timestamp with `preview_frames` first)

## Notes
- Editing runs **locally and is free** (FFmpeg/Whisper): every `tool_chain` step, and
  reframe, audio clean-up, silence removal, captions, zoom, sound effects, watermark,
  speed, GIF and metadata on their own. The steps that call an AI model are paid:
  `tool_auto_broll` ($0.03), `tool_auto_chapters` ($0.01), `tool_ai_thumbnail` ($0.03).
  For those, `tool_cost_estimate(tool=..., arguments={...})` first.
- `brand_kit` / `tool_watermark` need a logo saved in Settings → Brand Kit — say so if
  it errors with 400.
- Don't re-encode needlessly: if the user only wants captions, call `tool_captions`, not
  a full chain.
