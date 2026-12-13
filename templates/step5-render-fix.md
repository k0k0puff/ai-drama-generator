# Step 5: Render & Fix Template

Run the 480p draft first, check every shot, then run the final 1080p.

---

## Draft check prompt

```
Run the 480p draft. When it's done, pull one frame from the middle of every shot onto a sheet,
next to the same frame from the grey box.

For each shot tell me:
- Does the camera match the grey box?
- Is everything the right size?
- Is anything wrong: extra limbs, a wrong colour, the reference photo copied in place of the action, black bars?

Then give me one fix for each broken shot: a change to the prompt, a better reference image,
or a change to the grey box.

Don't rerun anything until I pick.
```

---

## Final render prompt

```
Apply the fixes I picked. Quote the 1080p price and wait for my OK.
After it renders: check every shot for black bars and crop them out,
add light film grain, and give me the final MP4 plus a sheet with one frame per shot.
```

---

## Two fix strategies

**Option A — Reprompt the whole film:**
Adjust the prompt and rerun. Use this when multiple shots are off.

**Option B — Fix one shot:**
```
Shot [N] is wrong: [WHAT'S WRONG].
Generate just that shot as a [DURATION]-second clip with the same references.
Then splice it into the main video using ffmpeg, replacing the original shot [N].
```

---

## Common post-production fixes (via ffmpeg, no re-render needed)

- Crop black bars
- Add film grain
- Adjust colour grade
- Add letterbox / black bars

---

## HappyWan pricing reference (check on the day — prices change)

| Resolution | Approx credits (25s film) |
|------------|--------------------------|
| 480p draft | ~25 credits |
| 1080p final | ~100 credits |
| Seedance 2.5 1080p | ~400 credits |

**Always run the 480p draft first.**
