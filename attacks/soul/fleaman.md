# Fleaman (Soma bullet soul, local 0x1f)

Kind: soul. Used by: [Soma](../../characters/soma.md).
Migrated 2026-11-01 from `docs/roadmap/M1/13-Soma-Souls.md` "Player attack checklist": facts copied verbatim, tags kept.
Shared soul-system facts (hits of soul shots, re-hit, B cast in the DLL, Guardian RB driver, fan cross-check) stay in [SOULS.md](../../SOULS.md); the original task checklist and findings in M1/13.

## Table rows (from the character doc)
| soul | exe routines | Godot | status |
|---|---|---|---|
| Fleaman (0x1f) | summon v2, flea `0x8257d190`, hit `0x8257dd08` | `SomaSoulFleaman` | F; probe points + burn effect I |

## Tick-box notes (source copy)
- Skeleton, Axe Knight, Merman, Sniper, Fleaman, Spittle Bone, Une: [x] 1 routines [x] 2 costs / gates [x] 3 cast state [x] 4 spawn [x] 5 object state machine [x] 6 boxes (breakable by the player: no, they are the player's shots; enemy shots that hit them: bone / axe / flea / flames / water pass through, the arrow is knocked away, SOULS.md "Hits of soul shots") [x] 7 damage (`0x82533878`) [x] 8 effects / draw (Fleaman burn, Merman water look, Une puff: read 2026-11-21 gap pass 2, built SO-G9; each soul's own checklist below) [x] 9 sounds (the cast pushes no SE: 0x186 belongs to the co-op combo Enter `0x830a9eb8`, the cast plays the voice vt+0x45c(3, soul) (soma.md step 9; summary line corrected 2026-11-22); per-soul cues from the objects: Spittle 0x6c, Une 0x99 / 0x38, Sniper 0x5a, Fleaman 0x9a / 0xab, Merman 0x9b) [~] 10 edge cases (above) [x] 11 docs [x] 12 test yes (`soul_fire_ch1_test`, `soul_fire_test`, `soma_souls_test`, `attack_spam_test`); render of the shot souls still open (`soma_souls_render` covers Bat / Ghost / Gergoth).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (`0x8257dd08` needs message 2 + the toucher's owner entity; the candle has none). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects.
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw: burn = two burst emitters (30 rising p_com00 anim-0 objects, 31 flame blobs) + 4 / update alpha fade, read 2026-11-21 (gap pass 2; build SO-G9). **Built 2026-11-21 (SO-G9e: body mover (0, 7, 0, -7), box (-3, -7, 8, 18), burn emitters, `soma_souls_g7_test`).**
- [x] 9. Sounds: SE 0x9a per hop, SE 0xab every 5th tick of the burn (positional `0x82250ad8`); the cast itself pushes no SE (soma.md step 9).
- [x] 10. Edge cases: no owner link after the spawn (Soma hurt / dead / gone: the flea lives on); a cast cut before the push loses it; co-op: one flea per cast per player; a guard region reverses vx (`0x8257dd08`).
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; NO-TWIN for the flea body, host agrees, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (the table row said "probe points + burn effect I" before the 2026-11-21 gap pass 2; both were then read from the exe and built as SO-G9e, step 8, so nothing INFERRED remains)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: NO-TWIN for the flea body, host structure agrees: PS3 `ShotCreate::Soul::CreateFleaman` (400 B at 0x6b7168) is built exactly like `CreateBat` / `CreateGhost` (one `CShot_PlayerShot` base ctor + the `ShotSmn` host vtable, same TOC loads), i.e. the flea is a `ShotSmn`-family summon, like the Xenon flea `0x8257d190` that sits in the same code run as the bat update `0x82579c00`. But the demo has no named flea class: `ShotSmn::CreateChild` (3872 B) names `SmnNirs` / `SmnGhost` / `SmnBat` and builds further children inline without a symbol (`SmnSkel` / `SmnGunman` / `SmnAmala` / `SmnSkelBone` are the other named members); grepped `all_symbols.tsv` / `vtables.tsv` for Flea / Fleaman / burn: only `CreateFleaman` exists. So the hop, probe points, burn emitters, SE 0x9a / 0xab and the guard-region reverse have no PS3 name to compare; they stay Xenon-CONFIRMED (steps 5-9 read from the exe, built SO-G9e)
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none: no flea / burn class name in the demo; only the `ShotSmn` host (already covered in bat.md / ghost.md) is shared
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open and the demo has no flea body to cross-check

## Also from `docs/SOULS.md`: Soma (migrated 2026-11-01, verbatim)
## Table rows (from the character doc)
| id | name | type | MP | ATK lv1 | ATK max | max lv | drop o2c |
|---|---|---|---|---|---|---|---|
| 46 | Fleaman | bullet | 12 | 4 | 32 | 1 | 2 |

| soul (id, case) | enemies | MP | effect (class) | status |
|---|---|---|---|---|
| Fleaman (46, 0x1f) | 32 | 12 | summon 0x82577348 variant 2 -> one flea 0x8257d190 (`soma_soul_fleaman.gd`) | built |

## Facts (verbatim)
- **Fleaman**: summon variant 2 makes one flea (`0x8257d190`, p_ub05 frames 8/9/10 by vy < -24 / <= 24 / > 24, box 8x18). Spawn cast + (10s, -20), v = (s 120 frand(0.7, 1.2), randint(-100, 100) 0.1 - 70); per frame vy += 10 + 0.4 t^2 (t since the hop), vy <= 300; wall ahead reverses vx; on the floor falling: SE 0x9a, hop vy = frand(-5, 5) - 70 (192 in 337) or frand(-20, 20) - 220; harmless after 3 s, burn fade (alpha -4 per frame, SE 0xab every 5th frame). **Gap pass 2 (2026-11-21, Opus, CONFIRMED from `0x8257d3d8` / `0x8257d4a8`)**: the post-init `0x8257d3d8` shows the part, depth u16 `+6` x `0x821de404` + `0x8292fb98`, flip 2 when `+0x18c` was 0 (facing), and sets **`+0xb4` = 1**: the weapon base update `0x824823a0` runs the **body terrain mover** `0x82484eb0` (the SO-G1 mover, FACTS "DLC shot terrain mover") with the rect written every update: `+0x11c..+0x128` = **(0, 7, 0, -7)**; the floor test is that mover's airborne byte `+0x10c` (0 = on the floor). Wall: while airborne, the right-wall probe `0x823c2720` at (**x + 5 unit(v).x**, y) (`0x821f8a10` = 5) finding a wall (< 0) -> **vx = -vx** (`0x821f8a50` = -1). Hop when `+0x10c` = 0 and vy >= 0. **Burn** (state 2, sub 0): hit off (`+0x106` = 0), v = 0; burst emitter `0x82228780` (EFFECTS.md) at the flea, radius **10**, **0.7 s**, **30** objects (depth 65535), factory `0x8257dea0`: a p_com00 object `0x8222d4d0` type 0 (anim 0), velocity (0, **-5**), acceleration (0, **-frand(100, 400)**) (rises and speeds up); and a second emitter `0x8257df88` at the flea + (0, 10) (decompile lane reading), radius **6**, **0.4 s**, **31** objects, factory `0x8257e070`: the shared flame blob `0x824970a0` (FACTS "Flame blob 0x824970a0 wobble"), drift `+0xa8 / +0xac` = (**frand(-0.5, 0.5)**, **-frand(1.0, 1.5)**) (big-endian CONCAT44: the high word is x; the blobs rise), colour **0xffcc7f99**, damping (frand(0.85, 0.95), frand(0.85, 0.95)), `+0xbc` = **0.6**. Sub 1: clock += dt; SE **0xab** (`0x82250ad8` at the flea) when int(clock x 60) % 5 == 0; alpha = 255 - 4 x updates (`0x821c070c` = 4 added per update, not dt-scaled) written to the part colour; alpha <= 0 -> part hidden, state 3 -> removal flag `+0x17` (about 1.06 s). Hop sound: SE **0x9a** (`0x82250ad8`) at each floor hop. No owner read after the spawn (the flea is independent of Soma: owner hurt / death / removal do nothing to it).

