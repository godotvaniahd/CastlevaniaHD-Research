# R. Queen Medusa (soulset DLC package 4 row 15, local 0x4b)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 4 id 15: MP o2a 12, ATK o22 10 .. o24 80, cap o34 9, re-hit o2e 1 f, element o12 2050 (bits 1, 11), knock o10 +100. Game text: "Summon an 8-bit Queen Medusa.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-29**.

## Source: `dllshotSoulFCmedusa` (registry (0, 0x4b))
Registry (0, 0x4b) = `dllshotSoulFCmedusa` (base `0x84300000`, decompile `re/dllshotSoulFCmedusa_decompiled.c`, vtable `0x84301db0`; descriptor 0x4000800a, 10.0, 1.0), sprite lists 0 `data/enemy/DLL_FCmedusa/p_FCmedusa.opd`, 1 `data/enemy/DLL_FCcommon/p_FCcommon.opd`: the boss's snake shot ([DLL_FCmedusa.md](../../enemies/DLL_FCmedusa.md) "Shot (0, 0x4b)", built as `DllShotSoulFcMedusa` for the attack role). Cast object = host shell with the soul row: flags **0x80008042** (element bit 1 -> 0x40, bit 11 -> 0x8000 (stone), knock +100; builder `0x82533088`), knock 100, power 10 .. 80, re-hit 1 f. Second base-library layout ([killer-fish.md](killer-fish.md)); rank = level - 1 and the children carry the row values (DLC_ENEMIES.md "Shell <-> DLL sync phases"). Update vt+0x24 `0x84311d10` dispatches on `+0x32a`: 0 -> soul role `0x84312080`, 1 -> attack role `0x84311d28`.

## Summoner (child index 0, the cast object)
- **Init** `0x84311ad0`: dir = +1 for facing flag 0, else -1; player owner: position += (**30 dir, -10**); `+0x32a` = 0, state 2, **hit off**; part 0 = **p_FCmedusa anim 1** looped, flip 2 when dir <= 0 (this art faces right), layer 5, depth 25000 (`0x8433144c`), palette row 1; part 1 = p_FCcommon anim 2 (pop), hidden, random flip.
- **Update** `0x84312080`: player owner: the body's shown byte **toggles every update** (flicker). **State 2**: pushes snake pairs, count = **1 (levels 1..4), 2 (5..8), 3 (level 9)**: pair k = spec with facing word **1** and v = (**-vx_k, vy_k**), then facing word **0** and (**+vx_k, vy_k**), (vx, vy) table `0x84301d00` = **(60, 0), (120, -100), (60, -250)**; position = the summoner, id (0, 0x4b), child index 1, the row power / flags / re-hit (vt+0x1cc / 0x1c4 / 0x1d0), depth = part depth, life word 5; state 3. **State 3**: **1.0 s**, then 4 -> 6 -> removed.

## Snakes (child index >= 1; the boss's attack role)
- **Init**: `+0x32a` = 1, state 1 (fall), probes floor (0, 0), left (**-4, -8**), right (**4, -8**); part 0 = p_FCmedusa **anim 2** looped, flip 2 when dir <= 0 (dir = -1 for facing word 1), palette row 1 (player owner); **hit on**; v from the spec.
- **Update** `0x84311d28` (as DLL_FCmedusa.md): life past **3.0 s** -> pop; **fall**: vy += **640 dt**, vx kept, lands on the floor result -> crawl; **crawl**: vx = **90 dir**, a wall on the move side -> pop, no floor -> fall. Pop: state 4 v = 0, body hidden, FCcommon pop shown; 5 waits for its end; 6 removed.
- **Contact slots** vt+0x40 / 0x44 / 0x48 = `0x84312388`: any contact (guard region, **first enemy body**, hit) pops it.
- **Damage**: the row values (flags 0x80008042, power 10 .. 80 by level, re-hit 1 f).
- **Rule 9 (reverse)**: the player snakes' flags have no hurt bit 8 (the enemy version's 0x4000800a has bit 3): enemy attacks cannot break them.

- **Candle contact (2026-11-23, CONFIRMED)**: the snake **pops** (no DLL filter: shell `0x82490cf0` -> `0x82484918` -> DLL vt+0x44 `0x84312388`, as on its first enemy body). Godot: CC-SO-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x4b) -> shell + DLL init `0x84311ad0`, update `0x84311d10` -> soul role `0x84312080` / attack role `0x84311d28`, pop `0x84312388` (enemy role built as `DllShotSoulFcMedusa`; soul role built 2026-11-21: SO-B2-29, soma_souls_b2c_test).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: summoner at cast point + (30 dir, -10); 1 / 2 / 3 snake pairs (both directions) on its first update.
- [x] 5. Object state machine: summoner flickers 1 s; snakes fall (640), crawl 90 px/s, pop on a wall / no-floor-fall-out / 3 s / first contact.
- [x] 6. Boxes: summoner none; snakes p_FCmedusa anim 2 frame boxes, flags 0x80008042, knock 100.
- [x] 7. Damage: soul formula on package 4 row 15 (10 .. 80), re-hit 1 f (one hit each: pops on contact).
- [x] 8. Effects and draw: palette row 1, flicker, depth 25000 layer 5, FCcommon pop with a random flip.
- [x] 9. Sounds: none.
- [x] 10. Edge cases: independent of Soma; pairs scale with the level.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-29.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-29): test `soma_souls_b2c_test`, free test `soma_souls_b2c_free_test`, render `soma_souls_b2c_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none; shipped values read from the Xenon DLL / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees: PS3 `Shot_Dll_SoulFCmedusa` (see enemies/DLL_FCmedusa.md b); vtable overrides ReleaseShot / GetResourceNum / GetResourcePath / Initialize / PostInitLoading / UpdateParallel (base SetCreateShotParamList / Terminate / UpdateSerial, no hit overrides), the same Xenon DLL shot role the doc replicates; no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: PS3 `Shot_Dll_SoulFCmedusa` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth
