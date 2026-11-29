# Enemy sprite audit: chapter 2 detail, per-stage tables 00_02..00_11, master table

Assets and catalogue only (roadmap M4/08); AI is not covered here (ENEMY_AI.md, roadmap M4/01). Source: `assets/json/stage/stage00_01_set.json` (`tools/setdat.mjs`, STAGES.md "set.dat"), `EnemyParam_named.json`, `godot/assets/enemies/index.json`. Test: `godot/tests/enemies/chapter2_sprites_test.gd`.

## How a class maps to data
The set.dat enemy name is the class name and also the EnemyParam `name` (rec +0x50, STAGES.md), so class -> row is a plain name join (CONFIRMED by data: every placed name has a row). Sprite folders are named after the class except `puppet` (-> `boss_puppet`, `data/opd/boss/puppet`) and `ent` (-> `ent00`); class names of the Hard set `sedm` -> `sedm00`. HP is EnemyParam `o06` (before the stage's `statScale`, 1.25 normal in 00_01).

## Placed enemies, normal set (77 entities, 18 classes) + 2 `sf_bor` spawn zones

| class | n | row | name (conf.) | HP | sprite set (`godot/assets/enemies/`) | frames / anims | palette | status |
|---|---|---|---|---|---|---|---|---|
| puppet | 1 | 46 | Puppet Master (boss, CONFIRMED) | 1800 | `boss_puppet` | 65 / 16 | c_puppet.col | baked |
| sf_une | 5 | 12 | Une (CONFIRMED) | 1 | `sf_une` | 28 / 7 | c_sf_une.col | baked; class built 2026-10-30 ([sf_une.md](enemies/sf_une.md)) |
| syoku | 4 | 13 | Man-eating Plant (INFERRED, syoku.md) | 23 | `fu_he` (shared, CONFIRMED ctor) | 45 / 8 | c_fu_he.col | baked (uses the Ectoplasm set, below) |
| ent | 6 | 15 | Treant (CONFIRMED) | 35 | `ent00` | 16 / 0 + `skeleton.json` | c_ent00.col | baked, **jnt2** (JNT2.md); drawn by `JntPlayer` (EnemyTreant, enemies/ent.md, 2026-10-30) |
| ya_skl | 5 | 2 | Skeleton (CONFIRMED) | 12 | `ya_skl` | 32 / 6 | c_ya_skl.col | baked (ch.1) |
| maze | 4 | 21 | Aliorumnas (LIKELY) | 28 | `maze` | 72 / 9 | c_maze.col | baked |
| wdrag | 3 | 20 | White Dragon (CONFIRMED) | 27 | `wdrag` | 10 / 2 | c_wdrag.col | baked |
| honeb | 5 | 10 | Bone Pillar (CONFIRMED) | 20 | `honeb` | 22 / 6 | c_honeb.col | baked (ch.1) |
| oferia | 4 | 17 | Frozen Shade (CONFIRMED) | 20 | `oferia` | 34 / 6 | c_oferia.col | baked |
| matan0 | 11 | 14 | Moldy Corpse (CONFIRMED) | 15 | `matan0` | 57 / 12 | c_matan0.col | baked |
| pros | 4 | 16 | Persephone (CONFIRMED) | 18 | `pros` | 88 / 21 | c_pros.col | baked |
| axe_am | 5 | 4 | Axe Knight (CONFIRMED) | 15 | `axe_am` | 41 / 12 | c_axe_am.col | baked (ch.1) |
| fu_he | 2 | 18 | Ectoplasm (LIKELY) | 13 | `fu_he` | 45 / 8 | c_fu_he.col | baked |
| boosk | 3 | 9 | Spittle Bone (CONFIRMED) | 10 | `boosk` | 78 / 8 | c_boosk.col | baked (ch.1) |
| succ | 8 | 22 | Yorick (CONFIRMED) | 15 | `succ` | 23 / 3 | c_succ.col | baked |
| sakyu | 2 | 27 | Succubus (CONFIRMED) | 26 | `sakyu` | 98 / 12 | c_sakyu.col | baked |
| imp | 4 | 19 | Imp (CONFIRMED) | 9 | `imp` | 18 / 2 | c_imp.col | baked; class built 2026-10-30 ([imp.md](enemies/imp.md)) |
| grasha | 1 | 23 | Glasya Labolas (CONFIRMED) | 32 | `grasha` | 78 / 22 | c_grasha.col | baked |
| sf_bor (zone) | 2 zones | 3 | Ghost (LIKELY) | 6 | `sf_bor` | 8 / 2 | c_sf_bor.col | baked (ch.1) |

Frames/anims are OPD counts (the bake writes two files per frame: PNG + .import). The two zones are spawn pools of `sf_bor`: rect (3600,1440)-(4048,1936) pool 5, spawn limit 13; rect (288,1264)-(464,1744) pool 3, limit 9. All other enemies are single placements (positions in the set.json; `syoku` at (726,200), (3476,200) near the stage top and (3426,2119), (3576,2327); `ent` has 3 at y 2327 in the bottom row).

## Hard set differs (`stage00_01_set_hard.dat`, 78 entities)
Class counts: same as normal except `axe_am` 2 (normal 5), `oferia` 3 (4), plus `sedm` 2 (Sea Demon, row 37, HP 33, set `sedm00` 43 / 3, jnt2 layout), `disk00` 1 (Disc Armor, row 36, HP 35, `disk00` 28 / 7), `troop` 2 (Gurkha Master, row 31, HP 38, `troop` 22 / 0 + skeleton.json, **jnt2**). Hard stat scale 4,4,1 | 2.5,3,2 (STAGES.md). CONFIRMED (data).

## Findings
- **Every chapter 2 sprite set is already baked**; the bake has no blank frames and every set's palette exists (test passes for all 21 sets incl. the Hard-only ones). Nothing needed fixing in `tools/rebuild_assets.mjs`.
- Already built for chapter 1 (sprites + code): ya_skl, honeb, axe_am, boosk, sf_bor. (sf_une was listed here by mistake: chapter 1 places none; its class was built 2026-10-30.) The other 12 classes (counting `ent` and `puppet`) have sprites only.
- **`syoku` draws with the `fu_he` set** (CONFIRMED 2026-10-29, ctor `0x82359da8`: base ctor name `0x821e1650` = "fu_he", and it preloads `data/opd/enemy/fu_he/p_fu_he.opd` and `data/opd/common/p_fu_he.opd` via `0x82486f58`). There is no `syoku` OPD because the class never asks for one. Class: factory `0x8235a028` (0xf414), vtable `0x821e5158`, Init `0x8235a178` (nine parts in `+0xf8` stacked under the body, scale from set.dat byte `+6`), vt+0x6c `0x8235a6a0`, Think `0x8235ab50`, draw `0x8235ac58`, OnDeath `0x8235abe0`, hitboxes `0x8235b8f8`. AI not read yet (roadmap M4/01). The earlier "no set, blocked" line is superseded.
- **jnt2-only** in chapter 2: `ent00` (Treant) normal and `troop` (Hard). `sedm00` has OPD anims and a skeleton. Per the task no renderer was built; JNT2.md covers the format (open: root motion, anim ids per action).
- `puppet` is the boss; chapter 2 has one placement at (2288,1116) (boss arena stand-in is the debug chest, M7).

# Stages 00_02 .. 00_11: audit (2026-10-28)

Same method for every stage; the tables are the output of `node tools/enemy_audit.mjs <stage id>` (normal / Hard counts, row, sprite set, status). Status: `baked` = OPD set with anims; `baked (set INFERRED)` = DLC class whose DLL sprite folder was matched by name only (the class ctor in the exe picks the real OPD, not traced); `blocked-jnt2` = skeleton-animated, no renderer (JNT2.md); `blocked-no-set` = no sprite directory found. Zone rows are spawner zones (`pool` enemies at a time). Stages in chapter order 3, 4, 5, 6 then the DLC stages; enemies first seen in an earlier stage are marked in the master table ("first stage").

## Re-check commands
- Which classes of a stage lack a baked set (exit 1 if any): `tools_ext/node-v22.11.0-win-x64/node.exe tools/enemy_audit.mjs 00_05`
- Master table: `... tools/enemy_audit.mjs --master`
- Every baked set loads, palette present, no all-blank set: `tools_ext/godot/Godot_v4.7.2-stable_win64_console.exe --headless --path godot --script res://tests/enemies/all_enemy_sprites_test.gd` (also lists empty frames; `chapter2_sprites_test.gd` is the strict per-class check for chapter 2 incl. no blank frame)
- Rebuild only the DLC enemy sets: `... tools/rebuild_assets.mjs --dlc-enemies-only` (step 5g -> `godot/assets/enemies_dlc/<package>/<dll folder>/<id>/` + `index.json`; part of `--dlc-only` and the full rebuild)

## Stage 00_02 (Chapter 3)

|---|---|---|---|---|---|---|---|---|
| last | 1 / 1 | 47 | Menace (CONFIRMED) | 2000 | last | 46 / 16 | c_last.col | baked |
| minoHD | 14 / 14 | 11 | Minotaur (CONFIRMED) | 30 | mino_hd | 93 / 21 | c_minotu.col | baked |
| ya_skl | 14 / 14 | 2 | Skeleton (CONFIRMED) | 12 | ya_skl | 32 / 6 | c_ya_skl.col | baked |
| axe_am | 10 / 10 | 4 | Axe Knight (CONFIRMED) | 15 | axe_am | 41 / 12 | C_AXE_AM.COL | baked |
| wdrag | 3 / 3 | 20 | White Dragon (CONFIRMED) | 27 | wdrag | 10 / 2 | c_wdrag.col | baked |
| cyupa | 11 / 11 | 24 | Cave Troll (CONFIRMED) | 25 | cyupa | 36 / 8 | c_cyupa.col | baked |
| imp | 4 zones9 / 9 | 19 | Imp (CONFIRMED) | 9 | imp | 18 / 2 | c_imp.col | baked |
| eye | 1 / 1 | 5 | Peeping Eye (CONFIRMED) | 8 | eye | 18 / 5 | c_eye.col | baked |
| nirus | 12 / 12 | 7 | Fleaman (LIKELY) | 5 | nirus | 21 / 1 | c_nirus.col | baked |
| honeb | 4 / 4 | 10 | Bone Pillar (CONFIRMED) | 20 | honeb | 22 / 6 | c_honeb.col | baked |
| frdm | 4 / 4 | 28 | Fire Demon (CONFIRMED) | 33 | frdm00 | 33 / 2 | c_frdm00.col | baked |
| grasha | 2 / 2 | 23 | Glasya Labolas (CONFIRMED) | 32 | grasha | 78 / 22 | c_grasha.col | baked |
| boosk | 3 / 3 | 9 | Spittle Bone (CONFIRMED) | 10 | boosk | 78 / 8 | c_boosk.col | baked |

## Stage 00_05 (Chapter 4)

|---|---|---|---|---|---|---|---|---|
| brau | 1 / 1 | 48 | Brauner (CONFIRMED) | 1800 | brau00 | 218 / 42 | c_brau00.col | baked |
| nirus | 7 / 7 | 7 | Fleaman (LIKELY) | 5 | nirus | 21 / 1 | c_nirus.col | baked |
| cyupa | 4 / 4 | 24 | Cave Troll (CONFIRMED) | 25 | cyupa | 36 / 8 | c_cyupa.col | baked |
| troop | 8 / 8 | 31 | Gurkha Master (CONFIRMED) | 38 | troop | 22 / 0 | c_troop.col | blocked-jnt2 |
| pros | 4 / 4 | 16 | Persephone (CONFIRMED) | 18 | pros | 88 / 21 | c_pros.col | baked |
| maze | 4 / 4 | 21 | Aliorumnas (LIKELY) | 28 | maze | 72 / 9 | c_maze.col | baked |
| majo | 4 / 4 | 26 | Witch (CONFIRMED) | 23 | majo | 34 / 4 | c_majo.col | baked |
| imp | 3 / 3 | 19 | Imp (CONFIRMED) | 9 | imp | 18 / 2 | c_imp.col | baked |
| ya_skl | 6 / 6 | 2 | Skeleton (CONFIRMED) | 12 | ya_skl | 32 / 6 | c_ya_skl.col | baked |
| axe_am | 10 / 10 | 4 | Axe Knight (CONFIRMED) | 15 | axe_am | 41 / 12 | C_AXE_AM.COL | baked |
| frank | 4 / 4 | 32 | The Creature (CONFIRMED) | 110 | frank | 96 / 26 | C_FRANK.COL | baked |
| dula00 | 4 / 4 | 33 | Dullahan (CONFIRMED) | 100 | dula00 | 105 / 26 | c_dula00.col | baked |
| boosk | 8 / 8 | 9 | Spittle Bone (CONFIRMED) | 10 | boosk | 78 / 8 | c_boosk.col | baked |
| fu_he | 3 / 3 | 18 | Ectoplasm (LIKELY) | 13 | fu_he | 45 / 8 | c_fu_he.col | baked |
| snip0 | 7 / 7 | 30 | Lerajie (CONFIRMED) | 32 | snip0 | 31 / 20 | c_snip0.col | baked |
| grasha | 3 / 3 | 23 | Glasya Labolas (CONFIRMED) | 32 | grasha | 78 / 22 | c_grasha.col | baked |
| armc02 | 4 / 4 | 1 | Bat (CONFIRMED) | 1 | armc02 | 12 / 3 | c_armc02.col | baked |
| frdm | 2 / 2 | 28 | Fire Demon (CONFIRMED) | 33 | frdm00 | 33 / 2 | c_frdm00.col | baked |
| minoHD | 2 / 2 | 11 | Minotaur (CONFIRMED) | 30 | mino_hd | 93 / 21 | c_minotu.col | baked |
| sf_bor | 2 zones | 3 | Ghost (LIKELY) | 6 | sf_bor | 8 / 2 | c_sf_bor.col | baked |

## Stage 00_07 (Chapter 5)

|---|---|---|---|---|---|---|---|---|
| death | 1 / 1 | 49 | Death (CONFIRMED) | 1999 | boss_sgami00 (the class resource is `sgami00`, CONFIRMED 2026-11-09; `boss_death` = p_death.opd is not used by it) | 112 / 36 | c_sgami00.col | baked |
| halfh | 3 / 3 | 39 | Dead Warrior (CONFIRMED) | 25 | halfh | 30 / 3 | c_halfh.col | baked |
| cyupa | 5 / 5 | 24 | Cave Troll (CONFIRMED) | 25 | cyupa | 36 / 8 | c_cyupa.col | baked |
| snip0 | 7 / 7 | 30 | Lerajie (CONFIRMED) | 32 | snip0 | 31 / 20 | c_snip0.col | baked |
| fu_sg | 3 / 3 | 35 | Skeleton Gunman (CONFIRMED) | 23 | fu_sg | 30 / 6 | c_fu_sg.col | baked |
| imp | 5 / 5 | 19 | Imp (CONFIRMED) | 9 | imp | 18 / 2 | c_imp.col | baked |
| evil | 1 / 1 | 43 | Malachi (LIKELY) | 99 | evil | 58 / 10 | c_evil.col | baked |
| YA_SK7 | 2 / 2 | 40 | Nova Skeleton (LIKELY) | 36 | ya_sk7 | 37 / 5 | C_YA_SK7.COL | baked |
| sedm | 2 / 2 | 37 | Sea Demon (CONFIRMED) | 33 | sedm00 | 43 / 3 | c_sedm00.col | baked |
| troop | 3 / 3 | 31 | Gurkha Master (CONFIRMED) | 38 | troop | 22 / 0 | c_troop.col | blocked-jnt2 |
| maze | 3 / 3 | 21 | Aliorumnas (LIKELY) | 28 | maze | 72 / 9 | c_maze.col | baked |
| disk00 | 2 / 2 | 36 | Disc Armor (CONFIRMED) | 35 | disk00 | 28 / 7 | c_disk00.col | baked |
| harpy | 10 / 10 | 34 | Harpy (CONFIRMED) | 20 | harpy | 26 / 9 | c_harpy.col | baked |
| dula00 | 1 / 1 | 33 | Dullahan (CONFIRMED) | 100 | dula00 | 105 / 26 | c_dula00.col | baked |
| axe_am | 3 / 3 | 4 | Axe Knight (CONFIRMED) | 15 | axe_am | 41 / 12 | C_AXE_AM.COL | baked |
| wdrag | 1 / 1 | 20 | White Dragon (CONFIRMED) | 27 | wdrag | 10 / 2 | c_wdrag.col | baked |
| buer | 2 / 2 | 29 | Buer (CONFIRMED) | 23 | buer | 23 / 4 | c_buer.col | baked |
| boosk | 2 / 2 | 9 | Spittle Bone (CONFIRMED) | 10 | boosk | 78 / 8 | c_boosk.col | baked |
| eye | 4 / 4 | 5 | Peeping Eye (CONFIRMED) | 8 | eye | 18 / 5 | c_eye.col | baked |
| medusa | 4 zones | 25 | Medusa Head (CONFIRMED) | 1 | medusa | 4 / 2 | c_medusa.col | baked |

## Stage 00_08 (Chapter 6)

|---|---|---|---|---|---|---|---|---|
| x1dr00 | 1 / 1 | 50 | Dracula (CONFIRMED) | 800 | boss_x1dr00 | 93 / 14 | C_X1DRA.COL | baked |
| maze | 1 / 1 | 21 | Aliorumnas (LIKELY) | 28 | maze | 72 / 9 | c_maze.col | baked |
| thdm | 3 / 3 | 41 | Thunder Demon (CONFIRMED) | 44 | thdm00 | 36 / 3 | c_thdm00.col | baked |
| dula00 | 3 / 3 | 33 | Dullahan (CONFIRMED) | 100 | dula00 | 105 / 26 | c_dula00.col | baked |
| buer | 3 / 3 | 29 | Buer (CONFIRMED) | 23 | buer | 23 / 4 | c_buer.col | baked |
| snip0 | 3 / 3 | 30 | Lerajie (CONFIRMED) | 32 | snip0 | 31 / 20 | c_snip0.col | baked |
| evil | 3 / 3 | 43 | Malachi (LIKELY) | 99 | evil | 58 / 10 | c_evil.col | baked |
| disk00 | 3 / 3 | 36 | Disc Armor (CONFIRMED) | 35 | disk00 | 28 / 7 | c_disk00.col | baked |
| sakyu | 2 / 2 | 27 | Succubus (CONFIRMED) | 26 | sakyu | 98 / 12 | c_sakyu.col | baked |
| YA_SK7 | 6 / 6 | 40 | Nova Skeleton (LIKELY) | 36 | ya_sk7 | 37 / 5 | C_YA_SK7.COL | baked |
| final | 3 / 3 | 44 | Final Guard (CONFIRMED) | 20 | final00 | 21 / 0 | c_final00.col | blocked-jnt2 |
| spec00 | 5 / 5 | 42 | Specter (CONFIRMED) | 13 | spec00 | 35 / 5 | c_spec00.col | baked |
| sedm | 2 / 2 | 37 | Sea Demon (CONFIRMED) | 33 | sedm00 | 43 / 3 | c_sedm00.col | baked |
| fu_he | 2 / 2 | 18 | Ectoplasm (LIKELY) | 13 | fu_he | 45 / 8 | c_fu_he.col | baked |
| imp | 4 / 4 | 19 | Imp (CONFIRMED) | 9 | imp | 18 / 2 | c_imp.col | baked |
| troop | 2 / 2 | 31 | Gurkha Master (CONFIRMED) | 38 | troop | 22 / 0 | c_troop.col | blocked-jnt2 |
| medusa | 4 zones | 25 | Medusa Head (CONFIRMED) | 1 | medusa | 4 / 2 | c_medusa.col | baked |

## Stage 00_03 (DLC, package 02 (The One Who Is Many))

|---|---|---|---|---|---|---|---|---|
| DLL_Region | 1 / 1 | - | no row | - | 04/dll_region/region | 126 / 11 | c_region.col | baked |
| cyupa | 7 / 8 | 24 | Cave Troll (CONFIRMED) | 25 | cyupa | 36 / 8 | c_cyupa.col | baked |
| spec00 | 3 / 3 | 42 | Specter (CONFIRMED) | 13 | spec00 | 35 / 5 | c_spec00.col | baked |
| sf_une | 3 / 3 | 12 | Une (CONFIRMED) | 1 | sf_une | 28 / 7 | c_sf_une.col | baked |
| sedm | 3 / 3 | 37 | Sea Demon (CONFIRMED) | 33 | sedm00 | 43 / 3 | c_sedm00.col | baked |
| fu_he | 3 / 3 | 18 | Ectoplasm (LIKELY) | 13 | fu_he | 45 / 8 | c_fu_he.col | baked |
| oferia | 2 / 2 | 17 | Frozen Shade (CONFIRMED) | 20 | oferia | 34 / 6 | c_oferia.col | baked |
| maze | 3 / 3 | 21 | Aliorumnas (LIKELY) | 28 | maze | 72 / 9 | c_maze.col | baked |
| majo | 2 / 2 | 26 | Witch (CONFIRMED) | 23 | majo | 34 / 4 | c_majo.col | baked |
| troop | 3 / 4 | 31 | Gurkha Master (CONFIRMED) | 38 | troop | 22 / 0 | c_troop.col | blocked-jnt2 |
| final | 1 / 1 | 44 | Final Guard (CONFIRMED) | 20 | final00 | 21 / 0 | c_final00.col | blocked-jnt2 |
| armc02 | 14 / 14 | 1 | Bat (CONFIRMED) | 1 | armc02 | 12 / 3 | c_armc02.col | baked |
| YA_SK7 | 9 / 10 | 40 | Nova Skeleton (LIKELY) | 36 | ya_sk7 | 37 / 5 | C_YA_SK7.COL | baked |
| disk00 | 2 / 2 | 36 | Disc Armor (CONFIRMED) | 35 | disk00 | 28 / 7 | c_disk00.col | baked |
| frdm | 2 / 2 | 28 | Fire Demon (CONFIRMED) | 33 | frdm00 | 33 / 2 | c_frdm00.col | baked |
| minoHD | 2 / 2 | 11 | Minotaur (CONFIRMED) | 30 | mino_hd | 93 / 21 | c_minotu.col | baked |
| evil | 1 / 1 | 43 | Malachi (LIKELY) | 99 | evil | 58 / 10 | c_evil.col | baked |
| DLL_PSukobach | 8 / 10 | - | no row | - | 04/dll_psukobach/ukback | 29 / 4 | c_ukback.col | baked |
| DLL_PSkillerf | 7 / 7 | - | no row | - | 04/dll_pskillerf/uo | 15 / 3 | c_uo.col | baked |
| DLL_PSfishh | 7 / 7 | - | no row | - | 04/dll_psfishh/fmhb | 33 / 6 | c_fmhb.col | baked |
| sf_bor | 2 zones | 3 | Ghost (LIKELY) | 6 | sf_bor | 8 / 2 | c_sf_bor.col | baked |

## Stage 00_04 (DLC, package 01 (map pack))

|---|---|---|---|---|---|---|---|---|
| asyu | 1 / 1 | - | no row | - | boss_asyu | 257 / 60 | c_asyu.col | baked |
| mum | 4 zones12 / 12 | - | no row | - | mum | 36 / 10 | c_mum.col | baked |
| honeb | 2 / 2 | 10 | Bone Pillar (CONFIRMED) | 20 | honeb | 22 / 6 | c_honeb.col | baked |
| harpy | 4 / 4 | 34 | Harpy (CONFIRMED) | 20 | harpy | 26 / 9 | c_harpy.col | baked |
| ya_skl | 4 / 4 | 2 | Skeleton (CONFIRMED) | 12 | ya_skl | 32 / 6 | c_ya_skl.col | baked |
| fu_he | 9 / 9 | 18 | Ectoplasm (LIKELY) | 13 | fu_he | 45 / 8 | c_fu_he.col | baked |
| axe_am | 6 / 2 | 4 | Axe Knight (CONFIRMED) | 15 | axe_am | 41 / 12 | C_AXE_AM.COL | baked |
| frdm | 3 / 3 | 28 | Fire Demon (CONFIRMED) | 33 | frdm00 | 33 / 2 | c_frdm00.col | baked |
| buer | 3 / 3 | 29 | Buer (CONFIRMED) | 23 | buer | 23 / 4 | c_buer.col | baked |
| grasha | 5 / 5 | 23 | Glasya Labolas (CONFIRMED) | 32 | grasha | 78 / 22 | c_grasha.col | baked |
| wdrag | 2 / 2 | 20 | White Dragon (CONFIRMED) | 27 | wdrag | 10 / 2 | c_wdrag.col | baked |
| succ | 4 / 4 | 22 | Yorick (CONFIRMED) | 15 | succ | 23 / 3 | c_succ.col | baked |
| YA_SK7 | 14 / 14 | 40 | Nova Skeleton (LIKELY) | 36 | ya_sk7 | 37 / 5 | C_YA_SK7.COL | baked |
| evil | 2 / 2 | 43 | Malachi (LIKELY) | 99 | evil | 58 / 10 | c_evil.col | baked |
| final | 2 / 2 | 44 | Final Guard (CONFIRMED) | 20 | final00 | 21 / 0 | c_final00.col | blocked-jnt2 |
| matan0 | 5 / 5 | 14 | Moldy Corpse (CONFIRMED) | 15 | matan0 | 57 / 12 | c_matan0.col | baked |
| sf_bor | 8 zones | 3 | Ghost (LIKELY) | 6 | sf_bor | 8 / 2 | c_sf_bor.col | baked |
| troop | 0 / 4 | 31 | Gurkha Master (CONFIRMED) | 38 | troop | 22 / 0 | c_troop.col | blocked-jnt2 |

## Stage 00_09 (DLC, package 03 (Lord of Flies))

|---|---|---|---|---|---|---|---|---|
| DLL_PsBeel | 1 / 1 | - | no row | - | 01/dll_psbeel/bel | 36 / 7 | C_BEL.COL | baked |
| halfh | 2 / 2 | 39 | Dead Warrior (CONFIRMED) | 25 | halfh | 30 / 3 | c_halfh.col | baked |
| ent | 1 / 1 | 15 | Treant (CONFIRMED) | 35 | ent00 | 16 / 0 | c_ent00.col | blocked-jnt2 |
| syoku | 1 / 1 | 13 | null (unknown) | 23 | - | - | - | blocked-no-set |
| dula00 | 1 / 1 | 33 | Dullahan (CONFIRMED) | 100 | dula00 | 105 / 26 | c_dula00.col | baked |
| DLL_PSanfauglir | 4 / 4 | - | no row | - | 01/dll_psanfauglir/fenrai | 63 / 12 | c_fenrai.col | baked |
| armc02 | 4 / 4 | 1 | Bat (CONFIRMED) | 1 | armc02 | 12 / 3 | c_armc02.col | baked |
| fm68 | 5 / 5 | 8 | Merman (CONFIRMED) | 13 | fm68 | 28 / 7 | c_fm68.col | baked |
| YA_SK7 | 5 / 8 | 40 | Nova Skeleton (LIKELY) | 36 | ya_sk7 | 37 / 5 | C_YA_SK7.COL | baked |
| honeb | 2 / 2 | 10 | Bone Pillar (CONFIRMED) | 20 | honeb | 22 / 6 | c_honeb.col | baked |
| troop | 3 / 3 | 31 | Gurkha Master (CONFIRMED) | 38 | troop | 22 / 0 | c_troop.col | blocked-jnt2 |
| snip0 | 6 / 6 | 30 | Lerajie (CONFIRMED) | 32 | snip0 | 31 / 20 | c_snip0.col | baked |
| DLL_PSgaibon | 7 / 10 | - | no row | - | 01/dll_psgaibon/gyaibo | 52 / 11 | c_gyaibo.col | baked |
| ya_skl | 3 / 0 | 2 | Skeleton (CONFIRMED) | 12 | ya_skl | 32 / 6 | c_ya_skl.col | baked |
| DLL_PSberrigan | 9 / 12 | - | no row | - | 01/dll_psberrigan/beriga | 49 / 17 | c_beriga.col | baked |
| boosk | 7 / 7 | 9 | Spittle Bone (CONFIRMED) | 10 | boosk | 78 / 8 | c_boosk.col | baked |
| zombi | 2 zones | 0 | Zombie (CONFIRMED) | 8 | zombi | 17 / 3 | c_zombi.col | baked |
| evil | 0 / 1 | 43 | Malachi (LIKELY) | 99 | evil | 58 / 10 | c_evil.col | baked |

## Stage 00_10 (DLC, package 04 (Origins))

|---|---|---|---|---|---|---|---|---|
| DLL_FcDracula | 1 / 1 | - | no row | - | 02/dll_fcdracula/fcdracula | 14 / 12 | c_FCdracula.col | baked |
| DLL_FcDraPet | 1 / 1 | - | no row | - | - | - | - | blocked-no-set |
| DLL_FCbonep | 9 / 9 | - | no row | - | 02/dll_fcbonep/fcbonep | 3 / 3 | c_FCbonep.col | baked |
| DLL_FCskl | 15 / 15 | - | no row | - | 02/dll_fcskl/fcskl | 8 / 8 | c_FCskl.col | baked |
| DLL_FCpanther | 3 / 3 | - | no row | - | 02/dll_fcpanther/fcpanther | 4 / 3 | c_FCpanther.col | baked |
| DLL_FCbat | 9 / 9 | - | no row | - | 02/dll_fcbat/fcbat | 4 / 2 | c_FCbat.col | baked |
| DLL_FCbigbat | 6 / 6 | - | no row | - | 02/dll_fcbigbat/fcbigbat | 4 / 3 | c_FCbigbat.col | baked |
| DLL_FClance | 6 / 6 | - | no row | - | - | - | - | blocked-no-set |
| DLL_FcGuillotine | 3 / 3 | - | no row | - | 02/dll_fcgilo/fcgilo | 8 / 6 | c_FCgilo.col | baked (set INFERRED) |
| DLL_FCmedusa | 1 / 1 | - | no row | - | 02/dll_fcmedusa/fcmedusa | 5 / 3 | c_FCmedusa.col | baked |
| DLL_FCnomi | 25 / 25 | - | no row | - | 02/dll_fcnomi/fcnomi | 4 / 4 | c_FCnomi.col | baked |
| DLL_FCcrow | 12 / 12 | - | no row | - | 02/dll_fccrow/fccrow | 4 / 2 | c_FCcrow.col | baked |
| DLL_FCmummy | 2 / 2 | - | no row | - | 02/dll_fcmummy/fcmummy | 8 / 4 | c_FCmummy.col | baked |
| DLL_FCaltair | 14 / 14 | - | no row | - | - | - | - | blocked-no-set |
| DLL_FCwhitedra | 3 / 3 | - | no row | - | 02/dll_fcwhitedra/fcwhitedra | 4 / 5 | c_FCwhitedra.col | baked |
| DLL_FCfranc | 1 / 1 | - | no row | - | 02/dll_fcfranc/fcfranc | 4 / 3 | c_FCfranc.col | baked |
| DLL_FCaxe | 9 / 9 | - | no row | - | 02/dll_fcarmor/fcarmor | 7 / 4 | c_FCarmor.col | baked (set INFERRED) |
| DLL_FCdeath | 1 / 1 | - | no row | - | 02/dll_fcdeath/fcdeath | 2 / 2 | c_FCdeath.col | baked |
| DLL_FCzombi | 2 zones | - | no row | - | 02/dll_fczombi/fczombi | 2 / 1 | c_FCzonbi.col | baked |
| DLL_FCghost | 4 zones | - | no row | - | 02/dll_fcghost/fcghost | 2 / 1 | c_FCghost.col | baked |
| DLL_FCmeduhead | 8 zones | - | no row | - | 02/dll_fcmeduhead/fcmeduhead | 2 / 1 | c_FCmeduhead.col | baked |
| DLL_FCfishman | 6 zones | - | no row | - | 02/dll_fcfishman/fcfishman | 5 / 5 | c_FCfishman.col | baked |
| DLL_FCredskl | 20 zones | - | no row | - | 02/dll_fcskl/fcskl | 8 / 8 | c_FCskl.col | baked (set INFERRED) |

## Stage 00_11 (DLC, package 07 (Legend of Fuma))

|---|---|---|---|---|---|---|---|---|
| DLL_Ryukotsu | 1 / 1 | - | no row | - | 03/dll_ryukotsu/ryukotsu | 91 / 15 | c_ryukotsu.col | baked |
| DLL_FuDokugan | 1 / 1 | - | no row | - | 03/dll_dokugan/dokugan | 6 / 4 | c_dokugan.col | baked (set INFERRED) |
| DLL_FuKyokotsu | 1 / 1 | - | no row | - | 03/dll_kyokotsu/kyokotsu | 11 / 3 | c_kyokotsu.col | baked (set INFERRED) |
| DLL_FuRyukibi | 1 / 1 | - | no row | - | 03/dll_ryukibi/ryukibi | 11 / 6 | c_ryukibi.col | baked (set INFERRED) |
| DLL_FuFugubara | 18 / 18 | - | no row | - | 03/dll_fuguba/fuguba | 5 / 2 | c_fuguba.col | baked (set INFERRED) |
| DLL_FuHannya | 16 / 16 | - | no row | - | 03/dll_hannya/hannya | 4 / 2 | c_hannya.col | baked (set INFERRED) |
| DLL_FuKetsugan | 6 / 6 | - | no row | - | 03/dll_ketsugan/ketsugan | 12 / 5 | c_ketsugan.col | baked (set INFERRED) |
| DLL_FuSimon | 12 / 12 | - | no row | - | 03/dll_sklsimon/sklsimon | 5 / 2 | c_sklsimon.col | baked (set INFERRED) |
| DLL_FuHisyouka | 11 / 11 | - | no row | - | 03/dll_hisyouka/hisyouka | 2 / 2 | c_hisyouka.col | baked (set INFERRED) |
| DLL_FuHiguruma | 4 / 4 | - | no row | - | 03/dll_higuru/higuru | 2 / 1 | c_higuru.col | baked (set INFERRED) |
| DLL_FuHbsr | 11 / 11 | - | no row | - | 03/dll_hibashira/hibashira | 17 / 3 | c_hibashira.col | baked (set INFERRED) |

## Findings for stages 00_02 .. 00_11
- **Chapters 3-6 (00_02, 00_05, 00_07, 00_08): every sprite set is baked.** Only `troop` (Gurkha Master, 00_05 / 00_07 / 00_08) and `final` (Final Guard, 00_08) are jnt2 (skeleton, no OPD anims); `troop` is drawn by JntPlayer since 2026-10-30 (enemies/troop.md; the audit tool still prints blocked-jnt2), `final` not built. Enemies not in chapter 2: last (Menace boss, 00_02), minoHD, cyupa, eye, nirus, frdm, and the other new classes listed in the master table.
- **DLC enemies were not baked at all before this audit.** They are `DLL_*` classes with their own sprite folders inside the DLC packages (`data/enemy/DLL_*/p_*.opd`) and no row in the base EnemyParam. New: `rebuild_assets.mjs` step 5g bakes all 41 of them (0 issues). EnemyParamNN.dat / enemyNN_def.dat of the packages are extracted but not decoded (their layout is unverified, DLC.md), so DLC classes have no HP/name here.
- Class -> DLL folder is an exact name match except the Fuma classes (`DLL_FuHannya` -> `hannya`, `DLL_FuSimon` -> `sklsimon`, `DLL_FuHbsr` -> `hibashira`, ...), `DLL_FcGuillotine` -> `FCgilo`, `DLL_FCaxe` -> `FCarmor` and `DLL_FCredskl` -> `FCskl` (a red recolour, palette choice open). All of those are INFERRED from the names (alias table in `enemy_audit.mjs`) until the class constructors are read in the exe.
- Still without a sprite set (blocked-no-set): `syoku` (chapter 2 and 00_09), `DLL_FcDraPet` (probably a part inside `FCdracula`), `DLL_FClance` and `DLL_FCaltair` (no folder of that name; maybe `DLL_FCcommon` or `FCarmor`). DLL folders no class was matched to: `FCcommon`, `DLL_fumacom`, `DLL_mbossoul`.
- Boss sets baked in the DLC packages: `DLL_region` (Legion, package 02), `DLL_PsBeel`, `DLL_FcDracula`, `DLL_FCdeath`, `DLL_FCmedusa`, `DLL_FCfranc` etc. (they appear as placed classes above).

# Master table: every enemy class placed in any stage (audit 2026-10-28)

Re-check any row: `tools_ext/node-v22.11.0-win-x64/node.exe tools/enemy_audit.mjs <first stage>` (file path `tools_ext/node-v22.11.0-win-x64/node.exe`). Status values as above; jnt2 / 3D: no class is 3D-model-only (no `.model` files in the data).

| class | row | name | sprite set | frames / anims | first stage | status |
|---|---|---|---|---|---|---|
| DLL_FCaltair | - | no row | - | - | 00_10 | blocked-no-set |
| DLL_FCaxe | - | no row | 02/dll_fcarmor/fcarmor | 7 / 4 | 00_10 | baked (set INFERRED) |
| DLL_FCbat | - | no row | 02/dll_fcbat/fcbat | 4 / 2 | 00_10 | baked |
| DLL_FCbigbat | - | no row | 02/dll_fcbigbat/fcbigbat | 4 / 3 | 00_10 | baked |
| DLL_FCbonep | - | no row | 02/dll_fcbonep/fcbonep | 3 / 3 | 00_10 | baked |
| DLL_FCcrow | - | no row | 02/dll_fccrow/fccrow | 4 / 2 | 00_10 | baked |
| DLL_FCdeath | - | no row | 02/dll_fcdeath/fcdeath | 2 / 2 | 00_10 | baked |
| DLL_FCfishman | - | no row | 02/dll_fcfishman/fcfishman | 5 / 5 | 00_10 | baked |
| DLL_FCfranc | - | no row | 02/dll_fcfranc/fcfranc | 4 / 3 | 00_10 | baked |
| DLL_FCghost | - | no row | 02/dll_fcghost/fcghost | 2 / 1 | 00_10 | baked |
| DLL_FClance | - | no row | - | - | 00_10 | blocked-no-set |
| DLL_FCmeduhead | - | no row | 02/dll_fcmeduhead/fcmeduhead | 2 / 1 | 00_10 | baked |
| DLL_FCmedusa | - | no row | 02/dll_fcmedusa/fcmedusa | 5 / 3 | 00_10 | baked |
| DLL_FCmummy | - | no row | 02/dll_fcmummy/fcmummy | 8 / 4 | 00_10 | baked |
| DLL_FCnomi | - | no row | 02/dll_fcnomi/fcnomi | 4 / 4 | 00_10 | baked |
| DLL_FCpanther | - | no row | 02/dll_fcpanther/fcpanther | 4 / 3 | 00_10 | baked |
| DLL_FCredskl | - | no row | 02/dll_fcskl/fcskl | 8 / 8 | 00_10 | baked (set INFERRED) |
| DLL_FCskl | - | no row | 02/dll_fcskl/fcskl | 8 / 8 | 00_10 | baked |
| DLL_FCwhitedra | - | no row | 02/dll_fcwhitedra/fcwhitedra | 4 / 5 | 00_10 | baked |
| DLL_FCzombi | - | no row | 02/dll_fczombi/fczombi | 2 / 1 | 00_10 | baked |
| DLL_FcDraPet | - | no row | - | - | 00_10 | blocked-no-set |
| DLL_FcDracula | - | no row | 02/dll_fcdracula/fcdracula | 14 / 12 | 00_10 | baked |
| DLL_FcGuillotine | - | no row | 02/dll_fcgilo/fcgilo | 8 / 6 | 00_10 | baked (set INFERRED) |
| DLL_FuDokugan | - | no row | 03/dll_dokugan/dokugan | 6 / 4 | 00_11 | baked (set INFERRED) |
| DLL_FuFugubara | - | no row | 03/dll_fuguba/fuguba | 5 / 2 | 00_11 | baked (set INFERRED) |
| DLL_FuHannya | - | no row | 03/dll_hannya/hannya | 4 / 2 | 00_11 | baked (set INFERRED) |
| DLL_FuHbsr | - | no row | 03/dll_hibashira/hibashira | 17 / 3 | 00_11 | baked (set INFERRED) |
| DLL_FuHiguruma | - | no row | 03/dll_higuru/higuru | 2 / 1 | 00_11 | baked (set INFERRED) |
| DLL_FuHisyouka | - | no row | 03/dll_hisyouka/hisyouka | 2 / 2 | 00_11 | baked (set INFERRED) |
| DLL_FuKetsugan | - | no row | 03/dll_ketsugan/ketsugan | 12 / 5 | 00_11 | baked (set INFERRED) |
| DLL_FuKyokotsu | - | no row | 03/dll_kyokotsu/kyokotsu | 11 / 3 | 00_11 | baked (set INFERRED) |
| DLL_FuRyukibi | - | no row | 03/dll_ryukibi/ryukibi | 11 / 6 | 00_11 | baked (set INFERRED) |
| DLL_FuSimon | - | no row | 03/dll_sklsimon/sklsimon | 5 / 2 | 00_11 | baked (set INFERRED) |
| DLL_PSanfauglir | - | no row | 01/dll_psanfauglir/fenrai | 63 / 12 | 00_09 | baked |
| DLL_PSberrigan | - | no row | 01/dll_psberrigan/beriga | 49 / 17 | 00_09 | baked |
| DLL_PSfishh | - | no row | 04/dll_psfishh/fmhb | 33 / 6 | 00_03 | baked |
| DLL_PSgaibon | - | no row | 01/dll_psgaibon/gyaibo | 52 / 11 | 00_09 | baked |
| DLL_PSkillerf | - | no row | 04/dll_pskillerf/uo | 15 / 3 | 00_03 | baked |
| DLL_PSukobach | - | no row | 04/dll_psukobach/ukback | 29 / 4 | 00_03 | baked |
| DLL_PsBeel | - | no row | 01/dll_psbeel/bel | 36 / 7 | 00_09 | baked |
| DLL_Region | - | no row | 04/dll_region/region | 126 / 11 | 00_03 | baked |
| DLL_Ryukotsu | - | no row | 03/dll_ryukotsu/ryukotsu | 91 / 15 | 00_11 | baked |
| YA_SK7 | 40 | Nova Skeleton (LIKELY) | ya_sk7 | 37 / 5 | 00_07 | baked |
| amala | 6 | Amalaric Sniper (CONFIRMED) | amala | 65 / 7 | 00_00 | baked |
| armc02 | 1 | Bat (CONFIRMED) | armc02 | 12 / 3 | 00_00 | baked |
| asyu | - | no row | boss_asyu | 257 / 60 | 00_04 | baked |
| axe_am | 4 | Axe Knight (CONFIRMED) | axe_am | 41 / 12 | 00_00 | baked |
| boosk | 9 | Spittle Bone (CONFIRMED) | boosk | 78 / 8 | 00_00 | baked |
| brau | 48 | Brauner (CONFIRMED) | brau00 | 218 / 42 | 00_05 | baked |
| buer | 29 | Buer (CONFIRMED) | buer | 23 / 4 | 00_07 | baked |
| cyupa | 24 | Cave Troll (CONFIRMED) | cyupa | 36 / 8 | 00_02 | baked |
| death | 49 | Death (CONFIRMED) | boss_sgami00 | 112 / 36 | 00_07 | baked |
| disk00 | 36 | Disc Armor (CONFIRMED) | disk00 | 28 / 7 | 00_01 | baked |
| dula00 | 33 | Dullahan (CONFIRMED) | dula00 | 105 / 26 | 00_05 | baked |
| ent | 15 | Treant (CONFIRMED) | ent00 | 16 / 0 | 00_01 | blocked-jnt2 |
| evil | 43 | Malachi (LIKELY) | evil | 58 / 10 | 00_07 | baked |
| eye | 5 | Peeping Eye (CONFIRMED) | eye | 18 / 5 | 00_00 | baked |
| fafni | 45 | Gergoth (CONFIRMED) | boss_fafni_00 | 63 / 3 | 00_00 | baked |
| final | 44 | Final Guard (CONFIRMED) | final00 | 21 / 0 | 00_08 | blocked-jnt2 |
| fm68 | 8 | Merman (CONFIRMED) | fm68 | 28 / 7 | 00_00 | baked |
| frank | 32 | The Creature (CONFIRMED) | frank | 96 / 26 | 00_05 | baked |
| frdm | 28 | Fire Demon (CONFIRMED) | frdm00 | 33 / 2 | 00_02 | baked |
| fu_he | 18 | Ectoplasm (LIKELY) | fu_he | 45 / 8 | 00_01 | baked |
| fu_sg | 35 | Skeleton Gunman (CONFIRMED) | fu_sg | 30 / 6 | 00_07 | baked |
| grasha | 23 | Glasya Labolas (CONFIRMED) | grasha | 78 / 22 | 00_01 | baked |
| halfh | 39 | Dead Warrior (CONFIRMED) | halfh | 30 / 3 | 00_07 | baked |
| harpy | 34 | Harpy (CONFIRMED) | harpy | 26 / 9 | 00_07 | baked |
| honeb | 10 | Bone Pillar (CONFIRMED) | honeb | 22 / 6 | 00_00 | baked |
| imp | 19 | Imp (CONFIRMED) | imp | 18 / 2 | 00_01 | baked |
| last | 47 | Menace (CONFIRMED) | last | 46 / 16 | 00_02 | baked |
| majo | 26 | Witch (CONFIRMED) | majo | 34 / 4 | 00_05 | baked |
| matan0 | 14 | Moldy Corpse (CONFIRMED) | matan0 | 57 / 12 | 00_01 | baked |
| maze | 21 | Aliorumnas (LIKELY) | maze | 72 / 9 | 00_01 | baked |
| medusa | 25 | Medusa Head (CONFIRMED) | medusa | 4 / 2 | 00_07 | baked |
| minoHD | 11 | Minotaur (CONFIRMED) | mino_hd | 93 / 21 | 00_00 | baked |
| mum | - | no row | mum | 36 / 10 | 00_04 | baked |
| nirus | 7 | Fleaman (LIKELY) | nirus | 21 / 1 | 00_00 | baked |
| oferia | 17 | Frozen Shade (CONFIRMED) | oferia | 34 / 6 | 00_01 | baked |
| pros | 16 | Persephone (CONFIRMED) | pros | 88 / 21 | 00_01 | baked |
| puppet | 46 | Puppet Master (CONFIRMED) | boss_puppet | 65 / 16 | 00_01 | baked |
| sakyu | 27 | Succubus (CONFIRMED) | sakyu | 98 / 12 | 00_01 | baked |
| sedm | 37 | Sea Demon (CONFIRMED) | sedm00 | 43 / 3 | 00_01 | baked |
| sf_bor | 3 | Ghost (LIKELY) | sf_bor | 8 / 2 | 00_00 | baked |
| sf_une | 12 | Une (CONFIRMED) | sf_une | 28 / 7 | 00_01 | baked |
| snip0 | 30 | Lerajie (CONFIRMED) | snip0 | 31 / 20 | 00_05 | baked |
| spec00 | 42 | Specter (CONFIRMED) | spec00 | 35 / 5 | 00_08 | baked |
| succ | 22 | Yorick (CONFIRMED) | succ | 23 / 3 | 00_01 | baked |
| syoku | 13 | null (unknown) | - | - | 00_01 | blocked-no-set |
| thdm | 41 | Thunder Demon (CONFIRMED) | thdm00 | 36 / 3 | 00_08 | baked |
| troop | 31 | Gurkha Master (CONFIRMED) | troop | 22 / 0 | 00_00 | blocked-jnt2 |
| wdrag | 20 | White Dragon (CONFIRMED) | wdrag | 10 / 2 | 00_01 | baked |
| x1dr00 | 50 | Dracula (CONFIRMED) | boss_x1dr00 | 93 / 14 | 00_08 | baked |
| ya_skl | 2 | Skeleton (CONFIRMED) | ya_skl | 32 / 6 | 00_00 | baked |
| zombi | 0 | Zombie (CONFIRMED) | zombi | 17 / 3 | 00_00 | baked |
