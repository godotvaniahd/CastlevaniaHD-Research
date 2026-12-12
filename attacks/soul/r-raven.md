# R. Raven (soulset DLC package 4 row 4, local 0x40)

Kind: soul (RB familiar, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 4 id 4: slot o0c 5 (RB familiar), MP o2a 2 per second, ATK o22 6 .. o24 48, cap o34 9, re-hit o2e 16 f, element o12 4 (bit 2), knock o10 +100. Game text: "Summon an 8-bit raven as a familiar.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-19** (shared with R. Vampire Bat).

## Source: `dllshotSoulFCcrow` (registry (0, 0x40))
Registry (0, 0x40) = `dllshotSoulFCcrow` (base `0x83e00000`, decompile `re/dllshotSoulFCcrow_decompiled.c`, vtable `0x83e01db8`; descriptor 0x40000042, 10.0, 0.0), sprite list 0 = `data/enemy/DLL_FCcrow/p_FCcrow.opd`. Cast object = host shell with the soul row: flags **0x80000082** (element bit 2 -> 0x80, knock +100), knock 100, power 6 .. 48, re-hit 16 f.

**Level scaling (host sync, 2026-11-21)**: the shell Init pushes the type byte into the DLL rank byte before the DLL Init (rank = **level - 1**) and the soul row values into the DLL's flags / power / re-hit (DLC_ENEMIES.md "Shell <-> DLL sync phases"); so for this soul: familiars per cast = **1 (levels 1..4), 2 (5..8), 3 (level 9)**: the index-0 raven pushes count - 1 more with child index 1, 2 at its own point (spec id (0, 0x40), facing word = owner facing right, the soul row power / flags / re-hit through vt+0x1cc / 0x1c4 / 0x1d0, life word 5, depth word 25000 + 0.002 x serial), each with phase (pi / count) x (index - 1) and ending with the first one through `+0x288` -> its `+0x371`.

**Same code as [r-vampire-bat.md](r-vampire-bat.md)**: the update `0x83e11f80` and pre-update `0x83e11e18` are the bat's functions byte for byte (normalised compare), with the same constant table (`+0x1cd0..+0x1db8` identical). Differences (init `0x83e11b40`, post-init `0x83e11d68`): sprite **p_FCcrow anim 1**, **palette row 1** (bat: 2), extra-familiar spec id 0x40 (count 1 / 2 / 3 by level, see "Level scaling"). Depth 25000 + 0.001 x serial (`0x83e3156c`).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x40) -> shell + DLL init `0x83e11b40`, post-init `0x83e11d68`, pre-update `0x83e11e18`, update `0x83e11f80` (built 2026-11-21: SO-B2-19, soma_souls_b2b_test).
- [x] 2. Costs and gates: MP 2 / s; RB slot; guardian driver gates; level 1..9.
- [x] 3. Cast state: none (RB driver).
- [x] 4. Spawn: as the bat.
- [x] 5. Object state machine: as the bat.
- [x] 6. Boxes: p_FCcrow anim 1 frame boxes in the dash / brake, flags 0x80000082, knock 100.
- [x] 7. Damage: soul formula on package 4 row 4 (6 .. 48), re-hit 16 f.
- [x] 8. Effects and draw: palette row 1; rest as the bat.
- [x] 9. Sounds: none.
- [x] 10. Edge cases: as the bat.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-19.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-19): test `godot/tests/characters/soma_souls_b2b_test.gd`, free test `soma_souls_b2b_free_test.gd`, render `godot/tests/tools/soma_souls_b2b_render.gd` (scene `r_raven`, both facings, level 1 / 9, looked at). Gaps: soma.md "Built notes SO-B2-11b .. 25".
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none; shipped values read from the Xenon DLL / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees: PS3 `Shot_Dll_SoulFCcrow` (see enemies/DLL_FCcrow.md b); vtable overrides ReleaseShot / GetResourceNum / GetResourcePath / Initialize / PostInitLoading / Update / UpdateParallel (base SetCreateShotParamList / Terminate / UpdateSerial, no hit overrides), the same Xenon DLL shot role the doc replicates; no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: PS3 `Shot_Dll_SoulFCcrow` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth
