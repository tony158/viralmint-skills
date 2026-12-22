---
name: viralmint-news-to-short
description: Find a fresh news angle in a niche and turn it into a short-form explainer video with ViralMint. Use when the user wants a video about "the latest in X" / today's news but has NOT given a specific URL (if they paste a link, use the article-to-short skill instead). Requires the ViralMint MCP server.
---

# News → Short

When the user wants a timely video but hasn't handed you a link, scout the news
yourself, pick the strongest angle, and render a hook-first explainer.

## Workflow

1. **Scout the news.** `scout_news(query=<niche or topic>)` → returns a `job_id`.
   It searches Google News + Bing News + Hacker News. Add `expanded_queries=[...]` to
   widen recall, or `sources=[...]` to narrow.
2. **Wait + read.** `wait_for_job(job_id, timeout_seconds=180)`, then
   `list_scout_results(job_id=<job>)` → news rows (`platform="news"`, `video_url` is the
   article URL, `description` carries the AI's extracted summary + text).
3. **Pick ONE strong angle.** Choose the freshest, most specific story (not a roundup).
   Tell the user which article you're building on and why.
4. **Save it to the library.** `save_news_articles(article_ids=[<chosen ScoutResult id>])`
   → it becomes a library row (`platform="news"`) with the article text as its transcript;
   the returned article `id` is its library id (or find it via
   `list_downloaded(has_transcript=true)`). This is what grounds the visuals.
5. **Write an original, hook-first script.** Using the article's facts, write a fresh
   30–60s explainer with a strong first-3-seconds hook. **Distill, don't read the
   article aloud.** Let the user tweak it in chat before rendering (free; rendering costs).
6. **Render.** `generate_video_studio(script=<your script>, source_id=<the saved library
   id>, aspect_ratio="9:16", visual_style="cinematic")` → `job_id`. The `source_id`
   records which article the video came from; footage is searched from the script, so
   name the story's concrete subjects in it.
7. **Wait + surface.** `wait_for_job(job_id, timeout_seconds=900)`.
   That answer is THIS job's result: `output_path` is the mp4, `app_url` opens it in
   the app, and `get_video(video_id=<output.generated_video_id>)` has the AI-drafted
   title / description / tags. Never take "the newest video" from `list_videos`:
   another job may have finished in between.
   Report the file path and the drafted metadata.

## Make it look premium
News topics are often brand/event-specific, where stock footage looks generic. For a
higher-quality result, blend AI images + AI video clips + any user footage with stock —
see the **"Make it look premium"** section in the `topic-to-viral-short` skill (build a
pool with `tool_ai_image` / `tool_ai_video_clip`, `import_clips_for_assembly`, then pass
`user_clip_ids` + `generation_id` to `generate_video_studio`).

## Notes
- Speed matters for news — a 30–45s explainer beats a long one. Keep it tight.
- A stock-only render (`ai_image_count=0`, `thumbnail_mode="frame"`) is about 2.5¢; AI images/clips bill per generation. Offer the premium mix as
  an upgrade; show cost with `tool_cost_estimate` before paid steps.
- If `list_scout_results` is empty, broaden the query or `expanded_queries` before asking
  the user.
- Batch: the user can pick several articles — render one short per article (confirm count
  + rough cost first).
