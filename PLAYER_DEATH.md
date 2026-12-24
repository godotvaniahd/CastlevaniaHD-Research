# Player death

What the game does when a player's HP reaches 0, from the title-update `dllSoma` (base 0x83090000, `re/dllSoma_decompiled.c`, vtables read from `_scratch/somatu/soma.pe`) and the exe (`re/xe_decompiled.c`). Co-op parts (grave, skeleton, revive, -3:00): [COOP.md](COOP.md). Splash and results: [RESULTS.md](RESULTS.md). Roadmap: M1/77.

## 1. Dead flag (CONFIRMED)
- The DLL keeps HP in `P = obj+0x58` (`P+4`; MP at `P+8`). HP changes go through DLL vt+0x84 (`0x830a4938` -> `0x830a8378`, host caller `0x8244e268`) or the set `0x830a82c8`. When HP drops **below 1.0**, HP = 0, `P+0x130 = 0` and **`P+0x134 = 1`** (dying). Both HP writers empty the timed item list. A nonempty list has its end (`P+0x24c`) reset to its start (`P+0x248`) at `0x830a835c` or `0x830a8430`. In both routines the apparent copy loop is skipped because the compare uses the same register twice. Patched Soma compares against float 1 at `0x83092294`. PS3 Soma `0xb43c..0xb4b8` likewise resets the end and writes the ailment and death fields.
- `P+0x134`: 0 alive, 1 dead (hop not landed yet), **2 down** (landed, or the death anim ended: `0x830a9708`). (Not the same field as `obj+0x134`, the motion mode, which the 0x1f Enter sets to 3 for the hop.) The revive (DLL vt+0x98 `0x830a4b80`) sets it back to 0.
- Getters (DLL vtable 0x83092e50): **vt+0x9c** `0x830a4c88` = `P+0x134 != 0` (**dead**), **vt+0xa0** `0x830a4cb0` = `P+0x134 == 2` (**down**), vt+0xa8 `0x830a4cd8` = `P+0x138` (skeleton), vt+0xa4 `0x830a4cf0` sets the skeleton byte.
- While `P+0x134 != 0` the per-frame regen (`0x830a7e40`) adds no HP or MP; the host damage resolver ignores hits on a dead player (vt+0x9c, COOP.md).

## 2. State 0x1f = death (CONFIRMED)
State objects live at `obj + 4*(0x17 + N)` (ctor `0x830a00f8`; `0x830a1320(obj, N)` frees slot N first). State 0x1f: vtable `0x83093a60` = Enter `0x830a93b0`, Update `0x830a9668`, slot 2 `0x830a9708`.
- **Entry**: the hurt check `0x830ab1b0`, which every state's Update runs first, tests `P+0x134 != 0` **before** the hit type: a dead player goes to 0x1f, never to a flinch / knockback state. (Earlier docs read this test as "airborne"; corrected 2026-10-29.) No host code changes to 0x1f; the host only reads vt+0x9c / vt+0xa0.
- **Enter** `0x830a93b0` (returns at once if already down):
  - anim id **0x46** (`obj+0x248`), mode 0 (plays once). Soma: OPD **35 `yarare`** (table `0x830922e0`, entry `{35, 0}`). Every character's anim table maps 0x46 (Alucard 46, Jonathan / Charlotte / Maria 25, Shanoa 54, Julius / Yoko 28, Richter 42, Simon 15, Fuma 19; `animmap.json`).
  - ends the body afterimage trail: `0x830ab678(this, 1, 0, 0, 0)` pushes event 1 **off** (EFFECTS.md).
  - horizontal speed by hit type `obj+0x2b4`: odd 1..0xb -> 24 px/s **away from** facing; even 2..0xc -> 24 **toward** facing (`0x830921fc` = 24, `UNK_83092e34` = -24; `obj+0x250` facing); any other type (0 = no hit, e.g. HP lost to another cause) -> 0.
  - **Low posture (corrected 2026-12-24; the older text took `obj+0x254` as always 0).** `obj+0x254` = **room to stand** (host test `0x82455910`, written every update through vt+0x15c, PLAYER_AILMENTS.md 2a; PS3 `PlayerAction::IsEnableStand`). Motion mode 1 = `obj+0x134 == 1`: crouch 7 / 8, crouch attack 0x18, slide 0xa, low flinch 0x1b, hard landings 0x13 / 0x14.
    - mode 1, **no** room to stand, on the ground (`obj+0x3c != 0`): velocity and acceleration 0, **no hop**.
    - mode 1, **no** room to stand, no floor: first vt+0x40(24), or 32 with the ceiling byte `obj+0x38` set = the pending y shift `obj+0x54` (px down; PS3 `PlayerAction::AdjustFallPosition`, the same call as the low-posture fall shift in PLAYER_PHYSICS.md), then the hop.
    - every other case, **including a crouch, slide or hard landing with room to stand: the normal hop**.
    - Listing dllSoma `0x830a94e8..0x830a9568`; PS3 `PlayerActionBase_Dead::Initialize` `0x12178..0x121cc` has the same branches.
  - The hop: `obj+0x134 = 3`, **velocity (vx, -64)**, **acceleration (0, 78.4)** (`0x83092220` = -64, `UNK_83092254` = 78.4).
  - hit type cleared; **death voice**: `0x830ac380(this, 0xb or 0xc)` -> `host+0x320` (bit 3 of the host random callback `obj+0x338`; 50 / 50). Cues CONFIRMED from every DLL's cue-name table vt+0x450 (section 5).
  - skeleton (co-op): no hop, `P+0x134 = 2` at once and effect event 7 with the vx: it falls apart (COOP.md "Skeleton death").
- **Update** `0x830a9668`: no input is read. When not skeleton, not down, `vy >= 0` and on the ground: `0x830a9708` (once) zeroes velocity and acceleration and sets **`P+0x134 = 2` (down)**. The anim keeps playing; nothing else changes. The body stays where it landed (no fade, no removal in the DLL).
- **Anim end (added 2026-12-24)**: `0x830a9708` is also this state's vtable slot 2, which the host calls through DLL vt+0x188 (`0x830a5100`) when the body anim ends (`0x824476b8`; PLAYER_PHYSICS.md "Anim end"). So the hop ends at **the landing or the end of anim 0x46, whichever comes first**: velocity and acceleration become 0 and the player is down, even in the air. On flat ground this happens for Jonathan and Yoko (section 5), and for anyone on a long enough fall.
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
- Trail off at death: built (`PlayerLook._body_trail_step` stops the trail while `dead`). There is no dust at the death start in the original.
- Splash: built 2026-11-22. `StageSession._show_splash` runs on the result frame; `SPLASH_DELAY` is gone (menus/game-over.md MN-game-over-3).
- **Mismatches found 2026-12-24, NOT built: PD-1, PD-2 and PD-3 (section 6).**

## 5. The other characters (read 2026-12-24, CONFIRMED)
Method: PE images of all 11 patched DLLs (`tools/xex_extract.mjs`). In each DLL exactly one function stores 0x46 into `obj+0x248`, and it is slot 0 of one state vtable. Enter, Update and landing were compared instruction by instruction with dllSoma, constants read from each image. The hop constants are in every DLL as float loads (24, -24, 32, -64, 78.4), not as literals in the code, so the decompile text does not show them.

| DLL | vtable | Enter / Update / landing | Hop vx, vy, g | Shift | Voice 0xb / 0xc | Anim 0x46 = OPD | Anim end | Against dllSoma |
|---|---|---|---|---|---|---|---|---|
| Soma | `0x83093a60` | `830a93b0 / 830a9668 / 830a9708` | +-24, -64, 78.4 | 24 / 32 | `VX_SOM_OUT1 / 2` | 35 | 7.09 s | reference |
| Alucard | `0x830039c8` | `8301a9b8 / 8301ac48 / 8301ace8` | same | same | `VX_ALC_OUT1 / 2` | 46 | 3.00 s | same; random bit read through the helper `0x8301ca60` |
| Jonathan | `0x83123a78` | `83139e38 / 8313a0f0 / 8313a190` | same | same | `VX_JON_OUT1 / 2` | 25 | **1.20 s** | same |
| Charlotte | `0x831b3ad8` | `831c8c38 / 831c8ef0 / 831c8f90` | same | same | `VX_CHA_OUT1 / 2` | 25 | 1.84 s | same |
| Shanoa | `0x83243974` | `832589f0 / 83258ca8 / 83258d48` | same | same | `VX_SHA_OUT1 / 2` | 54 | 2.99 s | same (two redundant loads) |
| Yoko | `0x833f38ac` | `8340a8f0 / 8340aba8 / 8340ac48` | same | same | `VX_YOK_OUT1 / 2` | 28 | **1.49 s** | same |
| Maria | `0x834838e0` | `83498498 / 83498750 / 834987f0` | same | same | `VX_MAR_OUT1 / 2` | 25 | 2.59 s | same |
| Julius | `0x832d3a90` | `832ec780 / 832eca38 / 832ecad8` | same | same | `VX_JUL_OUT1 / 2` | 28 | 2.65 s | same |
| Richter | `0x833639f4` | `83379a88 / 83379d40 / 83379de0` | same | same | `VX_RIC_OUT1 / 2` | 42 | 2.65 s | same |
| Simon | `0x835a34f8` | `835ba888 / 835bab40 / 835babe0` | same | same | `VX_CIM_DAM` / empty (silent) | 15 | 2.65 s | same |
| Fuma | `0x83633490` | `8364a890 / 8364ab48 / 8364abe8` | same | same | empty / empty (silent) | 19 | 2.90 s | same |

- **Anim end against the hop** (tick sums of the OPD anims, (ticks - 1) / 59.94; the flat-ground hop lands after 1.65 s): Jonathan (73 ticks) stops **about 21 px above the floor**, 29 px from the start, and Yoko (90 ticks) **about 10 px above it**; both are down there and nothing pulls them further. The other nine land first. The code path is CONFIRMED (slot 2 is the landing routine in all 11 DLLs, vt+0x188 is equal in all 11); the two heights are calculated, not seen in Xenia (INFERRED).
- Also equal in all 11: hurt check (dead test first), HP writer vt+0x84, dead / down / skeleton getters vt+0x9c / 0xa0 / 0xa8, revive vt+0x98, y shift vt+0x40, room-to-stand setter vt+0x15c, effect push, voice setter, and the mover integrator (`0x830a7e40` in dllSoma).
- **Godot, for each of the 11**: one shared `Player.die` / `_dead_step` with these constants, anim through `CharacterDef.soma_remap()` (`animmap.json` 0x46 = the OPD column), voice through `SePlayer.death_cue` (Simon from `VOICE_TABLE`, Fuma in `NO_VOICE`). Anim, voice and hop constants equal the table for every character. PD-1 and PD-2 apply to all 11 alike; PD-3 shows for Jonathan and Yoko.
- PS3 twin (demo dllsoma): `PlayerActionBase_Dead::Initialize` `0x12010`, `Update` `0x12368`. It calls `StopBlur` (event 1 off), `GetDamage`, `GetDirection`, `IsEnableStand`, `AdjustFallPosition`, `ReqVoice` in the same order. `onFinishAnime` `0x12310` = slot 2: stop and down, as on Xbox.

## 6. Godot fix items (2026-12-24, NOT built)
- **PD-1: a crouching, sliding or hard-landing player must hop when there is room to stand.** `Player.die()` in `godot/godot/characters/common/player.gd` sets `still := on_ground and (crouching or slide_t >= 0.0 or hard_landing())`; the original also needs `obj+0x254 == 0` (section 2). Fix: `still := on_ground and low_posture() and not can_stand()`, taken before the state fields are cleared. The no-floor shift needs nothing extra: `_lose_ground` already applies 24 / 32 when a low posture loses the floor. Test: in `player_death_test.gd`, case 3 asserts the wrong rule today (crouch in the open = no hop); change it to expect vy -64, vx 24, gravity 78.4, and add the same crouch under a ceiling with no room to stand, which must stay in place and be down at once. Repeat for a slide.
- **PD-2: the hop in water.** All 11 DLLs run one integrator with the in-water byte `obj+0x2d4` as its flag (`0x830a7e40`, caller `0x830a4400`; r5 = the flag): in water x moves by 0.5 vx, y by 0.5 vy **only while vy > 0** (rising is not scaled), both accelerations are x 0.5, stored vy is capped at 480 (so 240 px/s on screen). `_dead_step` ignores water. Test: death in a water volume, vx 12 px/s, rise deceleration 39.2, falling displacement 0.5 vy.
- **PD-3: the end of the death anim ends the hop.** `_dead_step` waits for the floor only. Fix: when the body clock has completed anim 0x46 (`_body.completed`, as `_turn_animation_end` does), set `down`, zero `vel` and `death_vx`, and leave the height as it is. Test: Jonathan on flat ground is down after 72 ticks (1.20 s) about 21 px up, Yoko after 89 ticks about 10 px up, Soma still lands first; a Charlotte death over a deep drop stops after 110 ticks. Ask V for a Xenia look at Jonathan's death before building it, since a body that stays in the air looks like a bug.
- **Side finding, normal movement (not a death item):** the same integrator is the "untraced" scale of gimmicks/sluice.md "Soma in water". While falling in water the stored vy grows by 290 px/s^2 and only half of it moves the body, so the visible fall accelerates at **145 px/s^2** up to 240, and the full stored speed returns on leaving the water. Godot (`player.gd`, `WATER_GRAVITY` 0.5, `WATER_MAX_FALL` 240) halves vy at the entry and then accelerates the visible speed at 290. CONFIRMED code; needs its own fix item with `soma_water_test`.
