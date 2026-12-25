# Amalaric Sniper (Soma bullet soul, local 9)

Kind: soul. Used by: [Soma](../../characters/soma.md).
Migrated 2026-11-01 from `docs/roadmap/M1/13-Soma-Souls.md` "Player attack checklist": facts copied verbatim, tags kept.
Shared soul-system facts (hits of soul shots, re-hit, B cast in the DLL, Guardian RB driver, fan cross-check) stay in [SOULS.md](../../SOULS.md); the original task checklist and findings in M1/13.

## Table rows (from the character doc)
| soul | exe routines | Godot | status |
|---|---|---|---|
| Amalaric Sniper (9) | summon `0x82577348` v3, count `0x82577520`; archer vtable `0x821f2a40`; arrow ctor `0x82497a20`, fly `0x82497f68`, hit `0x82498c28` / `0x82498c50` | `SomaSoulSniper` | F |

## Tick-box notes (source copy)
- Skeleton, Axe Knight, Merman, Sniper, Fleaman, Spittle Bone, Une: [x] 1 routines [x] 2 costs / gates [x] 3 cast state [x] 4 spawn [x] 5 object state machine [x] 6 boxes (breakable by the player: no, they are the player's shots; enemy shots that hit them: bone / axe / flea / flames / water pass through, the arrow is knocked away, SOULS.md "Hits of soul shots") [x] 7 damage (`0x82533878`) [x] 8 effects / draw (Fleaman burn, Merman water look, Une puff: read 2026-11-21 gap pass 2, built SO-G9; each soul's own checklist below) [x] 9 sounds (the cast pushes no SE: 0x186 belongs to the co-op combo Enter `0x830a9eb8`, the cast plays the voice vt+0x45c(3, soul) (soma.md step 9; summary line corrected 2026-11-22); per-soul cues from the objects: Spittle 0x6c, Une 0x99 / 0x38, Sniper 0x5a, Fleaman 0x9a / 0xab, Merman 0x9b) [~] 10 edge cases (above) [x] 11 docs [x] 12 test yes (`soul_fire_ch1_test`, `soul_fire_test`, `soma_souls_test`, `attack_spam_test`); render of the shot souls still open (`soma_souls_render` covers Bat / Ghost / Gergoth).

- **Candle contact (2026-11-23, CONFIRMED)**: the arrow reacts as on an enemy (`0x82498bc8` filter p4 0 -> `vt+0x84` `0x82498c28`: `+0x199` = 1, in state 2 -> `vt+0x90`). Godot: CC-SO-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects.
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw: archer grow-in / fade (above); the player arrow's frame afterimage (blue, 0.5 / 1.0 / 0.1) read 2026-11-21 (gap pass 2; SO-G9). **Built 2026-11-21 (SO-G9b, `soma_souls_g7_test`).**
- [x] 9. Sounds: SE 0x5a at archer tick 39 (`0x82579010`); the arrow class plays none for a player owner; the cast pushes no SE (soma.md step 9).
- [x] 10. Edge cases: archers and arrows read no owner after the spawn; an arrow is knocked away on its first hit (trail deleted at once); co-op: one summon per cast per player.
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: (1) no INFERRED / INFERRED tag open: archer timings and grow-in curve, arrow spawn / speed / box, tile knock-away (PC-O4) and frame afterimage (SO-G9b) are all CONFIRMED and built (`SomaSoulSniper`); (2) the soul reuses the enemy arrow class with a player owner (`+0x19c` = 0 sprite branch, trail), shipped as such.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees: the arrow is PS3 `ShotAllow` and the archers are `SmnAmala` (member of the `ShotSmn` summon family), both audited in enemies/amala.md (b: agrees, no fix; `ShotAllow` breakable / knock-away, blur trail start = our frame afterimage, `SmnAmala::gMGSmnDisp` = the grow-in, ctor (owner, Point2, FLIP, int, uint) = our summon variant / type); soul form = player owner (no enemy flag, trail on).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names `SmnAmala` (archer: Initialize / Update 608 B / UpdateParallel 1364 B / `gMGSmnDisp` grow-in), `ShotAllow` (arrow), `Effect::BlurBase::StartBlur` / `StopBlur` (arrow afterimage), `ShotSmn` (family base); no data or shader.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item here; the afterimage values (0.5 / 1.0 / 0.1, 0x0000ff80) stay Xenon-CONFIRMED (the PS3 blur class is a name only).

## Also from `docs/SOULS.md`: Soma (migrated 2026-11-01, verbatim)
## Table rows (from the character doc)
| id | name | type | MP | ATK lv1 | ATK max | max lv | drop o2c |
|---|---|---|---|---|---|---|---|
| 23 | Amalaric Sniper | bullet | 12 | 14 | 112 | 3 | 1 |

| soul (id, case) | enemies | MP | effect (class) | status |
|---|---|---|---|---|
| Amalaric Sniper (23, 9) | 5 | 12 | summon 0x82577348 variant 3 -> archers + arrows (`soma_soul_sniper.gd`) | built |

## Facts (verbatim)
- **Amalaric Sniper**: summon `0x82577348` variant 3, member count `+0x179` = 1 / 2 / 3 for type < 4 / 4..7 / 8 (level 1-4 / 5-8 / 9). Archer class (vtable 0x821f2a40, p_ub00 anim 0, no boxes): hidden at (s(-56 - 15k), -50 - 20i) from the cast point (i = 1..n, k = i - 1), waits 0.1 i s, grows in (per frame inv *= 1.12 from 8, p += 1/inv, y = -50 - (20k - 75) p, scale (p, 1 + 0.5(1 - p))), then anim: SE 0x5a at tick 39, arrow at tick 80, fade from tick 104 (alpha -5 per frame). Arrow = the enemy arrow class with a player owner: pos archer + (30s, -32), dir (s, 0), 600 px/s, box 10x10 15 px ahead, sprite p_ub00 frame 0; knocked away on its hit ((-sign vx * 120, -160), harmless, gone after 0.6 s). Damage `0x82533878(0, 9, Soma, type)` = soul damage (the summon's own type-0 value is not used by the arrows).

## Tile contact (Opus 2026-11-28, M2/22 (b)5; CONFIRMED)
The soul's arrow is the enemy arrow class (`0x82497a20`, load `0x82497c10` sets `+0x15e` = 1): in flight a tile byte of exactly 2 or 3 at the arrow position that passes the forward room trace knocks it away (vt+0x90, the same state 4 as a hit). Details: [enemies/amala.md](../../enemies/amala.md) "Tile contact". Godot `SomaSoulSniper.Arrow._tile_knock` (**PC-O4 built 2026-11-28**, `tile_precheck_owners_test`).

## Gap pass 2 (2026-11-21, Opus; CONFIRMED from the arrow update `0x82497f68` and dtor `0x82497b90`)
- The arrow class (`0x82497a20`, vtable `0x821ea258`) makes, when `+0x19c` = 0 (the p_ub00 sprite branch = the soul's arrow; the enemy sniper's arrows have `+0x19c` = 1 and no trail), a **frame afterimage** in its state 0: class `0x821e1a5c` (ctor `0x822509c0`, depth `0x821bd4a8`), frame `+0x70` = 0, **colour `+0x68` = 0x0000ff80** (RGBA: blue, alpha 0x80), flip byte 2 when `+0x174` > 0 else 0, trail start `0x82233d28(0.5, 1.0, 0.1)`, handle `+0x1a4`. Flight (state 2, `+0x190` = 0): the trail is moved to the arrow point every update. The first hit (`+0x190` set): hit off, the trail is stopped and **deleted at once** (`0x822329c8`); knock-away state: sampling stopped; the dtor deletes it too. Not built (SO-G9).

## Pictures (corrected 2026-12-25, CONFIRMED; `fx_pivot_test`)
p_ub00 has no pivot, its art offsets count: archer frame 1 = -32..48 x **-64..0** about his point (he stands on it; the arrow leaves at the bow, (30 s, -32)), arrow frame 0 = **-35..5** x -4..4 (the art lies behind the point; the box is the point + 15 px ahead, +-5, `0x824988c8`, `0x821f8a10` = 5). Godot centred both.
