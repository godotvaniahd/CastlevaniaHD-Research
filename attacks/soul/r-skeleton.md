# R. Skeleton (soulset DLC package 4 row 11, local 0x47)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 4 id 11: MP o2a 10, ATK o22 9 .. o24 72, cap o34 9, re-hit o2e 20 f, element o12 2 (bit 1), knock o10 +150. Game text: "Throw bones.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-25**.

## Source: `dllshotSoulFCbone` (registry (0, 0x47))
Registry (0, 0x47) = `dllshotSoulFCbone` (base `0x84100000`, decompile `re/dllshotSoulFCbone_decompiled.c`, vtable `0x84101da0`; descriptor 0x4000004a, 10.0, 3.0), sprite lists 0 `data/enemy/DLL_FCskl/p_FCskl.opd`, 1 `data/enemy/DLL_FCcommon/p_FCcommon.opd`. Not the enemy bone `dllshotFCbone` (8, 0x18) nor Charlotte's R. Summon Skeleton. Cast object = host shell with the soul row: flags **0x80000042** (element bit 1 -> 0x40, knock +150), knock 150, power 9 .. 72, re-hit 20 f. Second base-library layout ([killer-fish.md](killer-fish.md)); like [r-axe-man.md](r-axe-man.md).

**Level scaling (host sync, 2026-11-21)**: the shell Init pushes the type byte into the DLL rank byte before the DLL Init (rank = **level - 1**) and the soul row values into the DLL's flags / power / re-hit (DLC_ENEMIES.md "Shell <-> DLL sync phases"); so for this soul: **extra bones at levels 5..8 (+1: child 1, (80 dir, -330), spin clock 0.04 s / index 4) and level 9 (+2: child 2, (100 dir, -330), clock 0.02 s / index 2)** (tables `0x84101cf4`, `0x84101d14`, `0x84101d20`), each with the soul row values.

## The bone (init `0x84111ae0`, update `0x84111e10`, spin `0x84111fd8`)
- **Tile-contact pre-check (souls pass 7, 2026-11-22, CONFIRMED)**: vt+0x1b8(1) at init = shell `+0x15e`; the launch room DLL `+0x20d` = shell `+0x15f` (room under the spawn point; the shell push writes it each update), so the bone flies through solid cells of its launch room when that room's air follows within 1024 px (DLC_ENEMIES.md "Tile-contact pre-check byte"). Build: SO-P7-4.
- **Init**: dir = +1 for facing flag 0, else -1; part 0 = **p_FCskl anim 6** looped, flip 2 when dir > 0, layer 5, depth 25000 (`0x8413144c`). Extra bones: see "Level scaling" (the spec literal 0x40000042 is replaced by vt+0x1c4 = the soul row flags). Spin clock `+0x32c` / index `+0x330` from the tables `0x84101d14` / `0x84101d20` [child index] = 0 / 0. Part 1 = p_FCcommon anim 2 (pop), hidden, random flip, layer 5, depth 25000. x += dir x 0; **v = (60 dir, -330)** (table `0x84101cf4` [child]: (60, -330), (80, -330), (100, -330)); **hit on**; vt+0x1b8(1) (byte `+0x20c` -> shell `+0x15e`, the tile-contact pre-check: DLC_ENEMIES.md "Tile contact", read 2026-11-22).
- **Update** (skipped while vt+0x1c0 is set): an end request -> state 1; life `+0x320` past **300 s** -> stop. **State 0**: vy += **640 dt** (no cap in the DLL, 600 px/s by the host shell (DLC-CAP)). **State 1**: v = 0, part 0 hidden, pop shown; **state 2**: pop ended -> state 3 -> removed. Every update: the spin step, then tile-test offset `+0x6c/+0x70` = v x dt (the next frame's move).
- **Spin** `0x84111fd8`: every **0.06 s** the index steps (mod 6) and sets part 0's anim and (applied on the next update) flip, facing right (flag 0) / left: 0: anim 6, flip 2 / 0; 1: anim 7, flip 2 / 0; 2: anim 7, flip 3 / 1; 3: anim 6, flip 1 / 3; 4: anim 7, flip 1 / 3; 5: anim 7, flip 2 / 0 (flip bit 1 = x mirror, bit 0 = y flip): one turn per 0.36 s; each step restarts the part anim.
- **Hit slots**: tile vt+0x38, guard vt+0x40, attack vt+0x48 = `0x84111f98` (stop once -> pop); contact vt+0x44 stub: **pierces** enemies.
- **Rule 9 (reverse)**: the shell flags have no bit 8 and the DLL adds no hurt record: enemy attacks cannot break it (the attack slot reacts only to a hurt hit, which needs bit 8).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x47) -> shell + DLL init `0x84111ae0`, update `0x84111e10`, spin `0x84111fd8`, pop `0x84111f98` (built 2026-11-21: SO-B2-25, soma_souls_b2b_test).
- [x] 2. Costs and gates: MP 10; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: cast point, v (60 dir, -330), one bone.
- [x] 5. Object state machine: gravity 640, pop on a tile (one frame ahead) / guard / 300 s.
- [x] 6. Boxes: p_FCskl anim 6 / 7 frame boxes, flags 0x80000042, knock 150; pierces.
- [x] 7. Damage: soul formula on package 4 row 11 (9 .. 72), re-hit 20 f.
- [x] 8. Effects and draw: 6-step flip / anim spin every 0.06 s, depth 25000 layer 5, FCcommon pop.
- [x] 9. Sounds: none.
- [x] 10. Edge cases: independent of Soma; extra bones at levels 5..9 (see "Level scaling").
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-25.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-25): test `godot/tests/characters/soma_souls_b2b_test.gd`, free test `soma_souls_b2b_free_test.gd`, render `godot/tests/tools/soma_souls_b2b_render.gd` (scene `r_skeleton`, both facings, level 1 / 9, looked at). Gaps: soma.md "Built notes SO-B2-11b .. 25".
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none; shipped values read from the Xenon DLL / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees: PS3 `Shot_Dll_SoulFCbone` (see enemies/DLL_FCskl.md b); vtable overrides ReleaseShot / GetResourceNum / GetResourcePath / Initialize / PostInitLoading / UpdateParallel (base SetCreateShotParamList / Terminate / UpdateSerial, no hit overrides), the same Xenon DLL shot role the doc replicates; no mismatch with the shipped build; the soul bone class is distinct from the enemy bone shot
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: PS3 `Shot_Dll_SoulFCbone` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth
