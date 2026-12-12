# hadouken: the Pulse Blade pulse

Kind: cast-object. Used by: [Fuma](../../characters/fuma.md).
Migrated 2026-11-01 from `docs/FUMA.md`: facts copied verbatim, tags kept.

## Facts (verbatim)
- **`hadouken` = the Pulse Blade pulse** (no item row; weapon row 144). Parent init (`0x84a11aa0`, param < 0xff = the whip level): spawns `n = level + 1`
  (1..3) children (child param = index | n << 8, always > 0xff) and removes itself. Child (same function, else branch): spawn
  `x + dir x 16, y - 4`; **vx = dir x 239.76** (4 px/tick); **vy = index x -89.91** (child 0 flat, 1 and 2 rising at 1.5 / 3 px/tick); anim **OPD 34**
  (frames 57..59, 3 t each, loop; box -6,-14 9x28, frame 59 -6,-11 9x22); lives **0.46 s** (`0x84a11d80`), then hidden and removed. Damage:
  each child 1/3 of its parent's power (see 4).

## Routines table (Opus 2026-11-16)
DLL `dllshotFChadouken` (base 0x84a00000), class vtable `0x84a01d48`; host shell class `0x821ea188` built by `0x8248db90` from the 0x3c-byte spec.
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| +0x10 init | `0x84a11aa0` | parent (param < 0xff = level): pushes level + 1 children with spec {pos = parent pos, type 10, id 0x90, facing, param = index or n << 8, power = parent power x 1/3 (`0x84a01cf4`), flags = parent flags, **re-hit = 1/59.94 s** (`0x84a310a8`), depth = (u16 `+0x29a` x 0.001) x 2 + vt+0x1d4, layer 5}, then removes itself; child: x + 16 dir, y - 4, vx 239.76 dir, vy = index x -89.91, anim 0x22 (OPD 34) looping | FAITHFUL (count / speeds / anim), re-hit built (FU-R1, `fuma_shots_test`) | `FumaAttack.fire_pulses`, `FumaPulse.setup_fuma` |
| +0x24 update | `0x84a11d80` | life += dt; past **0.46 s** hit off + state 1 -> removed next update | FAITHFUL | `FumaPulse` |
| +0x38 / +0x40 / +0x44 / +0x48 | `0x84a11e38` (all four) | tile / guard region / its attack hit a body / it was hit -> hit off, state 1 (removed next update) | BUILT (FU-P1, `FumaPulse`: ends on tile, guard region, body, breakable shot) | - |
| host spec -> object | `0x8248db90` | spec +0x24 -> host `+0x110` power, **+0x2c -> `+0x114` re-hit** (the time the victim's hit list keeps this attacker, COMBAT.md), +0x34 > 0 -> depth `0x82486060`, +0x38 > 0 -> layer `0x82485f88` | CONFIRMED | - |
Spawn: the parent is built at the owner's body-rect middle (host `0x8246fb18`, see fuma.md section 4).

- **Candle contact (2026-11-23, CONFIRMED)**: the pulse **ends** (Belmont sweep, DLL vt+0x44). Godot: built (BS-I-1); [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: no cost; pushed 0.1 s into a Pulse Blade (row 144) kind-0 swing, level + 1 pulses (sword-fuma.md).
- [x] 3. Cast state: the sword swing states 0x17 / 0x18 / 0x19 (sword-fuma.md).
- [x] 4. Spawn: body-rect middle + (16 dir, -4).
- [x] 5. Object state machine: 239.76 px/s, vy -89.91 x index, 0.46 s; ends on the first hit / tile / guard region.
- [x] 6. Boxes: OPD 34 frame boxes; re-hit 1 frame (irrelevant: it ends on the first hit); flags = the parent's = category-10 builder `0x82533088` from row 144: 0x80000002 | 0x20 | 0x100 | 0x800 = **0x80000922, no 0x20000** (rec+0x0c 150 is positive; only a negative knock ORs it; 2026-11-16). Godot passes the sword's flags (with 0x20000): fix FU-F1 (fuma.md). Breakable enemy shots: their hurt bit 8 counts as a body contact (shell `vt+0x44`), so a pulse breaks one and ends there.
- [x] 7. Damage: 1/3 of the sword power per pulse.
- [x] 8. Effects and draw: anim 34 looping, depth just in front of the player, layer 5; part byte `+0x2a` = 1 = the sprite file comes from the DLC package mount (host part loader `0x8248ecec` prefixes the DLC path when DLL `vt+0x32c` is set; CONFIRMED 2026-11-16), no scale, no blend change.
- [x] 9. Sounds: none in the DLL.
- [x] 10. Edge cases: the children stay where spawned (no owner follow); owner removal does not end them.
- [x] 11. Docs: FACTS rows 2026-11-16.
- [x] 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed. Built 2026-11-16 (Sonnet): `godot/tests/characters/fuma_shots_test.gd` + render `godot/tests/tools/fuma_shots_render.gd`.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. No INFERRED / INFERRED / GAP entries. `FumaAttack.fire_pulses` emits level + 1 `FumaPulse` children. Each uses the 0.46 s timer and ends at contact. `fire_pulses` masks `0x20000` as required by FU-F1.
  - [x] b. **CLEAN.** `Shot_Dll_FChadouken` (`vtables.tsv:164156`, 14 own slots including both destructors) matches the Xenon DLL `0x84a01d48`. `Initialize` and `UpdateParallel` match the spawn and timer roles at `0x84a11aa0` and `0x84a11d80`. `OnHitObject`, `OnHitShild`, `OnHitVictim` and `OnDamage` each have 100 B symbols and match the four Xenon contact paths documented at `0x84a11e38`. `FumaPulse` and its `BelmontShot` base provide tile, guard and body contact paths including breakable shot contact.
  - [x] c. The module names its timer and removal helpers `updateDeadTimer` and `broken`. Its vtable starts with `ReleaseShot` before the two destructors. The DLL pairs were checked by method role.
  - [x] d. No inferred item to settle. The shared parent/child role and contact behaviour already have Xenon evidence.
