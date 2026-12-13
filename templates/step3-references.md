# Step 3: Reference Images Template

Generate character sheets and empty location photos via Higgsfield MCP.

---

## Prompt

```
Using Higgsfield, make the reference images for this film.
Tell me the credit cost before you start, make one image at a time, and show me each before moving on.

Characters: one reference sheet for each of [CHARACTERS], on a plain mid-grey background
with flat, even light. Panels: [FULL BODY FRONT, FULL BODY BACK, FACE CLOSE-UP].
They look like this: [LOOKS, CLOTHES, AGE, BUILD].
Each sheet should read as plain photographs of a real [PERSON / ANIMAL], not a render or a model.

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

- 1× character sheet per character (front / back / face close-up panels)
- 1× location photo per unique camera position in the shot list (empty, no characters)
- Optional: macro of a character's eye or face detail for close-up shots

HappyWan accepts up to **50 reference images** and **10 reference videos** in one job.
