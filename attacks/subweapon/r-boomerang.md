# R. Boomerang (DLC subweaponset local 13, id 1564)

Kind: subweapon (DLC shot DLL). Used by: Jonathan, Julius, Richter, Simon (equip mask `o20` = 0x21c, char ids 3 / 4 / 5 / 10). Data row: `assets/json/subweaponset_dlc_named.json` local 13 (global id 1564), game text: "A "boomerang" used by an ancient vampire hunter.". Shared notes (records, sprites, fan cross-check): [RETRO_SUBWEAPONS.md](../../RETRO_SUBWEAPONS.md). Opus RE pass 2026-11-17: DLL image `_scratch/rebuild/dlcpk/02/dll/shot/dllshotSubFCcross.dll` (`tools/xex_extract.mjs`, base `0x84580000`), decompile `re/dllSubFCcross_decompiled.c`; host shell slots from [DLC_ENEMIES.md](../../DLC_ENEMIES.md) "Shot hit slots" (`vt+0x38` tile, `vt+0x40` flag-0x10 guard region, `vt+0x44` the shot's attack touched a body (bit 8: enemy or breakable shot), `vt+0x48` the shot was hit by an attack, `vt+0x4c` hit past the budget). CONFIRMED unless tagged.

## Routines table
Class vtable `0x84581d88` (slots read from the image 2026-11-17; `0x84599e28` = `blr`).
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| init (+0x10) | `0x84591ad8` | anim 0 `cros` of UY0a; spawn cast + (0, -8); no level effect | FAITHFUL | `BelmontRetroBoomerang` |
| update (+0x24) | `0x84591c70` | state 0: vx = 120 c for 0.8 s; state 1 (0.6 s): vx -= 400 c dt, part 0 anim speed 1 -> 0 -> -1; state 2: vx = -120 c, anim speed -1, until within (6, 16) of the host position `+0x48 / +0x4c` -> removed (catch); 5 s cap | motion FAITHFUL (catch target = owner point, FACTS "DLL shot owner point"); anim speed ramp built (AT-P2-1, `retro_subweapons_test`) | same |
| tile (+0x38) | `0x84591f38` | **end** (stop + hit off) on a solid tile | built (RB-T1) | same | **Test point = position + v dt** (`0x84591f14`; built 2026-12-27).
| guard (+0x40) | `0x84591f38` | end | built (RB-T1) | same |
| contact (+0x44) | stub | none: pierces enemies and breakable shots | FAITHFUL | same |
| hit by an attack (+0x48) | stub | none; never called for a player owner anyway (the region has no hurt bit 8, see "Hurt region", 2026-11-22) | FAITHFUL | - |
| +0x3c / +0x4c | stub | none | - | - |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-17).
- [x] 2. Costs and gates: MP o10 = 12, shared request.
- [x] 3. Cast state: shared throw state.
- [x] 4. Spawn: cast + (0, -8).
- [x] 5. Object state machine: out / brake / back, catch by distance; ends on a solid tile or guard region (CONFIRMED 2026-11-17); built (RB-T1, `retro_subweapons_test`).
- [x] 6. Boxes: UY0a cros box (-7, -6, 14, 13); flags 0x80000822 (o06 65 -> 0x20 | 0x800, o08 +200); pierces enemies and breakable shots.
- [x] 7. Damage: shared formula o0a 12 .. o0c 72; re-hit 20 f.
- [x] 8. Effects and draw: UY0a anim 0 `cros` looped; **read 2026-11-22**: the "visual ramp" is part 0's **anim speed** (1 -> 0 -> -1 over the brake, -1 on the way back: the spin slows, stops, runs backwards and then holds frame 6), section "Spin ramp"; built 2026-11-22 (AT-P2-1, `retro_subweapons_test`).
- [x] 9. Sounds: none in the DLL.
- [x] 10. Edge cases: catch only by the distance test; else the 5 s cap.
- [x] 11. Docs: FACTS retro line updated 2026-11-17.
- [x] 12. Render + test (Sonnet 2026-11-19): `godot/tests/tools/subweapon_render.gd` (ids 1563..1567, levels 1 / 5 / 9, both facings, 0.2 / 0.8 / 1.6 s snapshots, thrower released, leftover count 5 s after the end = 0; run for Jonathan and with the last arg `simon` through Simon's kit, looked at: arcs, facings and counts match the table) + `subweapon_free_test.gd` (every shot frees itself when the thrower is removed mid-flight, levels 1 / 9, both facings; `-- simon 1563 1567` for Simon) + `retro_subweapons_test` (flight, copies, pillars). Gaps stay as named in step 5 / 8.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **CLEAN**: none open (the "by eye" hit in the doc is a result description, not an unverified value).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **CLEAN (names only, no Ghidra body)**: agrees: PS3 `Shot_Dll_SubFCcross` (DLC sub shot DLL (our dllshotSubFCcross, vtable 0x84581d88; the R. Boomerang shares the cross DLL)); values Xenon-CONFIRMED in this doc, no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why Names only: the class name and its vtable slot names (no new values; the PS3 symbol index carries no data tables). None further.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason No INFERRED item settled by the demo; nothing to mark CONFIRMED. none open (the "by eye" hit in the doc is a result description, not an unverified value).

## Sonnet fix list (R. Boomerang, 2026-11-17)
1. [x] (built 2026-11-17) **RB-T1** `BelmontRetroBoomerang`: `_on_tile` / `_on_solid` end it (vel 0, box off, remove next frame); keep piercing. Test: thrown at a wall it ends there and is not caught.
2. [x] (built 2026-11-22) **AT-P2-1** spin ramp (section "Spin ramp"; M2/22 fix list AT-P2).

## Spin ramp (Opus RE pass 2026-11-22, CONFIRMED)
Read: DLL update `0x84591c70`, init `0x84591ad8`, getter vt+0x338 `0x84590d30` (listing), constants from the DLL image (`dllshotSubFCcross.dll`, base `0x84580000`); host: shot shell update `0x82490310`, part sync `0x824924b0`, part slot vt+0xec `0x8225d170`, anim clock `0x823d3330`, frame pick `0x823d2df8` (decompile / listing). The old "`[+0x268]+0x10` 0..1..0" text was a misread: the field is `[+0x258]+0x10`.
- `+0x258` is the DLL part-record vector (0x84-byte records, DLC_ENEMIES.md "Part record"); record 0 = the `cros` sprite (`vt+0x2cc(0, loop 1, list 0)`), `+0x10` = its **anim speed** (record default 1.0). The DLL getter vt+0x338 = `lfs f1, 0x10(part[i])`; the shell update calls DLL vt+0x24, then the part sync `0x824924b0(shell, phase 1)` (mask bit 0x100000; this class clears only the phase 6 / 0 masks `+0x2d8 / +0x2dc`), which hands it every frame to host part vt+0xec = sprite `+0x20` (speed). The play mode stays 1 (forward: the shell starts every part with `0x8225cec0(.., loop, force 1, mode 1)`).
- **Values** (state 1 timer t, reset to 0 when state 1 starts at 0.8 s of flight): t < **0.3** (`0x84581cfc`): speed = 1 - clamp(t x **3.3333** (`0x84581d30`), 0, 1) (1 -> 0); 0.3 <= t < **0.6** (`0x84581d38`): speed = -clamp((t - 0.3) x 3.3333, 0, 1) (0 -> -1); at t >= 0.6: state 2 and speed = **-1** (`0x84581d20`), kept until the catch or the 5 s cap. States 0 / 3+ leave it (1.0 from the record default).
- **What the host does with a negative speed** (mode 1, `0x823d3330`): clock `+0x68` += speed x dt; only the top end is tested (clock >= L wraps by - L for a looping anim, L = (total ticks - 1) / 59.94 = (9 - 1) / 59.94 = **0.1335 s** for `cros`, steps 6 / 7 / 8 x 3 ticks); the bottom is **not** wrapped, so the clock goes below 0 and keeps falling. The frame pick `0x823d2df8` takes the first step whose cumulative end time (ticks / 59.94) is above the clock, so a negative clock shows **step 0 (frame 6)**.
- **Result on screen**: the spin slows to a stop at 0.3 s into the brake (the clock advances 0.15 s in total from its value c0 at the brake start, wrapping once or twice at L), then runs backwards (frames 8 -> 7 -> 6) from c0 + 0.15 - kL down to 0 (the wraps are not undone, so it reaches 0 before the 0.15 s of backward clock are used up), then holds **frame 6** for the rest of the brake and the whole return flight (speed -1 only lowers the negative clock further). Fan cross-check (INFERRED, `LCross.cs`): **not the same**: the fan plays its `LCross_Idle` anim unchanged for the whole flight (no slow-down, no reverse, no hold).

## Hurt region (Opus RE pass 2026-11-22, CONFIRMED)
Slot +0x48 is never called for a player-owned retro shot: RETRO_SUBWEAPONS.md "Hurt region of a player shot".
