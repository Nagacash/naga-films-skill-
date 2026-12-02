# Render routes

Pick per shot, state the choice to the user before rendering.

| Route | Use when | Cost | Notes |
|---|---|---|---|
| Depth shot (still-to-film, HyperFrames) | Camera move stays inside the picture (push, pull, small truck) on a still or painted background | Free, local | Upstream: `templates/depth-shot/`, `assets/depthshot.js`. Push/pull far, truck small. |
| three.js / WebGL | Graphic, type-led, 3D-scene shots; fast iteration | Free, local | Browser render; verify with Playwright snapshots. |
| Blender (headless Cycles) | Real light bounce, many sides of subject, physics | Free, hours per shot | Only when the user accepts the time cost. |
| AI video model (Seedance, Kling, Higgsfield) | Photoreal or complex multi-angle motion, or the user asks for it | Paid credits | Confirm the shot list first. Keep prompts from the per-shot reverse-engineered prompts. |
| Footage as light | Footage too unstable to show directly | Free, local | Project clips onto a blank 3D form in a dark room. |

## Process
1. Route each shot.
2. Group shots by route; render free shots first.
3. Check each render against the style guide (frames, not impressions).
4. Re-render only the shot that failed, not the whole film.

## Asset sourcing
Royalty-free HDRI, PBR textures and rigged GLB humans are fine for Zack D-style work. Record source and licence per asset in `NOTICE.md` of the project.
