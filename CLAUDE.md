# AI Drama Generator

This project builds AI films using a 5-step workflow:
**Three.js grey box → Higgsfield reference images → HappyWan video generation**

Read `WORKFLOW.md` before doing anything. It is the authoritative guide.

---

## Quick orientation

| File/Folder | Purpose |
|-------------|---------|
| `WORKFLOW.md` | Full 5-step workflow with commands and rules |
| `templates/step1-shot-list.md` | Shot list prompt template |
| `templates/step2-greybox.md` | HyperFrames + Three.js grey box template |
| `templates/step3-references.md` | Higgsfield reference image template |
| `templates/step4-happywan-prompt.md` | HappyWan prompt builder template |
| `templates/step5-render-fix.md` | Render, check, and fix template |
| `films/` | One HyperFrames project per film |
| `shots/` | Shot list JSON files |
| `refs/` | Higgsfield reference images |
| `prompts/` | HappyWan generation prompts |
| `out/` | Final rendered videos |

---

## Key rules

- **No browser UI** — all 5 steps run through Claude chat. Browser opens only to review footage.
- **Each grey box = its own HyperFrames project** in `films/[film-name]/`
- **Never use MediaRecorder** — rendering is always `npm run render` via HyperFrames
- **Three.js animation must be driven by GSAP timeline seek position**, not `requestAnimationFrame` time — HyperFrames seeks the timeline
- **Always run `npx hyperframes check`** after any composition change and fix all errors before rendering
- **Always take snapshots** (`npx hyperframes snapshot --at [times]`) before the full render
- **480p draft before 1080p final** — always

---

## Tools installed

- `three` v0.187.0 — Three.js (use via CDN inside HyperFrames HTML)
- `hyperframes` v0.10.41 — renders HTML compositions to MP4 (FFmpeg required)
- `ffmpeg` — post-production (crop black bars, film grain, splice shots)
- Higgsfield MCP — connects to Higgsfield for image gen + HappyWan video gen

## Tools needed

- **Higgsfield MCP** — connect at higgsfield.ai → MCP → Claude Code

---

## Starting a new film

1. User describes the idea
2. Read `templates/step1-shot-list.md` and write the shot list
3. When approved: `npx hyperframes init films/[film-name] --example blank --non-interactive`
4. Follow `templates/step2-greybox.md` to build the Three.js scene
5. Continue through steps 3–5 per `WORKFLOW.md`
