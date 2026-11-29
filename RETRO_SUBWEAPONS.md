# Retro subweapons and the Javelin (DLC shot DLLs)

Five DLC subweapons, usable by Jonathan, Julius, Richter and Simon (equip mask `o20` = 0x21c = char ids 3, 4, 5, 10; not Maria / Yoko / Fuma or the
Castlevania 2 cast): **Javelin** (global id 1563, pack 02), **R. Boomerang** 1564, **R. Fire Bomb** 1565, **R. Axe** 1566, **R. Dagger** 1567 (pack 04
"Origins"; DLC_IDS.md). Source: the DLC shot DLLs `dllshotSubJavelin`, `dllshotSubFCcross`, `dllshotSubFCholywater`, `dllshotSubFCaxe`,
`dllshotSubFCknife` (note: the package directories `_scratch/rebuild/dlcpk/02` = pack 04 and `/04` = pack 02), decompiled 2026-10-28 with
`tools/ghidra/decomp_player_dll.bat Sub<name> ...` to `re/dllSub*_decompiled.c`. Pdata / helper numbers: Knife `84702e00 800 84718ed0 84718f20`, Axe
`84682e00 800 84698f00 84698f50`, Cross `84582e00 800 84598ed0 84598f20`, Holy Water `84602e00 808 84619340 84619390`, Javelin `84a82e00 808 84a98fd0
84a99020`. Constants read from the PE images (`tools/xex_extract.mjs`). Godot: `characters/belmont/belmont_retro_*.gd`, `belmont_javelin.gd`, wired in
`BelmontSubweapons` (ids 1563..1567); test `tests/characters/retro_subweapons_test.gd`. Tags per METHOD.md.

## Records (CONFIRMED data, `subweaponset_dlc02/04`)
| id | name | MP o10 | dmg o0a..o0c | re-hit o14 (frames) | o06 elements | o08 | o20 mask |
|---|---|---|---|---|---|---|---|
| 1563 | Javelin | 10 | 12..72 | 16 | 4 | -200 | 0x21c |
| 1564 | R. Boomerang | 12 | 12..72 | 20 | 65 | 200 | 0x21c |
| 1565 | R. Fire Bomb | 12 | 12..72 | 20 | 72 | 150 | 0x21c |
| 1566 | R. Axe | 10 | 10..60 | 18 | 1 | -300 | 0x21c |
| 1567 | R. Dagger | 4 | 6..36 | 1 | 4 | 50 | 0x21c |

MP matches the wiki [web] (Javelin 10, Boomerang 12, Fire Bomb 12, Axe 10, Dagger 4). The wiki "ATK +6 / +10 / +12" are the o0a values rounded. Damage uses
the shared rule (characters/jonathan.md 4: o0a + (o0c - o0a) x 0.125 x (level - 1), INT term). Counters: the use-counter slot is `id - 1551` (0..49 per character,
CONFIRMED), so ids 1563..1567 level like the base twelve.

## Shot objects (CONFIRMED code unless tagged)
All five: facing flag `+0x87` -> c = +1 (right) / -1; `vt+0x57c` (byte `+0x314`, "thrown by the player, not a child") gates the spawn shift and the
extra copies; a copy has an index `+0x284` (0 = the thrown one). The DLLs have **no hit, tile or removal code**: enemy hits, tile contacts and the
final removal are the host's shell, which calls the DLL vtable slots `+0x38` tile / `+0x40` guard region / `+0x44` contact / `+0x48` hit (DLC_ENEMIES.md "Shot hit slots"). **Read 2026-11-17 from the vtables** (per-attack docs `attacks/subweapon/r-*.md`, `javelin.md`): Dagger ends on all four; Axe ends on tile / guard / hit and pierces; Boomerang ends on tile / guard and pierces; Fire Bomb: tile = pillar, guard = out (no pillar), pierces; Javelin: tile = stick, guard = end, pierces. The "Axe ignores tiles" and "Boomerang ignores tiles" readings below were wrong.
- **R. Dagger** (init `0x84711ad8`, update `0x84711e20`): anim 3 `knife` of UY0a (below). Velocity c x **300**. Thrown dagger at cast + (c x 8, **-8**)
  (the master shift (8, -4) plus the index-0 offset (0, -4)). Level byte >= 4 spawns **one** extra, byte 8 **two**: extras at cast + (c x -4, 0) and
  (c x -12, +4). **5 s** life; then it stops, plays its end anim and is removed. = double at Lv 5, triple at Lv 9 (wiki [web] agrees).
- **R. Axe** (init `0x84691ad8`, update `0x84691e08`): anim 2 `axe`. Velocities (c x 60, **-330**), extras (c x 100, -310) and (c x 140, -290), gravity
  **640** px/s^2 without a cap, **10 s** life. Spawn at the cast point, extras at the same point. Same count rule as the dagger.
- **R. Boomerang** (init `0x84591ad8`, update `0x84591c70`): anim 0 `cros`. Spawn cast + (0, **-8**). State 0: vx = c x **120** for **0.8 s**; state 1
  (0.6 s): vx -= c x **400** dt (speed -120 at the end; part 0's anim speed `[+0x258]+0x10` ramps 1 -> 0 -> -1, read 2026-11-22, r-boomerang.md "Spin ramp"); state 2: vx = c x -120 (anim speed -1: the sprite holds frame 6) until
  |x - `+0x48`| < **6** and |y - `+0x4c`| < **16** (a host position, the thrower: INFERRED) -> removed (a catch); 5 s cap. No level effect.
- **R. Fire Bomb** (init `0x84611ae8`, updates `0x84611e00` / `0x846120b8`): anim 1 `holy w`. The child index encodes generation x 100 + k. The bomb
  (k = 0): spawn cast + (0, **-8**), vx = c x **100**, gravity **640**, 30 s cap. On the host's landing flag (`+0x8e` ground contact) state 1 spawns
  child k = 1 (**the pillar**, factory type 14) at the bomb's position (+ the ground distance `+0x8d`) and removes the bomb. A pillar (k = 1): stands
  still, hurts, anim 5; after **0.5 s** of age (`UNK_84601d08`) it spawns the next pillar **14 px** (`c x 14`) forward on the ground, index
  `+0xce` x 100 + 101, **while generation < table[level byte]**, table `0x84601d0c` = **0, 0, 1, 1, 1, 2, 2, 2, 3**. So the number of pillars is
  1 + table: 1 / 1 / 2 / 2 / 2 / 3 / 3 / 3 / 4 for levels 1..9 (the generation of the child is `+0xce`, assumed parent + 1: INFERRED). The wiki [web]
  says 3 / 4 pillars "at Lv 5 / 9": the level 9 count agrees, level 5 does not (code reading gives 2 until Lv 6): check in play.
- **Javelin** (init `0x84a91ab8`, update `0x84a91c00`): sprite = **uy00 frame 17** (80 x 16, box 14,-4 24 x 8) or **frame 18** at level byte >= 8 (104 x
  16, box 16,-6 32 x 12), selected by `vt+0x2d0(frame)`. Spawn cast + (0, **-8**), velocity (c x **350**, **-100**), gravity **640** (state 0), the
  sprite turns to the velocity direction every frame (`Function_84A91E88`: direction normalised, rotation `atan2`). 30 s cap. A tile contact
  (host) sets state 1: the spear stops, **0.5 s** later state 2 fades its alpha (255 -> 0 in **0.5 s**) and then it is removed. The init clears byte
  `+0x2a` of the part record (Knife / Axe / Boomerang set it): taken as "does not die on an enemy hit" (INFERRED).

## Hurt region of a player shot (Opus RE pass 2026-11-22, CONFIRMED)
Question: is a retro shot's slot `+0x48` ("the shot was hit by an attack", DLC_ENEMIES.md "Shot hit slots") ever called? **No, in no mode, for any of the five (and for every player-owned DLC shot whose flags come from the builder).**
- **Region flags**: the shell ctor `0x8248e1c8` takes a player owner's flags from the builder `0x82533088` = side bit (0x80000000; 0x40000000 for a possessed player) | **2** | element bits << 5 (o06 x 0x20 ...) | 0x20000 when o08 < 0 (Dagger 0x80000082, Axe 0x80020022, Boomerang 0x80000822, Fire Bomb 0x80000902, Javelin 0x80020082): the low nibble is always 2 (attack bit 1), **never the hurt bits 8 / 0x10**. The five DLLs never call the flag setter vt+0x164 and add no box records (vt+0x434 / 0x438 not called); the per-frame pull (`0x824920e0`, phase 1) only copies the pushed flags back.
- **Who finds whom** (`0x823c5098`, pair test `0x823c4ec8`): a hit is found by a query; the querier's owner gets message 1 and the found region's owner message 2, always with rec[0] = the found region and rec[1] = the querying region. The shot's own query (base update `0x824823a0`: player side mask **0xc**, Survival **0xf**) finds enemy-side attack regions (bit 2) and enemy-side guard / hurt regions (bit 3) (+ in Survival the player-side ones).
- **The shell handler `0x82484918`, message 1** (the shot's own query found rec[0]): rec[0] flag 0x10 -> vt+0x40 (guard, built); otherwise it needs **rec[1] (the shot's region) & 8**, else it returns. With no bit 8, an enemy attack box, an enemy shot or (Survival) another player's attack overlapping a retro shot does **nothing**; vt+0x48 / vt+0x4c are unreachable. Message 2 (an enemy body / breakable shot query found the shot's attack) only reaches vt+0x40 / vt+0x44.
- So the Dagger's / Axe's `+0x48` "end" code is dead for a player owner. Godot has no such path for the retro shots (no `hurt_rect` / `take_player_hit`): FAITHFUL; `retro_subweapons_test` pins it (AT-P2-2, 2026-11-22).
- Side note (Survival, M5): another player's body query (0x15) finds a retro shot's attack and sends it message 2 with rec[1] = that body (bit 8) -> vt+0x44: the Dagger ends on another player as on an enemy.

## Sprites
- Dagger / Axe / Boomerang / Fire Bomb: **UY0a** (`dlcpk/02/data/skill/UY0a/p_uy0a.opd`, 9 frames of 16 x 16, 4 anims: 0 `cros` frames 6-8, 1 `holy w`
  frame 1, 2 `axe` frames 2-5, 3 `knife` frame 0), baked to `godot/assets/fx/skill/uy0a` by `tools/rebuild_assets.mjs` (step 5f). Hit boxes: knife
  -8,-2 16 x 4; holy w -4,-4 8 x 8; axe -6,-7 13 x 13; cros -7,-6 14 x 13.
- Javelin: frames 17 / 18 of the base `uy00` set (the knife's set).
- The pillar's anim 5 is **p_FCcommon anim 5 `holy water`** (read 2026-11-22): `vt+0x2cc(anim, loop, list)` takes list 1 = the DLL's second sprite name (`0x84611a30`: `data/enemy/DLL_FCcommon/p_FCcommon.opd`), frames 12..16, 90 ticks, played once (the pillar's life); the bomb's end pop is the same set's anim 2 `fire small`. Until built (AT-P1-3) Godot draws the Holy Water
  flame (uy01 anim 0) (INFERRED). The packages' `data/shot/UB08 UB0F UB18 ram13` sets belong to the DLC souls, not the Javelin.

## Gaps (roadmap backlog "Retro subweapons")
- Hit / tile rules: closed 2026-11-17 from the DLL vtables (above); Godot fixes RD-E1, RA-T1, RB-T1, RF-G1, RJ-G1 / RJ-S1 in the attack docs.
- Pillar count at Lv 5 (wiki 3, code 2), pillar sprite and life, pillar height on slopes.
- Drops (R. The Count chapter 10 Hard; Javelin first in chapter 8) and shop prices (Dagger 80,000 / Axe 120,000 [web]): not wired, see the roadmap line.
- The Javelin's hit box rotation is approximated by rotating the box centre.
