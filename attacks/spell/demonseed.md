# Demonseed (Charlotte spell 10)

Kind: spell. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 10 | Demonseed | 15 | 5/20 | 1 | `0x8248cb80` -> `0x8248c1b8` | **built** (3c) |

| Local | Spell | Object vtable(s) to log | Class facts (CONFIRMED from ctors) |
|---|---|---|---|
| 10 | Demonseed | `821ed568` (spawner), `821ed620` (seed) | **built**, section 3c (the Man-eating Plant soul class) |

| attack | exe routines | Godot | status |
|---|---|---|---|
| 10 Demonseed | `0x824f9d60`, seed `0x824fa588` | `CharlotteDemonseed` | F; cull CONFIRMED (60 s shot age, DS-C1; burst = p_com00 anim 0, read 2026-11-02) |

## Facts (verbatim)
- **Demonseed** (`CharlotteDemonseed`, the Man-eating Plant soul class): wrappers `0x8248cb80` -> `0x8248c1b8`: spawner `0x824f9d60` at cast + (37 dir, -6), damage (0, 0x16); n = 3 4 5 6 6 7 7 8 8 by type (`0x821c59c8`), cue 0x6a, all at once (`0x824f9fa0`). Seed (vtable `0x821ed620`, `p_fu_he.opd` anim 3): vx = 15 dir, vy = rand(-80, 80), a = rand(2, 22); per frame vx += a dir dt (|vx| <= 60), vy -= 2 vy dt; box 6 x 6; any contact (tile, guard, hurt box: `0x824fa588` -> `0x824fa478`) bursts it (cue 0xab). Burst = p_com00 effect type 0 (anim 0, `0x824fa478`), the frame drawn about its OPD pivot (not centred), no 10 s cull (shared 60 s shot age): all CONFIRMED, see "Cull" below and steps 8 / 5 (DS-C1).

- **Cull** (Opus 2026-11-18): the seed (vtable `0x821ed620`, update `0x824cc7b0`): the class steps through the shared shot step `0x824823a0` (slot 7) and its update has no removal timer, so besides its contact ends the only cull is the shared **60 s shot age** (FACTS "Shots have no room / camera cull"); the 10 s Godot cull is not in the exe (DS-C1). Flags: the seed setup `0x824f9d60` builds them from **soul 22 (Man-eating Plant)**, `0x82533088(0, 0x16)`: element +0x12 = 2, knock +0x10 = 50 -> 0x80000042, knock 50: the same as the learningset row (CH-F1 stands).

## Tick-box notes (source copy)

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 10 (FACTS "Attack-info builder"): o0c 2, o08 50 -> **0x80000042**, knock |o08| = 50. Caveat: the damage reads a soul row (charlotte.md 3b); whether the flags do too is not read (CH-F1 note). Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

- **Candle contact (2026-11-23, CONFIRMED)**: the seed **bursts** (`vt+0x80` `0x824fa588`). Godot: CC-CH-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes (2026-11-21 audit): 6 x 6 centred (`0x821f8a40`, `charlotte_demonseed.gd` HALF 3), any contact bursts it; flags 0x80000042 knock 50 (soul 22 = row 10, CH-F1), power category 0 soul 22 (= the row), re-hit 1 f; breakable enemy shots are hit through `CharacterSpells.hit_bones` and end the spell like an enemy contact (CH-R9); the spell object is a player shot (not breakable).
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw (2026-11-21 audit): seed p_fu_he anim 3 drawn about its OPD pivot (shared part draw `0x823d34e0`: part point = frame pivot, FACTS rows 347 / 389); burst = p_com00 effect type 0 (anim 0) at the seed (`0x824fa478`, built 2026-11-02); no trail.
- [x] 9. Sounds (2026-11-21 audit): cue 0x6a at the spawn, 0xab at each burst (`charlotte_demonseed.gd`); cast voice `VX_CHA_WAZA21` (variant 0x1e + local, CH-V1, `charlotte_test` "CH-V1").
- [x] 10. Edge cases (2026-11-21 audit): hurt / knock / death, floor loss and landing end the cast (`CharacterSpells._cast_step`); petrify ends it (`Player.begin_stone` -> `soul.cancel()`, state 0x1e Enter `0x830a8ea8`: no swing / cast; test ST-T1); MP stays paid when the shot is lost; after the push the object does not depend on the caster and is freed with it (`charlotte_spells_free_test`); co-op: each player's `CharacterSpells` keeps its own per-target re-hit list (= the victim list under that attacker's key, FACTS "Victim re-hit list"), her spells query enemy hurt boxes only (never partners).
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: (`godot/tests/tools/charlotte_spells_render.gd`, every spell both facings, 7 snapshots 0.1..3 s, leftover count after 8 s; looked at 2026-11-19) and `charlotte_spells_free_test` (cast at level 1 / 9, both facings, caster removed mid-flight, nothing left). Render: a burst of seeds that fly until a contact; with no contact they stay until the shared 60 s shot age (DS-C1), so the free test waits up to 70 s.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - none tagged INFERRED / INFERRED / GAP in the body; cull, burst and flags are CONFIRMED
    - candle contact (CC-CH-1, CONFIRMED 2026-11-23): shipped seed bursts on contact; build status not stated in the doc
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: **TRIAGE 2026-12-11: CLEAN (vtable map + symbol sizes + call lists, no Ghidra; name-level matches stay INFERRED).** Twin = PS3 `ShotSyokuSeed` (spawner, our vtable `0x821ed568`) + `ShotSyokuSeedChild` (the seed, `0x821ed620`); factories `ShotCreate::Learning::CreateDeamonSeed` / `Soul::CreateDeamonSeed` construct the spawner. Spawner own: `Initialize` / `Terminate` (4 B stubs), `PostInitLoading` 264 B (its call list has `StgSound::PlayPos` = cue 0x6a at the cast), `Update(float)` 448 B (call list: `Shot::Shot`, `SetViewPort`, `GetSerialIDByTypeAndTypeID`, **two `Random::RandFloatRange`** = the seed's vy = rand(-80, 80) and a = rand(2, 22), spawning `ShotSyokuSeedChild(uint, uint)` 188 B); no `UpdateParallel` on the spawner (Xenon `0x824f9d60` spawns all at once). Seed own: `UpdateParallel` 132 B (task dispatch), states `MainTaskInit` 32 B / **`MainTaskShot` 712 B (flight, one `FAbs` = the |vx| <= 60 clamp)** / **`MainTaskEnd` 516 B (call list: `Effect::SmallFire` + `Register` + `StgSound::PlayPos` = the burst `0x824fa478`: the p_com00 fire ctor `0x8222d4d0` type 0 + cue 0xab)**, `Dead`, `SetAttackCollision` 476 B (the 6 x 6 box), and **four contact slots `OnHitObject` / `OnHitShild` / `OnHitVictim` / `OnDamage`, each exactly 76 B** = our tile `vt+0x6c`, guard `+0x7c`, victim `+0x80`, damage `+0x84` all pointing at `0x824fa588` (identical sizes corroborate one routine; "any contact bursts it"). Effect routines: one (SmallFire burst), as Xenon has one (`0x824fa478`): no PS3 effect without a Godot counterpart (`CharlotteDemonseed._burst` = `AttackFx.spark(.., 0, position)` + SE 0xab). **Rule 9 (can player attacks break the seed?):** Charlotte's own seed is a player shot: not breakable (no flag 8). The enemy-owned seed (Man-eating Plant's Demonseed, same class) IS breakable: syoku.md CONFIRMED (`+0xb0 |= 8` for an enemy owner, `0x82533878` owner branch), built as `EnemyDemonseed.hurt_rect()` / `take_player_hit()` (`enemy_demonseed.gd`); the PS3 child's `OnDamage` override (76 B, the same size as the three contact slots) corroborates that a hit on the seed runs the burst. Candle contact (CC-CH-1): built (`CharlotteDemonseed.on_hit` -> `_burst`; test `candle_contact_charlotte_test`), so the `a` "build status not stated" is stale. No mismatch, no fix.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: `ShotSyokuSeed` / `ShotSyokuSeedChild` (the Man-eating Plant "Syoku" seed pair, `0x821ed568` / `0x821ed620`), the state names `MainTaskInit` / `MainTaskShot` / `MainTaskEnd`, `Effect::SmallFire` for the burst, the factory names `CreateDeamonSeed`. The plant's other shot, the seed ball (`0x824fa768`), has its own PS3 class not looked up here (syoku.md step 14). Possible follow-up (Ghidra, not run): `MainTaskShot` constants (15, 60, 2) as a cross-check only; already CONFIRMED from Xenon. No shader / data read.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: none to settle: `a` has no INFERRED item (cull, burst, flags, candle contact all CONFIRMED from Xenon). The class pairing Xenon `0x821ed568` / `0x821ed620` = PS3 `ShotSyokuSeed` / `ShotSyokuSeedChild` stays INFERRED (names + sizes, bodies not read); no FACTS.md change.
