# Chimney Dash

A Christmas game for 8–12 year olds. Santa's sleigh flies down a snowy street at night, and you drop presents down the chimneys of the houses with a star over them. It's built for phones but works on desktop too.

## Play

Open `index.html` in a browser. There's nothing to build or install. The page loads [three.js](https://threejs.org/) from a CDN, so it needs an internet connection.

| Action | Touch | Keyboard |
|---|---|---|
| Move between left rooftops, street and right rooftops | Swipe left or right | ← → (or A / D) |
| Drop a present | Tap | Space (or ↑ / ↓) |
| Pick a speed on the start screen | Tap Easy, Medium or Fast | 1, 2, 3 |
| Start a night | Tap its card | Enter (replays the last night) |
| **Testing:** play any night, even a locked one | Add `?test` to the address, e.g. `…/chimney-dash/?test`, to unlock every night for that visit | Shift + 1–6 (works on any screen, even mid-game) |

When you're over a rooftop, a ring shows where a present would land. It turns **green** over a chimney that wants a present and **gold** for a perfect drop.

## Scoring

- Chimney delivery: 100 points; perfect (dead centre): 150
- Deliveries in a row raise a multiplier, up to ×4
- Landing on the roof instead: 25 ("Close!")
- Candy canes over the street: 10 each
- Hitting a bird, drone or TV aerial knocks a present out of your sack and resets the multiplier
- At the end of the street you get 0–3 stars, based on how many starred houses got a present

There's no game over partway through: every street can be finished.

## Nights

Each night adds one new idea. You unlock the next night by getting at least 1 star on the one before, at any speed.

| Night | New idea |
|---|---|
| 1. Snowy Village | Cottages with gardens, snowmen and a church. Learning to aim. No birds. |
| 2. Town Rooftops | Rows of joined-up terraced houses with little shops, more terraces behind and a clock tower. TV aerials with blinking red lights stick up from some roofs: fly round them. Birds appear too. |
| 3. Windy Hills | Farmland: stone farmhouses, red barns, sheep and hay bales, with windmills on the hills. Gusts push presents along the street, so the landing ring slides forwards or back. The windmills spin faster and the windsocks by each farmhouse stream out the way the wind is pushing, and a 💨 badge shows when it's gusty. |
| 4. City Lights | You fly over the rooftops of tall city buildings, with the street lit up far below and tower blocks all around. Delivery drones sweep from side to side between the street and one row of roofs, so you have to time your move. The sleigh is 12% faster. |
| 5. Blizzard Mountains | An alpine village of wooden chalets with balconies, deep snow and thick pine forest. Fog and blowing snow hide the houses, but the stars over the chimneys glow through. Birds and a few aerials. |
| 6. Christmas Eve | The finale is a tour: one long, fast flight through a village, a town, farmland and finally down into the city, with birds, aerials, drones and gusts along the way. |

The speed you pick applies to every night, so a younger player can play them all on Easy. The nights live in the `LEVELS` table in `index.html`. Each one sets a `theme` (`village`, `town`, `farm`, `alpine` or `city`), or a `tour` of several themes in order. Anything a night doesn't set comes from `BASE_LEVEL`.

## Speeds

| | Easy | Medium | Fast |
|---|---|---|---|
| Sleigh speed | 8.5 | 13 | 17 |
| Houses per side | 13 | 18 | 22 |
| Birds (most a night can have) | 3 | 6 | 9 |
| Chimney hit radius | 1.3 | 1.0 | 0.9 |

These live in the `SPEEDS` table near the top of the script in `index.html`. House spacing and the share of houses wanting presents are in `BASE_LEVEL`.

## How it's built

Everything is in `index.html`: plain HTML, CSS and JavaScript, using three.js for the 3D.

- **Models** are built in code from simple shapes, so there are no image or model files. Each house is merged into two meshes, and trees, fences, lamps and fairy lights are instanced, which keeps draw calls low on phones.
- **Effects** come from small shaders: the sky with its northern lights, snow glints and chimney smoke. Soft ground shadows and pools of window light are cheap textured decals.
- **Sound effects** are synthesised with the Web Audio API.
- **Stars, best scores, and the last speed and night you picked** are saved in the browser's `localStorage`.

## Analytics

Plays are counted with [GoatCounter](https://www.goatcounter.com), which uses no cookies and collects no personal data, so no consent banner is needed.

- It's off until `GOATCOUNTER_CODE` near the top of the script is set to your GoatCounter code.
- It only runs on `richclark.github.io` (`ANALYTICS_HOST`), so local testing isn't counted.
- Besides page views, it records an event when a night starts (`night-2/medium/start`) and when it ends, with the stars earned (`night-2/medium/stars-3`). Test plays (Shift+number or `?test`) aren't counted.
