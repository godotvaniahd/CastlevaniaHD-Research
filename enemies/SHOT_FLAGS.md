# Enemy shot region flags (audit 2026-10-30)

Which enemy-owned shots carry the **target bit 8** in their hit-region flags (`+0xb0`). Bit 8 is what the host hit code tests: a player attack box touching a region whose flags have `0x8` (or `0x10`) is a contact, and the dive kick bounces on it (`0x8244b258`, CHARACTER_PHYSICS.md "Targets"). Godot: `CharacterAttack.hit_targets` tests `flags & 0x8` of every shot in `stage.bones` (shots with HP or a hit reaction through `hurt_rect()` / `take_player_hit()`, others through `hit_rects()`), no class list.

## How the flags come about (CONFIRMED, exe 0.0.2.4 `re/xe_decompiled.c`)
- Base shot ctor `0x82481d60` sets `+0xb0` from the owner object's flags `+8`: enemy owner (bit 2 or bit 6) = `0x40000002` (and the object side bit `+8 |= 0x10`), neutral = `1`, player owner = `0x40000002 | 0x80000000` variants. The attack-info builder `0x82533088(group, id, owner, ..)` returns `owner side | 2 | element bits (0x20 and up) | 0x20000 / 0x200000`; it **never yields bit 8**.
- Bit 8 is only ever added explicitly (`+0xb0 |= 8` or a constant with bit 8, `0x20108`). A shot without such a line is not a target: a player attack passes through it and the kick does not bounce. Target-producing writes found in `re/xe_decompiled.c` (every write of `+0xb0` / `[0x2c]` with a bit-8 constant, 2026-10-30): `0x82497c10`, `0x82498ea8`, `0x8249dd88` (conditional), `0x824ab7b8`, `0x824cc510`, `0x824cff68`, `0x824d4070`, `0x824da258` (conditional), `0x824f7cd0`, `0x824f9d60`, `0x824fa768`, `0x824ee250`, `0x824a90f8`, `0x824b9cd8`, `0x824c2fa8`. A bit on a spawner or a picture without a registered box does not itself make a target.
- The region record the shot registers (`0x823c4c40`) carries `+0xb0` as its flags (record `+4`), so the flag in `+0xb0` is the region flag.
- Reaction to a player hit: the base after-hit slot `0x82484918` (vt+0x30) tests `region flags & 8` against the attacker's `flags & 7` and calls vt+0x7c / 0x80 / 0x84 / 0x88 of the shot (stubs `0x825f4170` = no reaction). Those slots decide breakable or not (column "Hit reaction").
- Godot writes the attack bit as bit 0 (`0x40000001`) where the exe has bit 1 (`0x40000002`); the low bits below `0x20` change nothing in damage (`damage.gd` reads elements from `0x20` up and `0x10000`), only bit 8 matters and is the real one.

## Row-derived flags (2026-12-21)

The earlier scan answered breakability but missed elements and knockback. Neither script establishes the original hit masks. `0x8246d8e8` indexes the base records by position. In `0x82533088`, the low eight attribute bits move left five places. The blow reader `0x82533418` uses signed halfwords (`lha` at `0x825334c0` and `0x825335d4`). A negative value sets 0x20000 at `0x82533384` **before** the optional object-handle check. The enemy base is 0x40000002. The table below reports the Godot attack-bit convention.

- Soul (0), attribute +0x12, blow +0x10. Row 9 sniper arrow (4, -300), 20 skull (2, 300), 22 Demonseed (2, 50), 23 bone (2, 150), 32 Featherblade (4, 100), 39 Flame Shot (8, -300), 40 ice needle (0x14, 200). `0x824f9fa0` copies the spawner word to each Demonseed child. The separate seed ball uses the plain target bit. `0x8249dd88` clears strong on an enemy bone, preserving blunt through deflection.
- Learning (8), attribute +0x0c, blow +8. Row 1 rifle (4, -300), 4 spray (8, -200), 8 Bone Pillar (8, 200), 9 Merman (0x10, 100), 20 Witch (0x40, 200). The rifle flash `0x824ef958` stores category 8 and row 1. `0x824efa88` passes +0x168 and +0x164 to the bullet. `0x824efb68` rebuilds flags via `0x82534a18` and `0x824efcb0` registers +0xb0.
- Glyph (3), attribute +0x0c, blow +8. Rows 0..3 are Ignis (8, 100), Grando (0x10, -100), Fulgur (0x20, 50), Nitesco (0x48, 150). The load slots replace the earlier spawn word. Only Grando adds 8.

**PS3 cross-check.** The demo's PLAYER set methods GetAttribute / GetBlow use the same offsets and sign extension in SoulSet (0x552728 / 0x552c20), LearningSet (0x5517c0 / 0x5516c4) and GlyphSet (0x553024 / 0x553120). Independent direct masks agree for ShotDollBomb (0x6c4108), ShotFrankShock (0x6c1e0c), ShotFrankMissile (0x6c2310), ShotDulaWave (0x58fbf8 / 0x6f0b18), and ShotDraHellFireChild (0x6c2fa0 / 0x6f0cb0).

`shot_flags_test` computes expected flags from the 16 extracted rows. `spittle_bone_test` checks the emitted particles and `bone_test` checks the deflected word.

## Table
| Shot (Godot class) | Exe init / evidence | Bit 8 | Godot `flags` | Hit reaction | Tag |
|---|---|---|---|---|---|
| Skeleton bone (`EnemyBone`) | `0x8249dd88`: `\|= 8` when the owner is enemy side | yes | `0x40000049` | own slot `0x8249e568` deflects (`struck`) | CONFIRMED |
| Axe Knight axe (`EnemyAxe`) | ctor `0x82498ea8` `\|= 8`; load `0x824990f0` ORs its result into the existing flags | yes | `0x40000009` | own slot `0x8249a140` (`struck`) | CONFIRMED |
| Bone Pillar fireball (`EnemyFireball`) | load `0x824da258` `\|= 8` for an enemy owner (honeb.md said "never 8": wrong, fixed) | yes | `0x40000109` | vt+0x7c directly, +0x80 / +0x84 via `0x824da8e0` to `0x824da878`: state 2 (fade), velocity 0, `+0xc0 = 0`; **breakable** | CONFIRMED ([dispatch and vtable](honeb.md), receiver bit 8, `0x82484918` → vt+0x80) |
| Creature cannonball (`EnemyCreatureBall`) | ctor `0x824cc510`: `+0xb0 \|= 0x20108` (frank.md said "no": wrong, fixed) | yes | `0x40020109` (fire, strong) | vt+0x7c / 0x80 / 0x88 (`0x824ccc58` / `0x824ccc48` / `0x824cc7c8`): flying -> explosion state `0x824cce18`; **breakable** (detonates) | CONFIRMED flag; reaction CONFIRMED from the disassembly |
| Creature bolt (`EnemyCreatureBolt`) | ctor `0x824cd6f0`: `+0xb0 \|= 0x20400`, no 8; slots are stubs | no | `0x40020401` (lightning, strong) | none | CONFIRMED |
| Yorick skull (`EnemyYorickSkull`) | load `0x824f7cd0` `\|= 8`, HP 10 | yes | `0x40000049` | HP, `0x824f97a8` | CONFIRMED |
| Sniper arrow (`EnemyArrow`) | init `0x82497c10` `\|= 8` when `+0x19c == 1` | yes | `0x40020089` | breakable (arrow doc) | CONFIRMED |
| Glasya Labolas bubble (`EnemyBubble`) | `0x824ab7b8` `= 0x82533088(8, 5) \| 8`; row 5 (Acidic Bubbles) mask `o0c` 0x402 -> element 0x40 + **poison 0x4000** (read 2026-11-22, PLAYER_AILMENTS.md 3b) | yes | `0x40004049` (fix AIL-4) | pops | CONFIRMED |
| Frozen Shade ice needle (`EnemyIceNeedle`) | load `0x824cff68` `\|= 8` (needle only, not the spawner `0x824cfba0`) | yes (needle) | `0x40000289` needle, `0x40000001` spawner | shatters | CONFIRMED |
| Aliorumnas Grando (`EnemyGlyphShot` kind 1) | `0x824d4070` `\|= 8` | yes | `0x40020209` | shatters (`0x824d5e10`) | CONFIRMED |
| Aliorumnas Ignis / Fulgur / melee orb (`EnemyGlyphShot` kind 0 / 2, `EnemyMazeOrb`) | `0x824dd6f8` / `0x824fe740` / `0x824ea928`: no 8 | no | `0x40000101` / `0x40000401` / `0x40000001` | - | CONFIRMED |
| Nova Skeleton Nitesco | `0x8250c350` glyph 3, `0x8250daa0` registers +0xb0 | no | `0x40000901` | - | CONFIRMED |
| Man-eating Plant seed ball (`EnemySeedBall`) | `0x824fa768` `\|= 8` | yes | `0x40000009` | bursts | CONFIRMED |
| Demonseed (`EnemyDemonseed`) | `0x824f9d60` sets `& 0xfffdfff7 \| 8` | yes | `0x40000049` | bursts | CONFIRMED |
| Merman spit (`EnemyMermanShot`) | ctor `0x824f7098` -> `0x82534a18`, no 8 anywhere in the class | no | `0x40000201` (was 9) | - | CONFIRMED by absence |
| Mold spore (`EnemyMoldSpore`) | `0x824dafe8` `= 0x82533088(8, 0xf)`, no 8; row 0xf (Poison Spores) has mask `o0c` 0x400 -> `0x4000` poison (the builder tail `0x82533088` maps mask bit 0x400 to hit flag 0x4000) | no | `0x40004001` (2026-11-02: poison; was 0x40000001) | - | CONFIRMED; every other `0x82533088(8, n)` / `(0, n)` row an enemy uses was re-checked 2026-11-22 (PLAYER_AILMENTS.md 3b): only row (8, 5) (Glasya bubble) and (0, 0x33) (ghost head) add an ailment bit |
| Spray particle (`EnemySpray`; Spittle Bone, White Dragon breath) | `0x8249af70` `= 0x82533088(8, 4)`, no 8 | no | `0x40020101` (was 9) | - | CONFIRMED |
| Imp Sickle Moon (`EnemySickleMoon`) | ctor `0x824de900`: `+0xb0 = 0x82533088(8, 0x16)` (slash 0x20, 0x20000), no 8 in the class (imp.md "Shots") | no | `0x40020021` | - | CONFIRMED |
| Witch Energy Flow (`EnemyEnergyFlow`) | `0x82534a18` copy of `0x82533088(8, 0x14)`, load `0x82507d30` adds nothing | no | `0x40000801` (was 9) | - | CONFIRMED (majo.md) |
| Lerajie / sniper ricochet shot (`EnemyRicochetShot`) | ctor `0x824f1b00` -> `0x82534a18`, no 8 | no | `0x40000001` (was 9) | - | CONFIRMED (snip0.md) |
| Cave Troll tongue, Gergoth spit (`0x824ac220`) | ctor -> `0x82534a18(.., 0x1c, 8)`, no 8 | no | Cave Troll `0x40000081`, Gergoth `0x40000001` | - | CONFIRMED |
| Gergoth beam | quad flags `0x40000001` (gergoth.md) | no | `0x40000001` | - | CONFIRMED |
| Harpy knife, Featherblade | `0x82481d60` base + `0x824d6ea0` / `0x824d78e0`, no 8 | no | knife `0x40000001`, Featherblade `0x40000081` | - | CONFIRMED (harpy.md) |
| Fire Demon flame | `0x824ca6a0` assigns the builder result, no 8 | no | `0x40020101` | - | CONFIRMED by absence |
| Skeleton Gunman bullet | `0x824efb68` inherits learning row 1 from the flash, no 8 | no | `0x40020081` | - | CONFIRMED by absence |
| Dullahan ground blade, Ghost Chaser | no `\|= 8` in the classes. Ghost head (Dullahan, Dracula form 2) = `0x82534a18` -> `0x82533088(0, 0x33)`: soulset row 51 `o12` 0x280, `o10` -300 -> **0x40023002** (element 0x1000, **curse 0x2000**, 0x20000) (read 2026-11-22, PLAYER_AILMENTS.md 3b) | no | blade `0x40000081` ([load and first update](dula00.md)); ghost head `0x40023001` + strong knock (fix AIL-5) | - | CONFIRMED |
| Minotaur rock (`EnemyMinoShot`, class `0x824ee250`, dig state 5) | ctor `+0xb0 \|= 8`; hit `0x824d8138` -> vt+0x84 `0x824eeea8`: owner knock or reverse, then both velocity components x -0.5, harmless (minoHD.md "Rocks", 2026-10-31) | **yes** (knocked away) | `0x40000009` | `hurt_rect` / `take_player_hit` | CONFIRMED ([owner knock and damping](minoHD.md)) |
| Minotaur fire breath (state 6) | the Spittle Bone spray emitter `0x8249a4c8`, particles as Spittle Bone | no | as Spittle Bone | - | CONFIRMED |
| Mummy ribbon (`0x824ec878`, vtable `0x821ecc10`, spec row 0x2c; mum.md) | ctor `+0xb0` = owner bit OR 2 and blunt 0x40 (builder `0x82533088(0, 0x2c)`), no target bit | no | `0x40000042` | - | CONFIRMED |
| Fire pillar, rotating needle (gimmicks) | registered with `0x30101` / `0x30081` (gimmick docs) | no | as is | - | CONFIRMED |
| Dracula form 1 Hellfire fireball | `0x824c2fa8` adds 8, `0x824c34a8` adds 0x100. Vtable `0x821eb7e8` +0x70 / +0x74 uses `0x824843c8` / `0x82484180` | yes | `0x40000109` (fire) | a hit pops the fireball | [Hellfire](x1dr00.md) |
| Brauner petrify child (`BraunerStone`) | `0x824a85e0` calls `0x824a90f8`, OR 0x8008 | yes | `0x4000800a` | breakable | [Stage F](brau.md) |
| Puppet Master summon and crawl dolls (`ShotDollBomb`) | `0x822ad480` calls `0x824b9cd8`, OR 0x22108 | yes | `0x40022109` (see below) | vt+0x30 and +0x84 → `0x824baad8`, state 4 (explode) | [Puppet Master](puppet.md) |

**Shared shots (2026-12-21).** The PS3 constructors ShotCyupa (0x6b4d88) and ShotMum (0x6bd9b8) select rows 0x1c and 0x2c. Xbox Cave Troll `0x822fda28` keeps the tongue's soul 28 word (attribute 4, blow +150). Gergoth `0x8228f3b8` writes 0x40000001 after construction. Both register +0xb0 in `0x824ace50`. Mummy `0x8233bf50` preserves soul 44 (attribute 2, blow +200) through `0x824ee058`. The two player soul factories set their own flags.

**Creature hit flags (2026-12-21).** The two cannonball registration calls in `0x824cc810` and all three bolt calls in `0x824ce188` pass +0xb0 unchanged to `0x823c4c40`. The enemy base plus the constructor masks gives 0x4002010a and 0x40020402 respectively. Both carry strong knockback. Only the cannonball has the target bit. `creature_exe_test` checks the flags at launch and after detonation.

**Doll hit flags (2026-12-21).** Both spawn paths write boss ATK at +0x110. The constructor also sets 0x100, 0x2000 and 0x20000 beyond the target bit. The base enemy shot starts at 0x40000002. Neither launch nor flight replaces +0xb0. Both registration paths (`0x82484180`, `0x824843c8`) pass it unchanged to `0x823c4c40`, which stores the full word at region +4. This yields 0x4002210a, or 0x40022109 with the Godot attack bit. The common player resolver reads 0x2000 as curse (`0x8244c4a8..0x8244c4f8`) and 0x20000 as strong knockback (`0x8244c6f8`). The shared Godot resolver reads the strong bit directly. Both lifetimes are covered by `player_ailments_ail_test`.
