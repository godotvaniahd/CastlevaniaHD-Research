# Heaven's Sword boomerang (weapon row 0x78)

Kind: cast-object. Used by: [Alucard](../../characters/alucard.md) (cast row: `0x83012070` cooldown **1.0 s**, body 0x7d / crouch 0x84 -> push `0x8301cc38(row, category 1)` -> host factory case 10 `0x8248a0e0`). Created 2026-11-16 (Opus RE pass); cast pose rules in [weapon-type/sword-alucard.md](../weapon-type/sword-alucard.md) "Cast rows".

## Routines table (Opus 2026-11-16)
Object `0x82581eb8` (base `0x82534a18(.., category 10, id 0x78, 0xc, 0)`), vtable `0x821f3088` (private slots +0x00 `0x825821e8`, +0x08, +0x60, +0x68, +0x6c, +0x78).
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x82581eb8` | facing f; position = cast point + (0, **-8**) (`0x821f8e40`; -3 `0x821f91d0` when the owner is crouching (DLL vt+0x28c posture == 1, `obj+0x134`)); `+0x34` = 4 f (`0x821c070c`; read by the wall slot as a spark offset, meaning not traced further) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x08 init | `0x82582290` | sprite `data/opd/weapon/ar/P_ARSW01.OPD` (`0x821f1968`) **static frame 5** (`0x82483918`, frame index, CONFIRMED 2026-11-19) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x60 activation | `0x825822d8` | frame 5 again (sprite vt+4 `0x8225ba78` = store the frame id at +8), layer, no loop flag 0, flip 0 right / 2 left; **v = (1066.67 f, 0)** (`0x821dfb9c`); brake `+0x178/+0x17c` = -v / **0.3** (helper `0x82583368` = vector / v1, v1 = the 0.3 splat at `0x821f8a30`): v reaches 0 at 0.3 s; hit on; the row's weapon SE (`0x8246c9c0(+0x164)`) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x68 update | `0x825824d8` | **state 0** (out): t < **0.3 s** (`0x821c1240`): v += brake x dt (160 px out); at 0.3 s: v = (**-200 f, -160**) (`0x821c0694`, `0x821c3114`), accel = (0, **22.5**) (= 9 / 0.4, `0x821f97d8` / `0x821f8930`), state 1. **State 1** (turn): v += accel x dt, spin angle += **18.85 f rad/s** (6 turns/s, `0x82902374`); at **0.4 s** (`0x821c06c4`): speed `+0x190` = abs(v), state 3. **State 3** (homing): speed += 500 dt, capped at **500 px/s** (`0x821cbb08`); target = owner body centre (`0x82448730`; host `+0x58` for a non-player owner); v = normalize(target - position) x speed; when speed x dt >= distance: position = target, state 4; owner gone: state 4. **State 4**: alpha = (1 - 3.333 t) x 255 for **0.3 s** while glued to the owner, then removed. Every state: an afterimage every **0.03 s** (`0x821beebc`) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| afterimage | `0x82582e70` -> class `0x822501b0` (vtable `0x821e18a0`, update `0x82250238`), read whole 2026-11-17 | a p_com00-style effect of `data/opd/weapon/ar/P_ARSW01.OPD` (`0x821f1968`) **static frame 5** (draw `0x822337d8` = `0x823d2648(inst, +0x60 = 5)`: a frame index, no anim clock; corrected 2026-11-19) at the sword position, rotated by the sword's current sprite angle (vt+0x68 -> vt+0x24), depth 15000 + id x 0.001 (`0x829300cc` = 15000.001 static init, - 0.001; the players draw at 25000, so behind them); the second float argument is **0.7** (`0x82103bc8` = 0x3f333333: the 2026-11-16 note read the bytes one off as "333") = the life `+0x6c`; the spawner then writes the fade start `+0x68` = 0. Update: t += dt; removed at t >= 0.7 s; scale lerp(1, 1) = 1; alpha = base alpha x (1 - t / 0.7) (linear fade over 0.7 s, normal blend). The 14-entry table `0x821be44c` **1, 2, 3, 4, 5, 6, 7, 8, 7, 6, 5, 4, 3, 2** (index `+0x194` += 1 per afterimage, wraps at 14) is written to the effect `+0x58` and its sprite `+0x54` = the **palette row** (FACTS: fx +0x58 = sprite +0x54 = palette row), not the frame: each afterimage is drawn in the next colour row of P_ARSW01's palette | built (HS-B1 afterimages with the palette cycle, `AlucardSwordGhost`, `alucard_fx_test`) | - |
| +0x6c wall | `0x82582ff8` | in state 0 only: jumps to state 1 at once (v = (-200 f, -160), accel (0, 22.5)) and spawns hit spark `0x82228d38(.., 0x20, ..)` at the position (+ `+0x34` in y) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x78 box | `0x82582e18` | **state 0 only**: the OPD frame boxes of P_ARSW01 frame 5 (`0x824844b8`): the turn and the return do not hit | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |

So: the sword flies out fast (1066 px/s braking to 0 in 0.3 s, 160 px), turns back up and behind (spinning 6 turns/s), then homes back to Alucard at up to 500 px/s and fades on him. It deals damage only on the way out; a wall on the way out turns it early with a spark.

Hit flags: category 10 (weapon row): element `rec+8`, knock `rec+0x0c`; damage = weapon ATK, re-hit `rec+0x28` (shared builder).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing: it flies on (`0x82534be0` -> `+0x94` blr). Godot: CC-AL-3; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (vtable dumped from the image).
- [x] 2. Costs and gates: cast row 0x78, cooldown 1.0 s (sword-alucard.md).
- [x] 3. Cast state: sword-alucard.md (0x7d / 0x84).
- [x] 4. Spawn: cast + (0, -8).
- [x] 5. Object state machine: all four states read; state 1 v += accel x dt (garbled in the decompile; the listing `0x82582970..0x82582a6c` splats `+0x44`, `+0x48`, `+0x178`, `+0x17c` and dt into a VMX128 multiply-add and stores `+0x44/+0x48`).
- [x] 6. Boxes: OPD frame boxes, state 0 only; wall contact turns it.
- [x] 7. Damage: weapon ATK, re-hit rec+0x28.
- [x] 8. Effects and draw: static frame 5, afterimage every 0.03 s (0.7 s linear fade, palette-row cycle 1..8..2, behind the players; read whole 2026-11-17), spin 18.85 rad/s in states 1 / 3, fade 0.3 s on the owner.
- [x] 9. Sounds: the weapon SE of the row at activation.
- [x] 10. Edge cases: owner gone -> fade in place; follows the owner only in state 4.
- [x] 11. Docs: FACTS row 2026-11-16.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: render `godot/tests/tools/alucard_attacks_render.gd` (kit-built Alucard, both facings, snapshots, leftover nodes after 6 s = 0, PNGs looked at) + `godot/tests/characters/alucard_attacks_free_test.gd` (cast from the kit: ends by itself, and with the player removed mid-flight nothing is left in the world). Rendered after fixing a draw bug: P_ARSW01 has no anim table (docs/SPRITE_ASSETS.md Gaps), so the sword was never drawn and had no hit box; `AlucardArPart` now holds frame n for anim n of an OPD without anims (= the exe's static-frame loader `0x82483918(P_ARSW01, frame)`, CONFIRMED 2026-11-19 in the init row: frame 5 is the sword blade, frame 0 the Vorpal crescent; the exe's animated-part draw `0x823d31c8` draws nothing for an OPD without an anim table; roadmap M2/06 line "P_ARSW01 anim table"). Out leg, turn with spin, afterimages and the return were looked at.
- [ ] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [ ] a. INFERRED / INFERRED items here listed, each with what we shipped
  - [ ] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
  - [ ] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
  - [ ] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason

## Sonnet fix list
1. [x] **HS-B1** (built 2026-11-16; afterimages `AlucardSwordGhost` + wall spark built 2026-11-17, `alucard_fx_test`; was) new `AlucardHeavensSword` for cast row 0x78: the four states above, P_ARSW01 anim 5 with OPD frame boxes in state 0 only, wall turn + spark in state 0, homing to the owner body centre. **Rest to build:** (a) every 0.03 s in every state: a world Sprite2D copy of P_ARSW01 frame 5 (static, corrected 2026-11-19: see AR-F1 in vorpal-blade.md), at the sword position, rotation = the sword's current rotation, `material` = the OpdLoader indexed material with `palette_offset` = CYCLE[k] (CYCLE = [1, 2, 3, 4, 5, 6, 7, 8, 7, 6, 5, 4, 3, 2], k += 1 per copy, mod 14, kept on the sword), z behind the players, modulate.a = 1 - t / 0.7, freed at 0.7 s (and when the stage ends; not tied to the sword). (b) wall contact in state 0: `HitSpark` type 0x20 (slash, FACTS "Hit effect 0x82228d38") at position + (0, 4 f) (`+0x34` = 4 f), then the state-1 switch. Test: copies appear every 0.03 s with the palette cycle, each freed at 0.7 s.
