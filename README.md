# Golden Pond Kart 喜坤记 · 黄油蟹塘口大奖赛

A polished, single-file, top-down kart racer set at golden hour on the earthen
dike circuit of a Zhuhai crab pond. Blue pond water inside and out, green crab
cages on the dike edge, white clams （白蚬） for boost, and mud puddles waiting
to ruin your racing line.

Entry for the make.fun free contest "Make the best kart racer game".

## How to play

Open `index.html` in any modern browser (double-click works — fully offline,
no external assets, no CDN). Pick a kart colour and difficulty, hit
**START RACE**, and beat 3 AI rival crab farmers over 3 laps.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Steer | `A`/`D` or `←`/`→` | ◀ ▶ buttons |
| Accelerate | `W` or `↑` | GAS button |
| Brake / reverse | `S` or `↓` | BRAKE button |
| Clam boost | `SPACE` (uses boost meter) | ⚡ button |
| Drift | `SHIFT` while steering | — |
| Pause | `P` or `Esc` | — |
| Mute | `M` or 🔊 button | 🔊 button |

## Features

- Closed Catmull-Rom spline circuit (not an oval) with checkpoints via
  continuous progress tracking, off-track slowdown on the grassy bank, and a
  soft dike-edge barrier that pushes you back without trapping you.
- 3 AI rivals (Ah Kun 阿坤， Jia Jia 嘉嘉， Xi Xi 熙熙） with waypoint/racing-line
  following, corner braking, lane wobble, unstick recovery, and mild
  rubber-banding so races stay close.
- Live position ranking (1st–4th), lap counter (3 laps), race timer, best lap,
  3-2-1-GO countdown, finish screen with full results and restart.
- Pickups & hazards: white clams 白蚬 fill the boost meter, blue boost pads
  give an instant surge, mud puddles bog you down, green crab cages on the
  dike edge are solid obstacles.
- Minimap with live kart dots, speedometer, boost meter, skid marks, dust and
  boost-flame particles, camera look-ahead and impact shake.
- Start screen with kart colour choice (6 colours) and 3 difficulties
  (Easy / Normal / Pond Legend), pause menu, scenic menu camera pan.
- WebAudio engine hum and bleeps (countdown, clam, boost, collisions, finish
  fanfare), created only after a user gesture so nothing is autoplay-blocked;
  mutable with `M`.
- Golden-hour palette: shimmering pond sparkles, sunset reflection, reeds and
  cattails, rocks, decorative crab cages floating in the ponds, checker
  start/finish line, warm vignette.
- Responsive canvas with devicePixelRatio scaling and resize handling;
  on-screen touch controls appear on touch devices.

## Notes

- Single self-contained `index.html`; English UI with Chinese subtitle/flavour.
- AI rivals that have not finished when you cross the line are shown as DNF
  in the results.

## Run the submission build

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Entry for https://make.fun/bounty/best-kart-racer-game-20261222-1600

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/Laowang-588/makefun-kart-racer/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/Laowang-588/makefun-kart-racer/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
