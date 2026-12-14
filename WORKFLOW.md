# AI Drama Generator — Workflow

Three.js grey box → Higgsfield references → HappyWan video generation.
All steps run through Claude chat. Browser opens only to review footage.

---

## Tools required

| Tool | Purpose | Status |
|------|---------|--------|
| Three.js | 3D scene rendering inside HyperFrames | ✓ installed |
| HyperFrames | Renders HTML compositions to MP4 | ✓ installed |
| FFmpeg | Post-production splicing and grading | ✓ installed |
| Higgsfield MCP | Image gen (references) + video gen (HappyWan) | ⚠ connect at higgsfield.ai |

---

## Directory structure

```
films/                          ← one HyperFrames project per film
  greybox-template/             ← blank template (copy this for each new film)
  [film-name]/                  ← npx hyperframes init films/[film-name]
    index.html                  ← Three.js scene (Claude writes this)
    NOTES.md                    ← Claude's build notes
    out/[film-name].mp4         ← rendered grey box

shots/                          ← shot list JSON files
  example-shot-list.json

refs/                           ← Higgsfield reference images
  [character]-sheet.jpg
  [location]-[shot].jpg

prompts/                        ← HappyWan generation prompts
  [film-name]-happywan.txt

out/                            ← final Higgsfield video renders
  [film-name]-draft-480p.mp4
  [film-name]-final-1080p.mp4

templates/                      ← prompt templates for each step
  step1-shot-list.md
  step2-greybox.md
  step3-references.md
  step4-happywan-prompt.md
  step5-render-fix.md
```

---

## The 5-step workflow

### Step 1 — Shot List
**You say:** your film idea (length, place, characters with real sizes, what happens)
**I do:** write the shot list as a table (shot #, time, camera, action)
**Output:** `shots/[film-name].json`
**Template:** `templates/step1-shot-list.md`

Rules: camera only where a real crew could stand. Show huge things in parts.
One person as the scale ruler. No storyboard needed — the grey box is the storyboard.

---

### Step 2 — Grey Box
**You say:** ready to build the grey box
**I do:**
1. `npx hyperframes init films/[film-name] --example blank --non-interactive`
2. Write Three.js scene into `films/[film-name]/index.html`
3. Run `npx hyperframes check` and fix all errors
4. Take snapshots at every shot boundary
5. Run `npm run render` to produce the MP4
6. Hand back frame sheet (one frame per shot) + NOTES.md

**You do:** review in browser (`npm run dev` inside the film folder), request changes
**Output:** `films/[film-name]/out/[film-name].mp4`
**Template:** `templates/step2-greybox.md`

**Detail standard (required):** "Grey box" means recognisable 3D shapes, NOT literal boxes.
- Characters: skin-tone face with eyes/mouth/hair, coloured clothing (jacket ≠ pants), hands, shoes
- Creatures: multi-sphere organic body, cylinder limbs with claw spikes, glowing emissive eyes, surface bumps
- Buildings: window grids on facades (PlaneGeometry tiles, blue-grey glass colour)
- Vehicles: cabin + chassis + 4 cylinder wheels + windshield glass
- Street: sidewalks, road markings, street lights (pole + lamp with emissive), parked cars in varied colours
See `templates/step2-greybox.md` → "Detail standard" section for exact geometry patterns.

Do not move to Step 3 until every shot reads correctly.

---

### Step 3 — References
**You say:** ready for references
**I do:** via Higgsfield MCP —
- One character sheet per character (front / back / face close-up, grey background)
- One empty location photo per unique camera position (no characters)
- Quoted credit cost before each image, one at a time

**Output:** `refs/` folder, each image with its prompt in a `.txt` beside it
**Template:** `templates/step3-references.md`

Rules: plain photo style (underexposed, low contrast, slightly soft). No "cinematic".
One light source only. Never paint over grey box frames.

---

### Step 4 — HappyWan Prompt
**You say:** ready to build the prompt
**I do:** synthesise grey box video + all reference images into one structured prompt
(~11,000 characters): [GOAL] → [REFERENCES] → [CONTINUITY] → [SHOTS] →
[VISUAL STYLE] → [AUDIO] → [EXCLUSIONS] → [CONSISTENCY]

**Output:** `prompts/[film-name]-happywan.txt`
**Template:** `templates/step4-happywan-prompt.md`

Upload everything to Higgsfield and quote the 480p draft cost. Wait for your OK.

---

### Step 5 — Render & Fix
**You say:** go on 480p / go on 1080p
**I do:**
- 480p draft via Higgsfield MCP (~25 credits, ~10 min)
- Frame check: one frame per shot vs grey box, flag any broken shots
- Propose fix per broken shot (reprompt / new reference / grey box change)
- 1080p final after your approval (~100 credits, ~50 min)
- Post-process: crop black bars, add film grain, colour grade via ffmpeg

**Output:** `out/[film-name]-final-1080p.mp4`
**Template:** `templates/step5-render-fix.md`

Always run 480p first. HappyWan accepts up to 50 reference images + 10 reference videos.

---

## Render commands (from inside the film folder)

```bash
npm run dev                            # live preview in browser
npx hyperframes snapshot --at 1,5,10  # check frames without full render
npx hyperframes check                  # lint before rendering
npm run render                         # render to MP4
```

## Post-production (ffmpeg, from project root)

```bash
# Crop black bars
ffmpeg -i out/film.mp4 -vf "crop=1920:816:0:132" out/film-cropped.mp4

# Add film grain
ffmpeg -i out/film.mp4 -vf "noise=alls=8:allf=t" out/film-grain.mp4

# Splice a fixed shot into the main video
ffmpeg -i out/film.mp4 -i out/shot-fix.mp4 -filter_complex "[0:v]trim=0:12,setpts=PTS-STARTPTS[a];[1:v]setpts=PTS-STARTPTS[b];[0:v]trim=14:end,setpts=PTS-STARTPTS[c];[a][b][c]concat=n=3:v=1[out]" -map "[out]" out/film-fixed.mp4
```
