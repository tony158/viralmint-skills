---
name: viralmint-topic-to-viral-short
description: Create a viral short-form video from a topic using ViralMint. Use when the user wants a finished short/Reel/TikTok and gives a topic or niche rather than a full script — the agent writes a hook-driven script grounded in what's already going viral, then renders it. For a premium look, blend AI images + AI video clips + the user's own clips with stock (see "Make it look premium"). Requires the ViralMint MCP server.
---

# Topic → Viral Short

When the user asks for a short video from a topic (not a finished script), do NOT
just generate from a blank prompt. Ground the script in a real breakout first —
that is what makes the output good.

## Workflow

1. **Find a proven breakout.** Call `find_breakouts(niche=<topic/niche>, threshold=5)`.
   Pick the top result (highest virality_score, ideally `is_downloaded=false`).
   Tell the user which video you're modeling on.
   - If `matched_count=0`, lower the threshold or suggest a nearby niche before
     bothering the user.
2. **Decode the hook.** Call `analyze_competitor(video_url=<top result's url>)`.
   It downloads the video, transcribes it locally (Whisper) and returns the hook,
   structure and tone. Study the pattern — **never copy the transcript**.
3. **Write an original, grounded script.** Using the extracted hook + the niche's
   real search demand (`get_search_demand(niche)`) + the user's own best patterns,
   write a fresh 60–90s script that captures the proven hook. This is the part the
   user can't easily do — own it.
4. **Render.** Call `generate_video_studio(script=<your script>, source_id=<the
   downloaded_video_id from step 2>, aspect_ratio="9:16", visual_style="cinematic")`.
   It returns a job_id. This default uses stock footage + AI imagery. For a
   higher-quality look, build a clip pool first — see **Make it look premium** below.
5. **Wait.** `wait_for_job(job_id=<gen job>, timeout_seconds=900)` (renders take 1–5 min).
6. **Surface the result.** That answer is THIS job's result: `output_path` is the mp4, `app_url` opens it in
   the app, and `get_video(video_id=<output.generated_video_id>)` has the AI-drafted
   title / description / tags. Never take "the newest video" from `list_videos`:
   another job may have finished in between.
   Report the file path and the drafted metadata.
7. **Offer multi-platform (optional).** Ask if they want it everywhere; if yes,
   `repurpose_for_platforms(video_id=<the generated_video_id from step 6>, platforms=["tiktok","youtube_shorts","instagram_feed"])`.

## Make it look premium (mix AI + the user's own footage)

Stock footage is cheap and fine for generic shots, but for niche or brand-specific
topics keyword search returns unrelated footage and the result looks cheap. To lift
quality, build a small clip pool and let the render **blend it with stock** instead
of relying on stock alone. Offer this when the user cares about quality (or after a
stock-only draft underwhelms):

1. **AI images for hero shots** — `tool_ai_image(prompt=<concrete scene>)` (~$0.03
   each on Nano Banana 2.1, $0.04 on Nano Banana 3). Concrete visual language wins. Use these as anchor frames for step 2.
2. **AI video clips for shots stock can't carry** — `tool_ai_video_clip(prompt=...,
   start_image=<the AI image's downloaded path>)`, or skip the image step and anchor
   to the source's look directly with `source_video_id=<id>, start_timestamp=<t>`
   (recommended — the backend extracts the frame for you so the AI b-roll *continues*
   the source aesthetic instead of hallucinating from a blank canvas). A per-clip
   cost that differs a lot by model and length — `tool_ai_video_clip`'s description lists every model's
   price, and `tool_cost_estimate` prices your exact call. Each clip returns a `generated_video_id`
   (read it from the job's output after `wait_for_job`).
3. **The user's own clips** — any b-roll they have, or Clipper outputs from
   `list_clips`. These are the most authentic footage in the mix.
4. **Assemble, then render with the pool:**
   ```
   pool = import_clips_for_assembly(generated_video_ids=[<AI clip ids> + <user clip ids>])
   generate_video_studio(script=<your script>, source_id=<source>, aspect_ratio="9:16",
                        visual_style="cinematic",
                        user_clip_ids=pool.user_clip_ids,
                        generation_id=pool.generation_id)
   ```
   The runner interleaves your clips with stock footage so the video *shows* the
   topic, not generic placeholders.

If the user wants **every** scene AI-rendered (max quality, highest cost), use
`generate_ai_video` instead of `generate_video_studio` — paid AI clips per scene
(it takes no clip pool: `user_clip_ids` is a `generate_video_studio` argument).

## Verify quality before you call it done

A render can surface the wrong footage or a weak opening frame. Before declaring
success — especially after a paid premium mix — spot-check it:

- `critique_video(video_id=<id>)` samples frames, runs them through vision, and returns
  a `composite_score` (1–10) + concrete `suggestions`. If it scores low (≤6) or the user
  wants the best, fix the weak part (rewrite the script, swap a clip, change
  `visual_style`) and re-render. `preview_frames(video_id=<id>)` lets you eyeball the
  frames yourself.
- For a stronger thumbnail, pick a real frame with `preview_frames` → `thumbnail_from_frame(
  video_id, timestamp, title_text=...)` instead of an AI-hallucinated one.

## Notes
- Tell the user up front this is a 3–6 minute end-to-end workflow and offer to back out.
- Let the user refine the script in chat before step 4 — rendering costs credits; iterating on the script does not.
- Be honest about cost: a stock-only render (`ai_image_count=0`, `thumbnail_mode="frame"`) is about 2.5¢; the default adds AI images + an AI cover (~9¢) on a script of a few sentences, and buys more AI images as the script grows: the 60–90 s script of step 3 comes to about $0.15–$0.30 on the default, so price it (`tool_cost_estimate`) and say the figure before step 4; AI clips bill per clip, by model and length. To change a finished video, use `studio_edit` (free) then `studio_render` — never re-generate it. Offer the premium mix as an upgrade — don't force it on a quick draft. Before any paid step, `tool_cost_estimate(tool=<tool>, arguments={...})` shows the price + wall-clock first.
- Music: the render picks a fitting track by itself. When the user wants a particular one, `list_music_library` shows their tracks (pass one as `music_track`); none fits → `stock_music_search(q=<the kind of music>)` then `stock_music_save` adds a free-to-use track to that library for one download charge ("free to use" is the uploader's own word: say so).
- If a `wait_for_job` times out, surface it and offer to re-run just the failed step.
