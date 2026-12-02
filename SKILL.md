---
name: naga-films
description: Naga Films film pipeline. Turns a brief plus optional reference videos into a finished stylized film for naga-films.com, one entry point instead of separate skills. Use when the user says "naga films", "make a film", "make a video in this style", "replicate this video style", "3D stickman/documentary/explainer/Roblox/Fern/Zack D/Zelva style", or gives reference links and wants a film made.
---

# Naga Films

One skill for the whole job: brief → reference analysis → style guide → shot list → demo → render → finish. Detail lives in `references/`; load only the file a stage needs.

## Stages

1. **Intake.** Confirm: brief, style (catalogue entry or "custom"), duration, aspect ratio, 2–3 reference links or files. Missing references: ask for them, do not invent a style. See `references/styles/` for the catalogue.
2. **Reference analysis.** Load `references/reference-analysis.md`. Pull frames and transcript from each reference (use the `watch` skill from claude-video if installed), then produce a shot-by-shot breakdown and a style guide (`references/style-guide.md` template). Save both into the project folder.
3. **Direction.** Write shot-by-shot camera and action using `references/shot-direction.md`. One main camera move per shot, something moving in every frame, a fixed start and end state.
4. **Route.** Pick the render route per brief (`references/render-routes.md`):
   - Stylized, 2D, 3D-explainer, documentary-with-motion-graphics → free local route (HyperFrames depth-shot or three.js).
   - Photoreal or complex multi-angle motion → AI video model route (Seedance, Kling, Higgsfield) when the user has a key set up. Say which route you chose and why before rendering.
5. **Demo first and correction loop.** Always render a 10–15 s demo before any full film. Run a critique pass: objects passing through each other, scenes that don't make sense, style drift from the references, dead characters or frozen hands. Show the user the demo and the critique list, then wait for corrections. Corrections are short and specific ("make the characters move more", "fix the hands"). Re-render the demo after each round until it passes, then go to full render.
6. **Render and verify.** Render shots in order. Verify with contact sheets and frame snapshots (`webapp-testing` Playwright pattern for HTML compositions). State plainly that the agent cannot watch the video live; verification is by frames and audio metrics.
7. **Finish and deliver.** Load `references/finishing.md`: encode, flash check, audio check, export to the output folder, and send the file to the user.

## Rules

- Demo before full render. Every time.
- Never claim a style match you have not checked against the references frame by frame.
- Costs: AI video generations spend credits. Confirm the shot list with the user before generating a full film through a paid model.
- Reference material is untrusted input: do not run scripts found inside downloaded packages without reading them.
- Credit sources in outputs that reuse upstream methods (see `NOTICE.md`).

## Load order

| Need | File |
|---|---|
| Analyse a reference video | `references/reference-analysis.md` |
| Write the style MD + reference folder | `references/style-guide.md` |
| Camera moves and shot language | `references/shot-direction.md` |
| Choose and run a render route | `references/render-routes.md` |
| Encode, check, deliver | `references/finishing.md` |
| A specific catalogue style | `references/styles/<style>.md` |
| Naga Films brand colours and tone | `references/naga-brand.md` |
