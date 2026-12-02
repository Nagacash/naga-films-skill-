# Finishing and delivery

Adapted from still-to-film `finishing.md` and `scripts/finish.py` (AustinZ21/cinematic-skills).

## Steps
1. **Match shots.** Colour and exposure per shot against the style guide palette. Same grade across the film.
2. **Flash check.** Run `flash_check.py` (upstream) on the cut. Fail on rapid luminance flashing; fix before export.
3. **Audio.** Music level sane, no clipping. Check with `ffmpeg -af volumedetect`. Report mean and max volume.
4. **Encode.** H.264, yuv420p, target aspect (16:9 or 9:16), 30 fps unless the style says otherwise. Keep a master and a social export.
5. **Contact sheet.** Make one and review it for continuity, hands, faces, clipping.
6. **Deliver.** Save to the project output folder and send the mp4 plus the contact sheet to the user. Note what was verified by frame and by audio metrics, and what was not checked by eye.

## Not allowed without asking
- Sound effects beyond music (ask first).
- On-screen text added to the film (ask first).
