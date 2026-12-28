# lightningWeather (level object): storm sky of chapter 6 (clouds, lightning, thunder)

Gimmick class `lightningWeather` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x82396888`, name fn `0x82396878`. **RE complete (Opus, 2026-11-14)**; built 2026-11-14 (Sonnet, build list below). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_08 (1). Hard sets: 00_08 (1). Survival sets: -.
- 00_08 index 31 at (0, 0), no params, **child of searchSwitch index 30** (box (1536, 724) 30 x 90, mode 0 = any player, co-op flag p3 = 1; [searchSwitch.md](searchSwitch.md)). The position is not used.

## Godot
Built 2026-11-14 (Sonnet): `godot/gimmicks/gimmick_lightning_weather.gd` (`GimmickLightningWeather`: states 0 / 1 / 2, step list with the four patterns + intro, cloud mover, rain loop, draw), registered in `stage_objects.gd` (`lightningWeather`, linked as the child of its searchSwitch: `triggered` -> `stop()`). Test `tests/gimmicks/lightning_weather_test.gd` (49 checks), render `tests/tools/lightning_weather_render.gd` (looked at: far picture + clouds, intro flash with the silhouette, bolt, after stop). Draw: a `CanvasLayer` at layer -9 (just above the StageLoader far layer -10) holds the clouds and the brightest step (screen = picture stretched to the viewport); the silhouette is a world sprite at (0, 0) at z 55 (above the effects band). **Open:** (the runtime depth globals were INFERRED here; CONFIRMED later in this doc: clouds / flash above the far picture, silhouette above everything in layer 5); stage flag 0x20 = `PlayerCamera.intro_state != 6`; stage flag 0x1000 "stage sound on" = always on; the rain loop is a positional player that follows the view centre (the exe loop is non-positional; `SePlayer` has no non-positional loop). The cloud's 0.1 / 0.2 / 0.3 px steps are applied per 1/60 s of dt (the exe has no dt). Not seen in play.

## RE (Opus, 2026-11-14)
CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` / `vmx128.mjs` listings (exe 0.0.2.4) unless tagged.

**Routines** (vtable `0x821e6860`, alloc 0x180, create `0x82396888` -> ctor `0x823968e0` on the gimmick base `0x823722d8`): +0x00 dtor `0x823969f8`; +0x08 Load `0x8238b288` (shared with cloud: draw-depth handle `+0xfc` = `0x824732e0()`); +0x0c release `0x82396d18` (frees the 7 textures, stops the rain loop); **+0x1c Update `0x82396db8`**; **+0x24 Draw `0x82397860`**; **+0x40 message handler `0x82396d88`**; the rest are base slots (no region slot, no hit slot, no online receive). Helpers: texture loader `0x82396b50`, step kinds `0x823985f0` (0 flash) / `0x823986e0` (1 bolt) / `0x823988e8` (2 thunder clap), cloud mover `0x823983f8`.

**Ctor fields**: state `+0xe4` = 0; strike timer `+0xe8` = 0, strike interval `+0xec` = 0; cloud timer `+0xf0` = **15**; **active `+0xf4` = 1**; rain-loop SE handle `+0xf8` = -1; loader state `+0x100` / index `+0x104` = 0; texture handles `+0x108..+0x120` (7) = -1, texture info `+0x124..+0x13c` = 0; step list (vector) `+0x144 / +0x148 / +0x14c` = empty; **3 clouds** `+0x150`, stride 0x10 {x, y, alpha (int), scale}: (1311, -511), (1216, -518), (1280, -438) (`0x821d66bc..`), alpha 255, scale 1.0.

**Textures (`0x82396b50`, Update state 1)**: one per frame, `data/gimmick/thunder/<name>.dds`, names `0x821d669c`: 0 `thunder_white` (1856 x 1056), 1 `thunder_black` (3712 x 2112), 2 `lightning00` (320 x 784), 3 `lightning01` (320 x 832), 4..6 `clowd00..02` (480 x 368, 576 x 432, 288 x 224). Waits until each is resident, then returns true.

**Message `0x82396d88`**: **0x209 -> active `+0xf4` = 0** (once; nothing turns it back on); others -> base `0x82372518`. Sender: the parent searchSwitch when a player enters its box (`0x823a4d58` sends 0x209 to its children). So **the storm stops for good the first time a player touches the box at (1536, 724)**.

**Update `0x82396db8`** (state `+0xe4`):
- 0 -> 1.
- 1: load the textures; when done: clear the step list, queue the **intro pattern** (below), strike timer = 0, interval = (rand % 31) x 0.1 + 3 (`0x821037d8`, `0x821be748`), Init slot vt+0x60, -> 2.
- 2, every frame:
  - **Step list empty** and **active**: strike timer += dt; when it reaches the interval: queue one **random pattern** (`0x825c08c8(0, 4)` = rand % 4 + 0 = 0..3), timer = 0, new interval = (rand % 31) x 0.1 + 3 = **3.0..6.0 s**.
  - **Steps queued**: every step's own clock += dt and its kind routine runs; a step that returns true is freed and removed. All queued steps run at the same time (each waits its own delay). Steps finish even after 0x209 (only new patterns stop).
  - Cloud mover `0x823983f8` (below).
- Every state: **rain loop**: while active, when the handle is -1 or the cue stopped (`0x82591bf0`), it is restarted: `0x82591790(0x170)` = **SE_BG_THUNDER1** (368, non-positional) if the stage flag `[0x8291d9c8]+8` bit 0x1000 is set (the **stage SE enable** flag, CONFIRMED 2026-12-06, "Reads of 2026-12-06": set by the game flow `0x82479998` at its intro state 8 together with 0x20, cleared by the stage teardown `0x8247c4e0`); when inactive, a playing handle is stopped (`0x82591ab8(handle, 0)`).

**Pattern steps** (alloc 0x24 each: `[0]` sub-state, `[1]` clock, `[2]` **delay a**, `[3]` **duration b**, byte `[4]` kind, byte `[0x11]` silhouette flag, `[5]` texture, `[6]` x, `[7]` y, `[8]` alpha). r = a fresh random uint each time (`0x825c09a8` vt+0x10); "r%n" values x 0.1:
| pattern | steps {kind, a, b} (s) |
|---|---|
| intro (once, fixed) | {0, 3.4, 0.6}, {0, 4.0, 0.6}, {1, 4.8, 1.0}, {2, 5.0, 0} |
| 0 | {0, 0, 0.4 + 0.1 (r%9)}, {1, 1.2, 0.3 + 0.1 (r%5)}, {2, 1.2 + 0.1 (r%5), 0} |
| 1 | {0, 0, 0.2 + 0.1 (r%11)}, {0, 0.4, 0.2 + 0.1 (r%11)}, {1, 1.6 + 0.1 (r%5), 0.2 + 0.1 (r%7)}, {2, 2.2 + 0.1 (r%5), 0} |
| 2 | {1, 0, 0.2 + 0.1 (r%5)}, {2, 1.0 + 0.1 (r%5), 0} |
| 3 | {1, 0, 0.2 + 0.1 (r%5)}, {1, 0.7, 0.4 + 0.1 (r&3)}, {2, 1.0 + 0.1 (r%5), 0}, {2, 1.7 + 0.1 (r%5), 0} |
(Constants `0x821c06c4` 0.4, `0x821c0710` 1.2, `0x821c1240` 0.3, `0x82103d38` 0.2, `0x821ca718` 1.6, `0x821dfc28` 2.2, `0x82103bc8` 0.7, `0x821de35c` 1.7, intro `0x821dfe58` 3.4, `0x821c5144` 0.6, `0x821c070c` 4.0, `0x821dfa80` 4.8, `0x821d8700` 5.0.)

**Step kinds** (each: sub-state 0 waits until clock >= a, then clock = 0):
- **0 flash** (`0x823985f0`): texture 0 (thunder_white), x = y = 0, alpha 255, **silhouette flag `[0x11]` = stage flag `[0x8291d9c8]+8` bit 0x20** (on only during the stage intro: the game flow `0x82479998` sets it at state 8 and clears it at state 10 when the timer starts (`& ~0x60 | 0x40`)); then alpha = (b - clock) / b x 255 (`0x821ddf30`) until clock >= b -> alpha 0, done.
- **1 bolt** (`0x823986e0`): texture **2 or 3** (r & 1 picks lightning00 / lightning01), alpha 255, **x = r % (P_w - 320)** (`0x821db778`), **y = -(r % trunc(P_h x 0.3))** (`0x821c1240`, `0x821030c8` = -1), where P = the stage picture size (`0x82592800` / `0x82592868` = the bg image's width / height, 3712 x 2112 on 00_08); flag 0; then the same linear fade over b.
- **2 thunder clap** (`0x823988e8`): after the delay (b = 0): `0x82591790(0x171)` = **SE_BG_THUNDER2** (369, non-positional) if stage flag bit 0x1000; done.

**Cloud mover `0x823983f8`** (every frame in state 2): active: cloud timer = min(timer + dt, 15), targets = the start points (1311, -511), (1216, -518), (1280, -438); inactive: timer = max(timer - dt, 0), targets **x = 2311, 216, 2280** (`0x821df704..`), y unchanged. Each cloud moves **per frame (no dt)** toward its target by **0.1 / 0.2 / 0.3** (`0x821d66d4..`) on x and y, clamped at the target. Alpha = trunc(min(timer, 12) / 12 x 255); while timer <= 12: scale = 1 + 0.5 x (12 - timer) / 12. So after 0x209 the clouds hold for 3 s (15 -> 12), then fade out over 12 s while growing to 1.5x and drifting sideways (0.1..0.3 px per frame = 6..18 px/s at 60 fps).

**Draw `0x82397860`** (while vt+0x54 and vt+0x4c):
1. **Clouds** (textures 4, 5, 6; skipped while alpha 0): screen-space quads on **layer 0 STATICBG** (the far backdrop layer, [STAGES.md](../STAGES.md) "Draw order"), packet blend `0x10706` normal alpha, flags `|0x1c0`, depth `[0x82922848]` + 100 (`0x821c4464`). Mapping: the stage picture (P_w x P_h) is stretched onto the screen (W x H), like the far picture: centre = (x W / P_w, -y H / P_h) from the screen's top-left (y < 0 = down), size = (tex_w W / P_w, tex_h H / P_h) x scale, centred on that point (listing `0x82397cd0..0x82397d40`: x -+ half width, y +- half height), vertex colour white with the cloud alpha, UV half-texel inset.
2. **Flash / bolt**: of all queued steps only the one with the **largest alpha** is drawn (ties: the first): its texture, top-left at (x W / P_w, -y H / P_h) on screen, size (tex_w W / P_w, tex_h H / P_h), **x2 for texture 0** (`0x821d8f38`: the 1856 x 1056 white fills the whole screen), layer 0, depth `[0x82922848]` + 200, normal alpha, white x alpha. Identity matrix (no scale).
3. **Silhouette**: when any queued step with the silhouette flag has alpha > 0: `thunder_black` (3712 x 2112 = the 00_08 stage size; a black castle silhouette matching the bg / fg pictures) via `0x824739e8` on **layer 5 FRONT** at depth `[0x82922888]`, corners (-viewW / 2, viewH / 2) .. (+tex size): the same origin the stage bg / fg use in `0x82593788`, so it covers the stage **world-aligned at (0, 0), 1:1**, in front of players and enemies; alpha = the largest alpha among the flagged steps.
- (Runtime depths: read 2026-11-16, 15000 / 30000, see the depth section below; the order above is CONFIRMED.)

**Collision / interaction / hit (rule 9)**: none: no region slot, no hit slot, no room object; **not breakable** (no hit box, no HP). Only interaction: the 0x209 from the parent searchSwitch.

**Effects**: the step objects are owned by the list and freed when done or with the object (`0x82396a50` dtor frees the list).

**Save / persistence**: nothing saved: a stage restart rebuilds the object (active, clouds in place, intro pattern again). Online: no sync; each console runs its own random strikes (ours compares and resyncs its random values, M5/35 ADDR-2, waits for V); the searchSwitch's 0x209 fires on each console from the player in its box (co-op p3 = 1 also relays to the parent, searchSwitch.md).

### Godot build list (Sonnet; new `godot/gimmicks/gimmick_lightning_weather.gd`)
1. `StageObjects`: `lightningWeather` -> the node (position unused); link it as the child of its parent searchSwitch so the switch's `triggered` (0x209) calls `stop()` (active = false, once).
2. Timers / patterns exactly as above: intro pattern queued on spawn (the exe waits for the texture load: start the clocks on the first update), then random patterns 0..3 when the list is empty and active, interval (rand % 31) x 0.1 + 3 s; steps run in parallel with own clocks, removed when done; patterns stop on `stop()` but queued steps finish.
3. Draw in the far backdrop CanvasLayer (the one that stretches `_far.png` to the viewport), above the far picture: clouds (centred quads, alpha / scale from the cloud timer, per-frame 0.1 / 0.2 / 0.3 px steps in stage-picture units), then the brightest step's flash (texture 0 at x2 fills the viewport) or bolt (top-left at (x, y) mapped by viewport / picture size). P = stage bg picture size (3712 x 2112 on 00_08).
4. Silhouette: `thunder_black` as a world sprite at (0, 0), drawn in front of the layer-3 actors (z above players / enemies / fg), alpha = the brightest flagged flash, flag = the stage intro running (`PlayerCamera.intro_state != 6`; exe: stage flag 0x20 is set at stage-flow state 8 together with the creation of the intro camera and cleared at state 10, which follows as soon as state 9's intro step returns 1 = intro state 6 ([COOP.md](../COOP.md) "Start (flag 0x40)", `0x82479998`, jump table `0x821df530`); so "intro camera exists and has not reached state 6" = Godot's `intro_state != 6` with the default 6 before the intro: CONFIRMED by that cross-read 2026-11-16, Opus batch 4).
5. SE: `SE_BG_THUNDER1` (368) loop restarted whenever it is not playing while active, stopped on `stop()`; `SE_BG_THUNDER2` (369) per clap step. Both non-positional.
6. Tests: interval range 3.0..6.0, intro step timings (flash at 3.4 / 4.0 s, bolt at 4.8 s, clap at 5.0 s), fade alpha = (b - t) / b x 255, bolt x / y ranges, brightest-step pick, stop() halts new patterns + rain loop + cloud drift to (2311, 216, 2280) and fade after 3 s, not breakable, node frees its steps on removal. Render: clouds, a flash, a bolt, the intro silhouette, after stop.

### Runtime depths (Opus, 2026-11-16)
`[0x82922848]` = **15000.0** (clouds + flash get +100 / +200: 15100 / 15200 in layer 0 STATICBG, whose `_far` picture is at 10000, so they are **above the far picture**: CONFIRMED order), `[0x82922888]` = **30000.0** (the silhouette, layer 5 FRONT, in front of every layer-3 sprite: players 15000 + slot, enemy shots 24934). The old INFERRED order is confirmed.

### Reads of 2026-12-06 (Opus, gimmick INFERRED batch 2; full .text scan of `lwz [0x8291d9c8]` -> `lwz +8` -> bit test / write, listings `0x82599310`, `0x8247c7b8..0x8247c7d8`, COOP.md "Start (flag 0x40)")
- **Bit 0x1000 = stage SE enable** (CONFIRMED): every SE play entry tests it first (`0x82599310` / `0x82599354..`: `0x82599338`, `0x8259937c`, `0x825993d8`, `0x82599434`, `0x82599488`): when the stage flags exist and bit 0x1000 is clear, the call returns -1 (no sound) unless its force byte (third argument) is set. Other readers: this class (rain loop `0x823977f0`, clap `0x82398988`), the chest (`0x823a9900`), `0x822d87a0`, `0x8244f3dc`, `0x8252ccf0`. Writers: the game flow state 8 (`ori 0x1020`, `0x8247a6cc`) sets it when the stage intro starts; the stage teardown `0x8247c4e0` (called from the game flow `0x82479998` and `0x82479568`) clears it (`rlwinm 0, 20, 18` at `0x8247c7d0`, with `+0x94` = 2). So gameplay SEs (and the storm's rain / thunder) sound from the intro start until the stage is torn down, and are muted while the stage loads.
- **Bit 0x20 = stage intro running** (CONFIRMED): set with 0x1000 at game flow state 8 (intro camera created), cleared at state 10 (`& ~0x60 | 0x40`, COOP.md); the scan finds **one reader**: this class's flash silhouette flag (`0x8239865c`).
- Godot: `sound_on` = true for the gimmick's whole life (the gimmick only updates in a running stage, which starts with the intro: same as the exe's window) and `_intro_flag()` = camera `intro_state != 6` (= flag 0x20): both match; only the header comments still say INFERRED (fix 7).
- Rule 9: not an enemy-owned object (no box).

### Godot fix list 2 (BUILT 2026-12-06, godot 0d9aa9d; Sonnet; Opus read 2026-12-06; `godot/godot/gimmicks/gimmick_lightning_weather.gd`)
7. Comment only: header lines 10-11 and `sound_on` / `_intro_flag`: stage flag 0x1000 = the stage SE enable (CONFIRMED: every SE play entry `0x82599310..` mutes without it; set at the intro start, cleared at the teardown), 0x20 = stage intro running (CONFIRMED, only reader = this flash); drop "INFERRED" for both (keep it for the runtime depth globals only if still unread).

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built 2026-11-14)
- [x] 2. Spawn and data (built 2026-11-14)
- [x] 3. State machine (stage flags read 2026-12-06: 0x1000 = stage SE enable, 0x20 = stage intro running; fix 7 comment only) (built 2026-11-14)
- [x] 4. Collision (built 2026-11-14)
- [x] 5. Interaction (built 2026-11-14)
- [x] 6. Hit and break (built 2026-11-14)
- [x] 7. Effects (built 2026-11-14)
- [x] 8. Draw (built 2026-11-14; runtime depths 15000 / 30000 read 2026-11-16; intro-flag mapping confirmed 2026-11-16 against the stage-flow states 8..10)
- [x] 9. Sounds (built 2026-11-14)
- [x] 10. Save / persistence (built 2026-11-14)
- [x] 11. Docs (this doc + FACTS line; INFERRED items on the roadmap)
- [x] 12. Render + test (built 2026-11-14: lightning_weather_test, lightning_weather_render)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Runtime depth globals `[0x82922848]` = 15000 / `[0x82922888]` = 30000 (were INFERRED, CONFIRMED 2026-11-16): shipped = clouds + flash 15100 / 15200 in layer 0, silhouette 30000 in layer 5.
    - Stage flags 0x1000 (SE enable) and 0x20 (intro running) (were INFERRED, CONFIRMED 2026-12-06, fix 7 comment only): shipped = `sound_on` true for the gimmick's life, `_intro_flag()` = camera `intro_state != 6`.
    - Pattern RNG (rand % n x 0.1 steps) and cloud mover (per frame, no dt): values CONFIRMED, RNG draws are Godot's.
    - No `INFERRED` items.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::LightningWeather`** (8 rows incl. 2 dtors): Initialize (3) -> Xenon +0x08 Load (shared, textures state 1); Terminate (4) -> +0x0c release (7 textures, rain loop stop); PostUpdate (8) -> +0x1c Update (states 0..2, pattern steps, cloud mover, rain loop); Draw (10) -> +0x24 (clouds, flash, bolts, silhouette); ReceiveMessage (17) -> +0x40 (0x209 -> active off); SetParameter (19) -> +0x48 Init (no params in the data). No PreUpdate, UpdateSerial, NetReceiveMessage override = Xenon none (no region slot, no online slot). Godot `gimmick_lightning_weather.gd` states 0 / 1 / 2 + step list + `stop()` agree. Child classes: none (steps are plain structs).
  - [x] c. More the demo can give for this file: none: every routine and value is already read from the exe (patterns, step kinds, cloud mover, depths, SE ids); the PS3 class only repeats the slot set.
  - [x] d. Settled here: nothing new. Left open (with reasons): nothing INFERRED left that the demo could settle; remaining items are Godot RNG draws only.

Read against the original side by side 2026-12-27 (M8/06): update `0x82396db8` with its steps, clap `0x823988e8` in raw code: same as ours. The rain and the clap have no point (`0x82591790`).
