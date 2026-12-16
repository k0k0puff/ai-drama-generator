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

Build every human with `makeCharacter(config)` — a helper that creates a fully articulated
Group hierarchy. Every joint is a THREE.Group whose pivot sits at the joint centre.
All animation is driven imperatively in `renderAt(t)` by reading/setting `.rotation`
on the returned Group refs — never use internal GSAP tweens on joints.

**Joint hierarchy (Groups, root → leaves):**

```
root  (position = world placement; feet at y = 0)
 └─ hips           (pivot at pelvis centre, y ≈ 0.52 × s)
     ├─ spine1      (waist, y ≈ 0.72 × s from root)
     │   └─ spine2  (chest, y ≈ 0.97 × s from root)
     │       ├─ shoulderL / shoulderR  (ball-socket, pivot at shoulder joint)
     │       │   └─ upperArm
     │       │       └─ elbow          (hinge, pivot at elbow)
     │       │           └─ forearm
     │       │               └─ wrist  (swivel, pivot at wrist)
     │       │                   └─ hand mesh
     │       └─ neck  (pivot at base of neck, y ≈ 1.47 × s from root)
     │           └─ head Group  (pivot at base of skull)
     │               ├─ skull mesh  (SphereGeometry, scaleY = 1.15)
     │               ├─ jaw Group   (pivot at jaw hinge — jaw.rotation.x opens chin)
     │               ├─ browL / browR  (flat BoxGeometry, pivot at inner brow corner)
     │               ├─ eyeL / eyeR   (white SphereGeometry + dark CircleGeometry disc)
     │               └─ mouthGroup    (holds swappable expression meshes)
     ├─ hipL / hipR  (ball-socket, pivot at hip socket)
     │   └─ thigh
     │       └─ knee  (hinge)
     │           └─ shin
     │               └─ ankle  (hinge)
```

**`makeCharacter(config)` — full reference implementation:**

```js
function makeCharacter(config) {
  const {
    height   = 1.75,    // metres — scales all geometry
    topMat,             // MeshLambertMaterial for torso + arms (jacket/shirt colour)
    bottomMat,          // MeshLambertMaterial for legs (trousers/skirt colour)
    skinMat,            // MeshLambertMaterial for head + hands (skin tone, NOT grey)
    hairMat,            // MeshLambertMaterial for hair mass (dark)
    accentMat,          // optional: collar and sleeve-end bands
    expression = 'neutral', // 'neutral' | 'smile' | 'frown' | 'shocked'
  } = config;

  const s = height / 1.75;

  // ── ROOT ─────────────────────────────────────────────────────────────────
  const root = new THREE.Group();

  // Shoes — live on root so feet stay at y=0 regardless of knee/ankle rotation
  [-1, 1].forEach(side => {
    const shoe = new THREE.Mesh(
      new THREE.BoxGeometry(0.13*s, 0.07*s, 0.24*s), hairMat
    );
    shoe.position.set(side * 0.12*s, 0.035*s, 0.02*s);
    root.add(shoe);
  });

  // ── HIPS ─────────────────────────────────────────────────────────────────
  const hips = new THREE.Group();
  hips.position.set(0, 0.52*s, 0);
  root.add(hips);

  const pelvisMesh = new THREE.Mesh(
    new THREE.BoxGeometry(0.28*s, 0.14*s, 0.18*s), bottomMat
  );
  hips.add(pelvisMesh);

  // Hip joints + legs
  [-1, 1].forEach(side => {
    const hipJoint = new THREE.Group();
    hipJoint.position.set(side * 0.11*s, 0, 0);
    hips.add(hipJoint);

    const thigh = new THREE.Mesh(
      new THREE.CylinderGeometry(0.09*s, 0.08*s, 0.40*s), bottomMat
    );
    thigh.position.y = -0.20*s;
    hipJoint.add(thigh);

    const knee = new THREE.Group();
    knee.position.y = -0.42*s;
    hipJoint.add(knee);

    const shin = new THREE.Mesh(
      new THREE.CylinderGeometry(0.07*s, 0.065*s, 0.38*s), bottomMat
    );
    shin.position.y = -0.19*s;
    knee.add(shin);

    const ankle = new THREE.Group();
    ankle.position.y = -0.40*s;
    knee.add(ankle);
  });

  // ── SPINE ────────────────────────────────────────────────────────────────
  const spine1 = new THREE.Group();
  spine1.position.set(0, 0.20*s, 0);  // relative to hips
  hips.add(spine1);

  const waistMesh = new THREE.Mesh(
    new THREE.BoxGeometry(0.30*s, 0.18*s, 0.20*s), topMat
  );
  spine1.add(waistMesh);

  const spine2 = new THREE.Group();
  spine2.position.set(0, 0.22*s, 0);  // relative to spine1
  spine1.add(spine2);

  const torsoMesh = new THREE.Mesh(
    new THREE.BoxGeometry(0.40*s, 0.30*s, 0.22*s), topMat
  );
  torsoMesh.position.y = 0.08*s;
  spine2.add(torsoMesh);

  if (accentMat) {
    const collar = new THREE.Mesh(
      new THREE.BoxGeometry(0.42*s, 0.07*s, 0.24*s), accentMat
    );
    collar.position.set(0, 0.24*s, 0);
    spine2.add(collar);
  }

  // ── SHOULDERS + ARMS ─────────────────────────────────────────────────────
  [-1, 1].forEach(side => {
    const shoulder = new THREE.Group();
    shoulder.position.set(side * 0.24*s, 0.16*s, 0);
    spine2.add(shoulder);

    const upperArm = new THREE.Mesh(
      new THREE.CylinderGeometry(0.07*s, 0.065*s, 0.34*s), topMat
    );
    upperArm.position.y = -0.17*s;
    shoulder.add(upperArm);

    const elbow = new THREE.Group();
    elbow.position.y = -0.36*s;
    shoulder.add(elbow);

    const forearm = new THREE.Mesh(
      new THREE.CylinderGeometry(0.06*s, 0.055*s, 0.30*s), topMat
    );
    forearm.position.y = -0.15*s;
    elbow.add(forearm);

    if (accentMat) {
      const sleeveEnd = new THREE.Mesh(
        new THREE.CylinderGeometry(0.065*s, 0.065*s, 0.04*s), accentMat
      );
      sleeveEnd.position.y = -0.30*s;
      elbow.add(sleeveEnd);
    }

    const wrist = new THREE.Group();
    wrist.position.y = -0.32*s;
    elbow.add(wrist);

    const hand = new THREE.Mesh(
      new THREE.SphereGeometry(0.065*s, 8, 6), skinMat
    );
    hand.position.y = -0.04*s;
    wrist.add(hand);

    // Natural rest angle: arms hang with slight outward cant
    shoulder.rotation.z = side * 0.08;
  });

  // ── NECK ─────────────────────────────────────────────────────────────────
  const neck = new THREE.Group();
  neck.position.set(0, 0.28*s, 0);  // relative to spine2
  spine2.add(neck);

  const neckMesh = new THREE.Mesh(
    new THREE.CylinderGeometry(0.07*s, 0.08*s, 0.13*s), skinMat
  );
  neckMesh.position.y = 0.065*s;
  neck.add(neckMesh);

  // ── HEAD ─────────────────────────────────────────────────────────────────
  const head = new THREE.Group();
  head.position.set(0, 0.16*s, 0);  // relative to neck
  neck.add(head);

  // Skull — oval sphere, slightly taller than wide
  const skullMesh = new THREE.Mesh(
    new THREE.SphereGeometry(0.19*s, 20, 14), skinMat
  );
  skullMesh.scale.y = 1.15;
  skullMesh.position.set(0, 0.14*s, 0);
  head.add(skullMesh);

  // Jaw (pivot at rear-lower face; jaw.rotation.x opens chin downward)
  const jaw = new THREE.Group();
  jaw.position.set(0, 0.06*s, 0.10*s);
  head.add(jaw);
  const chinMesh = new THREE.Mesh(
    new THREE.BoxGeometry(0.14*s, 0.07*s, 0.14*s), skinMat
  );
  chinMesh.position.set(0, 0, 0.04*s);
  jaw.add(chinMesh);

  // Hair — cap over top of skull + back mass
  const hairCap = new THREE.Mesh(
    new THREE.SphereGeometry(0.20*s, 14, 10), hairMat
  );
  hairCap.scale.set(1, 0.70, 1);
  hairCap.position.set(0, 0.22*s, -0.02*s);
  head.add(hairCap);
  const hairBack = new THREE.Mesh(
    new THREE.SphereGeometry(0.15*s, 10, 8), hairMat
  );
  hairBack.position.set(0, 0.10*s, -0.17*s);
  head.add(hairBack);

  // Brow groups (pivot at inner brow corner; brow.rotation.z = furrow/raise)
  [-1, 1].forEach(side => {
    const brow = new THREE.Group();
    brow.position.set(side * 0.03*s, 0.21*s, 0.17*s);
    head.add(brow);
    const browMesh = new THREE.Mesh(
      new THREE.BoxGeometry(0.08*s, 0.025*s, 0.025*s), hairMat
    );
    browMesh.position.set(side * 0.04*s, 0, 0);
    brow.add(browMesh);
  });

  // Eyes — white sphere + dark disc on face surface (z ≈ 0.17)
  [-1, 1].forEach(side => {
    const eyeWhite = new THREE.Mesh(
      new THREE.SphereGeometry(0.038*s, 16, 12),
      new THREE.MeshLambertMaterial({ color: 0xffffff })
    );
    eyeWhite.position.set(side * 0.07*s, 0.17*s, 0.17*s);
    head.add(eyeWhite);
    const pupil = new THREE.Mesh(
      new THREE.CircleGeometry(0.022*s, 14),
      new THREE.MeshLambertMaterial({ color: 0x080404 })
    );
    pupil.position.set(side * 0.07*s, 0.17*s, 0.207*s);
    head.add(pupil);
  });

  // Mouth — group of swappable expression meshes
  const mouthGroup = new THREE.Group();
  mouthGroup.position.set(0, 0.09*s, 0.187*s);
  head.add(mouthGroup);

  // neutral: thin closed lip line
  const mNeutral = new THREE.Mesh(
    new THREE.BoxGeometry(0.08*s, 0.016*s, 0.01*s),
    new THREE.MeshLambertMaterial({ color: 0x8b4040 })
  );
  mNeutral.visible = (expression === 'neutral');
  mouthGroup.add(mNeutral);

  // smile: arc of 5 boxes curving upward at corners
  for (let i = 0; i < 5; i++) {
    const a = (i / 4 - 0.5) * 1.0;
    const mb = new THREE.Mesh(
      new THREE.BoxGeometry(0.018*s, 0.016*s, 0.01*s),
      new THREE.MeshLambertMaterial({ color: 0x8b4040 })
    );
    mb.position.set(Math.sin(a) * 0.038*s, Math.cos(a) * 0.012*s - 0.012*s, 0);
    mb.rotation.z = a;
    mb.visible = (expression === 'smile');
    mouthGroup.add(mb);
  }

  // frown: arc of 5 boxes curving downward at corners
  for (let i = 0; i < 5; i++) {
    const a = (i / 4 - 0.5) * 1.0;
    const mb = new THREE.Mesh(
      new THREE.BoxGeometry(0.018*s, 0.016*s, 0.01*s),
      new THREE.MeshLambertMaterial({ color: 0x8b4040 })
    );
    mb.position.set(Math.sin(a) * 0.038*s, -Math.cos(a) * 0.012*s + 0.012*s, 0);
    mb.rotation.z = -a;
    mb.visible = (expression === 'frown');
    mouthGroup.add(mb);
  }

  // shocked: open torus (O-shape)
  const mShocked = new THREE.Mesh(
    new THREE.TorusGeometry(0.028*s, 0.012*s, 6, 10),
    new THREE.MeshLambertMaterial({ color: 0x1a0000 })
  );
  mShocked.visible = (expression === 'shocked');
  mouthGroup.add(mShocked);

  // ── RETURN ───────────────────────────────────────────────────────────────
  // Add root to scene: scene.add(char.root); char.root.position.set(x, 0, z)
  return { root, hips, spine1, spine2, neck, head, jaw, mouthGroup };
}
```

**Expression switching in `renderAt(t)`** — swap `.visible` on hard cuts, never tween:
```js
// At a shot boundary where expression changes:
char.mouthGroup.children.forEach(m => m.visible = false);
char.mouthGroup.children[1].visible = true;  // 0=neutral 1-5=smile 6-10=frown 11=shocked
```

**Head rotation as body language — set deliberately per shot:**
- `head.rotation.x = +0.4` to `+0.6` → looking down (shame, grief, submission)
- `head.rotation.x = -0.3` → looking up (awe, defiance, disbelief)
- `head.rotation.y = ±0.4` to `±0.8` → turning away or toward another character
- `head.rotation.z = ±0.15` → head tilt (curiosity, sympathy)
- Nod: in `renderAt(t)`, `head.rotation.x = t < nodMid ? lerp(0, 0.4, ...) : lerp(0.4, 0, ...)`

**Clothing rule:** `topMat` and `bottomMat` MUST be visually distinct. Never one uniform
colour for the whole body. Example: dark navy jacket + charcoal trousers, or red blouse + dark jeans.

**Face direction:** features (eyes, mouth) always face the camera side. If camera is on +Z,
all face features sit at local +Z of the head Group. Verify in snapshot — if the back of the
head is visible, rotate `neck.rotation.y` by π.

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

---

## Props & set dressing

Build every drama prop to its real shape. The rule: **minimum geometry that makes the
object unambiguous from any camera angle in the shot.** A vertical cylinder with a flame
is a candle; a plain box is not. The AI video model must be able to name the object
without being told.

### Candle
```js
function makeCandle(x, y, z) {
  const g = new THREE.Group();
  const body = new THREE.Mesh(
    new THREE.CylinderGeometry(0.025, 0.025, 0.22, 10),
    new THREE.MeshLambertMaterial({ color: 0xf5f0e0 })
  );
  body.position.y = 0.11;
  g.add(body);
  const flame = new THREE.Mesh(
    new THREE.ConeGeometry(0.015, 0.045, 7),
    new THREE.MeshLambertMaterial({ color: 0xff8800, emissive: 0xff6600, emissiveIntensity: 1.5 })
  );
  flame.position.y = 0.245;
  g.add(flame);
  g.position.set(x, y, z);
  return g;
}
```

### Table
```js
function makeTable(x, y, z, w = 1.4, d = 0.7, h = 0.76) {
  const g = new THREE.Group();
  const woodMat = new THREE.MeshLambertMaterial({ color: 0x6b3d1e });
  const top = new THREE.Mesh(new THREE.BoxGeometry(w, 0.06, d), woodMat);
  top.position.y = h;
  g.add(top);
  const lx = w/2 - 0.07, lz = d/2 - 0.06, lh = h - 0.03;
  [[lx,lz],[lx,-lz],[-lx,lz],[-lx,-lz]].forEach(([ix,iz]) => {
    const leg = new THREE.Mesh(new THREE.CylinderGeometry(0.03, 0.03, lh), woodMat);
    leg.position.set(ix, lh/2, iz);
    g.add(leg);
  });
  g.position.set(x, y, z);
  return g;
}
```

### Chair
```js
function makeChair(x, y, z, facingY = 0) {
  const g = new THREE.Group();
  const mat = new THREE.MeshLambertMaterial({ color: 0x5a3010 });
  const seat = new THREE.Mesh(new THREE.BoxGeometry(0.48, 0.05, 0.46), mat);
  seat.position.y = 0.46;
  g.add(seat);
  const back = new THREE.Mesh(new THREE.BoxGeometry(0.48, 0.52, 0.05), mat);
  back.position.set(0, 0.72, -0.21);
  g.add(back);
  [[0.21,0.19],[0.21,-0.19],[-0.21,0.19],[-0.21,-0.19]].forEach(([lx,lz]) => {
    const leg = new THREE.Mesh(new THREE.CylinderGeometry(0.025, 0.025, 0.46), mat);
    leg.position.set(lx, 0.23, lz);
    g.add(leg);
  });
  g.position.set(x, y, z);
  g.rotation.y = facingY;
  return g;
}
```

### Door (with explicit hinge side)
```js
// hingeSide: -1 = hinge on left (panel extends right), +1 = hinge on right
// Open by rotating: door.rotation.y = hingeSide * angle  (angle in radians, e.g. Math.PI/2)
function makeDoor(x, z, hingeSide = -1, mat) {
  const doorMat = mat || new THREE.MeshLambertMaterial({ color: 0x4a2d0a });
  const g = new THREE.Group();
  g.position.set(x, 1.05, z);  // pivot at floor-level hinge edge, mid-height
  const panel = new THREE.Mesh(new THREE.BoxGeometry(0.9, 2.1, 0.07), doorMat);
  panel.position.x = -hingeSide * 0.45;  // panel hangs away from hinge pivot
  g.add(panel);
  const handle = new THREE.Mesh(
    new THREE.SphereGeometry(0.04, 8, 6),
    new THREE.MeshLambertMaterial({ color: 0xb8860b })
  );
  handle.position.set(-hingeSide * 0.82, 0, 0.07);
  g.add(handle);
  return g;
}
```

### Bed
```js
function makeBed(x, z, w = 1.6, l = 2.1) {
  const g = new THREE.Group();
  const frame = new THREE.MeshLambertMaterial({ color: 0x3d1f00 });
  const bedding = new THREE.MeshLambertMaterial({ color: 0x8b1a1a });
  const pillow = new THREE.MeshLambertMaterial({ color: 0xf0ede0 });
  const platf = new THREE.Mesh(new THREE.BoxGeometry(w + 0.1, 0.36, l + 0.1), frame);
  platf.position.y = 0.18;
  g.add(platf);
  const mattress = new THREE.Mesh(new THREE.BoxGeometry(w, 0.20, l), bedding);
  mattress.position.y = 0.46;
  g.add(mattress);
  const hb = new THREE.Mesh(new THREE.BoxGeometry(w + 0.1, 0.9, 0.1), frame);
  hb.position.set(0, 0.8, -l/2);
  g.add(hb);
  const pil = new THREE.Mesh(new THREE.BoxGeometry(w * 0.75, 0.10, 0.44), pillow);
  pil.position.set(0, 0.58, -l/2 + 0.28);
  g.add(pil);
  g.position.set(x, 0, z);
  return g;
}
```

### Floor lamp
```js
function makeFloorLamp(x, z) {
  const g = new THREE.Group();
  const pole = new THREE.Mesh(
    new THREE.CylinderGeometry(0.025, 0.030, 1.6),
    new THREE.MeshLambertMaterial({ color: 0x444444 })
  );
  pole.position.y = 0.80;
  g.add(pole);
  const shade = new THREE.Mesh(
    new THREE.ConeGeometry(0.22, 0.28, 10, 1, true),  // open cone, wide end down
    new THREE.MeshLambertMaterial({ color: 0xd4b870, emissive: 0xffcc44, emissiveIntensity: 0.6, side: THREE.DoubleSide })
  );
  shade.rotation.x = Math.PI;  // flip so open end faces down
  shade.position.y = 1.72;
  g.add(shade);
  g.position.set(x, 0, z);
  return g;
}
```

### Stairs
```js
function makeStairs(x, y, z, steps = 6, stepW = 1.4, stepH = 0.18, stepD = 0.28) {
  const g = new THREE.Group();
  const mat = new THREE.MeshLambertMaterial({ color: 0x888070 });
  for (let i = 0; i < steps; i++) {
    const step = new THREE.Mesh(
      new THREE.BoxGeometry(stepW, stepH * (i + 1), stepD), mat
    );
    step.position.set(0, stepH * (i + 1) / 2, i * stepD);
    g.add(step);
  }
  g.position.set(x, y, z);
  return g;
}
```

### Cup / glass
```js
function makeCup(x, y, z) {
  const g = new THREE.Group();
  const glassMat = new THREE.MeshLambertMaterial({
    color: 0xd0e8f0, emissive: 0x88aacc, emissiveIntensity: 0.3, side: THREE.DoubleSide
  });
  const body = new THREE.Mesh(
    new THREE.CylinderGeometry(0.038, 0.030, 0.10, 10, 1, true),  // open-top
    glassMat
  );
  body.position.y = 0.05;
  g.add(body);
  const base = new THREE.Mesh(
    new THREE.CylinderGeometry(0.030, 0.028, 0.008, 10),
    new THREE.MeshLambertMaterial({ color: 0xd0e8f0 })
  );
  base.position.y = 0.004;
  g.add(base);
  g.position.set(x, y, z);
  return g;
}
```

---

## Character & object positioning

**The most common greybox problem is characters clipping through props or standing in
the wrong place after an action.** Two rules fix most cases:

1. **Result state:** place characters where they ARE after the action — not mid-action.
   If the shot starts with a maid having just opened a door, she is already standing
   beside the open door, not pushing it.

2. **Minimum clearance:** leave at least **0.1 m** between any character's bounding box
   and any prop or wall. A standing adult's bounding box is ≈ 0.5 m wide × 0.3 m deep.
   Always calculate the position from known measurements — never place by eye.

### Clearance formula
```js
// Character standing beside a table on the +X side
const TABLE_X = 1.4;
const TABLE_HALF_W = 0.7;    // half the table's width
const CHAR_HALF_W  = 0.25;   // half the character's shoulder span
const CLEARANCE    = 0.1;
char.root.position.x = TABLE_X + TABLE_HALF_W + CHAR_HALF_W + CLEARANCE;
// 1.4 + 0.7 + 0.25 + 0.1 = 2.45 — no guessing
```

### Door scene formula
```js
// Door hinge at DOOR_X; panel width = 0.9 m; door is fully open (rotation.y = ±Math.PI/2)
// Character stands just past the free edge of the open door, facing into the room.
const DOOR_HINGE_X  = -1.5;
const DOOR_FREE_EDGE_X = DOOR_HINGE_X + 0.9;  // = -0.6
const CHAR_HALF_W   = 0.25;
const CLEARANCE     = 0.1;
maid.root.position.x = DOOR_FREE_EDGE_X + CHAR_HALF_W + CLEARANCE;  // = -0.6 + 0.25 + 0.1 = -0.25
maid.root.position.z = DOOR_Z - 0.3;   // set back from the door plane into the corridor
maid.root.rotation.y = Math.PI;         // facing away from door, into the corridor
```

### Mandatory snapshot check after placing characters
After positioning all characters for a shot, run:
```bash
npx hyperframes snapshot --at [shot_start_time]
```
Inspect the PNG for all four of these:
1. No mesh interpenetration (no arm inside a wall, no body inside a prop)
2. Feet at floor level (`root.position.y = 0`, shoes touching ground plane)
3. Face visible from the camera angle (eyes readable, not showing the back of the head)
4. At least 0.1 m clearance to the nearest prop

If any check fails, recalculate the position using the formula above and re-snapshot
before proceeding to the next shot.
