# Weapon art row 0x12: Masamune group slash burst

Kind: art (weapon art). Used by: [Soma](../../characters/soma.md) (Muramasa, Yasutsuna, Osafune, Kunitsuna, Masamune, weaponset 6..10 and the DLC +1 copies) and [Alucard](../../characters/alucard.md) (Muramasa, Yasutsuna, Osafune, Masamune). Shared rules: [README.md](README.md). RE 2026-11-18 (Opus). CONFIRMED unless tagged.

## Routines table
| Routine | Address | Role | Status | Godot |
|---|---|---|---|---|
| Soma 0x25 Enter (row 0x12) | `0x830a33f0` | anim **0x9d** (OPD 62, 30 t), recovery **0xa1**; mode 1 (katana shown, no damage), phase slot 0; push (0x12, 9, item id `obj+0x170`, 1) at the Enter | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| Alucard 0x27 Enter (row 0x12) | `0x830150c8` case 0xc | anim **0x79** (OPD 47, 27 t), recovery **0x7d** (OPD 48, 30 t); mode 1; push (item id, 1) at the Enter | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| ctor | `0x82571768` (416 B) | base(category 4, row 0x12); args (owner, pos, facing, colour id -> `+0x190`, layer byte); `+0x196` = 1 (so the colour id is never used: table colours); f; position = cast point (owner body-rect middle), offset to the owner point kept: follows the owner | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x08 load | `0x82573130` (shared with row 13 Great Sword group; leaf, listing read 2026-11-22) | four instructions: `+0x170` (phase timer) = 0.0 (`0x821030c4`), nothing else: no sprite is loaded (the slash effects load p_com00 themselves, `0x822334a8` path `0x821e0b7c` = `data/opd/common/p_com00.opd`) | READ | - |
| +0x68 update | `0x82571a88` | phase 0 for **0.5 s**: accumulator `+0x18c` += dt; every `0x821c2cb4` s (at most 5 per update) one **p_com00 effect** (`0x822334a8`, class `0x821f2400`, anim / frame **0x1f5**, layer 5) at pos + table[i % 5] (`0x821bfa5c` x f, `0x821bfa60`), palette row 148 + (i & 7) from `0x821bfa54[i & 7]` (u16 to effect `+0x58` and its sprite `+0x54`; the fixed row `+0x194` instead only while byte `+0x196` = 0, and the ctor sets it to 1), flip byte `+0x5a` = 2 when f < 0; its **sprite** fields `+0x30` / `+0x34` / `+0x38` (yaw / pitch / roll) get running sums (+= `0x821bfa48`, += f x `0x821bfa4c`, += f x `0x821bfa50`; sums `+0x180..+0x188` start at 0 in the ctor `0x82571768`, so the first slash already has 1.11 / 2.34 f / 4.32 f); t >= 0.5: phase 1 -> removed | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x78 box | `0x82571e88` | phase 0 and **t > 0.05**: one box **(-30, -30)..(30, 30)** around the position (60 x 60, through vt+0x74) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |

The interval, the five offsets, the colour table and the three running sums are read below.

## Values (read from the exe image 2026-11-18)
- Interval `0x821c2cb4` = **0.02 s** -> 25 slash sprites in the 0.5 s.
- Offsets table (x times f, y), index = sprite count % 5: **(4, 4), (4, -4), (-4, -4), (-4, 4), (0, 0)**.
- Palette rows `0x821bfa54`: **0x94..0x9b = rows 148..155** of p_com00's .col (index count & 7; written as the sprite's u16 palette row `+0x54`, read 2026-11-22: they are rows, not colours; the same kind of field as Laevatain's 0x9d, cast-object/laevatain.md).
- Running sums per sprite (written to the effect's sprite `+0x30` / `+0x34` / `+0x38`): **+1.11**, **+2.34 f**, **+4.32 f** radians: **3D Euler angles** (read 2026-11-22 pass 3, CONFIRMED): the sprite matrix `0x823d69e0` passes sprite `+0x28` / `+0x2c` (scale), `+0x30`, `+0x34`, `+0x38`, `+0x24` to `0x823d6bc8`, which builds the rotation with `0x8228e288` -> `0x8228e158` = XNA `CreateFromYawPitchRoll(+0x30, +0x34, +0x38)` (quaternion terms checked against XNA term by term: x = cy sp cr + sy cp sr, y = sy cp cr - cy sp sr, z = cy cp sr - sy sp cr, w = cy cp cr + sy sp sr with index 0 = yaw, 1 = pitch, 2 = roll), so **`+0x30` = yaw (about the vertical axis), `+0x34` = pitch (about the horizontal axis), `+0x38` = roll (in the screen plane, + = counter-clockwise, FACTS "Sprite angle handedness")**. Slash n (n = 1, 2, ...) spawns with yaw 1.11 n, pitch 2.34 n f, roll 4.32 n f: on the 2D layer the yaw and pitch fold the slash image (width x |cos| and height x |cos|, with the matching shear), so each slash shows as a differently foreshortened, turned crescent.
- **Slash effect class `0x821f2400`** (0x68 B; base `0x822334a8`, vtable `0x821e0e28`, then `0x821f2400`; read 2026-11-22 pass 3, CONFIRMED): sprite = p_com00, **static OPD frame 0x1f5** (effect `+0x60`, drawn by vt+0x3c `0x822337d8` -> `0x823d2648(sprite, frame, x, y, flip +0x5a, colour +0x54, 0)`: no anim clock), layer 5 (sprite `+0x78`), depth 0 (`0x8292f3c4`), scale 1, blend 0 (normal alpha, sprite `+0x8c` = 0), colour 0xffffffff with alpha byte `+0x57`. Update vt+0xc `0x82571f78` (after the base `0x82233740`): age `+0x64` += dt; **alpha = (1 - 5 age) x 255** (`0x821d8700` 5, `0x821ddf30` 255); at age >= **0.2 s** (`0x82103d38`) it returns 0 (removed); every frame **roll -= 15.708 dt** (5 pi rad/s, `0x821dfac0`) when the flip byte `+0x5a` is 0, **roll += 15.708 dt** (`0x821dfac4`) when it is set (f < 0), through vt+0x24 `0x822336f0` (sprite `+0x38`); yaw and pitch stay. Position = object position + (table x f, table y) at the spawn (vt+0x18), it does not follow the owner afterwards.

## Player attack checklist
- [x] 1. Routines table: above (shared load slot read 2026-11-22).
- [x] 2. Costs and gates: o2a 19 weapon in the pressed hand; Soma (row 0x12 allowed) and Alucard (6..0x18) gates; **15 MP**.
- [x] 3. Cast state: Soma 0x25 anim 0x9d + 0xa1; Alucard 0x27 anim 0x79 + 0x7d; katana shown without damage.
- [x] 4. Spawn: one object at the Enter on the owner point; follows the owner.
- [x] 5. Object state machine: 0.5 s burst of slash sprites, then removed.
- [x] 6. Boxes: 60 x 60 centred, 0.05..0.5 s; flags 0x80000002 | o0c 5 (bits 0, 2 -> 0x20 | 0x80); o08 +100 -> no 0x20000, knock 100; re-hit o26 **20 f** (0.334 s: up to 2 hits).
- [x] 7. Damage: weapon power x **60 %** per hit.
- [x] 8. Effects and draw (built 2026-11-22, AL-P3-5, `alucard_fix_p3_test`: `MasamuneArt.Slash`, `euler_basis`): **read 2026-11-22 pass 3 (CONFIRMED)**: slash class `0x821f2400` = static p_com00 frame 0x1f5, palette rows 148..155, yaw / pitch / roll sums (3D Euler, XNA order), spin 5 pi rad/s (sign by the flip), alpha 255 -> 0 and removal in 0.2 s, normal blend, layer 5; load slot `0x82573130` = timer reset only. 
- [x] 9. Sounds: none in the object (no `0x82250ad8` call); **the shown katana's weapon SE plays once at the hit-object spawn** when the hand row passes vt+0x41c (corrected pass 8 2026-11-23, `0x82450fa8` has no mode test; weapon-art-05-iai.md step 9; fix SO-P8-5).
- [x] 10. Edge cases: follows the owner; effects live on after the object (own life, class `0x821f2400`).
- [x] 11. Docs: FACTS row 2026-11-18.
- [x] 12. Test + render (Sonnet 2026-11-20): `weapon_arts_soma_test.gd` green; render `godot/tests/tools/weapon_arts_render.gd -- <prefix> Soma` (both facings, 0.05 / 0.25 / 0.5 / 0.8 s, leftover nodes after 5 s = 0, looked at: matches the doc, no new draw gap beyond step 8); free test `weapon_arts_soma_free_test.gd` (the art object frees itself with its owner gone, and the whole art through a real Soma removed 0.25 s in leaves nothing scripted 6 s later, both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: the one "INFERRED small turn" was read from the exe in pass 3 (2026-11-22, AL-P3-5, step 8); no INFERRED / INFERRED / GAP tag is open.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: action twin `SomaAction_WeaponSkill` (Soma) / `AlucardAction_WeaponSkill` (Soma / Alucard; vtable `Initialize`, `Update`, `onFinishAnime`), data twin `PLAYER::WeaponSkillSet` (see art/weapon-art-00-claimh-solais.md b); object (`0x82571768`, base category 4 row 0x12) = NO-TWIN-by-name: no PS3 class is named for a group slash burst (the `Shot_Wp*` / `Wp_*` names in the index are other weapons' objects; `Wp_Hayawaza` and `Shot_WpRush` exist but nothing ties them to this art, so they are not claimed). Alucard's twin is `AlucardAction_WeaponSkill` (vtable in `dllalucard.ppu.sprx`: `Initialize`, `Update`, `onFinishAnime`) = our Alucard state 0x27 case 0xc. Values (0.02 s interval, offsets table, p_com00 slash frame 0x1f5, 60 x 60 box) Xenon-CONFIRMED.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: the two action twins and the data twin. No object-class name; cast-object cross-ref: none (the p_com00 slash effect class `0x821f2400` is described in this doc).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item is open here. All values Xenon-CONFIRMED, FACTS.md unchanged; no INFERRED item left for the demo to settle.

## Sonnet fix list
1. **WA-18** `MasamuneArt`: 60 x 60 box 0.05..0.5 s on the owner point, slash sprites as above; Soma 0x25 row 0x12 (anim 0x9d + 0xa1) and Alucard 0x27 row 0x12 (anim 0x79 + 0x7d).

**BUILT 2026-11-18 (Sonnet, WA-18):** MasamuneArt (`masamune_art.gd`, shared by Soma and Alucard): 60 x 60 box 0.05..0.5 s, a p_com00 0x1f5 slash sprite every 0.02 s at the table offsets (palette bytes and the three angle sums not applied: draw class unread, INFERRED small turn; read 2026-11-22 pass 3 and built as AL-P3-5, step 8).
