# Aurelia Vale — A Living Open World

[![make.fun bounty](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/luoyu101/aurelia-vale-game/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/luoyu101/aurelia-vale-game/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

An entry for make.fun's [Make the best open world game](https://make.fun/bounty/best-open-world-game-20261224-0000)
bounty. A complete 2D top-down open-world game in a **single `game/index.html` file**
(~227 KB, including the post-launch *Vale Almanac* expansion): no build step, no
dependencies, no assets, no network requests. Open it in
any modern desktop browser (or serve `game/` from any static host) and play.
Keyboard and mouse, touch works too.

This is not a generic farm-and-fight loop. **The world changes because you are in it.**

## The Big Ideas

### 🌱 The world remembers you
- **Plant forests.** Chop trees for seeds, plant saplings with **T**, and watch them
  grow into real, harvestable trees (faster in spring rain, slower in winter).
  Trees planted near the village raise its prosperity.
- **Build a bridge** (30 wood + 10 stone) across the lake to a **Secret Island**
  with a Golden Tree whose fruit fully heals — or wins huge friendship as a gift.
- **Grow the village.** Questing and donating (wood / stone / coins / gems at the
  plaza board) raise prosperity through 4 stages:
  *Sleepy Hamlet → Growing Village* (lamps, flower beds, market stall) →
  *Bustling Town* (fountain, bakery, **Baker Rosa moves in**) → *Thriving Vale
  Capital* (grand hall, banners, a golden cat statue, **Bard Milo arrives**,
  better shop prices).

### 🍂 Enchanted seasons
The vale's seasons turn with each dawn: **Spring** (flowers, fast growth),
**Summer** (berries give double), **Autumn** (mushrooms plump up, leaves fall),
**Winter** (the lake freezes solid — walk across it, ice-fish; berry bushes are
bare). Terrain, trees, roofs and NPC dialogue all change with the season.

### 🤖 Pixel, your mechanical AI cat
A glowing cyber-cat companion (metal plates, light whiskers, forehead chip,
pulsing core) who **fetches treasure** (digs up coins/berries/seeds, retrieves
drops), **glows and beeps near hidden secrets**, and **scratches monsters** in
combat. Feed her with **G** (fish is her favourite) to raise affinity through
4 levels: faster fetching → harder scratches + chests marked on the minimap →
golden form that sometimes brings you gems.

### 🌙 The night spirit world
After dark, **ghost spirits** and fireflies drift out. Catch spirits with your
sword for rare **spirit essence** (elixirs, top-tier gear). But monsters move
and hit 30% harder at night — and drop better loot. Light the **lighthouse**
at night and every unopened chest glows on your minimap, its beam sweeping
the shore.

### ☄ Living events
- **Meteor showers** on some nights: 3 meteor rocks crash into the vale
  (marked on the minimap) — mine them for **Star Shards**.
- **The Caravan** visits every other day (9:00–17:00) with rare goods.
- **Monster raids**: at dusk, raiders converge on the village plaza from all
  four roads. Defend the village HP bar; victory pays coins and prosperity.

### 👑 Gloomhorn, Guardian of the Ruins
A boss with a health bar, **telegraphed charge attack**, **ground-slam AoE
ring**, and **slime summons** at half health, guarding the Grand Ruin Treasure.
He respawns every 3 days.

## The World

160 × 120 procedurally generated tiles (seeded — the same vale every visit):
meadows, pine forest, a lake with a secret island, eastern desert with an
oasis, snowy north, rocky highlands, and the village. Eight landmarks to
discover — 🗼 Lighthouse, 🌊 Whisper Falls, ⛏ Crystal Mine, 🏛 Ancient Ruins,
🌴 Desert Oasis, ⛩ Snow Shrine, 🏝 Secret Island, 🌳 Elder Tree — each with
lore, treasure chests (7 total), and fast-travel waypoints you unlock by
visiting. Roads connect the village to the landmarks; walk the whole vale on
foot, or fast-travel between unlocked waypoints (**V**).

## Systems

- **Quests**: 8-quest main chain + 3 side quests (fishing, planting, spirits),
  quest tracker with giver markers, full quest log.
- **NPCs with lives**: 8 villagers (2 move in as the town grows) who work by
  day, walk home at night and sleep (Z z over the roof). **Gift** them food
  with **G** to build friendship — unlocks special dialogue, lore hints and
  shop discounts.
- **Fishing**: cast at any shore (**E**), wait for the ❗, reel in minnows,
  trout, or a 1-in-50 Golden Koi. Faster at Whisper Falls; ice fishing in winter.
- **Cooking**: campfire recipes — berry jam, grilled fish, mushroom stew,
  spirit elixir (full HP + speed).
- **Gear**: Smith Odo forges Sword / Armor / Boots through 3 tiers each
  (coins, stone, gems, essence, star shards).
- **Shops**: merchant (sell anything, loyalty pricing), baker, caravan rares.
- **Codex & achievements**: 22 discoverable entries (creatures, plants,
  treasures, places) and 18 achievements paying coin rewards. Press **C**.
- **Building**: your own 4-stage cabin (rest inside to heal).
- **Audio**: fully synthesized WebAudio SFX (swing, hits, coins, quest
  jingles, cat meows, birdsong by day, crickets by night) with a mute toggle.
  No audio files.
- **Minimap**: terrain (season-tinted), landmarks, waypoints, chests (when
  revealed), meteors, caravan, boss, enemies, villagers, Pixel, and your
  viewport.
- **Saving**: progress auto-saves to `localStorage`.

## The Vale Almanac (expansion)

A second layer of living systems, hooked defensively into the original game
(expansion state saves under its own key, so old saves load unchanged):

- **🌦 Weather, wind & forecast (N)**: pressure fronts drive wind direction,
  gusts and storms with lightning. Wind pushes you, bitter cold/heat drains
  stamina, rain makes fish bite faster, saplings grow faster and berries
  regrow sooner. The almanac shows a 4-day forecast with fishing/growing
  advice, and fronts usually agree with it.
- **🍳 Cookbook & pantry (B, F, 1–5)**: forage glowing spots — herbs in the
  meadows, eggs near houses, spice in the desert, honey by the Elder Tree —
  then cook **12 buff recipes** (Swift, Hearty, Keen Fisher, Gatherer,
  Warded, Lantern Glow, Pixel Bond, Focused) with a timing minigame: stop
  the needle in the green for a good dish, in the gold for a perfect double
  batch. Campfire cooking makes buffs last 50% longer.
- **📔 Travel journal (R)**: lifetime stats, **16 journal achievements**,
  equippable **titles with real perks** (chef, angler, merchant, rider,
  photographer) and a **6-step almanac quest chain** that walks you through
  every new system for coin + prosperity rewards.
- **🎪 Dynamic market & fishing contest (Y)**: 12 goods with daily prices,
  trend arrows and price-history sparklines — buy low, sell high, track your
  profit. Daily 09:00–17:00, enter the **100-second fishing contest** (🪙15)
  against Wren, Bram, Lina, Finn and Pixel; every catch is weighed, weather
  and buff food add weight, top three win prizes.
- **🐴 Comet & the rowboat (K)**: summon and ride a horse (stamina, feed her
  berries with **F**, she follows when dismounted), or row a boat from any
  shore — the Secret Island is reachable by water, wind helps or hinders.
- **📸 Photo mode (L)**: HUD hides, letterbox + rule-of-thirds grid, five
  filters (**[ ]**), **Enter** downloads a PNG. Photograph all 8 landmarks
  for rewards.
- **💾 Save slots & daily settlement (U)**: three named slots, a copy-paste
  export/import code, and a dawn ledger — yesterday's coins, fish, dishes
  and distance, plus today's forecast and a market tip.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move / Sprint | WASD / arrows · Shift | Joystick (push far to sprint) |
| Talk / Gather / Fish / Open | E | ACT |
| Attack | Space / J | ATK |
| Plant tree | T | PLANT |
| Gift villager / Feed Pixel | G | — |
| Eat / heal | H | EAT |
| Bag · Quests · Codex · Travel | I · Q · C · V | top buttons |
| Forage / feed Comet / context | F | — |
| Cookbook · eat buff dish | B · 1–5 | 🍳 top button |
| Forecast · Journal | N · R | 🌦 / 📔 top buttons |
| Market & fishing contest | Y | 🎪 top button |
| Horse / rowboat | K | — |
| Photo mode (Enter captures, [ ] filter) | L | — |
| Save slots & settlement | U | — |
| Pause | Esc / P | ⏸ |

## Repository layout

- `game/index.html` — the whole game, one self-contained file.
- `screenshots/` — 4 real renders of the game (the first is the cover).
- `main.ts` — Node 22 hand-in program: copies `game/` and `screenshots/` to
  `/output` and writes `/output/dossier.json` via `buildDossier`.
- `vendor/makefun-game.ts` — the make.fun kit library, unchanged.
- `LICENSE` — MIT.

Run the hand-in locally with:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
