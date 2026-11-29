# Enemy shot region flags (audit 2026-10-30)

Which enemy-owned shots carry the **target bit 8** in their hit-region flags (`+0xb0`). Bit 8 is what the host hit code tests: a player attack box touching a region whose flags have `0x8` (or `0x10`) is a contact, and the dive kick bounces on it (`0x8244b258`, CHARACTER_PHYSICS.md "Targets"). Godot: `CharacterAttack.hit_targets` tests `flags & 0x8` of every shot in `stage.bones` (shots with HP or a hit reaction through `hurt_rect()` / `take_player_hit()`, others through `hit_rects()`), no class list.

## How the flags come about (CONFIRMED, exe 0.0.2.4 `re/xe_decompiled.c`)
- Base shot ctor `0x82481d60` sets `+0xb0` from the owner object's flags `+8`: enemy owner (bit 2 or bit 6) = `0x40000002` (and the object side bit `+8 |= 0x10`), neutral = `1`, player owner = `0x40000002 | 0x80000000` variants. The attack-info builder `0x82533088(group, id, owner, ..)` returns `owner side | 2 | element bits (0x20 and up) | 0x20000 / 0x200000`; it **never yields bit 8**.
- Bit 8 is only ever added explicitly (`+0xb0 |= 8` or a constant with bit 8, `0x20108`). A shot without such a line is not a target: a player attack passes through it and the kick does not bounce. Exhaustive scan of `re/xe_decompiled.c` (every write of `+0xb0` / `[0x2c]` with a bit-8 constant, 2026-10-30): `0x82497c10`, `0x82498ea8`, `0x8249dd88` (conditional), `0x824ab7b8`, `0x824cc510`, `0x824cff68`, `0x824d4070`, `0x824da258` (conditional), `0x824f7cd0`, `0x824f9d60`, `0x824fa768`, `0x824ee250`; the rest are player casts (see below).
- The region record the shot registers (`0x823c4c40`) carries `+0xb0` as its flags (record `+4`), so the flag in `+0xb0` is the region flag.
- Reaction to a player hit: the base after-hit slot `0x82484918` (vt+0x30) tests `region flags & 8` against the attacker's `flags & 7` and calls vt+0x7c / 0x80 / 0x84 / 0x88 of the shot (stubs `0x825f4170` = no reaction). Those slots decide breakable or not (column "Hit reaction").
- Godot writes the attack bit as bit 0 (`0x40000001`) where the exe has bit 1 (`0x40000002`); the low bits below `0x20` change nothing in damage (`damage.gd` reads elements from `0x20` up and `0x10000`), only bit 8 matters and is the real one.

## Table
| Shot (Godot class) | Exe init / evidence | Bit 8 | Godot `flags` | Hit reaction | Tag |
|---|---|---|---|---|---|
| Skeleton bone (`EnemyBone`) | `0x8249dd88`: `\|= 8` when the owner is enemy side | yes | `0x40000009` | own slot `0x8249e568` deflects (`struck`) | CONFIRMED |
| Axe Knight axe (`EnemyAxe`) | ctor `0x82498ea8` `\|= 8`; load `0x824990f0` ORs its result into the existing flags | yes | `0x40000009` | own slot `0x8249a140` (`struck`) | CONFIRMED |
| Bone Pillar fireball (`EnemyFireball`) | load `0x824da258` `\|= 8` for an enemy owner (honeb.md said "never 8": wrong, fixed) | yes | `0x40000009` | vt+0x7c / 0x80 / 0x84 = `0x824da878`: state 2 (fade), velocity 0, `+0xc0 = 0`; **breakable** | CONFIRMED flag; hit path INFERRED from the base dispatch |
| Creature cannonball (`EnemyCreatureBall`) | ctor `0x824cc510`: `+0xb0 \|= 0x20108` (frank.md said "no": wrong, fixed) | yes | `0x40000009` | vt+0x7c / 0x80 / 0x88 (`0x824ccc58` / `0x824ccc48` / `0x824cc7c8`): flying -> explosion state `0x824cce18`; **breakable** (detonates) | CONFIRMED flag; reaction CONFIRMED from the disassembly |
| Creature bolt (`EnemyCreatureBolt`) | ctor `0x824cd6f0`: `+0xb0 \|= 0x20400`, no 8; slots are stubs | no | `0x40000001` | none | CONFIRMED |
| Yorick skull (`EnemyYorickSkull`) | load `0x824f7cd0` `\|= 8`, HP 10 | yes | `0x40000009` | HP, `0x824f97a8` | CONFIRMED |
| Sniper arrow (`EnemyArrow`) | init `0x82497c10` `\|= 8` when `+0x19c == 1` | yes | `0x40000009` | breakable (arrow doc) | CONFIRMED |
| Glasya Labolas bubble (`EnemyBubble`) | `0x824ab7b8` `= 0x82533088(8, 5) \| 8`; row 5 (Acidic Bubbles) mask `o0c` 0x402 -> element 0x40 + **poison 0x4000** (read 2026-11-22, PLAYER_AILMENTS.md 3b) | yes | `0x40000009`, should be `0x40004049` (fix AIL-4) | pops | CONFIRMED |
| Frozen Shade ice needle (`EnemyIceNeedle`) | load `0x824cff68` `\|= 8` (needle only, not the spawner `0x824cfba0`) | yes (needle) | `0x40000009` needle, `0x40000001` spawner | shatters | CONFIRMED |
| Aliorumnas Grando (`EnemyGlyphShot` kind 1) | `0x824d4070` `\|= 8` | yes | `0x40000009` | shatters (`0x824d5e10`) | CONFIRMED |
| Aliorumnas Ignis / Fulgur / melee orb (`EnemyGlyphShot` kind 0 / 2, `EnemyMazeOrb`) | `0x824dd6f8` / `0x824fe740` / `0x824ea928`: no 8 | no | `0x40000001` | - | CONFIRMED |
| Man-eating Plant seed ball (`EnemySeedBall`) | `0x824fa768` `\|= 8` | yes | `0x40000009` | bursts | CONFIRMED |
| Demonseed (`EnemyDemonseed`) | `0x824f9d60` sets `& 0xfffdfff7 \| 8` | yes | `0x40000009` | bursts | CONFIRMED |
| Merman spit (`EnemyMermanShot`) | ctor `0x824f7098` -> `0x82534a18`, no 8 anywhere in the class | no | `0x40000001` (was 9) | - | CONFIRMED by absence |
| Mold spore (`EnemyMoldSpore`) | `0x824dafe8` `= 0x82533088(8, 0xf)`, no 8; row 0xf (Poison Spores) has mask `o0c` 0x400 -> `0x4000` poison (the builder tail `0x82533088` maps mask bit 0x400 to hit flag 0x4000) | no | `0x40004001` (2026-11-02: poison; was 0x40000001) | - | CONFIRMED; every other `0x82533088(8, n)` / `(0, n)` row an enemy uses was re-checked 2026-11-22 (PLAYER_AILMENTS.md 3b): only row (8, 5) (Glasya bubble) and (0, 0x33) (ghost head) add an ailment bit |
| Spray particle (`EnemySpray`; Spittle Bone, White Dragon breath) | `0x8249af70` `= 0x82533088(8, 4)`, no 8 | no | `0x40000001` (was 9) | - | CONFIRMED |
| Imp Sickle Moon (`EnemySickleMoon`) | ctor `0x824de900`: `+0xb0 = 0x82533088(8, 0x16)` (slash 0x20, 0x20000), no 8 in the class (imp.md "Shots") | no | `0x40020021` | - | CONFIRMED |
| Witch Energy Flow (`EnemyEnergyFlow`) | `0x82534a18` copy of `0x82533088(8, 0x14)`, load `0x82507d30` adds nothing | no | `0x40000001` (was 9) | - | CONFIRMED (majo.md) |
| Lerajie / sniper ricochet shot (`EnemyRicochetShot`) | ctor `0x824f1b00` -> `0x82534a18`, no 8 | no | `0x40000001` (was 9) | - | CONFIRMED (snip0.md) |
| Cave Troll tongue, Gergoth spit (`0x824ac220`) | ctor -> `0x82534a18(.., 0x1c, 8)`, no 8 | no | `0x40000001` | - | CONFIRMED by absence |
| Gergoth beam | quad flags `0x40000001` (gergoth.md) | no | `0x40000001` | - | CONFIRMED |
| Harpy knife, Featherblade | `0x82481d60` base + `0x824d6ea0` / `0x824d78e0`, no 8 | no | `0x40000001` | - | CONFIRMED (harpy.md) |
| Fire Demon flame | `0x824ca6a0` assigns the builder result, no 8 | no | `0x40000001` | - | CONFIRMED by absence |
| Skeleton Gunman bullet | `0x824efb68` base ctor, no 8 | no | `0x40000001` | - | CONFIRMED by absence |
| Dullahan ground blade, Ghost Chaser | no `\|= 8` in the classes. Ghost head (Dullahan, Dracula form 2) = `0x82534a18` -> `0x82533088(0, 0x33)`: soulset row 51 `o12` 0x280, `o10` -300 -> **0x40023002** (element 0x1000, **curse 0x2000**, 0x20000) (read 2026-11-22, PLAYER_AILMENTS.md 3b) | no | blade `0x40000001`; ghost head `0x40000001`, should be `0x40023001` + strong knock (fix AIL-5) | - | CONFIRMED |
| Minotaur rock (`EnemyMinoShot`, class `0x824ee250`, dig state 5) | ctor `+0xb0 \|= 8`; hit `0x824d8138` -> vt+0x84 `0x824eeea8`: velocity x -0.5, harmless (minoHD.md "Rocks", 2026-10-31) | **yes** (knocked away) | `0x40000009` | `hurt_rect` / `take_player_hit` | CONFIRMED (push-vector step INFERRED) |
| Minotaur fire breath (state 6) | the Spittle Bone spray emitter `0x8249a4c8`, particles as Spittle Bone | no | as Spittle Bone | - | CONFIRMED |
| Mummy ribbon (`0x824ec878`, vtable `0x821ecc10`, spec row 0x2c; mum.md) | ctor `+0xb0` = owner bit | 2 only (builder `0x82533088(0, 0x2c)`), no `|= 8` in the class range | no | - | - | CONFIRMED 2026-11-08 |
| Fire pillar, rotating needle (gimmicks) | registered with `0x30101` / `0x30081` (gimmick docs) | no | as is | - | CONFIRMED |

Flag-8 shot classes with no Godot shot yet (not enemy shots we build): `0x824a90f8` (`+0xb0 \|= 0x8008`, caller `0x824a85e0`; **built 2026-11-14**: Brauner's petrify child `BraunerStone`, breakable, brau.md "Stage F"), `0x824b9cd8` (`\|= 0x22108`, caller `0x822ad480`). The other bit-8 writes in the scan are player casts (Alucard / Fuma / Charlotte objects).
