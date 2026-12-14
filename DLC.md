# DLC packages

Source: 14 zips in `game/dlc/` (git-ignored, supplied by V). Each zip holds one STFS `LIVE` package (title 58410a7a, content type `00000002` = marketplace content) under `58410A7A/00000002/<hash>`; `tools/stfs_extract.mjs` reads them unchanged. Checked 2026-10-16. **Stage maps and item rows done 2026-10-28; character packs extracted, sprites / base records / anim tables catalogued 2026-10-28 ([DLC_CHARACTERS.md](DLC_CHARACTERS.md)); the rest is deferred (roadmap "Later", M2/15-21).**

## Findings (CONFIRMED by listing every package)
- **No DLC file has the same path as a base-game file** (after the title update), and no DLC contains `.xexp`/`.dllp` patches. DLC only adds files, so it does not move code addresses or change base data.
- The `TU 2 (World) (Addon).zip` is not DLC: it contains `Cache/TU_1C422JQ_...G4`, byte-identical to `game/update/TU_*` (title update 0.0.2.4, EXTRACTION.md).
- Each package has `000info/packageNN.dat` (13 B); NN is the package id used in all its file names.

| NN | Package | Files | Main content |
|---|---|---|---|
| 01 | Beauty, Desire, Situation Dire (map pack) | 18 | `stage00_04` (bg/fg arcs, far, map, hit2, set + set_hard), `stage01_def.dat`, `EnemyParam01.dat`, bestiary pictures 056-057, `textres01_*` |
| 02 | Extra Stage: The One Who Is Many | 101 | stage, `enemy02_def.dat`, `EnemyParam02.dat`, item tables `*_dlc02.dat`, `bgm02_def.dat` |
| 03 | Extra Stage: Lord of Flies | 103 | stage, `EnemyParam03.dat`, item tables `*_dlc03.dat`, `bgm03_def.dat` |
| 04 | Extra Stage: Origins | 207 | stage, `enemy04_def.dat`, `EnemyParam04.dat`, item tables `*_dlc04.dat` (incl. subweapons, learning, special) |
| 07 | Extra Stage: The Legend of Fuma | 114 | stage, `enemy07_def.dat`, `EnemyParam07.dat`, item tables `*_dlc07.dat` |
| 11 | Julius Belmont | 54 | `data/player/dllJulius.dll`, `player_julius.def`, `credit11_def.dat`, `textres11_*` |
| 12 | Maria Renard | 27 | `dllMaria.dll`, `player_maria.def`, `textres12_*` |
| 13 | Richter Belmont | 49 | `dllRichter.dll`, `player_richter.def`, `textres13_*` |
| 14 | Yoko Belnades | 31 | `dllYoko.dll`, `player_yoko.def`, `textres14_*` |
| 15 | Simon Belmont (8-bit) | 33 | `dllSimon.dll`, `player_simon.def`, `data/dll/shot/dllshotFCvkshot.dll`, `weaponset_dlc15`, `weaponskillset_dlc15` |
| 16 | Getsu Fuma | 26 | `dllFuma.dll`, 4 `data/dll/shot/dllshotFC*.dll` (projectiles), `weaponset_dlc16`, `subweaponset_dlc16` (`player_fuma.def` exists, 156 B) |
| 28 | Music Pack 1 | 21 | `bgm28_def.dat`, `textres28_*`, audio |
| 29 | Music Pack 2 | 18 | `bgm29_def.dat`, `textres29_*`, audio |

**Character packs (11-16):** every file listed per package, own sprite set per character, decoded `player_<name>.def`, DLL anim-id tables and menu art: [DLC_CHARACTERS.md](DLC_CHARACTERS.md); `rebuild_assets.mjs` step 5f / `--dlc-characters-only`.

## Stages (chapters 7-11), 2026-10-28
The five stage packages are extracted by `rebuild_assets.mjs` step 5d. Each 0x98-byte stage record has two 16-byte names before the chapter number at +0x20. See [stage data](STAGES.md) and [DLC enemies](DLC_ENEMIES.md).

### Chapter titles

Read the big-endian title key at +0x24 of each `stageNN_def.dat`. In these five records the top six bits select the text package, category 12 holds the title and the low 16 bits select its entry. Use the TXRC decoder in `tools/decode_dlc_tables.mjs` on the selected English table. Package zero means the base `textres_en.txrc`. The two words at +0x28 and +0x2c give the marker point. Dimensions below come from the extracted map PNG headers.

| Chapter | Stage | Title key | English table / entry | Exact title | Marker | PNG |
| --- | --- | --- | --- | --- | --- | --- |
| 7 | 00_04 | 000c006d | base / 109 | `Beauty, Desire,\nSituation Dire` | 256, 48 | 511 × 399 |
| 8 | 00_03 | 080c0002 | 02 / 2 | `The One Who Is\n Many` | 96, 352 | 511 × 399 |
| 9 | 00_09 | 0c0c0001 | 03 / 1 | Lord of Flies | 288, 129 | 511 × 399 |
| 10 | 00_10 | 100c0000 | 04 / 0 | Origins | 50, 63 | 511 × 399 |
| 11 | 00_11 | 1c0c0000 | 07 / 0 | The Legend of Fuma | 457, 139 | 512 × 400 |

`LevelRegistry.title_of` preserves both line breaks and the leading space before Many. The chapter page and lobby split on the embedded newline. Godot `86387ed` covers the five strings in `level_registry_test`.

## New file kinds (not decoded)
Per-package text `textresNN_<lang>.txrc`, `EnemyParamNN.dat`, `enemyNN_def.dat`, `bgmNN_def.dat`, `creditNN_def.dat`, `player_<name>.def`, projectile DLLs in `data/dll/shot/`. Likely the same formats as their base counterparts (DATA_TABLES.md); unverified.

Item tables `data/item/*set_dlcNN.dat` (25 files, pkgs 02, 03, 04, 07, 15, 16) are decoded: [DLC_TABLES.md](DLC_TABLES.md).

**In the Godot item tables (2026-10-28).** `rebuild_assets.mjs` step 5e (also `--dlc-only`) extracts every non-music DLC package, runs `decode_dlc_tables.mjs` and writes `assets/json/<table>_dlc_named.json` (copied to `godot/assets/json`) for weapon, guard, subweapon, soul, learning, glyph, use and special rows (85 rows, ids in [DLC_IDS.md](DLC_IDS.md)). Each row has the base column layout (`id`/`text_id` + `oXX` s16 for the tables whose base record starts with the id pair), `name`, `desc`, `package` and `local` = H + row. `ItemCatalog.table(k)` returns the base rows followed by the DLC rows at `local`, so `ItemDef.of`, the shop, Grimoire, compendium and debug lists see them with their global ids; `ItemCatalog.is_dlc(id)` / `base_count(k)` tell them apart. All DLC rows have price 0 and shop field 0 (weapons o92, armour o4a, use items o36), so the data-driven shop never lists them; no enemy or chest table references them (INFERRED: the original sells and drops none; the shop/drop code was not traced for DLC). The weapon skill row (pkg 15) is not exported (no item kind). Not applied yet: DLC-only weapon types 17 / 19 (Simon, Fuma, Dextro Custos) and armour effect types the base code does not know; the base-supported stat columns apply as for base items. Test: `godot/tests/items/dlc_items_test.gd`.

## Not in these packages
All five DLC chapters (7-11, GAME_REFERENCE.md) are present. Package ids 05, 06, 08-10, 17-27 are absent (other regions/packs or unused). Item-table ids: see [DLC_IDS.md](DLC_IDS.md) (not investigated otherwise).
