# oasis-spira: Final Fantasy X as a native PC program (your own disc required)

A fan project. **This repository holds no game files.** You need a disc image of your own copy of
**Final Fantasy X (USA, PS2)**. Without it, nothing is built and nothing runs.

## Setup (point and click)
1. Download **[oasis-ps2](https://github.com/dustinpatterson678-crypto/oasis-ps2)** (green **Code** → **Download ZIP**) and extract it.
2. Double-click **Start.cmd**. It downloads its own build tools; nothing is installed on your PC.
3. Choose your Final Fantasy X disc image, press **Build**, then **Play**.

## Playable
- Plays from the start through Baaj Temple and beyond in our testing, with saves on the game's own memory card.
- Holds 60 fps on an 8-core PC in our scene checks.
- Replays of a full first session match the original at every checkpoint (4,679 checkpoints, movies included).

## Known bugs
- Occasional short freezes in places.
- Battle start can stutter the first time a battle's code is met (fixed in our own builds by a prepare step that is not in the one-click app yet).
- Ray tracing does not work in FFX's field areas yet (battles light correctly in tests).

## Features we added
| Feature | In this build | Notes |
|---|---|---|
| Speed fixes (battle transitions, start-up freezes, compiled vector programs) | yes | |
| NVIDIA Reflex | yes | |
| **Mods** entry above Sphere Grid, with a Config-style page | not yet | in our own build; coming here |
| Cutscene skip (Start, then A) | not yet | in our own build; coming here |
| Scene selector under Cheats (Blitzball, Zanarkand, a boss fight, Macalania) | not yet | in our own build; coming here |
| Gore (off by default) | not yet | paused, has bugs |
| Ray-traced lighting | not yet | in progress |

## Legal
Final Fantasy X is the property of its owners; this project is not affiliated with them. It contains only original code
(MIT, see oasis-ps2) and needs your own legally made copy of the game.

## Note on painted (2D) scenes, for the Minecraft version
Some places in Final Fantasy X are not 3D in the original game: they are pre-painted background pictures, with only the
characters, effects and the walkable floor in 3D. When FFX is shown inside Minecraft (THE OASiS, still in development), these
painted places appear as a **flat picture** until each one is rebuilt as a full 3D scene. That's expected, not a bug. Places
that are 3D in the original game come through as real 3D.

## Report a bug
Found something we missed? [Report it here](https://github.com/dustinpatterson678-crypto/oasis-spira/issues/new?template=bug_report.yml). Never attach game files or saves.
