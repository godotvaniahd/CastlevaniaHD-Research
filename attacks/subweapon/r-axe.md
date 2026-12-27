# R. Axe (DLC subweaponset local 15, id 1566)

Kind: subweapon (DLC shot DLL). Used by: Jonathan, Julius, Richter, Simon (equip mask `o20` = 0x21c, char ids 3 / 4 / 5 / 10). Data row: `assets/json/subweaponset_dlc_named.json` local 15 (global id 1566), game text: "An axe used by an ancient vampire hunter.". Shared notes (records, sprites, fan cross-check): [RETRO_SUBWEAPONS.md](../../RETRO_SUBWEAPONS.md). Opus RE pass 2026-11-17: DLL image `_scratch/rebuild/dlcpk/02/dll/shot/dllshotSubFCaxe.dll` (`tools/xex_extract.mjs`, base `0x84680000`), decompile `re/dllSubFCaxe_decompiled.c`; host shell slots from [DLC_ENEMIES.md](../../DLC_ENEMIES.md) "Shot hit slots" (`vt+0x38` tile, `vt+0x40` flag-0x10 guard region, `vt+0x44` the shot's attack touched a body (bit 8: enemy or breakable shot), `vt+0x48` the shot was hit by an attack, `vt+0x4c` hit past the budget). CONFIRMED unless tagged.

## Routines table
Class vtable `0x84681d70` (slots read from the image 2026-11-17; `0x84699e58` = `blr`).
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| init (+0x10) | `0x84691ad8` | anim 2 `axe` of UY0a; velocity (60 c, -330), extras (100 c, -310) / (140 c, -290) at Lv byte 4 / 8; spawn at the cast point | FAITHFUL | `BelmontRetroAxe` |
| update (+0x24) | `0x84691e08` | gravity 640 px/s^2, no cap in the DLL, 600 px/s by the host shell (DLC-CAP); **10 s** life; end flag -> stop, end anim, removal (same state ladder as the dagger) | FAITHFUL | same |
| tile (+0x38) | `0x84691f68` | **end** (stop + hit off): the axe stops at the first solid tile its point enters (non-water, non-half cell, the shell tile test) | built (RA-T1) | same | **Test point = position + v dt** (`+0x6c / +0x70` = the new velocity x dt, `0x84691f44`; built 2026-12-27): it stops one step before the wall.
| guard (+0x40) | `0x84691f68` | end | built (RA-T1) | same |
| contact (+0x44) | stub | **none: pierces enemies and breakable shots** (breaks them, flies on) | FAITHFUL | same |
| hit by an attack (+0x48) | `0x84691f68` | end (dead code for a player shot: **Never called for a player owner** (the shot's region has no hurt bit 8: RETRO_SUBWEAPONS.md "Hurt region of a player shot", 2026-11-22)) | FAITHFUL | - |
| +0x3c / +0x4c | stub | none | - | - |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-17).
- [x] 2. Costs and gates: MP o10 = 10, shared request.
- [x] 3. Cast state: shared throw state.
- [x] 4. Spawn: cast point, three launch vectors by level.
- [x] 5. Object state machine: arc, g 640, 10 s; **ends on a solid tile** (CONFIRMED 2026-11-17, the old "ignores tiles" guess was wrong); built 2026-11-17 (RA-T1, `retro_subweapons_test`).
- [x] 6. Boxes: UY0a axe box (-6, -7, 13, 13); flags 0x80020022 (o06 1 -> 0x20, o08 -300 -> 0x20000); pierces enemies and breakable shots; ends on a guard region.
- [x] 7. Damage: shared formula o0a 10 .. o0c 60; re-hit 18 f.
- [x] 8. Effects and draw: UY0a anim 2 (4-frame spin), mirrored; no effect objects.
- [x] 9. Sounds: none in the DLL.
- [x] 10. Edge cases: as the dagger.
- [x] 11. Docs: FACTS retro line updated 2026-11-17.
- [x] 12. Render + test (Sonnet 2026-11-19): `godot/tests/tools/subweapon_render.gd` (ids 1563..1567, levels 1 / 5 / 9, both facings, 0.2 / 0.8 / 1.6 s snapshots, thrower released, leftover count 5 s after the end = 0; run for Jonathan and with the last arg `simon` through Simon's kit, looked at: arcs, facings and counts match the table) + `subweapon_free_test.gd` (every shot frees itself when the thrower is removed mid-flight, levels 1 / 9, both facings; `-- simon 1563 1567` for Simon) + `retro_subweapons_test` (flight, copies, pillars). Gaps stay as named in step 5 / 8.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **CLEAN**: none open.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **CLEAN (names only, no Ghidra body)**: agrees: PS3 `Shot_Dll_SubFCaxe` (DLC sub shot DLL (our dllshotSubFCaxe vtable 0x84681d70); PS3 also has the base Fuma-DLL twin Shot_Dll_FCaxe); values Xenon-CONFIRMED in this doc, no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why Names only: the class name and its vtable slot names (no new values; the PS3 symbol index carries no data tables). None further.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason No INFERRED item settled by the demo; nothing to mark CONFIRMED. none open.

## Sonnet fix list (R. Axe, 2026-11-17)
1. [x] (built 2026-11-17) **RA-T1** `BelmontRetroAxe`: `_on_tile` and `_on_solid` (guard region) end the axe: vel 0, box off, remove after the end anim (next frame); keep piercing enemies / breakable shots. Test: thrown at a wall / onto the floor it stops there; through two enemies it hits both.
