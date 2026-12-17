# Step 4: Kling Prompt Builder Template

Builds one prompt per shot from the grey box + reference images.

> **Show, don't tell.** Eye movements, jaw muscles, and held breath communicate more than words. Plan shots so the AI carries the emotion through micro-expression — not through dialogue delivery.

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
Positive: [camera move]. [what happens]. [performance]. [skin + light]. [look: continuity]
Negative: grey box shapes, reference backdrop, duplicate characters, text, logos, overacting, direct camera stare
Camera: [Kling motion keyword]
Reference: refs/[filename]  ← use expression sheet for emotion shots
Duration: [5s or 10s]
```

### The five positive prompt blocks (in order)

1. **Camera move** — name it first: "Static locked shot." / "Slow push in."
2. **Action** — what physically happens in the scene
3. **Performance block** — how the character delivers the emotion (see below)
4. **Skin + light block** — paste from step 3 skin/light blocks
5. **Continuity** — same age, hair colour, skin, clothing as character sheet

### Performance block (copy and adapt per shot)

Write this for any shot showing a human face:

```
[Character] does not look at the camera. Emotion shown through restraint: [choose from —
jaw tightens / swallows / looks away / bites lower lip / eyes drop / breath held /
blinks once slowly / slight head tilt / finger curls]. No overacting.
Dialogue (if any) overlaps the previous line by 0.1–0.3 seconds.
Reference expression: refs/[character-name]-expressions.jpg ([emotion label]).
```

### Shot timeline block (for dialogue or multi-beat shots)

Add this after the performance block when a shot has more than one emotional moment:

```
Timeline:
0.00s–[X]s: [character] [starting posture/position]. Camera [position].
[X]s–[Y]s: [action or line]. [micro-detail — jaw tenses, eyes drop, shoulder drops].
[Y]s–end: [reaction or held expression].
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
