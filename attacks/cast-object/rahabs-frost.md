# Rahab's Frost ice stream (weapon row 0x20)

Kind: cast-object. Used by: [Alucard](../../characters/alucard.md) (beam row: pushed on top of the normal swing through `0x83012070` -> `0x8301cc38(row, category 1)` -> host factory case 10 `0x8248a0e0`). Created 2026-11-15 (Opus RE pass, all routines read); cast pose / cooldown in [weapon-type/sword-alucard.md](../weapon-type/sword-alucard.md) "Cast rows". Same layout as [Laevatain](laevatain.md): a main object queues children, each child damages.

## Routines table (Opus 2026-11-15)
Main object `0x8258acc0` (base `0x82534a18(.., category 10, id 0x20, 0xc, 0)`), vtable `0x821f3710`. Ice crystal `0x8258b620` (category 10 id 0x20, allocated 0x19c), vtable `0x821f37a8`.
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| main ctor | `0x8258acc0` | position = cast point + (15 f, -15) (`0x821c4528`, `0x821f9350`; **x offset 0 when the owner is crouching (DLL vt+0x28c posture == 1, `obj+0x134`)**); anchor `+0x178/+0x17c` = position - owner body centre (`0x82448730`); direction a = 0, or **pi/4 (`0x82902620`) when the weapon offset (DLL vt+0x3e0) is non-zero** (crouch + down + left / right at the press, see [laevatain.md](laevatain.md), AL-I-4); step (`+0x184`, `+0x188`) = **240** (`0x8290261c`) x (cos a, sin a) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| main +0x14 pre-step | `0x8258b228` | for each queued crystal: spawn `0x8258b620` at position + (step.x x t f, step.y x t + rand(-10, 10)) (`0x821c123c` / `0x82103b00`), t = main life when queued (`+0x190`) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| main +0x60 / +0x68 | `0x8258b218` / `0x8258b458` | follows the owner (body centre + anchor); while life < **0.2 s** (`0x82103d38`) queues one crystal every **0.025 s** (`0x82902618`) = 8 crystals; at **0.4 s** (`0x821c06c4`) state 1 -> removed next update | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| crystal ctor | `0x8258b620` | anim id `+0x184` = table `0x821f36f8` [rand % 5] = **2, 4, 6, 8, 10**; hold time `+0x190` = **0.18** (`0x821da298`); `+0x194` (shrink flag) = 0; SE flag `+0x195` = 1; flip from the owner facing; position as given | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| crystal +0x08 init | `0x8258b848` | sprite **`data/opd/skill/sp/p_sp06.opd`** (`0x821ee6b8`); spin `+0x188` = **rand(-pi/2, pi/2) rad/s** (`0x82902604`, listing) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| crystal +0x60 activation | `0x8258b8c0` | anim `+0x184` once, layer 5, flip 2 facing left, angle `+0x178`, **scale 0.6** (`0x821c5144`), **vy = -8** (`0x821c0320`, rises), hit on, **SE 0xbf** at its position | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| crystal +0x68 update | `0x8258ba98` | angle += spin x dt; state 0 (first update, t <= 0.12 `0x821c5bf0` holds at once): anim **id + 1** (looping) -> state 1; state 1: hit for **0.18 s** (`+0x194` = 0: no shrink); then state 2: hit off, alpha = clamp(1 - 3.333 t, 0, 1) x 255 (`0x821df7c8`), removed at **0.3 s** (`0x821c1240`) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| crystal +0x78 box | `0x8258bce8` | state 1 only: box from position + int(scale x -8) to position + int(scale x 8) (`0x821c0320` / `0x821c0328`) = **8 x 8 at scale 0.6** (+-4); room checked; power `+0x110`, re-hit `+0x114`, flags `+0xb0`; passes **`0x829306cc`** as the region's knock vector (last argument of `0x823c4c40` -> record `+0x20 / +0x24`, DLL_FcDracula.md "Region knock vector"): the static initializer `0x828687f0` sets it to **(0, -1)**, so every crystal knocks its victim **straight up** (shots usually pass their velocity, Laevatain its flame velocity) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
So the crystals line up 0..48 px ahead (240 px/s x 0..0.2 s), forward or 45 deg down, each jittered +-10 px in y, rising 8 px/s, spinning, hitting for 0.18 s and fading for 0.3 s (crystal life about 0.48 s).

Hit flags: category 10 (weapon row): element `rec+8`, knock `rec+0x0c`; damage = weapon ATK per crystal, re-hit `rec+0x28` (shared builder).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing: it flies on (`0x82534be0` -> `+0x94` blr). Godot: CC-AL-3; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (both vtables dumped from the image, every slot read).
- [x] 2. Costs and gates: beam row 0x20 (pushed on top of the normal swing).
- [x] 3. Cast state: sword-alucard.md.
- [x] 4. Spawn: cast + (15 f, -15) (x offset 0 when crouching (owner posture vt+0x28c == 1)), owner-anchored, angle 0 or pi/4.
- [x] 5. Object state machine: 8 crystals in 0.2 s along 240 px/s, main life 0.4 s; crystal 0.18 s hit + 0.3 s fade, vy -8, spin rand(-pi/2, pi/2).
- [x] 6. Boxes: 8 x 8 per crystal in state 1 (attack region, breaks bit-8 shots); knock vector (0, -1) (`0x829306cc`, static init `0x828687f0`).
- [x] 7. Damage: weapon ATK per crystal.
- [x] 8. Effects and draw: p_sp06 anims 2/4/6/8/10 then id + 1, scale 0.6, layer 5, spin, alpha fade 0.3 s.
- [x] 9. Sounds: SE 0xbf per crystal.
- [x] 10. Edge cases: the main object follows the owner; crystals stay where spawned and end by their own timers.
- [x] 11. Docs: FACTS row 2026-11-15.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: render `godot/tests/tools/alucard_attacks_render.gd` (kit-built Alucard, both facings, snapshots, leftover nodes after 6 s = 0, PNGs looked at) + `godot/tests/characters/alucard_attacks_free_test.gd` (cast from the kit: ends by itself, and with the player removed mid-flight nothing is left in the world). Rendered: snowflake crystals (row 0x20).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. No INFERRED / INFERRED / GAP entries. `AlucardStream` and `AlucardStreamChild` ship the row `0x20` emitter and its rising, rotating crystal children. The children switch to the looping animation, register a timed box with upward knockback, and fade.
  - [x] b. **CLEAN.** `Wp_Rahab` and `Wp_RahabSnow` (`vtables.tsv:193149` and `193108`, 7 own slots each including the destructors) match the Xenon parent/child split. Parent `UpdateSerial` calls `Wp_RahabSnow`'s constructor, while `UpdateParallel` reads the owner centre and the parent attack collision is a 4 B stub. Child `Initialize` calls `AddAnimation` and `RandFloatRange`, `PostInitLoading` plays the start sound, and `UpdateParallel` switches the animation. The child `SetAttackCollision` matches Xenon `0x8258bce8` and the state-gated Godot box.
  - [x] c. PS3 names the crystal child at the direct spawn in `Wp_Rahab::UpdateSerial` (`0x0068c0f4`). The child `SetAttackCollision` (`0x00651a8c`) is available for future cross-checks of the Xenon knock vector.
  - [x] d. No inferred item to settle. The crystal knock vector `(0, -1)` already comes from the Xenon static initializer.

## Sonnet fix list
1. [x] **RF-B1** (built 2026-11-16) new `AlucardRahabsFrost` for beam row 0x20 (main + crystal children, same frame as `AlucardLaevatain` LV-B1): main follows the owner, queues a crystal every 0.025 s while life < 0.2 s, removed at 0.4 s; crystal at main position + (240 cos a x t f, 240 sin a x t + rand(-10, 10)), p_sp06 anim from {2, 4, 6, 8, 10}, next update anim + 1 looping, scale 0.6, layer 5, vy -8, spin rand(-pi/2, pi/2) rad/s, SE 0xbf, 8 x 8 box for 0.18 s, then 0.3 s alpha fade and free. p_sp06.opd must be extracted / converted if Godot does not have it yet.
2. [x] **RF-H1** (built 2026-11-16, `CharacterAttack.knock_override`) knock vector (0, -1) for every crystal hit (the enemy fling / knock direction is straight up), not the crystal's velocity.

## Draw values (corrected 2026-12-25, CONFIRMED; `alucard_cast_look_test`)
The crystal (`0x8258b8c0`, art twin `0x82570370`) is **additive** (vt+0xb8(1)), layer 5, scale 0.6, turned about its own point (Godot drew it opaque from its top left corner).
