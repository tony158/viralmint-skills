---
name: viralmint-motion-graphics-video
description: Create an animated motion-graphics video — kinetic typography, animated stat/data cards, a product or app showcase, lower-thirds, or brand motion — with ViralMint. Use when the user wants a designed, text/graphics-driven video (NO real footage needed), e.g. a launch teaser, explainer, or stat reel. ViralMint's cloud model writes a real HyperFrames composition from your brief — you write no code. Requires the ViralMint MCP server + the Motion Graphics plugin.
---

# Motion Graphics video

When the user wants an **animated, designed** video — kinetic text, animated
stat/data cards, a product/app showcase, lower-thirds, or brand motion (NOT stock
or AI-generated footage) — use ViralMint's **Motion Graphics** studio. ViralMint's
cloud model writes a real HyperFrames composition (HTML/CSS/JS) from your brief;
**you don't write any code or run any CLI** — that all happens behind `motion_compose`.

## Shortcut: a promo from a website URL

If the user just wants a promo video **of a website** (theirs or a competitor's),
skip the manual brief — call **`website_to_video(url, aspect_ratio)`**. It
screenshots the site locally, reads its brand (headline / value prop / accent)
with a vision pass, and authors + renders a motion-graphics promo (the site's
screens as floating browser mockups) straight to the Library. `wait_for_job` →
`{generated_video_id, headline}`. ~$0.255 with the defaults (design plan $0.02 + compose $0.20 + render $0.03 + the free Edge voiceover $0.005; the brand-read vision call is free) — `tool_cost_estimate` prices a paid voice or `voiceover_mode="off"`.

## When to use this vs the other video modes

- **Motion Graphics (this)** — pure designed motion: kinetic typography, data viz,
  product/app showcase, brand animation. No footage.
- **Video Studio** (`generate_video_studio`) — a script rendered over matched stock footage.
- **AI Video** (`generate_ai_video`) — each scene rendered by an AI video model.

## Workflow

1. **Generate.** `motion_compose(topic="<clear creative brief>", style="<look>",
   accent="#hex", aspect_ratio="9:16" | "16:9" | "1:1")` → `{job_id}`.
2. **Wait.** `wait_for_job(job_id=<job>)` → `output = {file:"index.html", html, archived}`.
   `html` is the generated composition code; `file` is the **live composition the
   studio exports** (the previous one is archived, never lost).
3. **Refine (optional).** `motion_compose(instruction="make the headline bigger" /
   "darker palette" / "slower, more dramatic pacing")` edits the live composition
   in place. Iterate until it's right.
4. **Export.** The composition is live in the desktop **Motion Graphics studio**
   (`/motion`). The user clicks **Export** there to render the MP4; then call
   `motion_sync_renders()` to import it into the Library. It returns the imported
   videos' `ids`: surface each with `get_video(video_id=<id>)` (not "the newest video"
   from `list_videos`, which may be another job's), and `export_video` for other
   aspect ratios.

## Writing a good brief

You give the **creative direction**; the cloud model handles all the HyperFrames
technicals (timeline, contract, kinetic motion). A strong `topic` names: the
message/hook, the vibe, an optional headline, and the look. Pair it with `style`
and `accent`.

**Pick `style` from the curated catalog** — `list_motion_design_styles()`. Each
one is a full specification (colors and fonts by role, plus motion in concrete
numbers) injected into the author as brand truth, which is what separates a
designed-looking video from a guessed one. Free text still works but leaves the
look to chance. Examples:

- `topic="3 AI tools that cut editing from hours to minutes — bold, for creators", style="bold_impact", accent="#c96442"`
- `topic="Product launch teaser for ViralMint — confident, Apple-keynote energy, end on the URL viralmint.net", style="cinematic_noir", accent="#c96442", aspect_ratio="16:9"`

## Advanced: author the composition YOURSELF (`motion_submit_composition`)

**Working on a real project folder (multi-file, sub-compositions, BRIEF.md)?**
Use the project workbench instead — `motion_project_create` /
`motion_project_open`, edit the files directly, then `motion_check` →
`motion_frames` → `motion_render`. The `viralmint-hyperframes` skill walks
through it alongside the official HyperFrames skills. The single-document
submit below is the quick path for ONE self-contained file.

If you know HyperFrames (e.g. you have the official `heygen-com/hyperframes`
skills installed), you can write the composition HTML yourself and submit it —
**authoring costs nothing** (you're the author; only the $0.03 render bills)
and you get exact creative control. ViralMint validates it against the same
lint the studio uses, sets it live, and (optionally) renders it to the Library:

1. Write ONE self-contained HTML document following **ViralMint's render
   contract** (stricter than stock HyperFrames — the render is offline and
   deterministic):
   - Root: `<div id="stage" data-composition-id="scene" data-width="1080"
     data-height="1920" data-start="0">` — **never** put `data-duration` on it;
     the timeline's length IS the duration. End the timeline with
     `tl.set({}, {}, DUR)`.
   - ONE paused GSAP timeline registered as
     `window.__timelines["scene"]` (key must equal `data-composition-id`).
   - **Vendored GSAP only**: `<script src="assets/gsap.min.js"></script>` (the
     project provides it). No CDNs, no web-font links, no other libraries, all
     CSS inline in one `<style>`.
   - **Fonts: name a family the renderer BUNDLES** — display: Archivo Black ·
     League Gothic · Oswald · Montserrat · Playfair Display · Outfit; body:
     Inter · Roboto · Open Sans · Lato · Nunito · Poppins; serif: EB Garamond;
     mono: JetBrains Mono · IBM Plex Mono · Space Mono · Source Code Pro; CJK:
     Noto Sans JP. System names (Arial, Helvetica, Georgia…) are silently
     swapped for one of these, and anything else fails the check
     (`font_family_without_font_face`).
   - **Deterministic**: no `Math.random` / `Date.now` / timers / rAF / async
     timeline construction / CSS `@keyframes`/`transition` on animated
     elements. Tween ONLY: opacity, x, y, xPercent, yPercent, scale, scaleX,
     scaleY, rotation, color, backgroundColor. NEVER tween width/height (they
     break deterministic rendering — use scaleX/scaleY) or visibility
     (`tl.set(el,{visibility:"hidden"}, t)` only); no filter/clip-path tweens
     — set those statically or cross-fade pre-styled layers.
   - No CSS `transform` on any GSAP-animated element; timed non-media elements
     need `class="clip"` + `data-start`/`data-duration`; never tween a
     `<video>` element directly (wrap it); `repeat: -1` is forbidden.
2. `motion_submit_composition(html=<the document>, render=true,
   aspect_ratio="9:16", title="…")`.
   - `{ok:false, issues:[…]}` → fix each listed issue, resubmit the complete
     corrected document. Iterate until `ok:true`.
   - `{ok:true, job_id}` → `wait_for_job(job_id, timeout_seconds=600)` →
     `{generated_video_id}` in the Library. With `render=false` it's just set
     live in the studio for the user to preview/refine first.
3. Mix freely with the other flows: refine your submitted composition with
   `motion_compose(instruction=…)`, or let the user polish it in the `/motion`
   studio and Export.

## Notes

- **Requires the Motion Graphics plugin** (Settings → Motion Graphics — a ~200 MB
  one-time install, like the Enhanced Download engine). If `motion_compose` returns
  `{"error_code": "hyperframes_not_installed"}`, tell the user to install it there.
- Your own **screenshots / footage / music**: `motion_stage_asset(file_path)`
  (or `motion_add_media(library_key=…)` for something already in the Library),
  then pass the result to `motion_compose(assets=[…])`.
- Requires the ViralMint MCP server.
