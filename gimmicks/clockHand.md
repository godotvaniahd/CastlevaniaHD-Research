# clockHand (level object): clock hands showing the console's real time (platforms when horizontal)

Gimmick class `clockHand` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x823be140`, name fn `0x823be130`. **RE (Opus, 2026-11-13): complete; platform quad corners read 2026-11-16 ("Platform quad corners")**; built 2026-11-14 (fix list below), fix 6 built 2026-11-16. Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_07 (2). Hard sets: 00_07 (2, identical). Survival sets: -.
- Objects 90 (834, 464) and 91 (3138, 464): no params, no links (the two clock faces of the clock tower).

## Godot
Built 2026-11-14 (Sonnet): `godot/gimmicks/gimmick_clock_hand.gd` (hands posed once from the local clock, `time_override` for tests; one-way sloped strips through `oneway_y` like the chandelier; dark / rusty hand columns; layer 2 depth 20000), registered in `stage_objects.gd`; test `tests/gimmicks/clock_hand_test.gd`, render `tests/tools/clock_hand_render.gd`. Platform quads = the +-2 px rectangle on the hand axis (fix 6, built 2026-11-16; the old "4 px thick strip, -2 offset not applied" note was stale, checked 2026-12-06). **Time source** (re-read 2026-12-14, C.5, Load `0x823be3f0` lines 242498-519): the Godot build reads the OS local time only (`time_override` is a test hook); the exe reads a 16-byte SYSTEMTIME-style record from `[0x8291d9c8]+0x70` **when its flag `[0x8291d9c8]+0x80` is set**, else the system time `0x82656638` — the two sources share the SYSTEMTIME layout, so the hand maths are identical either way. Open (not a value gap): the **writer** of flag `+0x80` (a global-manager / possible net-clock question, not the gimmick body); system time is faithful whenever the flag is clear, which is every ordinary play. Not seen in play.

## RE (Opus, 2026-11-13)
CONFIRMED from `re/xe_decompiled.c` (exe 0.0.2.4) unless tagged.

**Routines** (vtable `0x821e8070`, create `0x823be140` -> ctor `0x823be198` on the gimmick base): +0x00 dtor `0x823be298`; **+0x08 Load `0x823be3f0`** (3216 B: texture + time + all geometry); +0x0c Unload `0x823bf080`; +0x10 region slot `0x823bf0b8`; +0x1c Update `0x823bf1d0` (state 0: texture loaded -> Init slot vt+0x60 -> 1; nothing else); +0x24 Draw `0x823bf230`; +0x40 message = base; +0x48 Init `0x823be368` (pivot `+0xec / +0xf0` = (x, y)). **No per-frame motion**: the hands are posed once when the stage loads.

**Load `0x823be3f0`**:
- `dchd_default` shader -> `+0x19c`; texture `data/gimmick/clockhand00/clockhand00.dds` (128 x 128) -> `+0x18c`.
- **Time**: the title's clock struct at `[0x8291d9c8]+0x70` when its flag `+0x80` is set, else the system time (`0x82656638`, a SYSTEMTIME-style record): **m = minute % 60** -> `+0xf8`, **h = hour % 12** -> `+0xf4`.
- **Minute angle** a_m = 2 pi x m / 60; **hour angle** a_h = 2 pi x (h / 12 + m x 0.0016667) (`0x821df750` = 1/12, `0x821dfbe0` = 1/600: the exe advances the hour hand 1/600 turn per minute), both wrapped to [0, 2 pi). Clockwise from 12 o'clock: rotation M(-a) as hammer.md "Frame" (y-up render points (x, y) -> (x cos a + y sin a, -x sin a + y cos a)).
- **Draw quads** (render y up, relative to the pivot): minute hand `+0x11c..+0x138` = M(-a_m) of (-16, 96), (-16, -32), (16, -32), (16, 96) (`0x821f8e70` = -16, `0x821f9290` = 96, `0x821f8d20` = -32, `0x821f89f0` = 16): 32 px wide, 96 px out from the pivot, 32 px tail; hour hand `+0xfc..+0x118` from M(-a_h) of the same local points.
- **Platforms** (shape corrected 2026-11-16, see "Platform quad corners": a +-2 px rectangle on the hand axis, no 4 px push down): **minute in 10..20 or 40..50** (the minute hand roughly horizontal: 3 or 9 o'clock +-5 min) -> flag `+0xe8` bit 2 and the minute platform quad `+0x16c..+0x188` (world: pivot + M(-a_m) of points built from -2 (`0x821f8d40`), -96 (`0x821f9270`) and 0 (`0x821f9280`), i.e. the rectangle +-2 px across the hand axis from the pivot to 96 px out, corner order P1 (-2, -96), P2 (-2, 0), P3 (2, 0), P4 (2, -96)); **hour in 2..3 or 8..9** (raw `0x823bea88..0x823beaf4`, 2026-12-27: but not when the minute hand is a platform on the same side: minute 10..20 leaves only hours 8..9, minute 40..50 only 2..3) -> bit 1 and the hour platform quad `+0x144..+0x160` (same rule with the 56 px length `0x821f9260` = -56).
**Region slot (`0x823bf0b8`, once)**: bit 1 -> the hour quad (shape `+0x13c`, type 3), bit 2 -> the minute quad (shape `+0x164`), each registered as a room object of **kind 1 (one-way floor)** in the cell room of the pivot; then the slot switches itself off (flag `+0xc` bit 0 cleared). So a hand is a platform only when the stage was loaded at such a time, and stays so for the whole visit.

**Draw `0x823bf230`** (one 8-vertex item, white, layer 2, **depth 20000** (`0x82924198`, 5000-chain, initialiser `0x827fccc8`), translated to the pivot): quad 0 = hour hand with texture **u 32..64** when it is a platform (bit 1), else **u 96..128**; quad 1 = minute hand with **u 0..32** when a platform (bit 2), else **u 64..96**; v 0..128 for both. The picture holds dark hands (columns 0..63) and rusty hands (64..127): **a platform hand is drawn dark, a plain one rusty**.

**Collision / hit**: only the one-way platforms above; no hurt region; **not breakable** (no region, no HP, no hit reaction).

**Effects / sounds**: none. **Save / online**: nothing saved; each console uses its own clock (two players can see different hand positions and platforms; no sync).

### Open (roadmap M4/09)
- Corner pairing read 2026-11-16 (see "Platform quad corners"): rectangle +-2 across the hand, pivot to 96 / 56 along it; Sonnet fix 6 built 2026-11-16. Re-checked 2026-12-06 (Opus batch 2): `gimmick_clock_hand.gd` `quad()` uses exactly P1..P4 with the y-down rotation, so nothing is left for the corner pairing; the roadmap line was stale. No new fix.

### Godot fix list (Sonnet; new `godot/gimmicks/gimmick_clock_hand.gd`)
1. `StageObjects`: `clockHand` -> pivot (x, y); read the OS local time once at stage load: m = minute, h = hour % 12.
2. Angles a_m = 2 pi m / 60, a_h = 2 pi (h / 12 + m / 600), clockwise from up.
3. Platforms: minute in 10..20 or 40..50 -> one-way strip along the minute hand (pivot to 96 px, 4 px thick); hour in 2..3 or 8..9 (not on the side of a minute platform) -> strip along the hour hand (56 px). Fixed for the visit.
4. Draw: two 32 x 128 quads (x -16..16, from 32 px behind to 96 px ahead of the pivot) rotated by the angles, texture columns dark (platform) / rusty (not); layer 2 band, depth 20000.
5. Tests (inject the time): 12:15 -> minute platform pointing right, 03:00 -> hour platform, 12:30 -> none; render a few times of day.

### Platform quad corners (Opus, 2026-11-16)
CONFIRMED from the `vmx128.mjs` listing of `0x823be3f0` (stack vectors and the four `0x8236e4f8` point transforms, exe 0.0.2.4). **Corrects the earlier "two lower corners pushed 4 px down" description.** The minute platform (`+0x16c..+0x188`) is built from four local points taken from the constant splats -2 (`0x821f8d40`), -0 (`0x821f9280`), +2 (`0x821f8940`), -96 (`0x821f9270`), in this order: **P1 (-2, -96), P2 (-2, 0), P3 (+2, 0), P4 (+2, -96)** (x across the hand, y along it), each transformed by the rotation matrix of the **positive** minute angle +a_m (`0x8222ada8` on the wrapped angle `f31`; the drawn hand quads use the negated angle, the render space there is y up) and added to the pivot (`0x824d3cb8`). In the world y-down frame the rotation is `(x, y) -> (x cos a - y sin a, x sin a + y cos a)`, so the strip lies **exactly on the drawn hand axis**: a rectangle **4 px wide (+-2 across the axis) from the pivot to 96 px out** (the hand tip is (96 sin a, -96 cos a) in world y-down, the same as the rendered hand). The hour platform (`+0x144..+0x160`) is the same with **-56** (`0x821f9260`) in place of -96 and a_h: P1 (-2, -56), P2 (-2, 0), P3 (+2, 0), P4 (+2, -56). There is **no 4 px push down**; the 4 px is the width across the hand (1-px lines only through the one-way test in the Godot strip).

**Godot fix list (Sonnet; `gimmick_clock_hand.gd`)**: 6. Build both platform quads as the rectangle +-2 px across the hand axis, pivot to 96 / 56 px along it (corner order above), using the hand angle with the y-down rotation `(x cos a - y sin a, x sin a + y cos a)`; drop the "strip + 4 px down" shape and the missing -2 offset; keep the one-way kind 1 registration. Update `clock_hand_test.gd` (corner coordinates for a few times).

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built 2026-11-14): every vtable routine of the class and its child objects, each FAITHFUL / INFERRED / NOT BUILT with its Godot function
- [x] 2. Spawn and data (built 2026-11-14): set.dat fields (type, p1..p3, pairs / links), Init, facing, mode filter (N / H / S), what each param value does
- [x] 3. State machine (built 2026-11-14: static after load)
- [x] 4. Collision (corner pairing read 2026-11-16, re-checked 2026-12-06) (built 2026-11-14; quad corners = a +-2 px rectangle on the hand axis built 2026-11-16, fix 6): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (built 2026-11-14: none, time-driven)
- [x] 6. Hit and break (RE done: no region, not breakable)
- [x] 7. Effects (RE done: none)
- [x] 8. Draw (built 2026-11-14)
- [x] 9. Sounds (RE done: none)
- [x] 10. Save / persistence (RE done: none; per-console clock)
- [x] 11. Docs (this doc + FACTS line; open item on the roadmap)
- [x] 12. Render + test (built 2026-11-14: test green, render looked at; not seen in play)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - None INFERRED. Hand motion / rate re-verified 2026-12-14 (C.5, Load `0x823be3f0`): **no per-frame motion** (angles computed once at load); minute = buffer `+0x0a % 60` -> `+0xf8`, hour = buffer `+0x08 % 12` -> `+0xf4`; minute angle `2 pi x m/60` (lines 242512-520), hour angle `2 pi x (h/12 + m/600)` — CONFIRMED. The title clock struct `[0x8291d9c8]+0x70` **is read** in Load (a 16-byte SYSTEMTIME copy, same layout as the OS time, used when flag `[0x8291d9c8]+0x80` is set, line 242504); the one **unread** item is only the **writer** of flag `+0x80` (a global-manager / net-clock trace, not the gimmick body). Shipped reads the OS local time only (`time_override` is a test hook); both clock faces, the hand maths, the +-2 px platform rectangles (fix 6) and the one-way registration are CONFIRMED.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::ClockHand`** (`_ZTVN5Gimic9ClockHandE`, 8 own rows incl. 2 dtors) on `Gimic::Base`; no child / effect classes. Own: 3 `Initialize` (`0x003b836c`) = Xenon Load `0x823be3f0` (texture + time + all geometry in one routine, as the doc says); 4 `Terminate` (`0x0033ad60`) = Unload `0x823bf080`; **5 `PreUpdate` (`0x003351bc`) = region slot `0x823bf0b8` (once)**; 8 `PostUpdate` (`0x0033ae2c`) = Update `0x823bf1d0` (state 0 only); 10 `Draw` (`0x003745f0`) = `0x823bf230`; 19 `SetParameter` (`0x003311c8`) = Init `0x823be368`. Slot shift as PushBox.md. No `ReceiveMessage` / `NetReceiveMessage` override = the Xenon message slot = base and no online slot (each console uses its own clock, as the doc says). Not breakable: no hit override.
  - [x] c. More the demo can give for this file: `Gimic::ClockHand::Initialize` (`0x003b836c`) is a named structural cross-check of the time source: it should name the clock singleton behind the Xenon title-clock struct `[0x8291d9c8]+0x70` / flag `+0x80` and show whether the PS3 build reads anything but the system time (the one unread item). No shader / data.
  - [x] d. Settled here: (1) PS3 class + method names for all 6 non-dtor overrides (INFERRED PS3 names by slot - 1, agreed by the Xenon routines; recorded in b). (2) Hand motion / rate re-read from Xenon 2026-12-14 (C.5): posed once, no per-frame motion; minute `2 pi x m/60`, hour `2 pi x (h/12 + m/600)`; CONFIRMED. The title-clock struct `[0x8291d9c8]+0x70` itself is read in Load (a 16-byte SYSTEMTIME copy). Left open with a reason: the **writer** of flag `+0x80` (a Xenon global-manager / net-clock trace, not the gimmick body; the PS3 `Initialize` can only name it; shipped system time is right whenever the flag is clear, which is every ordinary play).

Read against the original side by side 2026-12-27 (M8/06): load `0x823be3f0`, region slot `0x823bf0b8`, update `0x823bf1d0`, draw `0x823bf230` in raw code. Fixed: the hour hand is no platform on the side where the minute hand is one (`0x823bea88`; ours at 15:20 made both). Rest same.
