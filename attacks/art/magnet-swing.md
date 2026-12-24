# Magnet swing ("Swing Whip"): grab, swing 0x28, launch flight 0x29

Kind: art. Used by: [Julius](../../characters/julius.md).
Migrated 2026-11-01 from `docs/JULIUS.md`: facts copied verbatim, tags kept.

## Section copy (verbatim)
### The grab (CONFIRMED code)
- Host `0x824527f0`, called from the weapon object update `0x8246feb0` when the owner has ability 0x200 (Julius only) and is the local player: it first
  clears the found magnet (vt+0x224 with id -1), then for each attack box of the current weapon frame takes the box centre, finds the **nearest magnet
  collider** (flag 0x40000000, the `magnetHook` points, `0x823c3440` over the room's colliders) and, if that point lies **inside the box**, calls
  vt+0x224 (`0x832e5190`: `obj+0x214` = id, `+0x218 / +0x21c` = point).
- The lash updates call `0x832e1748`: `obj+0x148 == 8` (an **RB** lash), current attack kind `obj+0x260 == 0` (the weapon) and a magnet found -> copy it to
  `obj+0x220..0x228` (read back by vt+0x434) and **ChangeState(0x28)**. So: swing the whip with RB so that the whip touches a magnet orb; X lashes pass
  through magnets. Works from the ground, in the air and from the flight 0x29 (its air lash overlay runs the same update), so magnets can be chained.
### Swing 0x28 (CONFIRMED code; angles in rad, `obj+0x2c8` = pi CONFIRMED 2026-11-16)
- Enter `0x832e2c20`: speed 0, posture 3; from the standing rect centre (feet - 20.5) to the magnet: **angle = atan2(dx, dy)** (0 = straight below,
  + = right of the magnet; `0x832f0540` = atan2(y, x), CONFIRMED 2026-11-16), angular speed 0, **radius = distance clamped to 10..30**
  (`0x832d2230` / `0x832d2234`); anim **0x102** (OPD 43 `muchi burasagari`); effect 13 start with {10, radius, angle, magnet x, y} (the rope drawn to the
  magnet; 10 = link count CONFIRMED 2026-11-16).
- Update `0x832e2e28`, every frame (dt = `obj+0x234`):
  - Pushes: left held (bit 0) / right held (bit 1). At rest (|w| < 0.2 and |angle| < 0.1) a push is **20 rad/s^2** with no other force; while swinging the
    push is **2** and gravity-like **5 rad/s^2** toward the bottom (sign of -angle) plus **0.3** friction against w. A left push applies only while w <= 0
    and angle > -pi/4, a right push only while w >= 0 and angle < pi/4. `w += a dt; angle += w dt`; past **3/4 pi** outward, `w x 0.8`. At rest with no push:
    angle and w are set to 0.
  - Position: **feet = magnet + (sin a, cos a) x radius + (0, 40)** (the hand point = feet - 40 hangs on the circle), set every frame; if something else
    moved him since the last frame -> fall 0xf. Sprite rotation `obj+0x14` = **angle x 2/3**. Anim 0x102; beyond 3/8 pi: **0x103** (OPD 44 `iki`) on the
    facing side, **0x104** (OPD 45 `kaeri`) on the other.
  - **Stays while RB is held and jump is not pressed; otherwise lets go** into 0x29 with: if |w| > 0.2: `vx = (w cos a + 0.5 |w| sin a) x 50`,
    `vy = (0.5 |w| cos a - w sin a) x 50`, vx capped at +-150, **vy capped at -203** (always at least that upward); else vx 0, vy -203. ax = -0.3 x vx,
    gravity = the normal one; double-jump flag `obj+0x256` cleared.
- No invulnerability, no attacks (slot 3 = 0). A hit / death goes through the shared interrupt check `0x832ee650`.
### Launch flight 0x29 (CONFIRMED code)
- Update `0x832e33f0`: the brake ax is dropped once vx * ax > 0. For 0.1 s after the launch `obj+0x4c |= 2` (meaning open). An attack request runs the air
  lash overlay (0x19 Enter / Update via `obj+0xc0`, so an RB lash can grab the next magnet); without one the anim is 0x22 (OPD 9 `rakka`).
- Jump press: the **first** is a double jump in place (anim 0x20 OPD 10, vy -203, normal gravity, SE id 1, `obj+0x30c = -1`); later ones go to the dive kick
  check `0x832eede0` (down held, double jump used -> state 0x16).
- Steering: target = +-walk speed (`(1 + 0.01 x speed bonus) x base`); left / right set the facing when no attack runs. Once |vx| <= the walk speed the
  control is normal (vx = target); before that only a press against the motion counts: **vx += 0.1 x target per frame** (no dt).
- Landing: |vx| <= half the base walk speed -> fall 0xf (the plain landing), else the **rolling landing 0x14 with vx x 1/3**. A wall / ceiling contact
  (`obj+0x38`, contact kinds `obj+0x44 / 0x48` other than 0, 2, 7, 8) -> fall 0xf with vy 0.

## Exe findings (Opus 2026-11-16)
- **`obj+0x2c8` = pi** (CONFIRMED): the Julius ctor tail stores `0x832d2dd4` = 3.14159 at `0x832e3b20` (setter vt `0x832e42b0` exists, no other writer in the DLL); the same store is in dllJonathan (`0x83133ce0`).
- **Angle argument order** (CONFIRMED): `0x832f0540` is the CRT `atan2(y, x)` (zero / sign special cases, quadrant swap); the Enter calls it with (dx, dy) = (rect centre x - magnet x, rect centre y - magnet y), rect centre = position + ((x0 + x1) / 2, (y0 + y1) / 2) of the standing rect (vt+0x290): angle 0 = straight below, + = right of the magnet, as the doc used.
- **Rope = player effect event 13** (class vtable `0x821e95c8`, on `0x8246bb18` copies the 0x1c-byte record, update `0x8246b5c8` / `0x8246b678`, draw `0x8246b790`): record {count, radius, angle, magnet x, magnet y, end x, end y}; the swing Enter fills it from the template `0x832d2200` = **count 10** (CONFIRMED) + radius / angle / magnet, and **every swing update re-sends it** (`0x832eeae8(.., 0xd, 1, record)`) with the current angle and the end point (`+0x50 / +0x54` = the hand point). Draw: the link sprite (effect sprite `+0x34`, anim 0, flip 0, scale 1.0, colour 0xFFFFFFFF) at the magnet, then for i = 0..n-1, t = i / (n - 1), d = end - magnet: **straight** point = t d while |angle| < **3/4 pi** (`0x821df744`); past it the rope **bows**: arc point A = t r (0.7071 s, -0.7071) (sin 3/4 pi / sin 5/4 pi, s = -1 when d.x < 0), w = 1 - cos(pi/2 t) (`0x828fe4a4` pi/2, no writer), point = (t d - A) w + A; link i depth = player sprite depth + 1 + 0.001 i. Off while DLL vt+0x9c / vt+0xa8; vt+0x428(0x200) keeps it on.
- **`obj+0x4c` bit 2 = "drop through one-way floors" (CONFIRMED 2026-11-16)**: the shared landing check (dllRichter `0x8337cbb0`, the same code in every Belmont DLL) skips the landing while bit 2 is set; it keeps the bit while the floor under the feet (`+0x3c` contact kind) is 2 (a floor-only / one-way cell) or 7 / 8, and clears it on any other floor. So the swing and the first 0.1 s of the flight pass up / down through one-way platforms instead of landing on them (the same bit the down + jump drop-through uses; DLL setter `0x83375450` ORs into `+0x4c`). Godot fix JS-P1.
- **Sprite rotation pivot (CONFIRMED 2026-11-16)**: the host anim player `0x82449c30` takes the rotation from DLL vt+0x380 (`obj+0x14` = angle x 2/3) into player `+0x4c` and sets the pivot `+0x40 / +0x44` = (feet x, feet y + `0x8244a350`); that offset is the body-rect top `+0x984` while vt+0x428(0x200) is true (state 0x28), i.e. **feet - 40 = the hand point** for Julius's standing rect (-40). Godot already turns the body about the hand point. **Rotation sign (CONFIRMED 2026-11-17)**: the player draw `0x824476b8` copies player `+0x4c` into the body sprite's `+0x38`, the on-screen roll of the sprite matrix (FACTS "Sprite angle handedness": positive = counter-clockwise on screen, Godot rotation = -angle). With feet = magnet + (sin a, cos a) R, a > 0 puts Julius right of the magnet and the counter-clockwise roll of (2/3) a swings his feet further right: the body leans along the rope (head toward the magnet). Godot's `_rotate(-angle * ROT)` is that rule: no change.
- **Rope link count 10 CONFIRMED** (template `0x832d2200`): Godot's `JuliusSwing.ROPE_LINKS` comment "INFERRED" can drop the tag.

## Routines table (checklist step 1, Opus 2026-11-16)
| Routine | Address | What it does | Status | Godot |
|---|---|---|---|---|
| grab | exe `0x824527f0` (from the weapon update `0x8246feb0`, ability 0x200, local) + DLL vt+0x224 `0x832e5190` | nearest magnet collider (flag 0x40000000) inside an attack box of the current weapon frame -> `obj+0x214..0x21c` | FAITHFUL | `JuliusSwing` grab test |
| grab check | `0x832e1748` (from the 0x17 / 0x18 / 0x19 Updates) | RB lash (`obj+0x148 == 8`), kind 0, magnet found -> copy to `+0x220..0x228`, ChangeState(0x28) | FAITHFUL | `JuliusAttack` / `JuliusSwing.try_grab` |
| 0x28 Enter | `0x832e2c20` | speed 0, posture 3, angle = atan2(dx, dy) from the standing rect centre, radius clamp 10..30, anim 0x102, effect 13 start {10, r, a, magnet} | FAITHFUL | `JuliusSwing._enter` |
| 0x28 Update | `0x832e2e28` | pushes / gravity 5 / friction 0.3 / x0.8 past 3/4 pi, feet on the circle + 40, rotation a x 2/3, anims 0x102..0x104, re-sends effect 13, RB up or jump -> 0x29 launch | FAITHFUL (rope bow JS-R1 and drop-through JS-P1 built (`julius_attack_fix_test`)) | `JuliusSwing._swing` |
| 0x29 Enter / Update / slot 2 | `0x832e33c0` / `0x832e33f0` / `0x832eb7b0` | brake drop, 0.1 s bit 2, air lash overlay, first jump = double jump, dive kick check, steering, landing roll 0x14 x 1/3, wall / ceiling -> fall | FAITHFUL except JS-P1 | `JuliusSwing` flight |
| effect 13 | exe class `0x821e95c8`, on `0x8246bb18`, update `0x8246b5c8` / `0x8246b678`, draw `0x8246b790` | rope of 10 links magnet -> hand, straight below 3/4 pi, bowed past it | built (straight and bowed, JS-R1, `julius_attack_fix_test`) | `JuliusSwing` rope |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-16).
- [x] 2. Costs and gates: no MP, no item check (RB item 8323 = menu entry only); needs ability 0x200 (Julius), an RB lash whose attack box contains a magnet point, the local player; works from ground, air and the flight (chains). Built.
- [x] 3. Cast state: 0x28 (anim 0x102 / 0x103 / 0x104), stays while RB held and jump not pressed, launch into 0x29; no attacks in 0x28 (slot 3 = 0); 0x29 runs the air lash overlay. Built.
- [x] 4. Spawn: no object; the rope = effect 13 with {10, radius, angle, magnet, hand}; the body hangs from the hand point (feet - 40).
- [x] 5. Object state machine: swing physics and launch built (values above); drop-through bit 2 during the swing / first 0.1 s of the flight built 2026-11-16 (JS-P1: kept while a one-way floor is under the feet, cleared on any other).
- [x] 6. Boxes: none in 0x28 (no attack slot); the flight's air lash uses the whip boxes (whip-julius.md); the body hurt box stays (no invulnerability).
- [x] 7. Damage: none of its own.
- [x] 8. Effects and draw: body rotation a x 2/3 about the hand point (built); rope effect 13 straight / bowed built 2026-11-16 (JS-R1 `JuliusSwing.rope_points`; link i = 0 sits on the magnet, i = 9 on the hand; link depth = draw order of the children, the 0.001 steps are not representable); rotation sign CONFIRMED 2026-11-17 (sprite +0x38, counter-clockwise positive; Godot matches).
- [x] 9. Sounds: none in 0x28; the flight's double jump plays SE 1 (`SE_PL_JUMP2`, the shared double-jump SE); built.
- [x] 10. Edge cases: hit / death through the interrupt check `0x832ee650`; moved by something else -> fall 0xf; wall / ceiling in the flight -> fall with vy 0; effect 13 off while dead / skeleton (vt+0x9c / 0xa8).
- [x] 11. Docs: FACTS rows 2026-11-16; rotation sign closed 2026-11-17.
- [x] 12. Render + test (DONE 2026-11-19 after JS-R2 / R3: `belmont_whips_render.gd -- <png> julius swing` looked at, the rope runs from the red magnet dot to the fist at angle 0, 0.4 pi and bowed at 0.9 pi, both sides): `julius_test` covers the swing; `julius_attack_fix_test` covers JS-R1 (rope points straight / bowed, both sides) and JS-P1 (one-way floors). Open: a swing render (rope straight / bowed, rotation, both sides). **Checked 2026-11-19 (Opus)**: `belmont_whips_render.gd -- <png> julius swing` exists (3093016e) and `belmont_whips_test` is OK (rope / swing freed with the owner), but the render does not hold up, so step 12 stays open: at angle 0 the rope stops ~20 px short of the magnet (Julius hangs below the dot, the rope drawn only along his body), rope pieces float beside the magnet away from the hand, and at +-0.9 pi the body lies flat above / beside the magnet with no rope to it. Unclear whether the harness (`_swing(0.0)` + `_place_rope()` on a frozen player) or `JuliusSwing` places the rope wrongly: check the rope end points against the magnet point (`obj+0x214..0x21c`) and the hand point in the swing state. **Settled 2026-11-19 (Opus): harness artefact through a `JuliusSwing` placement weakness, the geometry is right.** Exe: the Enter `0x832e2c20` stores `+0x24` = -(standing rect y0) = 40, the magnet `+0x28 / +0x2c` (vt+0x434) and copies radius / angle / magnet into the record `+0x40..+0x4c`; the update `0x832e2e28` sets the position (vt+0x34) to magnet + r (sin a, cos a) + (0, `+0x24`) and the record end `+0x50 / +0x54` = that position - (0, `+0x24`) = **magnet + r (sin a, cos a)** = the hand point (`0x832eeae8(.., 0xd, 1, +0x3c)`); the draw `0x8246b790` places link i at **magnet (sprite vt+0x40 -> +0x18) + t (end - magnet) (vt+0x38 -> +0x10)**. `JuliusSwing.rope_points(mag, hand_point())` is the same. The render is wrong because the rope node is `top_level` and `_place_rope` takes the stage origin as `player.global_position - player.position`, which only holds when no ancestor is scaled: the render canvas has scale 2, so the links land at (feet + p) in unscaled screen pixels (about 60..80 px below the 2x magnet dot at angle 0, i.e. along the body) and at half size. The pose at +-0.9 pi (body above / beside the magnet, turned 0.6 pi) is the exe's a x 2/3 rotation, not a fault. Fix JS-R2 / JS-R3; re-render after them.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: the one INFERRED mention is the already-CONFIRMED rope link count (10, template `0x832d2200`), where the old Godot comment tag may drop; no INFERRED value is shipped.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. Action twins: `JuliusAction_Wire` (swing, our state 0x28) and `JuliusAction_WireFly` (launch flight, our 0x29; it overrides `IsEnableAttack`, matching the flight's own attack gate) in `dlljulius.ppu.sprx`; effect twins `PLAYER::EFFECT::Magnet` / `MagnetRange` (cross-ref weapon-type/whip-julius.md b). The grab host `0x824527f0` and the weapon-object update are exe-side with the wire object; values stay Xenon-read. No mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: `JuliusAction_Wire` / `WireFly` method sets and the `PLAYER::EFFECT::Magnet` / `MagnetRange` names. No values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item, FACTS.md unchanged.

## Sonnet fix list (attacks, 2026-11-16)
1. **JS-R1** `JuliusSwing` rope: 10 links from the magnet to the hand point, straight while |angle| < 3/4 pi, bowed past it (formula above), link depth player + 1 + 0.001 i, re-placed every frame from the current angle.
2. **JS-P1** (2026-11-16) `JuliusSwing`: during the swing and the first 0.1 s of the flight, do not land on one-way floors (floor-only cells; the shared drop-through flag): landing is skipped while the floor under the feet is one-way, cleared on any other floor.
3. [x] **JS-R2** (built 2026-11-19, `julius_attack_fix_test`: the rope is a child of the stage node, freed with the player) (2026-11-19) `JuliusSwing` rope placement must survive a transformed ancestor: drop `_rope.top_level` and the `player.global_position - player.position` origin; instead add the rope to the player's parent (the stage node, so it shares the stage transform and the link size) or set `_rope.global_transform = player.get_parent().global_transform` each `_place_rope()` and write link `position` = `rope_points(...)[i]` (stage coordinates). Free it with the player as now. Test: under a parent with scale 2 and an offset, link 0 sits on the magnet and link 9 on `hand_point()` in the parent's space (`to_local(global_position)`), and the render (`belmont_whips_render.gd -- <png> julius swing`) shows the rope from the red dot to the fist.
4. [x] **JS-R3** (built 2026-11-19) (2026-11-19, exe draw `0x8246b790` calls sprite vt+4(0) before every link; the sprite is a static-frame part `0x8223f810` of the player's OPD #1, built by `0x82464fe8` with `0x824481b0(player, 1)` = DLL vt+0x260(1) = `data/opd/weapon/wp/p_wpa9.opd` for Julius): **every** link, the last included, is wpa9 **frame 0**; `_build_rope` uses `FRAME_TIP` (frame 1) for the last link -> use `FRAME_LINK` for all 10. Scale 1.0, no flip (vt+0x70(0)), colour 0xFFFFFFFF.

## Launch re-read (2026-12-24, after V's "launch too short"; CONFIRMED)
- The whole swing update `0x832e2e28` and flight update `0x832e33f0` were compared line by line with `JuliusSwing`, and the 22 constants read again from the DLL image: pushes 20 / 2, pull 5, friction 0.3, limits pi/4 and 3/4 pi, damping 0.8, launch x 50 with the 0.5 |w| term, vx cap +-150, vy cap -203, brake -0.3, steering 0.1. **All equal.** What the numbers give (simulated at 60 Hz with perfect pumping): |w| up to 5.9 rad/s, swing up to 147 deg from the bottom; vx reaches its 150 cap from about |w| = 3 near the bottom; vy is the minimum -203 (35.5 px rise) for most releases and at best **-238 (49 px)**, let go on the way out at about 100 deg. Height and vx peak at different moments, so the release point matters.
- A gap that feels too wide is therefore not a wrong number; only a side-by-side log can show a difference (roadmap M2/15, V line).
1. [x] **JU-S1 (built 2026-12-24, `swing_flight_brake_test`; dllShanoa `0x83252b28` does the same, so Shanoa's Magnes too)**: when a direction is held and |vx| <= walk speed, the exe also zeroes the brake (`+0x158` = 0 at `0x832e33f0`); Godot set `steer_free` but kept `ax`, so he moved at 89.25 instead of 90 px/s. Fix: `ax = 0.0` beside `steer_free = true` in `julius_swing.gd`; check the same line in `shanoa_magnes.gd` against dllShanoa `0x83252b28` first. Test (`julius_test`): launch right at 150, hold right: vx settles at exactly the walk speed.
