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
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - None: no INFERRED, INFERRED, GAP or by-eye tag in the doc, and no hedged reading found (spawn offsets are MEASURED)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **RESOLVED 2026-12-12 (Opus, Xenon read of the container 0x82547228 + shared summon-spirit.md): agrees; the only fix is the inherited ripple centre PS3-summon-1.** Agrees at name level (INFERRED): the four spirits ARE `CShot_SummonSpirit` objects (`CShot_TetraSpirit::Initialize` 0x73bcb8, 428 B, constructs `CShot_SummonSpirit`; `Preload` chains `CShot_SummonSpirit::Preload`); UpdateParallel (404 B) = `GetObject` x4 + `IsValidHandle` x4 (ends when all four are gone) = container `0x82547150` / `0x82547228`; UpdateSerial 52 B empty and no own `SetAttackCollision` / `OnHit*` (the container has no box, as the doc); own overrides = 5 (dtor, Initialize, UpdateSerial, UpdateParallel, +dtor). **ANSWERED 2026-12-12 (Opus, Xenon `0x82547228`):** (1) the four offsets ARE fixed constants in the spawn routine `0x82547228`: it reads eight `.rodata` floats as the 4 (x, y) pairs — x = 0x821ec8d8/821d49a4/821bfa84/821c3000 = **-60 / -30 / 30 / 60**, y = 0x821c4444/82103b00/82103b00/821c4444 = **-50 / 10 / 10 / -50** (the shared constants confirm the -50/-50 and 10/10 symmetry; values read from the PE). Each spirit is built by `Function_82547580` (= `CShot_SummonSpirit`) with its offset point. (2) the container plays the SE on only the first spirit by setting the spirit's silent flag **`+0x180 = 1` for iterations 1-3** (`if ((v != 0) && (v != 0)) *(v + 0x180) = 1`), and `+0x180` gates SE 0x183 in `PostInitLoading` — so **only spirit 0 plays 0x183**. The ripple is NOT gated by `+0x180`, so **every spirit gets its own `CEffect_CircleWave`** (summon-spirit.md: exactly one per spirit). Our build (first-spirit `silent=false`, one ripple each) **AGREES**. Only mismatch: the inherited ripple centre (fix **PS3-summon-1**, each spirit's spawn point = offset + (0, -60)).
  - [x] c. more from the demo: name `CShot_TetraSpirit` and the confirmation that the four spirits reuse `CShot_SummonSpirit` (Initialize constructs it; Preload chains it); same `CEffect_Spirit` / `CEffect_CircleWave` names as summon-spirit.md. No shader / data of its own.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason. **2026-12-12:** the four offsets are CONFIRMED as fixed `.rodata` constants in `0x82547228` (values match the MEASURED Xenia set exactly); the first-only SE 0x183 rule is CONFIRMED (container sets `+0x180` on spirits 1-3); FACTS line 48 already states the offsets (no change needed). No INFERRED item remains open for Tetra. **Parent box 13 ticked 2026-12-12: the inherited fix PS3-summon-1 is BUILT (godot 7faf67f); Tetra builds its four spirits through the same `AlucardSpirit.setup_spell` / `_start_ripple` (`alucard_spells.gd` line 195), so each spirit's ripple is at its spawn point (cast offset + (0, -60)); no separate Tetra code.**

## Also from `docs/roadmap/M2/06-Alucard.md` checklist: Alucard (migrated 2026-11-01, verbatim)
## Facts (verbatim)
- [x] Tetra Spirit (id 3), Hellfire tap = three flames, hold = Dark Inferno (Dracula soul object) built 2026-10-25 (test `alucard_spells_test`)
- [x] Spells in the air (2026-10-25): only Summon / Tetra Spirit, no pose, 1 s slot cooldown (vt+0x46c 0x83011a28)

