# Bat (Soma RB guardian soul, local 0x21)

Kind: soul. Used by: [Soma](../../characters/soma.md).
Migrated 2026-11-01 from `docs/roadmap/M1/13-Soma-Souls.md` "Player attack checklist": facts copied verbatim, tags kept.
Shared soul-system facts (hits of soul shots, re-hit, B cast in the DLL, Guardian RB driver, fan cross-check) stay in [SOULS.md](../../SOULS.md); the original task checklist and findings in M1/13.

## Table rows (from the character doc)
| soul | exe routines | Godot | status |
|---|---|---|---|
| Bat (0x21, RB) | summon v4 -> `0x82579600`, init `0x825798c8`, update `0x82579c00`, search refresh `0x82579a30` | `SomaSoulBat` | F follow + attack + frame boxes (2026-10-31) |

## Tick-box notes (source copy)
- Bat: [x] 1 [x] 2 (RB toggle, MP drain) [x] 3 (no cast anim; summon) [x] 4 [x] 5 (rebuilt from the update 2026-10-31) [x] 6 OPD frame boxes with the pivot (flags 0x80000022 knock 100, read 2026-11-22) [x] 7 [x] 8 (sprite p_gs16 anim 2, pivot placement fixed 2026-10-31) [x] 9 (0x9e / 0x9f at the anim wrap, read 2026-11-21 gap pass 2) [x] 10 (release fade) [x] 11 [x] 12 test (`soma_guardian_test`), render `soma_souls_render`.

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
- [x] 8. Effects and draw: frame boxes / sprite / fade built; the anim afterimage trail (0.3, 1.0, 0.1) found 2026-11-21 (gap pass 2) **built 2026-11-21 (SO-G9c, `soma_souls_g7_test`)**; blink-out / release rules built (SO-G8).
- [x] 9. Sounds: SE 0x9e (follow) / 0x9f (attack) at the bat (`0x82250ad8`) on each update where the part's anim **wraps** (part byte `+0x4a` = 0: `0x8225c688` stores the result of the anim step `0x823d31c8` -> `0x823d3330`, which returns 0 on the update the anim time reaches its end; gap pass 2, 2026-11-21): once per anim loop, at the wrap.
- [x] 10. Edge cases: hit or death mid-cast, petrify, co-op / N players, target loss.
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: (1) no INFERRED / INFERRED tag open: follow / attack steering, search refresh, frame boxes (flags 0x80000022, knock 100), SE 0x9e / 0x9f at the anim wrap, afterimage (0.3, 1.0, 0.1) and the blink-out / release rules are CONFIRMED and built (`SomaSoulBat`, SO-G8 / SO-G9c).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees (structure, no enemy twin): PS3 `SmnBat` (the `ShotSmn` summon family, soul-only; no enemy doc owns it) lines up by name and role with the Xenon routines: `Initialize` 160 B = init `0x825798c8`, `UpdateParallel` 5648 B = update `0x82579c00`, `SearchNearEnemy` 1352 B = search refresh `0x82579a30`, `GetSpeed` / `GetAccel` / `GetTargetRot` / `GetAnimeSpeed` = the chase steering and anim speed, `SetAttackCollision` 36 B = the frame-box walk through the base (no own quad), `NSSmnBat::GetBlurEffect` = the anim afterimage trail. No mismatch found; function bodies not read (names / sizes only).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names `SmnBat` (+ `SearchNearEnemy`, `GetSpeed`, `GetAccel`, `GetTargetRot`, `GetAnimeSpeed`), `NSSmnBat::GetBlurEffect` = the afterimage class hook; no data or shader.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item here; a Ghidra read of `SmnBat::UpdateParallel` would only repeat the Xenon-CONFIRMED update.

## Also from `docs/SOULS.md`: Soma (migrated 2026-11-01, verbatim)
## Table rows (from the character doc)
| id | name | type | MP | ATK lv1 | ATK max | max lv | drop o2c |
|---|---|---|---|---|---|---|---|
| 48 | Bat | guardian | 2 | 4 | 32 | 9 | 2 |

## Facts (verbatim)
- **Bat** (48, local 0x21, class 5): summon `0x82577348` variant 4 (`0x82577520`) -> `0x82579600` x count (1 / 2 / 3 for type < 4 / 4..7 / 8), update `0x82579c00`; damage = soul damage, re-hit o2e. Constants in `soma_soul_bat.gd` header (orbit ellipse 20 x 30, anchor (+-30, -50), spawn (+-30, -70), fade +400 / -600 per s). **Follow + attack read 2026-10-31 (player attack checklist, CONFIRMED)**: state 2 follow: speed `+0x1a0` (starts 0) moves +-1 per frame toward the cruise speed `+0x1a4` = 100 + rand(0..100); step = min(speed, distance to the anchor) (`0x8257ad18`) + 0.2 rand(-30, 30) + 30; heading `+0x1c4` turns at most **0.05 rad per update** (`0x8224ee38` with `0x821bfa40`: step toward the target angle, wrap at +-pi, snap when closer than the step) toward the anchor (angle `0x8257c580` = acos(x / len), negated when y < 0); vel = (cos, sin) x step. Attack roll as the Ghost's (below) with search radius **300 px** (`0x82533fa0` list, rings of 16 px nearest first, filter `0x8257b3f8`); found -> cooldown 3.0 s, state 3: sub 0 recoil vel -= dir x 100; sub 1 vel x 0.95 per frame for 0.5 s, then re-aim and speed 0; sub 2 speed +40 per frame up to 400, vel = dir x speed, until the target is within sqrt(30) px or 1.0 s; sub 3 speed and vel x 0.85 per frame until speed < cruise, then follow. Sounds: `SE 0x9e` (follow) / `0x9f` (attack) once per anim loop (`0x82250ad8`; trigger = the part's anim wrap, step 9). Hit boxes (2026-10-31): the OPD frame boxes of anim 2 (13 px wide, 12..29 px high), placed with the frame pivot (75, 58) (box getter `0x823d34e0`, SPRITES.md "Frame pivot") and mirrored about the position when flying left; the sprite was drawn 30 px off before (pivot ignored), fixed. **Box flags (read 2026-11-22, Opus souls pass; CONFIRMED)**: the ctor `0x82579600` runs the shot base `0x82534a18(.., category 0, row 0x21, 0xc, 0)`, whose flags `+0xb0` = attack-info builder `0x82533088(0, 0x21)` = 0x80000002 | element (o12 1 -> **0x20**) = **0x80000022**, knock |o10| = **100**, power `0x82533878` (soul damage), re-hit `0x82533c60` = o2e 16 f; the frame-box regions carry these flags. The build's guardian walk passes flags 0 (no `hit_flags` meta on the bat): fix SO-P5-5. Wing sound polarity read 2026-11-21 (gap pass 2): it plays at the wrap (step 9). **Afterimage trail (gap pass 2, 2026-11-21, Opus, CONFIRMED)**: the update makes, in its state 0, an anim afterimage `0x82250a78` of part 0 (anim **2**, flip from the part, scale 1.0, life **0.3**, scale0 **1.0**, interval **0.1**: `0x821c1240` / `0x82102fdc` / `0x821037d8`; handle `+0x1e8`); it is moved to the object point with the part flip every update; once the fade-in reaches alpha 255 (`+0x1e4` set) the trail restarts its samples (`0x82233d28(-1, -1, -1)`: clears and starts recording); the ending (`+0x16d` -> `+0x1e5`) stops the sampling (`+0x54 / +0x55` = 0, ghosts expire); the dtor deletes it. Colour = the trail's default sample colour (EFFECTS.md "Afterimage trail": rgb kept, alpha x f). **Not built** (the Godot class has no trail): build SO-G9.
- **Bat sprite** (2026-10-24): init `0x825798c8` loads `data/opd/skill/gs/p_gs16.opd` anim 2 (A_YABA_2), now drawn (was a purple placeholder).

## Exe read, whole class (2026-12-25, CONFIRMED; corrects the older notes on this page)
Pre-update `0x82579a30`, update `0x82579c00`, box slot `0x8257add0`; shared Godot base `SomaSoulFamiliar`, test `soma_familiar_test` (failed on the old code).
- **Side and look**: every pre-update writes the owner centre (`+0x178`) and his mirror byte (`0x82449f80`: `+0x1e0` = 2 while he looks right). Spawn (30, -70) and anchor (30, -50) have x negated while `+0x1e0` = 2: the familiar floats **behind** Soma and changes side when he turns. The part takes that flip while following (the art looks left). Was: in front, fixed at the cast, flipped by the flight direction (so drawn backwards).
- **Search**: the 1-in-100 roll (faded in, cooldown spent; the cooldown only runs while following) **arms** `+0x1ed`, which stays set: from then on the surroundings are searched every update until a hurt box is found. Was: one look per successful roll.
- **Aim**: the target's aim point (`+0xf37c / +0xf380`) is read once more on the first attack update (sub 0 clears `+0x1ec`); the attack goes to that point, it does not follow the target.
- **Fade**: alpha is a byte, +400 dt per following update **also while released**, then -600 dt: 6 up, 10 down, gone after about 63 updates (1.05 s). Was 0.43 s.
- **The box exists only in state 3 sub 2** (the dash; `0x8257add0` tests `+0x170` = 3 and `+0x174` = 2). Was: always when faded in.
- **Wings**: part anim rate (vt+0xec) = |v| x 0.01 while following, |v| / 110 while attacking. Released in mid-attack it ends the attack first.
