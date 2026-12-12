# Indra's Light thunder arc (weapon row 0x1d)

Kind: cast-object. Used by: [Alucard](../../characters/alucard.md) (beam row: pushed on top of the normal swing through `0x83012070` -> `0x8301cc38(row, category 1)` -> host factory case 10 `0x8248a0e0`). Created 2026-11-15 (Opus RE pass, written up from the reading notes in M2/22 plus a re-read of the ctor); cast pose / cooldown in [weapon-type/sword-alucard.md](../weapon-type/sword-alucard.md) "Cast rows".

## Routines table (Opus 2026-11-15)
Object `0x82583438` (base `0x82534a18(.., category 10, id 0x1d, 0xc, 0)`), vtable `0x821f3120`, dtor `0x825838a8`.
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x82583438` | object flag `+0x08 |= 0x20`; position = cast point + (15 f, -15) (`0x821c4528` 15, `0x821f9350` -15; when the owner is crouching (DLL vt+0x28c posture == 1, `obj+0x134`) the x offset is **5** (`0x821d8700`)); `+0x174` = 1 when param_4 != 0 (then the sign source is `0x821030c8`, else `0x82102fdc`); arc angle `+0x190` = **0, or pi/4 (`0x829023cc`) when the owner's weapon offset (DLL vt+0x3e0) is non-zero** (Alucard's vt+0x3e0 `0x830118d0`, read 2026-11-27: the second output is max(held y, 0) only while the posture (vt+0x28c) is 1 = crouch with left / right held, weapon type != 10 and row not 0xe / 0x73 / 0x4b, else 0; the first is held x or the facing, never 0; the ctor tests both != 0, so **pi/4 = a swing pressed crouching with down + left / right held**; held x / y are latched at the press `0x82451610`; AL-I-4) (same rule as [Laevatain](laevatain.md)) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x60 activation | `0x82583900` | hit on (`+0xc0 = 1`), vt+0x20(0) on its sprite part, **SE 0x81** at the position (`0x82250ad8`): the sound plays at the spawn | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| update | `0x82583988` | first update only: arc end = position + (48 cos a x f, 48 sin a) (`0x821c0324` 48; cos via sin(a + pi/2)); start point `+0x180/+0x184` = position + (rand(-3, 3), rand(-3, 3)), end `+0x188/+0x18c` = end + (rand(-3, 3), rand(-3, 3)) (`0x825c0958`, `0x821bd5b0` / `0x821be748`); spawns the **Thunder-Demon arc effect `0x82362e08`** (the soul's own class, [soul/thunder-demon.md](../soul/thunder-demon.md)) from start to end: layer 5, segment step **16** (`0x8235e890`), 0.1 s active then 0.5 s fade (see “Arc visibility”). Each weapon update: life `+0x170` += dt, at **0.5 s** (`0x82103838`) state 1 -> next update removed; sweep timer `+0x194` += dt, wraps to 0 past **0.2 s** (`0x82103d38`). The endpoints are fixed at the first update: it does not follow the owner | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x78 box | `0x82583d70` | while state 0: t = clamp(`+0x194` x **5**, 0, 1); box centre = lerp(start, end, t); one **12 x 12** box (+-6, `0x821f8960`); room checked (`0x823c3150`); power `+0x110`, re-hit `+0x114`, flags `+0xb0` (`0x823c4c40`): so the box runs start -> end once per 0.2 s, **2.5 sweeps** in the 0.5 s life | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |

Hit flags: category 10 (weapon row): element `rec+8`, knock `rec+0x0c`; damage = weapon ATK (`0x824519c8`), re-hit = `rec+0x28` byte 0 (shared builder, same as [katana-wave.md](katana-wave.md)).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing: it flies on (`0x82534be0` -> `+0x94` blr). Godot: CC-AL-3; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Arc visibility (2026-12-12, CONFIRMED)

- The attack and arc run independent clocks. Xenon `Wp_Indra::UpdateParallel` (`0x82583988`, slot 26) constructs one `Effect::TwoPointsThunder` at `0x82583c60`. Stores at `0x82583c78..0x82583cd8` enable the active timer and fade (`+0x90` and `+0x88`), set `+0x98` = **0.1 s** (`0x821037d8`), `+0x8c` = **0.5 s** (`0x82103838`), `+0x74` = 0 drift, and clear `+0xa4` (repick frames) and `+0xa5` (rebuild points). Segment spacing = 16 (`0x821bdd38`). The ready hook `0x823638c8` builds the curve and forces the first frame selection once. The initial jitter remains fixed.
- `0x82363918` advances `+0x94` until **t > 0.1**. It then resets t to zero and sets state `+0xb4 = 1`. Fade fraction `+0x80` = t / 0.5 during state 1, removed at t ≥ 0.5. The weapon sweep itself still lasts 0.5 s. `0x82363a40` draws the white core and blue glow with alpha `int(255 × (1 − f))` and `int(153 × (1 − f))`. The core y scale is `0.7 + 0.2 f`, the glow `1.4 + 0.2 f`. `+0x78` and `+0x7c` hold the core endpoints **0.7 and 0.9**. The first is float `0x3f333333` at `0x82103bc8`, the second `0x821bd4a8`. The sprite uses additive blending (`0x82583ce0`).
- PS3 EBOOT slot 27 `0x00685650` calls the named ctor at `0x00685950`. The effect has a different layout. PS3 `onUpdate` (slot 5, `0x00173fcc`) compares elapsed `+0x90` against `+0x94`, resets it on entering state 1 and divides by `+0x88` for fade (`0x001740ec..0x00174120`, `0x001741e4..0x00174204`). `drawOpd` (slot 17, `0x0016c9a0`) uses `+0x74 / +0x78` for scale and `+0x7c` for fade. The matching Xenon slots are 3 and 15. The PS3 listings complete the vector paths truncated in Ghidra.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (all routines read 2026-11-15).
- [x] 2. Costs and gates: beam row 0x1d (pushed on top of the normal swing, no own cooldown).
- [x] 3. Cast state: sword-alucard.md.
- [x] 4. Spawn: cast + (15 f, -15); angle 0 or pi/4.
- [x] 5. Object state machine: endpoints fixed at the first update (+-3 px jitter each), 0.5 s life, sweep timer wraps at 0.2 s.
- [x] 6. Boxes: 12 x 12 at lerp(start, end, clamp(5 t, 0, 1)); attack region (breaks bit-8 shots like the other cast objects).
- [x] 7. Damage: weapon ATK, re-hit rec+0x28.
- [x] 8. Effects and draw: Thunder-Demon arc class `0x82362e08`, 48 px, segment step 16, layer 5, endpoints jittered +-3. See PS3-indras-light-1.
- [x] 9. Sounds: SE 0x81 at the activation `0x82583900` (vtable slot +0x60, i.e. at the spawn).
- [x] 10. Edge cases: does not follow the owner after the first update; removed at 0.5 s whatever happens to the owner.
- [x] 11. Docs: FACTS row 2026-11-15.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: render `godot/tests/tools/alucard_attacks_render.gd` (kit-built Alucard, both facings, snapshots, leftover nodes after 6 s = 0, PNGs looked at) + `godot/tests/characters/alucard_attacks_free_test.gd` (cast from the kit: ends by itself, and with the player removed mid-flight nothing is left in the world). Rendered: the blue arc line ahead of the hand.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. At audit time `alucard_indras_light.gd` mapped the 0.5 s value to arc life (INFERRED) and retained the shared effect defaults for animation, fade and y scale.
  - [x] b. `Wp_Indra` matches the sound, fixed endpoints, four jitter draws, one `Effect::TwoPointsThunder` and moving hit box. `UpdateParallel` and `onUpdate` show the arc settings differ from the shipped defaults (PS3-indras-light-1).
  - [x] c. EBOOT names `Effect::TwoPointsThunder` and its own update, ready and OPD draw hooks (`vtables.tsv:186473`, 5 own slots including both destructors). `Wp_Indra::UpdateParallel` constructs it directly.
  - [x] d. CONFIRMED in “Arc visibility”. The 0.5 s effect value is the fade duration. The active timer is 0.1 s and `+0x78` is the starting core y scale.

## Sonnet fix list
1. [x] **IL-B1** (built 2026-11-16; arc settings corrected by PS3-indras-light-1, pi/4 = down held: wrong, read 2026-11-27, crouch + down + left / right: AL-I-4) new `AlucardIndrasLight` for beam row 0x1d: spawn at cast + (15 f, -15), reuse the Thunder-Demon soul arc (48 px) at angle 0 or pi/4 (weapon offset non-zero), endpoints jittered rand(-3, 3) each and fixed at spawn, 12 x 12 box at lerp(start, end, clamp(5 x (t mod 0.2), 0, 1)), 0.5 s life, SE 0x81, weapon damage / flags; x offset 5 instead of 15 when crouching (owner posture vt+0x28c == 1).
2. [x] **PS3-indras-light-1** (godot 75888a1, AlucardIndrasLight.make_arc sets the Wp_Indra arc values per instance (alucard_cast_test)) Set `seg = 16`, `drift = 0`, `repick = rebuild = false`, `life = 0.1`, `fade = 0.5`, `y78 = 0.7` and `y7c = 0.9` before the initial build or rebuild once with these settings. Test spacing, stable points and frames, fade, cleanup and the independent 0.5 s attack window. Preserve the shared arc defaults for other callers.
