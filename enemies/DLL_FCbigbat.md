# DLL_FCbigbat (Extra Stage "Origins" giant bat) (`DLL_FCbigbat`)

DLC enemy class (`DLL_*`), built 2026-11-06 from the DLL `Origins/dll/enemy/DLL_FCbigbat.dll` (base `0x88a80000`, PE `_scratch/dllpe/DLL_FCbigbat.pe`, decompile `re/dllFCbigbat_decompiled.c`, annotated `_scratch/dllpe/FCbigbat.c`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_FCbigbat` in `EnemyParam04.dat`: bestiary picture 103, **HP 80, ATK 20, DEF 15, EXP 1000** (CONFIRMED data). In-game name: unknown (DLC picture text not decoded). Placed by 00_10: five with param 0, one with param 1 (N and H). Sprites: `enemies_dlc/02/dll_fcbigbat/fcbigbat` (anims 0 `wait`, 1 `fly`, 2 unnamed single frame, unused by the DLL), FCcommon anim 4 `bossfire` for the death, FCcommon anims 1 / 2 for its fireball. Godot: `godot/enemies/dll_fcbigbat/enemy_dll_fcbigbat.gd` (`EnemyDllFcBigbat`), shot `godot/enemies/dll_common/dll_shot_fireball.gd` (`DllShotFireball`), test `tests/enemies/dll_fcbigbat_test.gd`, render `tests/tools/dll_fcbigbat_render.gd`.

**The "waypoint graph" of the first outline was wrong**: the DLL list `+0x448c` is the host's **player record list** (DLC_ENEMIES.md "Player record list"); the bat picks and chases player records, there are no nodes.

## Enemy checklist (2026-11-06, Opus)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param bit 0 = variant (`vt+0x10` `0x88a91710` -> `+0x44fc`), Load / Init read, no floor drop (never raises `+0x229`), no facing, no sounds
- [x] 3. State machine: states 0..6 read and built (offline branches); the online copy path (`+0x440a`, network message `0x88a92200`, interpolation in state 6) is network play, not built (M5)
- [x] 4. Draw: anims, anim speed 2 in the dive, never mirrored, layers read; 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 5, depth 25000 (Init in the listing only, 0x88a91a3c)
- [x] 5. Boxes: flags `0x40000029` (hurt + contact), OPD frame boxes (host `0x82256b88`); variant 1's re-hit floor `vt+0x2a4(0.33, 1)` BUILT 2026-11-09: the host damage handler `0x82254240` raises the hit record's re-hit time (`+0x1c`) to at least `vt+0x2ac()` = 0.33 s when `vt+0x2a8()` is set; Godot `EnemyBase.min_rehit` + `CharacterAttack._rehit_for` (test in `dll_fcmummy_test`)
- [x] 6. Shots: fireball (8, 0x17) = `dllshotFCfireball` built (`DllShotFireball`); **breakable: yes** (spec flags `0x4000010a` have bit 3; `hurt_rect` + `take_player_hit` pop it); tile / player-hit host responses INFERRED (Open 1)
- [x] 7. Effects: death = FCcommon anim 4 on part 1 (child node, freed with the bat, tested); the fireball's pop = FCcommon anim 2 (frees itself, tested)
- [x] 8. Hit and death: `vt+0x7c` -> `+0x44d6` (variant 0 wakes on a hit while hanging), `vt+0x80` -> `+0x44d7` -> state 5; removed when the part 1 anim ends
- [x] 9. Sounds: none (the DLL calls no sound callback)
- [x] 10. Docs: this file, DLC_ENEMIES.md, FACTS.md; INFERRED items have lines in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fcbigbat_render.gd`: both variants, hang / fly / hover / dive / shoot (Hard 3 fireballs) / death; nothing left after 5 s) + effects-free test
- [x] 12. Tests pass (`dll_fcbigbat_test.gd` 35 checks; all `dll_*_test`, `enemy_terrain_test`, `stage_dlc_dll_load_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; no lists, gravity 0 only (no effect); Godot: no lists; nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - Fireball host response to tile contact (`0x82482ac0`) and player hit (`0x82490cf0`) unread: shipped removed / popped on both (INFERRED, as DllShotBone)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): the class agrees (2026-12-11: PS3 `DLL_FCbigbat` overrides SetCreateShotParamList / Initialize / PostInitLoading / SetInitParameter / PreUpdate / UpdateParallel / Terminate / OnDamage / OnDead / ReceiveCallback / GetOpdPath / ReleaseEnemy = Xenon `vtable 0x88a81de8` +0x4, +0x8, +0xc, +0x10, +0x1c, +0x28 (`0x88a91aa0` = tail call to `vt+0x4cc`), +0x7c / +0x80, +0x14c `0x88a92100` (= the online queue, M5, `ReceiveCallback`), +0x170, +0x4cc; PS3 PreUpdate has no Xenon branch: +0x14 is the base `blr` `0x88a90040`). agrees after 37c7405: fireball pops on tile per Xenon `0x83a12018`.
    - [x] **PS3-dll-fcbigbat-1** (**built** in godot commit `37c7405`; test dll_fcbonep_test 34 PASS / 0 FAIL, dll_fcbigbat_test 35 PASS / 0 FAIL) (shared Godot file with FCbonep, see PS3-dll-fcbonep-1): the fireball (`dllshotFCfireball`, vtable `0x83a01d98`, read from `_scratch/dllshot/dllshotFCfireball.pe`) has `vt+0x38` (tile), `+0x40`, `+0x44`, `+0x48` all = `0x83a12018` = once-latch `+0x329`, `+0x328` = 1 (state 2 = pop at the next Update), v = 0, hit box off (`vt+0x19c(0)`). So a **tile contact pops it** (FCcommon anim 2), it does not vanish. Godot `godot/godot/enemies/dll_common/dll_shot_fireball.gd:134`: `if _shell_tile_hit(position): dead = true; queue_free()` -> call `_pop()` (state <= 1 gate, hit box off at once), and update the file header / the "INFERRED" removal comment. Player contact / attack / guard already pop. Breakable (flags `0x4000010a` bit 3): built (rule 9 ok).
    - Fix landed: Open item 1 here and the a-item above are closed (tile and player hit both CONFIRMED = pop).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only (`ReceiveCallback` = the net message handler `0x88a92200` queue, `SetInitParameter`, `GetOpdPath`); for the online copy (M5) the PS3 `ReceiveCallback` / state-6 interpolation could be cross-read in Ghidra when M5 needs it.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: the fireball tile / player-hit response is settled by the Xenon shot vtable above (not the demo): tile = pop (CONFIRMED, built 37c7405); palette row / draw depth stay open (exe wrapper values, not demo data).

## Behaviour (CONFIRMED from the DLL unless tagged; px, seconds)
Fields: `+0x44c0` state, `+0x44c4` previous, `+0x44c8` dive phase, `+0x44cc` timer, `+0x44d4` entered, `+0x44d5` done, `+0x44d6` damaged, `+0x44d7` death, `+0x44d8` room lock, `+0x44d9` hit this Think, `+0x44dc` dive y accel, `+0x44e0/e4` fly direction, `+0x44e8` fly speed, `+0x44ec` fly time, `+0x44f0/f4` aim point, `+0x44f8` chosen player record, `+0x44fc` variant, `+0x4530` state 6 wait, `+0x453c` state after 6, `+0x4549` room lock for after 6.
- **Load `0x88a917e0`**: part 0 anim 1 (variant 0) / 0 (variant 1), looped; part 1 = FCcommon anim 4 (not looped, hidden). Variant 1: re-hit floor 0.33 (`vt+0x2a4`), player list on (`+0x4484`), HP and max HP x2, `+0xa8` / `+0xac` (ATK) x1.2, room lock on. State 6 wait 1.5 (Hard 1.0). Flags `0x40000029`.
- **Think `0x88a91ab0`**: death flag -> state 5; else damaged -> "hit this Think"; else the chosen record vanished -> chosen = the host target (`+0x44bc`). Then the state. States 0 and 1 run the pick `0x88a922b0` every update (state 0 entry: v = 0, home room = own room; state 1 entry: anim 1, timer 0, v = 0).
- **Wake** (`0x88a92990`): the chosen record's point and room (else the target point `+0x9c` and target room `+0x220`) in the bat's room with `|dx| < 192` and `|dy| < 192`.
- **Variant 0 pick**: state 0 wakes on the wake test **or a hit**: chosen = host target, player list on, fly direction = unit(target - (0, 32) - pos), -> state 2. State 1: hover 1.0 s, then if the target is **below** (`0 < dy < 80`, `|dx| < 80`) aim = the record point, direction = (cos a, -sin a) with a = frand(pi/6, 5 pi/6) -> state 3 (dive); else aim = the record point, direction as state 0 -> state 4 (shoot).
- **Variant 1 pick** (no hover timer, no wake by hit): state 0 wake test -> chosen = nearest record (`0x88a927a0`: with 2+ records the nearest in the home room, else the host target), next = 2, room lock after = 1 -> state 6. State 1: chosen = nearest, room lock after = (home room == record room == own room), below test with `0 < dy < 160`, `|dx| < 100` -> next 3 (random up direction) / 4 -> state 6.
- **State 2 fly `0x88a91ce0`**: anim 1, v = direction x 120 for 0.5 s (room lock: leaving the home room ends it early) -> state 1.
- **State 3 dive `0x88a91d90`**: v = 0, anim speed 2 for 1.0 s; then d = unit(aim - pos), angle a = atan2(dx, dy) from straight down clamped to +-pi/2 (a target above -> straight sideways), v = d x 200, vy += -180 dt for 1.2 s (room lock: leaving ends it) -> anim speed 1, state 1.
- **State 4 shoot `0x88a91f70`**: v = 0, one fireball at the bat's point toward the aim (Hard: two more rotated +-30 degrees), 0.3 s -> state 2 (the old fly direction).
- **State 6 `0x88a92020`** (offline): waits `+0x4530`, then room lock = `+0x4549`, -> `+0x453c`.
- **State 5 death**: v = 0, part 0 hidden, part 1 (bossfire) shown, drop flag off, player list off; done when the host reports the anim end.
- **Fireball** (`dllshotFCfireball`, DLC_ENEMIES.md "Shot (8, 0x17)"): 150 px/s along the spec direction, FCcommon anim 1, pops (anim 2) after 3 s; spec flags `0x4000010a`, power = ATK, facing flag 0.

## Routines (checklist step 1)
DLL object 0x454c bytes; vtable `0x88a81de8` (`node tools/dll_vt.mjs _scratch/dllpe/DLL_FCbigbat.pe 0x88a80000 0x88a81de8 320`).

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)` | `0x88a913f0` (ctor `0x88a914a0`, "DLL_FCbigbat") | `STATIC_CLASSES` | FAITHFUL |
| +0x0 | destructor | `0x88a91638` | free | FAITHFUL |
| +0x4 | preload spec (8, 0x17) | `0x88a91728` | - | n/a (host resource preload) |
| +0x8 | Load | `0x88a917e0` | `_load_state` | FAITHFUL (re-hit floor `min_rehit` 0.33 built 2026-11-09) |
| +0xc | Init (parts, layer, depth) | `0x88a919f8` | `_init_state` | FAITHFUL (depth / layer from the part record, 2026-11-08) |
| +0x10 | set.dat param | `0x88a91710` | `variant` | FAITHFUL |
| +0x1c | Think | `0x88a91ab0` | `_think` | FAITHFUL |
| states | pick / fly / dive / shoot / wait | `0x88a922b0` / `0x88a91ce0` / `0x88a91d90` / `0x88a91f70` / `0x88a92020` | `_pick`, `_fly`, `_dive`, `_shoot`, `_wait` | FAITHFUL (offline) |
| helpers | nearest / point / room / below / toward / random up / fire | `0x88a927a0` / `0x88a95258` / `0x88a952d8` / `0x88a92a60` / `0x88a92b30` / `0x88a92bb8` / `0x88a92c70` | same names | FAITHFUL |
| +0x7c / +0x80 | damaged / death flags | `0x88a92c50` / `0x88a92c60` | `_on_hit_alive`, `_on_death` | FAITHFUL |
| net | message `0x88a92200`, queue `0x88a92100` | online only | - | NOT BUILT (M5) |
| host | player record list (wrapper Think `0x82252e88`), target handle `vt+0x4ac` | exe | `EnemyDllBase._fill_players` | FAITHFUL |

## Net state-sync (M5; PS3 names, 2026-12-12, M8/05 A4)
This class uses the **shared FC enemy net state-sync model** also used by FCdeath, FCfranc and FCmummy (and distinct from FcDracula's action-packet model). Three parts, named from `dllfcbigbat.ppu.sprx`:
- **`ReceiveCallback(unsigned short, void const*, unsigned short, unsigned int)`** = Xenon `vt+0x14c` `0x88a92100` (PS3 vtable slot 84 = Xenon slot 83 via the +1 dtor shift; base `EnemyDll_DllBase::ReceiveCallback` is a 4-byte stub). The net intake: pushes the received message onto the class's queue.
- **`sendSyncData(DLL_FCbigbat::STEP_ID, DraHD_Dll::Vector, DraHD_Dll::Vector)`** = the host-side pack (the `0x88a92200` message builder) — sends step id + two vectors.
- **`stateSyncWait(float)`** = the client puppet's wait/interpolation state = Xenon **state 6** `0x88a92020` (offline a fixed `+0x4530` wait; online it interpolates toward the received point).
**Godot: lacks these hooks** (no `ReceiveCallback`/`sendSyncData`/`stateSyncWait` in `enemy_dll_fcbigbat.gd`; grep clean). This is the existing **M5** gap (Open 4): online currently runs the boss on the host and streams host->puppet via the generic enemy stream (COOP.md "Enemies"), which covers what these messages synchronise. Not a new fix item.

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. (closed 2026-12-11) Fireball tile contact and player hit both pop: CONFIRMED from the Xenon shot vtable `0x83a01d98` (`0x83a12018`), built 37c7405.
2. (closed: `min_rehit` = 0.33 for variant 1, built 2026-11-09)
3. Palette row (`+0x5c` = host `+0x11a`), draw depth `+0x43fe`, as the bat.
4. Online copy (state 6 interpolation, network messages) for M5.

Read against the original side by side 2026-12-27 (M8/06): all states `0x88a91ab0..0x88a92c70` in the raw code: same as ours (offline branches).
