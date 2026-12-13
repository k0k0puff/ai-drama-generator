# Step 4: HappyWan Prompt Builder Template

Synthesises all assets (grey box video + reference images) into the final generation prompt.

---

## Prompt (ask Claude to write the HappyWan prompt)

```
Write the HappyWan prompt for this film.
The grey-box video goes in as @video1 and the reference images as @image1, @image2 and so on.

Put it in this order:
1. What the film is, in three sentences.
2. What each reference is for, one line each.
   The grey video gives the cuts, camera, timing, position and size, and nothing about the look.
   Say what each coloured shape in it stands for.
3. What stays the same in every shot: who is in it, the one light source, the weather, and real sizes.
4. The shots, one paragraph each, with the same times as the grey box.
   Camera first, then what physically happens.
5. How it looks: [E.G. ORDINARY FOOTAGE SHOT BY PEOPLE WHO WERE THERE],
   the lenses, how the camera is held, and how heavy things move.
6. Sound: a plain list of what you would hear. No music.
7. What must not appear: the grey shapes, the sheets' backdrops, a second light source, any text.

Describe in words anything the grey box couldn't show.
Save it as prompts/[TITLE]-happywan.txt.

Then upload everything to Higgsfield and tell me what a 480p draft costs.
Don't start the render until I say so.
```

---

## Prompt structure (the blocks)

Order from the "Rise" film (11,000 characters):

```
[GOAL]
What the film is in 3 sentences.

[REFERENCES]
One line per reference. What the grey video is for.
What each coloured shape in it stands for.
What each image reference is for.

[CONTINUITY]
Who is in it. Exact sizes. The one light source. Weather.

[0-Xs | N shots, hard cuts exactly where @video1 cuts]
Shot 1 (0-Xs): camera position, then what happens.
Shot 2 ...

[VISUAL STYLE]
How the footage looks. Lenses. Camera movement style.
How heavy things behave. Surface materials.

[AUDIO]
<Plain list of sounds>
No music.

[EXCLUSIONS]
Nothing from the grey world. No backdrop from character sheets.
No second light source. No text, logos, captions.

[CONSISTENCY]
Same characters in every shot. Same light.
Every cut lands where @video1 has it.
```

---

## Three lines that did most of the work (from Rise)

- **"Nothing about the look comes from it"** — about the grey box
- **"Light, the same in every shot: it comes from one place only."**
- **"If unsure about size, make the people, ships, jets and cranes smaller."**
