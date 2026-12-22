---
name: viralmint-hook-doctor
description: Diagnose why a short isn't hooking viewers with ViralMint — score the opening 3 seconds, critique the visuals frame-by-frame, then fix it (tighter trim, stronger caption style, rewritten hook). Use when the user says a video "isn't performing", "gets skipped", or asks to improve the hook/retention. Requires the ViralMint MCP server.
---

# Hook Doctor

Shorts live or die in the first 3 seconds. When a video underperforms, diagnose
before treating — score the hook, LOOK at the opening, then apply the smallest
fix that changes the outcome.

## Diagnose

1. **Score the hook.** `tool_hook_analysis(file_path=<path>)` → structured
   JSON: a 1-10 score, a critique, and 2-3 rewritten hook lines.
   `wait_for_job` → read `output`. (A ViralMint video's path comes from
   `get_video`; audio-less videos can't be hook-analyzed — it needs the
   spoken opening.)
2. **Look at the opening.** `preview_frames(video_id=<id>, n=6)` (or
   `critique_video(video_id=<id>)` for a full vision critique) — is the first
   frame visually dead? Does text appear late? Is the subject tiny?
3. **Report the diagnosis plainly.** Score, the ONE biggest problem, and the
   suggested rewrites — before touching anything.

## Treat (smallest fix first)

- **Slow start** (hook buried at 0:07): `tool_trim(file_path=<path>,
  start_seconds=<hook start>, end_seconds=<the video's end>)` — cut straight
  to the moment (both ends are required).
- **Weak captions / no visual punch**: `tool_captions(file_path=<path>,
  style="viral")` (or "bold") — word-by-word highlight captions in the
  opening seconds are the cheapest retention win.
- **Flat pacing**: `tool_auto_zoom` for zoom pulses on spoken words, or
  `tool_speed(speed=1.1, keep_pitch=true)` to tighten delivery.
- **The hook line itself is weak**: the rewrites from step 1 are the script —
  re-voice the opening (`tool_voiceover` + `overlay_voice`) or re-render via
  `generate_from_downloaded(custom_script=...)` for a fresh take.
- **Bad first frame on the platform feed**: `thumbnail_from_frame(video_id=<id>,
  timestamp=<strong moment>, title_text=<hook>)` for the cover.

Re-run `tool_hook_analysis` on the fixed file and report the before/after score.

## Notes
- The hook analysis is $0.02 a run (so a before/after pair is $0.04); looking at
  frames and `critique_video` on its default model are free. The local edits (trim,
  captions, auto-zoom, speed, laying a voice over, a cover from a frame) are free.
  A re-voiced line costs the voice's price and a re-render the render's: quote
  those with `tool_cost_estimate` and confirm before running.
- Don't stack every fix — apply the one the diagnosis points at, re-score,
  iterate. The before/after score is the deliverable.
- Systemic pattern (every video scores 4)? Zoom out to `channel-audit-to-plan`
  — the problem is the format, not this file.
