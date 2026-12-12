# Rock (level object): rolling boulder spawner

Gimmick class `Rock` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x823a3570`, name fn `0x823a3560`. **RE pass 1 (Opus, 2026-11-13): whole class and its boulder object read**; nothing built yet (fix list below). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_04 (5).
- Hard sets: 00_04 (5).
- Survival sets: -.
- Totals: 5 normal / 5 Hard / 0 Survival.

| idx | x, y | p0 (dir) | p1 Normal / Hard (interval) | p2 (count) |
|---|---|---|---|---|
| 94 | 1648, 2665 | -1 | 50 / 30 (5.0 s / 3.0 s) | 0 (endless) |
| 95 | 3224, 1611 | +1 | 80 / 50 (8.0 s / 5.0 s) | 0 |
| 96 | 4504, 2379 | +1 | 50 / 30 | 0 |
| 97 | 2688, -32 | -1 | 50 / 30 | 0 |
| 98 | 2944, -32 | +1 | 50 / 30 | 0 |

Two spawners sit at y = -32, above the stage map: their boulders fall in through the top edge.

## Godot
Built 2026-11-13 (Sonnet, from fix list pass 1): `godot/gimmicks/gimmick_rock.gd` (spawner, registered in `StageObjects` as `Rock`), `rock_boulder.gd` (boulder shot, in `bones` for the player-damage check: circle region via `hits_rect`, 0.5 s re-hit gate shared by all players), `rock_pieces.gd` (break pieces, 3 x 3 grid stand-in). Rule 9: **not breakable** (no `hurt_rect` / `take_player_hit`; evidence in the Hit and break section). Tests `tests/gimmicks/rock_test.gd`, render `tests/tools/rock_render.gd`. Partial: appear-state palette shifts, looped roll SE, per-player re-hit, exact piece cells, enemy bodies vs the neutral list.

## RE pass 1 (Opus, 2026-11-13)
All CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` listings (exe 0.0.2.4) unless tagged. Units px / s.

### Spawner (the set.dat object)
**Routines** (vtable `0x821e7270`, alloc 0x118, ctor = gimmick base `0x823722d8` + the fields below): +0x00 dtor `0x823a3628`; +0x08 Load `0x823a3718`; +0x0c `0x82392698` (shared, -> `0x823729f0`); +0x14 pre-step / spawn `0x823a37e0`; +0x1c Update `0x823a3858`; +0x40 message `0x82372518` (base); +0x48 set.dat init `0x823a3680` (no .pdata entry: read from the listing); the rest base `0x82372xxx` or the stub `0x825f4170` (no region slot +0x10, no draw +0x24, no hit reaction +0x30, no online slot +0x74).

**Ctor fields**: state `+0xe4` = 1, done `+0xe8` = 0, `+0xf4` = `+0x108` = `+0x10c` = 0.0, count `+0x110` = 0, endless `+0x114` = 0, spawn request `+0x115` = 0, `+0xec / +0xf0` = (0, 0).

**Init `0x823a3680` (set.dat p0..p2, three s32 words)**:
- `+0xec` = float(p0), `+0xf0` stays 0: the boulder's **direction vector (p0, 0)** (only the sign matters later, see "Flat ground").
- `+0x108` = float(p1) x **0.1** (`0x821037d8`): **spawn interval in seconds** (p1 is tenths of a second).
- `+0x110` = p2 = boulders left; **p2 == 0 -> `+0x114` = 1 = endless** (every placement).
- `+0x100 / +0x104` = float(x), float(y): the spawn point (no floor / ceiling snap).
- No facing flag, no mode use beyond the set.dat mode bits (all placements mode 0).

**Load `0x823a3718`**: preloads the resource group "gimic" and `data/gimmick/paobj/p_paobj0.opd` (`0x82484c30`, `0x82486f58`), then **timer `+0x10c` = interval** and the base Init slot vt+0x60. Update state 1 then waits for the stage start, so the first boulder comes one full interval after the stage start (vt+0x50, below).

**Update `0x823a3858`**:
- State 1: waits until vt+0x50 returns 0 (the gimmick base "stage not started" flag, cleared at the stage start: gearobj.md "Stage start flag", 2026-12-05) -> state 2, object flag `+0xc |= 2`.
- State 2: timer -= dt; when it goes **below 0**: timer = interval (no carry), spawn request `+0x115` = 1; if not endless, count -= 1 and at 0 `+0xe8` = 1.
- `+0xe8` == 1 (count used up): dead flag `+0x16` = 1, `+0xe` = 0 (the spawner removes itself; never reached in the shipped data).

**Spawn `0x823a37e0` (pre-step +0x14)**: when `+0x115` is set: clear it, allocate 0x1e8 bytes, `0x82508b38(boulder, spawner handle +4, &spawn point +0x100, &direction +0xec)`. One boulder per request; there is **no limit on boulders alive** and **no player / room / camera check** in the class (CONFIRMED by absence; whether the object manager pauses objects of rooms nobody is in was not read). No sound, no net message: every console runs its own spawners and timers (vt+0x74 is the stub).

**Normal vs Hard**: only p1 differs (5.0 -> 3.0 s, 8.0 -> 5.0 s); there is no Hard code in the class (HARD_MODE.md RE 3).

### Boulder object (shot class)
**Routines** (vtable `0x821ede38`, 0x1e8 B, ctor `0x82508b38`; base shot `0x82481d60(this, "gimic", owner, 2)`): +0x00 dtor `0x82508d18`; +0x08 Load `0x82508de0`; +0x14 pre-step `0x82508f00` (no .pdata entry, listing); +0x1c base object update `0x824823a0`; +0x24 draw `0x82509758` (listing); +0x30 base after-hit `0x82484918`; +0x60 Init `0x82508e28`; +0x68 Update `0x82509048`; +0x6c tile contact `0x82509878`; +0x78 region registration `0x82508fa0`; +0x90 `0x82509c10` (pieces dtor helper); +0x7c / +0x80 / +0x84 / +0x88 the stub `0x825f4170` (no reaction to any hit). Helpers: landing dust `0x825099d8`, piece-landing smoke callback `0x82509770`.

**Ctor `0x82508b38`** (fields): position `+0x2c` = spawn point; direction `+0x180` = `+0x188` = (p0, 0) (`+0x188` is the live rolling direction, `+0x180` keeps the spawn value); velocity `+0x44` = (0, 0); probe offset `+0x34` = **21 x sign(p0)** (`-21` for p0 <= 0), `+0x38` = 21 (`0x821c4518`); body-mover box `+0x124` = `+0x34` (half width), `+0x120` = 21 (half height), `+0x11c` = `+0x34` x -0.2 (= -4.2 x sign, floor probe x offset), `+0x128` = 0; life `+0x164` = 0; state clock `+0x168` = 0.3; angle `+0x16c` = 0 (degrees); speed `+0x170` = 0; accel factor `+0x174` = 2.0 (`0x821d8f38`); state `+0x178` = 0; `+0x17c` = -1; first-contact flag `+0x190` = 1; rolling-sound handle `+0x194` = 0; airborne-before flag `+0x1e4` = 0; `+0xb4` = 0; pieces emitter `+0x198` = `0x82378de0(callback 0x82509770)`.

**Load `0x82508de0`**: sprite `data/gimmick/paobj/p_paobj0.opd`, start frame **8 "ball"** (48 x 48, pivot at the centre, `0x82483918(this, path, 8)`); load failure -> removed.

**Init (vt+0x60) `0x82508e28`**: part depth = object index (`+6`) x 0.001 + `0x8292c3c4` (static init `0x82844130`: 65.536 x 2 + 20000 = **20131.072**; layer stays the default 3, so the boulder draws over players (15000 + slot) and enemy parts (10000)); shown (part vt+0x20(1)); colour 0xffffff00; palette shift (part vt+0x6c) 2; `+0xc0` = 1; airborne `+0x10c` = 1.

**Pre-step `0x82508f00`** (before every update): life += dt; **life > 25 s -> state 5** (removed). Then `+0xb4` = (y >= 42) (static `0x829382dc` = 42.0 from `0x821c4744`): `+0xb4` selects the base update's terrain path (below).

**Terrain (base update `0x824823a0`)**: pos += velocity `+0x44` x dt, then the class Update (vt+0x68), then:
- `+0xb4` = 1 (y >= 42): the shared **body mover `0x82484eb0`** (succ.md "Body mover"; Godot approximation `EnemyYorickSkull._mover`) with the box above: clears `+0x10c`, pushes the box out of walls / ceilings, lifts it onto floors and slopes (at most 16 px), sets `+0x10c` = 1 when no floor is under it, and on a floor contact calls vt+0x6c with the tile type under the floor probe.
- `+0xb4` = 0 (y < 42, the top rows and above the map): one probe at pos + (`+0x34`, `+0x38`); off the map grid the tile read `0x823c31d8` returns 3 (solid), so `0x82482ac0` calls vt+0x6c(3) every frame there (the base flag `+0x15e` is 0). Effect: the flat branch below runs, so **`+0x174` = 1.0 while the boulder is above y 42**, and the boulders of spawners 97 / 98 (y -32) fall with factor 1.0, not 2.0. (The other test on that path is `0x823c2230` (read 2026-11-15; Rock.md said `0x823c2340`): a byte of the second per-tile grid `[world +0x18]` with a bounds check that returns 0 off the map, so above the map it never skips and the result above stands.)

**Tile contact (vt+0x6c) `0x82509878(tile t)`**:
- `t & 0xc0 == 0` (flat, one-way or solid): factor `+0x174` = **1.0**; direction x = `+0x180` (spawn) on the first contact (`+0x190` set), else the current `+0x188` x; y = 0; normalised. So on flat ground a boulder keeps the horizontal sign it had (p0 at first, later the sign it got from the last slope).
- Slope (`t & 0xc0 != 0`): `+0x190` = 0; sign s = -1 if `t & 4` ("/" floor slope, downhill is left) else +1 ("\" floor slope, downhill right); kind k = t >> 6: **k 1 (45 deg): dir (s, 1), factor 1.4** (`0x821c4a98`); **k 2 (1:2): dir (2 s, 1), factor 1.2** (`0x821c0710`); **k 3 (1:4): dir (4 s, 1), factor 1.1** (`0x821c4a90`); normalised. The boulder always rolls downhill, whatever its old direction.
- Slope tile with **bit 0x02** (a ceiling slope 0x43 / 0x47 / 0x87 ...): factor 0, **state 3 (break)**.

**Update (vt+0x68) `0x82509048`** (skipped while removed `+0x17`):
- **State 0 (appear)**: clock `+0x168` += dt; palette shift = 2 + int(10 x clock) (C truncation of clock x -10); colour = white with alpha int(850 x min(clock, 0.3)) - 1 = 255 (the clock starts at 0.3, so the alpha ramp never shows: opaque at once). The shift is 5 then 6 (0.1 s each); when it would pass 6 (clock >= 0.5): clock = 0.3, palette shift 0, `+0xc0` = 1, **state 1**. So 0.2 s of palette shifts 5 / 6 at the spawn point, then the plain palette.
- **State 1 (fall)**: speed += 133.333 (`0x829006d4`) x factor x dt (factor 2.0 = **266.67 px/s^2**, or 133.33 above y 42), capped at **400** (`0x821eb7e0`); velocity = (0, speed) (only `+0x48` written). On the first update with `+0x10c` = 0 (landed): if speed >= **80** (`0x821d64d0`) the **landing dust** (`0x825099d8(1)`, below); then state 2, factor = 1.0, speed = 0, velocity 0, **SE 0x100 `SE_GM_IWA_CHAKUTI`** at the boulder, **SE 0x101 `SE_GM_IWA_KOROGARU`** started at the boulder, its handle in `+0x194` (one play of a non-loop cue; the handle is kept until a stop, read 2026-12-06: "Reads of 2026-12-06").
- **State 2 (roll)**:
  - On the ground (`+0x10c` = 0): start SE 0x101 if the handle is 0 (only after an air phase: the handle is never 0 while a cue was started, 2026-12-06); heading = `+0x188`; if it was airborne (`+0x1e4`): small landing dust `0x825099d8(0)`, `+0x1e4` = 0.
  - Airborne (`+0x10c` = 1, e.g. rolled off a ledge): heading = (`+0x188` x, **1.3**) (`0x821da27c`), the roll sound is stopped (`0x82591ab8`, handle 0), `+0x1e4` = 1. There is no gravity: the boulder keeps its speed and moves along the normalised (x, 1.3) line until the mover finds a floor.
  - heading normalised (`0x82454930`); speed += 133.333 x factor x dt, capped at 400 (factor 1.0 flat, 1.4 / 1.2 / 1.1 on slopes: **133.3 px/s^2** on flat ground).
  - **Wall test** on the spawn side only (`+0x180` x <= 0 -> left edge `0x823c2468`, else right edge `0x823c2720`) at (x + 1.2 x `+0x34`, y) = **25.2 px** ahead of the centre at the centre height. A wall -> roll sound stopped, **SE 0xfe `SE_GM_KUZUREYUKA_KUZURERU`**, part frame **10 "breake"** (part vt+0x04(10)), speed 0, velocity 0, clock 1.0, **state 3**.
  - velocity `+0x44` = heading x speed.
  - **Spin**: angle `+0x16c` += speed x dt x `+0x180` x **-2.73** degrees (`0x821f96f0`; 360 / (2 pi 21) = 2.73 deg per px: rolling without slip on radius 21), wrapped to [0, 360); part rotation = angle x 0.0174533 rad. A positive exe angle turns counter-clockwise (FACTS "Sprite angle handedness"), so a boulder spawned rolling right turns clockwise (Godot rotation = -angle). The spin sign follows the spawn direction `+0x180`, not the current heading.
- **State 3 (break)**: pieces emitter speed range (`+0x1c4`, `+0x1c8`) = **120 .. 400** (overrides 80 .. 200); burst `0x82378fa0(emitter, sprite resource (part vt+0x98), frame 10, pos, (-heading.x, -1.3 heading.y))`: the pieces fly back against the roll direction. -> state 4.
- **State 4**: run the emitter (`0x823794c8`); when it reports done -> free it (`0x82379428`), state 5.
- **State 5**: removed (`+0x17` = 1).

**Region (vt+0x78) `0x82508fa0`**, only in **states 1 and 2**: a **circle (type 2) of radius 21** at the boulder position, `0x823c4c40(re-hit 0.5 s (0x829006d8), circle, flags 0x30001, room +0x9f, own handle, 0, power 10, ...)`. Flags without 0xc0000000 bits -> the room's **neutral list**; bit 0 = an attacking region; **0x10000 = percent attack** (damage = max HP x 10 x 0.01 = **10 % of max HP**, COMBAT.md); 0x20000 without bit 31 = a **strong hit** on the player (resolver `0x8244c6f8`, COMBAT.md "Hit type resolver" S rule (1), FACTS "Traps with flag 0x20000"; CONFIRMED 2026-12-06): a grounded player is thrown back (hit type 5 / 6, hop 0x1c), an airborne one 9 / 10. The player's body region queries mask 0x15 (SURVIVAL.md "Hit masks": bit 4 = a neutral attacker), so **every player touching the boulder takes 10 % of max HP as a strong hit (thrown back), then 0.5 s re-hit per player**. Whether enemy bodies query the neutral list (per-class mask at enemy `+0x1d4`) was not read: the Godot build hurts players only (roadmap M4/09).

**Hit and break (rule 9)**: **not breakable**. The region has no target bit 8 (or 0x10), so player attacks and the dive kick pass through it; vt+0x7c..+0x88 are stubs; no HP. It breaks only on its own: a wall on the spawn side, a ceiling-slope tile, or 25 s of life.

**Effects**:
- **Landing dust** `0x825099d8(kind)`: a dust-puff emitter (class `0x821e0ba8`, EFFECTS.md "Event 0xc = dust puffs") built with the positional ctor `0x8222f020(point, direction +0x180, kind)`: point = (x, y + 21) = the bottom of the boulder; **kind 5** (the first landing with speed >= 80) = 2 puffs spreading both ways (EFFECTS.md kind 5); **kind 0** (landing again after being airborne) = 1 puff. Puffs: p_com00 anim 0x38 `m_smoke0`; added to the effect list (`0x822328e8`), free themselves. Drift and the positional-ctor values read 2026-12-06 (below, "Reads of 2026-12-06").
- **Break pieces** (emitter `0x82378de0` / `0x82378fa0` / `0x823794c8` / draw `0x82379828`; shared with the candle break): one piece per **cell of OPD frame 10** (the cell count is the frame header `+0x29`), each starting at the boulder position with its cell offset; direction = the burst vector rotated by frand(-30, 30) deg (`+0x28` = 0.5236 rad), speed frand(120, 400), spin frand(2 pi, 3 pi) rad/s (`+0x34 / +0x38`), gravity **250 px/s^2** (`+0x3c`); fade from 3.0 s (`+0x40`) over 0.5 s (`+0x44`); a piece whose next position is in a tile with bits 0x03 (`0x82379980`) is removed and calls the smoke callback; the burst ends when every piece is gone or after 5.0 s (`+0x48`). Pieces are drawn with the part's sprite, frame 10, cell i, rotated, alpha x 255.
- **Spot-check (Opus batch 5, 2026-11-16)**: the piece smoke block re-read from the listing (`r1+0x68` 0.6, `+0x6c` 0.5, `+0x70` 0.8, colour -1, rise 10, type 0): matches; also re-read: heading y 1.3 (`0x821da27c`), speed cap 400 (`0x821eb7e0`), landing-dust threshold 80 (`0x821d64d0`), accel 133.333 (`0x829006d4`): match; the break-piece emitter of fix 9 was not re-traced.
- **Piece smoke** `0x82509770` (piece landed): p_com00 smoke `0x8222dd18` at the piece position, life 0.6, scale 0.5 -> 0.8, colour 0xffffffff, rise 10, type 0, depth 65.536 (same smoke class as the Dullahan pieces, dula00.md).

**Draw** (`0x82509758`): states 0..3: the base sprite draw `0x824827f0` (frame 8 "ball", 48 x 48 centred, rotated; frame 10 "breake" on the break frame); states 4+: the pieces (`0x82379828`). No flip.

**Sounds**: 0x100 landing (once, on the fall -> roll change), 0x101 rolling (kept while on the ground, stopped in the air and at the break), 0xfe at the break. The spawner makes none.

**Save / persistence**: nothing saved. Spawners restart with the room's object set (first boulder one interval after the stage start); boulders are not synced online (each console spawns and judges its own; a hit is judged on the victim's console).

### Reads of 2026-12-06 (Opus, gimmick INFERRED batch; decompile `0x8222f020`, `0x8222f468`, `0x8222f778`, `0x8222f9b8`, `0x8222faf0`, `0x82509048`, `0x82599310` .. `0x825ce970`)
- **Loop-sound handle `+0x194`** (CONFIRMED): SE play `0x82599310(id, pos, 0)` returns the handle **by value** (-1 when sound is off or the name is out of range); the handle is `generation << 16 | slot` from `0x825ce970` (generation counter 1..0x7ffe, wraps to 1), so **it is never 0** for a started cue, and the engine holds no pointer to `+0x194`, so nothing zeroes it when the cue ends. Writers of `+0x194` in the class (`scan.py` 0x82508d00..0x82509c00): landing (state 1 -> 2) = the new handle; ground restart (state 2, only while the handle is 0); airborne = stop (`0x82591ab8(h, 0)` unless -1) and 0; break = stop and 0; dtor = stop. So **SE 0x101 plays once at the landing and once at each landing after an air phase**; it does not repeat while the boulder keeps rolling (the cue is a short non-loop wave, instance limit 1). The 2026-11-16 "repeating rumble" note was wrong. Fix 12.
- **Victim-side flag 0x20000** (CONFIRMED, already read in COMBAT.md / FACTS 2026-12-02): the player-hit resolver `0x8244c6f8` makes any hit whose flags carry 0x20000 without bit 31 a strong hit S; the boulder's 0x30001 has no bit 31, so every boulder hit throws the player back (ground 5 / 6 with hop 0x1c, air 9 / 10), unless Hercules Ring (GetStat 0x13). Godot passes the bone's `flags` to `PlayerDamage.take_hit` -> `resolve_hit_type`, so it already matches; fix 14 adds the test.
- **Landing dust** (CONFIRMED): the positional ctor `0x8222f020(point, dir, kind)` sets count `+0x60` = 2 for kind 5 else 1, interval `+0x4c` = 0, alpha `+0x50` = **0.7** (`0x82103bc8`), scale range `+0x54 / +0x58` = **frand(1.2, 1.5)** (`0x821c0710`, `0x821c67c8`; the player emitter uses 0.8 .. 1.0), no owner (`+0x41` = 0, so no DLL-state fade), point `+0x7c` = (x, y + 21), direction `+0x84` = `+0x180` (the **spawn** roll vector, not the current heading); it creates all puffs at once (`0x8222f468`) and starts one per update from the fixed point (`0x8222f9b8`: interval 0 = one puff per frame). Per puff (`0x8222f778`): kind 5: puff k even o = -2 frand(1, 3), flip 0; odd o = +2 frand(1, 3), flip 2; vx = 4 frand(2, 4); other kinds: o = frand(1, 3), negated when frand(0, 1) >= 0.5, vx = frand(2, 4), **flip = 2 when the spawn direction x < 0, else 0**; all: y offset frand(-0.2, 0), vy = frand(-8, -4). Motion (`0x8222faf0`, the player dust's): x += s vx dt / L (s = -1 for flip 0, +1 for flip 2), vx -= vx dt; y += vy dt / L, vy -= vy dt; fade from 0.6 L over 0.4 L; L = the m_smoke0 anim length (35 ticks). So the kind-0 puff drifts **behind** the roll direction (about 0.75 vx = 1.5 .. 3 px), the kind-5 pair spreads 6 .. 12 px each way, both rise about 3 .. 6 px. Godot's `_dust` (FxSprite with vel (+-12, -6) / (-6 dir, -6)) is the INFERRED stand-in. Fix 13.
- Rule 9 unchanged: not breakable.

### Godot fix list 4 (BUILT 2026-12-06, godot 42167a9, rock_test 0 fails; Sonnet; Opus read 2026-12-06; `godot/godot/gimmicks/rock_boulder.gd`, test `tests/gimmicks/rock_test.gd`)
12. Roll SE 0x101 once per ground contact: `_roll_se()` starts the cue only when `rolling_sound` is false (handle cleared by `_stop_roll_se()` in the air / at the break / at removal) and keeps the handle; drop the "replay when the instance finished" branch (`roll_handle.playing` check) and the "repeat INFERRED" header note; `play_loop` of this non-loop cue plays it once and still returns a stoppable handle. Test: a boulder rolling on flat ground for 3 s logs SE 0x101 exactly once (`SePlayer.played`), and again once after rolling off a ledge and landing.
13. Landing dust = the exe positional puff emitter: reuse `PlayerDust`'s puff step / draw (`combat/player_dust.gd` `_emit` / `_step_puff` / `_draw`) with a fixed point (x, y + 21) instead of the owner's feet, no owner-state fade, count 2 (kind 5) or 1 (kind 0), one puff started per physics frame, alpha 0.7, scale frand(1.2, 1.5), per-puff randoms and flips as above (kind 0: flip 2 when the spawn direction `dir0` < 0, s = +1 for flip 2), m_smoke0 life; e.g. a `PlayerDust.spawn_at(parent, point, kind, dir_x, scale_lo, scale_hi)` static. Drop the FxSprite stand-in and the "Drift INFERRED" comments. Test: kind 5 gives two puffs with opposite drift signs; kind 0 with `dir0` = +1 drifts left (x decreases); every puff has 1.2 <= scale <= 1.5; the emitter frees itself after the anim length.
14. Test only (Godot matches): a boulder hit on a grounded player (no Hercules Ring) resolves to the strong hit type 5 / 6 (flags 0x30001 carry 0x20000 without bit 31).

### Godot fix list (pass 1; Sonnet, new `godot/gimmicks/gimmick_rock.gd` + `rock_boulder.gd`)
1. `StageObjects`: `Rock` -> spawner with dir = sign(p0) (p0 <= 0 -> left), interval = p1 x 0.1 s, count = p2 (0 = endless), spawn point (x, y) unsnapped; first boulder after one interval, then every interval (timer reset to the interval, no carry); no limit, no player check.
2. Boulder states 0..5 as "Update" above: appear 0.2 s (palette shift 5, 6, then 0), fall (266.67 px/s^2 x factor, cap 400; factor 1.0 while y < 42), roll (133.3 px/s^2 x factor 1.0 / 1.4 / 1.2 / 1.1, cap 400), airborne heading (x, 1.3) normalised with no gravity, break, pieces, removed; life 25 s.
3. Terrain: reuse the Yorick skull body mover (`_mover`, box half 21 x 21, floor probe x offset -4.2 x sign) for y >= 42; tile contact rules as "Tile contact" (flat keeps the sign, slopes force downhill by kind, a ceiling-slope tile breaks it). Wall test 25.2 px ahead on the spawn side with `StageHit.edge_l` / `edge_r`.
4. Region: circle r 21 in states 1..2, players only, damage 10 % of max HP (percent attack, power 10, flag 0x20000), 0.5 s re-hit per player. Not a player-attack target (no `hurt_rect`, no `take_player_hit`: rule 9 = no).
5. Draw: p_paobj0 frame 8 at depth 20131.072 band (over players; Godot: z above the player band), rotation -angle with angle += speed dt sign(p0) x -2.73 deg; frame 10 on the break frame.
6. Effects: landing dust (kind 5 pair / kind 0 single, `FxSprite` puff rules from EFFECTS.md) at (x, y + 21); break pieces from the cells of frame 10 (speed 120..400, spread +-30 deg around (-heading.x, -1.3 heading.y), spin 2 pi..3 pi rad/s, gravity 250, fade 3 + 0.5 s, max 5 s, removed in a solid tile with a p_com00 smoke puff 0.6 s, scale 0.5 -> 0.8, rise 10). All free themselves.
7. Sounds: 0x100 on landing, 0x101 looped while rolling on the ground, 0xfe at the break.
8. Tests: interval decode Normal / Hard (5.0 / 3.0 s); a boulder lands, rolls in the p0 direction on flat ground, turns downhill on a "/" slope, breaks at a wall, breaks after 25 s; 10 % max-HP hit with 0.5 s re-hit; player attacks pass through; pieces and dust freed when the stage is removed. Render: appear, fall, roll (both directions), break + pieces, 5 s after.

### Remaining build items + SE read (Opus batch 3, 2026-11-16)
- **SE 0x101 `SE_GM_IWA_KOROGARU` read from the bank** (`SE_Presets.xsb`, `tools/xsb.mjs`): a simple wave (wave 30 of bank 3), **not a looped wave** (PlayWave flag byte 0x0c; the looped cues such as SE_GM_HIBASIRA_FIRE carry 0x0d), pitch **-200 cents**, volume 76, **instance limit 1**. So "the handle is kept" does not mean an XACT loop: the exe keeps the cue handle and **restarts the cue whenever the handle is 0** (state 2, on the ground, every frame); the handle becomes 0 only on the stop calls (air, break). Whether the engine zeroes a finished handle itself (so the roll sound would repeat back to back) was not traced; the cue is short (wave 30), so the audible result is a repeating rumble (INFERRED). Godot: replay the cue when the last instance has finished while rolling on the ground (instance limit 1), stop it in the air and at the break.
- **Sonnet fix list 9-11 (BUILT 2026-11-16, rock_test 0 fails)** (everything else of the class is read; these are the partial boxes): 9. Break pieces: use the shared part-based emitter (`RockPieces.burst_parts`, built for the candle) with frame 10 "breake" of `p_paobj0` instead of the 3 x 3 grid (the baked OPD json has the `parts` field), speeds 120..400, direction (-heading.x, -1.3 heading.y). 10. Appear state: draw the palette shifts 5 (0.1 s) then 6 (0.1 s) with the spawn palette material before the plain palette (the part palette shift 2 + int(10 x clock), 2 at Init). 11. Roll SE: as above. Then tick steps 7 / 8 / 9 / 12 (render of the appear state, pieces and the repeating roll SE).

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (RE done, built): every vtable routine of the class and its child objects, each FAITHFUL / INFERRED / NOT BUILT with its Godot function
- [x] 2. Spawn and data (RE done, built): set.dat fields (type, p1..p3, pairs / links), Init, facing, mode filter (N / H / S), what each param value does
- [x] 3. State machine (stage-start gate built 2026-12-06, godot 3d34b87, `stage_start_gate_test`: state 1 waits for the `StageObjects.on_stage_start` hook: the first boulder comes one interval after the stage start) (RE done, built): every state, timings, speeds, triggers, messages sent and received (switch -> gate links)
- [x] 4. Collision (RE done, built; read 2026-11-15: enemies never query the neutral list (mask 1), so the boulder hurts players only = the Godot build, COMBAT.md "Region lists"; the y < 42 test is `0x823c2230`, no effect above the map): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (RE done, built; 0x20000 without bit 31 = strong hit, read 2026-12-06, Godot matches, test = fix 14): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (RE done: not breakable, built): breakable yes / no (CLAUDE.md rule 9), HP, break states, drops, reaction to each attack type
- [x] 7. Effects (fix 13 built 2026-12-06) (RE done, built 2026-11-16: break pieces = the 11 parts of frame 10 via RockPieces.burst_parts; landing dust drift read 2026-12-06: positional puff emitter, scale 1.2..1.5, alpha 0.7): every emitter / particle / palette effect with the exe values; each frees itself
- [x] 8. Draw (RE done, built 2026-11-16: appear palette shifts 5 / 6 drawn): parts, pivots, z order, animation ids, both facings
- [~] 9. Sounds (open: fix 12 build) (RE done 2026-12-06: handle never 0 once started, so SE 0x101 plays once per ground contact, no repeat; Godot still replays it): every SE with its trigger
- [x] 10. Save / persistence (RE done: none, no online sync; built): what survives a room change, death or restart; what is synced online
- [x] 11. Docs (RE done: this doc + FACTS line; built): values tagged and in FACTS.md; no INFERRED value without a roadmap line
- [x] 12. Render + test (built; rock_test extended 2026-11-16: palette shifts, 11 pieces, roll SE stop): a render of every state, a test per rule, effects free themselves when the object is removed
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Landing dust (was INFERRED, read 2026-12-06, fix 13 built): shipped = the exe positional puff emitter via `PlayerDust` (count 2 for kind 5 else 1, alpha 0.7, scale frand(1.2, 1.5), point (x, y + 21)).
    - Roll SE 0x101 (was INFERRED "repeat", read 2026-12-06, fix 12 built): shipped = started once per ground contact, handle kept, no replay (the cue is a plain wave, not an XACT loop).
    - Break pieces (`RockPieces.burst_parts`, frame 10 parts, speed 120..400, +-30 deg, gravity 250): values CONFIRMED, the RNG draws are Godot's.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::Rock`** (8 rows incl. 2 dtors): Initialize (3, `0x0032e834`, 92 B) -> Xenon +0x08 Load (preload "gimic" group + `p_paobj0`, timer = interval); Terminate (4) -> +0x0c release; PreUpdate (5, `0x00320ffc`, **4 B = stub**) -> Xenon +0x10 not overridden (base), agrees; UpdateSerial (6, 80 B) -> +0x14 pre-step / spawn request; PostUpdate (8, 288 B) -> +0x1c Update states 1 / 2 (stage-start wait, interval timer, count); SetParameter (19, 168 B) -> +0x48 Init (p0 dir, p1 x 0.1 s, p2 count). No Draw, ReceiveMessage or NetReceiveMessage override = Xenon none (spawner draws nothing, no message, no online slot). Godot `gimmick_rock.gd` has exactly these (spawner + timer + count + stage-start gate).
    - Child: the boulder is the shot class **`CShot_GimicRock`** (vtable: Initialize = Load frame 8 "ball"; PostInitLoading = Init slot; UpdateSerial (152 B) = pre-step life > 25 s -> removed; UpdateParallel (2244 B) = base update, terrain, roll states; OnHitObject = break; SetAttackCollision = the r 21 player hit region; Draw; `CrashCallBack(OpdCrashCtrl...)` = break pieces; `generateDustStorm(bool)` = landing dust kind 5 / 0; `Create(uint, Point2, Vector2)` = spawn). Godot `rock_boulder.gd` states 0..5, `RockPieces`, `PlayerDust` puff pair line up with these.
  - [x] c. More the demo can give for this file: names only: `CShot_GimicRock::generateDustStorm` (364 B) names the landing dust, `CrashCallBack` the break pieces (via `Gimic::OpdCrashCtrl`), `OnHitObject` / `SetAttackCollision` the hit side. A named Ghidra cross-check of `UpdateParallel` (2244 B) could re-verify the roll / slope rules; every Xenon value is already CONFIRMED.
  - [x] d. Settled here: nothing new. Left open (with reasons): no INFERRED item remains in the doc. Gaps with reasons: RNG draw sequence (Godot RNG, no PS3 data to read); online (none in either build).
