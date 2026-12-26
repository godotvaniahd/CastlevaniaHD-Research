# Gurkha Master (soulset row 31, local 0x11)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 31: MP o2a 15, ATK o22 9 .. o24 72, cap o34 9, re-hit o2e 30 f (0.5 s), element o12 1 (slash), knock o10 -200. Game text: "Throw Gurkha knives.". **Opus pass 2026-11-21 (souls batch 2)**: CONFIRMED from the exe unless tagged. Build items: soma.md "Sonnet fix list (souls batch 2, 2026-11-21)" **SO-B2-1**.

## Source: own class (not the enemy's hand)
Dispatcher `0x82488ae8` case 0x11 -> ctor `0x825283a8(obj 0x188 B, owner, cast point, facing flag, slot kind)`; base weapon object `0x82534a18(.., 0, 0x11, 0xc, slot)` (category 0 = soul, row 0x11, layer byte 0xc). Vtable `0x821eef70`. The enemy Gurkha Master ([troop.md](../../enemies/troop.md)) throws its own hand joint (state code in `0x82364***`), a different object: nothing of it is reused.

## Routines (vtable `0x821eef70`)
| slot | address | what it does |
|---|---|---|
| +0x00 dtor | `0x82528548` | base cleanup |
| ctor | `0x825283a8` | dir `+0x178` = +1 for facing flag 0, -1 otherwise; spin rate `+0x17c` = **-dir x 10 pi rad/s** (`0x8292d224` = 2 pi x 5, static initializer `0x8284be68`); position = cast point + (**3 dir, -14**) (`0x821be748` = 3, `0x821f96d0` = -14); life `+0x170`, state clock `+0x174`, SE clock `+0x180`, state `+0x184` all 0 |
| +0x08 start | `0x825285b8` | load `data/opd/enemy/troop/p_troop.opd` **static frame 0x13** (`0x82483918(.., 0x13)`); load failure -> removed; v = (**520 dir, 0**) (`0x82900d34` = 520), state clock 0 |
| +0x14 pre-step | `0x82534b18` (base) | removal flag `+0x16c` -> removed |
| +0x60 activation | `0x82528628` | part depth = u16 `+6` x 0.001 + **25000** + 0.001 (`0x8292d1a4`: static chain `0x8284b8e0..0x8284ba00`, 5000 steps from `0x82900d18`); sprite shown (vt+0x20(1)); **flip 2 when dir > 0** (the frame faces left); hit on (`+0xc0` = 1) |
| +0x68 update | `0x825286f0` | state machine below |
| +0x6c tile | `0x82528f28` | in states 0 / 1: v = 0, state 2, clock 0, **hit spark `0x82228d38(tip, 0x20, 0, 1, -1, ..)`** at position + probe `+0x34` |
| +0x78 regions | `0x82529160` | one square region, below |
| +0x90 guard | `0x82529040` | not removed and in states 0 / 1: same as +0x6c (stop, spark, fade) |
| +0x94 hittable | `0x825f4170` | **no-op: the knife pierces enemies** (and breakable enemy shots) |

## Update `0x825286f0` (every frame, not removed)
- Life `+0x170` += dt; **> 60 s -> state 3** (`0x821c3000`).
- **Tile probe offset** `+0x34` = normalize(v) x **10** (`0x821f89d0`, corrected 2026-12-26): the shot base update `0x824823a0` (flag `+0xb4` = 0) reads the tile at position + `+0x34` after moving the shot and calls +0x6c for a blocking tile (`0x82482ac0`, slope flag `+0x15e` = 0 -> straight to +0x6c). The base moves the shot by v x dt **before** this update.
- **State 0, out** (until the state clock reaches **0.5 s**, `0x82103838`): v += normalize(v) x (**-1040**) x dt (`0x8292d21c` = 520 x -2, static initializer `0x8284be30`): a constant deceleration that stops the knife after 0.5 s, about **130 px** out (520 x 0.5 - 1040 x 0.25 / 2); part angle += `+0x17c` x dt; clock += dt. At 0.5 s: state 1, clock = 0.
- **State 1, return**: target = the owner's body centre (`0x82448730`, owner handle `+0xa4` resolved through the object table `0x8291d9f0 +0xac`); direction = normalize(target - position); without an owner, direction = normalize(v) (flies on straight). Speed = |v| + 1040 dt, capped at **520** (`0x8292d220`, static initializer `0x8284be50`); v = direction x speed. With an owner: when |target - position| < speed x dt -> **caught**: position = target, v = 0, state 2 (clock stays 0). Part angle += `+0x17c` x dt.
- **SE** in states 0 and 1: SE clock += dt; when it passes **0.2 s** (`0x82900d38`), clock -= 0.2 and **SE 0xcb** (`SE_EN_GURUKA_KAITEN_NAGE`) at the knife position (`0x82250ad8(0xcb, x, y)`).
- **State 2 (caught / wall / guard) and state 3 (60 s)**: colour (255, 255, 255, alpha) with alpha = (1 - 5 t) x 255 (`0x821d8700` = 5, `0x821ddf30` = 255), t = clock; clock += dt; at t >= **0.2 s** (`0x82103d38`): alpha 0, removed (`+0x17` = 1). No spin, no SE. (State 3 keeps whatever clock the earlier state left; harmless: only reached after 60 s.)

## Region `0x82529160` (+0x78)
- One square, half **11** (`0x821f9390`: **22 x 22**), centred at position + (**-15 cos a, -15 sin a**) (`0x821bda68` = -15, `0x821c4528` = 15; `sin(-a + pi/2)` and `sin(-a)` with a = the part angle read through vt+0x68, so the box circles 15 px around the knife point as it spins). As compiled; a = the exe part angle (positive = counter-clockwise on screen, Godot rotation = -a, FACTS "Sprite angle handedness").
- Flags `+0xb0`, power `+0x110`, re-hit `+0x114` (base); room id from the tile at the knife point (`0x823c3150`). Registered whenever the hit flag is on: **no state gate** (the box keeps hurting while the knife fades out at a wall or at Soma's centre).
- Pierces: +0x94 is a no-op, so enemy bodies and breakable enemy shots do not stop it; each enemy is hit again once the 30 f re-hit has passed (the return pass can hit the same enemy again).
- **Rule 9**: the knife is a player shot with no HP and no hurt box: enemy attacks cannot break it. It breaks breakable enemy shots (their flag-8 hurt test reacts to its region) and flies on. Enemy guard regions (flag 0x10: Axe Knight shield, Final Guard halberd ...) stop it (+0x90: spark + fade).

## Damage
Base `0x82534a18(0, 0x11)`: power `0x82533878(0, 0x11, owner, type)` = soul formula (9 .. 72 by level); flags `0x82533088(0, 0x11)` = player 0x80000002 | element bit 0 -> **0x20** (slash) | o10 < 0 -> **0x20000** = **0x80020022**, knock speed |o10| = **200**; re-hit 30 f.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: ctor `0x825283a8`, dtor `0x82528548`, start `0x825285b8`, activation `0x82528628`, update `0x825286f0`, tile `0x82528f28`, regions `0x82529160`, guard `0x82529040`, hittable no-op (built 2026-11-21: SO-B2-1, soma_souls_b2_test).
- [x] 2. Costs and gates: MP 15; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast (0xef / 0xf0, push at 0.1835 s); cast voice vt+0x45c(3, 0x11) = cue 0x20 (`VX_SOM_WAZA13`, already in `CAST_VOICE`).
- [x] 4. Spawn: one knife at cast point + (3 dir, -14), v (520 dir, 0).
- [x] 5. Object state machine: decelerate 1040 px/s^2 for 0.5 s, return to Soma's body centre accelerating 1040 px/s^2 up to 520, caught within speed x dt, 0.2 s fade; tile probe 25 px ahead; 60 s life.
- [x] 6. Boxes: 22 x 22 square orbiting 15 px about the knife point by the spin angle; no state gate; pierces.
- [x] 7. Damage: soul row 31 (9 .. 72), flags 0x80020022 knock 200, re-hit 30 f.
- [x] 8. Effects and draw: p_troop static frame 0x13, flip 2 facing right, spin -dir x 10 pi rad/s, layer depth 25000; white alpha fade 0.2 s; hit spark type 0x20 at the tip on a wall / guard.
- [x] 9. Sounds: SE 0xcb every 0.2 s in flight; hit spark sound of type 0x20 (shared hit effect); voice cue 0x20.
- [x] 10. Edge cases: Soma gone mid-flight -> the return flies straight on along v at up to 520 until a tile or 60 s; Soma moving -> it homes on his live body centre; co-op: homes on its own owner only; a wall between knife and Soma on the way back stops it there.
- [x] 11. Docs: FACTS "Gurkha Master soul" line (2026-11-21); build item SO-B2-1.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-1): test `soma_souls_b2_test`, free test: none separate (inline free checks in the test; the render's 5 s empty world leaves 0 nodes), render `soma_souls_b2_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. No INFERRED item open.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees (vtable map + symbol sizes, no Ghidra): PS3 `Shot_GurukaKnife` (a player shot: `Create(uint, Point2, DIR, int, uint)` 168 B, own class, not the enemy's `Troop` hand `ThrownKnifeDead`, matching the doc "own class, not the enemy's hand"). Own overrides vs Xenon vtable `0x821eef70`: `Initialize` 140 B = ctor / start `0x825283a8` / `0x825285b8`, `PostInitLoading` 248 B = activation `0x82528628`, `UpdateParallel` 3184 B = update `0x825286f0` (out 0.5 s, return, 0.2 s fade, SE every 0.2 s), `OnHitObject(uchar)` 244 B = tile `0x82528f28`, `SetAttackCollision` 636 B = region `0x82529160` (22 x 22 orbiting box), `OnShieldHitCallback` 252 B = guard `0x82529040`, `Dead()` 44 B = the fade state, `UpdateSerial` 4 B stub; the contact / hittable slot is the base `CShot_PlayerShot` (no override) = the no-op `0x825f4170` (pierces). Godot agrees. No mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names `Shot_GurukaKnife` (+ `Dead`, `OnShieldHitCallback`, `SetAttackCollision`); no data or shader.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item here (INFERRED muzzle offset already replaced by the exe values).
