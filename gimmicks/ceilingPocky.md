# ceilingPocky (level object): spiked stick that drops out of the ceiling

Gimmick class `ceilingPocky` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x8239f130`, name fn `0x8239f120`. **RE complete (Opus, 2026-11-13)**, built 2026-11-14 (fix list below). It is a subclass of the **ceiling base class** described in [ceilingGuillotine.md](ceilingGuillotine.md) "Ceiling base class" (Init, modes, states, region, dust, online): read that first. Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_04 (3). Hard sets: 00_04 (3). Survival sets: -.
- Objects 91 / 92 / 93 at (2888 / 2968 / 3016, 1664): p0 = 1 (timer mode), p1 = f32 wait **Normal 1.5 / 1.2 / 1.0 s (set.json; earlier text said 1.3), Hard 1.0 / 0.6 / 0.5 s** (HARD_MODE.md RE 3 / H7: only p1 differs).

## Godot
Built 2026-11-14 (Sonnet): `godot/gimmicks/gimmick_ceiling.gd` (base) + `gimmick_ceiling_pocky.gd`, registered in `stage_objects.gd` (footSwitch child link for the message mode); test `tests/gimmicks/ceiling_test.gd` (00_04 Normal / Hard waits, cycle timing, boxes, SE, dust, messages), render `tests/tools/ceiling_render.gd`. snapCeil / snapFloor with limit 0 = no search limit (read from `0x82377208` / `0x82377178`); the surface is the exe snap helpers' (CONFIRMED 2026-12-06, ceilingGuillotine.md "Reads of 2026-12-06"), and Godot uses them (`snap_ceil` / `snap_floor`, fix 7 built 2026-12-06). Not seen in play.

## RE (Opus, 2026-11-13)
CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` listings (exe 0.0.2.4).

**Routines** (vtable `0x821e6ee0`, alloc 0x150, create `0x8239f130` -> base ctor `0x8239cde8`, anim flag `+0x14c` = 0): +0x00 dtor = base `0x8239cef0`; +0x08 Load `0x8239f1a8` (base OPD loader `0x82372ae8` with `data/gimmick/needleCeil/toge/p_toge.opd`); +0x24 Draw `0x8239f1f8`; **+0x78 armed `0x8239f410` and +0x88 rise start (same fn): anim flag `+0x14c` = 1**; +0x7c fall start `0x8239e080` (shared with ceilingEgypt); +0x80 first landing `0x8239f420`; +0x84 second landing `0x8239f5c8` (SE + anim flag = 0); +0x94 load step = base `0x82372c10`; +0x98 loaded `0x8239f2b8` (`+0x4c` == 0); +0x9c `0x8239f2c8` (part 0: **layer 2**, depth `+0x110`, `+0xa4` = 0); +0xa0 pose `0x8239f308`; +0xac top offset = base 0 (top = y); flags = base **0x30081**; every other slot = base.

**Region box (`0x8239f308`)**: **x - 8 .. x + 8, (top + drop - 64) .. (top + drop)** (`0x821c0328` = 8, `0x821d6c94` = 64): the lowest 64 px of the stick (matches the OPD frame box (-8, -64, 16, 64)). Neutral, 10 % max HP, 0.5 s re-hit (base); not breakable; no solid box.

**Sounds** (at (x, floor)): fall start **0x113 `SE_GM_TENJO_FALL`**; first landing **0x112 `SE_GM_TENJO_CHAKUTI`**; second landing 0x112 again.

**Dust**: first landing, **3 puffs from (x - 12, floor - 4) to (x + 12, floor - 4)** (base dust rule).

**Draw `0x8239f1f8`** (while vt+0x54): part 0 of the OPD drawn with `0x823d31c8(part, 0, x, top + drop, 0, play = +0x14c, -1, 0)` (play 1 = advance the anim, 0 = hold the frame; FACTS "OPD sprite pixel shader" line): `p_toge` frames 0..8 are 16 x 192 with the pivot at the bottom centre (ox -8, oy -192), anim 0 `toge` = frames 0..8, 4 ticks each (0.6 s per loop at 60 ticks/s). So the stick hangs 192 px up from the moving point (inside the ceiling at rest). **The anim plays from arming to the second landing and from the rise start on; it holds its frame during the 1.5 s on the floor.** Layer 2, depth `+0x110`; no flip.

**Effects**: landing dust only.

Not the same motion (exe wins).

### Open (roadmap M4/09)
- None in the class.

### Godot fix list (Sonnet; subclass of the shared `gimmick_ceiling.gd`, ceilingGuillotine.md fix list 1-3)
1. Offset 0, timer mode p1 (Normal / Hard values above), box x +-8 / y -64..0, flags 0x30081.
2. SE 0x113 on the fall start, 0x112 on both landings, at (x, floor); dust 3 over x +-12 at floor - 4.
3. Draw: `p_toge` anim `toge` at (x, top + drop) (OPD sprite, palette shader), play flag on at arming and rise start, off at the second landing; layer 2 band, depth 20393.216 + index x 0.001.
4. Tests: first drop p1 s after load, cycle, Hard p1, anim held on the floor, box; render: top, falling, floor, rising.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built 2026-11-14): every vtable routine of the class and its child objects, each FAITHFUL / INFERRED / NOT BUILT with its Godot function
- [x] 2. Spawn and data (snap surface = exe helpers, fix 7 built 2026-12-06; was open: snap surface height (read 2026-12-06: the exe snap helpers with limit 0; Sonnet fix 7 in ceilingGuillotine.md open)) (built 2026-11-14): set.dat fields (type, p1..p3, pairs / links), Init, facing, mode filter (N / H / S), what each param value does
- [x] 3. State machine (built 2026-11-14): every state, timings, speeds, triggers, messages sent and received (switch -> gate links)
- [x] 4. Collision (built 2026-11-14): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (built 2026-11-14): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (built 2026-11-14): breakable yes / no (CLAUDE.md rule 9), HP, break states, drops, reaction to each attack type
- [x] 7. Effects (built 2026-11-14)
- [x] 8. Draw (built 2026-11-14)
- [x] 9. Sounds (built 2026-11-14)
- [x] 10. Save / persistence (built 2026-11-14)
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (built 2026-11-14: `ceiling_test.gd` green, `ceiling_render.gd` looked at; not seen in play)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - None INFERRED. **Not used**: Godot ships the exe motion (exe wins).
    - Snap surface = exe helpers `snap_ceil` / `snap_floor` (CONFIRMED 2026-12-06, fix 7 built; built as fix 7). Normal 1.5 / 1.2 / 1.0 s and Hard 1.0 / 0.6 / 0.5 s are set.json data.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::NeedleCeilingPocky`** (`_ZTVN5Gimic18NeedleCeilingPockyE`, 18 own rows incl. 2 dtors) on `Gimic::NeedleCeiling`. Own: 3 `Initialize` (`0x00327f94`) = Xenon Load `0x8239f1a8` (`p_toge.opd`); 8 / 10 `PostUpdate` / `Draw` = Update stub / Draw `0x8239f1f8`; 19 `SetParameter`; **31 `onGoSign` (`0x00320f28`, 12 B) = +0x78 armed `0x8239f410` (anim flag = 1)**; **35 `onStepRollUp` (`0x00320f34`, 12 B) = +0x88 rise start (same fn, flag = 1)**; 32 `onStepFall` = `0x8239e080`; 33 `onStepBound` (`0x00331534`, 352 B) = first landing `0x8239f420`; 34 `onStepLanding` (`0x0033149c`, 152 B) = second landing `0x8239f5c8` (SE + flag = 0); 36 `onStepAfter` (4 B stub); 38 `dataLoadUpdate`, 39 `isLoadComplete` = loaded `0x8239f2b8`; 40 `initSetting` = `0x8239f2c8` (part 0 layer 2); 41 `updateHitRect` = pose `0x8239f308`; 42 `releaseResource` (4 B stub). `getReviseY` (44) is the base's (0) = the doc's "top offset 0". This is the only subclass that overrides `onGoSign` and `onStepRollUp`, which is exactly the doc's anim-flag-on-arming / rise-start rule.
    - Destructor shift (as PushBox.md): Xenon slot N = PS3 slot N + 1 for N >= 1. PS3 base `Gimic::NeedleCeiling` (own vtable `_ZTVN5Gimic13NeedleCeilingE`, shared by Egypt / Guillotine / Pocky = the doc's "ceiling base class") owns `PreUpdate` (5 = Xenon +0x10 region slot `0x8239d138`), `ReceiveMessage` (17 = +0x40 `0x8239d640`, 0x209 / 0x20a byte), `onGoSign` (31 = +0x78 armed), `onStepIdle` (37 = +0x90 re-armed), `dataLoadUpdate` (38 = +0x94 load step), `getBoundRate` (43 = +0xa8, 0.5), `getAttackAttr` (45 = +0xb0, 0x30081), `getAttackPower` (46 = +0xb4, 10), `getAttackSec` (47 = +0xb8, 0.5 s). `PostUpdate` (8) is the per-subclass 4-byte stub = Xenon `b 0x8239d2b8`; `SetParameter` (19) = Xenon `b 0x8239cf58` (Init). No `NetReceiveMessage` override = the Xenon online slot stub (no sync, as the doc says). No child / effect classes (dust is the shared `0x82372ef0` helper).
  - [x] c. More the demo can give for this file: none beyond optional naming: `Gimic::NeedleCeilingPocky::onStepBound` / `onStepLanding` bodies (named PS3 reads) could re-confirm the SE / dust / anim-flag calls, but those are CONFIRMED from Xenon; no shader / data file.
  - [x] d. Settled here: (1) PS3 class + method names for the 16 non-dtor own overrides and the base slots (INFERRED PS3 names by slot - 1, agreed by the Xenon routines; recorded in b).

Read against the original side by side 2026-12-27 (M8/06): shared region slot `0x8239d138` and update `0x8239d2b8` (all eight states) plus the own draw in raw code: same as ours.
