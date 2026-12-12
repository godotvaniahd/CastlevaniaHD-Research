# R. Fish Man (soulset DLC package 4 row 5, local 0x41)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 4 id 5: MP o2a 12, ATK o22 6 .. o24 48, cap o34 9, re-hit o2e 1 f, element o12 8 (bit 3), knock o10 +100. Game text: "Summon an 8-bit fish man.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-20**.

## Source: `dllshotSoulFCfishman` (registry (0, 0x41))
Registry (0, 0x41) = `dllshotSoulFCfishman` (base `0x83e80000`, decompile `re/dllshotSoulFCfishman_decompiled.c`, vtable `0x83e81d98`; descriptor **0x4000010a, 10.0, 0.0**), sprite lists 0 `data/enemy/DLL_FCfishman/p_FCfishman.opd`, 1 `data/enemy/DLL_FCcommon/p_FCcommon.opd`. The cast object (shell with the soul row: 0x80000102, knock 100, 6 .. 48, re-hit 1 f) is a **summoner that never hits**; the damage comes from the fireball child it pushes, whose spec carries the summoner DLL's flags / power / re-hit = the **soul row values** (the shell pushes them into the DLL before its Init; the registry record 0x4000010a / 10.0 / 0.0 is overwritten). Second base-library layout ([killer-fish.md](killer-fish.md)). One class, two roles by the child index `+0x284` (byte `+0x32a` = 0 summoner / 1 fireball); update vt+0x24 `0x83e91de0` dispatches on it.

**Level scaling (host sync, 2026-11-21)**: the shell Init pushes the type byte into the DLL rank byte before the DLL Init (rank = **level - 1**) and the soul row values into the DLL's flags / power / re-hit (DLC_ENEMIES.md "Shell <-> DLL sync phases"); so for this soul: fireballs per cast = **1 (levels 1..4), 2 (5..8), 3 (level 9)** (directions (1, 0), (1, -0.3), (1, 0.3)), and each fireball carries the **soul row values** (flags 0x80000102, power 6 .. 48 by level, re-hit 1 f), not the registry record.

## Summoner (index 0; init `0x83e91ad0`, update `0x83e91f50`)
- **Init**: dir = +1 for facing flag 0, else -1 (`+0x324`); player owner: position += (**25 dir, +20**); state 1, **hit off**, `+0x20a` off, v = 0. Part 0 = **p_FCfishman anim 2** looped, bytes `+0x2a/+0x2b/+0x29` = 1, flip 2 when dir > 0, layer 5, depth **25000** (`0x83eb144c`), **palette row 1** (player owner). Part 1 = **p_FCcommon anim 2** (the pop, not looped), hidden, flip 2 or 0 at random (rand(0, 1000) < 500), layer 5, depth 25000.
- **Update** (skipped while vt+0x1c0 is set): player owner: part 0's shown byte **toggles every update** (the summoned fish man flickers). **State 1**: pushes count[rank] fireball specs (rank < 4: **1**, < 8: 2, else 3; rank = level - 1) through vt+0x4b4: position = summoner - (0, **24**), direction from the table `0x83e81d04` = **(1, 0)**, (1, -0.3), (1, 0.3), id (0, 0x41), facing word (dir <= 0), child index 1 (vt+0x160), power vt+0x1cc, flags vt+0x1c4, re-hit vt+0x1d0 (= the soul row values after the shell push), DLL child shell, depth = part depth, life word 5; state 2. **State 2**: **1.0 s**; state 3 -> 5 -> removed.

## Fireball (index >= 1; same init, update `0x83e91df8`)
- **Init**: state 0, `+0x32a` = 1, part 0 = **p_FCfishman anim 3** looped; v = normalize(spec v) (default (1, 0)) with x times dir, x **150**: **(150 dir, 0)** for the first one; **hit on**, `+0x20a` on; no palette row (the player row is set only for the summoner).
- **Update**: an end request -> state 3. Life `+0x320` past **3 s** (state < 3, not stopped) -> stop (v = 0, end request, stopped, hit off). **State 3**: v = 0, part 0 hidden, part 1 (pop) shown, state 4; **state 4**: when the pop anim has ended (part 1 byte `+0x28`) -> pop hidden, state 5 -> removed.
- **Hit slots** vt+0x38 / 0x40 / 0x44 / 0x48 = `0x83e92240` (fireball only, once): end request, stopped, v = 0, hit off: it **pops on a tile, a guard region, its first body contact and when hit**.
- **Damage**: the fireball's regions use the spec values = the soul row: flags **0x80000102** (player side), knock 100, power 6 .. 48 (soul formula by level), re-hit 1 f: it **hurts enemies** (corrected 2026-11-21; the first reading took the registry record).
- **Rule 9 (reverse)**: the fireball's flags 0x80000102 have no hurt bit 8 and the DLL adds no hurt record: enemy attacks cannot break it (the pop bound to vt+0x48 only acts for a hurt hit).

- **Candle contact (2026-11-23, CONFIRMED)**: the fireball **pops** (no DLL filter: shell `0x82490cf0` -> `0x82484918` -> DLL vt+0x44 `0x83e92240`, as on its first enemy body). Godot: CC-SO-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x41) -> shell + DLL init `0x83e91ad0`, update `0x83e91de0` -> summoner `0x83e91f50` / fireball `0x83e91df8`, pop `0x83e92240` (built 2026-11-21: SO-B2-20, soma_souls_b2b_test).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9 (DLC package 4).
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: summoner at cast point + (25 dir, 20); one fireball at summoner - (0, 24) on its first update.
- [x] 5. Object state machine: summoner flickers 1 s then removed; fireball 150 px/s straight, 3 s life, pops on first contact (FCcommon anim 2).
- [x] 6. Boxes: summoner none; fireball p_FCfishman anim 3 frame boxes, flags 0x80000102, knock 100; it ends on the first contact.
- [x] 7. Damage: the fireballs carry the soul row (6 .. 48 by level, re-hit 1 f); the summoner has no region.
- [x] 8. Effects and draw: palette row 1 summoner flicker every update, depth 25000 layer 5, FCcommon pop with a random flip.
- [x] 9. Sounds: none (no vt+0x404 call in the DLL).
- [x] 10. Edge cases: independent of Soma after the cast; the life / count scale with the level (see "Level scaling").
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-20.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-20): test `godot/tests/characters/soma_souls_b2b_test.gd`, free test `soma_souls_b2b_free_test.gd`, render `godot/tests/tools/soma_souls_b2b_render.gd` (scene `r_fish_man`, both facings, level 1 / 9, looked at). Gaps: soma.md "Built notes SO-B2-11b .. 25".
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none; shipped values read from the Xenon DLL / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `Shot_Dll_SoulFCfishman` (see enemies/DLL_FCfishman.md b); vtable overrides Initialize / PostInitLoading / UpdateParallel / OnHitObject / OnHitShild / OnHitVictim / OnDamage; matches summoner (index 0) plus fireball children (index >= 1) with pop on first contact (OnHitVictim / OnHitObject); one class for both roles, as the shared init `0x83e91ad0` with two updates; no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: PS3 `Shot_Dll_SoulFCfishman` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth
