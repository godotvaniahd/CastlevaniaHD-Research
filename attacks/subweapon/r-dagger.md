# R. Dagger (DLC subweaponset local 16, id 1567)

Kind: subweapon (DLC shot DLL). Used by: Jonathan, Julius, Richter, Simon (equip mask `o20` = 0x21c, char ids 3 / 4 / 5 / 10). Data row: `assets/json/subweaponset_dlc_named.json` local 16 (global id 1567), game text: "A dagger used by an ancient vampire hunter.". Shared notes (records, sprites, fan cross-check): [RETRO_SUBWEAPONS.md](../../RETRO_SUBWEAPONS.md). Opus RE pass 2026-11-17: DLL image `_scratch/rebuild/dlcpk/02/dll/shot/dllshotSubFCknife.dll` (`tools/xex_extract.mjs`, base `0x84700000`), decompile `re/dllSubFCknife_decompiled.c`; host shell slots from [DLC_ENEMIES.md](../../DLC_ENEMIES.md) "Shot hit slots" (`vt+0x38` tile, `vt+0x40` flag-0x10 guard region, `vt+0x44` the shot's attack touched a body (bit 8: enemy or breakable shot), `vt+0x48` the shot was hit by an attack, `vt+0x4c` hit past the budget). CONFIRMED unless tagged.

## Routines table
Class vtable `0x84701d78` (slots read from the image 2026-11-17; `0x84719e28` = `blr`).
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| init (+0x10) | `0x84711ad8` | anim 3 `knife` of UY0a (`vt+0x2cc(3, 1, 0)`), part bytes `+0x29` (box on) / `+0x2a` / `+0x2b` = 1; velocity c x **300** (c = +1 right / -1 left by `+0x87`); thrown dagger at cast + (c x 8, -8); level byte >= 4 one extra, byte 8 two (cast + (-4 c, 0), (-12 c, +4)); copies only for the thrown one (`vt+0x57c`) | FAITHFUL | `BelmontRetroDagger` |
| update (+0x24) | `0x84711e20` | life += dt; past **5 s** (`0x84701d28`) or with the end flag `+0x328` -> state 1: velocity 0, box off (part `+0x29` = 0), end anim (part `+0xad`); state 2 waits for the part anim end flag (`+0xac`); state 3 -> removed (`vt+0x158`) | FAITHFUL except the end anim wait (Godot removes at once) | same |
| tile (+0x38) | `0x84711f40` | end: `+0x328` = `+0x329` = 1, velocity 0, hit off (`vt+0x19c(0)`); the update then plays the end anim and removes it | FAITHFUL (`_on_tile` removes) | same | Test point = the position itself (no tile offset in this DLL; ours had 8 px ahead until 2026-12-27).
| guard (+0x40) | `0x84711f40` | end (as tile) | FAITHFUL (`_on_solid`) | same |
| contact (+0x44) | `0x84711f40` | end: **the dagger stops at the first enemy or breakable shot it touches** | FAITHFUL (`_on_enemy`) | same |
| hit by an attack (+0x48) | `0x84711f40` | end (dead code for a player shot: **Never called for a player owner** (the shot's region has no hurt bit 8: RETRO_SUBWEAPONS.md "Hurt region of a player shot", 2026-11-22)) | FAITHFUL | - |
| +0x3c / +0x4c | stub | none | - | - |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-17).
- [x] 2. Costs and gates: MP o10 = 4, B slot, shared request (shared/subweapon-shot.md); use counter slot id - 1551.
- [x] 3. Cast state: shared throw state 0x17 / 0x18 / 0x19 (shared/subweapon-shot.md 1).
- [x] 4. Spawn: cast + (8 c, -8); extras at Lv byte 4 / 8 (RETRO_SUBWEAPONS.md).
- [x] 5. Object state machine: 300 px/s straight, 5 s; end = stop + end anim + removal; built (RD-E1, `retro_subweapons_test`).
- [x] 6. Boxes: UY0a knife box (-8, -2, 16, 4); flags 0x80000082 (o06 4 -> 0x80, o08 +50: no 0x20000; shared `flags_of`); ends on enemy, breakable shot (rule 9: it breaks it and stops), tile, guard region.
- [x] 7. Damage: shared subweapon formula o0a 6 .. o0c 36; re-hit o14 = 1 frame.
- [x] 8. Effects and draw: UY0a anim 3, mirrored by c; no trail / effect objects (none pushed by the DLL).
- [x] 9. Sounds: none (no `vt+0x404` SE call in the DLL; CONFIRMED absence).
- [x] 10. Edge cases: pushed at the throw Enter, outlives the cast; co-op per owner; extras only for the thrown copy.
- [x] 11. Docs: FACTS retro line updated 2026-11-17.
- [x] 12. Render + test (Sonnet 2026-11-19): `godot/tests/tools/subweapon_render.gd` (ids 1563..1567, levels 1 / 5 / 9, both facings, 0.2 / 0.8 / 1.6 s snapshots, thrower released, leftover count 5 s after the end = 0; run for Jonathan and with the last arg `simon` through Simon's kit, looked at: arcs, facings and counts match the table) + `subweapon_free_test.gd` (every shot frees itself when the thrower is removed mid-flight, levels 1 / 9, both facings; `-- simon 1563 1567` for Simon) + `retro_subweapons_test` (flight, copies, pillars). Gaps stay as named in step 5 / 8.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **CLEAN**: none open.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **CLEAN (names only, no Ghidra body)**: agrees: PS3 `Shot_Dll_SubFCknife` (DLC sub shot DLL (our dllshotSubFCknife, vtable 0x84701d78)); values Xenon-CONFIRMED in this doc, no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why Names only: the class name and its vtable slot names (no new values; the PS3 symbol index carries no data tables). None further.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason No INFERRED item settled by the demo; nothing to mark CONFIRMED. none open.

## Sonnet fix list (R. Dagger, 2026-11-17)
1. [x] (built 2026-11-17) **RD-E1** `BelmontRetroDagger`: on tile / guard / enemy / breakable shot / 5 s: stop (vel 0, box off) and remove after the end anim of UY0a anim 3 (one frame: in practice the next frame); low priority.
