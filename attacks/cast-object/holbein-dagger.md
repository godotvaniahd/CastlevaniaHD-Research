# Holbein Dagger slash chain (weapon row 0x6e)

Kind: cast-object. Used by: [Alucard](../../characters/alucard.md) (cast row: `0x83012070` cooldown 0.1 s, voice 6 roll, body 0xd7 UPPER_TACHI_C / crouch 0xd8 -> push `0x8301cc38(row, category 1)` -> host factory case 10 `0x8248a0e0` -> wrapper `0x82580f70(delay 0, index 0)`). Created 2026-11-16 (Opus RE pass, every routine read); cast pose rules in [weapon-type/sword-alucard.md](../weapon-type/sword-alucard.md) "Cast rows".

## Routines table (Opus 2026-11-16)
Wrapper `0x82580f70` (allocates 0x1a4) -> ctor `0x82580ff8` (base `0x82534a18(.., category 10, id 0x6e, 0xc, 0)`), vtable `0x821f2ff0` (private slots +0x00 `0x82581590`, +0x08, +0x14, +0x24 = the Vorpal draw `0x8258de98`, +0x60, +0x68, +0x78).
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x82580ff8` | copy index i `+0x180` (0..4); facing f; position = given point + (tbl[i].x f, tbl[i].y) with tbl (`0x821be5d0`) = (0, 0), (2, -8), (2, -6), (2, -4), (2, -3); **copy 0 only**: + (**5 f, -8**) (`0x821d8700`, `0x821f8e40`; y -3 `0x821f91d0` when the owner is crouching (DLL vt+0x28c posture == 1, `obj+0x134`)); anchor `+0x178/+0x17c` = position - owner body centre; a copy created with delay > 0.07 builds its child at once (never from the factory, which passes 0) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x08 init | `0x82581638` | sprite p_com00 (`0x821e0b7c`), sprite field 0x1f5 (the katana-wave effect slot); timer 0 | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x14 pre-step | `0x82581840` | when the child flag `+0x19c` is set: spawn copy i + 1 at this copy's current position with the carried time `+0x194` | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x60 activation | `0x82581690` | anim 0x1f5, layer 5, **scale** (`0x821be5a8`) **1.0 / 0.8 / 0.6 / 0.4 / 0.2** by i, **p_com00 static frame 0x1f5** (501 `moon2`, 32 x 64; load `0x82581638` = `0x82483918(p_com00, 0x1f5)`, activation vt+4(0x1f5)) drawn in **palette row** (byte table `0x821be5f8`, part vt+0x6c `0x8225c248` = sprite +0x54 = palette row) **0x99 / 0x98 / 0x98 / 0x97 / 0x97** (corrected 2026-11-19: these were read as frames), additive (vt+0xb8(1)), flip 1 facing right / 3 left, hit on, **SE 0xb4** (one per copy: five) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x68 update | `0x825818b0` | follows the owner (body centre + anchor); box timer `+0x198` += dt up to **0.48 s** (`0x82902324`); state 0: t += dt, k = clamp(5 t, 0, 1), **angle = pi/2 x k x f** (start table `0x821be5bc` all 0, swing table `0x82930000` = pi/2 for all five, written by the static initializer `0x82864cd8`), alpha = (1 - k) x 255; at **0.2 s** (`0x82103d38`) alpha 0 -> state 1; copies 1..4 are removed in state 1, copy 0 at t >= 0.48 - 0.2 = **0.28 s** of state 1 (life 0.48 s); while i < 4, after **0.07 s** (`0x821be5a4`, overflow carried) it sets the child flag once | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x78 box | `0x82581bf8` | **copy 0 only** (`+0x180 == 0`): k = clamp(T / 0.48, 0, 1) with T the box timer; corners lerp from (30 f, 32) / (-8 f, -30) at k = 0 to (12 f, -25) / (4 f, -29) at k = 1 (`0x821bfa84` 30, `0x821bf808` 32, `0x821c0328` 8, `0x821bf80c` 12, `0x821bd494` 25, `0x821c070c` 4, `0x821be614` -29): a 38 x 62 block that shrinks to 8 x 4 at the upper front; room checked; power `+0x110`, re-hit `+0x114`, flags `+0xb0` | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
No tile / guard / enemy slots: passes through.

So: five p_com00 slash copies, 0.07 s apart, each 2 px further forward and 8 / 6 / 4 / 3 px higher than the one before, smaller each time, each turning 90 degrees and fading in 0.2 s, all riding with Alucard; only the first one carries the box, which shrinks over 0.48 s.

Hit flags: category 10 (weapon row): element `rec+8`, knock `rec+0x0c`; damage = weapon ATK, re-hit `rec+0x28` (shared builder).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing: it flies on (`0x82534be0` -> `+0x94` blr). Godot: CC-AL-3; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (vtable dumped from the image).
- [x] 2. Costs and gates: cast row 0x6e, cooldown 0.1 s, voice 6 roll (sword-alucard.md).
- [x] 3. Cast state: sword-alucard.md (0xd7 / crouch 0xd8).
- [x] 4. Spawn: copy 0 at cast + (5 f, -8); copies chained every 0.07 s.
- [x] 5. Object state machine: 0.2 s turn + fade per copy; copy 0 lives 0.48 s; all follow the owner.
- [x] 6. Boxes: copy 0 only, lerped corners over 0.48 s; passes through; attack region (breaks bit-8 shots).
- [x] 7. Damage: weapon ATK, re-hit rec+0x28.
- [x] 8. Effects and draw (re-opened 2026-11-19, fix HD-F1 built 2026-11-19): p_com00 frame 0x1f5 in palette rows 0x99 / 0x98 / 0x98 / 0x97 / 0x97, additive, scale 1.0 .. 0.2, angle 0 -> pi/2, alpha fade, layer 5.
- [x] 9. Sounds: SE 0xb4 per copy.
- [x] 10. Edge cases: owner gone: the copies stay where they are and end by their timers.
- [x] 11. Docs: FACTS row 2026-11-16.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: render `godot/tests/tools/alucard_attacks_render.gd` (kit-built Alucard, both facings, snapshots, leftover nodes after 6 s = 0, PNGs looked at) + `godot/tests/characters/alucard_attacks_free_test.gd` (cast from the kit: ends by itself, and with the player removed mid-flight nothing is left in the world). Rendered: small dagger copies near the body (hard to see at 0.1 s steps).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. No INFERRED / INFERRED / GAP entries. `AlucardHolbeinDagger` ships five staggered, owner-relative copies with static frame `0x1f5` and a shrinking box on copy 0.
  - [x] b. **CLEAN.** `Wp_Hayawaza` (`vtables.tsv:193518`, 9 own slots including both destructors) is the matching caster shape. The ctor takes an index and float delay, `UpdateSerial` calls its own ctor, and `UpdateParallel` reads the owner body centre. `Initialize` → `AddPattern`, the own `Draw`, activation sound and `SetAttackCollision` match Xenon `0x821f2ff0` and Godot `setup_copy`, `_update`, drawing and `hit_rects`. The child is another copy of the same class.
  - [x] c. EBOOT exposes the name `Wp_Hayawaza` and its self-spawn call at `UpdateSerial` (`0x006907b0`).
  - [x] d. No inferred gameplay parameter to settle. Copy count, offsets and box values already come from the Xenon routines.

## Sonnet fix list
1. [x] **HD-B1** (built 2026-11-16) new `AlucardHolbeinDagger` for cast row 0x6e: values above (copy chain, scales, frames, angle swing pi/2 x clamp(5 t), alpha, owner follow, copy-0 box lerp over 0.48 s, SE 0xb4 per copy).
2. [x] **HD-F1** (built 2026-11-19, `alucard_cast_test`) (2026-11-19, Opus; `0x82581638` / `0x82581690`) `AlucardHolbeinDagger`: every copy draws **p_com00 frame 0x1f5** (501, `moon2`, 32 x 64, offset (0, -36)), not frames 0x99 / 0x98 / 0x97 (those are 16 x 16 sparks: the table `0x821be5f8` goes to part vt+0x6c = **palette row**): set the sprite to frame 501 and the indexed material's `palette_offset` = 0x99 / 0x98 / 0x98 / 0x97 / 0x97 by copy (p_com00 palette has 256 rows of 16), **additive** blend (vt+0xb8(1)); flip 1 right / 3 left as before. Test: copy i shows frame 501 with palette row TABLE[i]; render: the slash crescents are visible.
