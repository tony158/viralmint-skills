---
name: viralmint-hyperframes
description: Author HyperFrames videos with the official HyperFrames skills while ViralMint supplies the engine, the live studio, media and the Library — no Node, npx, Chrome or FFmpeg to install. Use whenever you work on a HyperFrames / motion-graphics project and the ViralMint MCP server is connected, or a project folder contains an AGENTS.md written by ViralMint. Maps every `npx hyperframes …` step in the official skills onto ViralMint.
---

# HyperFrames, run by ViralMint

The official skills (`/hyperframes`, `/hyperframes-core`, `/hyperframes-animation`,
`/hyperframes-creative`, `/hyperframes-cli`, `/media-use`, …) teach you HOW to
author a composition. Follow them for the craft. This skill tells you what
changes when ViralMint is the runtime: **where the project lives, how to run the
CLI, and how the video reaches the user.**

## 1. Find (or make) the project

- `motion_project_status()` → the ACTIVE project and its folder (`project.path`).
  That folder is what the user sees live in ViralMint's Motion Graphics studio.
- New video → `motion_project_create(name, aspect_ratio)` — scaffolds a starter
  that already passes the render contract, plus an AGENTS.md. (This replaces
  `npx hyperframes init`.)
- The user's existing HyperFrames folder → `motion_project_open(path=…)`.
- Then **edit the files in that folder directly** — `index.html`,
  `compositions/*.html`, `assets/`. Keep `BRIEF.md` there as the skills describe.

## 2. Replace `npx hyperframes …`

| Official step | With ViralMint |
|---|---|
| `npx hyperframes init` | `motion_project_create` |
| `npx hyperframes lint` / `check` | `motion_check(aspect_ratio)` — the same vendor gate, plus the platform caption band. **0 errors before you render.** |
| `npx hyperframes snapshot` | `motion_frames(at=[…])` — PNGs come back as images: LOOK at them |
| `npx hyperframes preview` | Nothing to start — the studio in ViralMint (`/motion`) is already showing the project. `motion_studio_context` reads what the user has selected there. |
| `npx hyperframes render` | `motion_render(aspect_ratio, title)` → MP4 in the user's Library ($0.03). `wait_for_job` for the file. |
| `npx hyperframes catalog` / `add` | `motion_catalog_search` / `motion_catalog_add` (blocks come vendored for the offline render) |
| other CLI commands (`keyframes`, `inspect`, `compositions`, `info`, …) | the launcher path in `motion_project_status().launcher` — run it exactly like `npx hyperframes` |

Do **not** use `cloud`, `lambda`, `cloudrun`, `auth` or `publish` — those are
HeyGen's hosted services; ViralMint renders locally.

Do **not** offer `npx hyperframes open` or `catch-up`, even when a render or
the official skills mention the HyperFrames desktop app ("Framey"): the
project already lives in ViralMint's studio (`/motion`) and the finished video
goes to the user's Library via `motion_render`. Ignore the CLI's "Keep editing
by chatting with Framey…" line.

## 3. Media — what the official skills leave to you

The CLI's `tts`, `transcribe` and `remove-background` need Python models that
ViralMint's engine build doesn't carry. Use ViralMint instead, then stage the
result into the project:

- Voiceover → `tool_voiceover` (or a cloned voice) → `motion_add_media(file_path=<output_path>)`
- Music bed → `list_music_library` → `motion_add_media(library_key="trk:<file>")`
- A clip or image the user already has → `list_generated_assets` / the Library →
  `motion_add_media(library_key="gv:…"|"dl:…"|"job:…")`
- Background removal → `tool_remove_bg` → `motion_add_media`

Reference the staged file as `assets/<file>` exactly as returned.

## 4. The render contract ViralMint enforces

It is stock HyperFrames with an **offline, deterministic** render:

- GSAP from `assets/gsap.min.js` (the starter has it) — no CDN `<script>`s.
- No web-font links: use a family the renderer bundles (the list is in the
  project's AGENTS.md; `motion_check` flags anything else as
  `font_family_without_font_face`).
- One paused timeline per composition, registered as
  `window.__timelines["<data-composition-id>"]`.
- Timed non-media elements carry `class="clip"`; never animate `visibility`,
  `display` or `autoAlpha` on them. Time a wrapper or its `<video>`, not both.

## 5. Working alongside the user and ViralMint's own AI

- The user can click an element in the studio and say "make THIS bigger" —
  call `motion_studio_context` to see exactly what they selected.
- ViralMint's AI author (`motion_compose`: $0.47 for a new composition — design
  plan + compose — or $0.20 for a refine) writes into the same active
  project. Don't run it unasked — you are the author here — but it is the
  right tool when the user wants ViralMint to draft a first version for you
  to refine.
- Finished? `motion_check` → `motion_frames` (look!) → `motion_render`, then
  tell the user the video is in their ViralMint Library.
