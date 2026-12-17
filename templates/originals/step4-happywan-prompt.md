# Step 4: Kling Prompt Builder Template

Builds one prompt per shot from the grey box + reference images.

---

## Prompt (ask Claude to write the Kling prompts)

```
Write the Kling prompts for this film.
Use the grey box video for camera, timing, and action.
Use the reference images for look and characters.

For each shot write:
1. Shot number and timecode (match the grey box exactly)
2. Positive prompt — one short paragraph: camera move, then what physically happens, then how it looks
3. Negative prompt — what must not appear (grey shapes, backdrop colours, extra people, text)
4. Camera motion — one Kling keyword: pan left / pan right / zoom in / zoom out / tilt up / tilt down / rotate / static
5. Reference image — which ref file to attach (character sheet or location ref)
6. Duration — 5s or 10s

Save the full list as prompts/[TITLE]-kling.txt.
Then tell me the total draft cost (number of shots × clip price) and wait for my OK.
```

---

## Per-shot format

```
SHOT [N] — [start]s to [end]s
Positive: [camera move]. [what happens]. [look: lighting, texture, weight]
Negative: grey box shapes, reference backdrop, duplicate characters, text, logos
Camera: [Kling motion keyword]
Reference: refs/[filename]
Duration: [5s or 10s]
```

---

## Kling camera motion keywords

| Keyword | Use for |
|---------|---------|
| `static` | locked-off shots, dialogue |
| `pan left` / `pan right` | following lateral movement |
| `tilt up` / `tilt down` | reveal shots, looking up/down |
| `zoom in` / `zoom out` | emphasis, wide reveal |
| `rotate` | orbit around subject |

---

## Prompt writing rules

- Keep positive prompts under 200 words per shot
- Camera move always comes first in the positive prompt
- One reference image per shot (Kling img2video mode)
- Match shot duration to grey box — 5s for fast cuts, 10s for slow/wide shots
- Describe weight and surface texture for anything large (vehicles, structures, creatures)
- One light source only — name its direction every shot
