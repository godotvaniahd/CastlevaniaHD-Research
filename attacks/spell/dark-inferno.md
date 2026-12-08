# Dark Inferno (spell; Charlotte 19, Alucard)

Kind: spell. Used by: [Alucard](../../characters/alucard.md), [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 19 | **Dark Inferno** | 15 | 12/72 | 20 | `0x8248c500` -> `0x824beaf0` = Alucard's Dracula-soul object | **built** |

| attack | exe routines | Godot | status |
|---|---|---|---|
| 19 Dark Inferno | `0x8248c500` -> `0x824beaf0` | `AlucardDarkInferno` | F (Alucard checklist) |

## Routines table (Opus 2026-11-16; the 2026-10-25 reading is in the header of `godot/characters/alucard/attacks/alucard_dark_inferno.gd`)
Object `0x824beaf0` (the Dracula-soul object, host factory 0 id 3 through `0x8248c500`), class vtable `0x821eb540`.
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| spawn | `0x8248c500` | cast point + (+-25, 0) by facing; damage category 0 id 3 (soul formula with the Hellfire level), re-hit o2e 20 / 59.94 s, no MP of its own | FAITHFUL | `AlucardSpells` -> `AlucardDarkInferno.setup` |
| +0x68 update | `0x824bee18` | state 0 start anim + SE 0x161; 1 waits for its end, then the loop anim, speed 40 / accel 10, the **glow copy** (below), ten puff slots; 2 (3.0 s) accel += 5 per tick, speed up to 160; 3 fade: accel -= 5, `+0x188` alpha 1 -> 0 over 1 s, glow scale `+0x18c` -= dt; 4 removed (glow removed with it, `0x822329c8`) | FAITHFUL (glow built, DI-G1) | `AlucardDarkInferno._physics_process` |
| +0x6c block test | `0x824bf918` | tile collision at the position (`0x823c2230` = the stage's dynamic overlay byte layer only, zero-filled at load and written only by gimmicks: a plain grid wall reads 0; read 2026-11-27, AL-I-2) or a different room 40 px ahead along the unit velocity (`0x821f8910` 40) -> state 3, velocity 0 | DIFFERS: Godot tests the solid grid (`StageHit.point`), AL-I-2 | `AlucardDarkInferno` |
| +0x78 boxes | `0x824bf8f8` | **the shown anim's OPD frame boxes (`0x824844b8`) while the fade alpha `+0x188` >= 0.8** (`0x821c497c`): in every state including the start anim, off from 0.2 s into the fade | FAITHFUL since DI-B1 (built 2026-11-16; Godot had excluded state 0 and kept the boxes to the end) | `hit_rects` |
| puffs | object `0x82233840` | anim 2 `bom` (looped), polar offset rand(8, 16) px at rand(-pi, pi), layer 5; **life 0.7 s with alpha 1 -> 0** (`0x822338e0(0.7, fx, 1)`), velocity 0 and **acceleration (orb vx, -100)** (read 2026-11-27, "Puffs") | FAITHFUL (DI-P1 built 2026-11-27) | `DarkPuff` |
| glow (read 2026-11-16) | class `0x821eb500`, draw `0x822348e8`, scale setter `0x824bea60` | a 0x4c-byte draw entry created when the loop starts: it draws **the orb's own current anim again** (the sprite instance of part 0) at **scale 1.5** (`0x821c67c8`), depth -0.001 x object id (base global `0x8292a6e4`, which the orb's parts also take (`0x824bed98`): **25000**, read 2026-11-22 from the static initializer chain `0x82834854..0x82834914` = 5000 (`0x828ff630`) + 4 x 5000; above the players' 15000 + slot, FACTS "Draw order"), layer 5, flipped by the facing flag `+0x170`; during the copy the sprite's shader index `+0x5c` is forced to **5 = `dchd_opd_optcam`** and the render layer `+0x78` takes the entry's layer `+0x30` (ctor 3, then vt+0x38(5) -> **5**); at creation the orb's sprite gets optcam **amount `+0x4c` = 1.0** (`0x82102fdc`) and **power `+0x50` = 0.05** (`0x821bfa40`); the entry's blend byte `+0x48` = **0 = normal alpha** (the Bone Pillar fireball's copy uses 1 = additive), anim `+0x44` = 1, flip `+0x46` = `+0x170`, restart flag `+0x47` = 1 (read 2026-11-20, CONFIRMED, `0x824bee18` state 1). So the copy is not a coloured glow: with amount 1 every opaque texel of the 1.5x orb shows the **screen behind it** sampled at c + h q |sin q|^0.05 (q = (pixel - quad centre) / half size; |sin q|^0.05 is about 0.8..0.97, so the sample sits slightly toward the centre: a mild **magnifying heat-lens** in the orb's shape), drawn with normal alpha, no vertex colour (it does not fade with `+0x188`; it shrinks with `+0x18c` -= dt in state 3) | built (DI-G1, `alucard_cast_test`) | - |

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 19 (FACTS "Attack-info builder"): o0c 136, o08 -200 -> **0x80021102**, knock |o08| = 200 (0x20000: negative o08). Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (`0x821eb540`: base after-hit -> `vt+0x80` blr). Godot: CC-CH-4 / CC-AL-3; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: the Hellfire cast with B still held at 1/3 s; only the Hellfire MP 10 (header, CONFIRMED 2026-10-25).
- [x] 3. Cast state: the Hellfire stand state 0x17 (hellfire.md).
- [x] 4. Spawn: cast point + (+-25, 0).
- [x] 5. Object state machine: states 0..4 as above.
- [x] 6. Boxes: OPD frame boxes while alpha >= 0.8 (Godot differs: DI-B1).
- [x] 7. Damage: soul formula, category 0 id 3, Hellfire level.
- [x] 8. Effects and draw: puffs built; glow copy read whole 2026-11-20: optcam shader (index 5), amount 1.0, power 0.05, normal blend, layer 5, scale 1.5 shrinking by dt in the fade (CONFIRMED); Godot draws a plain sprite copy: DI-G2. DI-G2 built 2026-11-21.
- [x] 9. Sounds: SE 0x161 at the start.
- [x] 10. Edge cases: block test stops it; removed after the fade.
- [x] 11. Docs: FACTS row 2026-11-16.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: render `godot/tests/tools/alucard_attacks_render.gd` (kit-built Alucard, both facings, snapshots, leftover nodes after 6 s = 0, PNGs looked at) + `godot/tests/characters/alucard_attacks_free_test.gd` (cast from the kit: ends by itself, and with the player removed mid-flight nothing is left in the world). Hellfire tap (3 flames + sparks) and hold (Dark Inferno ball) both rendered.
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

## Also from `docs/CHARACTERS.md` "Alucard weapon rows" / "Alucard spells" / code notes: Alucard (migrated 2026-11-01, verbatim)
## Facts (verbatim)
- **Dark Inferno look (V's Xenia screenshots 2026-10-29)**: the red-rimmed orb with yellow cracks is es05 anim `dark` (frames 0..3), the cluster of yellow-orange fireballs around a dark red core is the `bom` puffs (frames 20..29) around the orb: both are the baked sprite already used; no log yet (its vtable `0x821eb540` was not logged; Questions for V).

## Also from `docs/roadmap/M2/06-Alucard.md` checklist: Alucard (migrated 2026-11-01, verbatim)
## Facts (verbatim)
- [x] Tetra Spirit (id 3), Hellfire tap = three flames, hold = Dark Inferno (Dracula soul object) built 2026-10-25 (test `alucard_spells_test`)
- [x] Ribbon `0x82548090` READ 2026-11-16 and BUILT (screen-capture ripple `AlucardRipple`, AL-R1 / AL-R2); the Dark Inferno glow object (class 0x821eb500) READ 2026-11-16 (a 1.5x copy of the orb behind it, spell/dark-inferno.md DI-G1, built 2026-11-16)

## Puffs (read 2026-11-27, Opus; CONFIRMED from the listing `0x824bf088..0x824bf2a0` of the update `0x824bee18` and the effect class `0x82233840` / `0x822338e0` / `0x822339d8` / `0x822285a8`)
- The old "puff anim speed 0.333" was a misread: Ghidra labels the constant `0x82103bc8` as the string `s__333` because its bytes are `3f 33 33 33`; as a float it is **0.7**, and it is the **life** argument of `0x822338e0(life, fx, mode 1)`, not an anim speed.
- Each puff: effect `0x82233840` (0x8c B, vtable `0x821e08c8`, sprite = the orb's OPD p_es05), depth = orb sprite depth (vt+0x7c) + a small offset, **layer 5** (vt+0x38(5)), position (vt+0x18) = orb position + rand[8, 16] x (cos a, sin a), a = rand[-pi, pi]; **vt+0x20 = acceleration** (effect `+0x20 / +0x24`) = (**orb vx at the spawn**, **-100**) (`0x821d8780`); the velocity `+0x18` stays 0 at the spawn. Base update `0x822285a8`: pos += vel dt, vel += accel dt. So a puff starts still and speeds up: after t seconds it has moved (0.5 vx t^2, -50 t^2): up to 0.245 vx sideways and **24.5 px up** at the end of its life.
- `0x822338e0(0.7, fx, 1)`: life `+0x80` = 0.7 s, clock `+0x84` = 0, mode 1 -> alpha `+0x6c` = 1 and, each update (`0x822339d8`), alpha = (0.7 - t) / 0.7 (linear 1 -> 0); the puff is removed when t >= 0.7 s. Anim `+0x66` = **2 `bom`** at normal speed with the loop byte `+0x68` = 1 set by the ctor: bom = 10 frames x 3 ticks = 0.5 s, so it plays once and restarts (frames 20..23 shown again) while it fades out. No additive flag (`+0x5b` not written): normal blend.

## Sonnet fix list (puffs, 2026-11-27)
1. [x] (built 2026-11-27, `alucard_spells_test`) **DI-P1** `alucard_dark_inferno.gd` `_puff()` / `DarkPuff` (the shared Dracula-soul / Dark Inferno orb, also Soma's Dracula soul and Charlotte's Dark Inferno if they use this class): `p.v = Vector2.ZERO`, new `p.acc = Vector2(vel.x, -100.0)` (orb x velocity at the spawn); `DarkPuff._physics_process`: `position += v * dt; v += acc * dt` (that order, like `0x822285a8`), age += dt, `modulate.a = (0.7 - age) / 0.7`, `queue_free()` at age >= 0.7; `bom` **looped** (`set_animation_loop(ANIM_BOM, true)` and no `animation_finished` free). z as the orb (layer 5). Header comment: replace "the puff anim speed (0x822338e0 0.333)" in the INFERRED line by the read values. Test: a puff spawned with orb vx 100 is at (+0.5 x 100 x 0.25, -50 x 0.25) after 0.5 s (within a tick), alpha 0.29 at 0.5 s, freed at 0.7 s, shows frame 20 again after 0.5 s.

## Sonnet fix list (attacks, 2026-11-16)
1. [x] **DI-B1** (built 2026-11-16) `AlucardDarkInferno.hit_rects`: boxes also during state 0 (start anim), and none once the fade alpha drops below 0.8 (0.2 s into the 1 s fade).
2. [x] **DI-G1** (built 2026-11-16) glow: a second copy of the orb sprite (same anim and frame) at scale 1.5, drawn behind the orb, created when the loop anim starts and freed with the orb; blend as the orb's until the copy fields are traced.
3. [x] **DI-G2** (built 2026-11-21: optcam material amount 1, power 0.05, normal blend; scale 1.5 - fade time; `alucard_fix_1121_test`) (read 2026-11-20, CONFIRMED) `godot/characters/alucard/attacks/alucard_dark_inferno.gd` `_make_glow`: give the 1.5x copy `Optcam.material(plain, 1.0, 0.05, OpdLoader.BLEND_NORMAL)` (`godot/formats/optcam.gd`, shader `palette_sprite_optcam.gdshader`) and call `Optcam.update_quad` each frame, as `EnemyFireball.build_draws` does (that one is additive with power 1); no alpha fade on the copy; its scale = 1.5 - (time in the fade) as `+0x18c` -= dt. Test: material is the optcam one with amount 1, power 0.05, normal blend.
