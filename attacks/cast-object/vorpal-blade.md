# Vorpal Blade slash wave (weapon row 0x22)

Kind: cast-object. Used by: [Alucard](../../characters/alucard.md) (cast row: `0x83012070` cooldown 0.1 s -> push `0x8301cc38(row, category 1)` -> host factory case 10 `0x8248a0e0`; body 0x7d / crouch 0x84 without recovery). Created 2026-11-16 (Opus RE pass, every routine read); cast pose rules in [weapon-type/sword-alucard.md](../weapon-type/sword-alucard.md) "Cast rows".

## Routines table (Opus 2026-11-16)
Object `0x8258da50` (base `0x82534a18(.., category 10, id 0x22, 0xc, 0)`), vtable `0x821f3a08` (private slots +0x00 / +0x08 / +0x24 / +0x60 / +0x68 / +0x78, the rest are the shared shot base).
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x8258da50` | facing f `+0x174` (-1 left); **variant** `+0x178` = param & 3 (the DLL `0x83012070` passes `obj+0x280` & 3 = **the count of accepted attack requests** (RequestAttack vt+0x1c0 `0x83017278` adds 1 on every accepted request, ctor `0x83015dfc` zeroes it), so the variant cycles 0, 1, 2, 3 with each accepted attack request: **X / Y weapon presses (host `0x82450860`, kinds 0 / 1) and B spell casts (host `0x82450c88`, kinds 2..5) count; weapon arts do not** (they go through RequestAction vt+0x164 `0x830186f8`, which never touches `+0x280`; the DLL's only `+0x280` stores are the ctor `0x83015dfc` and `0x830173bc` inside RequestAttack, scan 2026-11-27); a refused request (pending kind, vt+0x3e8 busy, kind cooldown `+0x1f8[kind]` > 0, vt+0x46c air rule, hand class check) does not count); position = cast point + (**-24 f, 0**) (`0x821d62b0`, `0x821f8ad0`; the crouch (posture vt+0x28c == 1) branch computes the same); start y-scale `+0x180` = **1.0 for variants 0 / 3, 0.6 for 1 / 2** (`0x821c5144`); end y-scale `+0x184` = **0.3** (`0x821c1240`) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x08 init | `0x8258de40` | sprite **`data/opd/weapon/ar/P_ARSW01.OPD`** (`0x821f1968`) **static frame 0** (`0x82483918`: the id is a frame index, CONFIRMED 2026-11-19, FACTS "P_ARSW01"); timer `+0x170` = 0 | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x24 draw | `0x8258de98` | base sprite draw (position follow when `+0x10d`), three passes | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x60 activation | `0x8258dfa0` | layer 5, x-scale 1.0, y-scale `+0x180`, colour **0xFFFFFF alpha 200**; flip mode: facing right: variant even 0, odd 1 (vertical); facing left: even 2, odd 3; **vx = 640 f** (`0x821df6f0`), vy 0; hit on; **SE 0x1d** | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x68 update | `0x8258e1f0` | t += dt; while t < **0.1 s** (`0x821037d8`): k = clamp(10 t, 0, 1), y-scale = lerp(start, 0.3, k), alpha = (1 - k) x 255; at 0.1 s: alpha 0 -> removed next update | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x78 box | `0x8258e378` | while t < **0.09 s** (`0x821dfc2c`), two attack regions, v = y-scale x (-1 when the sprite has the vertical flip, else 1): **A** x from pos + 72 f to pos + 38 f, y +-25 v; **B** x from pos + 38 f to pos + 8 f, y from -38 v to -18 v (`0x821cbad0`, `0x821c21ac`, `0x821bd494`, `0x821c0970`, `0x821dfa64`, `0x821c0328`); room checked; power `+0x110`, re-hit `+0x114`, flags `+0xb0` | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
No tile / guard / enemy reaction slots (shared stubs): it passes through walls and enemies.

So: a crescent slash (P_ARSW01) that starts 24 px behind the cast point, flies forward at 640 px/s (64 px in its 0.1 s life), flattens from full (or 0.6) height to 0.3 and fades out; it hits for 0.09 s with a 34 x 50 block (72..38 px ahead, scaled by the height) plus the upper tip block. Odd variants are drawn flipped vertically (the tip block flips with it).

Hit flags: category 10 (weapon row): element `rec+8`, knock `rec+0x0c`; damage = weapon ATK (`0x824519c8`), re-hit `rec+0x28` (shared builder).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing: it flies on (`0x82534be0` -> `+0x94` blr). Godot: CC-AL-3; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (vtable dumped from the image).
- [x] 2. Costs and gates: cast row 0x22, cooldown 0.1 s (sword-alucard.md).
- [x] 3. Cast state: sword-alucard.md (0x7d / 0x84, no recovery; air: no body anim).
- [x] 4. Spawn: cast + (-24 f, 0); variant = `obj+0x280` (accepted attack requests) & 3.
- [x] 5. Object state machine: 640 px/s, 0.1 s life, y-scale lerp to 0.3, alpha fade.
- [x] 6. Boxes: two regions for 0.09 s, scaled and flipped with the sprite; passes through; attack region (breaks bit-8 shots).
- [x] 7. Damage: weapon ATK, re-hit rec+0x28.
- [x] 8. Effects and draw: P_ARSW01 static frame 0 (held, no anim), layer 5, alpha 200 start, flip by variant.
- [x] 9. Sounds: SE 0x1d at activation.
- [x] 10. Edge cases: does not follow the owner; variant = accepted-attack count & 3 (read 2026-11-16).
- [x] 11. Docs: FACTS row 2026-11-16.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: render `godot/tests/tools/alucard_attacks_render.gd` (kit-built Alucard, both facings, snapshots, leftover nodes after 6 s = 0, PNGs looked at) + `godot/tests/characters/alucard_attacks_free_test.gd` (cast from the kit: ends by itself, and with the player removed mid-flight nothing is left in the world). Fixed a draw bug first (P_ARSW01 anim table missing, see heavens-sword.md; frame 0 = the crescent: the static-frame loader `0x82483918`, CONFIRMED 2026-11-19 (init row)). The blade lives 0.1 s and is a dark crescent fading from 0.8 alpha, so it is hard to see in a PNG: the test checks that its sprite has a texture, all four variants are cast.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. No INFERRED / INFERRED / GAP entries. `AlucardVorpalBlade` ships the static-frame slash, four flip/scale variants, fading flight and two timed attack regions. `AlucardAttack` supplies the accepted-request variant.
  - [x] b. **CLEAN.** `Wp_SonicBlade` (`vtables.tsv:192862`, 8 own slots including both destructors) is the matching EBOOT shape. `Initialize` adds a static pattern, `Draw` is 456 B like `Wp_Hayawaza::Draw` (the two Xenon classes share `0x8258de98`), `PostInitLoading` plays the activation sound, and `UpdateParallel` and `SetAttackCollision` line up with Xenon `0x8258e1f0` and `0x8258e378`. `AlucardVorpalBlade._ready`, `_update` and `hit_rects` cover the launch, fade and collision roles. The class shows no separate child or contact override.
  - [x] c. EBOOT lists this variant-based slash under `Wp_SonicBlade`. Its `Create` takes a direction plus unsigned variant argument at `0x00689c24`.
  - [x] d. No inferred item to settle. The accepted-request counter and the variant-specific scale and box parameters already have Xenon evidence.

## Sonnet fix list
1. [x] **VB-B1** (built 2026-11-16) new `AlucardVorpalBlade` for cast row 0x22: values above; P_ARSW01.OPD must be in the converted Alucard weapon sprites (check `godot/assets` for ar/P_ARSW01; add to `tools/rebuild_assets.mjs` if missing).
2. [x] **VB-V1** (variant = AlucardAttack accepted requests & 3 built; B spell requests counted since VB-V2) variant = (number of attack requests the character has accepted) & 3, read when the cast is pushed; variants 0 / 3 full height, 1 / 2 at 0.6, odd ones flipped vertically.
3. [x] **VB-V2** (built 2026-11-27: `AlucardSpells._count_request()` after the MP is paid, so the air push, ground cast and crouched drop all count; `alucard_spells_test` VB-V2 checks; not seen in play) (read 2026-11-27, Opus, CONFIRMED: dllAlucard RequestAttack `0x83017278` = `+0x280` += 1 on accept; host B request `0x82450c88` calls vt+0x1c0(kind 2..5, row, ...) and pays the MP only after it returns 1; the art path is RequestAction vt+0x164 `0x830186f8` (stores `+0x160..+0x17c` only)): in `AlucardSpells._request` add 1 to `AlucardAttack.accepted` (the same counter X / Y uses) on **every** accepted path: the air push, the ground `_begin` and the crouched-without-room drop (`cast_dropped`: the DLL accepted and counted before the state Enter dropped it). Not on the refusals (slot cooldown, air rule, MP short, empty slot). `WeaponArts` (state 0x27) does **not** add. Godot's `BUILT_SPELLS` refusal is a stand-in for unbuilt spells and does not count. Test: from a fresh Alucard, X (count 1), B spell accepted (2), X (3): the blade of the second X has variant 3 (full height, flipped); without the B it would be 2; an accepted art between two presses leaves the count unchanged.
3. [x] **AR-F1** (built 2026-11-19, `alucard_fx_test`) (2026-11-19, exe `0x82483918` -> sprite wrapper vtable `0x821e1330`, draw `0x8225ba80` -> `0x823d2648(inst, frame)`): `AlucardArPart.start(n)` treats `n` as a **frame index always** (drop the anim-steps path and the "no anim table" fallback; one frame held for the object's life, boxes = that frame's boxes). Vorpal Blade frame 0, Heaven's Sword + `AlucardSwordGhost` frame 5. Comment in `alucard_ar_part.gd` -> CONFIRMED. Test: the shown texture is frame 0 / 5 and does not change over the life.

## Draw values (corrected 2026-12-25, CONFIRMED; `alucard_cast_look_test`)
Start `0x8258dfa0`: layer 5, **additive** (part vt+0xb8(1)), colour `0xffffffc8` (alpha 200), x scale 1, y scale `+0x180`; update `0x8258e1f0`: alpha 255 (1 - 10 t). The frame pivot (32, 31) lies on the object point: picture 11..75 x -39..25 (the exe's boxes 8..72 x -38..25), and the y scale acts about that point. Godot had it opaque, 32 px too far ahead, 31 px too low and squashed toward its top edge.
