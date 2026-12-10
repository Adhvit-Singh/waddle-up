# Waddle Up

[![CI](https://github.com/Adhvit-Singh/waddle-up/actions/workflows/ci.yml/badge.svg)](https://github.com/Adhvit-Singh/waddle-up/actions/workflows/ci.yml)

*a penguin's worst day*, a game by **Adhvit**.

**▶ Play it in your browser: https://waddleup.netlify.app** (PC, keyboard + mouse)

A rage-bait 3D climbing game: a clumsy penguin, a craggy spiral mountain, 20 kinds of troll traps,
two fake endings and an asteroid. Built with **Three.js + Rapier physics + TypeScript + Vite**.
It started as a remake of my Unity version; [`CHANGELOG.md`](CHANGELOG.md) lists every update since.

| | |
|---|---|
| ![Main menu](docs/images/menu.jpg) | ![Climbing the first stage](docs/images/gameplay.jpg) |
| ![Choosing a penguin role](docs/images/roles.jpg) | ![Wardrobe](docs/images/wardrobe.jpg) |

## What's inside

- **Physics-based movement** with Rapier: waddling, jumping, ledge grabs, knock-backs and wind gusts.
- **A 20-stage mountain** with traps that fire at random, and checks that every jump is makeable for every role.
- **8 penguin roles** with different trade-offs, and a cosmetic **wardrobe** saved in the browser.
- **Save and continue** mid-climb, with rules that stop pause-and-quit cheating.
- **Tests:** 91 unit tests (`node --test`) plus browser checks driven over the Chrome DevTools Protocol.

## Run it locally

Needs Node.js 26 (the same version Netlify builds with).

```bash
npm install
npm run dev      # http://localhost:5173
```

## Playing

- **WASD / arrows** waddle · **Space** jump (jump at a ledge edge to grab it) · **Mouse** look · **Scroll** zoom
- **Esc** pauses. Only the (very shy) **RESUME** button unpauses.
- Your climb is saved automatically. **CONTINUE** picks up exactly where you were (even mid-fall).

### Roles
**NEW GAME** asks you to pick a penguin role. It's locked for the whole climb; to switch, start a new game.
Normal is the easiest; the others each have one advantage and a bigger disadvantage. Traps are the same for everyone.

| Role | Advantage | Disadvantage |
|---|---|---|
| Normal Penguin | — | — |
| Scaredy Penguin | grip lasts 50% longer | controls tremble the higher you are, tunnel vision near the top |
| Squirrel Mode | 15% faster | wanders off if you stand still for 2 s, camera glances away |
| Bird Brain | never stunned by falls | 1 in 4 jumps happen late, direction drifts |
| Old Penguin | never stunned, traps and wind push it 40% less | 20% slower, jumps a bit lower |
| Show-off | jumps 15% higher | every jump flips and nudges the landing, dramatic zoom |
| Ice Skater | 20% faster on the ground | everything is slippery, ice is nearly impossible |
| Ghost Penguin | 1 in 3 trap knock-backs and gusts pass through | floaty low gravity, see-through |

Each role keeps its own best time.

### Wardrobe
Main menu or pause menu → **WARDROBE**: colours (14), eyes (12), hats (15 + none), outfits (12), extras (30) and
feet (10). All free, purely cosmetic, saved in the browser. RANDOMISE / RESET included.

### Developer menu (only on your PC)
While running `npm run dev`, press **F10** in a game to open the **DEV MENU**:
- **Go to stage 1–20**: teleports to that stage's start and raises the tiers it needs.
- **Fire trap**: triggers any of the 20 traps on the ledge you're standing on.
- A run where you used the menu never records a best time.

**F8** (next stage) and **F9** (just below the current summit) also work.
None of this exists in `npm run build` / the deployed game. `npm test` checks the built files to make sure.

## Check the real (deployable) version

```bash
npm run build    # type-checks, then writes the finished game to dist/
npm run preview  # serves dist/ at http://localhost:4173 (what friends will get)
```

## Tests

```bash
npm test                          # unit tests (91): every jump makeable for every role, no skip routes, mountain
                                  # safety rules, trap rules, saving, wardrobe catalog, pause rules, audio, build scan
node e2e/cdp.mjs e2e/summits.mjs  # browser checks (need `npm run dev` running and Microsoft Edge)
```

Browser checks in `e2e/`: `summits` (full game flow), `traps` (all 20 traps), `roles`, `wardrobe`, `savescum`
(no pause-and-quit cheating), `pause`, `grab` (no skipping loops), `camera`, `bounce`, `devmenu`, `devmenu-esc`,
`air-speed`, `look` / `perf` (screenshots, frame time).

## Deploying

`dist/` is a plain static site. It is deployed on Netlify (`netlify.toml`): every push to `master` rebuilds the live game.

## License

© Adhvit Singh. All rights reserved. The code is public so you can read it and play the game,
but please don't copy or republish it without asking.
