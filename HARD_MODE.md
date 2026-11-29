# Hard mode

Audit and build record (2026-11-13, Sonnet, no exe RE); exe RE of every Hard reader in section 5 (2026-11-13, Opus), fix list in section 6. Tags as in METHOD.md. Unfinished work: roadmap M4/11.

## 1. How the exe picks Hard

- Hard = save byte `0x82223348 + 0xfc4` (CONFIRMED: the stage-setup getter and every class read below; the Gergoth ctor scan showed it is the difficulty). The solo chapter start copies the lobby difficulty into it (FACTS "Chapter unlock"); online the team record carries it (COOP.md).
- **Hard is a separate set.dat file, not an index**: getter `0x82594ca8` picks loaded file slot `1 + (0xfc4 != 0)`; the stage loader requests `_set.dat` and `_set_hard.dat` (`survival_set(_hard).dat` in Survival) (STAGES.md, CONFIRMED). The Hard file has its own start points (identical in the data), enemy list, object list (params) and six stat floats.
- Enemy stat setup `0x82240538` reads the floats `[0..2]` (normal) or `[3..5]` (boss flag `+0xec`) of the loaded file and, when `0xfc4` is set, raises EnemyParam rec+12 to >= 15 first (COMBAT.md, CONFIRMED code; field = ATK INFERRED).
- Per-class Hard reads (`0xfc4` / `vt+0x40`) are listed in section 3.

## 2. Data: what the Hard files change (decoded, `assets/json/stage/stage*_set_hard.json`, compared with the normal file by name + position)

| Stage | Floats normal -> Hard (HP/ATK/DEF; boss) | Enemy list | Object list |
|---|---|---|---|
| 00_00 | 1,1,1; 1,1,1 -> 4,4,1; 2.75,4,2 | axe_am 22 -> 18, troop 0 -> 4; honeb param 2 -> 3 (x4) | treasureBox 13 params, furiko 4 (swing), rotateNeedle 2, gear0 1 |
| 00_01 | 1.25,1.25,1; 1,1,1 -> 4,4,1; 2.5,3,2 | sedm +2, disk00 +1, troop +2, oferia 4 -> 3, axe_am 5 -> 2; maze param 16 -> 273 (x3) | treasureBox 22, turnFloor 8 (speed param) |
| 00_02 | 1.5,1.5,1; 1,1,1 -> 4.25,4.25,1; 2.5,2.5,2 | same | treasureBox 12, hammer 1 (param 127 -> 255) |
| 00_03 | 2.5,2.5,1; 1,1,1 -> 5.5,4.5,1.25; 2,2,2 | troop +1, YA_SK7 +1, DLL_PSukobach +2, cyupa +1 | treasureBox 19, candle/candleDlc, opdObject 24, switch, shutterV, attackBreakWall, moveFloor |
| 00_04 | 2,2,1 -> 4.5,4.5,1; boss 2,2,2 | troop +4, axe_am 6 -> 2 | treasureBox 21, footSwitch 15, guillotine 3, ceilingGuillotine 6, Rock 5, ceilingPocky 3 |
| 00_05 | 1.75,1.75,1 -> 4.25,4.25,1; boss 2.25,2.5,2 | maze param 256 -> 16 (x4) | treasureBox 17 |
| 00_07 | 2,2,1 -> 4.5,4.5,1; boss 2,2.5,2 | maze param 257 -> 256 (x3) | gear0 15, furiko 4, guillotine 4, firePillar 4, treasureBox 14 |
| 00_08 | 2,2,1 -> 4.5,4.5,1; boss 2,2,2 (Dracula forms x2 / x2 / x2) | same | treasureBox 14 |
| 00_09 | 2.5,2.5,1 -> 5.5,4.5,1.25; boss 2,2,2 | evil +1, ya_skl 3 -> 0, YA_SK7 +3, DLL_PSgaibon +3, DLL_PSberrigan +3, boosk param 4096/0 -> 8194, DLL_PsBeel param 0x140c0004 -> 0x14180004 | treasureBox 19, footBreakFloor 16, firePillar +1, candle, guillotine 6, ... |
| 00_10 | 2,2,1 -> 4,4,2; boss 2,2,2 | DLL_FcGuillotine param (130/0/1 -> 178/240/241) | treasureBox 18 (types 4 / 5 with weighted pairs), moveFloor 1 |
| 00_11 | 2,2,1 -> 4,4,2; boss 2,2,2 | DLL_FuHbsr param (1315 -> 1059) | treasureBox 19, moveFloor 7 |
| survival | Hard file: Gergoth x10 stats, 6 spawners | - | - (Survival not built) |

The normal floats of Normal mode (ch.2 1.25 .. ch.6 2.5) apply to every non-boss enemy there too; **before 2026-11-13 Godot applied only the boss floats** (see section 4).

## 3. Behaviour table

Status: **built** = a Godot function reads it, **data** = comes through the Hard file / params, **not built**, **unknown**.

| # | Hard behaviour | Source / tag | Godot status |
|---|---|---|---|
| 1 | Hard set.dat file (enemy + object lists, params, floats) | `0x82594ca8`, STAGES.md; CONFIRMED | **built 2026-11-13**: `StageObjects.load_data(id, hard)` loads `stageNN_set_hard.json` (emitted by `tools/rebuild_assets.mjs`); main.gd / StageLoader pass `hard`; no Hard file (DLC stage) -> normal file |
| 2 | Normal floats `[0..2]` for non-boss enemies (Normal ch.2-6 1.25..2.5, Hard 4..5.5) | `0x82240538`, `0x825928d0`; CONFIRMED | **built 2026-11-13**: `StageObjects.normal_stat_floats()` -> `EnemyBase.stat_f` for zone enemies, static enemies, Bone Pillar skulls |
| 3 | Boss floats `[3..5]` (Hard 2..2.75 / 2.5..4 / 2) for boss-flag enemies; Dracula forms | `0x82240538`; CONFIRMED | built (`boss_stat_floats`, Dracula copies `stat_f` to the forms, Menace copies it to bombs if boss-flagged) |
| 4 | EnemyParam rec+12 raised to >= 15 on Hard | COMBAT.md; CONFIRMED code, ATK meaning INFERRED | **built 2026-11-13**: `CvDamage.enemy_stats(..., hard)` |
| 5 | Subweapon level gain F0 = stage float 0 (Hard 4..4.5) | FACTS 155; CONFIRMED | built through data: `BelmontSubweapons.stage_float()` reads `stage.data.statScale`, now the Hard file |
| 6 | Treasure box tables, candle / opdObject / furiko / turnFloor / hammer / guillotine params, maze / boosk / PsBeel / FcGuillotine / FuHbsr params | Hard set params; CONFIRMED data | data: placement code reads params generically (chest groups p2 / p3 / pairs). Whether every Hard param value is interpreted right is unknown per class: see RE 3 |
| 7 | Gergoth: leg armour 0.3 x max HP (else 0.1), lash squat 1 s (else 3 s), slide 288 (else 240) | `0x8228ef88`, `0x822972bc`, `0x82297da8`; CONFIRMED | built (`enemy_gergoth.gd`) |
| 8 | Puppet Master doll hit counter 3 -> 5 | `0x822b3218`; CONFIRMED | built (`enemy_puppet.gd`) |
| 9 | Dracula: three forms x2 stats (00_08 boss floats), form-3 / thor branches | x1dr00.md, DRA3.md; CONFIRMED | built (dracula_form1/2/3, thor) |
| 10 | Death: picker n = 6, stream 0.06 s, scythe 0.06 s, toss x 0.8, state 7 wait 0 | death.md; CONFIRMED | built (`enemy_death.gd`, death_ghost.gd) |
| 11 | Menace: weak-part multipliers x2 / x1.5 / x1.5; bombs HP 20 (else 1), speed cap 75, turn drag 0.9 | last.md, LastBomb.md; CONFIRMED | built (`WEAK_MULT_HARD`, `enemy_last_bomb.gd`) |
| 12 | Brauner / Final Guard Hard branches | brau.md; CONFIRMED | built (`enemy_brauner.gd`, `brauner_shot.gd`) |
| 13 | Astarte: charm hearts 13 + 7 (else 7 + 3) | asyu.md; CONFIRMED | built (`enemy_asyu.gd`) |
| 14 | Regular enemies: Bat (armc02), Axe Knight counter rand(1,4), Fleaman / Nirus jump table, Bone Pillar (honeb 1.5-1.9 s), Cave Troll, Fire / Thunder Demon hover 1.5, Sea Demon 1.5, Ghost (sf_bor speed 30), Skeleton (ya_skl 1.0 s), Zombie 45 + anim 1.5, Yorick | the enemy docs; CONFIRMED | built (each class has an `is_hard` branch and test) |
| 15 | All DLL enemies (Fc*, Fu*, Ps*, Region, Ryukotsu): speeds, waits, shot spreads, ATK 25 / 50 % | DLC_ENEMIES.md and `enemies/DLL_*.md`; CONFIRMED | built (every `enemy_dll_*.gd` has the branch) |
| 16 | Iron maiden release damage max HP + 0.5 (Normal 0.4 x) | `0x82395020`; CONFIRMED | built (`gimmick_iron_maiden.gd`) |
| 17 | Hard unlock after chapter 6 Normal clear; LB / RB switch; per-difficulty clear / score / time records | FACTS; CONFIRMED | built (`SaveData.hard_unlocked`, `record_result`, solo lobby, `sel_hard`; online `net.settings.hard`) |
| 18 | Team Hard rule at Finalize (Hard kept down to Hard ch 1, then Normal from ch 6 down) and client Hard = team Hard and own unlock | section 5 RE 6; CONFIRMED | built 2026-11-13 (H1 `NetSession.finalize_choice`, H2 `NetSession.stage_hard`; `tests/net/hard_rule_test.gd`) |
| 19 | Survival Hard file (Gergoth x10, 6 spawners) | FACTS 587; CONFIRMED | not built (Survival is its own task) |
| 20 | DRA3 death achievement 6 / Hard 12 | FACTS 1020 | skipped on purpose (DECISIONS: no achievements) |
| 21 | Mjollnir "from Gergoth" on Hard = a weighted pair in the 00_00 Hard boss chest (weapon 60 = item 111, weight 30) | section 5 RE 2; CONFIRMED data | built through data (`gimmick_chest.gd` pairs, Hard file) |
| 22 | Other reads of `0xfc4` (player damage, drops, scores, HUD, lobby, net) | section 5 RE 1; CONFIRMED | team rule built (H1 / H2); union damage x2 (H3) waits for its class; the petrify child (H4) built 2026-11-14 |

## 4. Audit findings (2026-11-13)

1. The Hard flag already reached every enemy (`setup(..., is_hard)`), so the per-class branches worked, but **the Hard set file was never loaded**: Hard played the Normal enemy list, params and chest tables.
2. **Non-boss floats were never applied** (only `statScale.boss`), in Normal ch.2-6 and in Hard. Both are now applied. Normal chapter 2+ enemies now have the exe's HP / ATK (x1.25 .. x2.5); anything tuned before against the unscaled values may feel stronger than before.
3. The rec+12 >= 15 rule was missing.
4. Tests: `tests/stage/hard_mode_test.gd` (file, floats, rec+12 rule, built through `StageObjects` for Normal and Hard). `dracula_pass4_test` loads the Hard file for its Hard floats.

## 5. Exe RE (2026-11-13, Opus; roadmap M4/11 RE 1..7)

Method: every `lbz/stb/lwz/lfs ... 0xfc4(rN)` word in the patched `default.xex` .text (`tools/ghidra/scan.py`, 91 words: 75 `lbz`, 13 `stb`, 3 float words outside any .pdata function = not the save field), each mapped to its .pdata function and checked for a preceding `bl 0x82223348` (the save singleton getter), cross-checked with every `+ 0xfc4)` in `re/xe_decompiled.c` (63 functions; the scan adds 4 the decompile does not show: `0x82297470` Gergoth slide, `0x822f32d8` Axe Knight, `0x8233e558` Fleaman, `0x824a3fb8` Brauner curse shot). The player DLLs (`re/dll*_decompiled.c`) contain no `0xfc4`. No other getter wraps the byte except the set.dat slot picker `0x82594ca8`. CONFIRMED.

**RE 1: every reader of the Hard byte (67 functions).**

| Area | Function(s) | What Hard does | Status |
|---|---|---|---|
| Save / menu reset | `0x822233d8` (save init), `0x8240b550` (page teardown, with chapter `+0xfc3`), `0x824802f8` (title return) | write 0 | built (SaveData default) |
| Solo / host chapter start | `0x824073a0`, `0x8240b700` (Finalize), `0x82414908` (Select a Chapter: LB / RB page `+0x60`), `0x82414380` (page open: `+0x60` = Hard) | write: Hard = lobby difficulty | built (solo `sel_hard`; team rule H1 built) |
| Team create | `0x8240fa38` (create page, state 1) | write 0 before the session record is built (the team record `+0x931` carries the difficulty) | built (net settings default Normal) |
| Net packets | `0x82477d00` / `0x82478148` (out: session `+0x655` / `+0x685` = Hard), `0x82478540` / `0x82478148` (in: Hard = that byte) | copy | built in our own net protocol (`settings.hard`) |
| Net join / settings | `0x8247ca48` (join reply: Hard = byte bit 7), `0x8247cb18` (message 0: Hard = packet bit 7 **and** own "chapter 6 Normal cleared" `0x822251e0(save+0x1018, 6, 0, 0)`; message 5: Hard = (`+0x931` == 2) **and** own unlock) | write | built (H2) |
| Set data | `0x82594ca8` | file slot 1 + Hard (slot 3 when stage `+0x68`; the only caller `0x8247a178` passes 0 and no slot-3 file is ever loaded: dead) | built |
| Enemy stats | `0x82240538` | rec+12 raised to >= 15 | built |
| DLL enemies | `0x822510c8` (wrapper Load) | DLL `vt+0x3c(obj, Hard)` | built (every `enemy_dll_*`) |
| Enemy classes | Gergoth `0x8228ed28` `0x82297128` `0x82297470`; Puppet `0x822ad480` (crawl dolls 1 / 2), `0x822af728`, `0x822b3218`; Menace `0x822a9e10`, LastBomb `0x8229ddb0` `0x822d7050`; Death `0x822bc260` `0x822bd880` `0x822bebb0` `0x822c01f8` `0x822c3198` `0x824ad6b0`; Brauner `0x82269cc0` `0x8226b498` `0x8226e130` `0x824a3fb8` `0x824a7160`; Dracula `0x82275060` (form 1), `0x8227dcc0` (form 2), `0x82286fb8` `0x82287720` (DRA3); Astarte `0x824fb160`; Bat `0x822c85c0`; Axe Knight `0x822f28d8` `0x822f32d8`; Fleaman `0x8233e558`; Cave Troll `0x822fda28` `0x822fe178`; Fire / Sea / Thunder Demon `0x8231c1e8` / `0x8234d390` / `0x8235ed88`; Bone Pillar `0x82326ff8`; Ghost `0x82352ae8`; Skeleton `0x8236e140`; Zombie `0x8236e9e0` | as in section 3 rows 7..15 and the enemy docs | built |
| Brauner petrify child | `0x824a9568` (update of class `0x824a90f8`, vtable `0x821eaba8`, 0x200 B, up to 6 made by the petrify shot's vt+0x64 `0x824a85e0`; flags `+0xb0 \|= 0x8008`) | vertical speed `+0x1ac` (accel `+0x1b4`) clamped to +-120 px/s (`0x821c3110`), **+-150 on Hard** (`0x821c4468`); SE 0x13f at its start | not built (class unbuilt): H4 |
| Iron maiden | `0x823944b8` | release damage max HP + 0.5 (else 0.4 x max HP + 0.5) | built |
| DRA3 death | `0x82285218` | achievement 12 (else 6) | skipped (DECISIONS) |
| **Union (Dual Crush) damage** | `0x82533878` category 9, player owner | base x **2** on Hard (`0x821d8f38`), before the INT term (formula in COOP.md "Dual Crush") | not built (Dual Crush is last): H3 |
| Results / records | `0x82479998` | per-difficulty cleared flag, best time, high score (FACTS "Records per chapter") | built |
| Leaderboards | `0x8241fcf8`, `0x82420590`, `0x82420700` | Xbox Live view id `0x824443e0(mode, kind, Hard, chapter)` | not built (no Live) |
| Difficulty text | `0x82406c80`, `0x82408dc0` (team lobby), `0x82422420` (stage loading screen), `0x8243d358` (solo lobby), `0x82415780` (records of the chapter list: score / time at `+ (ch-1)*8 + Hard*4`) | text category 16 index 0x67 "Hard" / 0x68 "Normal" | H9 built (`GameText`): solo / team lobby, online menu, lobby cards, chapter records page, loading page (difficulty line at (826, 492) x 2/3; the other two lines of that block, chapter name and description from the level-record text ids, are not drawn) |

**Nothing else reads the byte**: no player-damage, hit-reaction, EXP, gold, score, drop-roll (`0x82246df0`), rare-drop, soul-drop, chest-roll (`0x823aa6d8`), item, HUD, camera, level-up or time-limit code is Hard-aware. Hard changes those only through the Hard set file (floats, enemy list, object params, chest tables).

**RE 2: Hard drops.** No drop / soul / chest code reads `0xfc4` (RE 1). EnemyParam is one table for both difficulties. Hard drops differ only by the Hard set file's chest data: 00_00 Hard boss chest (type 4 at (3312, 1744)) = groups p2 5 / p3 6 + pairs (cat 13 idx 34, 30), (13, 37, 30), (6, 1, 100), (7, 1, 100), (4, 29, 20), (4, 118, 30), (4, 188, 30), **(3, 60, 30) = weapon row 60 = item 111 "Mjollnjr"**, (7, 1, 100); the Normal boss chest has groups 9 / 301 and (3, 57, 50) Blue Knuckles instead. So the FAQ's "Gergoth drops Mjollnir on Hard" is the boss chest (weight 30 -> 300 of >= 10000 before LCK / ring adjustments). Hard chests also use group id 0 (33 chests of types 4 / 5 with p2 = 0): the pool walk `0x823a9cd0` skips only ids < 0 (`-1 < id`), so group 0 is a real group; `gimmick_chest.gd` does the same (`g < 0` skip). CONFIRMED (code + data).

**RE 3: Hard set params per class.** Every class whose Hard file has a param value that no Normal file has (enemies and objects, all stages):

| Class | Hard-only values | Decode (Godot) | Verdict |
|---|---|---|---|
| DLL_FcGuillotine (00_10) | 178, 240, 241 | variant p & 0xf, speed ((p >> 4) & 0xff) x 0.1 (`enemy_dll_fcguillotine.gd`): (2, 1.1), (0, 1.5), (1, 1.5) | decodes; test H6 |
| DLL_FuHbsr (00_11) | 1059, 197667 | mode 3, orientation 2, wait 4 x 0.1 s, start delay 0 / 3 x 0.1 s (`enemy_dll_fuhbsr.gd`) | decodes; test H6 |
| DLL_PsBeel (00_09) | 0x14180004 | pool fraction 4 / 16, fly byte 0x18 (fly HP 240), power byte 0x14 / 16 (`_apply_param`) | decodes; test H6 |
| boosk (00_09) | 0x2002 (both facings) | crawl 2 x 60 px/s, dormant bits set (`enemy_spittle_bone.gd`) | decodes; test H6 |
| maze (00_05, 00_07) | 16 / 256 with the other facing | nibble flags (`apply_param`) | decodes (values exist in Normal) |
| sf_bor / zombi zones (00_03 / 00_09) | pool 4; pool 8, limit 16 | generic zone fields | decodes |
| furiko (00_00, 00_07) | types 1 / 3 / 4, negative / new amplitude and period floats | `gimmick_pendulum.gd` (type 0..4, f32) | decodes |
| gear0 (00_00, 00_07) | types 0 / 1 / 10 with new (also negative) periods | `gimmick_gear.gd` (types 0..10, f32 period, sign = direction) | decodes |
| rotateNeedle (00_00, 00_07) | period float 6.0 / -10.0 with other arm lists | `gimmick_rotate_needle.gd` | decodes |
| firePillar (00_07, 00_09) | new on / off times, mode 2 / 3 | `gimmick_fire_pillar.gd` | decodes |
| moveFloor (00_07 ..) | new paths / speeds | `gimmick_move_floor.gd` (fields) | decodes |
| treasureBox (all) | new types / groups / pairs, type 6 Mimic | `gimmick_chest.gd` | decodes (RE 2) |
| Rock, ceilingGuillotine, ceilingPocky, guillotine, hammer, turnFloor (00_01 .. 00_09) | Rock p1 30 (Normal 50 / 80); ceilingGuillotine p1 float 0.1 .. 0.4 (Normal 0.3 .. 0.8); ceilingPocky p1 float 0.5 / 0.6 / 1.0 (Normal 1.0 / 1.2 / 1.5); turnFloor 00_01 float 0.1 (Normal 0.2); guillotine new p1 / float values; hammer p0 255 (Normal 127; Init `0x823b9348`: `+0xf4` = p0, 0 -> 1). Meanings (RE 2026-11-13, each class doc step 2): Rock p1 = boulder interval in 0.1 s, ceilingGuillotine / ceilingPocky p1 = wait at the top in s (timer mode), turnFloor p0 = flip delay s, guillotine p4 = swing period s, hammer p0 = gear hits per reset | all six built (gimmick checklist); none of them reads `0xfc4`, the Hard file only feeds other values to the same fields | H7 tested with one Normal and one Hard placement each (`tests/gimmicks/rock_test`, `ceiling_test` (guillotine + pocky), `turn_floor_test`, `hammer_test`, `guillotine_test`) |

**RE 4: Hard-only placements.** troop, sedm, disk00, evil, YA_SK7, DLL_PSgaibon, DLL_PSberrigan, DLL_PSukobach, cyupa are all in `StageObjects.CLASSES` / `STATIC_CLASSES` and pass the mode filter; enemy counts stay far below the 200 cap (max 121). Confirm with a Hard setup of every stage (`skipped` empty for these names): H5.

**RE 5: Survival Hard.** The loader requests `survival_set_hard.dat` into slot 2 and `survival_set.dat` into slot 1 when play mode `+0xfb8` == 2 (`0x82592b18`); the slot picker is the same as for chapters (slot 3 dead, RE 1). Hard therefore means: Gergoth at (3344, 350) with boss floats 10 / 10 / 10 (HP, ATK, DEF; it is boss-flagged), rec+12 >= 15 before the floats, and Gergoth's own Hard branches (leg armour 0.3, lash squat 1 s, slide 288). Finalize allows Hard in Survival only when the team has Hard unlocked (`0x8240b700` Survival branch, H1). No Survival code reads `0xfc4`; no records are kept in Survival (`0x82479998` skips mode 2); leaderboards have no Hard views. For the Survival task (M5).

**RE 6: team Hard rule (`0x8240b700`, Finalize, host).** Team masks (`0x8240cb68`): 32 pointers at session `+0x48`, each to a (Normal, Hard) byte pair, cleared when any member's 64-bit mask lacks bit i (low word Normal, high word Hard). Pair index for chapter c: c - 2 for c = 2..6, c - 1 for c >= 7; **pair 5 (`+0x5c`), Normal byte = "Hard is open" (chapter 1 on Hard)**. Difficulty byte `+0x931`: 1 Normal, 2 Hard. Rule:
- Survival (`+4` == 0): Hard and pair 5 closed -> Normal.
- Co-op: c = `+0x934` (0 -> 1); loop: if c == 1: done if Normal or pair 5 open; else **switch to Normal and set c = 6**, continue; if c >= 2: done if pair(c)[Hard] open, else c -= 1. (c == 0 after the loop -> Normal, c = 1.) Then `+0x931` = Normal / Hard, `+0xd0` = (`+0x931` == 2), chapter id `+0xc8` = `0x825926b0(c)`, save `+0xfc3` = it, and only the host console (`0x82441b00` && `0x82441f48`) writes save `+0xfc4` = `+0xd0`.
So a Hard choice the team cannot play falls to Hard chapters below it while Hard itself is open to all, and only then to **Normal chapter 6 and down**, not to Normal at the same chapter. Clients set their own `+0xfc4` from the settings message and their own unlock (RE 1 net rows). `net/net_session.gd finalize()` keeps the chapter and drops to Normal at once: H1.

**RE 7: stat floats for spawned children.** `0x82240538` has exactly six call sites: the zone pool init `0x822498e8`, the spawner `0x8224c478`, Dracula's Load `0x8225d300` and `0x8225d6a8` (the three forms), the Medusa zone `0x822c69f0` (heads) and the Bone Pillar `0x823287f0` (skulls). The spawner itself is called by the set.dat loader `0x82594d80`, the Skeleton Gunman's param routine `0x822e2198` (its two mates), the chest init `0x823a87a0` (type 6 Mimic) and Menace's bomb spawn `0x8229ddb0` (LastBomb has no EnemyParam record, so `0x82240538` returns at its `record != 0` test: no floats). Everything else (Puppet dolls, Death ghosts / scythes, Brauner shots, DRA3 objects, every DLL child shot) is a shot object and gets no floats (power comes from the owner's ATK). Godot matches: zone enemies (`stage_objects.gd` 670), static enemies incl. Gunman mates and Mimic (824), Bone Pillar skulls (846), Dracula forms (copy of the controller's boss floats). Menace's `b.stat_f = stat_f` only runs for boss-flagged bombs (none): harmless, remove with H10.

## 6. Fix list (Sonnet; from section 5)

- **H1** `net/net_session.gd finalize()`: replace the chapter / Hard lowering with the exe loop of RE 6 (Hard kept while descending; Hard not open at chapter 1 -> Normal from chapter 6 down; `mask_open(team, 1, true)` = pair 5). Survival (when built): Hard only when `mask_open(team, 1, true)`. Test: team masks for (a) Hard ch 4 chosen, everyone Hard-open but one lacks Hard ch 4..2 -> Hard ch 1; (b) Hard ch 3 chosen, one member has no Hard -> Normal, highest Normal chapter <= 6 everyone has (not ch 3 when ch 5 is open); (c) Normal ch 5, one member has ch 3 -> Normal ch 3.
- **H2** `main/main.gd`: a client's stage Hard = `net.settings.hard and SaveData.current().hard_unlocked()` (`0x8247cb18`); the host uses its own setting. Test with a locked save.
- **H3** Dual Crush (when built, last in the work order): union shot damage = o0e, x 2 on Hard, then + (d / 64 + 0.25) x INT with INT = the mean of both players' INT while partnered (COOP.md "Dual Crush"). Roadmap line in M4/11.
- **H4** Brauner petrify child `0x824a90f8`: **built 2026-11-14** (`BraunerStone`, enemies/brau.md "Stage F"): vertical speed clamp 120 px/s, 150 on Hard (`0x824a9568`); launch velocities x 1.5 on Hard (aux `0x82269cc0`).
- **H5** `tests/stage/hard_mode_test.gd`: set up every stage with `hard = true` and assert that `StageObjects.skipped` holds none of troop, sedm, disk00, evil, YA_SK7, DLL_PSgaibon, DLL_PSberrigan, DLL_PSukobach, cyupa, and that the placed enemy count equals the Hard file's (mode filter applied).
- **H6** Param tests with the Hard values: DLL_FcGuillotine 178 / 240 / 241, DLL_FuHbsr 1059 / 197667, DLL_PsBeel 0x14180004, boosk 0x2002 (values in RE 3).
- **H7** (tested 2026-11-14) Rock, ceilingGuillotine, ceilingPocky, guillotine, hammer, turnFloor: all six built; tests with one Normal and one Hard placement each (values in RE 3).
- **H8** Chest test: the 00_00 Hard boss chest pool contains item 111 with weight 300; a Hard type-5 chest with p2 = 0 builds the group-0 pool.
- **H9** (built 2026-11-14) Difficulty labels from text category 16 (0x67 "Hard", 0x68 "Normal") instead of literals (solo lobby, team lobby, loading screen, chapter records).
- **H10** `enemy_menace.gd`: drop the `b.stat_f = stat_f` copy (LastBomb never gets stat floats, RE 7).

**Build status (2026-11-13, Sonnet):** H1, H2, H5, H6, H8, H10 built and tested; H9 built (lobbies, records page, loading page; `tests/ui/game_text_test.gd`); H3 waits for Dual Crush (H4 built 2026-11-14 with the petrify child); H7 tested 2026-11-14 (all six gimmicks are built; Hard values asserted in their tests: Rock interval 3 / 5 s vs 5 / 8 s, turnFloor delay 0.1 vs 0.2 s, hammer 255 vs 127 gear hits, guillotine period 2.5 vs 3.0 s, ceilingGuillotine waits 0.1..0.4 vs 0.3..0.8 s, ceilingPocky 1.0 / 0.6 / 0.5 vs 1.5 / 1.2 / 1.0 s from the set files).
