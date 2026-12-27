# Javelin (DLC subweaponset local 12, id 1563)

Kind: subweapon (DLC shot DLL). Used by: Jonathan, Julius, Richter, Simon (equip mask `o20` = 0x21c, char ids 3 / 4 / 5 / 10). Data row: `assets/json/subweaponset_dlc_named.json` local 12 (global id 1563), game text: "Throw spears.". Shared notes (records, sprites, fan cross-check): [RETRO_SUBWEAPONS.md](../../RETRO_SUBWEAPONS.md). Opus RE pass 2026-11-17: DLL image `_scratch/rebuild/dlcpk/04/dll/shot/dllshotSubJavelin.dll` (`tools/xex_extract.mjs`, base `0x84a80000`), decompile `re/dllSubJavelin_decompiled.c`; host shell slots from [DLC_ENEMIES.md](../../DLC_ENEMIES.md) "Shot hit slots" (`vt+0x38` tile, `vt+0x40` flag-0x10 guard region, `vt+0x44` the shot's attack touched a body (bit 8: enemy or breakable shot), `vt+0x48` the shot was hit by an attack, `vt+0x4c` hit past the budget). CONFIRMED unless tagged.

## Routines table
Class vtable `0x84a81d58` (slots read from the image 2026-11-17; `0x84a99f28` = `blr`).
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| init (+0x10) | `0x84a91ab8` | uy00 frame 17 (80 x 16, box (14, -4, 24, 8)) or frame 18 at level byte >= 8 (104 x 16, box (16, -6, 32, 12)); spawn cast + (0, -8); velocity (350 c, -100); part byte `+0x2a` = 0 | FAITHFUL | `BelmontJavelin` |
| +0x14 | `0x84a91be0` | pre-step (not read further: Godot needs nothing from it) | - | - |
| update (+0x24) | `0x84a91c00` | state 0: gravity 640, sprite turned to the velocity (`0x84A91E88`, atan2); 30 s cap; state 1 (stuck): 0.5 s, then state 2 fades alpha 255 -> 0 in 0.5 s, removed | FAITHFUL | same |
| tile (+0x38) | `0x84a91e58` | first time only: state 1 (stick), timer `+0x31c` = 0, velocity 0 | FAITHFUL (`_on_tile` sticks) | same |
| orient | `0x84a91e88` | init and every flight update: tile probe `+0x6c / +0x70` = normalize(v) x **35** (`[0x84a81d08]`, read 2026-12-27; ours had 38), part angle atan2 | FAITHFUL | `_turn` |
| guard (+0x40) | `0x84a91e18` | **end** (`+0x328`, velocity 0, hit off) | built (RJ-G1) | same |
| contact (+0x44) / hit (+0x48) | stub | none: **pierces enemies and breakable shots** (CONFIRMED; the old "+0x2a" reading was a guess, dropped); +0x48 is anyway **Never called for a player owner** (the shot's region has no hurt bit 8: RETRO_SUBWEAPONS.md "Hurt region of a player shot", 2026-11-22) | FAITHFUL | same |
| +0x3c / +0x4c | stub | none | - | - |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-17).
- [x] 2. Costs and gates: MP o10 = 10, shared request.
- [x] 3. Cast state: shared throw state.
- [x] 4. Spawn: cast + (0, -8), (350 c, -100).
- [x] 5. Object state machine: arc, stick on a tile 0.5 s + 0.5 s fade; a guard region ends it (RJ-G1) built (`retro_subweapons_test`).
- [x] 6. Boxes: frame 17 / 18 boxes, rotated with the sprite (Godot rotates the box centre: approximation named in RETRO_SUBWEAPONS.md); flags 0x80020082 (o06 4 -> 0x80, o08 -200 -> 0x20000); pierces.
- [x] 7. Damage: shared formula o0a 12 .. o0c 72; re-hit 16 f.
- [x] 8. Effects and draw: uy00 frame 17 / 18 turned along the flight; fade when stuck.
- [x] 9. Sounds: none in the DLL.
- [x] 10. Edge cases: a stuck javelin keeps its box on for the 0.5 s it sticks (the tile slot does not call `vt+0x19c(0)`); the update turns the box off (`vt+0x19c(0)`) when the fade starts (CONFIRMED, update `0x84a91c00`).
- [x] 11. Docs: FACTS retro line updated 2026-11-17.
- [x] 12. Render + test (Sonnet 2026-11-19): `godot/tests/tools/subweapon_render.gd` (ids 1563..1567, levels 1 / 5 / 9, both facings, 0.2 / 0.8 / 1.6 s snapshots, thrower released, leftover count 5 s after the end = 0; run for Jonathan and with the last arg `simon` through Simon's kit, looked at: arcs, facings and counts match the table) + `subweapon_free_test.gd` (every shot frees itself when the thrower is removed mid-flight, levels 1 / 9, both facings; `-- simon 1563 1567` for Simon) + `retro_subweapons_test` (flight, copies, pillars). Gaps stay as named in step 5 / 8.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: no INFERRED / INFERRED / GAP / by-eye tag; DLC vtable `0x84a81d58` slots read 2026-11-17, rows FAITHFUL.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN**: agrees. PS3 `Shot_Dll_SubJavelin` is the DLC shot-DLL class (`Initialize`, `PostInitLoading`, `Update` / `UpdateSerial` / `UpdateParallel`, `Draw`, `OnHitObject`, `OnHitCallback`, `OnHitShild`, `OnHitVictim`, `OnDamage`, `OnDead`, `Finish`, `Destroy`) = our DLC vtable (init `0x84a91ab8`, pre-step `0x84a91be0`); no mismatch. Values Xenon-CONFIRMED.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names: `Shot_Dll_SubJavelin` (confirms DLC subweapon naming `Shot_Dll_Sub*`).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing open to settle; no INFERRED item.

## Sonnet fix list (Javelin, 2026-11-17)
1. [x] (built 2026-11-17) **RJ-G1** `BelmontJavelin._on_solid` (guard region): end it (vel 0, box off, remove next frame).
2. [x] (checked: already exact, `retro_subweapons_test`) **RJ-S1** the stuck javelin keeps hurting (box on) for its 0.5 s stuck time and loses the box when the 0.5 s fade starts; check `BelmontJavelin` does exactly that (add a test).
