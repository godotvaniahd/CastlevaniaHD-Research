# DLL_FuHisyouka (Extra Stage "The Legend of Fuma" jumping flower spirit) (`DLL_FuHisyouka`)

DLC enemy class (`DLL_*`), built 2026-11-06 from the DLL `The_Legend_of_Fuma/dll/enemy/DLL_FuHisyouka.dll` (base `0x88f80000`; decompile `re/dllFuHisyouka_decompiled.c`, annotated with `tools/dll_annot.mjs`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_FuHisyouka` in `EnemyParam07.dat`: **HP 50, ATK 18, DEF 10, EXP 200**, bestiary picture 84 (CONFIRMED data). In-game name: unknown (no text decoded for the DLC pictures). Placed by 00_11 (11 copies, set.dat param 0, flip 0 / 1). Sprites: `enemies_dlc/03/dll_hisyouka/hisyouka` (`p_hisyouka.opd`: frame 0 "nobi" stretched 16 x 32 box (-6, -30, 12, 30), frame 1 "tijimi" crouched 32 x 16 box (-10, -13, 22, 12); anim 0 = nobi, anim 1 = tijimi; art faces right) and the shared `dll_fumacom/fumacom` set for the death explosion. Godot: `godot/enemies/dll_fuhisyouka/enemy_dll_fuhisyouka.gd` (`EnemyDllFuHisyouka`, a ground walker on `EnemyDllBase` with its own jump gravity), test `tests/enemies/dll_fuhisyouka_test.gd`, render `tests/tools/dll_fuhisyouka_render.gd`.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: no set.dat param (vt+0x10 default stub), Init (dir / flip from the facing vector, body rect from frame 0's box then anim 1 looped), host first-frame drop + the DLL spawn drop through the shared walker base
- [x] 3. State machine: 0 wait / 1 crouch / 2 jump (state 3 runs the jump code and is never entered) / 4 death read and built
- [x] 4. Draw: pivot (0, 0) = feet, anims 0 / 1 by state, mirrored when facing left (art faces right); 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 3, depth 10000, palette 0
- [x] 5. Boxes: one OPD box per frame (frame 0 12 x 30, frame 1 22 x 12) = hurt + contact, flags default `0x40000009` (the DLL never sets `+0x1dc`); 2026-11-08: the host registration `0x82256b88` is read (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): OPD frame box moved by the part point and the sprite draw offset, none while the part is hidden, flags = part words `+0x3c` | `+0x40` | host flags (bit `0x80` = element 2)
- [x] 6. Shots and child objects: none except the death effect record (no damage object; nothing to break)
- [x] 7. Effects: death = effect record {fumacom anim 5 "boss bakuhatsu", layer 5, life mode 1, scale 1} at (x, y - 8), a stage effect that frees itself (tested)
- [x] 8. Hit and death: `+0x84` -> `vt+0x7c` (flag `+0x44d3`: wakes state 0 -> 1) and `+0x88` -> `vt+0x80` (flag `+0x44d4` -> state 4) CONFIRMED; 2026-11-08: the host never removes a set.dat DLL enemy (the request `+0x231` is the zone respawn reset `0x82257160`, DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): after the death state the hidden object only idles, so `removed` (hidden, no boxes, no update) is the same on screen
- [x] 9. Sounds: none (the DLL pushes nothing into its sound lists)
- [x] 10. Docs: this file, FACTS.md; INFERRED / unread items have lines in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fuhisyouka_render.gd`: both facings, crouch, stretched jump, death explosion, nothing left after 5 s); effects-free test
- [x] 12. Tests pass (`dll_fuhisyouka_test.gd` 22 checks, `stage_dlc_dll_load_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; Init rect, gravity Load 1, Init 1, `0x88f919e8` / `0x88f91ad0` 1, `0x88f91bd0` / `0x88f91df8` 0; Godot `_enter_pose` matches; nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. Open items:
    - dead hidden object removal: shipped removed (INFERRED)
    - draw depth / palette row: shipped via the shared wrapper reads (INFERRED)
    - host box registration: shipped via the shared wrapper reads (INFERRED)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees (2026-12-11): PS3 overrides map onto the Xenon vtable `0x88f81d88`: Initialize `+0x8`, PostInitLoading `+0xc`, PreUpdate `+0x14` spawn drop `0x88f918c8`, UpdateParallel `+0x1c` Think `0x88f91920`, Terminate `+0x28`, OnDamage / OnDead `+0x7c` / `+0x80`; PS3 SetInitParameter and Update are 4-byte blr = the Xenon `+0x10` / `+0x18` stubs. PS3 states stateWait / stateGround / stateJump / stateDead = Xenon 0 wait (`isTargetNear` = |dx|, |dy| < 128 and same room) / 1 crouch / 2 jump / 4 death; updateNearTargetTimer + isTargetInMyRoom = the lost timer (5 s). PS3-only `isSafePosition` (88 bytes): the shipped jump `0x88f91bd0` (decompile read) has only the wall / ceiling probes and the airborne test, no such branch, so nothing shipped is missed. No shots. No mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only (INFERRED): state 1 = stateGround, `0x88f919e8` = stateWait; no shader / data.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: none settled. Dead-object removal, draw depth / palette row and host box registration stay INFERRED: they are host wrapper reads (shared), nothing in the DLL class to cross-check and the PS3 `stateDead` / `ReleaseEnemy` bodies are unread.

## Behaviour (CONFIRMED from the DLL unless tagged; units px, seconds)
- **Load `0x88f91588`**: wall probes (-10, -12) / (10, -12), ceiling probe (0, -35), floor probe (0, 1), event masks `+0x44a0 = 0x24012`, `+0x44a4 = 0x4002`, gravity on (host walker gravity).
- **Init `0x88f916b0`**: dir from the facing vector (x >= 0: right, flip 0; else left, flip 2 = mirrored), body rect = frame 0's first box (the part is still on anim 0) -> `(-6, -29, 6, 1)`, then anim 1 looped, gravity on.
- **Think `0x88f91920`**: done -> nothing; death flag -> state 4; damaged-alive flag in state 0 -> state 1 (lost timer 0); then the state function (2 and 3 share one).
- **State 0 wait `0x88f919e8`**: entry clock 0, v.x = 0, anim 1, gravity on. Wakes (-> 1) when the target is in the same room as the object and |dx| < 128 and |dy| < 128 (target point +0x9c / +0xa0).
- **State 1 crouch `0x88f91ad0`**: same entry. clock += dt; lost timer (`+0x44e4`): 0 while the player is in the object's room, else += dt; lost > 5 s -> state 0; else clock > 0.1 s -> state 2.
- **State 2 jump `0x88f91bd0`**: entry: **facing**: Hard always, else with probability 60 % (callback (0, 10000) < 6000) the dir becomes toward the player (x diff >= 0 -> right), otherwise it keeps its dir; v = (dir x 80, -110), anim 0 not looped, host gravity off. Each update: v.y += 320 dt (own gravity); the wall probe on the motion side hit -> dir reverses, v.x = dir x 80; ceiling probe hit while rising -> v.y = 0; v.y > 0 and not airborne -> state 1. The lost timer runs as in state 1 (reset in the same room). So it hops toward the player: 55 px per hop (0.69 s), 0.1 s crouch between hops.
- **State 4 death `0x88f91df8`**: v = 0, part hidden, gravity and the four probes off, effect record (fumacom anim 5) at (x, y - 8), done.
- Stats are the EnemyParam row; the generic OnDeath `0x82247990` rewards run in the stage.

## Routines (checklist step 1)
DLL object 0x44e8 bytes; vtable `0x88f81d88` (own overrides read with `tools/dll_vt.mjs _scratch/dllpe2/DLL_FuHisyouka.pe 88f80000 88f81d88`); strings: list 0 `data/enemy/DLL_hisyouka/p_hisyouka.opd`, list 1 fumacom.

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)`, name "DLL_FuHisyouka" | `0x88f913f0` | `STATIC_CLASSES` | FAITHFUL |
| +0x8 | Load: probes, masks, gravity | `0x88f91588` | `_load_state` | FAITHFUL |
| +0xc | Init: dir, body rect, anim 1 | `0x88f916b0` | `_init_state` | FAITHFUL (depth / layer / palette from the part record, 2026-11-08) |
| +0x14 | spawn drop (+8 px per call) | `0x88f918c8` | `EnemyDllBase._spawn_drop` | FAITHFUL |
| +0x1c | Think | `0x88f91920` | `EnemyDllBase._think` + `_run` | FAITHFUL |
| states 0 / 1 / 2 / 4 | wait / crouch / jump / death | `0x88f919e8` / `0x88f91ad0` / `0x88f91bd0` / `0x88f91df8` | `_wait`, `_crouch`, `_jump`, `_dying` | FAITHFUL |
| +0x7c / +0x80 | damaged-alive / death flags | `0x88f91f70` / `0x88f91f80` | `_on_hit_alive`, `_on_death` | FAITHFUL |
| host | wrapper class `0x821e1960`, effect spawner `0x82259bf0` | exe | `EnemyDllBase`, `spawn_effect` | read in outline (DLC_ENEMIES.md) |

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. Removal of the dead hidden object (INFERRED removed); draw depth / palette row; host box registration (shared wrapper reads).

Read against the original side by side 2026-12-27 (M8/06): all states `0x88f919e8..0x88f91df8` in the raw code: same as ours.
