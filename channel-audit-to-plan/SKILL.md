---
name: viralmint-channel-audit-to-plan
description: Audit a creator's recent uploads with ViralMint and produce a grounded next-video plan — which hooks/structures overperform and what to make next. Use when the user wants channel analysis or "what should I post next". Requires the ViralMint MCP server.
---

# Channel Audit → Content Plan

Produce an evidence-backed plan, not a horoscope. Every recommendation must cite the
videos behind it.

## Workflow

1. **Pull recent uploads.** `list_connected_channels` — if the user has a channel
   connected, `list_channel_videos(channel_db_id=<id>)` returns the last N videos with
   views + outlier-tier metadata. Otherwise ask for ~5 video URLs.
2. **Decode each video.** For each, `analyze_competitor(video_url=...)` to extract its
   hook, structure and tone from the transcript. Pace yourself — each takes ~60–90s.
3. **Compare against the niche.** `find_breakouts(niche=<their niche>)` to see what's
   currently overperforming, so you can contrast their patterns with what's working now.
4. **Synthesize a plan.** Give 2–3 specific next-video ideas grounded in the evidence
   — e.g. "your question-hooks beat statement-hooks 3:1, do one this week on topic X"
   — and cite the source video IDs. Optionally `pin_strategy_note(niche=..., body=...)`
   so the plan persists.

## Notes
- Don't dump raw transcripts — the value is the synthesis.
- If the channel has <3 uploads, say the pattern analysis isn't meaningful yet.
- Offer to chain into `viralmint-topic-to-viral-short` to actually make the recommended video.
