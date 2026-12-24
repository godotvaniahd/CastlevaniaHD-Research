# Player death

What the game does when a player's HP reaches 0, from the title-update `dllSoma` (base 0x83090000, `re/dllSoma_decompiled.c`, vtables read from `_scratch/somatu/soma.pe`) and the exe (`re/xe_decompiled.c`). Co-op parts (grave, skeleton, revive, -3:00): [COOP.md](COOP.md). Splash and results: [RESULTS.md](RESULTS.md). Roadmap: M1/77.

## 1. Dead flag (CONFIRMED)
- The DLL keeps HP in `P = obj+0x58` (`P+4`; MP at `P+8`). HP changes go through DLL vt+0x84 (`0x830a4938` -> `0x830a8378`, host caller `0x8244e268`) or the set `0x830a82c8`. When HP drops **below 1.0**, HP = 0, `P+0x130 = 0` and **`P+0x134 = 1`** (dying). Both HP writers empty the timed item list. A nonempty list has its end (`P+0x24c`) reset to its start (`P+0x248`) at `0x830a835c` or `0x830a8430`. In both routines the apparent copy loop is skipped because the compare uses the same register twice. Patched Soma compares against float 1 at `0x83092294`. PS3 Soma `0xb43c..0xb4b8` likewise resets the end and writes the ailment and death fields.
- `P+0x134`: 0 alive, 1 dead (hop not landed yet), **2 down** (landed, `0x830a9708`). (Not the same field as `obj+0x134`, the motion mode, which the 0x1f Enter sets to 3 for the hop.) The revive (DLL vt+0x98 `0x830a4b80`) sets it back to 0.
- Getters (DLL vtable 0x83092e50): **vt+0x9c** `0x830a4c88` = `P+0x134 != 0` (**dead**), **vt+0xa0** `0x830a4cb0` = `P+0x134 == 2` (**down**), vt+0xa8 `0x830a4cd8` = `P+0x138` (skeleton), vt+0xa4 `0x830a4cf0` sets the skeleton byte.
- While `P+0x134 != 0` the per-frame regen (`0x830a7e40`) adds no HP or MP; the host damage resolver ignores hits on a dead player (vt+0x9c, COOP.md).

## 2. State 0x1f = death (CONFIRMED)
State objects live at `obj + 4*(0x17 + N)` (ctor `0x830a00f8`; `0x830a1320(obj, N)` frees slot N first). State 0x1f: vtable `0x83093a60` = Enter `0x830a93b0`, Update `0x830a9668`, slot 2 `0x830a9708`.
- **Entry**: the hurt check `0x830ab1b0`, which every state's Update runs first, tests `P+0x134 != 0` **before** the hit type: a dead player goes to 0x1f, never to a flinch / knockback state. (Earlier docs read this test as "airborne"; corrected 2026-10-29.) No host code changes to 0x1f; the host only reads vt+0x9c / vt+0xa0.
- **Enter** `0x830a93b0` (returns at once if already down):
  - anim id **0x46** (`obj+0x248`), mode 0 (plays once). Soma: OPD **35 `yarare`** (table `0x830922e0`, entry `{35, 0}`). Every character's anim table maps 0x46 (Alucard 46, Jonathan / Charlotte / Maria 25, Shanoa 54, Julius / Yoko 28, Richter 42, Simon 15, Fuma 19; `animmap.json`).
  - ends the body afterimage trail: `0x830ab678(this, 1, 0, 0, 0)` pushes event 1 **off** (EFFECTS.md).
  - horizontal speed by hit type `obj+0x2b4`: odd 1..0xb -> 24 px/s **away from** facing; even 2..0xc -> 24 **toward** facing (`0x830921fc` = 24, `UNK_83092e34` = -24; `obj+0x250` facing); any other type (0 = no hit, e.g. HP lost to another cause) -> 0.
  - if the player is in motion mode 1 (`obj+0x134 == 1`: crouch 8, slide 0xa, hard landings 0x13 / 0x14) on the ground (`obj+0x3c`) and `obj+0x254 == 0`: velocity and acceleration 0, **no hop**. Otherwise (if `obj+0x254 == 0` and in the air it first calls vt+0x40 with 24, meaning not traced): `obj+0x134 = 3`, **velocity (vx, -64)**, **acceleration (0, 78.4)** (`0x83092220` = -64, `UNK_83092254` = 78.4).
  - hit type cleared; **death voice**: `0x830ac380(this, 0xb or 0xc)` -> `host+0x320` (bit 3 of the host random callback `obj+0x338`; 50 / 50). Cue map INFERRED: `VX_<CHAR>_OUT1` / `OUT2` (AUDIO.md).
  - skeleton (co-op): no hop, `P+0x134 = 2` at once and effect event 7 with the vx: it falls apart (COOP.md "Skeleton death").
- **Update** `0x830a9668`: no input is read. When not skeleton, not down, `vy >= 0` and on the ground: `0x830a9708` (once) zeroes velocity and acceleration and sets **`P+0x134 = 2` (down)**. The anim keeps playing; nothing else changes. The body stays where it landed (no fade, no removal in the DLL).
- Hop numbers: rise 64 px/s against 78.4 px/s^2 -> about 26 px up, **1.63 s** in the air from flat ground, about 39 px sideways.

## 3. Host: what follows (CONFIRMED)
- **Solo**: the stage update `0x825950b0` asks `0x8245cf08` every frame; it is true when every present player is **dead (vt+0x9c) or a skeleton**. So on the frame HP hits 0 the result is **-2** (flag 0x200), the stage clock stops (flags 0xea00 return early), and the **Failed** splash starts at once (RESULTS.md: 1.5 s fade-in, 2.0 s hold, 2.0 s fade-out, then 0.5 s to black and Results). The death hop plays under the splash. Solo has no skeleton and no revive.
- **Online co-op** (`0x8244eab0`, COOP.md): waits for **down** (vt+0xa0), then the grave spawns at the death spot; 2.0 s after down the local player becomes a skeleton (`0x8244ece0`), respawns (`0x8244e608`) and gets three 5.0 s timers.
- Revive (Water of Life, boss chest): DLL vt+0x98 `0x830a4b80` = HP refill, `P+0x134 = 0`, ChangeState 8 or 1 (by vt+0x28c), anim reset.
- Camera: no death handling found in the camera code (CAMERA.md); it keeps following the body (INFERRED).

## 4. Godot (built 2026-10-29)
- `Player.die(hit_type)` = 0x1f Enter, `Player._dead_step(dt)` = 0x1f Update (hop with its own 78.4 gravity, `down` on landing, anim `a035` held). `dead` = vt+0x9c, `down` = vt+0xa0. Any character plays its own 0x46 anim through `CharacterDef.soma_remap()` (data-driven, no per-character code).
- `PlayerDamage.take_hit`: a lethal hit calls `die()` instead of the flinch / knockback and plays the death voice; `died` -> `StageSession.end(-2)` as before.
- Test: `tests/characters/player_death_test.gd`.
- INFERRED / not built: `obj+0x254` treated as 0; the in-air vt+0x40 call; effect type 1 (dust) at the start; the water scaling of the integrator (`0x830a7e40` param 4) is not applied to the hop; Godot's splash still starts after its 1.0 s stand-in (`StageSession.SPLASH_DELAY`, M1/31) instead of at once.
