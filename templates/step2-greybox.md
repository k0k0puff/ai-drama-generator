# Step 2: Grey Box (HyperFrames + Three.js Animatic)

Each grey box is its own HyperFrames project. Claude writes the Three.js scene
inside the HyperFrames HTML composition. HyperFrames renders it to MP4.

---

## Setup (once per film)

```bash
# From the project root:
npx hyperframes init films/[film-name] --example blank --non-interactive
cd films/[film-name]
```

---

## Main Prompt (give Claude after init)

```
Build a grey-box animatic of the shot list above in Three.js and render it to an MP4
with HyperFrames (npm run render). It is the motion reference for an AI video model,
so it only has to carry camera position, lens, framing, timing, scale and motion.

- Output: 1920x1080, 24 fps, exactly [LENGTH] seconds, silent.
- Build the world in metres and make everything its true size.
- Flat grey materials. No textures, no fancy lighting.
- Give each thing that matters its own flat colour, and write me the colour key.
  [E.G. MAIN CHARACTER ORANGE, VEHICLES YELLOW]
- Mark what the blockout can't show with simple shapes: orange discs for fire, white puffs for spray.
- Hard cuts at the shot list's times.

HyperFrames rules:
- Three.js must be driven by the GSAP timeline seek position, not requestAnimationFrame time
- Use Three.js from CDN: https://cdn.jsdelivr.net/npm/three@0.187.0/build/three.module.js
- No Date.now(), no Math.random(), no network fetches — deterministic only
- Register the GSAP timeline on window.__timelines["main"]
- Run npx hyperframes check after every change and fix all errors

Don't stop to ask questions: make sensible choices and note them.
Render it, take snapshots with npx hyperframes snapshot --at [times], and fix anything that reads wrong.
When done, give me the MP4 path, a sheet with one frame from every shot, and a NOTES.md.
```

---

## Full Brief Format (for complex scenes)

```
Build a grey-box blockout animatic of the film below inside the HyperFrames project
and render it to an MP4 with npm run render.

It will be used as the motion reference for an AI video model (HappyWan), which re-renders
it photoreal from character sheets. The blockout only carries camera position, lens,
framing, timing, scale and motion. Materials stay flat grey, plus key colours per object.
No textures, no fancy lighting.

Output: 1920x1080, 24 fps, [LENGTH] s, silent.

Work until the MP4 exists. Run npx hyperframes check after every change. Take snapshots
at every shot boundary with npx hyperframes snapshot --at [times] and fix anything that
reads wrong. Do not stop to ask questions — note choices in NOTES.md.

THE WORLD (units in metres)
[DESCRIBE EVERY ELEMENT WITH REAL SIZES]

COLOUR KEY (keep to it)
- [CHARACTER]: [COLOUR]
- [VEHICLE]: [COLOUR]
- Fire and muzzle flash: orange discs
- Spray and surf: white puffs
- Smoke: dark puffs

[CHARACTER DESCRIPTIONS WITH SIZES]

SHOTS
[SHOT LIST TABLE]

SCALE RULES
- The camera only goes where a real camera crew could stand.
- Show anything huge in parts and against something known.
- Seen whole at most twice.
- Dark mass against a brighter sky wherever possible.
```

---

## Iteration Prompt (for fixes)

```
Notes on the animatic:
1. Shot [N]: [WHAT'S WRONG, AND WHAT YOU WANT INSTEAD].
2. [THING] reads as [A BOX / TOO SMALL / UNCLEAR]. Rebuild it so it reads as [WHAT IT IS].

Keep the old video as v1 (rename it), re-render, take snapshots at the changed shots,
fix anything that reads wrong, and add what you changed to NOTES.md.
```

---

## Commands inside the film folder

```bash
npm run dev                              # live browser preview
npx hyperframes preview --background    # agent-safe persistent preview
npx hyperframes snapshot --at 1,3,5,8   # check frames at those seconds
npx hyperframes check                   # lint + runtime + layout (always run after edits)
npm run render                          # render to MP4
```

---

## Key principle

**The model films exactly what the box shows. A dull box gives you a dull film.**

The colour key matters — name every shape. Anything unnamed, the video model has to guess.

HyperFrames drives the timeline by seeking GSAP — Three.js animation must follow
the timeline's current time, not wall-clock time.
