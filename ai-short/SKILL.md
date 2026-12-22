---
name: viralmint-ai-short
description: Make a finished AI short with ViralMint — several AI-generated shots with a voiceover, characters talking, or music and on-screen text, plus captions — from an idea. Use when the user wants a whole AI video (an ad, a teaser, a story, an explainer) rather than one clip. The AI Video director plans every shot for free; you show the plan and its exact price, refine it with the user, and only then create it. Requires the ViralMint MCP server.
---

# AI short

One idea in, one finished vertical (or wide) short out. Planning is free and
can be repeated as often as the user likes; money is spent once, at create.

## Workflow

1. **Draft the plan.** `ai_short_draft(brief=<the user's idea in their words>,
   quality="fast"|"pro"|"ultra", aspect="9:16"|"16:9"|"1:1")`. Add `length=<seconds>`
   only when the user named one.
   It returns `{plan, quote}`: a title, the format (`narrated` voiceover,
   `scene` characters talk, `silent` music + text), and each shot's line,
   on-screen text, picture and length — plus the exact price.
   - Put everything the user said into `brief`: audience, tone, names, lines that
     must be said, "no voiceover". Don't write the shots yourself.
   - Quality: `fast` is cheapest, `pro` the best for the price, `ultra` the best
     for faces and fine detail.
2. **Show it.** Give the title, a one-line idea, the shots as a short list
   (the line or on-screen text, then the picture in a few words) and the price
   from `quote.cents`. Ask whether to change anything.
3. **Refine — free.** For each change the user asks for:
   `ai_short_revise(plan=<the current plan>, instruction=<their words>)` →
   a new `{plan, quote}`. Always pass the LATEST plan back. Show what changed.
4. **Create — only after a clear yes to the price.**
   `ai_short_create(plan=<the final plan>, confirm_cents=<quote.cents>)`.
   It makes the Video Studio project and starts the render; it refuses with
   `price_changed` if the price moved — show the new price and ask again.
5. **Wait.** `wait_for_job(job_id=<returned job>, timeout_seconds=1200)` —
   AI clips take a few minutes. Its answer is THIS job's result: report the file
   path (`output_path`) and the drafted title / description / tags
   (`get_video(video_id=<output.generated_video_id>)`); `app_url` opens it in the
   app. Never take "the newest video" from `list_videos`: another job may have
   finished in between.

## Remix a trending video

1. `remix_read_source(url=<one video link>)` (or `scout_result_id=` / `downloaded_id=`)
   — downloads, transcribes and studies it (about 1¢ for the download; a video read before is free and
   instant). Returns `{brief}`: what it's about, why it went viral, the hook, pacing, look.
2. Show the user *why it went viral* in a sentence, then offer the angles from
   `remix_angles()` (Similar video · Remake for my niche · Make a Part 2 · Rewrite its script).
3. `ai_short_draft(brief=<the angle in words>, source=<brief>, angle=<id>)` → an
   ORIGINAL plan in the source's winning shape — new words and new visuals (lines too
   close to the original are blanked with a note). Then revise / create as above.

## Notes

- One plan at a time; never create two shorts from one yes.
- The project stays editable: `studio_get_project` / `studio_edit` (free) and
  `studio_render` (priced) change a shot's line, picture or length later
  without starting over.
- One raw clip with no voice or captions is `tool_ai_video_clip`, not this.
