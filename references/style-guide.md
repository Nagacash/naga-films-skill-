# Style guide template

Write this as an MD file and keep a `references/` folder beside it with the reference frames. The guide is what the render step reads first, so make it detailed enough to reproduce the look one-to-one.

```markdown
# <Style name> — style guide

## Goal
One sentence: what the film should look and feel like, and for whom.

## References
- ref1: <link or file>, what to copy from it (look / pacing / camera)
- ref2: ...
Frames: references/frames/...

## World and look
- Background: <e.g. painted 3D environment, flat 2D, photoreal>
- Characters: <e.g. 2D stickman, low-poly, realistic>
- Palette: <3–5 hex values>
- Lighting: key / fill / rim, time of day, practical lights
- Texture and grain: <details>

## Camera language
- Default framing, default move, moves to avoid
- Cut rhythm (seconds per shot, average)

## Story and pacing
- Hook (first 2 s)
- Beat structure with timings
- Pace against music or narration

## Sound
- Music genre, tempo (BPM), voiceover yes/no, SFX rule

## Do / Don't
- Do: <rules that keep the style>
- Don't: <failure modes seen in the references or tests>

## Demo spec
- Length: 10–15 s
- Shots to include: <list>
- Pass criteria: style match, no clipping, no dead frames
```
