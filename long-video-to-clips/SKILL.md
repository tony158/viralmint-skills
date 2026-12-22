---
name: viralmint-long-video-to-clips
description: Repurpose a long video or podcast into several export-ready captioned clips with ViralMint's AI viral-clip picker. Use when the user gives a long YouTube/podcast link (or an already-downloaded video) and wants short clips. Requires the ViralMint MCP server.
---

# Long Video / Podcast → Clips

When the user wants short clips from a long video, let ViralMint's AI clip picker
choose the moments — don't slice by fixed time.

## Workflow

**One call for a link:** `clips_from_link(url=<url>)` (or `downloaded_video_id=`)
downloads when needed and cuts the clips in one job — then `wait_for_job` and
`list_clips(source_video_id=<output.source_downloaded_id>)`. Use the steps below
when you need to qualify the video first or pin exact moments.

1. **(Optional) Qualify first.** `extract_video_metadata(url=<url>)` is a fast, free
   probe — confirm the duration and that the video isn't private/region-blocked before
   committing to a full download. For a known long-form video, `extract_video_chapters(
   url=<url>)` returns the creator's chapter markers (often the best natural clip
   boundaries — see "Pin exact moments" below).
2. **Get the source local.**
   - If it's a URL: `download_video(urls=[<url>])` then `wait_for_job(timeout_seconds=300)`.
     (`extract_audio_from_video` is smaller and faster for a transcript, but the clip
     picker needs the video: it refuses an audio-only row.)
   - If it's already a `downloaded_video_id` (from `list_downloaded`): skip this step.
3. **Pick the viral moments.** `extract_viral_clips(downloaded_video_id=<id>,
   max_clips=5, caption_style="viral")` → returns a job_id. The picker runs Whisper, then
   scores transcript segments for hook strength and self-contained payoff. Tune it:
   - `user_query` + `query_mode="rank"` — bias toward a theme (e.g. "focus on the
     AI-safety argument") and still get the strongest clips. Without `query_mode="rank"`
     the query is a hard filter: no matching moment means ZERO clips.
   - `genre` — `podcast` / `interview` / `qa` / `vlog` / `tutorial` / `lecture` / `reaction`
     / `gaming`, so the picker knows the format.
   - `target_platform` — `tiktok` / `youtube_shorts` / `reels` / `linkedin` / `twitter`.
   - `remove_silence=true` — strip dead air + filler for tighter clips.
   - `caption_style` — `viral` / `classic` / `bold` / `neon` / `karaoke` / `glow` /
     `minimal` / `none`; `emoji_style` — `none` / `minimal` / `moderate` / `heavy`.
   - `min_duration` / `max_duration` — keep clips inside a length window.
   - `whisper_quality` — `fast` / `balanced` (default) / `accurate` / `best` (~5× speed
     spread); use `fast` for a quick pass, `accurate` for a final cut.
   - `force_vertical=true` — blur-fill a landscape source into 9:16.
4. **Wait.** `wait_for_job(job_id=<job>, timeout_seconds=600)` (Whisper-bound; a
   10-min source is ~1–3 min).
5. **Review + export.** `list_clips(source_video_id=<id>)` shows each clip with its
   `clip_virality_score`, `clip_hook_type` and AI title. Filter to the best with
   `min_virality_score=8`, or by `hook_type`. `get_clip(clip_id=<id>)` adds the
   transcript `script`. Then `bulk_export_videos(video_ids=[...])` for one ZIP of
   captioned mp4s, or `repurpose_for_platforms(video_id=<id>)` per clip for
   multi-aspect variants. Report the file paths + the AI-drafted titles.

## Pin exact moments (no AI picker)

When the user names specific timestamps — or you got chapters from step 1 — use
`extract_manual_clips(downloaded_video_id=<id>, time_ranges=[{"start": "12:30",
"end": "13:45"}, ...])`. Same captioning/options as the AI picker, but it cuts exactly
where you say (start/end accept seconds or "MM:SS" / "HH:MM:SS"). Chapter boundaries from
`extract_video_chapters` map straight onto `time_ranges`.

## Notes
- Price: the AI Auto-cut is $0.02 flat per run, whatever the number of clips. A link
  that has to be downloaded first adds $0.01 (a link already in the Library is not
  charged again). `extract_manual_clips` and `suggest_clips` are free.
- Everything except the clip-scoring AI call runs locally — the source video and
  transcript never leave the machine.
- `download_subtitles(url=<url>)` grabs the creator's captions (no Whisper, no download)
  when you just want to read the transcript to decide `user_query` or which chapters to clip.
- Ask for more or fewer clips; `max_clips` is adjustable (videos under ~20s become one
  whole-video clip).
- Clips are never watermarked.
