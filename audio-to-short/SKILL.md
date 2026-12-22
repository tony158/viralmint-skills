---
name: viralmint-audio-to-short
description: Turn a voice memo, podcast clip or any spoken audio into a finished captioned short with ViralMint — the user's own voice stays as the voice, and what it says drives captions + matched b-roll. Use when the user has AUDIO (not video) and wants a video from it. Requires the ViralMint MCP server.
---

# Audio → Short (bring your own voice)

When the user hands you spoken audio — a voice memo, a podcast segment, a riff
recorded on their phone — don't write a script and re-voice it with TTS. Their
audio IS the voice; ViralMint builds a Video Studio project around it (one
scene per sentence, each speaking in their recording) and renders it.

## Workflow

1. **Stage the audio.** `stage_audio_for_video_studio(audio_path=<local path>)` —
   normalizes the clip and transcribes it ONCE with local Whisper. Returns
   `{audio_id, duration, transcript, speech}`.
   - A video needs 3 seconds to 8 minutes of speech (200 MB at most). Staging
     itself takes up to 10 minutes, but `generate_video_studio` refuses a
     recording outside 3 s – 8 min with a sentence to pass on. Longer source →
     ask the user which segment, or trim first (`tool_trim`).
   - If `speech` is false (music, ambience), stop — this skill is for spoken
     audio. A song becomes a music video instead: `song_from_file(file_path=<path>,
     rights_confirmed=true)` (only after the user says the song is theirs to use)
     → `song_analyze` → `music_video_director` → `music_video_create` →
     `studio_render`; each tool's description says what it costs. For a plain
     waveform video, suggest the desktop Music Visualizer.
2. **Sanity-check the transcript.** Read it back. If the transcript is garbled
   (heavy noise), suggest `tool_audio_enhance` on the source first, then re-stage.
3. **Render.** `generate_video_studio(source_audio_id=<audio_id>,
   aspect_ratio="9:16")` → `{job_id, project_id}`. Pass `source_audio_id`
   INSTEAD of `script` — exactly one of the two. The app listens to the
   recording once more (free), cuts it at its sentences into scenes that speak
   in the user's own audio, finds b-roll for what each one says, and renders.
   - No TTS is billed in audio mode — the user's voice is the voice.
   - Price it first with `tool_cost_estimate` (same arguments). By default an
     AI image is bought for a share of scenes plus an AI thumbnail;
     `ai_image_count=0` + `thumbnail_mode="frame"` is the stock-only render.
   - The result is an editable project: the user can open
     `/stock/p/{project_id}` in the app to fix a caption or swap footage and
     render again.
   - `caption_style` ("pop" — the default — / "viral" / "classic" / "bold") and `music_enabled` work
     as usual.
4. **Wait + surface.** `wait_for_job(job_id, timeout_seconds=900)`.
   That answer is THIS job's result: `output_path` is the mp4, `app_url` opens it in
   the app, and `get_video(video_id=<output.generated_video_id>)` has the AI-drafted
   title / description / tags. Never take "the newest video" from `list_videos`:
   another job may have finished in between.
   Report the file path and the drafted metadata.

## Make it look premium

Stock b-roll is the default and adds nothing to the price. For niche or personal topics where stock looks
generic, build a media pool first — `tool_ai_image` / `tool_ai_video_clip`,
`import_clips_for_assembly` for the user's own footage — and pass
`user_clip_ids` + `generation_id` to `generate_video_studio`. See the
**"Make it look premium"** section in the `topic-to-viral-short` skill.

## Notes
- The source can also be a video file whose audio the user wants to keep —
  `stage_audio_for_video_studio` extracts the audio track from video inputs.
- Podcast → MANY clips is a different job: use the `long-video-to-clips` skill
  (viral-clip picker) instead of rendering one short per staging.
- Stock-only render is the cheap path; AI images/clips bill per generation —
  quote with `tool_cost_estimate` before paid steps.
