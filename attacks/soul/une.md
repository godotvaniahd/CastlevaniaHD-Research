# Une (Soma bullet soul, local 0xd)

Kind: soul. Used by: [Soma](../../characters/soma.md).
Migrated 2026-11-01 from `docs/roadmap/M1/13-Soma-Souls.md` "Player attack checklist": facts copied verbatim, tags kept.
Shared soul-system facts (hits of soul shots, re-hit, B cast in the DLL, Guardian RB driver, fan cross-check) stay in [SOULS.md](../../SOULS.md); the original task checklist and findings in M1/13.

## Table rows (from the character doc)
| soul | exe routines | Godot | status |
|---|---|---|---|
| Une (0xd) | seed `0x82551e40` | `SomaSoulUne` | F; box / sprite anchor I |

## Tick-box notes (source copy)
- Skeleton, Axe Knight, Merman, Sniper, Fleaman, Spittle Bone, Une: [x] 1 routines [x] 2 costs / gates [x] 3 cast state [x] 4 spawn [x] 5 object state machine [x] 6 boxes (breakable by the player: no, they are the player's shots; enemy shots that hit them: bone / axe / flea / flames / water pass through, the arrow is knocked away, SOULS.md "Hits of soul shots") [x] 7 damage (`0x82533878`) [x] 8 effects / draw (Fleaman burn, Merman water look, Une puff: read 2026-11-21 gap pass 2, built SO-G9; each soul's own checklist below) [x] 9 sounds (the cast pushes no SE: 0x186 belongs to the co-op combo Enter `0x830a9eb8`, the cast plays the voice vt+0x45c(3, soul) (soma.md step 9; summary line corrected 2026-11-22); per-soul cues from the objects: Spittle 0x6c, Une 0x99 / 0x38, Sniper 0x5a, Fleaman 0x9a / 0xab, Merman 0x9b) [~] 10 edge cases (above) [x] 11 docs [x] 12 test yes (`soul_fire_ch1_test`, `soul_fire_test`, `soma_souls_test`, `attack_spam_test`); render of the shot souls still open (`soma_souls_render` covers Bat / Ghost / Gergoth).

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
- [x] 8. Effects and draw: p_ub05 A_UNE0 / A_UNE1 with the frame pivot (63, 63); end puff = p_com00 anim 0 at (x, y - 6) (read 2026-11-21, gap pass 2; build SO-G9). **Built 2026-11-21 (SO-G9f, `soma_souls_g7_test`).**
- [x] 9. Sounds: SE 0x99 on landing, SE 0x38 at the end; the cast pushes no SE (soma.md step 9).
- [x] 10. Edge cases: independent of Soma after the spawn; a guard / shield region ends the plant early (vt+0x90); enemies are pierced; co-op: one seed per cast per player; a cast cut before the push loses it.
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (every value CONFIRMED from the exe / DLL; the only INFERRED line is a cost cross-check, not a shipped value)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `CShot_Une` (a `CShot_PlayerShot` subclass; the Une plant seed) own overrides: `Initialize`, `PostInitLoading`, `UpdateSerial`, `UpdateParallel`, `OnHitObject`, `OnShieldHitCallback` (= the guard / shield region ending the plant early, vt+0x90 here); everything else inherited from `CShot_PlayerShot` / `Shot` (`OnHitCallback`, `Destroy`, `Finish`), which matches the doc: independent seed, candle contact = shot-base no-op, enemies pierced. The enemy-side twin `Une` / `CShot_Une` was already audited in enemies/sf_une.md b (its fix PS3-sf_une-1, the additive puff sparks, is built and shared with the soul's end puff). No mismatch (see enemies/sf_une.md; vtable map + method names, no Ghidra)
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only (the PS3 class and override names above); no data / shader in this class
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle, no INFERRED item open; name-level matches stay INFERRED and the Xenon values stay CONFIRMED [name-only pairing, no value depends; closed for C.3]

## Also from `docs/SOULS.md`: Soma (migrated 2026-11-01, verbatim)
## Table rows (from the character doc)
| id | name | type | MP | ATK lv1 | ATK max | max lv | drop o2c |
|---|---|---|---|---|---|---|---|
| 27 | Une | bullet | 5 | 4 | 32 | 3 | 4 |

| soul (id, case) | enemies | MP | effect (class) | status |
|---|---|---|---|---|
| Une (27, 0xd) | 5 | 5 | seed / plant 0x82551e40 (`soma_soul_une.gd`) | built |

## Facts (verbatim)
- **Une**: seed `0x82551e40` (p_ub05 A_UNE0 / A_UNE1): pos cast + (10s, -8), v = (s 100, 100) (x 140 at type 4 = level 5 only), vy += 588 dt below 250, harmless in flight; on the floor: stop, SE 0x99, sprout anim (20 ticks), then harmful while A_UNE1 loops for 3.0 + 0.25 type s (3.0 s at level 1, 5.0 s at level 9), then SE 0x38, puff, gone. **Gap pass 2 (2026-11-21, Opus, CONFIRMED from the seed class, vtable `0x821f0cc8`)**: boxes = the weapon base frame-box walk `0x824844b8` (vt+0x78) in plain mode (the weapon base ctor `0x82481d60` clears `+0xc1` / `+0x159` / `+0x15a`): OPD frame box - **frame pivot (63, 63)** of the Une frames 21..28 (A_UNE1 box (55, 51, 18, 15) -> **(-8, -12, 18, 15)**; the build's (64, 64) origin is 1 px off). Landing = tile contact slot vt+0x6c `0x82552458` (once, state 0 only, `+0x180` = 0): lands on a tile with bit 0 (solid) or 0x20, or with slope bits 0xc0 and bit 1 clear; never on slope bits with bit 1 set; any other contact only when the tile offset `0x82483d08` has |y| > 0.5; landing: v = 0, part `+0x4c` = 1, **SE 0x99** at the seed. Guard contact slot vt+0x90 `0x825525a0`: once the plant is up (`+0x15`) a guard / shield region (flag 0x10) **ends it early** (state 3, hit off); enemy contact vt+0x94 = stub (pierces). **End** (state 3, `0x82552240`): removal flag, **SE 0x38**, one p_com00 object `0x8222d4d0` type 0 (**anim 0**) at **(x, y - 6)** (`0x821f8960` = 6), depth `0x82901538` + `0x8292e260`. No owner read after the spawn.

