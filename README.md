# Dawn of Darkness — Fan Tribute

![Concept art: A red-cloaked knight with an ancestral sword breaks out of a monastery cell block into a blood-red dawn.](docs/concept-art.svg)

## Overview
Dawn of Darkness v5.15 is one of the most ambitious **Quake II total
conversions** ever made — a full action RPG by Roarkes and EricBoyceU.
The archive preserves its readme, server configs, player configs, map
lists, and license docs. The readme tells a real story: **you are Roarke
the Merciless, a Ruby Knight of the Lucitan Guard, imprisoned in the
captured Manawyd Monastery by an army of the Cheitan Empire** that has
attacked your home village of Elvod. Escape the cell — you start with
only a dagger hidden in your boot — fight through the war, and find
your daughter **Sylmaril**.

This tribute rebuilds that fantasy as a top-down action RPG crawler,
honoring the real names, weapons, levels, and story beats.

## What the archive proves
The readme is a goldmine:

- **Protagonist** — Roarke the Merciless, Ruby Knight of the Lucitan Guard
- **Setting** — Manawyd Monastery, Elvod, the Cheitan Empire
- **Goal** — escape imprisonment, find daughter Sylmaril
- **Levels** — Citadel Docks, Accursed Lands, The Way Through, Cheitan
  Guns, The Death Engine, Into the Earth, Mine Docks, dod3_1t3 (underwater
  cave), concept1 (castle), 10_cathedral (church)
- **Weapons** (from cheat list) — Dagger, Bow, Crossbow, Ancestral Sword,
  Blunderbuss, Dragon Balls, Shovel, Torch
- **Engine** — Quake II (`+set game Roarke`), with a working save system
- **Multiplayer** — CTF server configs survive (`ctf/server.cfg`)

## Features
- **5-level campaign** — Cell Block → Citadel Docks → Accursed Lands →
  Cheitan Guns → Into the Earth (The Maw of Manawyd), each named for the
  real locations.
- **5 weapons from the cheat list** — boot Dagger (melee), Ancestral
  Sword (heavy melee), Bow, Crossbow, and Blunderbuss (5-pellet spread);
  Q/E cycles your collected arsenal.
- **6 enemy types** — Cell Rats, Dark Thralls, Hounds of Cheit, Cheitan
  Acolytes (ranged), Cheitan Knights (heavy), and THE MAW boss guarding
  Sylmaril's cell.
- **Pickups** — Healing Draughts and weapon caches placed through the
  levels; duplicate weapons convert to bonus HP.
- **Story beats** — the title card quotes the real intro; killing the
  Maw triggers "SYLMARIL IS FREE" and the DAWN BREAKS ending.
- **Headless sim** — `sim.js` runs under Node; 15 smoke checks cover
  movement, melee, ranged shots, pickups, weapon switching, damage,
  death, level flow, loadout persistence, and the win path.

## How to play
Open `game/index.html` in any modern browser.

- **WASD / Arrow keys** — move (also aims attacks)
- **J / Z / Space / X** — strike / loose
- **Q / E** — cycle owned weapons
- **Enter** — begin / return to title

Fight through each level and reach the golden **➤** passage. Your
arsenal grows as you find weapons; potions keep you alive. Slay THE MAW
on the final floor to save Sylmaril.

## Getting started
```bash
open game/index.html                 # macOS
python3 -m http.server -d game 8000  # or serve statically

node game/tests/smoke.js             # 15 headless checks
```

## Game content
Levels are generated deterministically — monastery pillars, open
corridors, guaranteed spawn-to-exit connectivity — with enemy mixes and
pickup placement per the real level progression. HP scales slightly per
level to keep the darker floors fair.

## Project structure
```
game/js/data.js     — levels, foes, weapons, pickups, generator
game/js/sim.js      — pure sim: movement, melee arc, projectiles, AI, pickups
game/js/render.js   — canvas renderer + torchlight vignette + HUD
game/js/game.js     — input + loop
game/tests/smoke.js — 15 headless checks
docs/  wiki/        — build plan, known issues, tribute docs
```

## Roadmap / known issues
The original is a 3D Quake II RPG with dialog trees, keys, and a save
system; this tribute is a 2D action crawler. Dialog options, the Shovel
and Dragon Balls weapons, underwater cave, castle, and cathedral levels
are noted in `TODO.md`. See `docs/KNOWN_ISSUES.md`.

## Design notes
The tribute treats the readme as scripture: every proper noun is real,
every weapon name is real, and the campaign arc follows the documented
story. Top-down presentation was chosen because it is the most faithful
2D-canvas reading of a Quake II RPG's dungeon crawl, and it keeps the
weapon/loot loop — the heart of the original's design — fully playable.

## Background
Dawn of Darkness is a landmark of the Quake II mod scene: a total
conversion with RPG systems, dialog, and a multi-level story built by a
small team in the late 1990s. Version 5.15 represents years of community
development, preserved here through its documentation.

## Credits
Fan tribute built by Game Factory from publicly archived documentation.
Story, characters, weapons, and level names © their original creators;
no assets reproduced.

## Disclaimer
Unofficial fan work for preservation and education; not affiliated with
Roarkes, EricBoyceU, id Software, or any original party.

## License
MIT — see LICENSE.
