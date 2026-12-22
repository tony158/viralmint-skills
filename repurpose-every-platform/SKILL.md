---
name: viralmint-repurpose-every-platform
description: Take one finished ViralMint video and produce a clean mp4 per platform aspect ratio (9:16, 16:9, 1:1) with a platform→file map. Use when the user wants to post the same video to TikTok, YouTube, Shorts, Reels and Instagram. Requires the ViralMint MCP server.
---

# Repurpose for Every Platform

Stop re-exporting the same short by hand for each platform.

## Workflow

1. **Pick the source.** `list_videos(status="ready")` to find the finished render, or
   use a `video_id` the user specifies.
2. **Repurpose.** `repurpose_for_platforms(video_id=<id>, platforms=["tiktok",
   "youtube_shorts","youtube","instagram_feed"])`. ViralMint produces one mp4 per
   distinct aspect ratio (9:16 / 16:9 / 1:1) in a single ZIP (`output_path`), each
   file named for its platforms, and returns `platform_aspect_map`.
3. **Report.** Give the user the ZIP's path and which file goes where — "this one
   → TikTok, this one → YouTube, this one → Instagram feed".

## Notes
- Free: it is a local export, nothing is billed.
- Making a video NARROWER (16:9 → 9:16) keeps the whole frame over a blurred backdrop.
  Making it WIDER (9:16 → 16:9 or 1:1) crops to fill, which can cut into a caption
  burned near the top or bottom edge: tell the user to look at the wide file before
  posting, and offer `method="letterbox"` (the whole picture, with bars) if a caption is cut.
- Often the final step after `viralmint-topic-to-viral-short`.
