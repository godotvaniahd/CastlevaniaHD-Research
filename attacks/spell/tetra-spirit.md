# Tetra Spirit (Alucard dark magic id 3)

Kind: spell. Used by: [Alucard](../../characters/alucard.md).
Migrated 2026-11-01 from `docs/CHARACTERS.md` "Alucard weapon rows" / "Alucard spells" / code notes: facts copied verbatim, tags kept.

## Facts (verbatim)
- **Tetra Spirit** (id 3, global 1854, `0x82547150`, vtable `0x821f0228`; `0x82547228`): four Summon Spirit objects (`0x82547580`) at cast point + (-60,-50), (-30,10), (30,10), (60,-50) (`0x821ec8d8..`), damage of the Summon Spirit record (spirit ctor passes id 1), MP 30 (own row), only the first plays sound 0x183 (CONFIRMED).
- **Summon / Tetra Spirit MEASURED (Xenia logs `alu_spirit`, `alu_tetra`, 2026-10-29; +0x2c / +0x30 position, +0x44 / +0x48 velocity, +0x174 life)**: |v| = 120.0 every tick, start velocity (~120, -6..-19) facing right, life 2.0 s (119-120 ticks, type 0), spawn = cast point + (0, -60) (+ the Tetra offsets: spirits at x -60 / -30 / +30 / +60 from the centre, y -110 / -50); wander heading always up (vy < 0) and to either side (3 of 11 spirits went right, 8 left, all casts facing right): the random x sign and the -y sign of the code read are MEASURED. Matches the build. Spirit trail `0x821f0394` not caught (Questions for V).

- **Candle contact (2026-11-23, CONFIRMED)**: the four spirits react as Summon Spirit (fly on, drop the target); the container `0x821f0228` has no box. Godot: CC-AL-2; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: `0x82547150` (vtable `0x821f0228`, `0x82547228`) spawning four Summon Spirit objects `0x82547580` (summon-spirit.md); built.
- [x] 2. Costs and gates: MP 30 (own row); ground and air (air: no pose, 1 s slot cooldown vt+0x46c).
- [x] 3. Cast state: as Summon Spirit (spell pose; none in the air).
- [x] 4. Spawn: cast point + (-60, -50), (-30, 10), (30, 10), (60, -50) plus the spirit's own (0, -60); MEASURED match.
- [x] 5. Object state machine: each spirit as Summon Spirit (120 px/s homing, 2.0 s).
- [x] 6. Boxes: the Summon Spirit box per spirit; flies through enemies.
- [x] 7. Damage: the Summon Spirit record (the spirit ctor passes id 1).
- [x] 8. Effects and draw: spirit trail per spirit built; the start ripple per spirit built 2026-11-16 (summon-spirit.md AL-R1) (both parts built, `AlucardRipple`).
- [x] 9. Sounds: only the first spirit plays SE 0x183.
- [x] 10. Edge cases: as Summon Spirit.
- [x] 11. Docs: FACTS (2026-10-25 / 2026-10-29).
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: render `godot/tests/tools/alucard_attacks_render.gd` (kit-built Alucard, both facings, snapshots, leftover nodes after 6 s = 0, PNGs looked at) + `godot/tests/characters/alucard_attacks_free_test.gd` (cast from the kit: ends by itself, and with the player removed mid-flight nothing is left in the world). Rendered: four comets at the Tetra offsets.
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

## Also from `docs/roadmap/M2/06-Alucard.md` checklist: Alucard (migrated 2026-11-01, verbatim)
## Facts (verbatim)
- [x] Tetra Spirit (id 3), Hellfire tap = three flames, hold = Dark Inferno (Dracula soul object) built 2026-10-25 (test `alucard_spells_test`)
- [x] Spells in the air (2026-10-25): only Summon / Tetra Spirit, no pose, 1 s slot cooldown (vt+0x46c 0x83011a28)

