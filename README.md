<p align="center">
  <img src="assets/banner.png" alt="Naga Films — brief in, finished film out" width="100%">
</p>

# naga-films

By [Naga Films](https://www.naga-films.com/).

One skill for making Naga Films videos: brief plus optional reference videos in, demo and finished film out.

## Install

Source lives at `/Volumes/PortableSSD/CODING/Skills/naga-films`. The global copy at `~/.claude/skills/naga-films` is a symlink to it, so edit only the source.

```bash
ln -s "/Volumes/PortableSSD/CODING/Skills/naga-films" ~/.claude/skills/naga-films
```

## Optional dependencies

Used by the pipeline when present; the skill says so and falls back when missing.

- Three.js skill (3D scenes, cameras, lighting) for the three.js route
- `watch` skill (bradautomates/claude-video): frames and transcripts from reference videos
- `rea-video` (JuneYaooo/rea-video): shot-by-shot reverse engineering
- still-to-film / shot-director (AustinZ21/cinematic-skills): depth shots, flash check, finishing scripts
- webapp-testing (anthropics/skills): Playwright checks on renders

Also needed for the local route: `ffmpeg`, `yt-dlp`, Python 3.10+. AI video routes need the user's own API key.

## Example brief

> Make a 15 s Rick-Clips-style demo: stickman explains why bread goes stale. Refs: two shorts (links). 9:16.

The skill then runs intake, analysis, direction, a 10–15 s demo, and waits for your corrections before any full render.

## Layout

See `SKILL.md` for the stage list and `references/` for the detail files. `NOTICE.md` lists the upstream sources.
