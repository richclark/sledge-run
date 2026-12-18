# Sledge Run

A snowy sledging game for 8–12 year olds. You whizz down a hill on a wooden sledge at night, steering between three lanes to grab snowflakes and dodge rocks and logs. It's built for phones but works on desktop too.

This is an early base: one short practice run and one harder run, with placeholder models, ready for proper sledging features to be built on top.

## Play

Open `index.html` in a browser. There's nothing to build or install. The page loads [three.js](https://threejs.org/) from a CDN, so it needs an internet connection.

| Action | Touch | Keyboard |
|---|---|---|
| Steer between the left, middle and right lanes | Swipe left or right | ← → (or A / D) |
| Pick a speed on the start screen | Tap Easy, Medium or Fast | 1, 2, 3 |
| Start a run | Tap its card | Enter or Space (replays the last run) |
| **Testing:** play any run, even a locked one | Add `?test` to the address, e.g. `…/sledge-run/?test`, to unlock every run for that visit | Shift + the run's number (works on any screen, even mid-run) |

## Scoring

- Snowflake: 10 points
- Snowflakes in a row raise a multiplier, up to ×4. Missing one, or bumping into something, resets it
- Bumping into a rock or log slows you right down for a second
- At the bottom of the hill you get 0–3 stars, based on how many snowflakes you caught (40%, 70% and 90%)

There's no game over partway through: every run can be finished.

## Runs

You unlock the next run by getting at least 1 star on the one before, at any speed.

| Run | Idea |
|---|---|
| 1. Practice Hill | One rock or log in each row, plenty of room between rows. |
| 2. Rocky Run | Rows come closer together, some block two lanes, and you go 10% faster. |

The runs live in the `LEVELS` table in `index.html`. Anything a run doesn't set comes from `BASE_LEVEL`: the gap between obstacle rows, the chance a row blocks two lanes, the share of logs, the number of snowflake groups, lamp spacing, the sky colours, fog and snowfall.

## Speeds

| | Easy | Medium | Fast |
|---|---|---|---|
| Sledge speed | 8.5 | 13 | 17 |
| Run length | 380 | 520 | 650 |
| Obstacle hit width | 1.0 | 1.15 | 1.25 |

These live in the `SPEEDS` table near the top of the script. The hill's average steepness is `SLOPE`. The sledge goes about 12% faster on the steep stretches and 12% slower on the gentle ones.

## How it's built

Everything is in `index.html`: plain HTML, CSS and JavaScript, using three.js for the 3D.

- **The hill** is a long ground mesh that drops as you go (`heightAt(z)`), with a groomed run down the middle and snowy banks rising either side. Long waves make steeper and gentler stretches and short ones add little bumps, but it never goes uphill. The sledge tilts to match the slope under it.
- **The camera** follows behind and above the sledge but keeps a nearly level gaze, so the run ahead visibly drops away below the horizon. It widens its view a little on the fast stretches.
- **The backdrop** (`backdrop`) is a ring of mountains and a lit village in the valley far below. Like the sky, it travels with the camera so it reads as very far away, and the valley creeps up as you near the bottom. Red and blue posts along the edges of the run and closely spaced lamps show your speed.
- **Models** are built in code from simple shapes, so there are no image or model files. The sledge and rider are a placeholder. Trees, lamps, snowmen and drifts are merged into single meshes and instanced, which keeps draw calls low on phones.
- **Obstacles** (rocks and logs) are laid out in rows that never block all three lanes. Groups of three snowflakes sit between rows, in a lane that's clear at the next row.
- **Effects** come from small shaders: the sky with its northern lights and snow glints. Soft shadows under things and pools of lamplight are cheap textured decals.
- **Sound effects** are synthesised with the Web Audio API.
- **Stars, best scores, and the last speed and run you picked** are saved in the browser's `localStorage` (keys start with `sledgerun.`).
- `window.__game` exposes the game state and a few functions for debugging in the console.

## Analytics

Plays are counted with [GoatCounter](https://www.goatcounter.com), which uses no cookies and collects no personal data, so no consent banner is needed.

- `GOATCOUNTER_CODE` near the top of the script is a placeholder (`sledge-run`). Set it to your real GoatCounter code, or to `''` to turn it off.
- It only runs on `richclark.github.io/sledge-run` (`ANALYTICS_HOST` and `ANALYTICS_PATH`), so local testing isn't counted.
- Besides page views, it records an event when a run starts (`run-2/medium/start`) and when it ends, with the stars earned (`run-2/medium/stars-3`). Test plays (Shift+number or `?test`) aren't counted.

## Where it came from

Sledge Run began as a copy of Chimney Dash, a Christmas game where Santa drops presents down chimneys. It keeps that game's lanes and controls, HUD, start screen, speeds, run unlocking, stars, streak multiplier, snowfall, particles, sounds and scenery, and swaps the houses, presents, sleigh and flying hazards for a downhill run with obstacles and snowflakes.
