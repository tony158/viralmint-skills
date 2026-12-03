---
name: viralmint-trend-scout
description: Research what's trending in a niche across YouTube, TikTok and Douyin with ViralMint — surface the true outliers (videos doing 3-20× their channel's median), read real search demand, and deliver a ranked opportunity report. Use when the user asks "what's trending / working in X right now" and wants research, not a rendered video. Requires the ViralMint MCP server.
---

# Trend Scout (niche research report)

When the user wants to know what's working in a niche RIGHT NOW — before
committing to making anything — run a real scout and report evidence, not vibes.

## Workflow

1. **Validate demand first.** `get_search_demand(niche=<niche>)` — live YouTube
   Search Suggest, ranked by what real users type. This both validates the
   niche and surfaces the phrasings people actually search.
2. **Find the outliers.** `find_breakouts(niche=<niche>, threshold=5.0)` —
   scouts the niche and returns only videos doing ≥5× their channel's median
   views (the outlier signal that separates "big channel" from "breakout
   format"), plus the fastest risers of the niche; each row says which in
   `why`. Loosen to `threshold=3.0` if a narrow niche returns nothing;
   pass `platforms=["youtube","tiktok"]` to narrow. A scout looks at this
   week; pass `window_days=30` or `90` for a longer period.
3. **Widen if needed.** For a fuller picture beyond outliers,
   `scout_trending(niche=<niche>)` → `wait_for_job` → `list_scout_results`
   gives the raw ranked field: each result's trend score (how fast it is
   rising against the other results of the scout) and its band, hot / rising /
   typical.
4. **Read 1-2 winners closely (optional, adds depth).**
   `analyze_competitor(video_url=<top outlier>)` — downloads + Whisper
   transcript + hook/structure/tone extraction, so the report can say WHY the
   breakout works, not just that it exists.
5. **Deliver the report.** Rank by outlier multiple × recency. For each
   opportunity: what the video is, its numbers (views vs channel median),
   the hook pattern, and a concrete "your version" angle. Lead with the top 3.
6. **Persist it (optional).** `pin_strategy_note(niche=<niche>, body=<report
   summary>)` so future sessions in this niche start from today's findings —
   check `list_reviews(target_type="niche")` first to avoid duplicates.

## Notes
- A scout costs 1¢ per platform searched (`tool_cost_estimate` says the exact
  price); `analyze_competitor` downloads + transcribes (cheap, local) — still,
  confirm before analyzing more than 2 videos.
- Numbers speak: always report the outlier multiple ("14× the channel's
  median"), not adjectives.
- Ready to act? Hand off to `topic-to-viral-short` (make one) or
  `channel-audit-to-plan` (fit findings to the user's own channel).
- Empty results usually mean the niche phrase is off — retry with the
  top `get_search_demand` phrasing before telling the user there's nothing.
