# Nitesco (Shanoa glyph)

Kind: glyph. Used by: [Shanoa](../../characters/shanoa.md).
Migrated 2026-11-01 from `docs/SHANOA.md`: facts copied verbatim, tags kept.

## Facts (verbatim)
- **Nitesco** (CONFIRMED structure; tip read in pass 3 / 4, offset CONFIRMED): the beam tracks the caster every tick (position = body centre + offset `[0x464]`, **offset value = (33 dir, -15)**, passed by the factory wrapper `0x824893a8`, CONFIRMED, see the routines row "factory case 3, id 3"; the old (30 dir, -10) guess was wrong, NI-O1). Length `len = 60 + 7.5 x type` (type = level - 1; 100 for a non-player owner, owner flag bit 1). Per tick: scan for a wall one pixel at a time up to `len + 42` (**from 18 px behind the origin**, pass 4); target
  `e = (len - 42.7) / 42.7` (unblocked) or `(wall - 42.7) / 42.7` (blocked), reach `r` grows by `5 % x e` per update up to `e` (snaps down). **Box** (**every update**: the old gate "h >= 0.2" was wrong, pass 4):
  from **8 px behind** the cast point to `23 + 42 r + (30 if unblocked)` px (**70 px ahead at level 1, 129 at level 9**, plus 8 behind), height `+-8 h`, where `h` adds `t^2` per update while `t <= 1 s` (reaches 1 after 22 f) and falls at 3 /s after
  1 s. Alpha falls 800 /s after 1 s, the object ends at 0 (about **1.3 s** in all). Re-hit **30 f** (0.5 s, three hits on a standing target), **pierces** (no after-hit response).

## Routines table (checklist step 1, Opus 2026-11-15)
| Routine | Address | Role | Status | Godot |
|---|---|---|---|---|
| factory case 3, id 3 | `0x824893a8` -> `0x8250c098` (read 2026-11-15) | passes the beam offset **(33 x dir, -15)** (`0x821df930` 33 x the facing sign, `0x821f9350` -15) as the ctor's 5th argument, stored at `+0x464 / +0x468` | Godot uses (30 dir, -10) (NI-O1) | `ShanoaGlyphShot` Nitesco |
| ctor / init / state / box | `0x8250c130` / `0x8250c350` / `0x8250c730` / `0x8250daa0` | beam tracking the caster body centre + that offset, length / reach / height ramps, 1.3 s | FAITHFUL | same |

Common glyph rules (characters/shanoa.md 3 / 3a, read 2026-11-15): factory case 3 `0x824893a8`, cast point body centre + (30 dir, -10) (Nitesco: its own offset, below); damage `0x82533878(3, id)` = `o1c + (o1e - o1c) x 0.125 x (level - 1)` + INT term; re-hit `o28` frames; MP `o24` at the press; push at the Enter (anim 0x49 stand 38 t, 0x4b air 36 t); voice `vt+0x45c(6, row)` = `VX_SHA_WAZA13..16` (rows 0..3) with the 30 % roll; use counter (kind 9): each enemy touch adds max(1, int(F0 x int(1 + Master Rings))) points (the shared subweapon rule, FACTS); hit flags from the builder (category 3: element o0c, knock o08). **Nitesco (row 3)**: o0c 72 = bits 3 + 6 -> 0x100 | 0x800, o08 +150: **0x80000902**.

## Exe read, pass 4 (Opus 2026-11-20; scan, squeeze, box gate, contact cut; CONFIRMED from the decompile of `0x8250c730` / `0x8250d890` / `0x8250daa0` / `0x8250df58` + the listing, constants from the patched exe image)
**Shanoa's Nitesco and Charlotte's Piercing Beam are one object**: both go through the wrapper `0x8250c098` -> ctor `0x8250c130` (vtable `0x821ee0c0`); only the offset (Nitesco (33 d, -15), Charlotte (30 d, -5)) and the variant (3 = glyph use counter, 2 = none) differ. Every pass-3 record of [piercing-beam.md](../spell/piercing-beam.md) "Exe read, pass 3" (body thirds, 3 flashes, tip sparkle) holds for Nitesco unchanged. This pass corrects five details of the shared object (they hold for both):
- **Wall scan start (CORRECTS "scan from the cast point")**: state 1 sets the scan start `+0x454` = origin x **- 18 x d** (`0x821035d8` = 18, d = +1 / -1 from the part mirror flag vt+0x74 == 2) and `+0x458` = origin y; it walks i = 0 .. int(int(len) + 1 + W / 3) (W = the width of p_ram0b frame 1 from `0x823d7260(sprite, 1, &w, &h)` = 128, W / 3 = 42.67 via `0x821df680` = 1/3), probe x = start + i d, y = origin y + `+0x460` (0), with `0x823c2720` (< 0 = wall, facing right) / `0x823c2468` (> 0 = wall, facing left); `+0x45c` = i d at the first wall pixel (the last i when none). So the wall distance **D = |`+0x45c`| is counted from 18 px behind the origin**. Blocked when D < len + W / 3 - 1 (`0x82102fdc` = 1): target `+0x4a4` = 2 (D - W / 3) / (W - W / 3) = **(D - 42.67) / 42.67** while D > W / 3, else 0; unblocked: (len - 42.67) / 42.67 (as before). Result: a blocked beam's box ends at 23 + D - 42.67 = (wall - origin) - 1.67 px, i.e. at the wall (the old reading measured from the origin and stopped 18 px short).
- **Start-cap squeeze `+0x4b8` (settles the INFERRED k)**: written only in the blocked branch with D <= W / 3: **k = max(0, 1 + (D - W / 3) x (1 / 30))** (`0x821df820` = 0.0333333 = 1/30); the draw slot `0x8250d890` then sets quad 0's right edge = its left edge + **42 k** (`0x821c4744` = 42; mirrored toward -x). So the start cap shrinks from 42 px (wall at D = 42.67, i.e. 24.67 px ahead of the origin) to nothing at D <= 12.67 (wall 5.33 px behind the origin or closer). Not "wall / third".
- **Box gate (CORRECTS "box while h >= 0.2")**: the region slot `0x8250daa0` tests the **alpha byte of part 0's own colour** (vt+0x90 = `0x8223f9d8`, returns sprite `+0x38`) against 51 (`0x821dfc44`). Part 0 (the beam body) keeps the part ctor's colour 0xffffffff (`0x8223f810` writes `+0x38` = -1; the Nitesco code calls vt+0x8c only on the flash / streak parts), so the gate is always open: **the box exists on every update of the beam's life**, height +-8 h (h = `+0x4ac`, 0 at the start, += t^2 per update) and is never switched off by h. The beam's visible fade is a different colour: the **object colour word `+0x470`** (ctor: 0xffffffff), whose alpha byte `+0x473` falls 800 / s after 1 s (`0x821d64c4`) and ends the object at 0; it is passed to the body packet `0x823d46c8` as the vertex colour (listing `0x8250d8dc` / `0x8250d91c`). So the body alpha = `+0x473` / 255 only, and h only scales the body in y (vt+0x58).
- **Box x extent (CORRECTS "from the cast point")**: the region runs from **origin - 8 d** (`0x821c0328` = 8, the same constant as the half-height unit) to origin + d (23 + 42 r + 30 u) (`0x821037a8` 23, `0x821c4744` 42, `0x821bfa84` 30; r = `+0x4a8`, u = `+0x4b0`), y +-8 h: **78 px long at level 1** (8 behind + 70 ahead), 137 at level 9.
- **Contact cut** (after-hit slot `0x8250df58`, a region with flag 8 or 0x10): `+0x45c` = (contact x - origin x) + 30 d (contact = `0x823c70a8`, the point between the two region centres weighted by their sizes, as in bound-spells.md), `+0x4b5` = 1 (no scan for 0.1 s, `0x821037d8`), and the **current reach** `+0x4a8` = |contact x - origin x| / len (not the target). The next updates recompute target / blocked / k from D = |`+0x45c`| with the rules above (the after-hit's value is not relative to the scan start: an exe inconsistency, replicated), and r follows its usual rule (r < target: r += 0.05 x target, else r = target).
- **Tip sparkle timer**: `+0x490` += dt on every state-1 update; when it is >= 0.05 and the beam is blocked (`+0x4b4`), one sparkle (0.05 subtracted once, so at most one per update) at **origin + (`+0x45c` - 20 d, `+0x460`)**: for a scanned wall that is 2 px before the wall pixel, for a contact cut 10 px past the contact point. The timer keeps running while unblocked, so the first sparkle comes on the first blocked update. No h / alpha gate.
- **Box / life numbers**: the region also runs in state 0 (h = 0, zero height); the object ends when the alpha byte reaches 0 = 1 + 255 / 800 = **1.32 s**, h then 1 - 3 x 0.32 = 0.04 (h falls 3 / s after 1 s, `0x821be748`).

Fix items (Godot target `godot/characters/shanoa/attacks/shanoa_glyph_shot.gd` Nitesco, used by `CharlottePiercingBeam` too): **NI-W1** scan start, **NI-K1** squeeze, **NI-G1** box every update, **NI-B1** box from 8 px behind, **NI-A1** body alpha, **NI-C1** contact cut, **NI-S1** sparkle timer / point (characters/shanoa.md "Sonnet fix list (attacks, 2026-11-20)").

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (`0x8250df58`: the beam stop is message 1 only); no use-counter point. Godot: CC-SH-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-15).
- [x] 2. Costs and gates: MP 15; built.
- [x] 3. Cast state: as the other glyphs; built.
- [x] 4. Spawn: body centre + (33 dir, -15) every tick (CONFIRMED 2026-11-15); NI-O1 built 2026-11-16.
- [x] 5. Object state machine: length 60 + 7.5 type, wall scan, reach / height ramps, fade; built. Pass 4 (2026-11-20): the scan starts 18 px behind the origin and the contact cut recomputes the target from D (read whole); Built 2026-11-20 (NI-W1, NI-C1).
- [x] 6. Boxes: pierces and breaks bit-8 shots; flags 0x80000902 (SH-F1 built); pass 4 (2026-11-20): box on every update (part 0 alpha stays 255), from 8 px behind the origin; read whole; Built 2026-11-20 (NI-G1, NI-B1).
- [x] 7. Damage: formula, re-hit 30 f; built.
- [x] 8. Effects and draw: body thirds, 3 flashes (ram0b frame 2), 20 streaks (ram0b frame 0), tip sparkle (p_com00 171) read 2026-11-19 (piercing-beam.md pass 3) and built (PB-5..7); pass 4: squeeze k = max(0, 1 + (D - 42.67) / 30), body alpha = the object colour byte only; everything read; Built 2026-11-20 (NI-K1, NI-A1, NI-S1; contact point = box centres weighted by half diagonals = `0x823c70a8` exactly (rect half diagonal, circle radius; CONFIRMED 2026-11-21, bound-spells.md)).
- [x] 9. Sounds: SE 0xcf at the start; voice WAZA16 (SH-V1).
- [x] 10. Edge cases: follows the caster; co-op per owner.
- [x] 11. Docs: FACTS line 2026-11-15.
- [x] 12. Render + test: **done 2026-11-20 (SH-R1)**: `godot/tests/tools/shanoa_glyph_render.gd -- <prefix> nitesco` (Nitesco open and blocked by a wall 11 px ahead (squeezed start cap, tip sparkles) at 0.4 / 1.0 / 1.2 s) looked at (both facings, two variants); `godot/tests/characters/shanoa_glyph_free_test.gd` casts at level 1 and 9, removes the owner 0.15 s in and checks that no node of the cast is left within its exe life (and none after 11 s).
- [ ] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [ ] a. INFERRED / INFERRED items here listed, each with what we shipped
  - [ ] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
  - [ ] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
  - [ ] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason

## Sonnet fix list (Nitesco)
Pass 4 (2026-11-20) items NI-W1 / NI-K1 / NI-G1 / NI-B1 / NI-A1 / NI-C1 / NI-S1: characters/shanoa.md "Sonnet fix list (attacks, 2026-11-20)" (shared object: the fix applies to Charlotte's Piercing Beam too).
1. [x] **NI-O1** beam origin = body centre + (33 x dir, -15).
2. [x] SH-F1 flags 0x80000902; SH-V1 voice.
