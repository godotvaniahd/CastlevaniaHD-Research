# DLL_FCmummy (Extra Stage "Origins" mummy) (`DLL_FCmummy`)

DLC enemy class (`DLL_*`), built 2026-11-06 (thrown object built 2026-11-08, step 6) from the DLL `Origins/dll/enemy/DLL_FCmummy.dll` (base `0x88b80000`, PE `_scratch/dllpe/DLL_FCmummy.pe`, decompile `re/dllFCmummy_decompiled.c`, annotated `_scratch/dllann/FCmummy.c`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_FCmummy` in `EnemyParam04.dat` (via `StageObjects._dlc_stats`). In-game name: unknown. Placed by 00_10 (N and H) as 2 `enemies[]` entries. Sprites: `enemies_dlc/02/dll_fcmummy/fcmummy` (own OPD): anim 0 `wait` (1 frame), 1 `walk` (4 steps x 16 ticks), 2 `attack` (8 steps x 5 ticks), 3 `hotai` (frames 6, 7: bandage, probably the thrown object's art, unused by the class itself); death flame = FCcommon anim 4 (`bossfire`). Godot: `godot/enemies/dll_fcmummy/enemy_dll_fcmummy.gd` (`EnemyDllFcMummy`), test `tests/enemies/dll_fcmummy_test.gd`, render `tests/tools/dll_fcmummy_render.gd`.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param unused (`vt+0x10` stores the value into `+0x44dc`, sign flipped for any non-zero: online only); Load / Init read (**gravity: the DLL calls `vt+0x28c` only with 0 in the death entry (line 31; 2026-12-04, Godot misses it: BT-8 (2)), so the host default stays ON while alive** (CORRECTED 2026-11-09: the host default is gravity ON (base ctor `+0x11d = 1`, copied into the DLL by the Init sync-in; DLC_ENEMIES.md "Gravity default and the snap list"); it falls off ledges under the base resolve), probes, event 4 mask `0x24012` = the spawn drop, body rect from frame 0 box 0, dir from the facing vector); the drop's one call (+8 px) is pushed out again by the base resolve when it is placed on the floor row; placed on 00_10 (`STATIC_CLASSES` + `DLC_SPRITES`, probe: 2 placed, not skipped); no sounds
- [x] 3. State machine: states 0..7 read and built (the Update's jump table was lost by the decompile and read from the listing with `ppcd`: `bdzf` chain); every constant from the listing; the online interpolation of state 7 is M5
- [x] 4. Draw: anim 0 / 1 / 2 looped, flip 2 when dir >= 0 (the art faces left), part 1 flame offset (0, -24), no random flame flip; 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 3, depth 10000
- [x] 5. Boxes: hit flags never set by the DLL (wrapper default `0x40000009`), OPD frame boxes of the current frame (the attack anim's frames are the same body box, no separate attack box in the class); the 0.33 s re-hit floor `vt+0x2a4(0.33, 1)` of Load is built (2026-11-09, `min_rehit`)
- [x] 6. Shots: the throw (`0x88b92ab0`, after every attack phase) pushes 1 spec (3 on Hard) of type **0, id 0x4c** with flags `0x4000000a`, word 8 = 1 (the orb role); the object is the shot DLL `dllshotSoulFCmummy` (0, 0x4c) = `DllShotSoulFcMummy` (read 2026-11-08, see "Shots"). Rule 9: BREAKABLE (flags bit 3 + the burst handler bound to the player-attack slot).
- [x] 7. Effects: death = FCcommon anim 4 on part 1 (child node, freed with the owner, tested); no other effect
- [x] 8. Hit and death: `vt+0x7c` -> `+0x44d3` (cleared every Update, **no state change**), `vt+0x80` -> `+0x44d4` -> state 6 from any state; removed at the part 1 anim end (`+0x44d1`)
- [x] 9. Sounds: none (no function of the class calls a sound callback)
- [x] 10. Docs: this file, DLC_ENEMIES.md, FACTS.md; INFERRED items have lines in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fcmummy_render.gd`: both facings, wait, walk, death flame; nothing left after the flame) + effects-free test
- [x] 12. Tests pass (`dll_fcmummy_test.gd`; `dll_*_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; Init rect; **the death entry (Update `0x88b91d48..0x88b91d94`) calls vt+0x28c(0)** (gravity off) and Godot did not lower it: BT-8 (2) built 2026-12-04, `_enter(S_DYING)` calls `set_gravity(false)`, Load comment fixed)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - Bandage orb (shot 0x4c) tile contact: pops at the first solid sample of the move; ~~host life 5 s~~ (refuted 2026-12-11: the spec's 5 is the draw layer, `PS3-dll-ryukotsu-1`; the orb ends by its own 3 s clock); damage = ATK x 1.2 (shipped as written).
  - [x] b. Shipped behaviour cross-checked against the PS3 class `DLL_FCmummy` (2026-12-11, vtable map + symbol index, Xenon decompile as the judge): **agrees, no fix.** Overrides map onto the Xenon routines in the table: SetCreateShotParamList = vt+4 `0x88b91738` (preload (0, 0x4c)), Initialize / PostInitLoading = Load `0x88b917e8` / Init `0x88b918d0`, SetInitParameter = vt+0x10 (online only), PreUpdate = spawn drop vt+0x14 `0x88b91b50`, think(float) = Update `0x88b91ba8`, OnDamage / OnDead = vt+0x7c / vt+0x80, GetParam (12 B) = vt+0x98 `0x88b913e8` (no reader of the mummy's block: only DLL_FCnomi links, to FCaltair / FCfranc), ReceiveCallback = the online branch (M5). PS3 has **8 states** (stateInit, Wait, Active, Move, ShotBefore, ShotAfter, SyncWait, Dead) = Xenon states 0..7 (start, wait, decide, walk, turn + throw, throw, death, pause) and helpers choiceTarget / getMoveDirection / isFloorEnd / isTouchWall / switchFlip / createShot = `0x88b927d8` / `0x88b929d0` / floor + wall probes / `0x88b92bf0` / `0x88b92ab0`. No PS3 OnRebirth (Reset = base no-op, as built). **Rule 9 (shot `Shot_Dll_SoulFCmummy`)**: the PS3 shot overrides OnHitObject / OnHitShild / OnHitVictim / OnDamage = Xenon shot slots +0x38 / +0x40 / +0x44 / +0x48, which the Xenon shot decompile binds to the one pop handler `0x843922d8` (section "Shots"), spec flags `0x4000000a` bit 3 = breakable; Godot `DllShotSoulFcMummy` has `hurt_rect()` + `take_player_hit()` -> pop: **agrees**
  - [x] c. More the demo can give for this file: **names only** (stateShotBefore / stateShotAfter / stateSyncWait / sendSyncData / choiceTarget / getMoveDirection / ReceiveCallback) for the routines table and the M5 online state 7 (the PS3 `stateSyncWait` + `ReceiveCallback` pair is a second reference when the online pack is built, like FCfranc); no values, no shader or compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason. Settled: the orb's **tile contact pops** (PS3 OnHitObject = Xenon slot +0x38 = the same pop handler as the player-attack slot +0x48; was INFERRED on the host side). Left open: the "first solid sample of the move" detail, the host life 5 s silent removal and the ATK x 1.2 application are host / wrapper code, not in the class or shot DLL

## Behaviour (CONFIRMED from the DLL unless tagged; px, seconds)
Fields: `+0x44c0` state, `+0x44c4` previous state, `+0x44c8` timer, `+0x44cc` dir (walk direction and facing), `+0x44d0` entered, `+0x44d1` done, `+0x44d2` drop done, `+0x44d3` damaged, `+0x44d4` death, `+0x44d8` queued state, `+0x44f4` walk time, `+0x44f8` target handle, `+0x4520` pause time, `+0x4534` picked direction, `+0x452c / +0x4530` position restored at the end of state 7.
- **Load `0x88b917e8`**: part 0 anim 0 looped, part 1 FCcommon anim 4 (once, hidden), `vt+0x2a4(0.33, 1)` (re-hit floor), player list on (`+0x4484`), pause time `+0x4520` = 2.0 (Hard 1.5). **Gravity is never lowered or raised by the class** (`vt+0x28c` is only called with 0 at the death state): the host default (ON) applies, the base resolve gives it gravity and ledge falls (CORRECTED 2026-11-09); the spawn drop (`vt+0x14` `0x88b91b50`, +8 px per call until `+0x43` is clear) positions it; a mummy set above the floor falls onto it.
- **Init `0x88b918d0`**: dir from the facing vector via the turn helper `0x88b92bf0` (dir, flip 2 when dir >= 0, floor probe `(dir x 4, 15)`); part 1 hidden at `(0, -24)`, layer 3; body rect = frame box 0 `(int x0, int y0 + 1, int x1, int y1 + 1)`; left wall probe `(-8, -14)`, right wall probe `(8, -14)` (no ceiling probe); event 4 mask `0x24012`, event 0 mask 0.
- **Update `0x88b91ba8`**: done -> nothing. Death flag -> state 6. Else if the target handle `+0x44f8` is not -1 and not in the player list it becomes the host target `+0x44bc`. The damaged flag is only cleared. Jump table over states 0..7:
  - **0**: -> 1.
  - **1 wait / 2 decide**: entry anim 0 looped, v.x 0, timer 0. Decision `0x88b922f0` (offline path): state 1 returns until the target's room equals its own (`+0x220 == +0x221`). Target pick `0x88b927d8` -> `+0x44f8`: with one player record the host target if the rooms match, else -1; with several, the nearest player of its room. Walk time `+0x44f4` = rand(0.5, 2.0) (Hard rand(0.3, 1.5)). Direction `+0x4534`: 50 %: toward the target (`0x88b929d0`: target x - x > 0 -> +1), 50 %: random +-1. Queued state `+0x44d8` = 4. State 2: the same, but with no target (-1) the queued state is 1 (and no new walk time). Then state 7.
  - **7 pause** (`0x88b91ff8`; online: position interpolation over `+0x4520`): entry anim 0, v.x 0, timer 0. After `+0x4520` = 2.0 s (Hard 1.5): the queued state; position = the position stored at the decision (offline a no-op).
  - **4 turn + throw** (`0x88b91f38`): entry v.x 0, anim 2 (attack) looped, turn to `+0x4534` through the helper; after 1.0 s the throw `0x88b92ab0`, then state 3.
  - **3 walk** (`0x88b91dd0`): entry v.x = dir x 50 (Hard 100), anim 1 looped, timer 0. Each update: timer += dt; a wall probe ahead (right when dir >= 0) or no floor ahead (floor probe 0) turns it round at once (v.x re-set); at timer >= `+0x44f4` -> state 5.
  - **5 throw**: entry v.x 0, anim 2, timer 0; after 1.0 s the throw, then state 2.
  - **6 death**: v = 0, part 0 hidden, part 1 (bossfire) shown, gravity off (`vt+0x28c(0)`), player list off; done at the part 1 anim end.
  So the cycle is: decide -> idle 2 s -> turn + attack 1 s + throw -> walk 0.5..2 s -> attack 1 s + throw -> decide ... (two throws per cycle; it only acts while the target is in its room, otherwise it waits in state 1).
- **Throw `0x88b92ab0`**: spec position (x, y - 24), velocity (1, 0) (Hard also (1, -0.3), (1, -0.6); table `0x88b81cec`), type 0, id 0x4c, facing flag dir <= 0, power = `vt+0x260` x 1.2, flags `0x4000000a`, depth = part 0 depth, life 5 s. `vt+0x4` (`0x88b91738`) builds a preload spec (type 0, id 0x4c, flags `0x40000042`) at 0.
- Reset (`vt+0x144`) is the base no-op: the room / zone reset re-runs Load + Init (Godot `_reset`).
- Online (M5): `+0x440a` branch: critical section `+0x453c`, record push `0x88b920e8` / `0x88b92218`, state 7 interpolates between `+0x4524/28` and `+0x452c/30`; not built (offline path only).

## Shots (rule 9; read 2026-11-08, Opus-traced shot DLL; CONFIRMED unless tagged)
- **Shot (0, 0x4c) `dllshotSoulFCmummy`** (base `0x84380000`, decompile `re/dllshotSoulFCmummy_decompiled.c`; Godot `DllShotSoulFcMummy`, header = the full description; test `dll_shot_soul_fcmummy_test.gd`). The class has two roles by spec word 8: the mummy sends 1 = the **bandage orb** (own OPD anim 3 `hotai`, frames 6 / 7): it moves itself (host velocity zeroed) along the unit spec direction at **90 px/s** (x times dir) on a **sine wave of +-20 px, period 1.5 s**, and after 3 s (clock) or any contact (tile / player / player attack: one handler `0x843922d8` in slots +0x38 / +0x40 / +0x44 / +0x48) it stops, its hit box goes off and a pop part (FCcommon anim 2 once, random flip) plays, then it is removed. Host life 5 s. Word 8 = 0 is a spawner of 1 / 2 / 3 orbs by a rank byte for the player's soul: not built (no player soul).
- **Rule 9 (breakable?): YES.** Spec flags `0x4000000a` have bit 3 set and the burst handler is bound to the player-attack slot +0x48. Built: `hurt_rect()` + `take_player_hit()` -> pop like a contact (no HP).
- INFERRED: tile contact pops at the first solid sample of the move, damage = ATK x 1.2. (The earlier "host life 5 s" is refuted: spec int word 14 = 5 is the draw layer; the orb ends by its own 3 s clock.)

## Routines (checklist step 1)
DLL object 0x44ec+ bytes (alloc `0x88b913f8`); vtable `0x88b81dd8` (`node tools/dll_vt.mjs _scratch/dllpe/DLL_FCmummy.pe 88b80000 88b81dd8`).

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)` | `0x88b913f8` (ctor `0x88b914a8`, "DLL_FCmummy") | `STATIC_CLASSES` | FAITHFUL |
| +0x4 | preload spec (0, 0x4c) | `0x88b91738` | - | n/a (shot object unread) |
| +0x8 | Load | `0x88b917e8` | `_load_state` | FAITHFUL (re-hit floor built 2026-11-09) |
| +0xc | Init | `0x88b918d0` | `_init_state` | FAITHFUL (depth / palette not replicated) |
| +0x10 | set.dat param | `0x88b91710` | - | n/a (online only) |
| +0x14 | pre-update (event 4) | `0x88b91b50` spawn drop | `_spawn_drop` (base) | FAITHFUL |
| +0x1c | Update | `0x88b91ba8` | `_think` (base) + `_run` | FAITHFUL |
| states 1 / 2 | wait / decide | `0x88b922f0` + `0x88b927d8` + `0x88b929d0` | `_decide`, `_pick_target`, `_toward` | FAITHFUL (offline) |
| state 3 | walk | `0x88b91dd0` | `_walk` | FAITHFUL |
| state 4 / 5 | turn + throw / throw | `0x88b91f38` / inline | `_turn_throw`, `_throw_state` | FAITHFUL |
| state 6 | death | inline | `_dying` (base) | FAITHFUL |
| state 7 | pause (interpolation) | `0x88b91ff8` | `_pause` | FAITHFUL offline, online M5 |
| helper | turn / set dir | `0x88b92bf0` | `_turn` | FAITHFUL |
| helper | throw | `0x88b92ab0` | `_shoot` | spec recorded, object NOT built |
| +0x7c / +0x80 | damaged / death flags | `0x88b92a90` / `0x88b92aa0` | `_on_hit_alive`, `_on_death` | FAITHFUL |

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. (closed 2026-11-09: palette row / depth read, re-hit floor 0.33 s built).
2. Online state 7 interpolation (M5).
