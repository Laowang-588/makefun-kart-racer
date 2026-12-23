# Golden Pond Kart 喜坤记 · 黄油蟹塘口大奖赛

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/Laowang-588/makefun-kart-racer/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/Laowang-588/makefun-kart-racer/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

Golden hour on a Zhuhai crab-pond dike circuit. Race 3 laps around the
blue ponds of 喜坤记黄油蟹 (Xikunji butter crab farm), past bobbing green
crab cages and glowing dike lanterns. Grab white clams (白蚬) to charge
your boost, drift the hairpins to charge it faster, tuck into a rival's
slipstream, and stay out of the mud puddles — and out of the pond.

You race three AI rivals — 坤哥， 嘉嘉 and 熙熙 — across three difficulty
levels, from a lazy evening cruise to 坤哥亲征 (the boss himself, flat out).

Contest entry for make.fun:
https://make.fun/bounty/best-kart-racer-game-20261222-1600

## How to play

Open `game/index.html` in any modern browser — it is a single offline
file with no external assets, fonts or CDN calls. Pick a difficulty,
hit 开始比赛， and go on the green light.

- **3 laps**, 4 checkpoints per lap, live position ranking and gaps.
- **白蚬 (white clams)** refill your boost meter; they respawn.
- **Drifting** through corners also charges boost.
- **Slipstreaming** a rival charges boost too — slingshot past them.
- **Mud puddles** make the kart slide; **pond water** off the dike is slow.
- Finish screen shows full results, total time and best lap.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Drive / brake-reverse | `W`/`S` or `↑`/`↓` | 油门 / 刹车 buttons |
| Steer | `A`/`D` or `←`/`→` | ◀ ▶ buttons |
| Boost | `Space` | ⚡ button |
| Drift | `Shift` (while steering) | 漂移 button |
| Pause | `P` or `Esc` | ⏸ button |
| Mute | `M` | 🔊 button |
| Back on track | `R` | — |

## Features

- Top-down kart physics: velocity-based grip, drift slides, kart-to-kart
  bumps, off-road pond drag, mud slipperiness.
- Three AI rivals with personal racing lines, corner braking, boost use
  and gentle rubber-banding; three difficulty levels.
- Full race flow: menu with difficulty choice, 3-2-1 countdown, lap and
  checkpoint tracking, live ranking, race timer, best lap, finish results
  and one-click restart.
- HUD: position, lap, timer, live standings with gaps, minimap with all
  karts, speedometer, boost meter, wrong-way warning.
- Hand-drawn Canvas scenery: golden-hour pond water with sun glitter,
  green cylindrical crab cages, reeds, lanterns, tin-roof sheds, blue
  work boats, checkered start line, checkpoint gates.
- WebAudio sound (starts after your first tap/click): engine note that
  follows speed, countdown beeps, clam pickup chime, boost whoosh,
  splashes, lap jingle and a finish fanfare. `M` mutes.
- Responsive canvas with speed-sensitive camera zoom; touch controls on
  phones and tablets.

## Build the make.fun entry

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` into `out/` and writes
`out/dossier.json` using the make.fun game kit in
`vendor/makefun-game.ts`. Node standard library only; needs a Node
version that runs TypeScript directly (23+, or 22.6+ with type stripping).

## Layout

- `game/index.html` — the whole game (HTML/CSS/JS, no dependencies)
- `screenshots/` — cover and race screenshots
- `main.ts` — entry builder (see above)
- `vendor/makefun-game.ts` — make.fun game kit
- `.makefun/owner.json` — entry owner wallet

## License

MIT — see `LICENSE`.
