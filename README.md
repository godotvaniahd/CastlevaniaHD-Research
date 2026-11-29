# Castlevania: Harmony of Despair: research notes

How the original Xbox 360 game (XBLA, title update 0.0.2.4 unless a doc says otherwise) works inside:
physics, combat formulas, enemy and boss state machines, attacks, items, souls, menus, file formats.
Written while building a from-scratch fan remake, shared so other fan projects can use it.

- Everything here is written in our own words from studying the game. It contains no game code,
  no game assets and no copyrighted text from the game.
- You need your own copy of the game to check anything against it.

## Start here
- [FACTS.md](FACTS.md): settled facts, one per line. Grep it.
- File formats: [FILES.md](FILES.md), [EXTRACTION.md](EXTRACTION.md), [ARC_AND_TEXTURES.md](ARC_AND_TEXTURES.md), [SPRITES.md](SPRITES.md), [STAGES.md](STAGES.md), [AUDIO.md](AUDIO.md).
- Movement: [PLAYER_PHYSICS.md](PLAYER_PHYSICS.md), [CHARACTER_PHYSICS.md](CHARACTER_PHYSICS.md). Combat: [COMBAT.md](COMBAT.md).
- Per area: `attacks/`, `characters/`, `enemies/`, `gimmicks/`, `menus/`, `stages/`.
- Reverse-engineering setup: [GHIDRA.md](GHIDRA.md).

## Confidence tags
- **CONFIRMED**: read from the game's code or data.
- **INFERRED**: deduced or estimated, not read directly. Treat as a best guess.
- **GAP**: looked for, not found.
- **[web]**: from wikis or community sources, not checked against the game.

Addresses are virtual addresses in the game's executable (`default.xex`) or in a character / enemy DLL, as noted in each doc.
Paths like `godot/...` and `tools/...` refer to the remake's own code and tools, which are not part of this repository.

## License
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). **Using our research? Link this repo as credit (https://github.com/godotvaniahd/CastlevaniaHD-Research). No other strings attached.**
Castlevania and Harmony of Despair are trademarks of Konami. This is an unofficial fan project, not affiliated with or endorsed by Konami.
