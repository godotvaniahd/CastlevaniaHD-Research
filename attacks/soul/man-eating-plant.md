# Man-eating Plant (soulset row 37, local 0x16)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 37: MP o2a 15, ATK o22 5 .. o24 20, cap o34 9, re-hit o2e 1 f, element o12 2, knock o10 50. Game text: "Send pollen flying.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: Charlotte's Demonseed object
Dispatcher `0x82488ae8` case 0x16 -> `0x8248c1b8` -> spawner `0x824f9d60` (0x178 B). The object is the one of Charlotte's [demonseed.md](../spell/demonseed.md), built as `CharlotteDemonseed`; everything not listed below (states, draw, boxes, effects) is read there.

## Soul-specific values
- **Spawn**: cast point + (**17** x s, **-14**) (`0x821bd490` 17, `0x821f96d0` -14); Charlotte's wrapper `0x8248cb80` adds (20 d, +8) (`0x820f8cdc` 20, `0x821f8980` 8) before the same helper, giving her (37, -6); s = -1 for facing flag 1, else +1. Cast point = Soma's bullet-soul cast point (body middle `0x82448730`).
- **Count / level terms**: n = 3 4 5 6 6 7 7 8 8 seeds by type (`0x821c59c8`), all at once (cap 9: all nine counts reachable).
- **Damage**: the seed takes **this soul row** for every owner: `0x82533088(0, 0x16)` = element o12 2 -> 0x40, knock +50 -> **0x80000042**; power `0x82533878(0, 0x16, owner, type)`; re-hit 1 f.
- **Object**: seed: vx 15 dir, vy rand(-80, 80), accel rand(2, 22) px/s^2 forward up to 60 px/s, vy damped; box 6 x 6; any contact (enemy, breakable shot, tile) bursts it.
- **Breakable enemy shots** (rule 9 reverse): yes: any contact bursts the seed, a breakable enemy shot included (demonseed.md step 6); the soul objects are player shots, not breakable.

- **Candle contact (2026-11-23, CONFIRMED)**: the seed **bursts** (Demonseed `0x82484918` -> `vt+0x80` `0x824fa588`). Godot: CC-SO-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 0x16 -> `0x8248c1b8` -> spawner `0x824f9d60` (0x178 B); object routines = demonseed.md tables (FAITHFUL in `CharlotteDemonseed`).
- [x] 2. Costs and gates: MP 15 at the accept; bullet slots; shared soul cast gates (SOULS.md "B cast in the DLL"); level 1..9.
- [x] 3. Cast state: shared bullet-soul cast (0xef / 0xf0, push at 0.1835 s, cuts); cast voice none (vt+0x45c(3, 0x16) returns 0: no cast voice).
- [x] 4. Spawn: as above.
- [x] 5. Object state machine: demonseed.md.
- [x] 6. Boxes: demonseed.md step 6 with the flags above.
- [x] 7. Damage: as above.
- [x] 8. Effects and draw: demonseed.md (built in `CharlotteDemonseed`).
- [x] 9. Sounds: cue 0x6a at the spawn, 0xab at each burst; cast voice above.
- [x] 10. Edge cases: a cut before the push loses the cast (MP paid); the objects do not depend on Soma after the push (no owner removal path, DLC_ENEMIES.md "Owner point"); co-op: per-player re-hit lists; slot key `+0x9f` shared by all objects of one cast.
- [x] 11. Docs: FACTS "Soul classes shared with Charlotte's spells" (2026-11-21); build item SO-S4.
- [x] 12. Render + test: Built 2026-11-21 (SO-S4): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `man_eating_plant`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (values CONFIRMED from the exe; no INFERRED item)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `ShotSyokuSeed` (spawner) + `ShotSyokuSeedChild` (the seed) (see spell/demonseed.md b; the soul passes category 0 id 0x16 to the same classes). Spawner overrides Initialize / Terminate / PostInitLoading / Update(float); seed overrides Initialize / Terminate / PostInitLoading / UpdateParallel / OnHitObject(uchar) / SetAttackCollision / OnHitShild / OnHitVictim / OnDamage (= any contact bursts, a breakable shot included, as shipped and as the Rule 9 line says). Seed count by type, vy / accel randoms and the burst agree with demonseed.md.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none beyond spell/demonseed.md c; no shader or data.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item in this file.
