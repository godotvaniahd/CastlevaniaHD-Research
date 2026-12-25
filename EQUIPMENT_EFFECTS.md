# Armour and accessory effects (how the guardset fields reach the player)

Scope: the 231 rows of `guardset_named.json` (armour, accessories, rings, brooches). Weapons, use items and subweapons are not covered. Settled facts are in [FACTS.md](FACTS.md) "Combat". Addresses are the patched (title-update) exe `default.xex` and `dllSoma.dll`.

Sources used: Ghidra decompile of `default.xex` (project copy, not `tools_ext/proj`), `re/xe_decompiled.c` and `re/dllSoma_decompiled.c` (both from the title-update build), float constants read from the extracted PE images, and `docs/guide.md` for the defence cross-check. Nothing in Godot was changed.

## 1. Record layout (guardset row, 0x4E = 78 bytes, big-endian)

| Offset | Field (`guardset_named.json`) | Meaning | Tag | Evidence |
|---|---|---|---|---|
| 0x0e | `o0e` u16 | **Effect type t** = stat index n (`GetStat(n)` = block[11+n]). 0 = no effect | CONFIRMED | `0x8245e2b0` |
| 0x2c | `o2c` s16 | **Effect value v** (sign and scale below) | CONFIRMED | `0x8245e2b0` |
| 0x2e | `o2e` s16 | STR bonus, added to struct +0x1c | CONFIRMED (setter and getter trace below) | `0x8245e2b0`, same map as weapon 0x0e (`0x8245df78`) |
| 0x30 | `o30` s16 | INT bonus, struct +0x20 | same as above | |
| 0x32 | `o32` s16 | CON bonus, struct +0x24 (CON is halved into DEF in the menu, COMBAT.md) | same as above | |
| 0x34 | `o34` s16 | MND bonus, struct +0x28 | same as above | |
| 0x36 | `o36` s16 | LCK bonus, struct +0x2c | same as above | |
| 0x38 | `o38` s16 | HP bonus (max HP), struct +0x08 | same as above | |
| 0x3a | `o3a` s16 | MP bonus (max MP), struct +0x0c | same as above | |
| 0x3c | `o3c` s16 | **DEF**. Read by `0x8246e658` (guardset rec+0x3c) and summed over the 6 armour slots in `0x8245aa88` together with the weapon rec+0x20 of both hands (section 4b). Also matches `docs/guide.md` on 158 of 159 boxes | CONFIRMED (2026-10-23) | `0x8245aa88`, `0x8246e658`, `0x8246c8a8` |
| 0x10 + 0x12 | `o10` `o12` (u32 `o10<<16 \| o12`) | **Who may equip it**: bit mask. Read by the item permission check `0x823c98b0` (kind 4 reads u32 at +0x10) | CONFIRMED, bit = character id − 1 | `0x823c98b0` |
| 0x14..0x28, 0x2a | `o14`..`o2a` (12 s16) | Eight elemental resistances followed by Curse, Poison, Stone and Blood. See the setter trace below. | CONFIRMED | `0x8245e2b0` |
| 0x40..0x4c | `o40`..`o4c` | Not read by the armour path in this pass (`o40` equals the row index in most rows) | OPEN | |
| `o08`, `o0a`, `o0c`, `o3e`, `o42`, `o44`, `o46`, `o48`, `o4a`, `o4c` | | Not read in this pass. Values are listed in `EQUIPMENT.md`. Likely slot/category and price-like fields, not verified | OPEN | |

Count check: 193 of 231 rows have t = 0; 38 rows have t in 1..0x2b (see section 3).

## 2. How equipment becomes player stats

1. **Rebuild `0x8245abe8`.** Clears a 0x180-byte struct (`0x82459d78`). If the player's `vt+0xa8()` is true (skeleton form, COOP.md) it does nothing else, so skeleton Soma ignores all equipment. Otherwise it walks the 15 equip slots (`param_1 + 4*slot`, slot ids from the equip array), gets the item kind from the id thresholds (`0x821d487c`; kind 4 = guardset rows 551..1550), and calls the builder `0x8245df78` with the local row index. After the loop it calls `0x8245ad10` (tail call to the save/restore helper in this project copy; body described in COMBAT.md).
2. **Builder `0x8245df78`** dispatches by kind: kind 3 = weapon row (`0x96` table `0x8291d970`, fields 0x0e..0x1a); kind 4 = armour row → `0x8245e2b0`; kind 6 = soul row → `0x8245ede8` (not part of this doc).
3. **Accumulator `0x8245e2b0`** (armour). Adds the row's bonuses (section 1) into struct and applies the effect t/v to the block at **struct+0x60** (`block[11+t] += v`, with the exceptions in section 3).
4. **Block → player.** `0x8245b008` scales block[0..1] by 0.2 and block[2..3] by 1/3 (constants `0x82103d38`, `0x821df680`, read from the PE, CONFIRMED), then passes the block to the DLL (`vt+0x74..0x80`, `vt+0x14c`). The DLL keeps it at P+0x168 and `GetStat(n) = block[11+n]` (COMBAT.md, CONFIRMED).
5. **Host reader `0x82452ed0(player, n)`.** Returns 0 when `vt+0xa8()` is true (skeleton), else `vt+0x154(n)` = GetStat(n). Every host stat read below goes through this wrapper (CONFIRMED).

## 3. Effect type t → stat, sign and scale

Rules in `0x8245e2b0` (CONFIRMED from decompile):
- Only t in 1..0x2b is used (t = 0 and t > 0x2b do nothing).
- For t in 0x14..0x16, 0x1b and 0x1e only v < 0 counts. For all other t only v > 0 counts. (Skull Ring -10, Feather Gear -20 and Heavy Armor -20 are the negative cases.)
- t 0x0a..0x0e and 0x12 add **1 per item** (count), not v.
- t 1, 2 and 0x24 keep the **maximum** v in block[7], block[9], block[10].
- t 0x1e keeps the **minimum** v in block[8] (not a GetStat slot).
- t 6, 7, 8, 9 add v to block[1], block[0], block[3], block[2] (regen, see the note below).
- t 0x18 / 0x19 call `0x8245ece8` (hour windows below).
- Every other t: `block[11+t] += v`.

| t | Stat (GetStat n) | Items (v) | Scale and sign | What it does (reader) | Tag |
|---|---|---|---|---|---|
| 1 | block[7] max | Winged Boots (50), Mercury Boots (20) | max v, run speed | Winged/Mercury run speed 50/20 (COMBAT.md) | CONFIRMED (fold), use from COMBAT.md |
| 2 | block[9] max | Slick Boots (10) | max v | slide (COMBAT.md) | CONFIRMED (fold) |
| 3 | GetStat 3 | Spiked Boots (50) | +v | kick attack power x(1 + 0.01 x (s3 + s4 x kicks)), section 4b | CONFIRMED (code); built (`Player.kick_equip_mult` in `kick_power()`) |
| 4 | GetStat 4 | Combo Boots (10) | +v | same factor, x `obj+0x258` = kick hits since leaving the ground (cap 100) | CONFIRMED (code); as above |
| 5 | GetStat 5 | Gambler Glasses (1) | +v | not traced | OPEN |
| 6 | block[1] (MP/s regen) | Chaos Ring (2), Sage Ring (1), Robe Decollete (2) | +v, then x0.2 → MP/s | Sage +0.2 MP/s, Chaos/Robe +0.4 MP/s | CONFIRMED (fold, scale 0.2) |
| 7 | block[0] (HP/s regen) | (none in data) | x0.2 | HP/s | CONFIRMED (fold) |
| 8 | block[3] (MP/s moving) | (none in data) | x1/3 | MP/s while moving | CONFIRMED (fold) |
| 9 | block[2] (HP/s moving) | Healing Mail (1) | x1/3 → +0.333 HP/s while moving | HP/s while moving | CONFIRMED (fold, scale 1/3) |
| 0x0a (10) | GetStat 10 (count) | Soul Eater Ring (1) | +1 per ring | soul drop roll: `x=(x+5)*1.5` once per ring (`0x82243248`, FACTS) | CONFIRMED |
| 0x0b (11) | GetStat 11 (count) | Gold Ring (1) | +1 per ring | Each ring raises the money tier by one unless the candle forces tier 7. The candle counts equipped type 11 directly (`0x82382ba0`). | CONFIRMED |
| 0x0c (12) | GetStat 12 (count) | Master Ring (1) | +1 per ring | use-counter points per shot hit x int(1 + count) x stage float 0 (`0x8245d008`, characters/jonathan.md 4) | CONFIRMED |
| 0x0d (13) | GetStat 13 (count) | Miser Ring (1) | +1 per ring | Adds `count × min(gold × 0.000001, 10)` to weapon ATK. Fractional until later damage conversion. See below. | CONFIRMED |
| 0x0e (14) | GetStat 14 (count) | Thief Ring (1) | +1 per ring | item drop roll: same `x=(x+5)*1.5` loop per ring (`0x82242f18`) | CONFIRMED |
| 0x0f (15) | GetStat 15 | Astral Ring (30) | +v | GetMPEx returns HP − 1 and AddMPEx charges HP when equipped. Verified for Soma, Yoko and Maria ([Stone cost](USE_ITEM_EFFECTS.md)). | CONFIRMED |
| 0x11 (17) | GetStat 17 (sum) | Astral Brooch (1), Blood Cloak (1) | +v | When the wearer takes a damaging hit that reaches the end of the player resolver `0x8244bf10`, restore the summed value in MP, capped at max MP. Both items give +2 together. | CONFIRMED, implementation tracked in M1/73 |
| 0x12 (18) | GetStat 18 (count) | Heart Brooch (1) | +1 per item | heart-mode candle drop (COMBAT.md) | CONFIRMED (fold), use from COMBAT.md |
| 0x13 (19) | GetStat 19 | Hercules Ring (10) | any v != 0 | clears the "strong hit" flag S in `0x8244c6f8` | CONFIRMED |
| 0x15 (21) | GetStat 21 | Skull Ring (-10) | only v < 0 | `0x8244df80` each update: if != 0, DLL `vt+0x140(1, 1)` sets ailment bit 1 and host timer `+0xb00` = 10 s (re-armed while worn). Ailment 0 is the same with t 0x14 and 30 s (no item). Bit 1 = CURSED (game status text; MP drain, [PLAYER_AILMENTS.md](PLAYER_AILMENTS.md)) | CONFIRMED (code); built 2026-11-02 |
| 0x17 (23) | GetStat 23 | Tough Ring (30) | +v | **flinch time** (section 4) | CONFIRMED |
| 0x18 (24) | Direct stat bonus | Sunstone (2) | +2 to all five attributes | 06:00 inclusive to 18:00 exclusive | CONFIRMED |
| 0x19 (25) | Direct stat bonus | Moonstone (2) | +2 to all five attributes | 18:00 inclusive to 06:00 exclusive | CONFIRMED |
| 0x1a (26) | GetStat 26 | Staurolite (10) | +v | Cross and R. Boomerang (subweapon rows 3 and 0xd) shot damage x (1 + 0.01 v) (`0x82533878`) | CONFIRMED |
| 0x1b (27) | GetStat 27 | Feather Gear (-20) | only v < 0 counts; any v != 0 sets S | **damage taken x(1 + v/100)** when v < 0 (`0x82452198`) and **strong knockback** S = 1 (`0x8244c6f8`) | CONFIRMED (code); sign vs item text OPEN (section 6) |
| 0x1c (28) | GetStat 28 | Impervious Mail (80) | +v | **block chance** per hit (section 4) | CONFIRMED; built |
| 0x1d (29) | GetStat 29 | Ancient Armor (20) | +v | **every hit deals max HP x v x 0.01** instead of the computed damage (section 4) | CONFIRMED; built |
| 0x1e (30) | block[8] min | Heavy Armor (-20) | min v kept | −20 percentage points in the walk-speed calculation, added to the boots bonus before multiplication | CONFIRMED |
| 0x20 (32) | GetStat 32 | Spiked Mail (20) | +v | Adds a Stab attack using the body shape, power 20 and 0.5 s re-hit time | CONFIRMED |
| 0x21 (33) | GetStat 33 | Brilliant Mail (5) | +v | every subweapon shot damage x (1 + 0.01 v) (`0x82533878`) | CONFIRMED |
| 0x22 (34) | GetStat 34 | Fury Plate (50) | +v | a hit sets host timer `+0xb68` = 10 s; while it runs DEF x(1 + v/100) (`0x82451aa8`) | CONFIRMED; built |
| 0x23 (35) | GetStat 35 | Cape of Invisibility (5) | +v | the player's fade `+0x6c` (+-1.5 / s) turns the body into an optical-camouflage refraction of the background (section "Cape of Invisibility"), turns the body trail off at full fade, hides the poison / curse aura | CONFIRMED 2026-11-27 (fade value built BA-T1; look built CI-1) |
| 0x24 (36) | block[10] max | Moonwalkers (20) | max v | back-dash speed 20 (COMBAT.md) | CONFIRMED (fold), use from COMBAT.md |
| 0x25 (37) | GetStat 37 | Blessed Ankh (30) | +v | +30% per copy on positive HP and combined HP/MP items. Pure MP bypasses the multiplier (`0x8245b100`, [use items](USE_ITEM_EFFECTS.md)). | CONFIRMED |
| 0x29 (41) | GetStat 41 | Dragon Helm (20) | +v | enemy DEF x(1 - v/100) on the wearer's hits (`0x8245f3c8`, COMBAT.md) | CONFIRMED; built 2026-12-24 (`HitCheck.strike`) |
| 0x2a (42) | GetStat 42 | Bloodstone (30) | +v | If positive, round blood recovery up after multiplying by `1 + v/100` | CONFIRMED |
| 0x2b (43) | GetStat 43 | Berserker Mail (50) | +v | damage taken x(1 + v/100) in `0x8244bf10`; damage dealt x(1 + v/100) per attacking player (`0x8245f478`) | CONFIRMED; built, dealt 2026-12-24 (`HitCheck.strike`) |

Note on the regen rows: the 0.2 and 1/3 scales are applied in `0x8245b008` to blocks 0..3, so the t 6..9 values are per-second rates after that scale.

## 4. Stat readers (host and DLL)

Constants below were read from the PE images (`default.xex`, `dllSoma.dll`), not from the decompile text.

**Block chance, `0x1c` (Impervious Mail).** In the damage resolver `0x8244bf10` (decompile line ~305016), when the hit is blockable and flag `0x10000` is clear: `roll = RNG % 10000`; blocked if `roll < 10 x (LCK + GetStat(0x1c))`, with 10 = `0x82103b00`. So the chance per hit is **(LCK + stat) / 1000**: 80 gives 8% plus LCK/1000. A block cancels the damage (returns -1, plays effect `0x82228d38` kind 2), does **not** set the invincibility byte `+0x9a0` (so contact is re-rolled every frame it overlaps) and is skipped for percent damage (flag `0x10000`). `LCK` here = `vt+0x2d4` (base) + `vt+0x31c` (bonus) via `0x822300f0`, the same LCK as the drop rolls; `roll` is `RNG % 10000` against `10 x int(LCK) + int(10 x stat)`; stat 0 never blocks. **Second input of the flag (corrected 2026-10-23 review):** `vt+0x21c() < 0`; `vt+0x21c` of Soma's main vtable `0x83093530` is the getter `0x830a6588` (`lfs f1, 0x2bc(r3)`), so it reads `obj+0x2bc`, the damage-cut fraction (`d *= 1 - cut` in `0x82452198`). The state inits (dllSoma decompile lines 1087, 3528, 6190, 6328) store 0.0, but the **state 0x27 Enter `0x830a2790`** (it sets anim 0xe9, which is state 0x27 in PLAYER_PHYSICS.md's state -> anim table) stores `0x830922c0` = **-1.0** (read from the TU dllSoma image), and its update `0x830a2868` sets it back to 0.0 when it leaves (line 1662). So while Soma is in state 0x27 **every blockable, non-percent hit is blocked**, with or without Impervious Mail; outside it the flag comes from the roll only. The state 0x27 update drains MP (`vt+0x94(-(obj+0x2fc x obj+0x234))`) while input bit 8 is held and `obj+0x2f8 == 0x24`, else it ends; it is entered by the RB hold gate `0x830a3060` with RB soul `obj+0x2f8` == **0x24 = Final Guard** (soul local, not a record id) on the ground (read 2026-11-21, attacks/soul/final-guard.md). Godot checks the Final Guard skill before the equipment roll in `player_damage.gd` (SO-B2-6). The earlier reading "positive cut, false for Soma" was wrong (the constant is -1.0). CONFIRMED (formula, constants, LCK source, getter, -1.0 writer).

**4b. DEF, kick factor, Berserker, Fury (CONFIRMED 2026-10-23).**
- `0x82451aa8`: `DEF = (equipDEF + 0.5 x (CON_base vt+0x2cc + CON_bonus vt+0x314)) x (1 + 0.01 x GetStat(0x22) if timer +0xb68 > 0)`. `equipDEF` = `0x8245aa88(player+0x9c8)` = 8 equip slots summed: slots 0 and 1 (hands) read weaponset rec+0x20 (`0x8246c8a8`), slots 2..7 read guardset rec+0x3c (`0x8246e658`); a two-handed weapon sits in both hands, so its DEF counts twice. Skeleton form (`vt+0xa8`) uses 0. The timer is counted down by dt (decompile line 302211) and set to 10 s on every damaging hit while GetStat(0x22) > 0.
- Resolver order after `0x82452198` (DEF, resists, cut, Feather Gear, minimum 1; the percent branch skips cut, Feather and that minimum): Ancient Armor replaces the damage; Berserker x(1 + s/100) when s > 0; attacker Berserker (`0x8245f478`); Fury timer armed; minimum 1; HP -= (int)damage; then the Astral Brooch / Blood Cloak test (t 0x11).
- Kick power (`0x830a63d0`, attack info by anim id): `int((1 + 0.01 x k) x (0.25 x p + 1))` with `p` = the function's float argument. **Anims 0x2d / 0x2e** (dive kick): `k = GetStat 3 + GetStat 4 x obj+0x258`. **Anims 0x17..0x1b**: `k = GetStat 3` only (Spiked Boots; the Combo Boots term is skipped). Other anims: `k = 0`. `obj+0x258` is incremented in the state update `0x830ae1a8` on each kick hit event (`vt+0x1d8`, cap 100) and cleared every update of `0x830a42e8` while the motion mode (`obj+0x134`, `vt+0x28c`) is 0 or 1 (ground). The 0x17..0x1b anim ids are not mapped to moves.

**Ancient Armor, `0x1d` (CONFIRMED 2026-10-23).** In the resolver `0x8244bf10`, after the normal damage `0x82452198(dmg, player)` is computed (DEF, Feather Gear), `if GetStat(0x1d) > 0` the damage variable is **replaced** by `maxHP x stat x 0.01` (`maxHP` = `vt+0x2b8`, `0.01` = `0x821c8af0`), so with 20 every hit that gets through costs 20% of max HP whatever the enemy ATK; then Berserker x(1 + s/100), the attacker factor, and minimum 1. The two environmental callers of `0x82452010` (`0x82347aa8` kind 1 with a `0xf431` flag, `0x823944b8` kind 5) do the same replacement for their own damage events. **Gate:** `0x82452010` and the resolver both begin with the same test, stage flag `[0x8291d9c8]+8` bit 0x40; the resolver returns 0 (no damage at all) when it is clear. So the bit is "damage is live", not an Ancient-Armor condition: Godot needs no extra gate beyond the one that already lets Soma take damage.

**Feather Gear, `0x1b`.** `0x8244c6f8` (decompile ~305221): GetStat(0x1b) != 0 sets the strong-hit flag S (longer knockback, as the item text says). `0x82452198` (decompile ~308783): if `stat x 0.01 < 0`, damage is multiplied by `(1 + stat x 0.01)`; with -20 that is x0.8. CONFIRMED.

**Tough Ring, `0x17` (flinch time).** The DLL reads GetStat(0x17) in three timer writers (dllSoma `0x830a8a38`, `0x830a8bd0`, `0x830a9140`). Each computes `t = max(0, (stat x 0.01 + 1) x 0.2)` seconds, with 0.01 = `0x83092e00`, 1 = `0x83092294`, 0.2 = `0x8309222c`, 0 = `0x83092214`, all read from the dllSoma PE (CONFIRMED). With no ring: 0.2 s. With Tough Ring 30: 0.26 s. This matches FACTS "Light flinch".

**Soul Eater `0x0a` and Thief `0x0e`.** Host call sites `0x82243248` (soul drop, `GetStat(10)`) and `0x82242f18` (item drop, `GetStat(14)`). Both loop T times with `x = (x + 5) x 1.5` (5 = `0x821d8700`, 1.5 = `0x821c67c8`, CONFIRMED). Details in COMBAT.md and FACTS.

**Heavy Armor and boots (CONFIRMED, 2026-12-21).** The equipment builder keeps the lowest negative type 30 value at block[8] and the largest type 1 bonus at block[7]. Patched Soma `0x830ab458..0x830ab484` adds P+0x188 and P+0x184, multiplies their sum by 0.01 and adds 1 before multiplying by P+0x13c. Heavy Armor alone takes 90 to 72 px/s. With Winged Boots the result is 117 px/s. A separate directional factor can then apply ([player physics](PLAYER_PHYSICS.md)). PS3 Soma `PlayerStatus::GetMoveSpeed` (`0xbb00`) reads the same three offsets. Moonwalkers use P+0x190 in `GetBackDashSpeed` (`0xbb38`), separate from the walking sum.

**Other host readers seen in this pass** (not traced): `0x13` (`0x8244c6f8`, clears S), `0x14`/`0x15` (`0x8244df80`), `0x1f` (heart MP, `0x8245bca8`), `0x2b` (`0x8245f478`), `0x25`, `0x29`, `0x2a`, `0x22`, `0x23`.

## Cape of Invisibility (effect 0x23; read 2026-11-27, Opus; CONFIRMED from `0x82452f48`, `0x824476b8`, `0x825ae620`, `0x823d6ed0`, `0x82453440`, `0x824530c0`)
- **Fade** (`0x82452f48`, every player Tick unless dead (vt+0x9c) or a skeleton (vt+0xa8); then `+0x6c` = 0 at once; built 2026-12-23): target 1.0 while GetStat(0x23) != 0 else 0; `+0x6c` moves toward it at **1.5 / s** (`0x821c67c8` up, `0x821df920` down), clamped to [0, 1]. With DLL ability vt+0x424(2) (the always-on body trail of Soma / Alucard), reaching 1.0 pushes event 1 **off** and reaching 0 pushes it **on** again (unless vt+0x3b4). Built as `Player.invis_fade` (BA-T1).
- **Look**: the player draw `0x824476b8` writes the body sprite's `+0x4c` = clamp(`+0x6c`, 0, 1) every frame. The body is drawn through the player's draw helper (`+0xb94`, made at load `0x82445d78` -> `0x825a6818`; `0x825a6af8` resolves it) by `0x825ae620`: in the normal mode, when sprite `+0x4c` > 0 it draws with **`0x823d6ed0` = pixel shader index 5 `dchd_opd_optcam`** (the Imp's lens shader, imp.md "Optcam"): amount = sprite `+0x4c` = the fade, power = sprite `+0x50` = **0.5** (sprite ctor `0x823d2130` default; no player write found); with `+0x4c` <= 0 the plain draw with the player colour. The optcam output is mix(sprite, screen sampled at a |sin|-warped point inside the quad, amount), alpha-0 texels stay empty: so the Cape fades the body over 0.67 s into a **refracting glass silhouette** of the background (the "optical camouflage"), fully at 1.0. The helper's second mode (helper `+0xc` bytes `+0x34` and `+0x35` set: layer 7, y-scaled copy, angle negated, a reflection-type pass) draws plain with colour 0 even while the fade is up (not read further). Without the helper (`0x825a6af8` = 0) the draw is the plain `0x823d31c8` (no fade look).
- **Other readers**: `0x82453440` (status aura gate) is false while GetStat(0x23) != 0, so the poison / curse aura effect (`0x824530c0`, PLAYER_AILMENTS.md) is not shown with the Cape on; the art trail gate `0x82464e20` blocks at sprite `+0x4c` == 1.0 (BA-T1). No damage or targeting reader of 0x23 was found (only `0x82452f48` and `0x82453440` call GetStat(0x23), decompile search 2026-11-27): enemies still see and hit an invisible player.

### Sonnet fix list (Cape of Invisibility, 2026-11-27)
1. [x] (built 2026-11-27, `player_status_look_test`, render looked at: a refracting glass body at fade 0.43; the colour variant is not shown while the optcam material is up, the decoded shader has no palette offset: INFERRED gap) **CI-1** `godot/characters/common/player.gd` body sprite: while `invis_fade > 0` draw the body with `Optcam.material(<the body's plain palette material>, clamp(invis_fade, 0, 1), 0.5)` (normal blend) and call `Optcam.update_quad(spr, mat)` every frame; at `invis_fade == 0` restore the plain material. Update the material's `amount` each frame instead of rebuilding it. `player_ailments.gd`: hide the poison / curse aura while `equip_stat[0x23] > 0` (the GetStat 0x23 gate of `0x82453440`; replace that INFERRED comment). Test: with the Cape equipped the body material is the optcam one with amount rising 1.5 / s to 1.0; unequipped it falls back and the plain material returns at 0; the aura is hidden while the Cape is worn.

## 5. Field-to-stat table (summary)

| Guardset field | Stat / meaning | Address that reads or writes it | Tag |
|---|---|---|---|
| o0e (u16) | effect type t (GetStat index) | `0x8245e2b0` | CONFIRMED |
| o2c (s16) | effect value v | `0x8245e2b0` | CONFIRMED |
| o2e / o30 / o32 / o34 / o36 | STR / INT / CON / MND / LCK bonus | `0x8245e2b0` → struct +0x1c..+0x2c | CONFIRMED |
| o38 / o3a | HP / MP bonus | `0x8245e2b0` → struct +0x08 / +0x0c | CONFIRMED |
| o3c | DEF | `0x8246e658`, `0x8245aa88` | CONFIRMED |
| o10:o12 (u32) | equip permission bit mask | `0x823c98b0` | CONFIRMED (read) |
| o14..o2a (12 s16) | eight elements and four ailments | `0x8245e2b0` → `0x8245ad10` | CONFIRMED |

## 6. Open questions and gaps

- **Feather Gear sign (for V, Xenia check).** The code: v = -20 makes damage x0.8 and gives strong knockback. The item text says "longer knockback" only. Does Feather Gear reduce damage taken in the original? Please check in Xenia (hit a zombie with and without it).
- **DEF reader.** Settled, section 4b (`0x8245aa88`); the rebuild path does not read it because DEF is read straight from the tables.
- **Setter trace (2026-12-21).** Xenon `0x8245e2b0` adds signed guardset fields to the equipment struct. `0x8245ad10` applies them through the slots below. Each setter and getter pair accesses the same field of patched Soma state P. PS3 Soma names the matching methods `SetRevise*` and `GetRevise*` at slot offsets 8 bytes higher.

  | Guardset | Equipment struct | Xenon setter / getter offsets | P | Order |
  |---|---|---|---|---|
  | o2e..o36 | +0x1c..2c | +0xf4..104 / +0x30c..31c | +0x60..70 | STR, INT, CON, MIND, LUCK |
  | o38, o3a | +8, +0xc | +0x60, 64 / +0x2b8, 2bc | +0x1c, 20 | Max HP, max MP bonuses |
  | o14..o22 | +0x30..4c | +0x108..124 / +0x320..33c | +0xa8..c4 | Slash, Blow, Stab, Fire, Ice, Thunder, Light, Dark |
  | o24..o2a | +0x50..5c | +0x12c..138 / +0x344..350 | +0xcc..d8 | Curse, Poison, Stone, Blood |

  At `0x8245af14..0x8245af2c` the setter jumps from Dark to Curse, skipping Guard (+0x128). Chain Mail has +10 Slash and −10 Stab. The base table has no nonzero o2a. Player damage `0x82452198` reads eight elements and the first three ailments. The Blood setter alone does not establish a damage effect.

  Max HP/MP setters `0x830a47b8 / 0x830a4808` replace one component of the bonus tuple then call `0x830a8450`. Getters `0x830a56c8 / 0x830a56f8` add these bonuses to base +0x10 / +0x14.

- **Sunstone and Moonstone (2026-12-21).** Xenon `0x8245ec14..0x8245ec30` supplies (18, 6) for type 25 and (6, 18) for type 24. `0x8245ece8` takes the hour from the available time snapshot when requested, falling back to `0x82656638` (system time minus bias). It tests start ≤ hour < end for daytime and wraps across midnight for night. On success it adds the item value to struct +0x1c through +0x2c. Guardset rows 129 and 131 both give 2. PS3 `PLAYER::Manager::AddParamByTime` (`0x0020cb1c`) matches the boundary comparisons and five writes. This establishes the result at stat rebuild time. The five direct calls of the rebuild `0x8245abe8` are equip `0x8245a400`, unequip `0x8245a7d0`, the skeleton change `0x8244ece0` (two) and the collect handler `0x82460f40`; none is timed, so the hour alone changes nothing (read 2026-12-24, direct calls only).
- **Equip permission bits (CONFIRMED).** Kind 4 loads the guardset word at +0x10. The common path `0x823c9980..0x823c9990` subtracts 1 from the character id and shifts 1 left by the result before AND. Tailcoat row 202 has mask 1 (Soma), Casual Clothes row 196 has 0x7ff. See [start equipment](EQUIP_RULES.md).
- **Ancient Armor gate.** Settled (section 4): the same live-damage bit as every hit.
- **Block flag.** Second input is `cut < 0` (section 4): true in Soma's state 0x27 (cut -1.0), false elsewhere. State 0x27 = the Final Guard RB hold (closed 2026-11-21, attacks/soul/final-guard.md).
- **Optional Xenia checks (V):** Impervious Mail (contact re-rolled each frame: count blocks vs hits against a zombie crowd), Berserker Mail (a known hit should be x1.5), Healing Mail (+1 HP per 3 s only while walking).
- **Miser Ring (2026-12-21).** Guardset row 103 has type 13 and value 1. The count lands at float index `11 + 13 = 24`, byte offset `+0x60` within the block returned by DLL vt+0x150. Xenon `0x8245f188` converts that count to an integer, scales current gold (work `+0x348c`, save `+0x2474`) by the float at `0x82103568`, caps at `0x82103b00` (10) and then multiplies by count. At 1,500,000 gold one ring gives 1.5 ATK. Two rings cap at 20 ATK from 10,000,000 gold. PS3 `PLAYER::Manager::GetAttackByExParam` (`0x0020c684`) reads the same block offset, calls `GameWork::GetSaveData` and reads `+0x2474` before the multiply, cap and count multiply.
- **Astral Brooch / Blood Cloak (2026-12-21).** Xenon `0x8245ebec..0x8245ec10` routes type 17 to the ordinary `+v` path (`0x8245ec94`). Guardset rows 110 and 230 both carry 1. At `0x8244c698..0x8244c6b8` the positive stat result stays in f1 for `0x8244e3c8`, which calls DLL vt+0x88. Patched Soma `0x830a4950` skips a missing state or nonzero state `+0x134`, otherwise adds f1 to `+8` (GetMP `0x830a55c0`) and clamps to `[0, float(+0x14) + float(+0x20)]`. PS3 Soma `PlayerDll_DllBase::AddMP` (`0x6e34` → `0xb2d0`) has the same gate, addition and bounds.
- **Spiked Mail (2026-12-21).** The box-zero branch of Xenon `0x8244a450` reads stat 32 at `0x8244ad90`. After registering the ordinary body, a positive value triggers a second registration using the same shape. Both the axis-aligned and rotated paths truncate that value to integer power, set flags `0x80000084` (player attack + Stab), use the player handle, and pass f26 = 0.5 s (`0x82103838`) to `0x823c4c40` at `0x8244ae68 / 0x8244afe8`. PS3 `Player::SetCollision` also builds 0x80000084, converts the stat to integer and registers at `0x00202130 / 0x002022dc`. This is a contact attack, independent of how much HP the wearer loses.
- **Bloodstone (2026-12-21).** Player message 0x112 passes the float at message +0x14 to HP recovery. If stat 42 is positive (`0x82460da8`), multiply by `1 + 0.01 × stat` then take the ceiling (`0x82755140`). PS3 `Player::ReceiveBloodMessage` calls `ceilf` at `0x0052079c`. With a single Bloodstone a 0.1 recovery becomes 1. See [Dark Metamorphosis](attacks/spell/dark-metamorphosis.md).
- **Gold Ring and Heart Brooch.** [Candle drops](gimmicks/candle.md) count six equipped slots directly. Xbox `0x82382ba0 / 0x82382af8` correspond to PS3 `Gimic::Candle::getMoneyRank / getLargeHeartPossibility` (`0x0032fd78 / 0x00330090`). The item counts affect different branches of `0x82382ca0`.
- **Movement implementation.** `PlayerEquip.walk_speed` combines the boots and armour values. `player.gd` applies the Moonwalkers multiplier to dash speed and normal braking and leaves the swing brake unchanged. See M1/73 for the directional slowdown gap.

### Spiked Mail contact regression

Guardset index 188 (item 739) supplies o0e = 32 and o2c = 20. In PS3 Player::SetCollision the first registration at 0x202130 and the rotated registration at 0x2022dc use the body geometry. The Xbox calls above receive zero vectors from 0x821f8ad0. The ordinary fallback uses the posture rectangle when the frame has no boxes. Julius's hanging frame uses the hand origin (0x8244a350 and 0x82445428). See [magnet swing](attacks/art/magnet-swing.md).

EquipStats.fold → PlayerEquip.apply_equip → CharacterAttack._mail_contact reads the positive stat independently of incoming damage. Player.armor_contact_shape returns box zero or its rotated quad. The shared hit walk supplies the owner and zero knock to EnemyBase.receive_hit. TargetRehit.remaining reproduces the single-precision timer subtraction at PS3 0x2bb548 and Xbox 0x8224ae70. At dt = 1/60 s the 0.5 s entry expires after 30 subtractions. This test makes no assumption about the console's measured frame cadence.

Run Godot headless from the research root with `--fixed-fps 60 --path godot/godot --script res://tests/items/spiked_mail_test.gd`. Before implementation six checks failed because no contact arrived. All eight pass with the fix. At zero defence the two targets lose 20 and 10 HP (0 and 50% Stab resistance), the wearer loses none, frame 29 is blocked and frame 30 hits. Unequipping stops damage. A hanging Julius strikes the side target and misses the target below the grip.

The [Survival test](SURVIVAL.md#spiked-mail) covers a second receiving console. Special poses and multi-source interactions remain tracked in M1/73.

### Body attack cooldown key

PS3 Player::SetCollision places zero in the stack key for ordinary and rotated mail (0x202128 and 0x2022c0) and the standard body attack (r27 at 0x202498, passed through r11 at 0x20257c and 0x2025c0). ENEMY::InvincibleTimer::IsInvincible at 0x2bb70c masks the low 16 key bits and selects 0x20000000 for bit 2 at 0x2bb8f0.

Xbox 0x8244a470 clears r25. Mail passes it at 0x8244ae48 and 0x8244afc8. The ordinary kick copies it to r27 at 0x8244a894. The +0x3e4 path at 0x8244aa08 skips the weapon key override and stores r27 at 0x8244ad10. The registrar 0x823c4c40 copies stack +0x54 to record +0x28. The victim filter 0x8224e4e8 selects the owner's timer list, then matches 0x20000000 | (key & 0xffff) for both hits. An active entry rejects the second hit before 0x8224aea0 can replace its duration.

Godot now uses CharacterAttack.rehit_body for both _mail_contact and Player._kick_touches. Run the command above with `res://tests/characters/kick_hit_test.gd`. Against the same zero-defence enemy, both orders previously took 22 HP. The first accepted hit now costs 20 HP for mail or 2 HP for the test kick. Contact still returns true. The test controls order. Original tie-break (read 2026-12-24): `0x8244a450` registers box 0 (body, then mail) before box 1 (kick or slide attack), and the query returns the first match in the list ([COMBAT.md](COMBAT.md)), so the mail region wins when both first overlap in the same frame and room (order CONFIRMED, outcome INFERRED). Godot runs the mail first since 2026-12-24 (`CharacterAttack.body_contacts`, ITEM-10 in M1/73).

## 7. Method notes

- Ghidra: the decompile came from a copy of `tools_ext/proj` (`xe`), run with its own `APPDATA`/`LOCALAPPDATA`. No job ran on the shared project. Commands: `tools/ghidra/q.sh <out> decomp <addr...>` (the copy is in the session scratchpad).
- Saved decompiles used for grep: `re/xe_decompiled.c` (title update, projx) and `re/dllSoma_decompiled.c`.
- Constants: `tools/xex_extract.mjs` writes a PE image; the float at each address was read from the section data.
