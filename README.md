# ViralMint Agent Skills

Drop-in [Agent Skills](https://docs.claude.com/en/docs/claude-code/skills) that teach
your AI agent (Claude Code, Claude Desktop, Cursor, …) how to drive
[ViralMint](https://viralmint.net)'s video pipeline well — so you can just say
*"make me a short about X"* and the agent runs the right workflow.

Each skill is a thin `SKILL.md` recipe that calls ViralMint's **MCP server**
(which ships inside the ViralMint desktop app). The skills don't add new
capability on their own — they make the agent *proactively* use ViralMint's tools
the way an expert creator would: research what's already going viral, write a
hook-driven script grounded in that data, then render.

## The skills

| Skill | What you say | What the agent does |
|---|---|---|
| [`trend-scout`](trend-scout/SKILL.md) | "What's working in home fitness right now?" | Finds the true outliers on YouTube, TikTok and Douyin (videos doing 3-20× their channel's median) + real search demand → a ranked opportunity report, no render |
| [`topic-to-viral-short`](topic-to-viral-short/SKILL.md) | "Make a short about home espresso" | Finds a proven breakout → decodes its hook → writes an original script → renders (can blend AI imagery + AI clips + your footage for a premium look) |
| [`article-to-short`](article-to-short/SKILL.md) | "Turn this link into a short" | Distills the page into a hook-first script → renders an editable Video Studio project (same premium-mix option) |
| [`news-to-short`](news-to-short/SKILL.md) | "Make a short on the latest in AI" | Scouts fresh news → picks the strongest angle → grounded script → renders |
| [`audio-to-short`](audio-to-short/SKILL.md) | "Turn this voice memo into a short" | Your own voice stays as the voice track → what it says drives the captions + matched b-roll |
| [`long-video-to-clips`](long-video-to-clips/SKILL.md) | "Pull the 5 best clips from this podcast" | Downloads + transcribes locally → AI clip picker (genre/platform/length-aware) → captioned clips |
| [`polish-my-video`](polish-my-video/SKILL.md) | "Make this clip TikTok-ready" | Reframe → clean audio → cut dead air → captions → brand, via one-call presets |
| [`hook-doctor`](hook-doctor/SKILL.md) | "Why does everyone skip this video?" | Scores the opening 3 seconds → critiques the visuals frame by frame → fixes it (tighter trim, stronger caption style, rewritten hook) |
| [`translate-localize`](translate-localize/SKILL.md) | "Dub this into Spanish" | Translated captions, or a full AI voice dub (21 languages) |
| [`clone-my-voice`](clone-my-voice/SKILL.md) | "Narrate this in my voice" | Clones your voice from a 10-30 s clip on your own computer (the recording never leaves it), or designs a new voice from a description → narrates videos and voice-overs in it |
| [`brainrot-video`](brainrot-video/SKILL.md) | "Make a brainrot short about the Roman Empire" | Punchy voiceover over looping gameplay-style footage + bold captions |
| [`channel-audit-to-plan`](channel-audit-to-plan/SKILL.md) | "Audit my last 5 uploads" | Extracts your hook/structure patterns → grounded next-video plan |
| [`repurpose-every-platform`](repurpose-every-platform/SKILL.md) | "Repurpose this for TikTok, Shorts and Instagram" | One mp4 per aspect ratio in one ZIP, each named for its platforms (free) |
| [`youtube-upload-kit`](youtube-upload-kit/SKILL.md) | "Get this ready for YouTube" | SEO title, description and tags → chapter markers → an .srt subtitle file → a thumbnail anchored to a real frame |
| [`ai-short`](ai-short/SKILL.md) | "Make a 30-second AI ad for my café" | The AI Video director plans every shot (voiceover, dialogue or music + text) for free → you refine it → creates it at the quoted price |
| [`motion-graphics-video`](motion-graphics-video/SKILL.md) | "Make an animated launch teaser" | Cloud AI writes a real HyperFrames composition (kinetic text / data cards / product showcase) → preview & export in the Motion Graphics studio |
| [`viralmint-hyperframes`](viralmint-hyperframes/SKILL.md) | "Make a HyperFrames video of this" | The official HyperFrames skills, with ViralMint as the engine, the live studio, media and the Library: no Node, npx, Chrome or FFmpeg to install |

## Making it look good — not just generic stock

The generation skills default to stock footage (about 2.5¢ a render), which is fine for generic shots
but looks cheap on niche or brand-specific topics (a specific product, company or
place keyword search can't find). For a premium result, the agent doesn't rely on
stock alone — it builds a small clip pool and **blends** it with stock:

- **AI images** (`tool_ai_image`) for hero shots stock can't cover (~$0.03 each on Nano Banana 2.1, $0.04 on Nano Banana 3).
- **AI video clips** (`tool_ai_video_clip`) for real motion — anchored to an AI
  image or a frame of the source so the look stays cohesive (priced per clip, by length).
- **The user's own clips** — any b-roll, or Clipper outputs.

Those get `import_clips_for_assembly`'d into a pool, then passed to
`generate_video_studio(user_clip_ids=…, generation_id=…, visual_style=…)`, which
interleaves them with stock so the video *shows* the topic instead of generic
placeholders. The `topic-to-viral-short` and `article-to-short` skills carry the
full recipe under their **"Make it look premium"** sections. A stock-only render is about 2.5¢;
the AI/clip mix bills per generation — the agent offers it as an upgrade.

## Install

**One command** (needs [Node.js](https://nodejs.org)):

```bash
npx skills add tony158/viralmint-skills
```

It lists the skills, lets you pick the ones you want, and asks which agents
should get them (Claude Code, Cursor, Codex and others). For all of them in Claude
Code, in every project, with no questions:

```bash
npx skills add tony158/viralmint-skills --skill '*' -a claude-code -g -y
```

Then connect the agent to ViralMint: the skills call its **MCP server** by name
and do nothing without it. Open the
[ViralMint desktop app](https://viralmint.net) → the **MCP** page →
**Setup** tab, and use the one-click button or the one-line command shown there.

**From the app, both at once:** on the same **Setup** tab, click **Install for
Claude Code / Cursor / Claude Desktop**. That writes the MCP server config *and*
drops these skill files into your agent for you. The **Download skill files
(.zip)** button gives you the same bundle to place by hand.

**Manual — Claude Code:** clone <https://github.com/tony158/viralmint-skills> and
copy the skill folders you want into `~/.claude/skills/`.

**Manual — Cursor:** copy the matching `cursor-rules/viralmint-*.mdc` files (in the
download bundle and the public repository, generated from these same recipes) into
your project's `.cursor/rules/` folder. They're "agent-requested" rules (`alwaysApply: false`), so
Cursor applies them when your task matches.

`npx skills` is an open-source tool by Vercel, not ours. It collects anonymous usage
data; set `DISABLE_TELEMETRY=1` to turn that off.

## Why local

ViralMint's MCP server runs **on your machine** (loopback-only, bearer-token
gated) and bills per render from a prepaid balance — no subscription, no
watermark, and your source footage stays on your computer. The skills cost nothing.

> These skill files are released under the MIT License. The desktop app, which
> the MCP server ships in, is proprietary — get it at <https://viralmint.net>.
