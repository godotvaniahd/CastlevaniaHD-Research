# Qing Long (Maria beast 0)

Kind: spell. Used by: [Maria](../../characters/maria.md).
Migrated 2026-11-01 from `docs/MARIA.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Beast (global id) | MP o24 | ATK L1 o1c | Max o1e | Re-hit o28 (f) | o08 | o0a | o0c | o26 | Item id |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Qing Long (138) | 10 | 10 | 80 | 30 | -150 | 1 | 17 | 2 | 2211 |

## Facts (verbatim)
- **Qing Long (CONFIRMED code, `0x8253b7e0`, `0x8253ba88`, `0x8253bc08`, `0x8253bc48`, `0x8253c298`, `0x8253c2f0`)**: spawn = cast point + (20 dir, -48); radius **R = 25 x type + 200** (type 0..8; `0x821bd494` 25, `0x821d7aa4` 200);
  an angle starts at pi/2 and falls by **2 pi x 1.5 = 9.4248 rad/s** (the `.data` rate `0x8292dab8` is a static init: `0x82850880` stores `2 pi (0x82901160) x 1.5 (0x821c67c8)`; this answers the old "needs V's live read"), so the
  turn lasts 1/6 s; velocity = ((cos a x R + 100) dir, sin a x R) (y down: it dives, then runs flat at R + 100). Pre-step: lifetime timer; at **> 1.0 s** state 2; states 2 / 3 fade the alpha by 1275 per second (0.2 s) and the object
  is removed in state 4; the timeout does not clear the velocity. Sound **0x1eb** at the start and every 0.2 s. Tile probe offset (+0x34, +0x38) = (16 dir, 16); a contact (tile flags without 0x10 / 0x20) or a solid object sets the hit flag off,
  the velocity 0 and state 2 (stops, fades). Re-hit 30 f (beast row 0). The second class in the vtable block (`0x8253c3d0`, sprite p_uy02) is a different spell (type-1 jump table entry 6), not Qing Long's body.

## Routines table (checklist step 1, Opus 2026-11-15)
Class `0x8253b7e0` (base `0x82534a18(.., category 7, id 0, 10, type)`), vtable `0x821efb18`.
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x8253b7e0` | spawn cast point + (20 dir, -48), R = 25 type + 200, angle pi/2 | FAITHFUL | `MariaQingLong` setup |
| +0x08 init | `0x8253ba88` | sprite | FAITHFUL | `_start` |
| +0x14 pre-step | `0x8253bc08` | lifetime; > 1.0 s -> state 2 (fade) | FAITHFUL | `_update` |
| +0x60 activation | `0x8253bb68` | depth / flip | FAITHFUL | - |
| +0x68 update | `0x8253bc48` | angle -= 9.4248 rad/s (to the end of the turn), v = ((cos a R + 100) dir, sin a R), SE 0x1eb at the start and every 0.2 s, fade 1275 / s in states 2 / 3, removed in 4 | FAITHFUL | `_update` |
| +0x6c tile | `0x8253c298` | probe (16 dir, 16); tile without 0x10 / 0x20: hit off, v = 0, state 2 | FAITHFUL | `_on_tile` |
| +0x90 guard / solid | `0x8253c2f0` | same stop on an enemy guard region | FAITHFUL (via `CharacterSpells._is_guard` if wired for Maria) | `_on_solid` |
| +0x94 | stub | **pierces enemies and breakable shots** (breaks bit-8 shots) | FAITHFUL | - |

**Hit flags (shared builder `0x82533088`, read 2026-11-15)**: element word and knock value per damage category: category 0 (souls) element `+0x12`, knock `+0x10`; category 1 (subweapons) element u32 `+4`, knock `+8`; categories 2..9 (Charlotte / Yoko / Maria / Shanoa ... records) element u16 `+0x0c` (o0c), knock `+8` (o08); category 10 (weapon table) element u32 `rec+8`, knock `rec+0x0c`. Element bits 0..7 -> 0x20 << i, 9 / 10 / 11 / 12 -> 0x2000 / 0x4000 / 0x8000 / 0x800000; a negative knock ORs 0x20000 and |knock| goes to the shot `+0x18`; owner part 0x80000002 for a player. **Qing Long (category 7 row 0)**: o0c 17 = bits 0 + 4 -> **0x20 | 0x200**, o08 -150 -> **0x20000**, |150| -> `+0x18`: flags **0x80020222**. Godot: no flags (M-F1).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (`+0x94` blr). Godot: CC-MA-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-15).
- [x] 2. Costs and gates: MP o24 10 at the press (host `0x82450c88` + DLL gate vt+0x1c0); B slots 8..11; ground or air (beasts); built.
- [x] 3. Cast state: anim 0xef (air 0xf0) 19 t, push `(row, type 8)` at the Enter, SE 0x20 `SE_PL_MARIA_RECALL`; crouch stands up; built.
- [x] 4. Spawn: cast point = host + (0, 5.5) (MEASURED 3c) + (20 dir, -48); built.
- [x] 5. Object state machine: turn, run, 1.0 s life, 0.2 s fade, tile / guard stop; built.
- [x] 6. Boxes: sprite boxes, pierces, breaks bit-8 shots, flags 0x80020222: built (M-F1 `maria_fix_test`; breakable shots by `CharacterSpells.hit_bones`). **Open (closing pass 2026-11-21)**: OPD frame pivot (read 2026-11-21, CONFIRMED): the shot-base box walk `0x824844b8` takes each box through part vt+0x84 (the frame-box getter `0x823d34e0`, which subtracts the frame pivot, SPRITES.md "Frame pivot") and the draw `0x823d5008` subtracts the same pivot. `p_mws00` frames carry pivots: P_CAT (Bai Hu) **(13, 16)**, RYU (Qing Long) **(33, 42)**; tori (Zhu Que), es00 (Hymn notes) and wpa5 (Doves) have (0, 0). So the exe draws and boxes Bai Hu with its **feet on the object point** (box = point + (-13, -16, 24, 16), mirrored (-11, -16, 24, 16)) and Qing Long with its box at point + (-17, -26, 40, 48) (mirrored (-23, -26, 40, 48)). Godot's `BelmontShot.set_frame` ignores `px` / `py`, so Godot draws / boxes Bai Hu 13 px ahead with its top-left on the point, and Qing Long 33 px ahead and 42 px low (M-P1). The Bai Hu log fits the pivot: on flat floor the logged object y wobbles 2351.6 .. 2352.4 around the tile top 2352 = 147 x 16 (the point is the feet). **Built 2026-11-21 (M-P1)**: `BelmontShot.use_pivot` (on for Maria's objects) subtracts the pivot from sprite and box; test box point + (-17, -26, 40, 48) / (-23, -26, 40, 48) in `maria_fix_test`; render looked at (both facings).
- [x] 7. Damage: `o1c + (o1e - o1c) x 0.125 x type`, + (d / 64 + 0.25) x INT, re-hit 30 f; built.
- [x] 8. Effects and draw: **afterimage trail** (corrected 2026-12-25: the 2026-11-15 scan missed it): the first update `0x8253bc48` makes the object `0x82250a78` of his own anim 0, `0x82233d28(0.3, 1.0, 0.02)`, flip 2 facing left, handle `+0x190`; it follows him while the state is below 2, then no new samples (`+0x54` / `+0x55` = 0). Built, `shot_trail_test`; fade by alpha.
- [x] 9. Sounds: SE 0x1eb at the start and every 0.2 s; the cast SE 0x20 from the DLL; built.
- [x] 10. Edge cases: the object outlives the cast (pushed at the Enter); co-op per owner.
- [x] 11. Docs: FACTS Qing Long line (flags) 2026-11-15.
- [x] 12. Render + test (Sonnet 2026-11-19): `godot/tests/tools/maria_yoko_attacks_render.gd -- maria` (Doves, the four beasts, Hymn, Xuan Wu: level 5, both facings, a hit dummy, snapshots 0.1 s .. 3 s, leftover nodes after 8 s = 0, looked at) + `maria_yoko_attacks_free_test.gd` (level 1 / 9 / air, both facings, caster removed mid-flight: nothing left; Xuan Wu = state, no object; its half damage / no flinch stay in `maria_fix_test`). Fixes: Zhu Que afterimage trail never freed (now stops with the bird and frees itself), Hymn notes called a freed spell host after the caster was removed (bound method).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED / GAP items, each with what we shipped:
    - no INFERRED / INFERRED / GAP tag in the body; no clearly-INFERRED reading found
    - stale line: 'Hit flags' section says 'Godot: no flags (M-F1)'; item 6 says flags 0x80020222 built (maria_fix_test), shipped = 0x80020222
  - [x] b. Cross-checked against the PS3 class `CShot_Seiryu` (`Seiryu` = Qing Long; ctor 496 B, `Create` 160 B). **Agrees.** Own overrides map onto the Xenon routines (Xenon slot N = PS3 slot N + 1): `UpdateSerial` (60 B) = pre-step `0x8253bc08` (body read: timer `+0x170` += dt, over a constant and state <= 1 -> state 2, same as '> 1.0 s -> state 2'); `UpdateParallel` (2076 B) = update `0x8253bc48`; `OnHitObject(uchar)` (88 B) = tile slot `0x8253c298` (body read: ignored when state > 1 or the contact kind has bit 0x20 or 0x10, else hit off, velocity 0, state 2 = Xenon 'tile flags without 0x10 / 0x20'); `OnShieldHitCallback` (68 B) = the guard slot +0x90 `0x8253c2f0` (body read: state <= 1 -> hit off, velocity 0, state 2); no `OnHitCallback` / `OnDamage` override = the empty +0x94, it pierces. Shipped `MariaQingLong._on_tile` / `MariaShot.stop_and_fade` (guarded `state >= 2`) / `_on_solid` match these bodies. No child or effect class (agrees: 'no trail / particles'). No mismatch.
  - [x] c. Names only (`CShot_Seiryu`, its `Create`, `Preload`), plus the two contact bodies above read as code (they settle the +0x6c / +0x90 mapping and the 0x10 / 0x20 kind mask). The radius, 9.4248 rad/s and 1275 / s constants are not individually pinned (the literal pool values also occur elsewhere in the EBOOT); no shader or data table for this class.
  - [x] d. No INFERRED item in this doc (a-step: none). The PS3 reads corroborate the Xenon-confirmed contact / guard / pre-step logic (code read, so not 'CONFIRMED [PS3]' data); nothing to mark in FACTS.md. The stale 'Godot: no flags (M-F1)' text in the Hit flags section is a doc fix for the parent, not a PS3 question.
