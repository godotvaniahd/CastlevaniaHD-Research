# DLL_FCbonep (Extra Stage "Origins" bone pillar) (`DLL_FCbonep`)

DLC enemy class (`DLL_*`), built 2026-11-06 from the DLL `Origins/dll/enemy/DLL_FCbonep.dll` (base `0x88100000`, PE `_scratch/dllpe/DLL_FCbonep.pe`, decompile `re/dllFCbonep_decompiled.c`, annotated `_scratch/dllpe/FCbonep.c`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_FCbonep` in `EnemyParam04.dat`: bestiary picture 94, **HP 120, ATK 18, DEF 20, EXP 400** (CONFIRMED data). In-game name: unknown (DLC picture text not decoded). Placed by 00_10 (N and H): 11 `enemies[]` entries, all param 0. Sprites: `enemies_dlc/02/dll_fcbonep/fcbonep` (anims 0 `wait`, 1 `flash`, 2 `fireball` unused by the DLL), FCcommon anim 3 for the death flame, FCcommon anims 1 / 2 for its fireball. Godot: `godot/enemies/dll_fcbonep/enemy_dll_fcbonep.gd` (`EnemyDllFcBonep`), shot `DllShotFireball`, test `tests/enemies/dll_fcbonep_test.gd`, render `tests/tools/dll_fcbonep_render.gd`.

## Enemy checklist (2026-11-06, Opus)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param unused (`vt+0x10` = the base no-op `0x881175e8`); Load / Init read: gravity on (`vt+0x28c(1)`), event 4 mask `0x24012` (the spawn drop `vt+0x14`, +8 px per call until on the floor), body rect from part 0's first frame box `(int x0, int y0, int x1, int y1 + 1)`, facing from the set.dat flip (host facing vector x >= 0 = right); placed on 00_10 (`STATIC_CLASSES`, probe: not skipped); no sounds
- [x] 3. State machine: states 0..3 read and built (no online branch in this DLL)
- [x] 4. Draw: anims 0 / 1, flip 2 when facing left (the art faces right), part 1 flame offset (0, -16), random flame flip; 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 3, depth 10000
- [x] 5. Boxes: hit flags `+0x1dc` never set by the DLL (wrapper default `0x40000009`: hurt + contact), OPD frame boxes
- [x] 6. Shots: fireball (8, 0x17) = `dllshotFCfireball` (`DllShotFireball`); **breakable: yes** (spec flags `0x4000010a` have bit 3; `hurt_rect` + `take_player_hit` pop it); Hard spread read; tile / player-hit host responses INFERRED (as FCbigbat Open 1)
- [x] 7. Effects: death = FCcommon anim 3 on part 1 (child node, freed with the pillar, tested); the fireball's pop = FCcommon anim 2 (frees itself)
- [x] 8. Hit and death: `vt+0x7c` -> `+0x44d7` (wakes it from state 0, resets the lost timer), `vt+0x80` -> `+0x44d8` -> state 3; removed when the part 1 anim ends (`+0x44d5`)
- [x] 9. Sounds: none (the DLL calls no sound callback)
- [x] 10. Docs: this file, DLC_ENEMIES.md, FACTS.md; INFERRED items have lines in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fcbonep_render.gd`: both facings (pixel-checked mirror), flash, fireballs both ways, Hard 3-shot spread, death flame; nothing left after 5 s) + effects-free test
- [x] 12. Tests pass (`dll_fcbonep_test.gd` 34 checks; all `dll_*_test`, `enemy_terrain_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; Init rect, gravity Load 1 / `0x88111e88` 0; Godot matches; nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - Fireball host tile / player-hit response (shared with FCbigbat): shipped popped on both (CONFIRMED after 37c7405)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): the class agrees (2026-12-11: PS3 `DLL_FCbonep` overrides SetCreateShotParamList / Initialize / PostInitLoading / PreUpdate / UpdateParallel / Terminate / OnDamage / OnDead / GetOpdPath / ReleaseEnemy = Xenon `vtable 0x88101d98` +0x4, +0x8, +0xc, +0x14 (`0x88111970` spawn-drop flag), +0x1c, +0x28 (`0x88111960` tail call to `vt+0x4cc`), +0x7c / +0x80, +0x170, +0x4cc; no SetInitParameter on either side). agrees after 37c7405: fireball pops on tile per Xenon `0x83a12018`.
    - [x] **PS3-dll-fcbonep-1** (**built** in godot commit `37c7405`; test dll_fcbonep_test 34 PASS / 0 FAIL) (same change as PS3-dll-fcbigbat-1): the fireball shot (`dllshotFCfireball`, vtable `0x83a01d98`) `vt+0x38` (tile) = `+0x40` = `+0x44` = `+0x48` = `0x83a12018` (latch `+0x329`, `+0x328` = 1 -> pop next Update, v = 0, hit box off), so a tile contact **pops** it. Godot `godot/godot/enemies/dll_common/dll_shot_fireball.gd:134` removes it (`dead = true; queue_free()`): change to `_pop()`. Breakable (flags `0x4000010a` bit 3) built; rule 9 ok.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only (`PostInitLoading`, `GetOpdPath`, `SetCreateShotParamList`, `ReleaseEnemy`); nothing structural beyond the Xenon DLL already read.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: the fireball tile / player-hit response (Open 1) is settled from the Xenon shot vtable (tile = pop, CONFIRMED, built 37c7405); palette row / draw depth stay open (exe wrapper values, not demo data).

## Behaviour (CONFIRMED from the DLL unless tagged; px, seconds)
Fields: `+0x44c0` state, `+0x44c4` previous, `+0x44c8` fire phase, `+0x44cc` timer, `+0x44d0` dir, `+0x44d4` entered, `+0x44d5` done, `+0x44d6` spawn drop done, `+0x44d7` damaged, `+0x44d8` death, `+0x44dc` lost timer, `+0x44e0` fireballs fired.
- **Load `0x88111638`**: part 0 anim 0 (looped, list 0), part 1 = FCcommon anim 3 (not looped, list 1), variant `+0x222` = 0, gravity on, event 4 mask `0x24012`, event 0 mask 0.
- **Init `0x88111710`**: dir from the facing vector (`+0xbc` >= 0 -> +1, flip 0; else -1, flip 2); part 0 scale 1, depth `+0x43fe x 0.002`, part 1 hidden at (0, -16), layer 5, flip 2 when rand(0, 1000) < 500; body rect `+0x29c..+0x2a8` = (int x0, int y0, int x1, int y1 + 1) of part 0's first frame box, `+0x2b0 = 1` (host `0x82243b90`, EnemyTerrain). Note: FCskl / FCzombi add 1 to y0, FCbonep does not.
- **Spawn drop `0x88111970`** (`vt+0x14`, event 4): until `+0x44d6`, y += 8 per call; the call that finds `+0x43` (airborne) clear sets `+0x44d6` and clears the event 4 mask (still moves 8).
- **Think `0x881119c8`**: done -> nothing. Death flag -> state 3. Else damaged: state 0 -> state 1 (previous 0); in every state the lost timer = 0. Then the state.
- **State 0 `0x88111a78`**: anim 0; the target in its room (`+0x221 == +0x220`) with `|dx| < 192` and `|dy| < 80` -> state 1.
- **State 1 `0x88111b30`**: length 3.0 (Hard 1.5). Entry from state 0: timer = frand(0, length) (callback `+0x43f8`), lost = 0; from state 2: timer = 0. Every update: face the target; timer += dt, timer > length -> state 2; target in range (as state 0) -> lost = 0, else lost += dt, lost > 5 -> vx = 0, state 0 (the lost timer counts only in state 1 and is not cleared by the state 2 -> 1 return, so a player who leaves just after a volley is dropped after 3 + 1.5 + 2 = 6.5 s).
- **State 2 `0x88111d28`**: anim 1 (`flash`), facing the target every update; after 1.0 s anim 0 and timer = 0.5, so the first fireball comes on the next update, the second 0.5 s later; after two -> state 1.
- **Fire `0x88111f50`**: spec {position (x + dir x 0, y - 20), velocity 0, type 8, id 0x17, facing flag (dir < 0), mode 0, power `vt+0x260` (ATK), flags `0x4000010a`, depth = part 0 depth, life word 5} -> host spawn `0x88113bb8`. Velocity 0 -> the fireball flies (150 dir, 0) (DLC_ENEMIES.md "Shot (8, 0x17)"). Hard: two more specs with velocity (dir, 0.4) and (dir, -0.4) (unit x 150: +-21.8 degrees).
- **State 3 death `0x88111e88`**: v = 0, timer 0, part 0 hidden, part 1 shown, gravity off; done when the host reports the part 1 anim end.
- Reset (`vt+0x144`) is the base no-op: the room / zone reset re-runs Load + Init (Godot `_reset`).

## Routines (checklist step 1)
DLL object 0x44e4 bytes; vtable `0x88101d98` (`node tools/dll_vt.mjs _scratch/dllpe/DLL_FCbonep.pe 88100000 88101d98`).

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)` | `0x881113f0` ("DLL_FCbonep") | `STATIC_CLASSES` | FAITHFUL |
| +0x0 | destructor | `0x88111510` | free | FAITHFUL |
| +0x4 | preload spec (8, 0x17), flags `0x40000042` | `0x88111580` | - | n/a (host resource preload) |
| +0x8 | Load | `0x88111638` | `_load_state` | FAITHFUL |
| +0xc | Init | `0x88111710` | `_init_state` | FAITHFUL (depth / layer from the part record, 2026-11-08) |
| +0x10 / +0x144 | param / Reset | `0x881175e8` (no-op) | `_reset` re-runs Load + Init | FAITHFUL |
| +0x14 | spawn drop (event 4) | `0x88111970` | `EnemyDllBase._spawn_drop` | FAITHFUL |
| +0x1c | Think | `0x881119c8` | `_think` | FAITHFUL |
| states | wait / aim / fire / death | `0x88111a78` / `0x88111b30` / `0x88111d28` / `0x88111e88` | `_wait`, `_aim`, `_fire_state`, `_dying` | FAITHFUL |
| helper | fire | `0x88111f50` | `_fire` | FAITHFUL |
| +0x7c / +0x80 | damaged / death flags | `0x88111f30` / `0x88111f40` | `_on_hit_alive`, `_on_death` | FAITHFUL |
| shot | (8, 0x17) dllshotFCfireball | shot DLL `0x83a11ab8` / `0x83a11e88` | `DllShotFireball` | FAITHFUL (tile / hit response CONFIRMED pop) |

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. (closed 2026-12-11) Fireball tile contact / player hit pop: CONFIRMED (Xenon `0x83a12018`), built 37c7405.
2. Palette row (`+0x5c` = host `+0x11a`, here 0) and draw depth `+0x43fe` (shared wrapper read).

Read against the original side by side 2026-12-27 (M8/06): all states `0x881119c8..0x88111f50` in the raw code: same as ours.
