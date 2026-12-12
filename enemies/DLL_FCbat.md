# DLL_FCbat (Extra Stage "Origins" bat) (`DLL_FCbat`)

DLC enemy class (`DLL_*`), built 2026-11-06 from the DLL `Origins/dll/enemy/DLL_FCbat.dll` (base `0x88300000`; decompile `re/dllFCbat_decompiled.c`, annotated with `tools/dll_annot.mjs`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_FCbat` in the Origins `EnemyParam04.dat` (decoded 2026-11-06 with the base record layout, `tools/dlc_enemyparam.mjs`): bestiary picture 93, **HP 3, ATK 18, DEF 0, EXP 100**, no drops, element resist (-25, 0, -50, -25, 0, 0, 0, 50), ailment resist -100 x3 (CONFIRMED data). In-game name: unknown (no text decoded for the DLC picture). Placed by 00_10 (N and H). Sprites: `enemies_dlc/02/dll_fcbat/fcbat` (4 frames, anims 0 `wait`, 1 `fly`) and the shared `fccommon` set for the death flame. Godot: `godot/enemies/dll_fcbat/enemy_dll_fcbat.gd` (`EnemyDllFcBat`), test `tests/enemies/dll_fcbat_test.gd`, render `tests/tools/dll_fcbat_render.gd`.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param (bit 0 = variant, CONFIRMED), Init, facing, no sounds; 2026-11-08: no first-frame drop CONFIRMED (the base first update `0x82240cb0` drops after Init only when host `+0x11d` = DLL `+0x229` is set and feet probes are registered; Init's sync-out `0x822555b8(9)` copies it, DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal")
- [x] 3. State machine: all 5 states read (wait / swoop / fly / fade / death); the "flame ended" flag rec1 `+0x28` (2026-11-08): the sync-in `0x82254840` (category 0x80, every Think) writes `+0x28` = (part byte `+0x49` == 0) through DLL vt+0x2b0, and `+0x49` is the return of the anim advance `0x823d3330` inside the part draw `0x8225c688` (0 once the anim time reaches (length - 1) / 59.94 s): the DLL sees the end one update after the last frame starts = Godot's `animation_finished` at the end of the last frame (same update)
- [x] 4. Draw: pivot (0, 0), anim ids, sprite offset, flip, anim speed, layers read; 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 5, depth 25000; palette row = the variant (`set_palette_row`)
- [x] 5. Boxes: flags from the DLL (`0x40000029` / fade `0x40000008`), boxes = OPD frame boxes registered by the host `0x82256b88` (the sprite offset moves the box: CONFIRMED); 2026-11-08: the host registration `0x82256b88` is read (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): OPD frame box moved by the part point and the sprite draw offset, none while the part is hidden, flags = part words `+0x3c` | `+0x40` | host flags (bit `0x80` = element 2)
- [x] 6. Shots and child objects: none except the death flame (part 1, not a damage object; no breakable question)
- [x] 7. Effects: the death flame = FCcommon anim 3, non-looping, random mirror, a child node of the bat (freed with it; tested)
- [x] 8. Hit and death: `+0x84` -> DLL `vt+0x7c` (wakes a waiting bat), `+0x88` -> DLL `vt+0x80` (state 4) CONFIRMED; generic OnDeath `0x82247990` rewards run in the stage; stats from EnemyParam04 (HP 3); the death ends with vt+0x29c(1) = the wrapper respawn reset `0x82257160` (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"); Godot: `removed` until the zone respawns it
- [x] 9. Sounds: none (the DLL calls no sound callback; the host death path `0x82247990` plays none)
- [x] 10. Docs: this file, FACTS.md, DLC_ENEMIES.md; INFERRED items have lines in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fcbat_render.gd`: both variants, both facings, hang / swoop / fly / death flame; leaving the room blinks and removes it); effects-free test
- [x] 12. Tests pass (`dll_fcbat_test.gd` 27 checks, `bat_exe_test`, `stage_empty_stages_load_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; no lists, gravity 0 only (no effect); Godot: no lists; nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - Variant names (sine flier = blue bat, INFERRED): shipped param bit 0 = 0 sine flier, 1 straight
    - Palette row = variant (INFERRED): shipped row = variant
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees (2026-12-11): PS3 `DLL_FCbat` overrides Initialize / PostInitLoading / SetInitParameter / PreUpdate / UpdateParallel / Terminate / OnDamage / OnDead / GetOpdPath / ReleaseEnemy = Xenon (`vtable 0x88301d90`) +0x8 Load, +0xc Init, +0x10 set.dat param (`0x88311588`), +0x1c Think, +0x28 (`0x883117d0` = tail call to `vt+0x4cc`), +0x7c / +0x80 (`0x88312268 / 0x88312278`), +0x170 (`0x883114c8`), +0x4cc. The PS3 PreUpdate override has no Xenon branch: Xenon +0x14 is the empty `blr` `0x883117e0` (shared with +0x4 / +0x144 / +0x14c), harmless. No shots (rule 9: none). The row "+0x170 string table: NOT BUILT" is the OPD-path getter (`GetOpdPath`): the sprite names the Godot build loads.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names (`GetOpdPath` = the +0x170 table; `SetInitParameter` = the set.dat param hook); the PS3 `SetInitParameter` body (PPC, ELF in Ghidra) could show what the variant bit means in PS3 terms, but names of the variants are not code data, so no gain.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: none settled. Variant names (sine flier = blue bat) are a fan-game name, not in code; palette row = variant is a draw-time value from the exe wrapper (host `+0x11a`), not demo-readable data. Both stay INFERRED.

## Behaviour (CONFIRMED from the DLL unless tagged; units px, seconds)
Object fields: `+0x44c0` state, `+0x44d0` entered, `+0x44d1` done, `+0x44d2` damaged flag, `+0x44d3` death flag, `+0x44cc` dir (+-1), `+0x44c8` clock, `+0x44d4` phase, `+0x44d8` swoop time, `+0x44dc/e0` acceleration, `+0x44e8` variant (set.dat param bit 0, `vt+0x10` `0x88311588`), `+0x230` Hard, `+0x21f` home room, `+0x220` room at the target, `+0x221` room at the bat.
- **Think `0x883117e8`**: skipped once `done`. Death flag -> state 4. Damaged flag while in state 0 -> state 1. Then the state function.
- **State 0 wait `0x883118e8`**: hangs (anim 0, vel 0, home room = room of the bat). Wakes (state 1) when it shares the target's room and `-27 < target.y - y < 96` and `|target.x - x| < 160` (`0x88301d28 / 0x88301d18 / 0x88301d14`; both facings the same, no facing test).
- **State 1 swoop `0x883119c8`**: dir = +1 when `target.x >= x` else -1 (the bat faces it); d = clamp(target.y - y, 8, 96); n = (d - 8) / 88; T = n x 0.7 + 0.3 (Hard n x 0.4 + 0.3); anim 1 frozen (speed 0, first fly frame); v = (0, 2d / T), acceleration (dir x s / T, -2d / T^2) with s = 90 (Hard 120): it drops d px while the horizontal speed ramps to s. Variant 0 lowers the sprite by sin(pi/2 x t/T) x 16 px. At T: v = (dir s, 0), variant 0 offset 16, state 2.
- **State 2 fly `0x88311dd8`**: v = (dir s, 0), anim speed 1 (flaps), variant 0 bobs the sprite offset 16 cos(2 pi phase / P) with P = 1.0 (Hard 0.5); variant 1 flies straight with no offset. When the room of the bat differs from the home room -> state 3.
- **State 3 fade `0x88311fa0`**: same motion, flags `0x40000008` (contact only, no hurt box), the visible byte flips every update for 0.3 s, then the host removal (`vt+0x29c(1)`).
- **State 4 death `0x883121c0`**: part 0 hidden, part 1 shown, v = 0; finished when the host reports the flame anim ended -> removed.
- Variants: param bit 0 = 0 sine flier (blue bat in the NES game, INFERRED name), 1 straight. Palette row = variant (INFERRED).

## Routines (checklist step 1)
DLL object 0x44ec bytes; vtable `0x88301d90` (the base-class accessors are DLL-local thunks, [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Read with `tools/dll_vt.mjs _scratch/dllpe/DLL_FCbat.pe 88300000 88301d90`.

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)` | `0x883113f0` (ctor `0x883123f8`, name string "DLL_FCbat") | `STATIC_CLASSES` | FAITHFUL (object size 0x44ec) |
| +0x0 | destructor | `0x88311518` | free | FAITHFUL |
| +0x8 | Load: parts (0, 1, 0) + (3, 0, 1), flags | `0x883115a0` | `setup`, `_dying` | FAITHFUL |
| +0xc | Init: dir / flip from the facing, flags, part layer / depth, random flame mirror | `0x883116a0` | `_init_state` | FAITHFUL (depth `+0x43fe` not replicated) |
| +0x10 | set.dat param (bit 0 -> `+0x44e8`) | `0x88311588` | `param`, `variant` | FAITHFUL |
| +0x1c | Think (state dispatch) | `0x883117e8` | `_think` | FAITHFUL |
| state 0..4 | wait / swoop / fly / fade / death | `0x883118e8` / `0x883119c8` / `0x88311dd8` / `0x88311fa0` / `0x883121c0` | `_wait`, `_swoop`, `_fly`, `_fade`, `_dying` | FAITHFUL |
| +0x7c / +0x80 | damaged-alive / death flags | `0x88312268` / `0x88312278` | `_on_hit_alive`, `_on_death` | FAITHFUL |
| +0x58 | take pending event id (`+0x34`) | `0x88311370` | - | NOT BUILT (never set by the bat) |
| +0x170 | string table (2 entries) | `0x883114c8` | - | NOT BUILT (names for the host) |
| thunks | accessors of the shared DLL base class | `0x88310040..0x88310d..`, `0x88313b38..0x88313a40` | - | n/a (host plumbing, [DLC_ENEMIES.md](../DLC_ENEMIES.md)) |
| host | wrapper class `0x821e1960`: sync-in `0x82254f80`, sync-out `0x822555b8`, draw `0x82253d50`, boxes `0x82256b88`, Think `0x82252e88` | exe | `EnemyBase` | read in outline (DLC_ENEMIES.md) |

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. (Closed 2026-11-08: no drop, CONFIRMED: Init's sync-out copies `+0x229` = 0 into host `+0x11d` before the base drop test `0x82240cb0`.)
2. (Closed 2026-11-08: rec1 `+0x28` = part `+0x49` == 0 from the sync-in `0x82254840`; see step 3.)
3. (Closed 2026-11-08: palette row = sprite `+0x54` shift of the variant, layer 5, depth 25000; DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal".)
4. (Closed 2026-11-08: the box getter `0x823d34e0` adds the sprite draw offset, so the variant 0 bob moves the host box; DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal".)
5. In-game name / bestiary text of the DLC enemies (picture 93): the DLC text package is not decoded for it.
