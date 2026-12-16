# AI Drama Generator — Workflow

Three.js grey box → Higgsfield references → Kling video generation.
All steps run through Claude chat. Browser opens only to review footage.

---

## Tools required

| Tool | Purpose | Status |
|------|---------|--------|
| Three.js | 3D scene rendering inside HyperFrames | ✓ installed |
| HyperFrames | Renders HTML compositions to MP4 | ✓ installed |
| FFmpeg | Post-production splicing and grading | ✓ installed |
| Higgsfield MCP | Image gen (references) only | ⚠ connect at higgsfield.ai |
| Kling MCP | Video generation (shot by shot) | ✓ connected (MCP v1.3.6) |

---

## Directory structure

```
projects/                              ← one folder per project
  _template/                          ← copy this when starting a new project
    session-01/                       ← one folder per video session
      greybox/                        ← HyperFrames + Three.js scene lives here
        index.html
        NOTES.md
        out/[session-name].mp4        ← rendered grey box
      refs/                           ← Higgsfield reference images + .txt prompts
        [character]-sheet.jpg
        [location]-[shot].jpg
      renders/                        ← Kling shot renders (draft + final per shot)
        shot-01-draft.mp4
        shot-01-final.mp4
      prompts/                        ← Kling generation prompts
        [session-name]-kling.txt
      shots/                          ← shot list JSON
        [session-name].json
      out/                            ← final spliced + post-processed video
        [session-name]-draft-480p.mp4
        [session-name]-final-1080p.mp4

films/
  greybox-template/                   ← HyperFrames base template (do not edit)

templates/                            ← prompt templates for each step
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
**Output:** `projects/[project-name]/[session-name]/shots/[session-name].json`
**Template:** `templates/step1-shot-list.md`

Rules: camera only where a real crew could stand. Show huge things in parts.
One person as the scale ruler. No storyboard needed — the grey box is the storyboard.

---

### Step 2 — Grey Box
**You say:** ready to build the grey box
**I do:**
1. `npx hyperframes init projects/[project-name]/[session-name]/greybox --example blank --non-interactive`
2. Write Three.js scene into `projects/[project-name]/[session-name]/greybox/index.html`
3. Run `npx hyperframes check` and fix all errors
4. Take snapshots at every shot boundary
5. Run `npm run render` to produce the MP4
6. Hand back frame sheet (one frame per shot) + NOTES.md

**You do:** review in browser (`npm run dev` inside the greybox folder), request changes
**Output:** `projects/[project-name]/[session-name]/greybox/out/[session-name].mp4`
**Template:** `templates/step2-greybox.md`

**Detail standard (required):** "Grey box" means recognisable 3D shapes, NOT literal boxes.
- Characters: use `makeCharacter(config)` with full joint hierarchy — hips→spine→shoulders→elbows→wrists + hips→knees→ankles. Sculpted skull (oval sphere + jaw group + brow boxes). Mouth expressions: neutral/smile/frown/shocked. Skin-tone head/hands, distinct top/bottom clothing colours, collar, sleeve ends. Set `head.rotation` deliberately for body language every shot.
- Creatures: multi-sphere organic body, cylinder limbs with claw spikes, glowing emissive eyes, surface bumps
- Buildings: window grids on facades (PlaneGeometry tiles, blue-grey glass colour)
- Vehicles: cabin + chassis + 4 cylinder wheels + windshield glass
- Street: sidewalks, road markings, street lights (pole + lamp with emissive), parked cars in varied colours
- Drama props: use helper functions — `makeCandle` (emissive flame), `makeTable` (top + 4 cylinder legs), `makeChair` (seat + back + 4 legs), `makeDoor` (panel + handle, `hingeSide` ±1), `makeBed` (mattress + pillow + headboard), `makeFloorLamp` (pole + open-cone shade), `makeStairs` (step boxes), `makeCup` (open cylinder). Every prop must read as its real object without explanation.
- Positioning: place characters in RESULT state (not mid-action), minimum 0.1 m clearance from all props calculated with named constants (never by eye), mandatory `npx hyperframes snapshot` check at every shot boundary before proceeding.
See `templates/step2-greybox.md` → "Detail standard", "Props & set dressing", and "Character & object positioning" sections for exact geometry patterns and formulas.

Do not move to Step 3 until every shot reads correctly.

---

### Step 3 — References
**You say:** ready for references
**I do:** via Higgsfield MCP —
- One character sheet per character (front / back / face close-up, grey background)
- One empty location photo per unique camera position (no characters)
- Quoted credit cost before each image, one at a time

**Output:** `projects/[project-name]/[session-name]/refs/` folder, each image with its prompt in a `.txt` beside it
**Template:** `templates/step3-references.md`

Rules: plain photo style (underexposed, low contrast, slightly soft). No "cinematic".
One light source only. Never paint over grey box frames.

---

### Step 4 — Kling Prompt
**You say:** ready to build the prompt
**I do:** write one Kling prompt per shot from the grey box + reference images:
- Positive prompt (what happens, concise)
- Negative prompt (what to avoid)
- Camera motion keyword (pan/zoom/tilt/static)
- Which reference image to use
- Duration (5s or 10s)

**Kling MCP tool:** `image_to_video` — default model `kling-video-v4_0`
- Use `omni_ref_video` (model `kling-video-v4_0`) for shots needing both a character sheet AND a location ref simultaneously

**Output:** `projects/[project-name]/[session-name]/prompts/[session-name]-kling.txt`
**Template:** `templates/step4-happywan-prompt.md`

Quote the draft cost (5s clips × number of shots). Wait for your OK.

---

### Step 5 — Render & Fix
**You say:** go on draft / go on final
**I do:**
- Draft: generate each shot via `image_to_video` (`kling-video-v4_0`), save to `renders/`, splice with ffmpeg
- Frame check: one frame per shot vs grey box, flag any broken shots
- Propose fix per broken shot (reprompt / new reference / grey box change)
- Final: upscale approved shots via `draft_to_final_video` (`kling-video-v4_5_preview`), splice and post-process
- Post-process: crop black bars, add film grain, colour grade via ffmpeg

**Output:** `projects/[project-name]/[session-name]/out/[session-name]-final.mp4`
**Template:** `templates/step5-render-fix.md`

Always run draft first. Each shot is generated independently and spliced — broken shots can be regenerated without redoing the whole film.

---

## Render commands (from inside the greybox folder)

```bash
# From projects/[project-name]/[session-name]/greybox/
npm run dev                            # live preview in browser
npx hyperframes snapshot --at 1,5,10  # check frames without full render
npx hyperframes check                  # lint before rendering
npm run render                         # render to MP4
```

## Post-production (ffmpeg, from session folder)

```bash
# From projects/[project-name]/[session-name]/

# Crop black bars
ffmpeg -i out/session.mp4 -vf "crop=1920:816:0:132" out/session-cropped.mp4

# Add film grain
ffmpeg -i out/session.mp4 -vf "noise=alls=8:allf=t" out/session-grain.mp4

# Splice a fixed shot into the main video
ffmpeg -i out/session.mp4 -i renders/shot-fix.mp4 -filter_complex "[0:v]trim=0:12,setpts=PTS-STARTPTS[a];[1:v]setpts=PTS-STARTPTS[b];[0:v]trim=14:end,setpts=PTS-STARTPTS[c];[a][b][c]concat=n=3:v=1[out]" -map "[out]" out/session-fixed.mp4
```
