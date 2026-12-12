# Axe Knight (Soma bullet soul, local 8)

Kind: soul. Used by: [Soma](../../characters/soma.md).
Migrated 2026-11-01 from `docs/roadmap/M1/13-Soma-Souls.md` "Player attack checklist": facts copied verbatim, tags kept.
Shared soul-system facts (hits of soul shots, re-hit, B cast in the DLL, Guardian RB driver, fan cross-check) stay in [SOULS.md](../../SOULS.md); the original task checklist and findings in M1/13.

## Table rows (from the character doc)
| soul | exe routines | Godot | status |
|---|---|---|---|
| Axe Knight (8) | ctor/frames `0x824990f0`; vt+0x2c `0x8249a050`, vt+0x30 `0x8249a140` | `SomaSoulAxe` | F |

## Tick-box notes (source copy)
- Skeleton, Axe Knight, Merman, Sniper, Fleaman, Spittle Bone, Une: [x] 1 routines [x] 2 costs / gates [x] 3 cast state [x] 4 spawn [x] 5 object state machine [x] 6 boxes (breakable by the player: no, they are the player's shots; enemy shots that hit them: bone / axe / flea / flames / water pass through, the arrow is knocked away, SOULS.md "Hits of soul shots") [x] 7 damage (`0x82533878`) [x] 8 effects / draw (Fleaman burn, Merman water look, Une puff: read 2026-11-21 gap pass 2, built SO-G9; each soul's own checklist below) [x] 9 sounds (the cast pushes no SE: 0x186 belongs to the co-op combo Enter `0x830a9eb8`, the cast plays the voice vt+0x45c(3, soul) (soma.md step 9; summary line corrected 2026-11-22); per-soul cues from the objects: Spittle 0x6c, Une 0x99 / 0x38, Sniper 0x5a, Fleaman 0x9a / 0xab, Merman 0x9b) [~] 10 edge cases (above) [x] 11 docs [x] 12 test yes (`soul_fire_ch1_test`, `soul_fire_test`, `soma_souls_test`, `attack_spam_test`); render of the shot souls still open (`soma_souls_render` covers Bat / Ghost / Gergoth).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (the Axe class `0x8249a140` acts on message 1 only; Belmont sweep). Godot: built (BS-I-1); [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects.
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw: frame afterimage on the player axe (0.5, 1.0, 0.1) read 2026-11-21 (gap pass 2; SO-G9). **Built 2026-11-21 (SO-G9a: lob (70 s, -300), trail, `soma_souls_g7_test`).**
- [x] 9. Sounds: launch **SE 0x1f** (`SE_PL_ATK_AXE`; the enemy axe, `+0x192` = 1, plays 0x54 instead), spin SE 0x53 every 20 ticks from age 0 until the first contact (shared with the enemy axe, axe_am.md); the cast pushes no SE (soma.md step 9).
- [x] 10. Edge cases: no owner read after the launch; enemy hits do not stop it (passes through, re-hit 0.417 s); a player-side axe has no breakable path; co-op: one axe per cast per player.
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: (1) no INFERRED / INFERRED tag open: lob (70 s, -300), spin SE 0x53, launch SE 0x1f vs the enemy 0x54 (`+0x192`), afterimage (0.5, 1.0, 0.1) and no-breakable-path are CONFIRMED and built (`SomaSoulAxe`, SO-G9a).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees: same class `ShotAxe` (Xenon axe `0x8249a140`) audited in enemies/axe_am.md (b: agrees, no fix; OnHitCallback / OnHitObject / OnHitShild / OnDamage / OnHitVictim / PreUpdate overrides match); soul form = player owner (`+0x192` = 0: SE 0x1f, passes through enemy hits, re-hit 0.417 s, no shield / breakable path). The NEEDS-RE left in axe_am.md is the host shield-vs-body hit order, which a soul axe (no shield) does not use.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names `ShotAxe` (and `ShotAxe::OnHitShild` etc.); `Shot_Dll_FCaxe` is the R. Axe Man soul, a different soul; no data or shader.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item here.

## Also from `docs/SOULS.md`: Soma (migrated 2026-11-01, verbatim)
## Table rows (from the character doc)
| id | name | type | MP | ATK lv1 | ATK max | max lv | drop o2c |
|---|---|---|---|---|---|---|---|
| 22 | Axe Knight | bullet | 12 | 8 | 64 | 9 | 2 |

| soul (id, case) | enemies | MP | effect (class) | status |
|---|---|---|---|---|
| Axe Knight (22, 8) | 50 | 12 | axe lob, axe class 0x82498ea8 (`soma_soul_axe.gd`) | built; passes through (CONFIRMED) |

## Gap pass 2 (2026-11-21, Opus; CONFIRMED from `0x82499240` launch tail `0x824999c8..0x82499bd0`, listing + VMX overlay, and dtor `0x82499070`)
- The axe class is the enemy's (`0x82498ea8`, axe_am.md); the soul's axe has **`+0x192` = 0** (player / subweapon branch). After the type velocity, that branch: (1) makes a **frame afterimage** (class `0x821e1a5c`, ctor `0x822509c0` depth 1.0) of the part's current frame (part vt+0x08), flip byte = part vt+0x74, trail start `0x82233d28(life 0.5, scale0 1.0, interval 0.1)` (`0x82103838` / `0x82102fdc` / `0x821037d8`), handle `+0x1a4`; (2) **adds (0, -100) to the velocity** (`0x821f8d10` = -100 added to vy, `r28` = `0x821f8ad0` = 0 to vx; lanes decoded by hand from the listing: v = (vx + 0, vy - 100)): the soul lob is **(70 s, -300) px/s**, not (70 s, -200); (3) plays **SE 0x1f** (`SE_PL_ATK_AXE`) at launch instead of the enemy's 0x54.
- Fly state: while flying the trail is moved to the axe point with the part's current frame and angle (part vt+0x68) every update; at the first contact / fade the trail stops sampling (`+0x54 / +0x55` = 0) and the ghosts expire; the dtor `0x82499070` stops and **deletes** it (gone with the axe).
- Build: SO-G9 (soma.md).
