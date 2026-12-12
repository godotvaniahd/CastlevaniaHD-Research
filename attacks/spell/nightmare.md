# Nightmare (Charlotte spell 0)

Kind: spell. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 0 | Nightmare | 20 | 12/72 | 30 | `0x824897bc` -> `0x824c85c0(8, 0)` (generic moving weapon class, characters/yoko.md 2) | **built** (3c) |

| Local | Spell | Object vtable(s) to log | Class facts (CONFIRMED from ctors) |
|---|---|---|---|
| 0 | Nightmare | `821ebc18` | **built**, section 3c (generic moving weapon class, sprite `evil`) |

| attack | exe routines | Godot | status |
|---|---|---|---|
| 0 Nightmare | `0x824c85c0(8, 0)`, update `0x824c89c8`, tile `0x824c9070` | `CharlotteNightmare` | F; box (frame 44) CONFIRMED (NM-B1), after-images read 2026-11-19 (NM-A1) |

## Facts (verbatim)
- **Nightmare** (`CharlotteNightmare`): factory case 0 builds `0x824c85c0(8, 0)` (vtable `0x821ebc18`, the weapon-type-15 class) at cast + (32 dir, 0), sprite `p_evil.opd` static frame 44. Update `0x824c89c8`: state 0 scale += 2 / s (no hit) -> state 1 at scale 1: vx 80 dir, +40 / s up to 160, hit on, 2 s -> state 3: speed -= 200 / s, alpha -= 1.5 / s, scale += 0.3 / s, hit off; a tile contact in state 1 (`0x824c9070`, contact kinds with bit 0x10 / 0x20 excluded) or 20 s (`0x824c8970`) -> state 2: stopped, alpha -= 1 / s; removed at alpha 0. Cue 0x94 every 0.2 s in states 0 / 1; sprite turns at -dir x pi / 2 rad/s (static init `0x82836538`); after-images every 0.02 s (`0x824c9110`, not built). Pierces enemies (hurt-box callbacks are stubs). Box = p_evil frame 44's own box, not scaled: CONFIRMED (NM-B1, below). The frame is drawn at its OPD pivot ("Frame placement" below).

- **Box** (Opus 2026-11-18): the class region slot 30 is the shared frame-box region `0x824844b8`: every shown part registers every box of its current OPD frame, taken through `0x823d34e0` (box minus the frame pivot, mirrored with the part flip) **without scale or rotation** (the scaled path `0x823d3700` runs only when `+0x15a` is set, and no Charlotte class writes `+0x15a`: capstone scan of `0x82480000..0x82580000` finds writes only in `0x82481f30` (base), `0x8249230c`, `0x8252a99c`, `0x8252ddd0`). So the box is p_evil frame 44's own box, **not scaled with the sprite** (NM-B1).
- **Frame placement (checked 2026-11-27 with `tools/opdinfo.mjs`, CONFIRMED from the OPD data; the exe draws about the OPD frame pivot, SPRITES.md "Frame pivot")**: p_evil **frame 44** (`EVIL_2C`) has pivot **(78, 71)** and one 64 x 64 image at canvas (47, 40), so the image spans **(-31, -31) .. (33, 33)** from the object point: its centre is **(+1, +1)** (mirrored: x -33 .. 31, centre (-1, +1)), not (0, 0) as the old Godot "drawn centred" assumed; its box (57, 49) 45 x 45 minus the pivot = **(-21, -22) 45 x 45**, centre (+1.5, +0.5) (mirrored (-24, -22), centre (-1.5, +0.5)), not centred either. The wisp frames **45..57** (anim 9) have pivot (0, 0) and pivot-relative image offsets whose centres sit at (0, 0), (4, -4), (4, -4), (6, -6), (4, -6), (0, 4), (0, 2), (-1, 0), (-2, -1), (0, -1), (-5, -2), (5, -7), (11, -8): Godot used to draw every wisp frame centred as well. Built 2026-11-27 (charlotte.md TR-2, `a0c87aca`): face and wisps at their pivot offsets, box (-21, -22) mirrored.

## Exe read 2026-11-19 (Opus): the after-images (CONFIRMED code)
- **Emission** (update `0x824c89c8`): while the Nightmare's state < 2, a countdown (`+0x188`) restarts at 0.02 s (`0x821c2cb4`) and each time makes a 0xd8-byte effect `0x824c9110(scale, own handle, position, &velocity, facing)` (vtable `0x821ebcb0`, update `0x824c9370`, draw `0x824c9888`).
- **Effect** (ctor `0x824c9110`): p_evil.opd (`0x821e33e8`) part; random angle a = frand(0, 2 pi) (`0x828ff830`); velocity v0 = the Nightmare's velocity at that moment; drift d = (-20 cos a, 20 sin a) px/s; x scale = S (the Nightmare's current scale), **y scale = 0**; orbit offset o = (cos(2 pi - a), sin(2 pi - a)) x 24 S.
- **First update**: depth, **additive** (vt+0xb8(1)), flip by the facing, angle a (part vt+0x64), plays **anim 9 one-shot** (frames 45..57, 13 steps x 4 ticks).
- **Every update** (`0x824c9370`): if the Nightmare is gone or in state >= 2, v0 and d become 0; for the first 0.2 s (`+0x58`, `0x82103d38`) the angle turns by 2 pi x dt x s (s = +1 when the facing byte is set, else -1) and the orbit offset follows (24 S at angle 2 pi - a); position += (v0 + d) x dt; **x scale -= S dt, y scale += 3 S dt** (`0x821be748`); drawn at position + o (`0x824c9888`); **removed when anim 9 ends** (part one-shot flag `+0x49` clear, 51 / 59.94 = 0.85 s).
- So each after-image is a spinning p_evil wisp that peels off the ball, stretches vertically from nothing while thinning, and drifts 20 px/s in a random direction; with one per 0.02 s about 40 are alive.

Fix item **NM-A1** (`godot/characters/charlotte/attacks/charlotte_nightmare.gd`): spawn the after-image every 0.02 s while the ball is in its grow / fly states (not after a tile stop or the 2 s fade); each one: p_evil anim 9 one-shot (frames 45..57, 4 ticks each), additive, random start angle a (Godot rotation = -a, FACTS "Sprite angle handedness"), x scale S -> S - S t, y scale 3 S t, orbit offset 24 S at angle 2 pi - a turning 2 pi rad/s (sign by facing) for 0.2 s, moving with the ball's velocity at its spawn plus (-20 cos a, 20 sin a) px/s (both stop when the ball leaves state 1), freed at the anim end.

## Tick-box notes (source copy)

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 0 (FACTS "Attack-info builder"): o0c 128, o08 -200 -> **0x80021002**, knock |o08| = 200 (0x20000: negative o08). Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (`0x821ebc18` `+0x94` blr). Godot: CC-CH-4; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects. (frame boxes unscaled / unrotated, read 2026-11-18)
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw: every particle / trail / palette effect with exe values, both facings; each frees itself. (built 2026-11-19) after-image wisps (NM-A1); the face and the wisp frames at their OPD pivot offsets ("Frame placement" above; charlotte.md TR-2, built 2026-11-27).
- [x] 9. Sounds (2026-11-21 audit): cue 0x94 every 0.2 s (`charlotte_nightmare.gd` CUE / CUE_EVERY); cast voice `VX_CHA_WAZA11` (variant 0x1e + local, CH-V1, `charlotte_test` "CH-V1").
- [x] 10. Edge cases (2026-11-21 audit): hurt / knock / death, floor loss and landing end the cast (`CharacterSpells._cast_step`); petrify ends it (`Player.begin_stone` -> `soul.cancel()`, state 0x1e Enter `0x830a8ea8`: no swing / cast; test ST-T1); MP stays paid when the shot is lost; after the push the object does not depend on the caster and is freed with it (`charlotte_spells_free_test`); co-op: each player's `CharacterSpells` keeps its own per-target re-hit list (= the victim list under that attacker's key, FACTS "Victim re-hit list"), her spells query enemy hurt boxes only (never partners).
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: (`godot/tests/tools/charlotte_spells_render.gd`, every spell both facings, 7 snapshots 0.1..3 s, leftover count after 8 s; looked at 2026-11-19) and `charlotte_spells_free_test` (cast at level 1 / 9, both facings, caster removed mid-flight, nothing left).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED / GAP items, each with what we shipped:
    - hit flags 0x80021002 (o0c 128, knock 200): shipped with no hit_flags / knock_speed meta on Charlotte objects (CH-F1, open)
    - breakable enemy shots: exe gives them the enemy contact reaction; shipped only Yoko / Shanoa use it, Charlotte's Nightmare does not (CH-R9, open)
    - stale line 20 says after-images 'not built'; item 8 says NM-A1 built 2026-11-19: shipped = built
  - [x] b. Cross-checked against the PS3 class `CShot_Evil` (the same class the Malachi enemy uses, evil.md; ctor takes `SHOT::KIND`; `Create(uint, Point2, DIR, int, uint)` is the player-spell form). **One mismatch, listed as a fix; the rest agrees.** Own overrides: Initialize (168 B), UpdateSerial (88 B) = pre-step, UpdateParallel (1840 B) = update `0x824c89c8`, PostInitLoading, `OnHitObject(uchar)` (96 B) = tile `0x824c9070`, `OnShieldHitCallback` (68 B) = slot +0x90 `0x824c90d0`; no `OnHitCallback` / `OnDamage` override = region callbacks are the base stubs: it pierces and is not breakable (agrees with 'hurt-box callbacks are stubs'). Bodies read: OnHitObject = in state 1 only, kind without bit 0x10 / 0x20 (and not 0xff) -> hit off, velocity 0, state 2 (agrees with shipped `step` state 1 + `is_solid`); effect = `CEffect_EvilFire(owner, Point2, Vector2 velocity, flip, scale)` = the after-image `0x824c9110` with the same five arguments, built (NM-A1, `_wisp()`), so the 'not built' text on line 20 is stale (shipped = built). `CEffect_EvilMagicCircle` is Malachi's cast circle only, not Nightmare. **FIX NM-G1** (`charlotte_nightmare.gd`): `OnShieldHitCallback` (PS3 body, Xenon `0x824c90d0`, shield.md MalachiShot row) stops the ball in state 1 on a guard region (hit off, velocity 0, state 2, `+0x174` = 0); `CharlotteNightmare` has no `_on_solid()`, so `CharacterSpells` (guard branch, needs `has_method("_on_solid")`) never stops it on an enemy guard region; add `_on_solid()`: if state == 1: `harmful = false`, `speed = 0`, `state = 2`. BUILT 2026-12-12 godot 9f59c03 (NM-G1, test `charlotte_test`).
  - [x] c. Names: `CShot_Evil` is shared by Malachi and Charlotte (confirms the doc's 'same class'); `CEffect_EvilFire` (onUpdate 1184 B, onDraw 220 B, ctor 692 B) = after-image; `CEffect_EvilMagicCircle` is the enemy's. The two guard / tile bodies above were the useful reads. No data, shader or constants pulled for this spell (values stay Xenon-sourced).
  - [x] d. Settled: the Nightmare pierces / is not breakable (PS3 has no OnHitCallback / OnDamage override; Xenon stubs agree), which closes the CH-R9 question for this spell as 'no shot reaction' (code read, Xenon already CONFIRMED; no FACTS.md edit here). The tile / guard stop bodies are code reads, not compiled data (no 'CONFIRMED [PS3]'). Left open, with reason: hit flags 0x80021002 / knock (CH-F1: Godot meta, a build item, no PS3 data) and the after-image numbers (the PS3 `CEffect_EvilFire::onUpdate` body was not read; Xenon-read values stay CONFIRMED by the Xenon routine). NM-G1 is a new build item for the roadmap.
