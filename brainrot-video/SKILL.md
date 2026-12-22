---
name: viralmint-brainrot-video
description: Make a "brainrot"-style short — fast TTS voiceover over looping gameplay-style footage with bold centered captions — using ViralMint. Use when the user wants the high-retention TikTok brainrot format. Requires the ViralMint MCP server.
---

# Brainrot Video

The brainrot format is a fast-paced voiceover over looping, hypnotic gameplay-style
footage with big centered captions. Pacing is everything.

## Workflow

1. **Get the script.** If the user gives a topic, write a punchy, rapid voiceover in
   the brainrot cadence (short sentences, constant momentum, a hook in the first 2s).
   If they give a finished script, use it as-is.
2. **Render.** `tool_brainrot_video(script=<the voiceover>,
   caption_style="brainrot")` (always 9:16; there is no aspect argument). ViralMint lays the TTS voiceover over royalty-free
   gameplay-style background footage on a loop and burns in bold centered captions.
   Returns a job_id.
3. **Wait + surface.** `wait_for_job(job_id=<job>, timeout_seconds=600)` → report the
   file path: its `output_path` (`app_url` opens the video in the app, and
   `output.generated_video_id` is its id for `get_video` / `critique_video`). Never
   take "the newest video" from `list_videos`: another job may have finished in between.

## Notes
- ViralMint uses generic, royalty-free gameplay-style backgrounds (no copyrighted
  "Minecraft" / "Subway Surfers" footage), so clips won't get pulled. Steer the look
  with `background_query` (e.g. "parkour", "subway train", "kinetic sand", "abstract
  motion") rather than naming a copyrighted game.
- Keep the script tight — brainrot lives or dies on pacing.
- `provider="edge_tts"` (default) is free; `gemini_tts` (the paid Google voice)
  bills per ~1K characters on top of the flat fee — `tool_cost_estimate` shows it.
- After rendering, `critique_video(video_id=<id>)` is a quick sanity check (caption
  legibility, pacing) before you hand it over.
