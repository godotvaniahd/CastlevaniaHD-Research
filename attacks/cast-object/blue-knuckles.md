# Blue Knuckles cast (weapon row 0x39)

Kind: cast-object. Used by: [Alucard](../../characters/alucard.md).
Migrated 2026-11-01 from `docs/CHARACTERS.md` "Alucard weapon rows" / "Alucard spells" / code notes: facts copied verbatim, tags kept.

## Facts (verbatim)
- **Blue Knuckles 0x39 cast** (`0x8257f258`, vtable `0x821f2ea0`; ppcd/vmx128 of the ctor): category 10 (weapon ATK, re-hit rec+0x28), dir +1 for facing flag 0; offset from the owner point `0x82448998` (body box centre x, feet y) starts at 0 with v0 = (600 dir, -550), a = (-6000 dir, 2750) (out 30 px and back, 55 px up in 0.2 s); crouching v0 = (300 dir, -600), ay 3000 (ax -2600 dir, target 8 dir; CONFIRMED 2026-11-21, BK-P1 below); hit square half size 8 for 0.2 s (`0x825800f8`); trail: one disc per update (triangle fan radius 16, centre RGBA 0x555599dd, rim 0x00009900, texture "dchd_notex" = none), each 0.3 s, alpha 1 - age / 0.3; no hit response (passes through). Blend (additive) and integration order (semi-implicit steps) read 2026-11-21: BK-T1 / BK-P1 below.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing: it flies on (`0x82534be0` -> `+0x94` blr). Godot: CC-AL-3; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: ctor `0x8257f258` (vtable `0x821f2ea0`), box `0x825800f8`, trail discs; built (`AlucardBlueKnuckles`).
- [x] 2. Costs and gates: cast row 0x39, cooldown 0.5 s, voice 6 roll (sword-alucard.md).
- [x] 3. Cast state: body 0xd7 / crouch 0xd8 (sword-alucard.md).
- [x] 4. Spawn: offset from the owner point `0x82448998` (body box centre x, feet y).
- [x] 5. Object state machine (read whole 2026-11-20, CONFIRMED: ctor `0x8257f258`, update `0x8257fbd8`, listing of the lane constants): start point = cast point + **(0, -8)** standing (`0x821f8e40`) / **(8 dir, +16)** crouching (`0x821c0328`, `0x821f89f0`; crouch = owner DLL vt+0x28c == 1); the object position = **owner point `0x82448998` (body box centre x, feet y) + the fixed start offset `+0x178`** every update (start offset = start point - the owner's body middle `0x82448730` at the cast; the exe adds it to the feet point, as written); the path is a separate offset `+0x180` from 0: v `+0x188` += a `+0x190` dt, then p += v dt (semi-implicit Euler, per update), for 0.2 s (`0x82103d38`); v0 / a solved in the ctor with T = 0.2 (`0x821f8970`), T^2 = 0.04 (`0x821f9810`), factor 2 (`0x821f8940`): ax = 2 (target - vx0 T) / T^2, ay = -vy0 / T; standing vx0 600 dir (`0x821c6d4c`), vy0 -550 (`0x821dc8d8`; ay from the lane vector `0x821f9800` = -550 -> **2750**), target 0 -> ax **-6000 dir**; crouching vx0 300 dir (`0x821d9470`), vy0 -600 (`0x821dc7ec`; ay from `0x821f97f0` = -600 -> **3000**), target **8 dir** -> ax **-2600 dir**. The hit square (half 8) sits at position + path offset (`0x825800f8`). Godot: BK-P1 (start offsets, semi-implicit steps). BK-P1 built 2026-11-21.
- [x] 6. Boxes: square half size 8 for 0.2 s; passes through.
- [x] 7. Damage: weapon ATK, re-hit rec+0x28.
- [x] 8. Effects and draw: trail discs (radius 16, 0x555599dd / 0x00009900, 0.3 s) built. **Read 2026-11-20 (CONFIRMED)**: each disc record stores the **path offset** of its update (`0x82580848`), and the draw `0x825803b8` places it at the object's **current** position + that offset, so the whole trail moves with the owner (it is not left in the world); the disc packet (`0x82580708`) has blend word `+0x170` = **0x10106 = additive** (src alpha + dst; FACTS "Blend modes"), flags \| 4 (blend on) \| 0x1c0 (alpha test / Z off), depth id x 0.001 + `0x8292fdcc`, layer 3 (`0x82472dc8(.., 3, 0)`). Godot: BK-T1 (additive, trail relative to the object). BK-T1 built 2026-11-21.
- [x] 9. Sounds: none of its own (voice 6 roll at the cast).
- [x] 10. Edge cases: follows the owner point; ends at 0.2 s.
- [x] 11. Docs: FACTS rows.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: render `godot/tests/tools/alucard_attacks_render.gd` (kit-built Alucard, both facings, snapshots, leftover nodes after 6 s = 0, PNGs looked at) + `godot/tests/characters/alucard_attacks_free_test.gd` (cast from the kit: ends by itself, and with the player removed mid-flight nothing is left in the world). Rendered: faint blue disc over the fist.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. The INFERRED note is a comparison of the curved path. `AlucardBlueKnuckles` ships the Xenon-read standing and crouching paths, hit square and additive trailing discs. Its header still calls the crouch target and draw depth inferred. The topic confirms the 8 px crouch target and identifies the draw depth source.
  - [x] b. **CLEAN.** EBOOT `Wp_BlueKnuckle` (`vtables.tsv:193641`, 8 own slots including both destructors) aligns with Xenon `0x821f2ea0`. `UpdateParallel` (slot 27) calls `Player::GetWorldBottomPosition`, `AddCircle` and `UpdateCircle`. `Draw` (slot 10) calls `DrawCircle`, and `SetAttackCollision` (slot 31) is the square-box routine at Xenon `0x825800f8`. `AlucardBlueKnuckles.step`, `_draw` and `hit_rects` cover the owner-relative trail and box.
  - [x] c. EBOOT names the individual trail helpers `AddCircle`, `UpdateCircle` and `DrawCircle`. They are methods of the cast object.
  - [x] d. The fan note supplies no shipped value. The crouch target is already Xenon-confirmed. Symbol names identify the draw routine but do not establish the numeric depth or the Godot layer mapping.

## Also from `docs/roadmap/M2/06-Alucard.md` checklist: Alucard (migrated 2026-11-01, verbatim)
## Facts (verbatim)
- [ ] V check in game: sword reach and look, crouch / jump / falling-down swings, Blue Knuckles uppercut and trail colour, Mist feel (0.7 s dodge, 15 MP, 0.2 s re-use), spirit homing

