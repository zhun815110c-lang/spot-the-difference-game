# Twin Scenes — Spot the Difference

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/zhun815110c-lang/spot-the-difference-game/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/zhun815110c-lang/spot-the-difference-game/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)


**双生风景 · 找不同**

Two pictures that look alike. They are not.

Twin Scenes is a cozy spot-the-difference game: six hand-drawn scenes, each
shown as an Original and its Twin, with **40 differences** hiding between
them — a bird at a window, sunglasses on the sun, a traffic light that
changed its mind, an owl who cannot stay awake.

## How to play

1. Look at the **Original** and **The Twin**, side by side (stacked on
   narrow screens).
2. Click or tap **either** picture where they differ. A coral ring marks
   the spot on both, and the game names what you found.
3. Each find is worth **200 points**. Finishing a scene quickly earns a
   time bonus of up to 600.
4. A wrong tap costs **75 points and 5 seconds** — and five wrong taps in
   one scene restart that scene, score rolled back to where it began.
   Tapping an already-ringed difference is free.
5. Stuck? You carry **six hints** for the whole journey (one per scene,
   if you ration them). A hint rings a remaining difference in teal on
   both pictures and costs 100 points.

Finish all six scenes to earn your star rating — three stars takes a
sharp eye: few wrong taps, few hints.

Keyboard: `H` for a hint, `R` to restart the level.

## The scenes

| # | Scene | Differences |
|---|-------|-------------|
| 1 | The Cozy Room 温馨小屋 | 6 |
| 2 | By the Sea 海边午后 | 7 |
| 3 | The Garden 花园一角 | 7 |
| 4 | City Street 街角咖啡馆 | 6 |
| 5 | The Kitchen 厨房时光 | 7 |
| 6 | Under the Stars 星空露营 | 7 |

## Features

- **One self-contained `index.html`** — no build step, no dependencies,
  no external assets or fonts, no network. Open it in any browser, or
  host it anywhere static. Works fully offline.
- **Every scene is drawn in code** as inline SVG from a small set of
  shape helpers. Each difference is defined exactly once — centre, click
  radius, and the artwork for both sides — so the click target can never
  drift away from the thing you see.
- **Fair difficulty**: differences are real changes (colour, presence,
  expression, time on a clock), sized to be findable but not trivial,
  with a generous tap radius for touch screens.
- Timer with wrong-tap time penalties, score with level time bonuses,
  mistake allowance, limited hints, level select for scenes you have
  reached, restart, and a star-rated finish screen.
- Gentle WebAudio chimes generated in code (no audio files), with a
  sound toggle.
- Responsive layout: side-by-side panels on desktop, stacked on mobile;
  warm paper-and-coral palette, serif display type.

## Running it

Just open `index.html` in a browser. For local serving:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

Handy URL parameters (used for screenshots and testing):
`?autostart=1` skips the title card, `&level=N` (0–5) jumps to a scene,
`&found=1` pre-rings two differences.
