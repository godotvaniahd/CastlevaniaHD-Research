# Ghost (Soma RB guardian soul, local 0x12)

Kind: soul. Used by: [Soma](../../characters/soma.md).
Migrated 2026-11-01 from `docs/roadmap/M1/13-Soma-Souls.md` "Player attack checklist": facts copied verbatim, tags kept.
Shared soul-system facts (hits of soul shots, re-hit, B cast in the DLL, Guardian RB driver, fan cross-check) stay in [SOULS.md](../../SOULS.md); the original task checklist and findings in M1/13.

## Table rows (from the character doc)
| soul | exe routines | Godot | status |
|---|---|---|---|
| Ghost (0x12, RB) | summon v5 -> `0x8257adf8`, init `0x8257b0c0`, start `0x8257b148`, search `0x8257b228` / `0x8257b3f8`, update `0x8257b6e0` | `SomaSoulGhost` | F (turn 0.03, speed 0, range 210, frame box 2026-10-31) |

## Tick-box notes (source copy)
- Ghost: same as Bat; [x] 9 no sound in the update; [x] 6 A_BOR1 frame box 14 x 14.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing: it flies on (shot base contact `0x82534be0` -> `+0x94` = blr `0x825f4170`). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects.
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. (SO-G9c built 2026-11-21, `soma_souls_g7_test`) Effects and draw: built including **the anim afterimage trail of the update `0x8257b6e0` (life 0.3, scale0 1.0, interval 0.1; same code as the Bat soul's, bat.md "Afterimage trail"), found 2026-11-21 (gap pass 2), now built** (SO-G9c).
- [x] 9. Sounds: every SE / voice with its trigger.
- [x] 10. Edge cases: hit or death mid-cast, petrify, co-op / N players, target loss.
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED / INFERRED item open: the guardian walk, follow steering, flip by direction, frame box 14 x 14, afterimage (0.3, 1.0, 0.1) are CONFIRMED and built (`SomaSoulGhost`, SO-G9c); the only open line is the box-flags fix SO-P5-5 (flags 0x80001002 vs the build's 0), tracked in the roadmap, not an INFERRED tag.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees (structure, vtable map + symbol sizes, no Ghidra): PS3 `SmnGhost` (the `ShotSmn` summon family, soul-only; created by `ShotCreate::Soul::CreateGhost` 408 B) is the twin of `SmnBat` (bat.md b, CLEAN) with identical sizes where the doc says "same as Bat": `Initialize` 160 B = init `0x8257b0c0`, `Update` 596 B (= Bat's 596), `SearchNearEnemy` 1352 B (= Bat's 1352) = search `0x8257b228` / `0x8257b3f8`, `GetSpeed` 180 B (= Bat's) = the speed moving 0.5 per frame toward the cruise speed, `GetTargetRot` 452 B (= Bat's) = the turn 0.03 steering, `UpdateParallel` 4700 B = update `0x8257b6e0`, `SetAttackCollision` 152 B = the frame-box walk (A_BOR1 14 x 14), `Draw` 4 B stub, `PostInitLoading` 248 B. Ghost-only `FixFlip` 244 B = the flip by horizontal direction (`0x8257c460`); no `GetAccel` / `GetAnimeSpeed` (Bat-only), agreeing with speed 0 anim steering in the doc. Godot `SomaSoulGhost` has the matching set. No mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names `SmnGhost` (+ `SearchNearEnemy`, `GetSpeed`, `GetTargetRot`, `FixFlip`, `SetAttackCollision`), `ShotCreate::Soul::CreateGhost`; no data or shader.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item here; the Bat twin is already audited and a Ghidra read of `SmnGhost::UpdateParallel` would only repeat the Xenon-CONFIRMED update.

## Also from `docs/SOULS.md`: Soma (migrated 2026-11-01, verbatim)
## Table rows (from the character doc)
| id | name | type | MP | ATK lv1 | ATK max | max lv | drop o2c |
|---|---|---|---|---|---|---|---|
| 32 | Ghost | guardian | 2 | 4 | 32 | 9 | 1 |

## Facts (verbatim)
- **Box flags (read 2026-11-22, Opus souls pass; CONFIRMED)**: the class ctor `0x8257adf8` runs the shot base `0x82534a18(.., category 0, row 0x12, 0xc, 0)`: flags = `0x82533088(0, 0x12)` = 0x80000002 | element (o12 0x80 = bit 7 -> 0x20 << 7 = **0x1000**) = **0x80001002**, knock 0, re-hit o2e 60 f. The build's guardian walk passes flags 0 (no `hit_flags` meta): fix SO-P5-5.
- **Ghost** (32, local 0x12, class 5; summon variant 5 -> class `0x8257adf8`, init `0x8257b0c0`, update `0x8257b6e0`; built 2026-10-24, `soma_soul_ghost.gd`): sprite `data/opd/skill/mg/p_mg13.opd` anim 1 (A_BOR1), flipped like its owner while following, by the horizontal direction only in the attack (`0x8257c460`); count 1 / 2 / 3 by type like the Bat; spawn owner centre + (+-30, -70); cruise speed 70 + rand(0..70), the speed moves 0.5 per frame toward it; follow step = min(speed, distance to the anchor) + 10 + 0.2 rand(-10, 10); anchor = owner centre + (+-30, -50) + (20 cos p, 30 sin p), p = (pi / n) 1.7 (i - 1) + t; fade +400 / -600 per s. Attack: faded in, cooldown spent and a 1-in-100 roll per frame (rand(0..100) + 200 divisible by 200) -> search (`0x8257b3f8`) -> turn toward the target, +2 per frame up to 80 until within sqrt(20) px or 3.0 s, then brake x0.95 per frame down to the cruise speed; cooldown 3.0 s. Read 2026-10-31: heading turn **0.03 rad per update** (`0x8224ee38`, `0x821beebc`; was 6 rad/s INFERRED), speed `+0x1a0` starts 0 (ctor `0x8257adf8`), search radius **210 px** (`0x82533fa0` list, `0xd2`); no sound in the update. Hit box (2026-10-31): the A_BOR1 frame box 14 x 14 at (-6, -8) from the position (frame pivot (24, 22)), mirrored when flying left; sprite placement fixed the same way as the Bat (pivot was ignored). Classes 9 / 14: no chapter 1 soul. Medusa Head (class 10) and Final Guard (class 13) are never driven.

## Exe read, whole class (2026-12-25, CONFIRMED; corrects the older notes on this page)
Pre-update `0x8257b228`, update `0x8257b6e0`, box slot `0x8257c610`; shared Godot base `SomaSoulFamiliar`, test `soma_familiar_test` (failed on the old code).
- **Side and look**: every pre-update writes the owner centre (`+0x178`) and his mirror byte (`0x82449f80`: `+0x1e0` = 2 while he looks right). Spawn (30, -70) and anchor (30, -50) have x negated while `+0x1e0` = 2: the familiar floats **behind** Soma and changes side when he turns. The part takes that flip while following (the art looks left). Was: in front, fixed at the cast, flipped by the flight direction (so drawn backwards).
- **Search**: the 1-in-100 roll (faded in, cooldown spent; the cooldown only runs while following) **arms** `+0x1ed`, which stays set: from then on the surroundings are searched every update until a hurt box is found. Was: one look per successful roll.
- **Aim**: the target's aim point (`+0xf37c / +0xf380`) is read once more on the first attack update (sub 0 clears `+0x1ec`); the attack goes to that point, it does not follow the target.
- **Fade**: alpha is a byte, +400 dt per following update **also while released**, then -600 dt: 6 up, 10 down, gone after about 63 updates (1.05 s). Was 0.43 s.
- **Attack**: starts at the follow step's speed and gains **2** px/s per update up to 80 (`0x821d8f38` = 2.0; was 0.5). Sub 0 looks toward the target, sub 1 looks along vx (`0x8257c460`).
- **Box** while alpha >= 127.5. Released, it fades while following and in sub 1 of the attack.
