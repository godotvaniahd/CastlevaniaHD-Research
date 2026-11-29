# Game reference (Castlevania: Harmony of Despair, XBLA)
Tags: **[data]** = from decoded tables in `assets/json`; **[web]** = from Wikipedia / Castlevania Wiki (not verified against game data). Items marked *unverified* should be checked against code before implementing.

## Release
- Konami, XBLA worldwide 2010-08-04; PS3 port 2011 (adds local multiplayer). Dec 2011 Xbox patch rebalanced the game (changes unknown). [web]

## Playable characters
- **Base roster [data]** (`player_default.json`, 6 records): Soma, Alucard, Jonathan, Shanoa, Charlotte, AxeArmor (role unknown). Text cat 6 (character names, 10) = Soma Cruz, Alucard, Jonathan Morris, Charlotte Aulin, Shanoa, Richter Belmont, Julius Belmont, Yoko Belnades, Maria Renard, Hammer [data]. Model folders: `soma/p_soma`, `aru/p_aru_00`, `tpm/p_tpm`, `syanoa/p_rplay`, `tpf/p_tpf`, `axe_pl/p_axe_pl`. `kind` byte: Soma/Alucard/AxeArmor 0, Charlotte 1, Jonathan/Shanoa 2 (likely a growth/skill-system class; meaning unverified).
- Start HP/MP candidate 300/100 [data, unverified]. Each has 8 palette variants [web].
- **Abilities [web]:** Soma captures enemy souls; Alucard uses Dark Magic scrolls, can mist-form, equips most dropped weapons (like Soma); Jonathan and Charlotte power up main attack via sub-weapon/spell levels (Charlotte binds monster magic to her book); Shanoa uses Glyphs (Magnes etc.), rare unique weapons change her attacks. Julius swings from Magnes points.
- **DLC characters [web]:** Yoko Belnades, Julius Belmont (Oct 2010); Maria Renard, Richter Belmont (Nov 2010); 8-bit Simon Belmont (Jan 2011); Getsu Fuma (Feb 2011). Not in the base `player_default.def`.
- Skill-id space [data]: 0..165 shared across sub-weapons (0-11), souls (13-61), specials (62+), dark magic (67+), learning (74+), glyph (99+), spirit (111+), weapon skills (114+), beast (138+), union (144+), martial arts (153+). Sizes: weapons 135, armor/accessories 231, use items 62, sub-weapons 12, souls 53. See DATA_TABLES.md.

## Stages (chapters) and bosses [web]
| Ch | Title | Boss |
|---|---|---|
| 1 | Caught in the Cradle of Decay | Gergoth |
| 2 | Lord of Unseen Strings | Puppet Master |
| 3 | The End of Chaos | Menace |
| 4 | Esquisse of Violence | Brauner |
| 5 | Song of the Unslakable Blade | Death |
| 6 | Come, Sweet Hour of Death | Dracula |
| 7 (DLC) | Beauty, Desire, Situation Dire (Portrait of Ruin Sandy Grave) | Astarte |
| 8 (DLC) | The One Who Is Many (SotN underground) | Legion |
| 9 (DLC) | Lord of Flies (SotN opening) | Beelzebub |
| 10 (DLC) | Origins (8-bit map; all sub-bosses then the Count) | R. The Count |
| 11 (DLC) | The Legend of Fuma | Ryukotsuki |
- Structure [web]: one large map per chapter, free exploration, real-time zoomable map, find items/rooms, then boss; some bosses attack on the way. Chapter titles also available in the game text (`text_en.json` cat 16/15, not yet searched).
- Boss rows in `EnemyParam.dat` [data] by **asset name** (HP = s32 @ offset 4): final 20, fafni 1200, puppet 1800, last 2000, brau 1800, death 1999, x1dr00 800, x1dr01 1500, DRA3 1200. Which display name belongs to each asset is NOT settled (see DATA_TABLES.md section 6).

## Enemies [data]
53 records in `assets/json/EnemyParam_named.json`. `display_name` is now a hand-checked asset -> text cat 9 join with a `name_confidence` field (DATA_TABLES.md section 6; `o02` is the picture number). Notable: succ = Yorick, sakyu = Succubus, wdrag = White Dragon, matan0 = Moldy Corpse, syoku unknown; Coppelia, Legion, Brachyura have no row. Other columns (`o1a`, `o24..o4e`) are not decoded. Enemy descriptions are text cat 10.

## Loot and leveling
- No EXP: character-specific growth [web]: Soma/Alucard via equipment & souls, Jonathan/Charlotte via sub-weapon/spell levels, Shanoa via glyphs. [data] `learningset` (23 entries) and `weaponskillset` (25) likely hold level-up/learn tables; formulas not decoded.
- Grimoire in stage areas is the only place to change equipment mid-game; only one consumable type equippable at a time [web].
- Weapon price candidate = s32 `o30..o33`; drop rates not identified [data, tentative].
- Treasure chests: CONFIRMED by game text (cat 16: defeating the boss spawns a chest that unlocks the next chapter; blue chests hold Water of Life in online co-op). 30-minute stage timer CONFIRMED in code (COOP.md); difficulty levels: see STAGES.md (hard flag).

## Co-op [web]
- **From V (player observation, 2026-10-16; numbers are ballpark guesses, behaviour to be checked in code):** map layout, traps and objects are identical solo and in co-op (no co-op-only objects/puzzles). Ch.2: pushable crates can be pushed onto iron maidens to seal them so Puppet Master cannot use them (works solo). Data (STAGES.md mode bits): solo has 8 maidens + 3 crates; online co-op with 2+ players adds 3 maiden+crate pairs. Traps do not change with player count. Enemy/boss **HP scales with player count** (claimed ~+40%/player for bosses, ~+10%/player normal enemies, ~+15%/player hard mode); attack damage and speed do not scale. Confirm the formula in code (COMBAT.md, set.dat 6 floats / mode flag F in STAGES.md).
- Up to 6 players online co-op (Xbox 360 online only; PS3 adds 4-player local). Players roam independently; Dual Crush combos reward staying together; some healing items have area effect and heal others. Versus mode exists.

## Controls
- Not obtained from the web sources; button prompt strings exist in text cat 11 (30 entries) [data] and should be dumped to document layout. Next step: read cat 11/12 from `text_en.json`.
