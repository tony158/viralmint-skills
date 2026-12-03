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
   distinct aspect ratio (9:16 / 16:9 / 1:1), reframing intelligently rather than
   naive-cropping, and returns a platform→file map.
3. **Report.** Give the user each file path with its destination platform — "this one
   → TikTok, this one → YouTube, this one → Instagram feed".

## Notes
- This is a light export operation, far cheaper than a fresh render.
- It reframes to keep the subject + captions in frame for each aspect ratio.
- Often the final step after `viralmint-topic-to-viral-short`.
