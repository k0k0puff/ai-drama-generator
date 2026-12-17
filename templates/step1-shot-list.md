# Step 1: Shot List Template

Use this prompt to turn your film idea into a structured shot list.

---

## Prompt

```
I want to make a [LENGTH]-second film for an AI video model. The idea: [ONE OR TWO SENTENCES]. The place: [WHERE, TIME OF DAY, WEATHER]. Who and what is in it, with real sizes: [E.G. A WOMAN, 1.7 M. A CREATURE, 300 M TALL].

Write me a shot list as a table: shot number, start and end time in seconds, camera position and lens in mm, and what happens.

Rules:
- [NUMBER] shots, hard cuts. The times add up to exactly [LENGTH] seconds. No shot under 1 second.
- The camera only goes where a real camera crew could stand.
- Say how the camera moves in each shot, or that it is locked off.
- Show anything huge in parts, and next to something whose size we know.

After the table, list anything a grey 3D blockout can't show (fire, water, smoke, faces), so we can describe those in words later.

If something important is missing, ask me up to three questions first.
```

---

## Rules for a good shot list

1. **The camera only goes where a real crew could stand** — on the bridge, on a deck, on the mud, in a plane.
2. **Show anything huge in parts**, next to something whose size you know. Never show it whole more than twice.
3. **Use one person as the scale ruler** — give them a real height (e.g. 1.7 m) and keep them in key shots.
4. **Show, don't tell.** After every major emotional beat, plan a reaction shot instead of more dialogue. The AI performs better when it doesn't have to sync to speech — a held breath reads clearer than a line.

There's no storyboard step. The grey box is cheap enough to be the storyboard.

---

## Micro-expression shot types

Add these to your shot list anywhere you need emotion without words:

| Type | Description | When to use |
|------|-------------|-------------|
| `MCU-REACT` | Medium close-up reaction — face only, no dialogue | After every major emotional beat |
| `CU-EYE` | Extreme close-up on eyes — look away, blink, tear forming | Longing, fear, realisation |
| `CU-MOUTH` | Close-up on mouth — lip bite, swallow, breath held | Restraint, tension, grief |

**Rule:** Plan at least one `MCU-REACT` after every scene turn. These are cheap to generate and carry most of the emotional weight.
