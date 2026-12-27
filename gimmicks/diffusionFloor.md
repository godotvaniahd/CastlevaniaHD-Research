# diffusionFloor (level object): debris kicked up by players in floor zones

Gimmick class `diffusionFloor` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x8238c548`, name fn `0x8238c538`. **RE (Opus, 2026-11-13): everything read except the slope-tile branch of the bouncing particles (Open)**; nothing built (fix list below). Purely cosmetic: no collision, no damage. Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_05 (1), 00_08 (1). Hard sets: the same (identical). Survival sets: -.
- One object per stage at (0, 0) whose params are **records of five words {kind, x1, y1, x2, y2}** (zone rect in world px): 00_05 object 75: 13 zones of kinds 2 / 3; 00_08 object 33: 34 zones, kind 0 (21, mostly floor strips) and kind 1 (13).

## Godot
Built 2026-11-13 (Sonnet, fix list 1-5): `godot/gimmicks/gimmick_diffusion_floor.gd` (`GimmickDiffusionFloor`), registered as `diffusionFloor`; zones, 140-sprite pools per group (layer 3 depth 5000: `DrawOrder.layer_depth(3, 5000)`), per-player records with the 0.5 s cooldown / 20 px re-arm, burst tables, kind 0 flat step, kinds 1..3 bounce step on `StageHit.ray_cast`, alpha 0x80 / fade. **Slope branch read from the listing 2026-11-14** (`0x8238e498`): the point is under the surface when ly (= 15 - y&15) <= the line at lx (= x&15); surface angles 135 (0x45) / 112.5 (0xa5, 0x85) / 101.25 (0xf5..0xc5) / 67.5 (0xa1, 0x81) / 78.75 (0xf1..0xc1) / 45 (0x41) from the constants `0x821dfcdc..ec`, `0x821d8028`; reflected direction = 2 x surface - reversed incoming, speed x 0.4. **The tests run in the exe order (listing `0x8238e930..0x8238eae8`: 0x45, 0xa5, 0x85, 0xf5, 0xe5, 0xd5, 0xc5, 0x41, 0xa1, 0x81, 0xf1...), so every tile with bits 0x41 / 0x45 is caught by the earlier test: the 101.25 (0xf5 / 0xe5 / 0xd5 / 0xc5) and 78.75 (0xf1..0xc1) branches are unreachable (as built).** Test `tests/gimmicks/diffusion_floor_test.gd`, render `tests/tools/diffusion_floor_render.gd`. **Player state mapping (pass 2, built 2026-11-14)**: `Player.exe_state` / `exe_prev_state` (`_track_exe_state`, every tick before the input step; vt+0x3c0 / vt+0x3c4): walk pressed from idle = 2 for the OPD 2 length (33 ticks, Soma's; other characters INFERRED the same), then 3; the walk out of a light landing 0x11 toward the facing = 0x15 for the OPD 98 length (38 ticks), then 3; air states 0xb / 0xe / 0xc / 0xf / 0x16 / 0x10 / 0xd from `Player.Air`; idle landing straight from 0xb gives state 1 with previous 0xb = strength 3 (`strength_of(s, prev)`; **wrong reading, corrected 2026-12-04: the exe's strength 3 is idle with a pending jump request = the take-off from standing, fix 9 below**); the floor reads these ids (a stand-in without them falls back to `exe_state()`). Walk stop (state 4, OPD 4) is not modelled: the exe has it between walk and idle, it never matters for the table except that a jump landing is read as state 1 directly. Raise loop and random draws read 2026-12-06 ("Reads of 2026-12-06"; draws match, raise loop = Sonnet fix 10). Not seen in play.

## RE (Opus, 2026-11-13)
CONFIRMED from `re/xe_decompiled.c`, `QF.py` decompiles of the functions without .pdata (`0x8238d460`, `0x8238d8b8`, `0x8238db80`, `0x8238deb0`, `0x8238e1d8`, `0x8238ee00`, `0x8238ee78`) and `default.pe` constants (exe 0.0.2.4).

**Routines** (vtable `0x821e6090`, create `0x8238c548` -> ctor `0x8238c5a0` on the gimmick base): +0x00 dtor `0x8238c670`; +0x08 Load `0x8238cbf0` (six per-player records); +0x0c `0x8238cc70`; +0x1c Update `0x8238ccd8`; +0x24 Draw `0x8238d018`; +0x40 message handler `0x8238ccc0` (swallows 0x209, else base); +0x48 Init `0x8238c840`. Helpers: sprite loader `0x8238c970`, zone ctor `0x8238d0b0`, re-arm `0x8238d1e8`, burst `0x8238d460`, particle start `0x8238e1d8` with per-kind setup `0x8238d8b8` (kind 0) / `0x8238db80` (kinds 1, 2) / `0x8238deb0` (kind 3), particle steps `0x8238e2d0` (kind 0) / `0x8238e498` (kinds 1..3), particle draw `0x8238ecd0`, free-sprite pick `0x8238ee00`, random `0x8238ee78` (the shared RNG `0x825c09a8` vt+0x10).

**Init `0x8238c840`**: one zone record per 20 bytes {kind (0 / 1 / 2 / >=3 -> 3), rect (x1, y1)..(x2, y2) as floats} into the zone list `+0xf4..+0xfc`; kind flags `+0xe9`: kind 0 -> bit 0, kind 1 -> bit 2, kinds 2 / 3 -> bit 1.

**Sprite pools (`0x8238c970`, Update state 1)**: for each kind flag set, **140 OPD sprites** of `data/gimmick/` + table `0x821d6dc8`[group]: **group 0 `maobj0/p_maobj0.opd` (zone kind 0), group 1 `laaob/p_laaob0.opd` (kinds 2 / 3), group 2 `bijou0/p_bijou0.opd` (kind 1)**; each particle slot (0x4c B) holds its sprite, layer 3, **depth 5000 + i x 0.01** (`0x828f7778`, behind enemies and players). Then the Init slot vt+0x60, state 2.

**Per-player records** (`+0x104..+0x118`, one per player slot 0..5: {slot, state, cooldown, x, y, ready = 1}).

**Trigger (Update state 2, each player slot with a live player)**: when its record is ready and the player position (`0x82448998`) lies inside a zone rect, the player's DLL state s (vt+0x3c0) gives a **strength**: s 1 with vt+0x3c4 (requested state) == 0xb -> 3; s 2 or 0x15 -> 1; s 3 or 5 -> 2; s 6, 10 or 0x11 -> 3; s 0x12 -> 4; s 0x13 or 0x14 -> 5; others 0 (no burst). Strength > 0: **burst** at the player position with the zone's kind, then the record: cooldown 0.5 s, ready 0, state = s, point = the player position.
**Re-arm (`0x8238d1e8`, every update per record)**: cooldown -= dt (floor 0); the stored state is cleared when the player's state is no longer 2, 5, 0xb or 0x11..0x15 or has changed; while the cooldown runs it is zeroed when the player is more than 20 px from the stored x (the y part of that test compares against y - 15 on both sides, so it practically always passes); cooldown 0 and state cleared -> ready.
So one burst per landing / dash / jump-type state entry, with at most one per 0.5 s while the player stays in the same state near the same spot. (The state numbers are the player DLL states; their names are not traced here.)

**Burst (`0x8238d460`, (x, y), kind, strength)**: y is first raised to the first pixel row above that is not solid (tile & 3 == 0, rows y .. y - 15; all 16 solid -> y unchanged, read 2026-12-06). Particle count by kind and strength (random r):
| kind (group) | s 1 | s 2 | s 3 | s 4 | s 5 | frame / anim id |
|---|---|---|---|---|---|---|
| 0 (maobj0) | 0..1 | 1..2 | 2..4 | 2..4 | 13..20 | r & 3, then +1 (mod 4) per particle (anim ids) |
| 1 (bijou0) | 1..2 | 1..2 | 2..4 | 2..4 | 20..24 | r & 7, then +1 (mod 8) (frames) |
| 2 (laaob) | 1..2 | 1..2 | 1..3 | 2..4 | 18..22 | table `0x821d6dd4` = frames 0x24..0x2a, cycling from r % 7 |
| 3 (laaob) | 1..2 | 1..2 | 1..3 | 2..4 | 20..24 | table `0x821d6df0` = frames 0x13..0x1d, cycling from r % 11 |
Each takes a free sprite of its group (none free -> the burst stops).

**Particle start (`0x8238e1d8` + per-kind setup)**: origin (x, y - r % 5), age 0, t 0, scale 1, anim clock rand(0..0.999) s; launch **angle a in degrees and speed v**:
- kind 0: life **0.8..1.5 s** ((r & 7) x 0.1 + 0.8); a = 20..160 (r % 141 + 20); v: s 1..3 -> 26..30, s 4 -> 36..39, s 5 -> a = 30..150, v = 36..54; time scale k = 4..12 when v > 36 and 45 <= a <= 135, else 4..8; no bounce, no spin.
- kinds 1 / 2: life **0.7..1.3 s**; sprite rotation rand(0..359) deg, spin 0.1 - (r % 21) x 0.01 (per update, sign flips on bounces), **bounce factor 0.4**; a = 10..170; v: s 1..3 -> 19.0..19.5, s 4 -> 22.0..23.0, s 5 -> 29.0..39.0 (0.1 steps); k = 6..8 when v > 29 and 45 <= a <= 135, else 4..6.
- kind 3: as kinds 1 / 2 but **bounce 0.6**; v: s 1..3 -> 21.0..21.5, s 4 -> 24.0..25.0, s 5 -> 31.0..51.0; k = 5..9 when v > 31 and 45 <= a <= 135, else 5..7.

**Particle step** (age += dt; age >= life -> free): t += k dt; **y = y0 - (v sin a x t - 4.905 t^2)**, **x = x0 + v cos a x t x c** (c = 0.4 kind 0, 0.7 kinds 1..3), integer positions.
- kind 0 (`0x8238e2d0`): once the particle starts to fall (new y below the old) k becomes 2 (it sinks slowly); no tile test; group-0 sprites advance their anim.
- kinds 1..3 (`0x8238e498`): a line test (`0x823c37d0`, mode 3) from the old to the new point; on a hit with a non-slope tile (tile & 0xc0 == 0): v *= bounce, t = 0, origin = the hit point, a = the mirror of the incoming direction about the surface (tries both reflections against the tile flags, picks one at random when both are free), spin reversed when the new a crosses 90 / 270 deg; stops bouncing below v 5.

**Draw (`0x8238d018` -> `0x8238ecd0` per live particle)**: colour white with alpha: first 0.2 s **0x80** (half), last 0.2 s fading 255 -> 0 ((life - age) x 1275), else opaque; group 0 drawn as an anim (`0x823d31c8`, anim id), groups 1 / 2 as a still frame (`0x823d2648`, frame id) rotated by the spin.

**Collision / hit / sounds / save**: none (no region, no room object, no SE); not breakable (nothing to hit); nothing saved; no online slot (each console spawns its own particles from the players it sees).

### Reads of 2026-12-06 (Opus, gimmick INFERRED batch; listings `0x8238d460`, `0x8238d8b8`, `0x8238db80`, `0x8238deb0`, `0x8238e1d8`, `0x8238ee78`)
- **Random source** (CONFIRMED): `0x8238ee78` = the shared RNG `0x825c09a8` vt+0x10, an unsigned 32-bit integer r; every draw below is `r % n` (`divwu` / `mulli` / `subf`) or `r & mask` (`clrlwi`), converted to float after the integer step.
- **Burst raise loop** (CONFIRMED, `0x8238d4ac..0x8238d508`): n = 0..15: tile = `0x823c31d8(world, int x, int y - n)` (no world -> 0); the first n with (tile & 3) == 0 -> **y -= n** (the float y keeps its fraction); **if all 16 rows are solid the loop exits through `0x8238d4f0` and y is not changed**. Godot raises by 16 in that case and works on `int(pos)` from the start. Fix 10.
- **Integer draws** (CONFIRMED, all match the Godot build): counts kind 0: s1 r & 1, s2 (r & 1) + 1, s3 / s4 r % 3 + 2, s5 (r & 7) + 13; kind 1: s1 / s2 (r & 1) + 1, s3 / s4 r % 3 + 2, s5 r % 5 + 20; kind 2: s1 / s2 (r & 1) + 1, s3 r % 3 + 1, s4 r % 3 + 2, s5 r % 5 + 18; kind 3: as kind 2 but s5 r % 5 + 20 (other strengths: count 0); first frame r & 3 / r & 7 / r % 7 (table `0x821d6dd4`) / r % 11 (table `0x821d6df0`), drawn after the count. Particle start: origin y - r % 5. Kind 0 (`0x8238d8b8`): anim clock (r % 1000) x 0.001, life (r & 7) x 0.1 + 0.8, a = r % 141 + 20 (s5: r % 121 + 30), v = r % 5 + 26 (s1..3) / (r & 3) + 36 (s4) / r % 19 + 36 (s5), k = r % 9 + 4 when v > 36 and 45 <= a <= 135, else r % 5 + 4. Kinds 1 / 2 (`0x8238db80`): clock as kind 0, life (r % 7) x 0.1 + 0.7, rotation r % 360, spin 0.1 - (r % 21) x 0.01, a = r % 161 + 10, bounce 0.4, v = (r % 6) x 0.1 + 19 / (r % 11) x 0.1 + 22 / (r % 101) x 0.1 + 29, k = r % 3 + 6 when v > 29 and 45 <= a <= 135, else r % 3 + 4. Kind 3 (`0x8238deb0`): as kinds 1 / 2 with bounce 0.6, v = (r % 6) x 0.1 + 21 / (r % 11) x 0.1 + 24 / (r % 201) x 0.1 + 31, k = r % 5 + 5 when v > 31 and 45 <= a <= 135, else r % 3 + 5.

### Godot fix list 4 (BUILT 2026-12-06, godot 0d9aa9d, diffusion_floor_test 0 fails; Sonnet; Opus read 2026-12-06; `godot/godot/gimmicks/gimmick_diffusion_floor.gd`, test `tests/gimmicks/diffusion_floor_test.gd`)
10. `burst()`: keep x, y as floats (the player point); raise loop: for n in 0..15, if `(type at (int(x), int(y) - n)) & 3 == 0`: y -= n, stop; when no row is free, leave y unchanged (today it ends 16 px up); pass the float origin to `_start` (origin y - r % 5) and convert to integer positions only in the particle step. Drop "(INFERRED loop shape)". Test: a burst point inside a 1-row solid band rises to the first free row; a point with 16 solid rows above keeps its y.

### Open (roadmap M4/09)
- (Slope branch: read and built 2026-11-14, see Godot.)
- (Player state names: read 2026-11-14, pass 2 below.)

### RE pass 2 (Opus, 2026-11-14): player state mapping
CONFIRMED from `re/dllSoma_decompiled.c` and [soma.md](../characters/soma.md) "States": **vt+0x3c0 = current state (`+0x23c`)**. **Corrected 2026-12-04 (Opus, getters read in the DLL vtables, menus/controller-settings.md "Strength 2"): vt+0x3c4 = `lwz +0x244` = the requested state** (stored by the setter vt+0x158 `0x830a69b0`, applied and cleared at the start of the next DLL update `0x830a42e8`), not the previous state; the previous state `+0x240` is vt+0x3c8. The old line read the getters by pairing (INFERRED) and was wrong. So "s 1 and vt+0x3c4 == 0xb" = standing idle with a jump just requested (the ground jump `0x830ab810` requests 0xb on the jump press) = **the jump take-off from standing**. The trigger values are the shared ground states of every character DLL:
| exe test | state(s) | name (soma.md) | strength |
|---|---|---|---|
| s 1 and requested 0xb | 1 with a pending 0xb | idle on the frame a jump is requested (take-off from standing); one frame, as the request is applied by the next DLL update | 3 |
| s 2 or 0x15 | 2, 0x15 | walk start (anim 9 = OPD 2, until its end, then 3); walk out of a light landing with the direction toward the facing (anim 0xb = OPD 98) | 1 |
| s 3 or 5 | 3, 5 | walk (loop); turn (26 ticks) | 2 |
| s 6, 10 or 0x11 | 6, 0xa, 0x11 | back-dash; slide; landing 0x11 (anim 0x23 = OPD 19) | 3 |
| s 0x12 | 0x12 | landing (anim 0x25 = OPD 12) | 4 |
| s 0x13 or 0x14 | 0x13, 0x14 | heavy landings with brake 480 / 960 (anims 0x26 / 0x27) | 5 |
Re-arm keeps the stored state while the player stays in 2, 5, 0xb or 0x11..0x15.

**Godot gaps (Sonnet fix list 6-8; built 2026-11-14)**: `exe_state()` returned 3 for walk start and for the 0x15 walk and never reported state 1 with previous 0xb.
6. `Player`: track `exe_state` and `exe_prev_state` on every change (`_set_exe_state(s)`: prev = old, cur = s) at the same points soma.md's state table uses: walk start 2 from idle / walk stop when a direction is pressed, 2 -> 3 at the end of the walk-start anim (OPD 2 length), 0x15 after a light landing (0x11) with the direction toward the facing, 1 when the jump state 0xb lands without a landing state; the other states map as `exe_state()` does today (land, slide, dash, turn).
7. `GimmickDiffusionFloor.exe_state()` -> read `Player.exe_state` / `exe_prev_state` when present; `strength_of(s, prev)`: s 1 with prev 0xb -> 3, rest as the table.
8. Test: a walk start in a zone gives strength 1 (0x15 too), a walk 2, idle right after a jump-state landing 3; re-arm keeps 0x15.
9. **[BUILT 2026-12-04: `Player.exe_req_state`, `strength_of(s, req)`, `diffusion_floor_test`, `landing_test`] (2026-12-04, corrects 6-8; Sonnet)** Strength 3 for state 1 comes from the **requested** state, not the previous one: give `Player` an `exe_req_state` that is 0xb for exactly one tick when a ground jump is pressed while idle (the exe request lives from the DLL update that sets it to the next one), else 0; `GimmickDiffusionFloor` passes it to `strength_of(s, req)` (s 1 with req 0xb -> 3). Drop the "1 when the jump state 0xb lands without a landing state" mapping from `_track_exe_state` (keep `exe_prev_state` = the real previous state, exe vt+0x3c8, for the co-op look copy). Test: jump from standing in a zone = strength 3 on the take-off tick; an idle landing straight out of 0xb no longer bursts with 3.

### Godot fix list (Sonnet; new `godot/gimmicks/gimmick_diffusion_floor.gd`, effect-only)
1. `StageObjects`: `diffusionFloor` -> zone list from the five-word records; load the needed OPD groups (maobj0 / laaob / bijou0).
2. Per player: trigger by DLL state (map above; use the Godot player state ids that match the exe ones), 0.5 s cooldown, 20 px re-arm.
3. Burst counts and frames by kind / strength; particles with the life / angle / speed / time-scale ranges, ballistic motion (4.905 t^2, x scale 0.4 / 0.7), kind 0 slow fall (k = 2), kinds 1..3 bounce on tiles (factor 0.4 / 0.6, spin flip, stop below 5).
4. Draw: layer 3 band at depth 5000 + i x 0.01 (behind enemies), alpha 0x80 for 0.2 s, fade out over the last 0.2 s.
5. Tests: a landing in a 00_08 zone spawns 0..4 maobj0 particles, strength 5 spawns 13..20; 0.5 s cooldown; particles free themselves after their life; no collision effect. Render: a burst of each kind.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built: fix list 1-4)
- [x] 2. Spawn and data (built: zones, pools)
- [x] 3. State machine (built: trigger / re-arm / steps)
- [x] 4. Collision (RE done: none)
- [x] 5. Interaction (built; player state mapping with walk start 2 / 0x15 / idle-after-jump: pass 2 fix list 6-8)
- [x] 6. Hit and break (RE done: nothing to hit; not breakable)
- [x] 7. Effects (fix 10 built 2026-12-06; slope branch read; raise loop and integer draws read 2026-12-06: draws match)
- [x] 8. Draw (built)
- [x] 9. Sounds (RE done: none)
- [x] 10. Save / persistence (RE done: none; local only)
- [x] 11. Docs (this doc + FACTS line; open items on the roadmap)
- [x] 12. Render + test (`diffusion_floor_test`, `diffusion_floor_render`)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included — CLEAN (RE 2026-12-12, no fix items)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Walk-start (DLL state 2) length for characters other than Soma: shipped 33 ticks (Soma's OPD 2 length), "INFERRED the same" for the other characters (`Player.exe_state` / `_track_exe_state`, `gimmick_diffusion_floor.gd` strength map).
    - (Stale tags, already CONFIRMED 2026-12-06 and built: the burst raise loop "INFERRED loop shape" (fix 10), the "previous state" reading of vt+0x3c4 (corrected 2026-12-04). The slope branch (unreachable 101.25 / 78.75 branches as built) was read from the listing.
    - (Non-INFERRED note: the state names behind the strength map are "not traced here"; the shipped map uses state numbers only.)
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **structure agrees; the banked open question is resolved (RE 2026-12-12, PS3 ELF disassembly), CLEAN.**
    - PS3 twin: **`Gimic::DiffusionFloor`**. Own overrides: Initialize 3, Terminate 4, PostUpdate 8, Draw 10, ReceiveMessage 17 (swallows 0x209, as `0x8238ccc0`), SetParameter 19 (584 B = zone records). Slot map (PS3 slot N = Xenon slot N - 1, dtor shift as in PushBox.md): Initialize 3 = +0x08 Load, Terminate 4 = +0x0c Unload, PreUpdate 5 = +0x10, UpdateSerial 6 = +0x14, PostUpdate 8 = +0x1c Update, Draw 10 = +0x24, ReceiveMessage 17 = +0x40, SetParameter 19 = +0x48 Init, NetReceiveMessage 30 = +0x74. No PreUpdate / UpdateSerial / NetReceive = Xenon has no +0x10 / +0x14 / +0x74 override (agrees). Child types: `HitAreaData` (zone rect), `PlayerHitData` (per-player record, `SetHitData(float, float, PLAYER::ACTION)`, `Update`) = Xenon per-player records `+0x104..+0x118` and re-arm `0x8238d1e8`; `DiffObj` (particle, with `OpdNum`, `FloorType`, `DiffusionLevel` enums) = the 0x4c-byte particle slot; `GetFreeDiffObj` = free-sprite pick `0x8238ee00`; `Rand` = `0x8238ee78`; `DiffusionSetObj` (3852 B) = burst `0x8238d460`.
    - **Resolved (PS3 audit RE 2026-12-12, section below):** PS3 `FloorType N = Xenon zone kind N`; the dispatch is purely numeric. PS3 `UpdateBook` is the **kind-0 FLAT step** (= Xenon `0x8238e2d0`), not a bounce step; PS3 `UpdateGem` is the **kinds 1..3 bounce + slope step** (= Xenon `0x8238e498`). laaob (kinds 2 / 3) uses `UpdateGem`, never `UpdateBook`, so the triage's worry ("does `UpdateBook` differ from the shared bounce step that kinds 2/3 use") was a false premise. No PS3-vs-Xenon behavioural conflict; the Godot build (kind 0 flat, kinds 1..3 bounce 0.4 / 0.6) is faithful. No fix-list item.
  - [x] c. More the demo can give for this file: names the unnamed pieces: `PLAYER::ACTION` (PS3 `PlayerHitData::SetHitData` `0x0031ffd4` / `Update` `0x0032f564`) enumerates the player states the strength map keys on (Xenon DLL states 1 / 2 / 3 / 5 / 6 / 0xa / 0xb / 0x11 / 0x15), which settles the "state names not traced" gap by name once Ghidra reads the enum use; `DiffusionLevel` = the strength 1..5; `HitAreaData` ctor (`0x00335990`, 252 B) = zone ctor `0x8238d0b0`; `loadData` = the three sprite pools (140 each). Names only, no shader or compiled data.
  - [x] d. Settled: the flat-vs-bounce split and the FloorType -> zone-kind mapping are confirmed from the PS3 dispatch and agree with the already-CONFIRMED Xenon reading (see "PS3 audit RE (2026-12-12)"). Nothing left open; no FACTS.md line needed correcting (line 1358 already states kind 0 flat time-scale 2 / kinds 1..3 bounce). No `[PS3]`-only compiled data here.

### PS3 audit RE (2026-12-12, Opus): FloorType mapping + flat-vs-bounce split
PS3 `Gimic::DiffusionFloor::DiffObj` disassembled from `game/ps3demo/elf/USRDIR/EBOOT.BIN` (PPC64 BE, capstone); cross-checked against the already-read Xenon routines. PS3 != Xenon, so the values stay Xenon-sourced; the PS3 side confirms the *structure*.
- **`DiffObj::Update` dispatch** (`0x0033cf78`): reads `FloorType` (particle field +0x18, set by `SetInit`). `FloorType == 0` -> `UpdateBook`; `1 / 2 / 3` -> `UpdateGem`; `< 0` or `> 3` -> no-op. So **FloorType N = Xenon zone kind N**.
- **`DiffObj::SetInit(uint, float x, float y, FloorType, DiffusionLevel)`** (`0x0032600c`): stores x -> +0x10, y - `Rand()%5` -> +0x14 / +0x34 (= Xenon origin "y - r % 5"), scale +0x20 = 1.0, FloorType -> +0x18, DiffusionLevel -> +0x1c; then branches: FloorType 0 -> `SetInitBook`, 1 / 2 -> `SetInitGem`, 3 -> `SetInitCandy`.
- **`UpdateBook` (`0x0032f358`, FLAT = Xenon kind-0 step `0x8238e2d0`):** age += dt, free at age >= life; `t += k*dt`; ballistic `y = y0 - (v*sin a * t ... + 4.905 t^2)`, `x = x0 + v*cos a * t * c`; when the particle starts to fall (old y < new y) it writes **time-scale field +0x38 = 2.0** (`lis r10,0x4000` = 2.0f) and keeps sinking. Calls only `agcs::Math::SinF/CosF` and `MagicOPD::UpdateFrame`. **No `Hit::Manager` call, no tile / line test, no bounce.**
- **`UpdateGem` (`0x0033c598`, BOUNCE + slope = Xenon kinds-1..3 step `0x8238e498`):** calls `Hit::Manager::TestHitBgDetail` (segment-vs-background line test = Xenon raycast `0x823c37d0` mode 3), `Hit::Manager::GetKind(int,int)` (tile kind = `0x823c31d8`), `Hit::Manager::TypeSlope(unsigned char)` (slope-flag test = tile & 0xc0), plus `ATan2F / SinF / CosF` (reflection angle) and `Random::Rand`.
- **Mapping, matching Xenon:** FloorType 0 = kind 0 = maobj0 (flat); FloorType 1 = kind 1 = bijou0 ("Gem", bounce); FloorType 2 = kind 2 = laaob ("Gem"-init, bounce); FloorType 3 = kind 3 = laaob ("Candy"-init, bounce). The two bounce-init variants line up with Xenon's two setups: `SetInitGem` (FloorType 1 / 2) = Xenon `0x8238db80` (kinds 1, 2, bounce 0.4); `SetInitCandy` (FloorType 3) = Xenon `0x8238deb0` (kind 3, bounce 0.6). `loadData` (`0x0039371c`) loads 140 (0x8c) OPD per group keyed off field +0xe1 flags = Xenon kind flags +0xe9 (140 sprites per group). PS3 OpdNum names (Book / Gem / Candy) are the internal enum labels for maobj0 / bijou0 / laaob; the OPD path strings are TOC-relative and not resolved (not needed — the Xenon sprite-per-kind table `0x821d6dc8` is the source and is already CONFIRMED).
- **Conclusion:** structure identical; no divergence. CLEAN, no `PS3-diffusionFloor-n` items.

Read against the original side by side 2026-12-27 (M8/06): update `0x8238ccd8`, particle steps `0x8238e2d0` / `0x8238e498`, draw `0x8238d018` in raw code: same as ours.
