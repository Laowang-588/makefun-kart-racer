# Golden Pond Kart 喜坤记 · 黄油蟹塘口大奖赛

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/Laowang-588/makefun-kart-racer/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/Laowang-588/makefun-kart-racer/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

Golden hour on a Zhuhai crab-pond dike circuit — and the race runs
straight into pond night. **Eight karts** race 3 laps around the blue
ponds of 喜坤记黄油蟹 (Xikunji butter crab farm), past bobbing green
crab cages, spinning paddle-wheel aerators, festival pennants and a
crowd of cheering butter crabs. Grab white clams (白蚬) to charge your
boost, hold a drift until the sparks turn orange and release for a
mini-turbo, tuck into a rival's slipstream, smash golden-crab item
crates, and stay out of the mud puddles — and out of the pond.

You start 7th against seven AI rivals — 坤哥， 嘉嘉， 熙熙， 阿强， 小敏，
老陈 and 阿海 — each with a driving personality (aggressive, smooth,
drifter, steady), across three difficulty levels, from a lazy evening
cruise to 坤哥亲征 (the boss himself, flat out). As laps pass the sun
sets: lanterns take over, stars and a moon come out for the final lap,
and fireworks greet the finish.

Contest entry for make.fun:
https://make.fun/bounty/best-kart-racer-game-20261222-1600

## How to play

Open `game/index.html` in any modern browser — it is a single offline
file with no external assets, fonts or CDN calls. Pick a difficulty,
hit 开始比赛， and go on the green light.

- **3 laps, 8 karts**, 4 checkpoints per lap, live standings for the
  whole field with gaps, overtake alerts and a minimap.
- **白蚬 (white clams)** refill your boost meter; they respawn.
- **Drift sparks**: hold a drift for blue sparks, longer for orange —
  release to fire a mini-turbo (orange = longer). Drifting also
  charges boost.
- **Golden-crab item crates** (trailing racers draw stronger items):
  🦀 金蟹冲刺 instant full boost, 🌊 塘浪冲击 soaks everyone ahead,
  🐚 贝壳护盾 ignores mud and pond drag, 🧲 白蚬磁铁 vacuums clams.
  Press `E` to use. AI rivals grab and use items too.
- **Slipstreaming** a rival charges boost — slingshot past them.
- **Mud puddles** make the kart slide; **pond water** off the dike is slow.
- Finish screen: full 8-kart results, race stats (clams, mini-turbos,
  items, overtakes, top speed), a driver title and fireworks.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Drive / brake-reverse | `W`/`S` or `↑`/`↓` | 油门 / 刹车 buttons |
| Steer | `A`/`D` or `←`/`→` | ◀ ▶ buttons |
| Boost | `Space` | ⚡ button |
| Drift | `Shift` (while steering) | 漂移 button |
| Use item | `E` / `F` | 🎁 button |
| Pause | `P` or `Esc` | ⏸ button |
| Mute | `M` | 🔊 button |
| Back on track | `R` | — |

## Features

- Top-down kart physics: velocity-based grip, drift slides with
  two-tier sparks and mini-turbos, kart-to-kart bumps, off-road pond
  drag, mud slipperiness, shield/magnet/slow item states.
- Seven AI rivals with personalities, personal racing lines, corner
  braking, overtaking, item hunting and use, boost use and gentle
  rubber-banding; three difficulty levels.
- Full race flow: menu with difficulty choice, 3-2-1 countdown, lap and
  checkpoint tracking, live 8-kart standings, race timer, best lap,
  finish results with stats and one-click restart.
- HUD: position with overtake flash, lap, timer, live standings with
  gaps and item/shield markers, minimap with all karts, speedometer,
  boost meter, item slot, drift-spark charge bar, wrong-way warning.
- Hand-drawn Canvas scenery: golden-hour pond water with sun glitter
  that darkens into a starry pond night, green cylindrical crab cages,
  spinning aerators with foam rings, reeds, glowing lanterns, festival
  pennants, tire stacks, cheering butter-crab crowd, tin-roof sheds,
  blue work boats, checkered start line, checkpoint gates.
- WebAudio sound (starts after your first tap/click): engine note that
  follows speed, a pentatonic pond-side groove that speeds up on the
  final lap, countdown beeps, clam and item chimes, drift sparks,
  mini-turbo whoosh, pond-wave splash, overtake sting, lap jingle and
  a finish fanfare. `M` mutes.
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
