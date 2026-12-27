# furiko (swinging pendulum platform)

Class index 0 (`0x821d7ac8`), create `0x8239fc00`, vtable `0x821e7080` (exe 0.0.2.4). Slots: +0x48 init `0x8239fcd8`, +0x08 load `0x8239fe10` (`data/gimmick/furiko/p_furiko.opd`), +0x10 collider setup `0x8239fe60`, +0x14 move `0x8239ff40`, +0x1c update `0x823a0138`, +0x24 draw `0x823a0208`, +0x40 message `0x823a0360`. CONFIRMED.

## set.dat params (5 x u32; p2..p4 are floats)
| p | field | meaning |
|---|---|---|
| p0 | +0xe8 | type 0..4 = row of table `0x821d5f9c` (6 B: rod frame, bob frame, u16 default length, u16 bob half-size) |
| p1 | +0x108 | rod length px; 0 = table default |
| p2 | +0x10c | amplitude in degrees (x pi/180); sign = start direction |
| p3 | +0x11c | period in seconds (rate = 2 pi / p3) |
| p4 | +0x118 | start phase (radians, wrapped to 0..2 pi) |

Type table (CONFIRMED): 0 = rod frame 2, bob 0, length 96, half 12; 1 = rod 3, bob 0, 160, 12; 2 = rod 4, bob 0, 224, 12; 3 = rod 5, bob 0, 288, 12; 4 = rod 6, bob 1 (64x64), 224, 25.
OPD: 7 frames: 0 = 48x48 weight, 1 = 64x64 weight, 2..6 = rods of 3..5 segments (lengths match the table).

Chapter 1 (stage00_00): (2288,256) type 3, amp 25, period 5.0; (2288,256) type 1, amp 25, period 3.5; (1968,2200) type 0, amp 35, period 3.5; (2352,2200) type 0, amp -35 (mirror phase), 3.5; (2288,656) type 4, amp 15, period 3.5. All p1 = 0, p4 = 0.

## Behaviour (CONFIRMED)
- Pivot = set.dat (x, y). Each frame (vt+0x14): phase += rate x dt (wrapped 2 pi); **angle = amplitude x sin(phase)**; bob position = pivot + length x (sin(angle), cos(angle)) (`0x823a03a8`, sin at `0x822d2870`, cos = sin(a + pi/2)).
- The bob carries a **solid collider** (`0x82372cf8`, flags 0x20000003 = solid type 3, moving) registered in the room of the pivot; box from `0x823a0480` (a square of the table half-size around the bob, read 2026-11-14).
- Riders: message 0x204 (contact, sender id) puts the sender in a queue at +0x124 (`0x82393c08`); each move `0x823a0640` sends the riders the platform's displacement (message via `0x825bed60`), so **players stand on the weight and ride it**.
- Sound: only type 4: `SE_GM_FURIKO_SWING` (0x103) when |angle| enters the +-5 deg zone around the bottom (`0x821d5fbc` = 5 deg), i.e. once per half swing.
- Draw: rod frame at the pivot rotated by the angle (`+0x38`), bob frame at the bob position; depth 5000 - layer.
- No damage code found in the class (no attack collider): it is a platform, not a hazard (Xenon: no attack collider; PS3 `Gimic::PendulumClock` has no hit-callback / attack-parameter method either, unlike `Hammer::updateAttackParam` / `PendulumGuillotine::updateHitRect`: settled by absence, PS3 audit 2026-12-12).

## PS3 names (demo pass, 2026-12-08)
PS3 dev demo class **`Gimic::PendulumClock`** (EBOOT symbols): `calcSwingAngle`, `calcWeightPos` (= `0x823a03a8`), `setHitRect(Hit::HitRect&)` (= `0x823a0480`), `notifyVelocity(Vector2 const&)` (= `0x823a0640`, the rider message), `PreUpdate` / `PostUpdate` / `UpdateSerial`, `SetParameter`, `Draw`. Names INFERRED [PS3] (same order and roles as the Xenon slots; not cross-read in a PS3 Ghidra load). The guillotine is the separate class `Gimic::PendulumGuillotine`.

## Riding and side contact (V bug 2026-12-08, fixed)
V: you could not stand on the bob (fell through the top) and a jump into it from the side clipped the player inside. Exe (CONFIRMED, decompile `0x8239ff40`, `0x823a0480`, `0x823a0640`, `0x82457b80`, `0x82456ef8`, `0x82455ad0`, `0x82456280`):
- **Box**: floats (bob x - h, bob y - h) .. (x + h, y + h), h = table half-size (12, type 4: 25); solid kind 3, re-registered every move.
- **Riding**: move `0x8239ff40` computes the new bob point, sends every queued rider (message 0x204 senders of the last frame) **0x205 with the displacement (new - old)** through `0x823a0640` (`notifyVelocity`), then stores the new point and rebuilds the box. The player (STAGES.md "Room-object contact 0x204") keeps standing on it through the kind-3 surface snap and sends 0x204 again.
- **Side contact**: the player step `0x82457b80` runs the vertical / ground move `0x824571b0`, then the horizontal resolver `0x82456ef8` **every frame**: with no horizontal move it wall-tests the body's **right edge first** (`0x82455ad0`) and pushes the body left (`0x82456280`), else the left edge and pushes right (`0x82456668`); a moving body is stepped 1 px at a time and pushed out at the first wall. The wall test covers tiles and **solid room boxes** (line probe `0x823c37d0` mask 0x203 down the edge column; a box met only at the bottom row is not a wall, so a rider is not pushed). The push is the largest probe offset over the body rows (16 px row steps), **clamped to 16 px per frame**. So a bob swinging into the player shoves the player ahead of it; the player is never left inside.
- Not read: `0x82377470` (when a room-object push lands somewhere it rejects, the push may go the other way and the larger result is kept); the exact player handler of 0x205.
- **Godot cause**: (1) `StageMover.update` put a rider's feet at the bob's fractional top; the player's integer floor probe then missed the box (first solid row = ceil(top)) and the player fell. (2) Godot had no push-out: a bob moving into the body left it inside, and `_blocked` then refused every air move.
- **Godot fix** (2026-12-08): `StageMover.update` puts a rider of a solid box at row ceil(top) (one-way tops keep top); `Player._mover_push_out` (`characters/common/player.gd`, before the horizontal step): solid movers only (tiles never move), right edge first then left, body rows above the feet (as `_blocked`), up to 16 px per frame; if the push lands blocked it tries the other side (INFERRED stand-in for `0x82377470`). Gap (~99%): the exe pushes inside the 1 px step loop of a moving body; Godot pushes once before the step loop, then the step loop stops at the box as before. Test `tests/gimmicks/pendulum_ride_test.gd` (ride a whole period, land from above, bob pushes a body in its path, side jump never inside and can walk away).

## Co-op (clock source CONFIRMED 2026-12-14, C.5)
- **Per-object phase accumulator, not a global clock.** The phase lives in the instance at `+0x118` (int-index 0x46); the move `0x8239ff40` (223685) advances it every frame `phase = (rate x dt) + phase` then wraps it mod 2 pi (`v - trunc(v / 2 pi) x 2 pi`, lines 223716-718), and sets `angle(+0x110) = amplitude(+0x10c) x sin(phase)`. The rate `+0x11c` = `2 pi / period(p3)` is set **once** in SetParameter `0x8239fcd8` (line 223631); the phase is seeded from p4 (line 223634, wrapped). No read of the global manager / stage clock (`[0x8291d9c8]`) anywhere in the move path. Godot `gimmick_pendulum.gd` `step()` does exactly `phase = fposmod(phase + rate * dt, TAU)` with `rate = TAU / period` (FAITHFUL).
- Co-op: because `dt` is the fixed 60 fps frame delta and the swing is never paused (gate `vt+0x50`) in play, after N frames `phase = p4 + rate x (N dt) mod 2 pi` — a deterministic function of elapsed frames, so every peer that has stepped the same number of frames shows the same swing with **no sync packet** (the move sends only 0x205 to riders, no network message). CONFIRMED-as-shipped. The only divergence risk is a peer that pauses / unloads the object on a different frame (gate `vt+0x50`/`vt+0x54`), not a networked value.

## Checklist audit (Opus, 2026-11-14, run 1)
Routines (vtable `0x821e7080`, slot by slot) against `godot/gimmicks/gimmick_pendulum.gd` (test `tests/gimmicks/pendulum_test.gd`):
| slot | routine | Godot | status |
|---|---|---|---|
| +0x08 | load `0x8239fe10` | `build` | FAITHFUL |
| +0x10 | collider setup `0x8239fe60` (0x20000003 solid, room of the pivot) | `StageMover` | FAITHFUL on the shipped data (room scope equivalent, moveFloor.md "Room scope check") |
| +0x14 | move `0x8239ff40` (phase, angle, bob, riders 0x205) | `step` / `update` | FAITHFUL |
| +0x1c | update `0x823a0138` (load; type 4 SE) | `step` | FAITHFUL (SE 0x103 built 2026-11-14) |
| +0x24 | draw `0x823a0208` | rod + bob sprites | FAITHFUL (depths below) |
| +0x40 | message `0x823a0360` (0x204 riders) | `_riding` | FAITHFUL (0x204 senders read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204": standing local players only, weight 1, FAITHFUL) |
| +0x48 | init `0x8239fcd8` | `add_to` | FAITHFUL |
| +0x74 | stub (no online slot) | - | FAITHFUL |
- **Bob box (`0x823a0480`, read 2026-11-14)**: a square of the table half-size around the bob ((x - h, y - h) .. (x + h, y + h)): the INFERRED "square" is settled.
- **SE 0x103 (type 4 only)**: played at the bob when |angle| - 5 deg changes sign while shrinking (entering the +-5 deg zone around the bottom), once per half swing.
- **Draw depths**: Init stores `+0xec` = type x a constant; rod depth = 5000 - `+0xec`, bob depth = `+0xec` + `[0x82922ee0]` + 5000 (static init `0x827f2950`), so the bob is always in front of the rod (Godot: rod z -1); default sprite layer. `[0x82922ee0]` = **15000.0** (batch 1 depth emulation, read 2026-11-16): **bob depth = 20000 + `+0xec`, rod depth = 5000 - `+0xec`** (layer by default sprite layer, rod behind players 15000+ and enemies 10000, bob in front of them).
- Not breakable, no damage collider; no effects; nothing saved.

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_pendulum.gd`): APPLIED 2026-11-14 (SE tested in `pendulum_test`, render `tests/tools/pendulum_render.gd`)
1. SE 0x103 `SE_GM_FURIKO_SWING` for type 4 when the angle enters +-5 deg (at the bob).
2. Render (`tests/tools/pendulum_render.gd`): each type at -amp / 0 / +amp.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete, "Checklist audit")
- [x] 2. Spawn and data (type table, length, amplitude, period, phase: built)
- [x] 3. State machine (sine swing, bob position: built)
- [x] 4. Collision (solid square bob built; room scope decided 2026-12-04: the global mover list is equivalent on all shipped furiko placements, [moveFloor.md](moveFloor.md) "Room scope check")
- [x] 5. Interaction (riders by 0x204: 0x204 senders read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204": standing local players only, weight 1, FAITHFUL)
- [x] 6. Hit and break (not breakable, no damage)
- [x] 7. Effects (none)
- [x] 8. Draw (rod behind bob built; depths read 2026-11-16: bob 20000 + type term, rod 5000 - type term; set in Godot with the DrawOrder helper, built 2026-11-16)
- [x] 9. Sounds (type-4 SE 0x103 once per half swing at the bob)
- [x] 10. Save / persistence (nothing saved, no online slot)
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (`pendulum_test`, `pendulum_render`)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (old name-only pass: 2026-12-08: class `Gimic::PendulumClock`, routines named in "PS3 names"; the ride / push-out values came from the Xenon decompile, the demo only names them)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - No damage (line 25 'INFERRED; V to confirm whether the big type-4 blade hurts'): shipped a platform with no attack collider (not breakable, no hurt box).
    - Co-op: clock source settled 2026-12-14 (C.5): per-object phase accumulator (`+0x118`, move `0x8239ff40`), rate `2 pi / period` set once in SetParameter `0x8239fcd8`, no global clock; deterministic under fixed-dt lockstep, no sync packet. CONFIRMED-as-shipped (see 'Co-op').
    - Player push-out / ride (V bug 2026-12-08): `Player._mover_push_out` is an INFERRED stand-in for `0x82377470` (when a room-object push lands somewhere it rejects), and pushes once before the 1 px step loop (the exe pushes inside it): ~99% gap, `pendulum_ride_test`.
    - Not read: the exact player handler of message 0x205 (rider displacement); shipped applies the displacement as the exe's payload.
    - Doc gap: the Xenon routines table has no +0x0c row (Unload / Terminate); no Godot effect.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix:
    - **agrees, no mismatch.** PS3 twin (EBOOT): **`Gimic::PendulumClock`** (`_ZTVN5Gimic13PendulumClockE`, 31 slots, base `Gimic::Base`; the guillotine is the separate `PendulumGuillotine`). 10 own slots incl. 2 dtors: Initialize 3 (`0x00327f44`), Terminate 4 (`0x00327a94`), PreUpdate 5 (`0x00387bec`), UpdateSerial 6 (`0x0039ff80`), PostUpdate 8 (`0x003378e8`), Draw 10 (`0x00337cd4`), ReceiveMessage 17 (`0x003a53ec`), SetParameter 19 (`0x00358e64`); **no `NetReceiveMessage` override** = 'no online slot' (+0x74 stub). Xenon slot N = PS3 slot N + 1 for N >= 1 (docs/re/ps3_demo_symbols.md step 3): Load `0x8239fe10` = Initialize, collider setup `0x8239fe60` +0x10 = PreUpdate, move `0x8239ff40` +0x14 = UpdateSerial (phase, angle, riders), update `0x823a0138` +0x1c = PostUpdate, draw `0x823a0208` = Draw, message `0x823a0360` = ReceiveMessage (0x204 riders), init `0x8239fcd8` = SetParameter. All 8 roles line up.
    - Named helpers match: `calcSwingAngle(float&, float&, float, float, float)` (phase / angle, the sine swing), `calcWeightPos(Point2&, Point2 const&, float, float)` = `0x823a03a8`, `setHitRect(Hit::HitRect&)` = `0x823a0480` (bob box), `notifyVelocity(Vector2 const&)` = `0x823a0640` (rider 0x205 displacement). The PS3 class has **no hit-callback, attack-parameter or effect method** (compare `Hammer::updateAttackParam`, `PendulumGuillotine::updateHitRect`), consistent with 'platform, no damage'. INFERRED names; the shipped values are Xenon-read.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why:
    - Names only: `calcSwingAngle` takes 5 arguments (two out floats + three inputs), so a PS3 Ghidra read would name amplitude / rate / time / phase order; `notifyVelocity` (1208 B, Vector2) would show the rider 0x205 payload and whether the PS3 player has a named 0x205 handler. Nothing numeric left unread (type table, SE, depths are Xenon-CONFIRMED).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason:
    - Settled here: 'No damage' (a): the Xenon class has no attack collider and the PS3 `PendulumClock` has no hit / attack method either, so the 'V to confirm whether the big type-4 blade hurts' caveat is closed by absence (line 25 updated; FACTS line 513 describes it as a rideable platform with no damage rule to change).
    - Settled 2026-12-14 (C.5): the co-op 'pure function of time' clock source is now read from Xenon (move `0x8239ff40`, SetParameter `0x8239fcd8`): a **per-object phase accumulator** advanced by `rate x dt`, `rate = 2 pi / period` set once, no global clock input — deterministic under fixed-dt lockstep, no sync packet (see 'Co-op', CONFIRMED).
    - Left open (demo cannot settle): `_mover_push_out` stand-in for `0x82377470` and the 1 px step-loop gap are player-side (PS3 `Player` move step, characters-area audit), not gimmick-class data; the 0x205 player handler is the same. Doc gap: add the +0x0c Terminate row to the table.

Read against the original side by side 2026-12-27 (M8/06): move `0x8239ff40`, sound rule `0x823a0138`, draw `0x823a0208`, init `0x8239fcd8` in raw code. Fixed: the move step returns while the stage has not started (vt+0x50), ours swung from the load. Rest same (sound 0x103 at the bob when type 4 swings back into 5 degrees; rod turned, bob not: two sprite objects).
