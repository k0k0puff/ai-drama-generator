# Step 5: Render & Fix Template

Generate each shot via Kling, check against the grey box, fix broken shots, splice with ffmpeg.

---

## Draft generation prompt

```
Generate each shot at draft quality using the prompts in prompts/[TITLE]-kling.txt.
Do them one at a time. After each one, pull one frame from the middle of the shot
and show it next to the same frame from the grey box.

For each shot tell me:
- Does the camera move match the grey box?
- Is everything the right size?
- Anything wrong: extra limbs, wrong colour, black bars, mismatched reference?

After all shots are done, give me one fix for each broken shot:
reprompt, swap reference image, or change the grey box.
Don't rerun anything until I pick.
```

---

## Final render prompt

```
Apply the fixes I picked and regenerate broken shots at high quality.
Splice all shots together in order using ffmpeg.
After splicing: crop any black bars, add light film grain, give me the final MP4
plus a sheet with one frame per shot.
```

---

## Splice command (ffmpeg)

Build a concat list file, then run:

```bash
# Create concat list
# file 'out/shot-01.mp4'
# file 'out/shot-02.mp4'
# ...

ffmpeg -f concat -safe 0 -i out/concat.txt -c copy out/[film-name]-draft.mp4
```

---

## Fix strategies

**Option A — Reprompt the shot:**
Rewrite the positive prompt and regenerate. Use when the action or framing is wrong.

**Option B — Swap reference image:**
Generate a new Higgsfield reference and rerun the shot with the new image attached.

**Option C — Fix grey box first:**
If the camera or timing is wrong, fix the grey box, re-render it, then regenerate the shot.

---

## Common post-production fixes (ffmpeg, no re-render)

```bash
# Crop black bars
ffmpeg -i out/film.mp4 -vf "crop=1920:816:0:132" out/film-cropped.mp4

# Add film grain
ffmpeg -i out/film.mp4 -vf "noise=alls=8:allf=t" out/film-grain.mp4

# Splice a fixed shot into the main video (replace shot between 12s–14s)
ffmpeg -i out/film.mp4 -i out/shot-fix.mp4 \
  -filter_complex "[0:v]trim=0:12,setpts=PTS-STARTPTS[a];[1:v]setpts=PTS-STARTPTS[b];[0:v]trim=14:end,setpts=PTS-STARTPTS[c];[a][b][c]concat=n=3:v=1[out]" \
  -map "[out]" out/film-fixed.mp4
```

---

## Kling pricing reference (check on the day — prices change)

| Mode | Approx cost per 5s clip |
|------|------------------------|
| Standard quality | ~$0.14 |
| High quality | ~$0.35 |
| 10s clip (high quality) | ~$0.70 |

**Always run standard quality first. Regenerate only broken shots at high quality.**
