# opdObject (level object): generic animated OPD prop (DLC stages)

Gimmick class `opdObject` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x8239f680`, name fn `0x8239f670`. **RE complete (Opus, 2026-11-14)**; built 2026-11-14 (Sonnet). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_03 (24), 00_09 (2), 00_10 (5). Hard sets: the same objects. Survival sets: -.
- Params {p0 set, p1 file, p2 anim, p3 layer code, p4 depth (f32), p5 anim start offset (f32), p6 flip code, p7 scale (f32), p8 angle (f32)}; every placement has p6 = 0, p7 = 1.0, p8 = 0, no parent / links:
  - 00_03 (chapter 8): 24 x `p_opdobj02_00` (DLC pack 4), anims 0 (12, layer code 1), 1 (2, code 2), 2 (3, code 2), 3 (7, code 2), depth 20000, offsets 0..0.2 s.
  - 00_09 (chapter 9): 2 x `p_opdobj03_00` (DLC pack 1) anim 0, code 1, depth 20000, offsets 0 / 0.15.
  - 00_10 (chapter 10): 1 x `p_opdobj04_00` (DLC pack 2) at (368, 560), depth 30000; 4 x `p_opdobj04_01` around (1703..1735, 776..999), anims 0 / 0 / 1 / 0, depth 12000; all code 1.

## Godot
Built 2026-11-14 (Sonnet): `godot/gimmicks/gimmick_opd_object.gd` (`GimmickOpdObject`: Init params, state 0 -> 1 with the start offset max(p5, 0) as the anim clock, the looped anim at its own step times, flip / scale / angle, layer 0 / 2 / 5 and depth -> z via `DrawOrder`), registered in `stage_objects.gd`. Assets: `tools/rebuild_assets.mjs` (dlcStages) bakes `data/gimmick/opdobj/p_opdobj*.opd` of the DLC packs into `godot/assets/gimmicks/opdobj/<name>/` (the four OPDs are baked in this checkout). Test `tests/gimmicks/opd_object_test.gd` (31 placements x normal / Hard, init rules, loop, phase), render `tests/tools/opd_object_render.gd` (looked at). **Test note:** the 0.15 s offset does not change the frame at t = 0 (step 0 of p_opdobj03_00 anim 0 lasts 37 ticks = 0.617 s): the props are out of phase from 0.617 s on. **CONFIRMED** flip codes and p5 / p8 units (see below). **INFERRED** depth -> z mapping (layer 2: 12000 between bg and fg tiles, 20000 just behind the candles, 30000 just in front of them). Not seen in play.

## RE (Opus, 2026-11-14)
CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` listings (exe 0.0.2.4) unless tagged.

**Routines** (vtable `0x821e6fd8`, alloc 0x114, create `0x8239f680` (ctor inline) on the gimmick base `0x823722d8`): +0x00 dtor `0x8239f748`; +0x08 Load `0x8239f858`; +0x0c `0x82392698` (= base release `0x823729f0`); +0x1c Update `0x8239f970`; +0x24 Draw `0x8239fa70`; +0x40 base message handler `0x82372518`; +0x48 set.dat Init `0x8239f7a0` (listing). No region slot (+0x10 is the stub), no hit slot, no online receive.

**Ctor fields**: state `+0xe4` = 0, x / y `+0xe8 / +0xec` = 0, set / file / anim `+0xf0 / +0xf4 / +0xf8` = -1, layer `+0xfc` = 2, depth `+0x100` = 0, start offset `+0x104` = 0, flip `+0x108` = 0, scale `+0x10c` = 1.0, angle `+0x110` = 0.

**Init `0x8239f7a0`**: x, y (ints, no snap) -> `+0xe8 / +0xec`; p0 -> `+0xf0`, p1 -> `+0xf4`, p2 -> `+0xf8` (anim); **p3 layer code: 0 -> layer 0 (STATICBG), 2 -> layer 5 (FRONT), anything else -> layer 2 (BG)** -> `+0xfc`; p4 -> depth `+0x100`; p5 -> `+0x104`; **p6 flip code: 1 / 2 / 3 kept, anything else 0** -> `+0x108`; p7 -> scale `+0x10c`; p8 -> angle `+0x110`.

**Load `0x8239f858`**: OPD `data/gimmick/opdobj/p_opdobj%02d_%02d.opd` (p0, p1) (`0x821e6fb4` + `0x821e6f9c`); when p0 > 0 the path gets the stage package prefix from `0x8259b9c0` + ':' (the DLC content root; same rule as attackBreakWall / eraseWall). Loaded by the base OPD loader `0x82372ae8`.

**Update `0x8239f970`** (only state 0): when the base load step `0x82372c10` reports the OPD ready (`+0x4c` == 0): part 0 gets layer `+0x78` = layer, depth `+0x60` = p4, **anim start offset `+0x6c` = max(p5, 0)**, anim clock `+0x68` = 0, frame `+0x14` = 0, **loop `+0x1c` = 1**, `+0x58` = 0, `+0x56` = -1, current anim `+0x64` = -1, **scale `+0x28 / +0x2c` = p7**, `+0xa4` = 0, **angle `+0x38` = p8**; Init slot vt+0x60; state 1; flag `+0xc` &= ~4 (no further updates). The offset is applied by the anim start `0x823d1f10` (clock = `+0x6c`, then `+0x6c` = 0) the first time the draw starts the anim: identical props placed side by side animate **out of phase** by p5 seconds.

**Draw `0x8239fa70`** (while vt+0x54 and vt+0x4c): `0x823d31c8(part 0, anim p2, x, y, flip code, play = vt+0x50 ? 0 (hold) : 1 (advance), -1, 0)` with the restart flag set (stack byte `+0x57` = 1, listing `0x8239fb0c`): the OPD anim **looped forever** at its own frame times, at the set.dat point, on the given layer / depth. Layer 2 at depth 20000 / 12000 / 30000 sorts among the stage's layer-2 items (tiles 10000 / 15065.536, candles ~20589, STAGES.md "Draw order"): props at 20000 / 30000 are in front of the bg and fg tiles but behind every layer-3 actor; 12000 is between the bg backdrop and the fg tiles.

**Collision / interaction / hit (rule 9)**: none: no region slot, no room object, no message handling beyond the base; **not breakable** (no hit box, no HP). The `c_opdobj*.col` files next to the OPDs are not read by this class.

**Effects / sounds**: none (no effect or SE call in the class).

**Save / persistence**: nothing saved; no online sync (pure decoration, each console animates its own copy).

### Godot build list (Sonnet; new `godot/gimmicks/gimmick_opd_object.gd`)
1. Assets: extract `p_opdobj02_00` (DLC pack 4), `p_opdobj03_00` (pack 1), `p_opdobj04_00` / `04_01` (pack 2) with their `.csr` sheets through the existing OPD pipeline in `tools/rebuild_assets.mjs` (new rule: `data/gimmick/opdobj/` of the DLC packs -> `godot/assets/gimmicks/opdobj/`).
2. `StageObjects`: `opdObject` -> a node at (x, y) that plays OPD `p_opdobj{p0:02}_{p1:02}` anim p2 looped from the clock start p5 (s), flip code p6 (0 = none), scale p7, angle p8 (exe sprite angle; Godot rotation = -angle).
3. Layer / depth: p3 0 -> the static backdrop layer, 2 -> the front layer (in front of actors), else the stage bg layer; inside it sort by p4 like the other layer-2 items (fg tiles 15065.536, layer-3 actors always above layer 2).
4. No collision, no hit, no SE.
5. Tests: the 31 placements spawn with the right OPD / anim / depth / layer, phase offset (two props with p5 0 and 0.15 show different frames at t = 0), not breakable (no hurt_rect). Render: each of the four OPDs and the 00_03 anims 0..3.

### Reads of 2026-12-06 (Opus, gimmick INFERRED batch 2; decompile `0x823d31c8`, frame draw `0x823d2648` as read in enemies/DLL_FuRyukibi.md step 4)
- **Flip bits** (CONFIRMED): the draw passes the flip code `+0x108` unchanged as the 5th argument of `0x823d31c8`, which hands it unchanged to the frame draw `0x823d2648` (with the frame's step offset added to x / y). There **bit 0 (value 1) = vertical flip** (v flipped, y origin mirrored about the object point) and **bit 1 (value 2) = horizontal mirror** (u flipped, x origin mirrored), the same bits as the OPD part flags (FACTS "OPD sprite part flag"). So code 1 = upside down, 2 = mirrored, 3 = both (= a 180 deg turn of the picture about the point). Godot (`flip_h = flip & 2`, `flip_v = flip & 1`, offsets mirrored with `SpriteFlip.mirror_x`) matches. No placement uses a code != 0.
- Rule 9: not an enemy-owned object (decoration, no box).

### Godot fix list 2 (BUILT 2026-12-06, godot 0d9aa9d; Sonnet; Opus read 2026-12-06; `godot/godot/gimmicks/gimmick_opd_object.gd`)
6. Comment only: header line 8: the flip code bits are CONFIRMED (value 1 = vertical flip, 2 = horizontal mirror, frame draw `0x823d2648`); keep "INFERRED" only for the p5 unit and the p8 unit.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built 2026-11-14)
- [x] 2. Spawn and data (built 2026-11-14: 9 params)
- [x] 3. State machine (stage-start gate built 2026-12-06, godot 3d34b87, `stage_start_gate_test`: the anim clock holds at the start offset until the hook) (built 2026-11-14: one load state)
- [x] 4. Collision (none)
- [x] 5. Interaction (none)
- [x] 6. Hit and break (not breakable; test)
- [x] 7. Effects (RE done: none)
- [x] 8. Draw (flip bits read 2026-12-06: 1 = vertical, 2 = mirror; Godot matches, fix 6 comment only) (built 2026-11-14; closed 2026-11-16 (Opus batch 3): every one of the 31 placements has p6 flip = 0, p7 scale = 1.0, p8 angle = 0 (header "Params"), so the flip code bits and the angle unit never occur in game data; the depth is p4 raw on layer 2 / 0 / 5 (draw 0x8239fa70, part depth +0x60 = p4, larger = nearer) and sorts among the stage layer-2 items as written above)
- [x] 9. Sounds (RE done: none)
- [x] 10. Save / persistence (RE done: nothing saved, no sync)
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (built 2026-11-14: opd_object_test, opd_object_render)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - p5 anim start offset unit (seconds) and p8 angle unit (radians) confirmed in C.5. Godot uses p5 in seconds, max(p5, 0) as the anim clock; rotation = -p8 radians (no placement uses an angle: all p8 = 0).
    - Flip code bits (value 1 = vertical, 2 = horizontal mirror): were INFERRED, CONFIRMED 2026-12-06 via the frame draw `0x823d2648`; no placement uses one (all p6 = 0).
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::OpdObject`** (7 rows incl. 2 dtors): Initialize (3, `0x00378cb0`) -> Xenon +0x08 Load (`p_opdobj%02d_%02d.opd`); Terminate (4) -> +0x0c release; PostUpdate (8) -> +0x1c Update (state 0 -> 1, part setup); Draw (10) -> +0x24 (looped anim at the set.dat point); SetParameter (19) -> +0x48 Init (9 params). No PreUpdate / ReceiveMessage / Net override = Xenon none (no region slot, base message handler, no online). Godot `gimmick_opd_object.gd` lines up. `Gimic::OpdCrashCtrl` (dtors only) is an unrelated shared break-piece helper (used by `CShot_GimicRock` etc.), not a child of this class.
  - [x] c. More the demo can give for this file: none: a pure decoration class, fully read; the PS3 `SetParameter` (96 B class slot) only repeats the 9-param Init.
  - [x] d. C.5 confirmed both units from the shared OPD path. The current placements do not exercise rotation.

### Animation and rotation units (M8/05 C.5, 2026-12-14)

- **CONFIRMED, seconds.** PS3 `Gimic::OpdObject::PostUpdate(float)` (`0x00340c74`) matches Xenon `0x8239f970` by slot. Xenon copies max(p5, 0) to part `+0x6c`. `0x823d31c8` starts a changed animation through `0x823d1f10`, which consumes a positive offset into clock `+0x68` and computes tick `+0x14` by truncating clock × 59.9399948 (f32 `0x821df7f4`).
- **CONFIRMED, radians.** The same setup copies p8 to `+0x38` unchanged. PS3 `Gimic::OpdObject::Draw()` (`0x003320ec`) matches Xenon `0x8239fa70`. Its `0x823d31c8` → `0x823d2648` → `0x823d69e0` path passes `+0x38` as argument 7 to `0x823d6bc8`, then directly as roll to `0x8228e288`. [Minotaur flame](../enemies/minoHD.md) writes atan2 output to this same sprite field (`0x8233b870`). No unit conversion is needed. All p8 values are zero, so these props cannot test the Godot sign visually.

Read against the original side by side 2026-12-27 (M8/06): update `0x8239f970`, draw `0x8239fa70` in raw code: same as ours.
