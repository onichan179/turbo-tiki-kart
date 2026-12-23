# Turbo Tiki Kart — Coconut Cove Grand Prix

[![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/onichan179/turbo-tiki-kart/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/onichan179/turbo-tiki-kart/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

An original top-down kart racer that plays offline in a desktop
browser from `game/index.html` — no network requests, no assets,
everything drawn and synthesized in code.

Race 5 AI rival karts (Mango, Pico, Zuri, Bibo, Kiki) over **3 laps**
of Coconut Cove, a closed spline circuit around a tropical cove with
palm trees, sand, sea and red-and-white kerbs.

- **Starting grid** of 6 karts with a 3-2-1-GO countdown
- **Lap counter** (LAP 1/3), live **race position** (1st–6th), speedometer and minimap
- **? item crates** on the racing line: 🚀 Rocket Boost, 🍌 Banana Peel, 🛡️ Coconut Shield
- Drifting (SHIFT), off-road slowdown on sand/grass, spin-outs, particles
- Chequered **finish line** and a podium result when the race ends
- Synthesized sound effects (WebAudio), keyboard + mouse

## Controls

| Key | Action |
|---|---|
| ↑ / W | Accelerate |
| ↓ / S | Brake / reverse |
| ← → / A D | Steer |
| SHIFT | Drift |
| SPACE | Use item |
| ENTER | Start / race again |

## Run it

Open `game/index.html` in a desktop browser, or hand it in with:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to the output directory and writes `dossier.json`
using the vendored `vendor/makefun-game.ts`.
