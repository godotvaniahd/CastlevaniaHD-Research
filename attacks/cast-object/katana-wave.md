# Katana wave (weapon rows 6 Muramasa, 7 Yasutsuna, 10 Masamune, DLC 0x8d / 0x8e)

Kind: cast-object. Used by: [Alucard](../../characters/alucard.md) (weapon cast through `0x83012070` -> push `0x8301cc38(row, category 1)` -> host factory case 10 `0x8248a0e0`). Created 2026-11-15 (Opus RE pass); the cast pose / cooldown / in-place rules are in [weapon-type/sword-alucard.md](../weapon-type/sword-alucard.md) "Cast rows".

## Routines table (Opus 2026-11-15)
Wrapper `0x82584110` (checks the weapon record, allocates 0x1a0) -> ctor `0x825841b8` (base `0x82534a18(.., category 10, row, 0xc, 0)`), vtable `0x821f31b8`.
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x825841b8` | facing sign f (-1 left); **palette row** `+0x194` = **0x94 (rows 6, 0x8e), 0x98 (row 10), 0x9b (rows 7, 0x8d)** (corrected 2026-11-19: the update writes it to the copy's `+0x58` and its sprite `+0x54` = the palette row; the copy's frame is `+0x60` = **0x1f5**); position = cast point + (30 f, -8) (`0x821bfa84` 30, `0x821f8e40` -8); anchor offset `+0x178 / +0x17c` = position - owner body centre | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x08 init | `0x82573130` | timer `+0x170` = 0 | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x68 update | `0x82584660` | follows the owner (body centre + anchor offset) every update; state 0 while life < **0.25 s**: every **0.02 s** (up to 5 per update) one p_com00 effect (class vtable `0x821f2400`, sprite field 0x1f5, layer 5) at the position + (k.x f, k.y) with k cycling (4, 4), (4, -4), (-4, -4), (-4, 4), (0, 0) (`0x821be1f4`), frame = `+0x194` (or the cycle 148..155 `0x821be1ec` when `+0x196` is set, never by this ctor), its three angle fields `+0x30 / +0x34 / +0x38` accumulate +1.11, +2.34 f, +4.32 f per effect (each copy turned further: a spinning slash), flip 2 facing left; state 1 -> removed | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x78 box | `0x82584a50` | after **0.05 s** while state 0: one box **60 x 60 centred on the position** (+-30), room checked (`0x823c3150`), power / re-hit / flags of the shot | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x6c / +0x90 / +0x94 | stubs | no tile, guard or enemy reaction: pierces | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
No sound of its own (the swing's weapon sound rec+0x2e plays from the host).

Hit flags: category 10 (weapon row): element `rec+8`, knock `rec+0x0c` (shared builder, FACTS); damage = the weapon ATK (`0x824519c8`), re-hit = `rec+0x28` byte 0.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing: it flies on (`0x82534be0` -> `+0x94` blr). Godot: CC-AL-3; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: the cast rows' cooldown (rows 7 / 0x8d 0.1 s) and pose in sword-alucard.md; rows 6 / 10 / 0x8e are beam rows (pushed on top of the normal swing).
- [x] 3. Cast state: sword-alucard.md.
- [x] 4. Spawn: cast point + (30 f, -8), anchored to the owner.
- [x] 5. Object state machine: 0.25 s, effect every 0.02 s, follows the owner.
- [x] 6. Boxes: 60 x 60 after 0.05 s; pierces; breaks bit-8 shots (attack region).
- [x] 7. Damage: weapon ATK, re-hit rec+0x28.
- [x] 8. Effects and draw: rotating p_com00 copies (frame by row, angles accumulate); the effect class `0x821f2400` draw (3-angle sprite) uses the base p_com00 update.
- [x] 9. Sounds: none in the class.
- [x] 10. Edge cases: removed with its 0.25 s life; follows the owner while alive (owner gone: stays in place).
- [x] 11. Docs: FACTS line 2026-11-15.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: render `godot/tests/tools/alucard_attacks_render.gd` (kit-built Alucard, both facings, snapshots, leftover nodes after 6 s = 0, PNGs looked at) + `godot/tests/characters/alucard_attacks_free_test.gd` (cast from the kit: ends by itself, and with the player removed mid-flight nothing is left in the world). Rendered: grey slash copies in front (rows 6 / 7 / 10 / 0x8d / 0x8e all spawn).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. No INFERRED / INFERRED / GAP entries. `AlucardKatanaWave` ships a 0.25 s owner-following slash emitter, row palettes, a static-frame copy every 0.02 s, and a 60 × 60 attack box after 0.05 s.
  - [x] b. **CLEAN.** `Wp_Katana` (`vtables.tsv:193395`, 7 own slots including both destructors) agrees with Xenon `0x821f31b8`. `UpdateParallel` (slot 27, `0x006384d0`) constructs `Effect::OpdPattern`, sets its viewport and palette, registers it, and reads the owner body centre. Godot `_update` and `_add_copy` cover the follow and repeated palette-selected copies. `SetAttackCollision` (slot 31) matches the role of Xenon `0x82584a50`. The PS3 table has no own tile, shield or victim hook, which agrees with piercing.
  - [x] c. `Effect::OpdPattern` (`vtables.tsv:188089`, 4 own slots including both destructors) calls `MagicOPD::DrawPattern`. That identifies the spawned object as the static OPD pattern path. Godot reuses `MasamuneArt.Slash` for the copy.
  - [x] d. No inferred item to settle. The frame, palettes and timings already have Xenon evidence.

## Sonnet fix list
1. [x] **KW-B1** (built 2026-11-16: box, follow, 0.25 s; the copies were built lasting to the end of the 0.25 s and rotating by n x 4.32 f; read 2026-11-27: the copy class `0x822334a8` + vtable `0x821f2400` is the Masamune slash class ([weapon-art-18-masamune.md](../art/weapon-art-18-masamune.md) "Slash effect class"): life 0.2 s with alpha (1 - 5 age), roll spin -5 pi rad/s (+5 pi when flipped), `+0x30 / +0x34 / +0x38` = pitch / yaw / roll (order corrected 2026-12-28), fixed at its spawn point; build AL-I-8) new `AlucardKatanaWave` cast object for rows 6 / 7 / 10 / 0x8d / 0x8e as above (owner-anchored, 0.25 s, p_com00 frame 0x94 / 0x98 / 0x9b copies every 0.02 s at the 5-point cycle with accumulating angles, box 60 x 60 after 0.05 s, weapon damage / flags); hook it into `AlucardAttack` for the beam rows (pushed on the swing) and the cast rows 7 / 0x8d.
2. [x] **KW-F1** (built 2026-11-19, `alucard_cast_test`; the +0x196 row cycle is set only by the Masamune art object, built there in `MasamuneArt`; no katana cast sets it) (2026-11-19, Opus; update `0x82584660`: copy class `0x822334a8` + vtable `0x821f2400`, `+0x60` = 0x1f5 = the frame drawn by `0x822337d8`, `+0x58` / sprite `+0x54` = `+0x194` or the cycle `0x821be1ec` = **palette row**) `AlucardKatanaWave`: each copy = **p_com00 frame 0x1f5** (501 `moon2`) in palette row 0x94 (rows 6 / 0x8e) / 0x98 (row 10) / 0x9b (rows 7 / 0x8d), or, when `+0x196` is set, the row cycle 0x94..0x9b (`0x821be1ec`, index = copy count & 7); layer 5; flip 2 when f < 0 (copy `+0x5a` = 2). Replace `frame_of()` by a palette row. The copy life is still the KW-B1 question (the first ctor argument `0x8292f3c4` is the depth chain 15000-ish, not a life).
