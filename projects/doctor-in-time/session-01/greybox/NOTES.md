# Doctor in Time — Session 01 — Grey Box Notes

## Colour key
| Object | Colour |
|--------|--------|
| Doctor | Dark navy robe `#1a2d4a`, light blue accent `#4a7a9a` |
| Princess | Gold robe `#e8c84a`, glowing skin |
| Maids | Forest green `#3a7a3a` |
| Guards | Dark grey armour `#2a2a2a`, gold trim `#8b7232` |
| Room walls | Warm tan `#c8a96e` |
| Floor | Dark wood `#7a5a14` |
| Doors | Very dark brown `#4a2d0a` |
| Bed frame | Near-black wood `#3d1f00` |
| Bedding | Deep crimson `#8b1a1a` |
| Pillars | Red lacquer `#b8440a` |
| Corridor | Ochre `#9a7a40` |

## Camera choices per shot
| Shot | FOV | Notes |
|------|-----|-------|
| 01 | 54° (35mm) | Locked off at z=1.5, wide room interior |
| 02 | 24° (85mm) | Camera at z=-2.5→-2.8, doors swing into corridor so room is clear |
| 03 | 40° (50mm) | Doctor POV, pushes from z=-1.8 toward bed at z=2.8 |
| 04 | 40° (50mm) | Inside medium at x=0.85, z=0.4, side angle |
| 05 | 54° (35mm) | Tracks back z=0→2.0 as doctor walks from z=-3.35 to z=-1.4 |

## Key scene decisions
- **Doors swing outward (into corridor)** so they never enter the room interior and don't interfere with any camera angle
- **Princess glow** implemented with `emissive` on headMat + `PointLight` at bed position; builds from t=11→15s, holds residual after t=19
- **Doctor walk** starts at t=24.4s with a walking bob (deterministic sine on t)
- **Doctor hesitation** (shot 04): a subtle lean forward at t=20–23s via small z-offset
- Room is 8m W × 7m D × 4m H; all characters at true heights

## What the grey box cannot show (for Kling prompts)
- Flushed skin tone on princess face
- Real fabric/silk texture on robes
- Embroidered patterns on doctor's court robes and guard armour
- Wood grain on doors and bed frame
- Atmospheric candlelight / incense haze
- Soft golden glow emanating from princess's body (shown here as emissive material)

## Rebuild — session 2 (2026-12-16)
- Upgraded `buildHuman()` → `makeCharacter()` with full joint hierarchy (hips, spine1/2, shoulders, elbows, wrists, neck, head, jaw, brows, eyes, swappable mouth)
- Fixed duration 15 s → **30 s** to match shot list
- Added jaw animation on doctor: drops open during S02 shock
- Expression switching: neutral (S01, S05) / shocked-torus (S02–S04)
- Princess seated at y=0.46 (mattress surface), lower body hidden behind footboard
- Added side table + candle prop beside bed (left)
- Door handles added for readability
- S02 camera revised: inside room at z=-1.5 → -1.85, facing doctor's front face (FOV 28°)
- S03 two-phase push: 50mm→38mm (11–17s) then tightens to 24mm for princess face close (17–19s)
- Glow builds t=11→19s and holds at full through S04/S05

## Render commands (run from this folder)
```bash
npm run dev                                      # preview in browser
npx hyperframes snapshot --at 0,6,11,19,24,30   # check shot boundaries
npm run render                                   # 480p draft
npm run render -- --width 1920 --height 1080     # 1080p final
```
