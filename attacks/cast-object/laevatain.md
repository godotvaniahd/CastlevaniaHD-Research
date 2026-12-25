# Laevatain flame stream (weapon row 0x19)

Kind: cast-object. Used by: [Alucard](../../characters/alucard.md) (weapon cast through `0x83012070` -> push `0x8301cc38(row, category 1)` -> host factory case 10 `0x8248a0e0`). Created 2026-11-15 (Opus RE pass); the cast pose / cooldown / in-place rules are in [weapon-type/sword-alucard.md](../weapon-type/sword-alucard.md) "Cast rows".

## Routines table (Opus 2026-11-15)
Main object `0x82584c58` (category 10 id 0x19), vtable `0x821f3250`; flame child vtable `0x821f32e8` (category 10 id 0x19: each flame damages).
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x82584c58` | position = cast point + (15 f, -15) (`0x821c4528`, `0x821f9350`), anchored to the owner body centre; stream direction a = 0, or **pi/4 (`0x82902470`) when the owner's weapon offset (DLL vt+0x3e0) is non-zero** (Alucard's vt+0x3e0 `0x830118d0`, read 2026-11-27: the second output is max(held y, 0) only while the posture (vt+0x28c) is 1 = crouch with left / right held, weapon type != 10 and row not 0xe / 0x73 / 0x4b, else 0; the first is held x or the facing, never 0; the ctor tests both != 0, so **pi/4 = a swing pressed crouching with down + left / right held**; held x / y are latched at the press `0x82451610`; AL-I-4); step vector (+0x184, +0x188) = 240 x (cos a, sin a) (`0x8290246c` 240) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x14 pre-step | `0x825851b0` | spawns the queued flames: each at the position + (step.x x t f, step.y x t + frand(-10, 10)) with t = the main object's life when it was queued (`+0x190`) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x60 / +0x68 | `0x8258b218` / `0x82585498` | follows the owner; for the first **0.2 s** queues a flame every **0.025 s** (8 flames); removed at **0.4 s** | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| flame init / activation | `0x8256ca30` / `0x82585708` | p_com00 anim **0x3b** (59) once, layer 5, colour / palette field 0x9d (vt+0x6c), vt+0xec(1.0), **scale 0.5**, flip 2 facing left, hit on, **vy = -8** (rises), **SE 0x38** at its spawn | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| flame update / box | `0x825858f0` / `0x82585970` | life **0.63 s** then hidden and removed; box **20 x 20 centred** while life < **0.42 s** (`0x821bffbc`), room checked | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
So the flames line up 0..48 px ahead (240 px/s x 0..0.2 s), forward or 45 deg down.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing: it flies on (`0x82534be0` -> `+0x94` blr). Godot: CC-AL-3; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: beam row 0x19 (pushed on top of the normal swing).
- [x] 3. Cast state: sword-alucard.md.
- [x] 4. Spawn: cast + (15 f, -15), owner-anchored; direction 0 or pi/4.
- [x] 5. Object state machine: 8 flames in 0.2 s, 0.4 s main life, 0.63 s flame life.
- [x] 6. Boxes: 20 x 20 per flame for 0.42 s; pierce; break bit-8 shots.
- [x] 7. Damage: weapon ATK per flame (category 10 row 0x19), re-hit rec+0x28.
- [x] 8. Effects and draw: p_com00 anim 0x3b at scale 0.5, rising 8 px/s.
- [x] 9. Sounds: SE 0x38 per flame.
- [x] 10. Edge cases: the main object follows the owner; flames stay where spawned.
- [x] 11. Docs: FACTS line 2026-11-15.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: render `godot/tests/tools/alucard_attacks_render.gd` (kit-built Alucard, both facings, snapshots, leftover nodes after 6 s = 0, PNGs looked at) + `godot/tests/characters/alucard_attacks_free_test.gd` (cast from the kit: ends by itself, and with the player removed mid-flight nothing is left in the world). Rendered: cyan flame stream (row 0x19).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. No INFERRED / INFERRED / GAP entries. `AlucardStream` and `AlucardStreamChild` ship the owner-following emitter, the press-gated diagonal and the rising, timed flame hitboxes for row `0x19`.
  - [x] b. **CLEAN.** EBOOT `Wp_Laevatein` and `Wp_LaevateinFire` (`vtables.tsv:193354` and `193313`, 7 own slots each including the destructors) match the Xenon parent/child split. Parent `UpdateSerial` calls the flame constructor and `RandFloatRange`, and `UpdateParallel` reads the owner centre. The parent's `SetAttackCollision` is a 4 B stub. The child has activation animation and sound, update and attack collision hooks. Godot puts the box on the spawned flame and uses the emitter for the follow and queue.
  - [x] c. PS3 names the flame child directly in parent `UpdateSerial` (`0x0068df18`) and distinguishes the child's `PostInitLoading` (`0x006001d4`) from its attack collision routine.
  - [x] d. No inferred item to settle. The direction gate, child cadence, lifetime and attack window have Xenon evidence.

## Sonnet fix list
1. [x] **LV-B1** (built 2026-11-16; the pi/4 condition built as down held; read 2026-11-27: crouch + down + left / right, AL-I-4) new `AlucardLaevatain` (main + flame children) as above; hook to beam row 0x19 in `AlucardAttack`.

## Draw values (corrected 2026-12-25, CONFIRMED; `alucard_cast_look_test`)
The flame (`0x82585708`, art twin `0x8256ca88`) is **additive** (vt+0xb8(1)), layer 5, scale 0.5. **Palette:** row shift **0x9d** (vt+0x6c, listing `0x82585848`) on the part's own row 111 (part byte +14, SPRITES.md) = row 12, orange fire (settled 2026-12-25; the baker used the wrong row before, which made it look like a green marker row).
