# SM-Obstacle Titlepack — dev copy

ShootMania **Obstacle** titlepack (parkour mode) for ManiaPlanet, written in **ManiaScript**.
This clone is a local dev copy: its title ID was changed from `obstacle@smokegun` to
**`obstacledev@drownlies`** (in `ManiaPlanetTitle.xml`) so it never conflicts with the original
pack installed at `.../Documents/ManiaPlanet/Packs/obstacle@smokegun.Title.Pack.gbx`.
Never change the ID back, and never touch the installed `.Title.Pack.gbx` files or the
`WorkTitles/peaceful_obstacle@drownlies` folder (an older 2024 copy, kept as-is).

## ManiaScript — read before writing any code

ManiaScript is a niche Nadeo language with very little training data. **Never invent API
calls or attributes.** Before using any class member, function, or callback, verify it exists in:

- `./doc.h` — the ManiaPlanet ManiaScript API dump (classes, members, functions). Grep it.
- `~/projects/maniaplanet-docs/08.maniascript/` — official language guide (syntax, declare
  scopes, labels, manialink interaction).
- `~/projects/maniaplanet-game-modes/` — Nadeo's official game-mode scripts, good for idiomatic
  examples.
- https://maniaplanet.github.io/maniascript-reference/ — browsable Doxygen of the same API.

Language essentials:

- Files are `.Script.txt`. Game modes use `#Extends` (label inheritance); libraries are pulled
  in with `#Include "path" as Alias`. Include paths resolve relative to `Scripts/`.
- Mode structure: `***LabelName***` blocks insert code into labels declared by the parent mode
  (see `Scripts/Modes/ShootMania/Base/ModeBase2.Script.txt` for the lifecycle labels like
  `StartServer`, `StartMap`, `Playloop`, `EndMap`).
- `declare` scopes matter: `declare X for This;` (object-bound), `declare persistent`,
  `declare netwrite` / `netread` (server↔client manialink sync via `UI` / `Teams[0]` etc.).
- Strict typing: `Integer` and `Real` never auto-convert (use `ML::ToReal()` / `TL::ToInteger()`);
  `Text` concatenation uses `^`; comparison of different types is a compile error.
- Built-in libs (`TextLib`, `MathLib`, `TimeLib`, `AnimLib`, …) are engine-provided; their
  functions are in `doc.h`.

## Repo layout

- `Scripts/Modes/ShootMania/Obstacle.Script.txt` — **the main gamemode** (multiplayer).
  `ObstacleCampaign.Script.txt` (solo campaign), `Sprint.Script.txt` — variants.
- `Scripts/Modes/ShootMania/Base/` — bundled base modes (`ModeBase2`, `ModeShootMania`) the
  Obstacle mode `#Extends`.
- `Scripts/Libs/smokegun/` — core Obstacle logic (`ObstacleLib`, `CPTimes`, `Player`, `Score`,
  `ObstacleRecords`, `Settings`) and UI widgets in `UI/`.
- `Scripts/Libs/miltant/`, `Scripts/Libs/ahmad3/`, `Scripts/Libs/crAsh/` — UI widgets, records
  API integration, forked Nadeo libs.
- `Scripts/MapTypes/ShootMania/` — map editor validation scripts.
- `Items/`, `Blocks/`, `Media/`, `Materials/` — mostly binary assets (~20k files, not in git;
  listed in `.git/info/exclude`). Don't try to read or modify `.Gbx` binaries.
- `generate_code.py` + `Scripts/Libs/smokegun/Settings.tmpl` — Python codegen for
  `Settings.Script.txt`; if you change `Settings.py`/`Settings.tmpl`, regenerate instead of
  editing generated output.

## Verification workflow (mandatory)

There is no offline compiler. After **every** ManiaScript change:

```
bunx mslint -c mslint.json <changed file>
```

(Node/npm is not installed; use `bun` / `bunx`. `-c mslint.json` is required — it loads
`./doc.h` for API-aware checking and the project's rule set.)

Upstream files already carry some pre-existing style errors (e.g. `Obstacle.Script.txt` has a
baseline of 13); a change is acceptable when it introduces **no new** errors.

Functional testing happens in-game only: ManiaPlanet runs under Wine (Lutris prefix
`~/Games/maniaplanet`), and this repo is symlinked as
`.../Documents/ManiaPlanet/WorkTitles/obstacledev@drownlies`. Work titles do NOT appear in the
station title list — only built packs do. The dev loop is **test mode**: launch
`ManiaPlanet.exe /testtitle=obstacledev@drownlies` (set as launch argument in Lutris), which
loads the title directly from the WorkTitles folder; after editing scripts/manialinks, press
`Shift + Scroll Lock` in-game to hot-reload them. "Make" in the SM Storm Maker builds a
`obstacledev@drownlies.Title.Pack.gbx` into `Packs/` — only needed for a shareable build, not
for iteration. Script compile errors appear in-game with file/line info — ask the user to paste
them verbatim. Keep changes small and single-purpose so in-game failures are easy to attribute.
