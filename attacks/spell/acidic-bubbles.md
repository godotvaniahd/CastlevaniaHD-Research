# Acidic Bubbles (Charlotte spell 5)

Kind: spell. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 5 | Acidic Bubbles | 15 | 4/16 | 1 | `0x8248c6d8` -> `0x824ab048` (0x1ac) | **built** (3c) |

| Local | Spell | Object vtable(s) to log | Class facts (CONFIRMED from ctors) |
|---|---|---|---|
| 5 | Acidic Bubbles | `821eac58` (emitter), `821ead10` (bubble) | **built**, section 3c |

| attack | exe routines | Godot | status |
|---|---|---|---|
| 5 Acidic Bubbles | `0x824ab048`, bubble `0x824ab5f8` / `0x824ab8b8` | `CharlotteAcidBubbles` | F; contact kinds 1 / 8 I |

## Facts (verbatim)
- **Acidic Bubbles** (`CharlotteAcidBubbles`): wrapper `0x8248c6d8`: emitter `0x824ab048` (vtable `0x821eac58`) on the body centre + (30 dir, -5) every frame, spread 15 deg (`0x821dfbbc`), bubble life 1.5 s, scale 0.2 -> 0.5 (vt+0x90 `0x824aaf50`). Count by type (`0x824ab1d8`, player owner): 6 / 7 / 7 / 8 / 8 / 10 / 10 / 12 / 12, one each 0.5 / count s; cue 0x16a. Bubble `0x824ab5f8` (vtable `0x821ead10`, `p_mg0e.opd` parts anim 0 "bubble" + anim 1 "high", damage (8, 5), re-hit 1 f), update `0x824ab8b8`: speed 60 + rand(-5, 5), heading y += sin(rand(-15, 15 deg)), wobble sign +-1; per frame: w = rand(-0.05, 0.05), heading y += 0.1 sign cos(8 (t + w)) + w, velocity = heading x speed, scale = min(0.2 + 0.5 t, 0.5); after 1.5 s or the first hit (`0x824ac1a0` / `0x824ac178`): cue 0x16b, anim 2 "spark", stop, removed. Hit region `0x824abe58` only in flight: half 20 x scale (`0x820f8cdc`). A tile contact pops it too (vt+0x6c `0x824ac1a0`, except contact kinds 1 / 8). Tile kinds 1 / 8 pass without a pop: CONFIRMED + built (AB-K1), see characters/charlotte.md attack table row 5.

## Exe read (Opus 2026-11-18; CONFIRMED)
- **Tile contact kinds** (bubble vt+0x6c `0x824ac1a0`): the shared tile check passes the tile type byte (`0x823c31d8` at position + probe offset; FACTS: 0x01 = floor-only / jump-through cell); types **1 and 8 are ignored** (the bubble passes jump-through floors and type-8 cells); any other type pops it while it flies (state `+0x17c` = 1: `+0x1a4` = 1, hit off); in the other states only when the collision byte at its own point (`0x823c2230`) is set. The bubble update `0x824ab8b8` state 1 then plays SE 0x16b, anim 2 (pop) and goes to state 2 (stopped, removed after the pop anim). Build AB-K1.

## Tick-box notes (source copy)

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 5 (FACTS "Attack-info builder"): o0c 1026, o08 150 -> **0x80004042**, knock |o08| = 150. Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

- **Candle contact (2026-11-23, CONFIRMED)**: the bubble **pops** (`0x821ead10` `0x82498bc8` -> `vt+0x84` `0x824ac178`). Godot: CC-CH-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes (2026-11-21 audit): square half 20 x scale only in flight (`0x824abe58`, `charlotte_acid_bubbles.gd` HALF), flags 0x80004042 knock 150 (CH-F1), power category 8 row 5, re-hit 1 f; first hit pops it; breakable enemy shots are hit through `CharacterSpells.hit_bones` and end the spell like an enemy contact (CH-R9); the spell object is a player shot (not breakable).
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw (2026-11-21 audit): p_mg0e "bubble" + "high" parts, scale 0.2 -> 0.5, pop = anim 2 "spark" then freed (all read 2026-10-29 / 2026-11-18, built); no trail in the exe.
- [x] 9. Sounds (2026-11-21 audit): SE 0x16a at the emitter, SE 0x16b at each pop (`charlotte_acid_bubbles.gd`); cast voice `VX_CHA_WAZA16` (variant 0x1e + local, CH-V1, `charlotte_test` "CH-V1").
- [x] 10. Edge cases (2026-11-21 audit): hurt / knock / death, floor loss and landing end the cast (`CharacterSpells._cast_step`); petrify ends it (`Player.begin_stone` -> `soul.cancel()`, state 0x1e Enter `0x830a8ea8`: no swing / cast; test ST-T1); MP stays paid when the shot is lost; after the push the object does not depend on the caster and is freed with it (`charlotte_spells_free_test`); co-op: each player's `CharacterSpells` keeps its own per-target re-hit list (= the victim list under that attacker's key, FACTS "Victim re-hit list"), her spells query enemy hurt boxes only (never partners).
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: (`godot/tests/tools/charlotte_spells_render.gd`, every spell both facings, 7 snapshots 0.1..3 s, leftover count after 8 s; looked at 2026-11-19) and `charlotte_spells_free_test` (cast at level 1 / 9, both facings, caster removed mid-flight, nothing left).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - none tagged INFERRED / INFERRED / GAP in the body
    - tile kinds 1 / 8 pass without a pop: shipped, CONFIRMED and built (AB-K1)
    - candle contact (CC-CH-1, CONFIRMED 2026-11-23): shipped pops on contact; build status not stated
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees (2026-12-11, vtable map + PS3 EBOOT bodies read with capstone (`tools_ext/py/python.exe -I`, PPC64, TOC-resolved constants, no Ghidra)): PS3 `ShotBubble` = the emitter (own: Initialize 220 B, Terminate stub, UpdateSerial 656 B spawns `ShotBubbleChild` by the constants 60 (speed) / 0.2 (start scale) / 0.5 (interval 0.5 / count, scale cap), UpdateParallel 384 B = `StgSound::PlayPos` (cue 0x16a), `SetShotScale`) and `ShotBubbleChild` = the bubble (own: Initialize 476 B = 2 `AddAnimation` + `GetAttackAttr / Power / InvincibleTime`, UpdateParallel 2108 B, PostUpdate, OnHitCallback 124 B -> `ENEMY::UTILITY::IsHit`, OnHitObject 212 B -> `Hit::Manager::GetOverKind`, OnDamage 32 B, SetAttackCollision 540 B, `SetSpeed`, `SetShotScale`) = Xenon emitter `0x824ab048` + bubble `0x824ab5f8` / `0x824ab8b8` (tile `0x824ac1a0`, after-hit `0x824ac178`, region `0x824abe58`). Constants read in the child: speed 60 +- 5 (`RandFloatRange(-5, 5)`), heading `sin(ToRadian(RandRange))` = +- 15 deg, wobble w +- 0.05, `sin(8 (t + w))` x 0.1, scale cap 0.5, two `PlayPos` / `SetAnime` pop sites (cue 0x16b, anim 2), box half 20. OnHitObject = the tile-kind check (`GetOverKind` = our contact kinds 1 / 8 pass, AB-K1). Shipped `CharlotteAcidBubbles` agrees (including `on_hit` pop = the candle-contact line). Rule 9 (breakable by player attacks?): no; neither class has a hurt-rect / `OnHitVictim` / take-hit override, the child only pops on its own contact (OnHitCallback / OnDamage / tile), same as the doc ("player shot, not breakable"). Name pairing INFERRED, bodies and constants agree.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names + constants only: `ShotBubble` / `ShotBubbleChild`, `SetSpeed` / `SetShotScale` (the emitter-to-bubble parameters: speed 60 and scale 0.2 -> 0.5), the `Hit::Manager::GetOverKind` name for the tile-kind test. The generic ctor `(id, Point2, Vector2, float, ...)` has no owner argument, so the same class may also serve an enemy emitter (the Xenon "player owner" count branch hints at it); not a Charlotte matter. No shader / compiled data.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: none settled: all values were already CONFIRMED from Xenon (build AB-K1 for kinds 1 / 8, the candle pop `on_hit` is built); the PS3 only repeats them. No INFERRED item in the body (step a: none).
