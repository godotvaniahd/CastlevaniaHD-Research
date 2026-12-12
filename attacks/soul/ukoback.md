# Ukoback (soulset DLC package 2 row 4, local 0x37)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 2 id 4: MP o2a 5, ATK o22 6 .. o24 48, cap o34 9, re-hit o2e 30 f, element o12 8 (bit 3), knock o10 0. Game text: "Set fires.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-14**.

## Source: `dllshotPSukobachfire` (registry (0, 0x37))
Registry `0x82486ab0(0, 0x37)` = `dllshotPSukobachfire` (base `0x83c00000`, decompile `re/dllshotPSukobachfire_decompiled.c`, vtable `0x83c01d68`; descriptor 0x4000010a, 10.0, 0.0): the same DLL as the enemy Ukoback's stationary flame ([DLL_PSukobach.md](../../enemies/DLL_PSukobach.md) "Shots", built as `DllShotPsUkobach`). Sprite lists 0 `data/enemy/DLL_PSukobach/p_ukback.opd`, 1 `data/shot/UB08/p_ub08.opd`. Cast object = host shell `0x8248e1c8` with the soul row: flags **0x80000102** (element bit 3 -> 0x100, knock 0), power 6 .. 48, re-hit 30 f (no DLL box records). Second base-library layout (part list `+0x258`, vt+0x2cc(anim, loop, list), layer vt+0x278, colour vt+0x258, scale vt+0x264), see [killer-fish.md](killer-fish.md).

## Player branch (init `0x83c11ad0`, update `0x83c11c50`)
- **Init**: dir = +1 for facing flag 0, else -1 (`+0x324`); v = 0; fade timer `+0x32c` = 0. Owner is a player (DLL vt+0x57c): byte `+0x330` = 1, **life 5 s** (`+0x320`; 10 s for an enemy owner), position += (**21 dir, -15**). Part = **p_ub08 anim 2** (vt+0x2cc(2, 1, 1): list 1; the enemy uses p_ukback anim 3), byte `+0x2a` = 1, part bytes `+0x2b` / `+0x29` = 1 (vt+0x244 / 0x250), layer 5, **no flip call** (the flame is not mirrored), **hit on**, **SE 0x107** at the flame.
- **Update** (skipped while vt+0x1c0 is set): clock `+0x31c` += dt; past the life (state != 2) -> hit off, state 1. Fade-in: `+0x32c` += dt to 0.2 s, colour = 0xffffff00 + int(1275 t) (alpha 0 -> 255 in 0.2 s). **State 1**: part scale (`+0x328`, starts 1.0) -= **0.1 per update** to 0 -> state 2; **state 2** -> removed (vt+0x158).
- **Hit slots**: tile vt+0x38, guard vt+0x40 (flag-0x10 region), attack vt+0x48 = `0x83c11da8` (state != 2 -> hit off, state 1: the flame shrinks away); contact vt+0x44 = `0x83c11df8` acts **only for an enemy owner** (`+0x330` = 0). So the player's flame **stays and burns** every enemy that touches it (re-hit 30 f) for 5 s; a guard region or a solid tile at its point ends it (the shell's base tile test at the object point, offset 0).
- **Rule 9 (reverse)**: the player flame's shell flags have no hurt bit 8 and the DLL adds no hurt record: enemy attacks cannot put it out (the attack slot only matters for the enemy flame, flags 0x4000010a).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (DLL vt+0x44 `0x83c11df8` acts only for an enemy owner). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x37) -> shell + DLL init `0x83c11ad0`, update `0x83c11c50`, shrink `0x83c11da8` / `0x83c11df8` (enemy `DllShotPsUkobach` built; player branch built 2026-11-21: SO-B2-14, soma_souls_b2b_test).
- [x] 2. Costs and gates: MP 5; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: one flame at cast point + (21 dir, -15), not moving.
- [x] 5. Object state machine: 0.2 s fade-in, 5 s life, shrink 0.1 / update, removed; guard / tile end it early.
- [x] 6. Boxes: p_ub08 anim 2 frame boxes (scaled with the part during the shrink, DLC_ENEMIES "frame box scaled about the part point"), flags 0x80000102, knock 0; pierces (contact is a no-op for the player flame).
- [x] 7. Damage: soul formula on package 2 row 4 (6 .. 48), re-hit 30 f.
- [x] 8. Effects and draw: p_ub08 anim 2, layer 5, unmirrored, alpha in, scale-down out.
- [x] 9. Sounds: SE 0x107 at the spawn.
- [x] 10. Edge cases: independent of Soma after the cast; several flames can stand at once (each cast its own object).
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-14.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-14): test `godot/tests/characters/soma_souls_b2b_test.gd`, free test `soma_souls_b2b_free_test.gd`, render `godot/tests/tools/soma_souls_b2b_render.gd` (scene `ukoback`, both facings, level 1 / 9, looked at). Gaps: soma.md "Built notes SO-B2-11b .. 25".
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds only this box's own text); all values Xenon-CONFIRMED
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `Shot_Dll_PSukobachfire` (see enemies/DLL_PSukobach.md b); own methods Initialize (580 B), broken, updateDeadTimer, UpdateParallel (500 B), OnDamage, OnHitShild, OnHitVictim, OnHitObject, GetOpdPath map onto the shipped player branch (life, p_ub08 anim, hit on, SE) of the same DLL the enemy flame uses
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: `Shot_Dll_PSukobachfire` method names; no data or shader
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; names confirm structure only
