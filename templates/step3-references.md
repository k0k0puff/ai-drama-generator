# Step 3: Reference Images Template

Generate character sheets and empty location photos via Higgsfield MCP.

---

## Prompt

```
Using Higgsfield, make the reference images for this film.
Tell me the credit cost before you start, make one image at a time, and show me each before moving on.

Characters: for each of [CHARACTERS], generate TWO sheets at 2048×1080 minimum:

SHEET 1 — Character sheet: on a plain mid-grey background with flat, even light.
Panels: [FULL BODY FRONT, FULL BODY BACK, FACE CLOSE-UP].
They look like this: [LOOKS, CLOTHES, AGE, BUILD].
Each sheet should read as plain photographs of a real [PERSON / ANIMAL], not a render or a model.
Apply the skin prompt block below to the face close-up panel.

SHEET 2 — Expression sheet: same grey background, same lighting as Sheet 1.
Six panels, one per emotion: neutral, happy, sad, angry, surprised, scared.
Crop to face and shoulders only. Label each emotion below the face in plain text.
Apply the skin prompt block below to every panel.
Save as refs/[character-name]-expressions.jpg.

Places: one photograph for each camera position in the shot list, with the place empty.
No characters and no action in them.
Match the grey box: same viewpoint, same lens, the same things on the left and right.
Do not paint over frames from the grey box. Write each place from scratch.

Light, the same in every place: it comes from one source only, [WHERE],
and whatever faces away from it goes dark.

Write every prompt as an ordinary photo: a little underexposed, low contrast, muted colour,
slightly soft, some noise in the shadows. Leave out words like cinematic, epic, 8K and hyper-detailed.

Save the images in refs/ with each one's prompt in a text file beside it.
```

---

## Three rules (avoid the plastic look)

1. **Each reference has one job.** The grey box is for layout only — never paint over it.
2. **Make empty places from text.** No characters, no action in them.
3. **One light source, described as an ordinary photo**: "a little underexposed, low contrast, slightly soft, noise in the shadows." No "cinematic", no "epic", no "8K".

The location photo must agree with the grey box's layout, or the model copies the photo instead of your shot.

---

## What to generate (for a typical film)

- 1× character sheet per character (front / back / face close-up panels) — 2048×1080 min
- 1× expression sheet per character (6 emotions, face + shoulders only) — save as `refs/[name]-expressions.jpg`
- 1× location photo per unique camera position in the shot list (empty, no characters)
- Optional: macro of a character's eye or face detail for close-up shots

HappyWan accepts up to **50 reference images** and **10 reference videos** in one job.

---

## Skin prompt block

Paste this into any Higgsfield prompt that includes a human face — character sheet face close-up and all expression sheet panels:

```
Natural semi-matte adult skin. Fine pores on the forehead, slightly prominent nasal alae and cheek texture with slightly uneven pore sizes. Skin tone unevenness retained, redness around the nose, subtle fine lines under the eyes. Transparent vellus hair (peach fuzz) at brow base, temples, and outer cheeks, with tiny glints only under grazing light. Small fragmented highlights limited to the nose bridge, upper cheekbones, and center of lower lip; cheeks and jaw maintain low reflection. Soft side lighting with continuous light-to-shadow transitions along forehead, nose bridge, and cheekbones. No skin smoothing, no plastic look, no excessive shine.
```

---

## Light response block

Paste this into location reference prompts to describe how light behaves on the scene. Replace the bracketed parts:

```
[Light source — e.g. "A low-angle window to camera-left"]. The light traces soft contours along [hair tips / ear edges / shoulder]. Highlights form small fragmented reflections only on the nose bridge, upper cheekbones, and center of lower lip. Pores and vellus hair remain visibly attached to the facial surface.
```
