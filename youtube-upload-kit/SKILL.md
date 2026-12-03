---
name: viralmint-youtube-upload-kit
description: Build the complete YouTube upload kit for a finished video with ViralMint — SEO title/description/tags, chapter markers, an .srt subtitle file and a thumbnail anchored to a real frame. Use when the user is about to publish a video and wants the metadata + packaging done. Requires the ViralMint MCP server.
---

# YouTube Upload Kit

When the user says "I'm uploading this — get it ready", produce the four things
every upload needs: metadata, chapters, subtitles, thumbnail. All from the one
file, mostly in parallel.

## Get the file path

- A file on disk → use it directly.
- A ViralMint-generated video → `get_video(video_id=<id>)` → `video_path`.

## The kit (run 1-3 concurrently, then the thumbnail)

1. **SEO metadata.** `tool_metadata(file_path=<path>)` — Whisper transcribes,
   AI writes a YouTube title (<70 chars), description, 5-10 tags and a TikTok
   caption. `wait_for_job` → read `output.metadata`. If the user has a script
   or transcript on hand, pass it as `text=` instead — skips the transcription.
2. **Chapters (long-form only).** `tool_auto_chapters(file_path=<path>)` —
   5-15 topical chapters with timestamps, formatted for the YouTube
   description. Read `output.chapters` after `wait_for_job`. Skip for Shorts.
3. **Subtitles.** `tool_subtitles(file_path=<path>, format="srt")` — the
   uploadable .srt cue file (YouTube Studio → Subtitles). `output_path` has
   the file. Use `format="txt"` if the user just wants the transcript.
4. **Thumbnail — anchor to a real frame.**
   - `preview_frames(video_id=<id>, n=6)` to SEE candidate moments, then
     `thumbnail_from_frame(video_id=<id>, timestamp=<best>, title_text=<hook>)`
     for a thumbnail built from actual content, or
   - `tool_ai_thumbnail(file_path=<path>, title=<hook>, variations=2)` for the
     AI-generated treatment (the video's middle frame is the base; faces stay
     recognizable). Show the user the options; render more variations only on
     request.

## Deliver

Present as one upload-ready block: title, description (chapters pasted in),
tag list, TikTok caption, plus the .srt and thumbnail file paths. The user
copy-pastes into YouTube Studio — ViralMint never uploads on their behalf.

## Notes
- Everything except AI-thumbnail variations is transcription + a small AI call —
  cheap. Quote with `tool_cost_estimate` if the user asks.
- For a batch ("prep my last 3 videos"), confirm the list via `list_videos`
  first, then run kits sequentially so results stay clearly grouped.
- Title feels weak? `tool_metadata(topic=...)` with a sharper topic line, or
  iterate just the title in chat — regenerating metadata is cheap.
