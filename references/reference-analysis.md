# Reference analysis

Goal: turn 2–3 reference videos into a shot list and style facts the agent can reproduce.

## Inputs
- Reference links or local files. Download only the videos the user named.
- Optional: a reverse-engineering pass with the `rea-video` skill (report + VIDEO.md) if installed.

## Steps
1. **Ingest.** Use `watch` (claude-video) to get frames and transcript. Frames: auto-scaled keyframes. Transcript: native captions first. With a Gemini key, let the model watch the whole video and answer timestamped questions.
2. **Shot list.** One row per shot: start/end time, framing (wide/medium/close), camera move, subject, action, on-screen text, cut type.
3. **Look.** Background, character style, palette, lighting (key, fill, rim), texture, grain, depth of field.
4. **Script.** Hook in the first 2 s, beat structure, pacing against music or narration (beats per second).
5. **Sound.** Music genre and tempo, voiceover yes/no, SFX density.
6. **Per-shot prompt.** One reproducible prompt per shot (what rea-video calls the reverse-engineered prompt). Keep it concrete: subject, action, camera, lighting, style tokens.
7. **Route call.** Mark each shot: free local / AI video / needs footage. Hand to `render-routes.md`.

8. **Contact sheet.** Build one grid of evenly spaced reference frames (one image, labelled by timestamp). Put it in the prompt and the style guide. Each render is checked against it, frame by frame.

## Output
- `analysis/shot-list.md` (table) and `analysis/style-facts.md` (look, pacing, sound).
- Feed both into `style-guide.md`.

## Checks
- Every shot has a camera move or a stated static reason.
- Lighting described in words, not just "cinematic".
- If a reference frame cannot be matched, say so; do not smooth it over.
