---
name: viralmint-article-to-short
description: Turn a URL — blog post, news article, tweet/thread or any readable page — into a finished short-form video with ViralMint. Use when the user pastes a link and wants a short/Reel from it. For a premium look on niche/brand topics, blend AI images + AI video clips + the user's own clips with stock (see "Make it look premium"). Requires the ViralMint MCP server.
---

# Article / URL → Short

When the user hands you a link and wants a short video from it, the link becomes a
ViralMint **Video Studio project**: the page is distilled into a hook-first script
(it is NOT read aloud whole), each line gets matching footage, and the result stays
editable.

## Workflow

1. **Price it.** `tool_cost_estimate(tool="tool_url_to_short", arguments={url: <the link>})`.
   The default (stock footage, free voice, a frame as the cover) is about 2.5¢ whatever
   the page turns into.
2. **Distill + render.** Call `tool_url_to_short(url=<the link>, aspect="9:16")`.
   ViralMint reads the page, writes a ~45-second script from it (only facts the page
   states), builds a Video Studio project (stock footage matched per scene, voice,
   captions, music) and renders it. Returns `{job_id, project_id, source_title}`.
   Options: `provider` / `voice_id` (voice), `caption_style`, `ai_image_count`
   (AI images, 3¢ each, default 0), `thumbnail_mode="ai"` (an AI cover, 3¢).
3. **Wait.** `wait_for_job(job_id=<job>, timeout_seconds=600)`.
4. **Surface the result.** That answer is THIS job's result: `output_path` is the mp4, `app_url` opens it in
   the app, and `get_video(video_id=<output.generated_video_id>)` has the AI-drafted
   title / description / tags. Never take "the newest video" from `list_videos`:
   another job may have finished in between.
   Use `export_video` if they want a different aspect ratio.
5. **Changes.** The project is editable: `studio_edit(instruction=…, project_id=<project_id>)`
   (free) then `studio_render` — or tell the user to open `/stock/p/<project_id>` in
   the app. Never re-generate from the link to change one line.

### When the user wants to approve the script first

`generate_script_from_topic(topic=<the link>)` returns the script written from the
page without rendering anything. Show it, take their edits, then
`generate_video_studio(script=<the approved script>, …)`.

## Make it look premium (mix AI + the user's own footage)

The one-shot render above uses stock footage, which can look generic for niche or
brand-specific articles (a specific product, company, or place keyword search won't
have). When the user wants a higher-quality result, render the distilled script with
a blended clip pool instead of stock alone:

1. Get the script — `generate_script_from_topic(topic=<the link>)` writes it from the
   page (or read it back from the project: `studio_get_project(project_id=…)`).
2. Build a clip pool: `tool_ai_image(prompt=<hero scene>)` → `tool_ai_video_clip(
   prompt=..., start_image=<that image>)` for the shots stock can't carry, plus any
   clips the user supplies. Each AI clip returns a `generated_video_id`.
3. `pool = import_clips_for_assembly(generated_video_ids=[<AI clip ids> + <user clip ids>])`
4. `generate_video_studio(script=<the distilled script>, aspect_ratio="9:16",
   visual_style="cinematic", user_clip_ids=pool.user_clip_ids,
   generation_id=pool.generation_id)` — blends your clips with stock so the video
   *shows* the subject.

Be honest about cost: a stock-only render (`ai_image_count=0`, `thumbnail_mode="frame"` —
what `tool_url_to_short` does by default) is about 2.5¢; `generate_video_studio`'s own default
adds AI images and an AI cover (~9¢ for a short video, more for a long script). AI clips
bill per clip, by model and length. Check `tool_cost_estimate` first and offer AI visuals as an upgrade.
To change the video afterwards, use `studio_edit` (free) then `studio_render` — never re-generate.

## Verify quality before you call it done

Before declaring success — especially after a paid premium mix — spot-check the render:
`critique_video(video_id=<id>)` returns a `composite_score` (1–10) + concrete
`suggestions`; if it scores low (≤6) or the user wants the best, fix the weak part and
re-render. `preview_frames(video_id=<id>)` lets you eyeball the frames.

## Batch mode
If the user gives several URLs (or a sitemap), run them in sequence — one finished
video per link. Confirm the count and rough cost first.

## Notes
- The output is an adapted short, not a verbatim text-to-speech of the page.
- Works on blog posts, news, docs, and tweets/threads — anything with readable text.
- Render bills against the prepaid balance; estimate before batching many. Before any paid step, `tool_cost_estimate(tool=<tool>, arguments={...})` shows the price first.
