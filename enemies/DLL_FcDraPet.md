# DLL_FcDraPet (Extra Stage "Origins", invisible trigger object in the Dracula room) (`DLL_FcDraPet`)

DLC enemy class (`DLL_*`), built 2026-11-06 from the DLL `Origins/dll/enemy/DLL_FcDraPet.dll` (base `0x88c00000`, PE `_scratch/dllpe/DLL_FcDraPet.pe`, decompile `re/dllFcDraPet_decompiled.c`, annotated `_scratch/dllann/FcDraPet.c`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_FcDraPet` in `EnemyParam04.dat`: bestiary picture 86, **HP 9999, ATK 0, DEF 0, every resist 100** (CONFIRMED data). In-game name: unknown ("Dra" + "Pet": the name of the class only). Placed by 00_10 (N and H) as 1 `enemies[]` entry at (1100, 550), param 0. **It has no sprites**: the class creates no part record (Load never calls `vt+0x388`), so there is nothing to draw and no OPD exists for it (the earlier guess "a part of FCdracula" is moot: it needs none). Godot: `godot/enemies/dll_fcdrapet/enemy_dll_fcdrapet.gd` (`EnemyDllFcDraPet`; the FCcommon OPD is only loaded as a stand-in for the base class and never shown), test `tests/enemies/dll_fcdrapet_test.gd`.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param none (the stub `0x88c11540`), Init stub; Load `0x88c11520` only writes the event masks (**event 4 = 0, event 0 = 2, events 1 / 2 / 3 = 0**); no gravity, no probes, no drop, no facing use; placed on 00_10 (`STATIC_CLASSES` + `DLC_SPRITES` to the FCcommon sprites, probe: 1 counted, not skipped); no sounds
- [x] 3. State machine: one latch byte `+0x44c0` (0 -> 1 when the player is in the same room), read from `0x88c11558` (the pre-think `vt+0x18`; the Update `vt+0x1c` is the stub)
- [x] 4. Draw: nothing (no part record), no palette, no depth
- [x] 5. Boxes: none (the host body box comes from the OPD frame boxes of part 0, which does not exist); flags never set (the wrapper default)
- [x] 6. Shots and child objects: none. **Rule 9: nothing to break.**
- [x] 7. Effects: none
- [x] 8. Hit and death: no damaged / death handler (stubs); with no box it cannot be hit at all (and HP 9999 / resist 100 would not allow a kill anyway); built as removed at once on `kill()` (INFERRED). Byte `+0x3e` (`vt+0x34`) is raised by the pre-think once the latch is set; the wrapper's Update `0x82252a68` reads it **only when the host boss flag `+0xec` is set** (then it sets host `+0xf3f8`, calls `0x82599f08(0)` (session state of the object `[0x8291d9d0]`) and `0x82224210(5, 0)` (Xbox Live user contexts via `0x82655dc0`)); nothing in the wrapper writes `+0xec` for DLL enemies and the DLL never does, so the hook is INFERRED never to run for this class (the host `+0xec` could still be set by a host callback the DLL calls, none read). What `+0x3e` / `+0x3f` mean for the boss classes and what the host context 5 is: unread; **ticked 2026-11-09: the object cannot be hit (no box) and its row (HP 9999, resists 100 %) could not be killed anyway, so the death path is unreachable in play and there is nothing to replicate; the `kill()` removal is a debug-only stand-in** (roadmap ENEMY_ROUTINES.md line closed 2026-11-15: no gameplay output)
- [x] 9. Sounds: none
- [x] 10. Docs: this file, DLC_ENEMIES.md, FACTS.md; INFERRED items have lines in ENEMY_ROUTINES.md
- [x] 11. Render: nothing to look at (no part, no effect object): the test asserts the sprite stays hidden, no boxes, no leftover nodes
- [x] 12. Tests pass (`dll_fcdrapet_test.gd`, `stage_dlc_dll_load_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; no lists, no gravity call; Godot: no lists; nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - Removal on `kill()`: shipped = removed at once (debug-only stand-in; death unreachable, no box).
    - Boss flag hook (`+0x3e`, wrapper `+0xec`) never runs for this class: shipped = not built.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix. **Agrees (2026-12-11)**: PS3 `DLL_FcDraPet` overrides only Initialize / PostInitLoading / Update (slot 7 = Xenon slot 6 = the pre-think `+0x18` `0x88c11558`, the only logic) / Terminate / ReleaseEnemy; no UpdateParallel (= Xenon `+0x1c` stub), no PreUpdate (= `+0x14`, event 4 mask 0, no drop), no OnDamage / OnDead (= the stubs `+0x7c` / `+0x80`), no draw: exactly Godot (`_think` latch, no part, no box, kill() stand-in unreachable). The a-item "boss hook never runs" is stale: the Open section (2026-11-15) shows `+0x3d` = 1 -> host `+0xec`, and Godot builds it (`boss = true`, `fight_started_3e()`, `enemy_dll_fcdrapet.gd:11`, `:35`).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only. The Xenon "pre-think `+0x18`" is PS3 `DLL_FcDraPet::Update(float)` (the class's one logic method) and Load / Init are Initialize / PostInitLoading; PS3 has no OnDamage / OnDead / draw override. Nothing else (no sprites, no data).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: (1) `kill()` removal: the PS3 class has no OnDamage / OnDead and the Xenon `+0x7c` / `+0x80` are the stub `0x88c11540`, so there is no DLL death path (CONFIRMED by the Xenon vtable; a debug-only stand-in, unreachable at HP 9999 / box-less). (2) Boss hook `+0x3e`: SUPERSEDED, it runs (`+0x3d` = 1 -> host `+0xec`, Open 1, built as `boss = true`); the a-line is stale.

## Behaviour (CONFIRMED from the listing)
- **Load `0x88c11520`**: `+0x44a0 = 0` (event 4), `+0x44a4 = 2` (event 0), `+0x44a8 = +0x44ac = +0x44b0 = 0` (events 1, 2, 3). Nothing else: no parts, no flags, no power, no gravity.
- **Pre-think `0x88c11558`** (`vt+0x18`, wrapper slot `+0x6c` `0x82252de8`, every frame while active): if `+0x44c0` is 0 and the DLL's own room byte `+0x221` equals the target's room `+0x220` -> `+0x44c0 = 1` (a latch: it never clears). Then, if `+0x44c0` is set and `vt+0x34()` (byte `+0x3e`) is 0 -> `+0x3e = 1`. So a frame after the player first enters the room the byte is up for good.
- Update `vt+0x1c`, Init `vt+0xc`, set.dat param `vt+0x10`, damaged `vt+0x7c`, death `vt+0x80` and Reset `vt+0x144` are the stub `0x88c11540` (`blr`).

## Routines (checklist step 1)
vtable `0x88c01d00` (`node tools/dll_vt.mjs _scratch/dllpe/DLL_FcDraPet.pe 88c00000 88c01d00`).

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)` | `0x88c113f0` (ctor, "DLL_FcDraPet") | `STATIC_CLASSES` | FAITHFUL |
| +0x0 | destructor | `0x88c114b0` | free | FAITHFUL |
| +0x8 | Load (masks) | `0x88c11520` | `setup` | FAITHFUL |
| +0xc / +0x10 / +0x14 / +0x1c / +0x7c / +0x80 / +0x144 | stubs | `0x88c11540` | - | n/a |
| +0x18 | pre-think (room latch, `+0x3e`) | `0x88c11558` | `_think` | FAITHFUL |
| host | `+0x3e` hook (boss-flagged only) | `0x82252a68` -> `0x82599f08` / `0x82224210` | `EnemyDllBase._boss_music_poll` (`boss` = true, `fight_started_3e()` = `signal_raised`) | FAITHFUL (2026-11-15; online presence `0x82224210` unbuilt) |

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. ~~Whether anything sets the host boss flag `+0xec` for a DLL enemy~~ Answered 2026-11-15: the wrapper ctor copies the DLL `+0x3d` flag to host `+0xec` (`0x82250e70`); **FcDraPet sets `+0x3d` = 1 itself** (ctor `0x88c113f0`), so it is a host boss (`+0xec`): its `+0x3e` (player in its room) starts the stage boss cue through `0x82252a68`, it takes the boss statScale row, and as spawn 1 of 00_10 (after FcDracula) it is not the stage-record boss (stages/00_10.md step 7).

Read against the original side by side 2026-12-27 (M8/06): pre-think `0x88c11558` (the only own state code): same as ours.
