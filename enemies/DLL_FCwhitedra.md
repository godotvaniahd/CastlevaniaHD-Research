# DLL_FCwhitedra (Extra Stage "Origins" white dragon, wall-mounted 6-segment neck) (`DLL_FCwhitedra`)

DLC enemy class (`DLL_*`), built 2026-11-06 from the DLL `Origins/dll/enemy/DLL_FCwhitedra.dll` (base `0x88600000`, PE `_scratch/dllpe/DLL_FCwhitedra.pe`, decompile `re/dllFCwhitedra_decompiled.c`, annotated `_scratch/dllann/FCwhitedra.c`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_FCwhitedra` in `EnemyParam04.dat` (via `StageObjects._dlc_stats`). In-game name: unknown. Placed by 00_10 (N and H) as 3 `enemies[]` entries. Sprites: `enemies_dlc/02/dll_fcwhitedra/fcwhitedra` (own OPD): anim 0 `dragon head close`, 1 `dragon head open` (frame 1 for 39 ticks, frame 0 for 26), 2 open keep (unused), 3 `body` (frame 2), 4 `fireball` (unused: the breath is the shared FCcommon fireball); flames = FCcommon anim 3 (head) / anim 2 (segments). Godot: `godot/enemies/dll_fcwhitedra/enemy_dll_fcwhitedra.gd` (`EnemyDllFcWhitedra`), test `tests/enemies/dll_fcwhitedra_test.gd`, render `tests/tools/dll_fcwhitedra_render.gd`.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param unused (`+0x222` = 0 is the palette variant); Load / Init read (**no gravity, no probes**; part 0 anim 0, 6 body + 7 flame parts, dir from the facing vector, flames hidden, random flame flips); the spawn nudge (`vt+0x14`) read and built; placed on 00_10 (`STATIC_CLASSES` + `DLC_SPRITES`, probe: not skipped); no sounds
- [x] 3. State machine: states 0..4 read and built, the neck chain `0x886122c0` ported pass by pass; every constant from the listing
- [x] 4. Draw: head offset (head x, head y + 4), segments at their chain points, head flame 4 dir further out, parts flip 2 when dir >= 0; part offsets taken as world offsets (not mirrored; the DLL signs head x with dir itself); 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 5, depth 25000 on its parts **Applied in the code (`part_layer` / `part_depth` / palette row 0) and ticked 2026-11-09.**
- [x] 5. Boxes: head = OPD frame boxes of part 0. The box getter `0x823d34e0` adds the sprite draw offset (CONFIRMED 2026-11-08). The host adds the chain offset (CONFIRMED below); the 6 segments are region records (flags `0x40000041`, rect x +- 4, y - 2 .. y + 8 around the segment point) = contact damage only, no HP / hurt box of their own: the host registers the body box through the same region call `0x823c4c40` with `0x40000009`, and the hittable side is flag bit 3 (8), clear on the segments
- [x] 6. Shots: the breath = the shared fireball spec (type 8, id 0x17, flags `0x4000010a`: **breakable yes**, bit 3) = `DllShotFireball` (built); from `(x + head x + 4 dir, y + head y + 4)` toward the player when the player is in front; Normal every 2nd mouth opening, Hard every opening with 2 more at +-30 deg; no other child object
- [x] 7. Effects: death = head flame (FCcommon anim 3) + 6 segment flames (anim 2, random flips), children freed with the owner (tested)
- [x] 8. Hit and death: `vt+0x7c` -> `+0x44d2` (state 0 -> 1, state 3 -> 2, lost timer 0), `vt+0x80` -> `+0x44d3` -> state 4; removed at the head flame's end (`+0x44d1`)
- [x] 9. Sounds: none (no function of the class calls a sound callback)
- [x] 10. Docs: this file, DLC_ENEMIES.md, FACTS.md; INFERRED items have lines in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fcwhitedra_render.gd`: wall nudge, extension, mirrored neck, breath, death) + effects-free test
- [x] 12. Tests pass (`dll_fcwhitedra_test.gd`; `dll_*_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; no lists, no gravity call; Godot: no lists (its `set_gravity(false)` has no effect); nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - Extend-state trigger on the frame id (states 1..4 table): shipped as the frame-id trigger.
    - Helper host box follows the chain offset (`seg_regions`): shipped as the offset-following box.
  - [x] b. Shipped behaviour cross-checked against the PS3 class `DLL_FCwhitedra` (2026-12-11, vtable map + symbol index, PS3 `stateActive` 0x1590 read with `tools/ppcdis.mjs`, Xenon decompile as the judge): **agrees, no fix.** Overrides map onto the Xenon routines: SetCreateShotParamList = vt+4 `0x886115d8` (fireball (8, 0x17) preload), Initialize / PostInitLoading = Load `0x88611698` / Init `0x886117e0`, PreUpdate = spawn nudge `0x88611ad0`, UpdateParallel = Update `0x88611b38`, postUpdateParallelProcess (460 B) = parts + regions `0x88612558`, calcBodyOffset = chain `0x886122c0`, createFireball = breath `0x886127a0`, OnDamage / OnDead = vt+0x7c / vt+0x80; no PS3 OnRebirth (Reset = base). PS3 states Wait / Boot / ActiveWait / Active / Dead = Xenon 0 / 1 extend / 3 idle / 2 attack / 4 death; isTargetNear + isTargetInMyRoom = the view test `0x88612240`. **Rule 9**: the breath is the shared `Shot_Dll_FCfireball` (breakable, see DLL_FCbigbat.md PS3-dll-fcbigbat-1); built. PS3 `stateActive` logic = Xenon state 2: the head part's `+0x08` field compared with 0 / 1 (value 0 clears the open flag, value 1 with the flag clear sets it), then Hard (virtual at slot 17 = Xenon `vt+0x40`) -> breath every opening, else counter `(n + 1) mod 2` and breath at 0
  - [x] c. More the demo can give for this file: **names** (stateBoot / stateActiveWait / stateActive / calcBodyOffset / createFireball / updateAnimeSet + the `AnimeSet` data struct at `.rodata` 0x1b754) for the routines table; the compiled `stateActive` shows the trigger compares a 0 / 1 field at part offset +8 (same as Xenon), no value tables beyond what the Xenon decompile already gives
  - [x] d. The PS3 slot comparison identified the active state. The Xenon wrapper confirms the frame-id trigger and head collision path below.

## Behaviour (CONFIRMED from the DLL unless tagged; px, seconds)
Fields: `+0x44c0` state, `+0x44c4` previous state, `+0x44c8` timer, `+0x44cc` dir, `+0x44d0` entered, `+0x44d1` done, `+0x44d2` damaged, `+0x44d3` death, `+0x44d4` nudge done, `+0x44e0 / +0x44e4` head offset, `+0x44e8` head moving, `+0x44f4 / +0x44f8 / +0x44fc` (+ 20 k) segment x / y / pulled flag, `+0x4564` bob target, `+0x4568` mouth-open flag, `+0x456c` breath counter, `+0x4570` lost timer. Parts (0x84 B each): 0 head, 1 head flame, then body k = 2 + 2k, flame k = 3 + 2k.
- **Load `0x88611698`**: part 0 anim 0 looped, part 1 FCcommon anim 3, 6 x (body anim 3 looped, FCcommon anim 2); event 4 mask `0x24012`, event 0 mask 0; gravity never raised.
- **Init `0x886117e0`**: dir from the facing vector (x >= 0 -> +1, flip 2); every part flip = that; head offset (0, 4); flames hidden, random flips (rand(0, 1000) < 500 -> 2); layers 5.
- **Spawn nudge `0x88611ad0`** (vt+0x14): with no registered probe lists "airborne" = no floor point under the object: airborne -> x -= dir per call; the call that finds it not airborne ends it with x += 4 dir (then the shared x -= dir): the dragon creeps back into the wall behind it and stops 3 px out.
- **View test `0x88612240`**: same room, `dir (target x - x) > 0`, `|dx| < 208`, `|dy| < 176`.
- **Update `0x88611b38`**: done -> nothing. Death -> state 4. Damaged (not dead): state 0 -> 1, state 3 -> 2, lost timer 0. Every update the chain + parts + regions run (`0x88612558`).
- **State 0**: waits; view test -> 1. **State 1 (`0x88611ca0`)**: head x = dir x 44 x clamp(t / 1.0) (Hard 0.5 s), at the end state 2. **State 2 (`0x88611da8`)**: entry (unless coming from 3) timer = 0.5 (Hard 0.3), part 0 anim 1; every 0.5 s (Hard 0.3) bob target = (target y - y) + rand(-48, -16); the head's y chases it at 50 px/s (Hard 100); when the head frame id is 1 (mouth open) and the flag was clear: set it; Normal: counter = (counter + 1) mod 2, breath only when 0 (every 2nd opening); Hard: every opening; frame id 0 clears the flag; no view for 5 s -> state 3 (view resets the timer). **State 3 (`0x88611fe0`)**: anim 0, bob target = rand(-48, 48) every 0.5 s (Hard 0.3), same chase; view -> state 2. **State 4 (`0x88612150`)**: part 0 and bodies hidden, flames shown; done at the head flame's end.
- **Breath `0x886127a0`**: only when `dir x (target - spawn point).x >= 0`: spec {pos (x + head x + 4 dir, y + head y + 4), v = target - pos, type 8, id 0x17, facing flag dir < 0, power `vt+0x260`, flags `0x4000010a`, depth, life 5}; Hard + two with v rotated +-30 deg (0.5236 rad).
- **Chain `0x886122c0`** (literal port, `_chain`): segment x = (5 - k) x head x / 11 x 2 (k = 0..4, k = 5 stays 0 at the wall); y links: flagged links move up at the bob speed; then passes keep neighbours within 8 px (head <-> seg 0 band, down the chain 0..4, up the chain 5..1 clearing the flag, the moving head clamped to seg 0, seg 0 clamped to the head, down again). Sprite offsets: head (head x, head y + 4), head flame (head x + 4 dir, head y + 4), body / flame k at the segment point.
- **Regions** `0x88612558`: 6 records (flags `0x40000041`) rect x - 4 .. x + 4, y - 2 .. y + 8 around (own + segment point).
- Reset (`vt+0x144`) = the base no-op: the host re-runs Load + Init (Godot `_reset`).

## Shots (rule 9)
The breath is `DllShotFireball` ([DLC_ENEMIES.md](../DLC_ENEMIES.md) "Shot (8, 0x17)"): spec flags `0x4000010a` bit 3 set = **breakable**; built with `hurt_rect()` + `take_player_hit()`. The 6 segment regions are not objects.

## Routines (checklist step 1)
vtable `0x88601dc8` (`node tools/dll_vt.mjs _scratch/dllpe/DLL_FCwhitedra.pe 88600000 88601dc8`).

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)` | `0x886113f0` (ctor `0x886114a0`) | `STATIC_CLASSES` | FAITHFUL |
| +0x4 | preload spec (8, 0x17) | `0x886115d8` | - | n/a |
| +0x8 | Load | `0x88611698` | `_load_state` | FAITHFUL |
| +0xc | Init | `0x886117e0` | `_init_state` | FAITHFUL (layer 5, depth 25000, palette row 0) |
| +0x14 | spawn nudge | `0x88611ad0` | `_spawn_drop` | FAITHFUL |
| +0x1c | Update | `0x88611b38` | `_think` + `_run` | FAITHFUL |
| states 1..4 | extend / attack / idle / death | `0x88611ca0` / `0x88611da8` / `0x88611fe0` / `0x88612150` | `_extend`, `_attack`, `_idle`, `_dying` | FAITHFUL (frame-id trigger confirmed) |
| helper | view test | `0x88612240` | `_view` | FAITHFUL |
| helper | chain | `0x886122c0` | `_chain` | FAITHFUL |
| helper | parts + regions | `0x88612558` | `_chain_pose`, `seg_regions` | FAITHFUL (host box follows offset confirmed) |
| helper | breath | `0x886127a0` | `_breath` | FAITHFUL |
| +0x7c / +0x80 | damaged / death flags | `0x88612780` / `0x88612790` | `_on_hit_alive`, `_on_death` | FAITHFUL |

## Breath timing and head collision (2026-12-14, CONFIRMED)

- The host sync-in `0x82254840` calls `0x823d4098`, which accumulates OPD step durations against sprite tick `+0x14` and returns the first halfword **of the selected 0x15-byte step**. Its index is only the loop counter. Host category 0x80 sends the result in r8 to DLL `vt+0x2b0` (`0x886107b0`), which stores it at record `+8` (`0x886107e8`). The tick itself goes at `+4`. Thus PS3 `stateActive` / Xenon `0x88611da8` detects **entry into frame 1**, the first step of anim 1 (39 ticks), and rearms on frame 0 (26 ticks). The existing Normal parity and Hard rules apply on opening.
- Load `0x88611698` selects custom body part 0 in the DLL list. `0x88612558` writes (head x, head y + 4) at part `+0x40/+0x44`. Host sync-out `0x82255ea0` adds DLL getters `+0x3bc` (`0x88610e80`, that offset) and `+0x3b8` (`0x88610f50`, secondary offset), then stores the sum through host part `+0x38` (`0x8223f8c8`). The custom region path `0x82256ab0` / `0x82256b88` translates the scaled frame box by part `+0x48` (`0x8223f960`), which adds that stored offset to the root. This moves the head hurt box with the chain. The six separate segment records still deal contact damage only.

Read against the original side by side 2026-12-27 (M8/06): all states and the chain `0x88611b38..0x886127a0` in the raw code: same as ours.
