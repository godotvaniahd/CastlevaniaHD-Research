# guillotine (level object): swinging pendulum blade

Gimmick class `guillotine` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x823a07e8`, name fn `0x823a07d8`. **RE complete (Opus, 2026-11-13): pass 1 Init, swing, region flags, sound; pass 2 region shapes, draw, defaults, depth.** Built partially (pass 1 fix list); pass 2 fix list 5-8 pending. Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_04, 00_07, 00_09 (19 total).
- Hard sets: 00_04, 00_07, 00_09 (24 total).
- Survival sets: -.
- Example 00_04 (objects 81..84, all p0 = 0, p2 = 40.0): p1 24 / 96 / 96 / 96; p3 1.0 / -1.0 / 0 / 0; p4 Normal 3.0 / -3.0 / 3.0 / -3.0, Hard 2.5 / -2.5 / 2.0 / 2.0. The other stages' rows: read them from `assets/json/stage/*_set*.json` (fields decoded below).

## Godot
Built 2026-11-13 (Sonnet, pass 1) and **pass 2 built 2026-11-14 (Sonnet, fix list 5-8)**: `godot/gimmicks/gimmick_guillotine.gd`, registered as `guillotine` (Init p0..p4 with snapCeil, sin swing, SE 0x103 at box B, 10 % max-HP hit with 0.5 s re-hit, not breakable). Pass 2: the three axis-aligned boxes (A +-5 around M(-18, L + 32), B +-10 around M(0, L + 36), C +-5 around M(18, L + 32)), the real draw (rope `gilotin00_00` tiled, blade `gilotin00_01`, both rotated about the pivot, layer 2), default length 64, the angle sign confirmed (angle > 0 = blade right). **INFERRED:** the per-index depth step (index % 10 x 6.5536) is one z band here. Test `tests/gimmicks/guillotine_test.gd` (boxes at a = 0 and at the extreme, default length, textures), render `tests/tools/guillotine_render.gd` (real draw + boxes). Not seen in play.

## RE pass 1 (Opus, 2026-11-13)
CONFIRMED from `re/xe_decompiled.c` (exe 0.0.2.4) unless tagged.

**Routines** (vtable `0x821e7158`, ctor `0x823a0840` on the gimmick base): +0x00 dtor `0x823a0940`; +0x08 Load `0x823a0b68`; +0x0c Unload `0x823a0be0`; +0x10 region slot `0x823a0c20`; +0x1c Update `0x823a0d68`; +0x24 Draw `0x823a0f50` (1856 B, layer 2 per STAGES.md "Draw order"); +0x48 Init `0x823a0a20`; region / pose helper `0x823a1690` (972 B). Graphics dir `data/gimmick/gilotine` (STAGES.md).

**Init `0x823a0a20`** (five words p0..p4):
- pivot `+0xec` = x; **p0 == 0 -> y = snapCeil(x, y, 64)** (`0x82377208`), else y as placed -> `+0xf0`.
- **p1 = length** (u32) -> `+0xf4` when != 0 (else the ctor default, not read).
- **p2 (f32) = amplitude in degrees** -> `+0xfc` = p2 x 0.0174533 (**40 deg** in every 00_04 row: 0x42200000; corrected 2026-11-13, the first pass said 42).
- **p4 (f32) = period in seconds** -> `+0xf8`; when p4 != 0 and the amplitude > 0: angular speed `+0x108` = 2 pi / p4 (a negative period swings the other way).
- **p3 (f32) in [-1, 1] = start phase**: phase `+0x104` = p3 x pi/2, angle `+0x100` = sin(phase) x amplitude (p3 = 1: starts at the right extreme, -1 the left, 0 at the bottom); outside [-1, 1] the phase stays 0.
- depth `+0x10c` = (handle % 10) x 65.536 x 0.1 + `0x82922fdc` (static base, not read).

**Update `0x823a0d68`**: state 0: wait for the two textures (`+0x158`, `+0x168`), set a render-state bit on the first, pose `0x823a1690`, object flag `+0xc |= 1`, Init slot vt+0x60 -> 1; state 1: wait for vt+0x50 -> 2; **state 2 (swing, when the speed != 0)**: phase += speed x dt (wrapped to [0, 2 pi)); **angle = sin(phase) x amplitude**; pose / regions rebuilt; **SE 0x103 `SE_GM_FURIKO_SWING`** at the blade's region centre when |angle| passes inward through 5 deg (0.0872665: (|old| - 5 deg) x (|new| - 5 deg) < 0 and |new| < |old|), i.e. twice per period, as the blade nears the bottom. A full swing period is p4 (Normal 3.0 s, Hard 2.0..2.5 s in 00_04).

**Regions (`0x823a0c20`)**: **three shapes** (records at `+0x110`, stride 0x18), each registered with `0x823c4c40(re-hit 0.5 s (0x828f7c88), shape, flags 0x30021, room at the blade point, own handle, 0, power 10)`: neutral list, attack bit 0, element 0x20 (slash), percent 0x10000, strong 0x20000 -> **10 % of a player's max HP per touch, 0.5 s re-hit** (players query the neutral list, SURVIVAL.md "Hit masks"). The shapes come from `0x823a1690` (constants: length + 32 / length + 36 along the rope, +-18 across, +-5): exact pairing of the corners open.

**Hit and break (rule 9)**: **not breakable**: no target bit 8, no HP, no hit reaction slot.

## RE pass 2 (Opus, 2026-11-13): region shapes, draw, defaults, depth
CONFIRMED from `re/xe_decompiled.c` + `ppcd.py` / `vmx128.mjs` listings of `0x823a1690` / `0x823a0f50`, ctor `0x823a0840`, Load `0x823a0b68`, static initialisers `0x827f2f00..0x827f31dc`.

**Frame** (shared with hammer, [hammer.md](hammer.md) pass 2): M = `0x8222ada8(-angle)` = [c, s, -s, c] from the sine routine `0x8222acc0`; **world = pivot + (lx cos a + ly sin a, -lx sin a + ly cos a)**, ly down the rope. So **angle > 0 swings the blade to the right** (+x), p3 = 1 starts at the right extreme.

**Regions `0x823a1690`** (three axis-aligned boxes, type 1 = {min, max}, recomputed each update from three rotated points; L = length `+0xf4`):
- A = pivot + M(-18, L + 32) -> box **A +- 5** (`+0x118` min, `+0x120` max): the blade's left corner.
- B = pivot + M(0, L + 36) -> box **B +- 10** (`+0x130` / `+0x138`): the blade's lower edge centre.
- C = pivot + M(18, L + 32) -> box **C +- 5** (`+0x148` / `+0x150`): the right corner.
(Constants -18 / 18 `0x821f8ef0` / `0x821f8f00`, 32 / 36 `0x821bf808` / `0x821cba8c`, 5 / -5 `0x821f8a10` / `0x821f9130`, 10 / -10 `0x821f89d0` / `0x821f8a60`.) The boxes stay axis-aligned (no rotation of the box itself), only their centres move. The rope and the upper blade do not hurt.

**Defaults (ctor `0x823a0840`)**: length `+0xf4` = **64**, period `+0xf8` = 1.0, amplitude / phase / angle / speed 0, depth 0.

**Draw `0x823a0f50`** (layer 2, after vt+0x54 and vt+0x4c; two quads, white, rotation matrix `0x82239170(angle)` about the pivot, both facings the same (no flip)):
1. **Rope** `data/gimmick/gilotine/gilotin00_00.dds` (5 x 16, draw object `+0x158`; Update state 0 sets a render-state bit on it = wrap): drawn only when L != 0; quad x **-w/2 - 0.5 .. w/2 - 0.5**, from **8 px above the pivot to L below**; v from **1 - (L + 8) / 16 to 1** (the texture tiles upwards from the bottom end), u inset half a texel.
2. **Blade** `gilotin00_01.dds` (48 x 48, `+0x168`): quad x **-24 .. 24**, from **L to L + 48 below** the pivot, full texture (half-texel inset).
Both: shader handle `+0x178` (Load: `dchd_default`), item depth `+0x10c`, flags `|= 4 | 0x1c0`, blend `0x82931b4c`.

**Depth** `+0x10c` = (handle % 10) x 65.536 x 0.1 + **20393.216** (`0x82922fdc` = `0x82922fd8` = 65.536 x 6 + 20000; chain 5000 -> 10000 -> 15000 -> 20000 in `0x827f2f00..0x827f2f58`): just behind the candles (20589.824) in layer 2.

**Effects**: none. **Save / online**: no online slot in the vtable (vt+0x74 base stub), nothing saved: each console swings its own blade, phase from its own load time (p3 start phase), so blades are not in sync between consoles (CONFIRMED absence of a sync path; how far they drift in practice not observed).

### Open (roadmap M4/09)
- None in the class. Rows of 00_07 / 00_09 are data (read them from the set json when building).

### Godot fix list (pass 1; Sonnet, can reuse `gimmick_furiko`-style pendulum code if present)
1. `StageObjects`: `guillotine` -> pivot (x, snapCeil(x, y, 64) when p0 == 0), length p1, amplitude p2 deg, period p4 (sign = direction), start phase p3 x pi/2.
2. Swing: phase += 2 pi / p4 x dt, angle = sin(phase) x amplitude; SE 0x103 when |angle| passes inward through 5 deg.
3. Damage: blade region(s) on the rope end, players only, 10 % max HP (percent), 0.5 s re-hit; until pass 2 use one rect +-18 across at length + 32..36 (INFERRED shape, code header).
4. Tests: Normal / Hard periods (00_04: 3.0 vs 2.5 / 2.0 s), start phases, SE timing, 10 % hit; not breakable. Render after pass 2 (draw unread).

### Godot fix list (pass 2; Sonnet, `gimmick_guillotine.gd`)
5. Frame / sign: world = pivot + (lx cos a + ly sin a, -lx sin a + ly cos a): angle > 0 = blade right; fix the INFERRED sign in the code header.
6. Regions: replace the stand-in rect with three axis-aligned boxes: +-5 around M(-18, L + 32), +-10 around M(0, L + 36), +-5 around M(18, L + 32); same flags / power / re-hit.
7. Draw: rope `gilotin00_00` (5 x 16, tiled: v 1 - (L + 8) / 16 .. 1, x -3..2, from 8 px above the pivot to L below, skipped when L == 0) and blade `gilotin00_01` (x -24..24, L..L + 48), both rotated by the angle about the pivot; layer 2 band, depth 20393.216 + (index % 10) x 6.5536.
8. Ctor default length 64 when p1 == 0. Tests: box centres at a = 0 / +-amplitude, default length; render all phases.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built 2026-11-14, pass 2): every vtable routine of the class and its child objects, each FAITHFUL / INFERRED / NOT BUILT with its Godot function
- [x] 2. Spawn and data (built 2026-11-14, pass 2): set.dat fields (type, p1..p3, pairs / links), Init, facing, mode filter (N / H / S), what each param value does
- [x] 3. State machine (stage-start gate built 2026-12-06, godot 3d34b87, `stage_start_gate_test`: state 1 waits for the hook: no swing or SE before the stage start; the regions are on from the load) (RE done, built): every state, timings, speeds, triggers, messages sent and received (switch -> gate links)
- [x] 4. Collision (built 2026-11-14, pass 2): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (RE done: none, always swinging; built): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (RE done: not breakable): breakable yes / no (CLAUDE.md rule 9), HP, break states, drops, reaction to each attack type
- [x] 7. Effects (RE done: none; nothing to build)
- [x] 8. Draw (built 2026-11-14, pass 2)
- [x] 9. Sounds (RE done: 0x103, built)
- [x] 10. Save / persistence (RE done: none, no online slot; built (nothing to save))
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (built 2026-11-14, pass 2)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Per-index depth step: exe depth `+0x10c` = (handle % 10) x 6.5536 + 20393.216; shipped `20393.216 + (index % 10) x 6.5536` in layer 2 (set index stands in for the runtime object handle; INFERRED as one z band, doc line 12).
    - No online sync: each console swings its own blade from its own load time (CONFIRMED absence of a sync path; how far blades drift in practice not observed); shipped the same (no packet).
    - No `INFERRED` items; regions (3 axis-aligned boxes), draw, default length 64, angle sign, SE 0x103 are CONFIRMED Xenon values (pass 2). Not seen in play.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix:
    - **agrees, no mismatch.** PS3 twin (EBOOT): **`Gimic::PendulumGuillotine`** (31 slots, base `Gimic::Base`; `NeedleCeilingGuillotine` is the unrelated falling-spike ceiling). 8 own slots incl. 2 dtors: Initialize 3 (`0x00324294`), Terminate 4 (`0x0033e324`), PreUpdate 5 (`0x00334bf0`), PostUpdate 8 (`0x003b600c`), Draw 10 (`0x0036d75c`), SetParameter 19 (`0x00343fb0`); **no ReceiveMessage / UpdateSerial / NetReceiveMessage override** = the doc's 'no message handler, no online slot'. Xenon slot N = PS3 slot N + 1 for N >= 1 (docs/re/ps3_demo_symbols.md step 3): Load `0x823a0b68` = Initialize, Unload `0x823a0be0` = Terminate (+ `releaseResource()`), region slot `0x823a0c20` = PreUpdate, Update `0x823a0d68` = PostUpdate (state 0 waits `isLoadComplete() const`), Draw `0x823a0f50` = Draw, Init `0x823a0a20` = SetParameter.
    - Named helpers: `updateHitRect()` (3068 B) = the pose / region helper `0x823a1690` (three boxes), `initSetting()` = ctor defaults / texture setup, `isLoadComplete()` = the two-texture wait, `releaseResource()` = Unload. No child / effect class (no particle / effect method). INFERRED names; shipped values Xenon-read.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why:
    - Names only: `updateHitRect()` (PS3 `0x003b5378`) is the named region routine; a PS3 Ghidra read of it and of `Draw` (`0x0036d75c`) would be a second source for the box constants (+-5 / +-10 around L + 32 / 36) and the two quad corners, already CONFIRMED from Xenon listings.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason:
    - Left open (demo cannot settle): the per-index depth step (a): the PS3 depth is also derived from the runtime object handle, which is not stored in the file; an exact match would need the handle numbering of the stage, so Godot's set index stands in (only affects equal-depth order between overlapping blades; no gameplay effect).

Read against the original side by side 2026-12-27 (M8/06): hit slot `0x823a0c20`, update `0x823a0d68`, draw `0x823a0f50` in raw code: same as ours.
