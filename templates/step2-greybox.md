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

---

## Detail standard — "grey box" does NOT mean literal grey boxes

The AI video model uses this animatic to identify every element. If it cannot tell what
something is from the geometry, it will guess wrong. Build enough detail that each object
is unambiguous.

### Characters (humans)
- **Head**: skin-coloured sphere/oval, NOT orange or grey
- **Face**: eyes (white sphere + dark pupil), eyebrows, nose bump, mouth (open O-shape
  for shock; closed line for neutral). Eyes must be wide and pupils visible for shock expressions.
- **Hair**: separate dark-coloured mass covering top and back of head — cap sphere + back sphere + side wisps
- **Clothing**: torso and legs are DIFFERENT colours — e.g. red jacket + dark jeans, not one uniform box.
  Show collar, sleeve ends.
- **Hands**: small skin-coloured sphere at end of each arm
- **Shoes**: small dark boxes at feet, slightly longer than the leg width
- **Arms**: shoulder pivot groups so rotation looks correct. Arms hang from shoulders, not from torso centre.
- **Face direction**: place face features (eyes, mouth) on the side of the head facing the camera
  for close-up and medium shots. If camera is on the +Z side, features go at local +Z.
  Verify in snapshot — if you see the back of the head, move the camera to the other side.

### Creatures / monsters
- **Body**: multiple overlapping spheres/ellipsoids to create an organic silhouette — NOT a single box
- **Limbs**: cylinders with sphere joints at shoulders/hips; forearms at a different angle to upper arms
- **Claws/hands**: 3 cone spikes at the end of each forearm
- **Head**: flattened sphere, distinct from body, with visible facial features
- **Eyes**: glowing emissive spheres (use `emissive` + `emissiveIntensity` on MeshLambertMaterial)
- **Teeth**: small cone or box shapes if the creature has a visible mouth
- **Surface texture**: scatter 6–10 small bump spheres across the body for a craggy, non-smooth look
- **Spines/horns**: cone shapes on head and back

### Buildings
- **Windows**: rows of PlaneGeometry or thin BoxGeometry tiles on building faces — blue-grey colour (#7aaac8)
  Use a helper function: `makeBuilding(x, z, w, d, h, mat, numWindowsWide)` that places
  evenly-spaced window planes on both the front and back faces.
- **Style variation**: alternate between plain concrete material and a blue-tinted glass-tower material
- **Window count**: roughly one window every 4–5 m of width, every 5 m of height

### Vehicles (cars)
- **Body**: low box for chassis + slightly narrower taller box for cabin, NOT a single uniform box
- **Windshields**: PlaneGeometry in a blue-grey glass colour, front and rear
- **Wheels**: 4× CylinderGeometry rotated 90° on Z, one at each corner
- **Colour variety**: park multiple cars in different colours (red, blue, white, yellow)

### Street / environment
- **Sidewalks**: lighter-coloured PlaneGeometry strips on both sides of the road
- **Road surface**: darker PlaneGeometry under the sidewalks
- **Centre line**: short PlaneGeometry dashes along the road centre
- **Street lights**: pole (CylinderGeometry) + horizontal arm + lamp head box with emissive material,
  placed every 30–40 m on both sides
- **Road markings**: white/light dashes for lane dividers

### Three.js geometry tips
- Never use `Object.assign` to set `.position` on a Mesh — it is read-only. Always use
  `mesh.position.set(x, y, z)` or `mesh.position.y = value`.
- Use `MeshLambertMaterial` for all surfaces. Add `emissive` colour for glowing elements (eyes, lamps).
- Helper pattern for a building with windows:
  ```js
  function makeBuilding(x, z, w, d, h, mat, nWx) {
    const g = new THREE.Group();
    const body = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), mat);
    body.position.y = h / 2;
    g.add(body);
    // windows on -Z and +Z faces
    const nWy = Math.floor(h / 5);
    const spacX = w / (nWx + 1), spacY = h / (nWy + 1);
    for (let wx = 0; wx < nWx; wx++) {
      for (let wy = 0; wy < nWy; wy++) {
        [-1, 1].forEach(side => {
          const win = new THREE.Mesh(new THREE.PlaneGeometry(spacX*0.55, spacY*0.55), mWindow);
          win.position.set(-w/2 + spacX*(wx+1), spacY*(wy+1), side*(d/2+0.02));
          if (side < 0) win.rotation.y = Math.PI;
          g.add(win);
        });
      }
    }
    g.position.set(x, 0, z);
    return g;
  }
  ```
