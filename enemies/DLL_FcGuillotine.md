# DLL_FcGuillotine (Extra Stage "Origins" spiked crusher on a chain) (`DLL_FcGuillotine`)

DLC enemy class (`DLL_*`), built 2026-11-06 from the DLL `Origins/dll/enemy/DLL_FcGuillotine.dll` (base `0x88c80000`, PE `_scratch/dllpe/DLL_FcGuillotine.pe`, decompile `re/dllFcGuillotine_decompiled.c` (lacks the leaf functions: set.dat param, Init and Update are read from the listing with `tools/ghidra/ppcd.py`), annotated `_scratch/dllann/FcGuillotine.c`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_FcGuillotine` in `EnemyParam04.dat`: bestiary picture 87, **HP 9999, ATK 100, DEF 0, every resist 100 (immune: 1 damage per hit)** (CONFIRMED data). In-game name: unknown. Placed by 00_10 (N and H) as 3 `enemies[]` entries at y 2678: params 130 (`0x82`: variant 2, speed 0.8), 0 (variant 0), 1 (variant 1). Sprites: `enemies_dlc/02/dll_fcgilo/fcgilo` (own OPD, 8 frames of a 32 px wide chain + spiked bar growing 16..72 px): anims 0 `down1` (8 frames x 3 ticks), 1 `up1` (8 frames, 3 / 4 / 12 / 13 / 14 / 15 / 15 / 15 ticks), 2 `down2` (7 x 3), 3 `up2` (6 frames, 12..15), 4 `down3` (5 x 3), 5 `up3` (4 frames, 13 / 14 / 15 / 15). Godot: `godot/enemies/dll_fcguillotine/enemy_dll_fcguillotine.gd` (`EnemyDllFcGuillotine`), test `tests/enemies/dll_fcguillotine_test.gd`, render `tests/tools/dll_fcguillotine_render.gd`.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param decoded (`0x88c91548`: variant = p & 0xf with 0 / 1 / 2, others 0; speed = ((p >> 4) & 0xff) x 0.1, 0 -> 1.0); Load / Init read (**no gravity, no spawn drop, event masks 0**, no flip: the DLL never reads the facing vector); placed on 00_10 (`STATIC_CLASSES` + `DLC_SPRITES`, probe: 3 counted as `fcgilo`, not skipped); no sounds
- [x] 3. State machine: 2 states read from the listing (0 = down anim playing, 1 = up anim playing; the swap happens when the host reports the anim end)
- [x] 4. Draw: anim by variant, part never mirrored, part speed = `+0x44c8`; 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 3, depth 5000 (behind the other enemies), palette 0
- [x] 5. Boxes: the OPD frame box of the current frame (the 8 px spiked edge at the bottom: y 8 .. 72 below the object point by frame) is the host body box = hurt + contact (flags `0x300a1`: bit 0 hurt, `0x20` / `0x80` element bits, `0x10000` percent attack, `0x20000`); Load calls `vt+0x230(25, Hard 50)` = DLL `+0x1f0` = host ATK `+0xa8` (sync-out, CONFIRMED 2026-11-08), which the box registration uses as its power, so the touch damage is **25 % (Hard 50 %) of the player's max HP** and the EnemyParam ATK 100 is replaced. The class pushes no region records of its own
- [x] 6. Shots and child objects: none (no spec, no region record). **Rule 9: nothing to break.**
- [x] 7. Effects: none (no flame: the class has no part 1)
- [x] 8. Hit and death: no damaged / death handler (`vt+0x7c` / `vt+0x80` = the stub `0x88c91350`); the row has HP 9999 and 100 % resists, so a death is not reachable in play; built as removed at once, hidden, no effect on death (INFERRED, as DLL_FuHbsr); 2026-11-08: the host never removes a DLL enemy (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal") and with the stub nothing hides it, so a killed blade would stay drawn; open: what the host does at HP 0 besides the rewards (sync-out `0x822555b8`: `0x82247990` + `+0x1d2`); **ticked 2026-11-09: the row (HP 9999, 100 % resists) makes a death unreachable in play, so there is nothing to replicate; the host base kill (`0x822404d8`: `vt+0x98`, `+0x1d2` = 1, HP 0) would leave the blade standing, the debug `kill()` hides it (stand-in)** (unreachable in play; roadmap ENEMY_ROUTINES.md line closed 2026-11-15)
- [x] 9. Sounds: none (the class calls no sound callback)
- [x] 10. Docs: this file, DLC_ENEMIES.md, FACTS.md; INFERRED items have lines in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fcguillotine_render.gd`: the three variants falling and rising, death; nothing left after 5 s); no effect objects to free
- [x] 12. Tests pass (`dll_fcguillotine_test.gd`, `stage_dlc_dll_load_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; no lists, no gravity call; Godot: no lists; nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - Death: removed at once, hidden, no effect on death (as DLL_FuHbsr; death not reachable in play): shipped as written.
    - Load power setter (`+0x8`): shipped as the table row (FAITHFUL).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix. **Agrees (2026-12-11)**: PS3 `DLL_FcGuillotine` overrides Initialize (= Load `+0x8`, the power setter `vt+0x230(25)` lives here), PostInitLoading (= Init `+0xc`), SetInitParameter (= `+0x10` set.dat param `0x88c91548`), UpdateParallel (= Update `+0x1c` `0x88c91768`), Terminate, GetOpdPath, ReleaseEnemy; **no OnDamage / OnDead** (= the Xenon stub `0x88c91350` at `+0x7c` / `+0x80`) and **no PreUpdate** (no spawn drop, event 4 = 0), exactly the table: so the shipped death is the base's and unreachable at HP 9999 / resist 100 (no DLL death path exists for Godot to miss).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only. `+0x10` = SetInitParameter (the set.dat variant / speed word), `+0x1c` = UpdateParallel; confirms the class has no death / damage handler of its own. No shader or data.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: (1) death: no PS3 OnDamage / OnDead and the Xenon `+0x7c` / `+0x80` stub `0x88c91350` = the DLL has no death handler (CONFIRMED); what remains "stand-in" is only the host base kill at HP 0, unreachable at HP 9999 / resist 100, so nothing to replicate. (2) Power setter: sits in the Load (PS3 Initialize) as read, `vt+0x230(25, Hard 50)` -> host ATK `+0xa8` already CONFIRMED 2026-11-08; the table's "INFERRED" tag on the setter can be read as CONFIRMED.

## Behaviour (CONFIRMED from the listing unless tagged; ticks = 1/60 s)
Fields: `+0x44c0` state, `+0x44c4` variant, `+0x44c8` anim speed (float).
- **set.dat param `0x88c91548`** (`vt+0x10`, called before Load): `+0x44c4` = p & 0xf (0 -> 0, 1 -> 1, 2 -> 2, anything >= 3 -> 0); `+0x44c8` = ((p >> 4) & 0xff) x 0.1, or 1.0 when that byte is 0.
- **Load `0x88c915c0`**: part 0 = `vt+0x388(id, loop 0, list 0)` with id 4 (variant 0), 2 (variant 1), 0 (variant 2) = the "down" anim; hit flags `0x300a1`; power `vt+0x230(25)` (Hard 50, UNK `0x88c81cd4` / `0x88c81cd8`); event masks 0; gravity never raised.
- **Init `0x88c916e8`**: part loop byte 0, depth `+0x14` = ushort(`+0x43fe`) x 0.001 x 2 + 5000, visible 1, anim speed `+0x10` = `+0x44c8`. No layer, flip or offset is written.
- **Update `0x88c91768`**: state 0: when the host-written anim-ended flag (part `+0x28`) is set: anim = 5 / 3 / 1 by variant (up), part `+0x1c` = 1, time `+0x54` = 0, ended flag and `+0x2b` cleared, state 1. State 1: ended -> anim 4 / 2 / 0 (down), same resets, state 0. So the blade falls fast (3 ticks per frame), rises slowly (12..15 ticks per frame) and repeats forever; the anim speed scales both. Down / up lengths: variant 0 (anims 4 / 5) 15 / 57 ticks, variant 1 (2 / 3) 21 / 82, variant 2 (0 / 1) 24 / 89 (divided by the speed; the placed 130 = 0.8).
- Reset (`vt+0x144`) = the base no-op: the host re-runs Load + Init (Godot `_reset`).

## Routines (checklist step 1)
vtable `0x88c81d30` (`node tools/dll_vt.mjs _scratch/dllpe/DLL_FcGuillotine.pe 88c80000 88c81d30`).

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)` | `0x88c913f0` (ctor, "DLL_FcGuillotine") | `STATIC_CLASSES` | FAITHFUL |
| +0x0 | destructor | `0x88c914d8` | free | FAITHFUL |
| +0x8 | Load | `0x88c915c0` | `_load_state` | FAITHFUL (power setter INFERRED) |
| +0xc | Init | `0x88c916e8` | `_init_state` | FAITHFUL (depth / layer from the part record, 2026-11-08) |
| +0x10 | set.dat param | `0x88c91548` | `setup` (variant, speed) | FAITHFUL |
| +0x1c | Update | `0x88c91768` | `_run` | FAITHFUL (anim end = own clock, host flag) |
| +0x7c / +0x80 | damaged / death | `0x88c91350` (stub) | `_dying` | INFERRED (removed at once) |

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. (Closed 2026-11-08: `vt+0x230` sets the host ATK `+0xa8`: percent attack 25 / 50 vs the row ATK 100.) part draw depth and palette (wrapper reads); host removal on death (unreachable at HP 9999 / resist 100).

Read against the original side by side 2026-12-27 (M8/06): param, Load `0x88c915c0`, Init and Update against the listing notes: same as ours.
