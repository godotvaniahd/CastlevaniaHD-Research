# Player systems (generic player-attack systems of the exe)

Roadmap M9/01 (2026-10-31). What the exe's shared systems decide for every character, and what each character DLL overrides, so Godot can build them once (M9/02). Tags as in METHOD.md. Addresses: patched 0.0.2.4 `default.xex` (`re/xe_decompiled.c`, `_scratch/mx/exe.pe`); DLL vtables read from the patched DLL images made with `tools/xex_extract.mjs` from `_scratch/rebuild/extracted/data/player_dll/` and `_scratch/rebuild/dlcpk/*/data/player/`. Data: `assets/json/weaponset_named.json` (JSON `oXX` = big-endian s16 at byte XX: `rec+4` u32 = `o04:o06`, `rec+8` u32 = `o08:o0a`, `rec+0x28` byte 0 = high byte of `o28`).

**Summary.** The exe has no per-type behaviour table. The weapon item type (`rec+4`) is read by the exe for only five things (shield refusal / shield guard, Alucard's shield sprite path, weapon depth, menus); everything else about a type (body anim group, recovery, voice) is a `switch` inside the character DLL that receives the type in `RequestAttack` (`obj+0x140`). Only dllSoma and dllAlucard switch on it; the other nine DLLs store it and never read it (Jonathan reads the subweapon type). The record flags, re-hit time, sound, power and hit registration are host-generic and identical for every character, with a few DLL getters as switches (`vt+0x200`, `vt+0x41c`, `vt+0x418`, `vt+0x240`). Spells, souls, glyphs and subweapons are dispatched by **item kind** (one table) and then by **row id**, not by a type.

## 1. Weapon item type (`rec+4`)

### 1a. Names (CONFIRMED, menu sort tables)
Names = the "By Type" sort modes 3..20 (names `0x823e0b50`, mode -> type `0x823e0a98`, MENU_REFERENCE.md "Sort"). Counts / characters from weaponset (equip mask `o36` bit `char-1`: 1 Soma, 2 Alucard, 3 Jonathan, 4 Julius, 5 Richter, 6 Shanoa, 7 Charlotte, 8 Yoko, 9 Maria, 10 Simon, 11 Fuma; EQUIP_RULES.md 4).

| Type | Name | Rows (example) | Who can equip (`o36`) |
|---|---|---|---|
| 0 | (no sort name) | 1: Bare Knuckles (121) | Soma, Alucard, Shanoa |
| 1 | Throwing Sword | 1: Heaven's Sword (120) | Alucard |
| 2 | Dagger | 8: Cinquedea .. Knife (105-112) | Soma, Alucard |
| 3 | (no sort name, no row) | - | - |
| 4 | Sword | 35: Alucard Sword, Valmanway, Gram .. | Soma, Alucard (one row mask 2050 = Alucard + char 12) |
| 5 | Greatsword | 14: Claimh Solais .. Falchion (78-91) | Soma, Alucard |
| 6 | Rapier | 6: Kris Naga, Estoc .. Rapier (114-119) | Soma, Alucard |
| 7 | Snake Sword | 3: Nebula, Garian Sword, Whip Sword (72-74) | Soma |
| 8 | Katana | 9: Muramasa .. Takemitsu (6-14) | Soma, Alucard |
| 9 | Axe | 6: Death Scythe .. Axe (0-5) | Soma |
| 10 | Cestus | 9: Mach Punch .. Knuckle Dusters (51-59) | Soma, Alucard |
| 11 | Cudgel | 6: Mjollnjr .. Mace (60-65) | Soma, Alucard |
| 12 | Firearm | 6: Silver Gun, Throwing Sickle, RPG, Chakram, Handgun, Tomahawk (66-71) | Soma |
| 13 | (no sort name, no row) | - | - |
| 14 (0xe) | Shield | 13: Alucard Shield .. Alucart Shield (92-104) | Alucard |
| 15 | Staff | 1: Belnades Staff (113) | Yoko |
| 16 | Tome | 1: Book of Binding (122) | Charlotte |
| 17 (0x11) | Whip | 1: Vampire Killer (123) | Jonathan, Julius, Richter (Simon / DLC rows: DLC table) |
| 18 (0x12) | Lance | 9: Gungner .. Spear (124-132) | Soma |
| 19 | Glyphs | 3: Confodere, Lapiste, Pneuma (15, 133, 134) | Shanoa |
| 20 | Miscellaneous | 3: Tonfa, Nunchakus (Soma / Alucard), Doves (Maria) (75-77) | as listed |

The task's "unnamed types 2, 5, 6, 7, 11, 17, 18" are Dagger, Greatsword, Rapier, Snake Sword, Cudgel, Whip, Lance. Types 0, 3 and 13 have no sort name (0 = Bare Knuckles only; 3 and 13 have no base-game row). CONFIRMED. Not checked: the DLC weaponset rows (`weaponset_dlc_named.json`) for types 17 / 19 of the DLC characters.

### 1b. Every exe reader of the type
Getter: item object `vt+0x50` (`0x8246c3e8`, class vtable `0x821e9ab8`) = `0x8246c700(row)` (`rec+4`) when the item object's kind `+0x8c` == 1 (weapon), else 0; any global id: `0x823ca4e0` (weapon `rec+4`, guard `0x8246e588`, subweapon `rec+0`, ...). CONFIRMED.

| Reader | Address | What the type decides | Tag |
|---|---|---|---|
| X / Y press | `0x82450860` | type 0xe (shield) is never sent as an attack; every other type is (MP `rec+0x24` <= MP). The type is passed to the DLL `RequestAttack` (`vt+0x1c0`, `obj+0x140`). | CONFIRMED |
| Shield guard | `0x82450658` -> `0x82450708` | when the DLL has ability `vt+0x424(0x100)` (`obj+0x210 & 0x100`, Alucard), the hand whose X (bit 5) / Y (bit 6) is held and holds type 0xe is told to the DLL (`vt+0x220(hand)`, host `+0xa64`); refused while `vt+0xa8` / `vt+0x9c` / `vt+0x3b4` or `!vt+0x428(0x100)`. DLL side: section 10a. | CONFIRMED |
| Weapon OPD path | `0x8246ca28` | charId (`vt+0x240`) 2: `ar/P_ARSW%02X.OPD`, but `ar/P_ARSH%02X.OPD` for type 0xe; charId 6: `wp/p_rap%02x.opd`; others `wp/p_wp%02x.opd`. | CONFIRMED |
| Weapon depth | `0x8246feb0` | depth +0.1 (in front of the body); -0.1 (behind) during the swing only when DLL `vt+0x418` == 1 (Alucard) **and type != 10** (Cestus stays in front). | CONFIRMED |
| Equip / stats | `0x824334f8`, `0x82439678`, `0x8243c050`, `0x823fcf38`, `0x823eb2e0` | equipment menus: shield / Bare Knuckles (row 0x79) hand pairing, cursor on first weapon of a type. | CONFIRMED (menu only) |
| Sort | `0x823e0590`, `0x823e0638`, `0x823e0d30` | sort key; shields (14) sort by `o20` DEF, other weapons by ATK. | CONFIRMED |
| Weapon art | `0x82451cb0` (from the command queue `0x82449a40`) | passes the hand's type with the art request; the art itself is picked by `rec+0x2a` (section 2). | CONFIRMED |
| Replay of another console's player | `0x824626f0` | type passed to DLL `vt+0x168` (art record) / `vt+0x1cc` (attack request). Not an equipment notification (corrected 2026-12-24, section 10b). | CONFIRMED |

Nothing in the exe reads the type for re-hit, power, movement lock, cooldown, X/Y acceptance (beyond 0xe) or recovery. CONFIRMED (all callers of `0x8246c700` and the item `vt+0x50` call sites in `0x8244..0x8247` listed above).

### 1c. DLL readers of the type (`obj+0x140`)
`obj+0x140` is written by the shared `RequestAttack` core in every DLL; read only by:

| DLL | Readers | What it decides | Source |
|---|---|---|---|
| dllSoma | 0x17 / 0x18 / 0x19 Enters `0x830a15d8` / `0x830a1bc8` / `0x830a1ff0` | body anim group + recovery per type (2 0x61, 4 0x79, 5 0x85, 6 0x6d, 7 / 0x11 0xbb, 8 0x9d, 9 0x91, 10 0xa3, 0xb 0x97, 0xc 0xaf, 0x12 0x8b; **default = type-10 group**); no recovery for 5, 9, 0xb, 0x12; crouch weapon y offset 8 for 5, 9, 0xb; voice variant 6 for the default / knuckle group, 5 for `rec+8 & 0x2000` | ATTACK_AND_CANDLES.md 1b / 3b, CONFIRMED |
| dllAlucard | `0x83011ab8` / `0x830122c8` / `0x83012740`, stroke pick `vt+0x414` `0x830115a0` | groups: types 3..8, 0xb, 0xf = sword (0x79 / 0x7d), 10 = knuckles, rest = fist (0xa3 / 0xa7); air falling anim depends on type 2 vs 0 / 1 / 9 / >= 0x10; stroke offset type 10 = 4-anim set | CHARACTERS.md "Alucard", CONFIRMED |
| dllJonathan | `0x83131828`, `0x83131940`, `0x83131cd0` | **subweapon** type 1 (Wrecking Ball) = held throw | characters/jonathan.md 4, CONFIRMED |
| Julius, Simon (and Jonathan / Richter) | stroke pick `vt+0x414(row, type)` | type 0x11 (whip): crouch / down stroke offset | characters/julius.md, characters/simon.md, CONFIRMED |
| Charlotte, Shanoa, Yoko, Maria, Fuma, Richter | none (store only) | the X weapon of these characters has one behaviour; type is never read | grep of `+ 0x140)` in each DLL decompile, CONFIRMED |

So the Soma and Alucard type tables are **different tables** (Soma has one group per type; Alucard groups types into sword / knuckle / fist). One shared code path with a per-character table is faithful; one shared table is not.

### 1d. Per-type columns asked by the task (answers)
| Column | Decided by | Tag |
|---|---|---|
| Body anim group per stance | DLL table (1c); Soma / Alucard only | CONFIRMED |
| Recovery anim | DLL table (Soma: none for 5, 9, 0xb, 0x12; Alucard: sword / fist groups, no air recovery) | CONFIRMED |
| X / Y acceptance | host: everything but 0xe, plus the MP check; DLL: state acceptance (state vtable slot 3), cooldown only for the cast rows | CONFIRMED |
| Re-hit / power | not by type: re-hit `rec+0x28`, power `0x824519c8` from ATK (section 2, 5) | CONFIRMED |
| Movement lock | not by type: `rec+8 & 0x4000` in the shared landing helper (section 2) | CONFIRMED |
| Who can use it | equip mask `o36`, not the type | CONFIRMED |

## 2. Record fields (weaponset, 0x96 bytes)

| Field | Readers | Meaning | Tag |
|---|---|---|---|
| `rec+4` u32 | 1b, 1c | item type | CONFIRMED |
| `rec+8` u32 bits 0..11 | `0x82450fa8`, `0x8244a450`, `0x82465f20`, `0x82533088` (cat 10) | element / ailment mask -> hit flags via `0x821ca1e4` (`0x20 << i` for elements 0..7, bit 8 unused, 9 curse 0x2000, 10 poison 0x4000, 11 stone 0x8000) | CONFIRMED |
| `rec+8` bit 0x2000 | exe equip code `0x82224948`, `0x82224a50`, `0x82224c80`, `0x82224f48`, `0x8245a400`, `0x8245a7d0` (with `vt+0x240`), stat builder `0x8245df78`; DLL Soma / Alucard swing Enters | **two-handed** (fills both hands; stats counted once) and voice variant 5 in dllSoma / dllAlucard only | CONFIRMED |
| `rec+8` bit 0x4000 | shared core landing helper `Function_830ABC10` (same code in all 11 DLLs: Soma `0x830abc10`, Alucard, Jonathan, Julius, Richter, Shanoa, Charlotte, Yoko, Maria, Simon, Fuma; condition `vt+0xa8 == 0 && vt+0x418 == 0 && obj+0x260 != 6 && (obj+0x144 & 0x4000) == 0`) | **clear**: an air swing that lands becomes a rooted stand swing 0x17; **set**: the swing is cut at landing. Only for characters whose `vt+0x418` == 0 (not Alucard, not Shanoa). No exe reader. | CONFIRMED |
| `rec+0x0c` u16 | `0x82450fa8` | written to the weapon part `+0x18`; non-zero ORs hit flag 0x20000 (Axe 200, swords 100, knuckles 50, shields 0). Victim side: section 10c. | CONFIRMED |
| `rec+0x18` s16 | `0x823e4ab0` | HP bonus shown in the item box (with `rec+0x1a` MP); not an attack field. The "GAP field +0x18" of the task is the weapon **object** `+0x18` = `rec+0x0c` above. | CONFIRMED |
| `rec+0x24` u16 | `0x82450860`, `0x823ca298` | MP cost of an X / Y press | CONFIRMED |
| `rec+0x28` byte 0 / byte 1 | `0x8246c910(row, n)` from `0x82450fa8` | re-hit time = byte / 59.94 s (0xff -> -1.0 -> fall back to byte 0). **Byte n = DLL `vt+0x200()`**: 0 for every character but **Alucard (1)**; so Alucard uses byte 1 when it is not 0xff. 20 rows (all Soma + Alucard, mask 3) carry a byte 1: e.g. Katana 10 / 12, Great Sword 36 / 12, Mace 45 / 16, Combat Knife 18 / 6, Rapier 30 / 10. | CONFIRMED |
| `rec+0x2a` u16 | command queue `0x82449a40` -> `0x82451cb0`, stat builder | weapon **art** id + 1 (0 = none): the art row in the weapon skill table `0x8291d9a8` (0x36 B; MP `+0x22`, re-hit `+0x26` / 59.94, knock-back `+8`); art 0x13 needs the same item in both hands; DLL `vt+0x17c` must allow it | CONFIRMED |
| `rec+0x2e` u16 | `0x82450fa8` -> `0x8246c9c0`, cast objects | weapon **sound id**, played at the player position through `0x82453918` -> `0x82250ad8(id, x, y)` when the weapon hit object is spawned (swing phase 1 / 2) and DLL **`vt+0x41c(row)`** returns 1 (section 5). This is the "extra effect `0x82453918`" of older notes. | CONFIRMED |
| `rec+0x40` u16 | `0x824702f0` | first weapon OPD anim (Alucard stroke sets 0 / 6) | CONFIRMED (CHARACTERS.md) |
| `rec+0x4c + 4 x charId` | `0x8246ca28` | up to 4 weapon OPD numbers per character | CONFIRMED |
| `o36` (u32 at `+0x34`) | `0x823c98b0` | equip mask | CONFIRMED |

## 3. Weapon-specific exceptions (by row) vs type-wide

The exceptions are **rows** compared in the DLLs (weapon id `obj+0x138` = weaponset row), never types in the exe.

| Row(s) | Name | DLL | Exception | Tag |
|---|---|---|---|---|
| 0x73 (115) | Estoc | Alucard `0x83011ab8`, `0x83011ec0`, `0x83012c50` | thrust lunge, anim 0xdf, 200 px/s, brake 400 (CHARACTERS.md). Not Soma: dllSoma has no 0x73 compare. The older "Knife lunge" and "0x73 is not a weapon row" notes were both wrong. | CONFIRMED |
| 0x42 / 0x46 | Silver Gun / Handgun | Soma Enters | anim group 0xa9 (+ recovery 0xad) instead of the type-12 group 0xaf; fire from `0x830a22e0` | CONFIRMED |
| 0x44 | RPG | Soma | group 0xb5; crouch weapon offset 19 | CONFIRMED |
| 0x43 / 0x45 / 0x47, 0x4c, 0x11, 0x8b | Sickle, Chakram, Tomahawk, Nunchakus, Valmanway, (0x8b) | Soma `0x830a19f8` | no swing; cast object + per-kind cooldown (1.0 / 0.5 / 0.2 s) | CONFIRMED |
| 6, 7, 10, 0x8d, 0x8e, 0x48 | Muramasa, Yasutsuna, Masamune, (0x8d, 0x8e), Nebula | Soma | swing plus a cast on top | CONFIRMED |
| 0x10, 0x87 | Alucard Sword, (0x87) | Soma | weapon y offset -20 (crouch -4) | CONFIRMED |
| 0x4b | Tonfa | Alucard | counted as type 0x14 group with its own anims 0x49..0x52 and stroke set; Soma treats Tonfa (type 20) as the default group | CONFIRMED |
| 0x6a / 0x6b, 0xe, 0x6d / 0x6f, 0x79 | (swords), Takemitsu, Combat Knife / Baselard, Bare Knuckles | Alucard | sword group, 4-anim stroke set, knife stroke set, fist anims + action lock | CONFIRMED |
| 7, 0x11, 0x22, 0x39, 0x6e, 0x78, 0x8b, 0x8d | cast rows | Alucard `0x83012070` | cast on top of the swing, cooldown `obj+0x1f8[kind]` | CONFIRMED |
| Lapiste / Pneuma, rapier rows | glyph rows | Shanoa | own body / shot (characters/shanoa.md) | CONFIRMED |
| pulse row | sword | Fuma | hadouken pulse (characters/fuma.md) | CONFIRMED |

Type-wide (by the DLL table, 1c): anim group, recovery, crouch offset (5 / 9 / 0xb), voice class. Record-wide (any type): movement lock (0x4000), element, two-handed, re-hit, sound, art.

## 4. Spell / soul / glyph / subweapon: what the kind decides

The exe dispatches every B-slot / cast item by **item kind**, then by **row**. There is no per-row "type" that picks a class.

### 4a. Item kind tables (CONFIRMED)
Global kind (id ranges `0x821d487c`): 3 weapon, 4 guard, 5 subweapon, 6 soul, 7 dark magic, 8 learning (Charlotte's spells), 9 glyph, 10 spirit, 11 beast, 12 martial art, 13 use item, 14 special, 15 personal skill. Object kind (`0x821d48e0[global]`, item object `+0x8c`): weapon 1, subweapon 2, soul 3, dark magic 4, learning 5, glyph 6, spirit 7, beast 8 (martial arts 0: they are commands, not items).

| Decision | Function | Rule | Tag |
|---|---|---|---|
| Host object class | `0x824881c8` (table `0x821df3a0`) -> factory `0x82487ef8(category, row)` | object kind -> category: 1 -> **10** weapon casts (`0x8248a0e0` by row), 2 -> **1** subweapons (`0x82488250`, row < 12, jump table `0x821df198`), 3 -> **0** souls (`0x82488ae8` by soul id), 4 -> **2** dark magic (`0x824886c0`), 5 -> **8** learning (`0x82489490`, row < 0x17), 6 -> **3** glyphs (`0x824893a8`), 7 -> **6** spirits (3 ctors), 8 -> **7** beasts (`0x82488560`), 9 -> **4** weapon skills (`0x824899f8`, row < 0x19), 11 -> **9** union (`0x82488880`, row < 9), 10 -> 0. A null result falls back to the generic object `0x8248e1c8` (0x1cc bytes) when `0x82486ab0(category, row)` finds a row. | CONFIRMED |
| MP cost | `0x823ca298(global kind, row)` | weapon `+0x24`, subweapon `+0x10`, soul `0x8246ec00` (`o2a`), dark magic / learning / glyph / spirit / beast `+0x24`, martial art `+0x22`, personal skill table `+8`; taken by the B request `0x82450c88` at acceptance (`vt+0x94`) | CONFIRMED |
| Request type | `0x82450c88` | `RequestAttack(kind 2..5, row, object kind, item type 0x823ca4e0, 0, 0xd)`: subweapons pass `rec+0` (only Wrecking Ball = 1), souls / spells their table's type column (`0x823ca4e0`) | CONFIRMED |
| Power | `0x82533878(category, row, owner, level)` | base column per category (0 soul `0x8246eb20`, 1 subweapon `0x8246bc80`, 2 dark magic `+0x1c`, 3 glyph `0x8246e440`, 4 weapon skill `0x8246f148`, 5 martial art `+0x1c`, 6 spirit `+0x1c`, 7 beast `+0x1c`, 8 learning `0x8246e7a0`, 9 union `+0x0e`, 10 weapon ATK `0x8246c840`); then 4 / 5 -> `0x824516b8` (art formula), 10 -> `0x824519c8` (weapon formula), else `d = base + (max - base) x 0.125 x level`, x weapon mastery for categories 0 / 2 / 8, subweapon bonus effects 0x21 (and 0x1a for subweapon rows 3 / 0xd), then `+ (d/64 + 0.25) x INT` | CONFIRMED (FACTS 77, CHARLOTTE / YOKO / MARIA docs) |
| Re-hit / element / knock-back | `0x82533c60`, `0x82533088`, `0x82533418` | same per-category column switch | CONFIRMED (COOP.md, FACTS 232) |
| Level / EXP | skill kind `char+0x314` (player_default): 0 / 1 = mastery nibble (save `0x1400+id`), 2 = use-counter levels (Jonathan, Shanoa; `0x823ca6d8`) | the B-row EXP bar does **not** follow the skill kind but the item kind (section 10e) | CONFIRMED |
| Soul slot class | soulset `o30` 21 bullet / 22 enchant / 23 guardian; RB toggle for `o0c` 5 / 9 / 14 | which slot a soul may sit in and how it fires | CONFIRMED (DATA_TABLES.md, FACTS 73) |

So for Godot: one dispatcher keyed by (object kind -> category, row) and one power / re-hit / cost function keyed by category; the per-row objects already built (Soma souls, Charlotte / Yoko / Maria / Shanoa host objects, Belmont subweapons) plug into it.

## 5. Shared hit registration and DLL overrides

### 5a. Weapon hit object `0x82450fa8` (every character, CONFIRMED)
Each frame of the controller: DLL `vt+0x1e0(&kind, &mode)` (shared core: returns and clears `obj+0x284` / `obj+0x288`; kind 6 = none) may set the host request kind `+0x9ac`; on swing phase (`vt+0x3cc`) 1 / 2 the pooled weapon object of the hand (`+0x9c8[slot + 0x14]`) gets:
- position = player `+0x8d4/+0x8d8` + DLL `vt+0x3d4` offset; facing `vt+0x288` (shared core: `obj+0x250` in all 11 DLLs); posture `vt+0x28c`.
- **mode** (`obj+0x288`): 0 = normal weapon: flags from `rec+8`, re-hit `rec+0x28[vt+0x200]`, power `0x824519c8`, `+0x18` = `rec+0x0c`; **2 = weapon art** (state 0x25 in dllSoma / dllAlucard): power `0x824516b8`, re-hit weapon-skill `+0x26` / 59.94, `+0x18` = weapon-skill `+8`; **1** = power 0 and part byte `+0x168` = 1: the weapon is drawn but registers no hit region (section 10d).
- `+0x178/+0x17c` = DLL `vt+0x1f8` / `vt+0x1fc`; hit key `+0x68` = request kind `+0x9ac` (X 0, Y 1, souls 2..5); `vt+0x384` true (only Alucard's swings) -> `0x8244a068`: the record's o44..o4e are added to the ticks of body steps 0..2 (corrected 2026-12-25; it was read as co-op sync; attacks/art/weapon-art-alucard.md is a different path).
- **Sound**: `vt+0x41c(row)` true and `rec+0x2e` != 0 -> `0x82453918` = sound `rec+0x2e` at the player.
- Then `+0x9ac = 6`.

### 5b. Hit registration `0x823c4c40` (CONFIRMED)
One function for players, enemies and gimmicks: allocates a 0x2c-byte record `{handle, flags, byte layer, p5, p6, p7, float re-hit time, key pair}` and appends it to one of three lists of the stage collision object selected by `flags & 0xc0000000` (0 -> `+0x40`, 0x40000000 -> `+0x30`, 0x80000000 -> `+0x20`). The weapon object registers each box of its frame through `0x82484180` (collision-part loop `0x824844b8`); the victim's hit filter `0x8224e4e8` refuses while its list holds (key | channel bit) and otherwise stores the re-hit time (clamp < 0 -> 0.25, > 2 -> 2.0; COMBAT.md "Hit type resolution").

### 5c. DLL overrides (vtable read from each patched DLL image; CONFIRMED)

| Slot | Meaning | Soma | Alucard | Jonathan | Julius | Richter | Shanoa | Charlotte | Yoko | Maria | Simon | Fuma |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| vtable | | `0x83092e50` | `0x83002da0` | `0x83122e18` | `0x832d2e40` | `0x83362da8` | `0x83242d50` | `0x831b2ea0` | `0x833f2cb0` | `0x83482ca8` | `0x835a28e8` | `0x83632890` |
| `vt+0x240` char id | OPD path, soul drop (1), equip | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| `vt+0x200` re-hit byte of `rec+0x28` | | 0 | **1** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `vt+0x418` swing mode | 1 = weapon behind body (not type 10), busy by fire flag, no landing conversion; 2 = host hold path (`0x8244d340` -> `0x82450860(p, 1)`) | 0 | **1** | 0 | 0 | 0 | **2** | 0 | 0 | 0 | 0 | 0 |
| `vt+0x41c(row)` play `rec+0x2e` at spawn | | 1 except rows 0x11, 0x43, 0x45, 0x47, 0x48, 0x4c, 0x8b (`0x830a1430`) | 1 except 7, 0x11, 0x22, 0x39, 0x6e, 0x78, 0x79, 0x8b, 0x8d (`0x83011858`) | 1 | 1 | 1 | 1 except 0x79, 0x85, 0x86, 0x89, 0x8a (`0x83251310`) | 1 | **0** | **0** | 1 | 1 |
| `vt+0x254` | true only in Shanoa (state test `0x832514b0`, characters/shanoa.md) | 0 | 0 | 0 | 0 | 0 | state test | 0 | 0 | 0 | 0 | 0 |
| `vt+0x288` facing | shared core `lwz r3, 0x250(r3)` | same | same | same | same | same | same | same | same | same | same | same |
| `vt+0x424(m)` ability | `obj+0x210 & m` | same core in all |
| `vt+0x428(m)` held ability | | 0 | own (`0x83011510`, tests 0x20 and 0x100, section 10a) | own (0x40) | own (0x40) | own (0x40) | own (`0x83251428`) | own (0x10) | 0 | 0 | 0 | 0 |
| `vt+0x258` kick allowed (asked by the shared dive-kick request, 2026-10-31) | `li r3, 0/1` (`CharacterDef.dive_kick`) | 1 | not read | 1 | not read | 1 | not read | **0** (`0x831c5560`) | **0** (`0x8340cc28`) | 1 | not read | not read |
| `vt+0x3ac` weapon OPD count | | 1 | 1 | 1 | 1 | 1 | 1 | 3 | 1 | 1 | 3 | 3 |

The rows excluded from `vt+0x41c` are the cast rows (their cast object plays the same `rec+0x2e` itself, e.g. the Sickle, ATTACK_AND_CANDLES.md "Throwing Sickle") and, for Alucard, Bare Knuckles. Yoko and Maria never play a weapon swing sound from the host (their staff / doves objects own their sounds).

## 6. Godot code that duplicates a type switch (for M9/02)

grep `item_type`, `weapon_type()`, `locks_movement`, row compares, 2026-10-31:

| File:line | What it does | Exe owner (section) | Note |
|---|---|---|---|
| `godot/characters/common/character_attack.gd:79, 181` | loads `item_type` from `o06` | 1b | fine as data |
| `character_attack.gd:83, 185` / `godot/items/item_def.gd:106` `weapon_hit_float` | re-hit = `rec+0x28` byte 0 | 2 / 5c `vt+0x200` | **Alucard should use byte 1** (20 rows differ) |
| `character_attack.gd:135`, `:470-479`, `godot/characters/common/player.gd:578` | `locks_movement = rec+8 & 0x4000 == 0`, landing conversion | 2 (shared core) | **must be skipped when `vt+0x418` != 0** (Alucard, Shanoa) |
| `character_attack.gd:273` `y_ready` | type 0xe refused for Y | 1b `0x82450860` | fine; the X path must use the same rule |
| `character_attack.gd:300` | `SePlayer.play(weapon_se)` at every swing start | 5a | exe: at hit-object spawn, only if `vt+0x41c(row)`; never for Yoko / Maria |
| `character_attack.gd:328` `_attack_voice` | Soma's type list (10 or not in [2,4,5,6,7,8,9,11,12,17,18]) applied to **every** character | 1c (dllSoma only) | per-character table; only Soma / Alucard read `0x2000` |
| `godot/characters/soma/soma_attack.gd:52-121` | `CLASS_ANIM`, `RECOVERY_ANIM`, gun rows, RPG, crouch offsets, no-swing rows, `_is_no_swing` type list | 1c / 3 Soma table | the Soma table |
| `godot/characters/alucard/alucard_attack.gd:16, 60, 71-164` | Estoc, Tonfa, sword types / rows, shield OPD (`weapon_type() == 0xe`), knife falling anim, stroke offsets | 1b OPD path, 1c / 3 Alucard table | the Alucard table; OPD path rule is host-generic |
| `godot/characters/julius/julius_attack.gd:39`, `godot/characters/simon/simon_attack.gd:56`, `godot/characters/belmont/belmont_whip.gd:97` | whip-type (0x11) stroke pick | 1c `vt+0x414` | per-character override, fine |
| `godot/characters/belmont/attacks/belmont_subweapons.gd:92, 159` | subweapon type 1 = held | 1c Jonathan | per-character |
| `godot/characters/shanoa/shanoa_attack.gd:60-79`, `godot/characters/fuma/fuma_attack.gd:66` | glyph / pulse rows | 3 | row overrides |
| `godot/characters/common/weapons/weapon_casts.gd:16`, `soma_attack.gd:99-103` | cast rows | 3 / 4a category 10 | one dispatcher by row |
| `godot/items/equip_stats.gd:38` | `o0a & 0x2000` counts DEF twice | 2 (two-handed) | DEF agrees (section 9); the weapon stat columns do not (PSY-1) |
| `godot/ui/menus/shop.gd:320`, `godot/ui/menus/grimoire.gd:333-565` | sort by type / shield strength | 1b menus | menu only, fine |

## 7. What M9/02 should build
1. `PlayerSystems` (shared): X / Y press (type 0xe refused, MP `rec+0x24`), weapon hit object at phase 1 / 2 with mode 0 / 1 / 2, flags / re-hit byte (`vt+0x200`) / `rec+0x0c` / sound (`vt+0x41c`), landing rule (0x4000, only `vt+0x418 == 0`), depth rule, OPD path rule.
2. Per-character override record (data, like the DLL getters): char id, `vt+0x200`, `vt+0x418`, sound-excluded rows, OPD count, and the type -> anim group / recovery / crouch offset / voice table for Soma and Alucard only.
3. One B-item dispatcher: global kind -> object kind -> category -> row object; cost `0x823ca298`; power / re-hit / element per category.
4. Row exceptions stay as a per-character row table (section 3), not as type checks.

## 8. Not read (with what was tried)
The shield hand, `vt+0x168` / `vt+0x1cc`, part `+0x18` / `+0x168` and the EXP bar rule were read 2026-12-24: section 10.
- DLC weaponset rows (types of the DLC character weapons) not listed; sort names cover the types.

## 9. M9/02 check: two-hander DEF (2026-10-31)
`0x8245df78` (kind 3, `param_3 == 1` and `rec+8 & 0x2000`) skips only the weapon's stat-bonus fields `rec+0x0e..0x1a` for the second hand. Weapon DEF `rec+0x20` is added in the stat builder `0x8245d..` per hand (`0x8246c8a8`, loop over both hands) with no two-handed skip, so a two-hander in both hands counts DEF twice. `godot/items/equip_stats.gd` (`x2` for `0x2000`, the debug model lists a two-hander once) already equals that: no change. CONFIRMED.

**Re-checked 2026-12-24 (CONFIRMED).** `0x8245abe8` walks the 15 equip words and passes the word index as `param_3`, so "second hand" = word 1. `0x8245aa88` adds `rec+0x20` of words 0 and 1 with no two-handed test. Godot still agrees on DEF. It cannot be seen in play: none of the two-handed rows (base or DLC table) has a DEF value. The real gap is in the other columns:

- **PSY-1 (built 2026-12-24, `tests/items/timed_and_weapon_stats_test.gd`): weapon stat bonuses; the gap described here is the state before.** `0x8245df78` adds `rec+0x0e` STR, `+0x10` INT, `+0x12` CON, `+0x14` MND, `+0x16` LCK, `+0x18` HP and `+0x1a` MP of each hand (a two-hander once) to the stat struct, and `0x8245ad10` hands all of them to the DLL (vt+0xf4..0x104, vt+0x60, vt+0x64). `EquipStats.fold` takes only the DEF of a weapon and `GrimoireStats.compute` adds only `o18` (HP). Missing today: **MP** Geiborg +10, Kaladbolg +8, Balmung +7, Longinus +7, Fragarach / Daybreak / Brionac +5, Trident +3; **INT** Durandal +5, Claimh Solais +3, Moon Rod / Holy Rod +2; **CON** Burtgang +5; DLC Claimh Solais +1: STR +6, INT +6. Fix: in `equip_stats.gd` `fold`, add o0e / o10 / o12 / o14 / o16 of a weapon row to `bonus` STR / INT / CON / MND / LCK once per listed def; in `grimoire_stats.gd` add `o1a` to MP beside `o18`. The debug model lists a two-hander once and two one-handers twice, which is the exe rule. Test: Durandal INT 10 and HP +3 (not +6), Burtgang CON 10, Geiborg max MP 110, two one-handed Burtgangs CON 15; plus the live player's `max_mp` and `soul.int_total` after `_sync_equip`.

## 10. The gaps of section 8, read 2026-12-24
PS3 names from the demo (dllsoma / dllalucard vtables, EBOOT); each Xbox routine was read itself.

### 10a. Shield guard, DLL side (CONFIRMED)
- `vt+0x220(hand)` (PS3 `SetShieldEquip`) only stores `obj+0x2f0`, in all 11 DLLs. Its readers are in dllAlucard: idle 1, crouch-in 7, crouch 8, stand-up 9, landing 0x11 pick the guard pose (FACTS "Shield guard", attacks/weapon-type/shield.md). It starts no state.
- `vt+0x428(0x100)` (PS3 `DllAlucard::IsSpecialAction`), Alucard `0x83011510`: true only while the current state `obj+0x23c` is **1..9, 0xb..0x16 or 0x21**. So **no shield in the slide 0xa, the attack states 0x17 / 0x18 / 0x19, the hurt states 0x1a..0x1e, death 0x1f, held 0x20, 0x22 and up** (Dual Crush, arts, skills). Every other DLL returns 0 for this bit (Julius uses 0x200 for state 0x28, Jonathan / Julius / Richter 0x40 for their held whip).
- Hand pick `0x82450708` (listing `0x824507b4..0x824507d4`; PS3 `Player::GetShieldEquip` the same): X held -> hand 0, **else** Y held -> hand 1; then that one hand must hold a type 0xe. With X held and no shield in hand 0 the result is "no shield", even with Y held on a shield.
- **PSY-2 (NOT built):** `AlucardShield._held_hand` (`godot/godot/characters/alucard/attacks/alucard_shield.gd`) blocks only dead / hurt / knock / stone / skill busy, and takes Y over X. So the shield still guards during the slide, during a swing or cast of the other hand and while held by an enemy, which the original does not allow. Fix: return -1 while sliding, `atk.attacking` (the open part of a swing too: the state is still 0x17 / 0x18), a cast state, held, Dual Crush; pick X first and do not fall through to Y. `body_id()` then no longer needs its open-swing pose branch. Test: shield in Y, sword in X: Y held gives a guard rect; pressing X removes it for the whole swing; none in a slide; X held after the swing with Y held gives none; shields in both hands give hand 0.

### 10b. `vt+0x168` and `vt+0x1cc` are replay setters, not equipment notifications (CONFIRMED)
Both are plain stores, the same in all 11 DLLs, and their only callers on a player are in `0x824626f0`, which applies another console's messages to its copy. No DLL is told about an equipment change through them; equipment reaches the DLL as numbers through `0x8245ad10`.
- `vt+0x168` (PS3 `SetPadCommandParam(ACTION, skill, weapon, equip type, ATTACK)`): `obj+0x168` action state, `+0x16c` weapon-skill / art id, `+0x170` weapon row, `+0x174` item type, `+0x17c` hand. The state message (kind 0) sets it before the state change, so the copy's art Enter picks the right anim and object. Locally the same record is filled from the pending command (vt+0x164 `SetPadCommandAction`); readers: the weapon art states and the getters vt+0x16c..0x178.
- `vt+0x1cc` (PS3 `CallAttack(ATTACK, row, TYPE, equip type, flags)`): `obj+0x25c` request kind, `+0x138` row, `+0x13c` object kind, `+0x140` item type, `+0x144` `rec+8` flags: the fields `RequestAttack` (vt+0x1c0) writes, without its cooldown, MP and state tests. The attack message (kind 1) calls it, then vt+0x3c (facing) and vt+0x1d0 (PS3 `SetAttackDir`, the held direction).
- Godot side = the player copy packets (NETCODE.md); nothing to build here.

### 10c. Weapon part `+0x18` = the knock value (CONFIRMED)
`0x82450fa8` writes `rec+0x0c` there (0 when it is negative; any non-zero value also sets hit flag 0x20000). Readers on the victim side:
- a player (Survival): `0x8244c6f8`, strong hit when the attacker is a player and the value is >= 200 (FACTS "Hit flag 0x20000");
- an enemy: `0x82246df0` copies it to `+0x1cc`, used only to fling death parts;
- an enemy object that can be knocked: thrown axe `0x8249a140` (attacks/subweapon/axe.md), Minotaur rock `0x824d8138`, Brauner ink: new velocity = value x hit direction.
All of these are in FACTS and built; nothing is open.

### 10d. Weapon part byte `+0x168` = no hit region (CONFIRMED)
The victim never sees it. The weapon part's own registration slot vt+0x78 `0x8246e0b8` (vtable `0x821e9b78`; PS3 `Weapon::SetAttackCollision` `0x521d18`, byte `+0x165`) returns at once when the byte is set, else jumps to the box walk `0x824844b8`. So a mode-1 swing (weapon arts that only show the weapon) has **no attack region at all**: no damage, no re-hit entry, no broken candle or shot. The weapon sound still plays.

### 10e. B-row EXP bar (CONFIRMED)
`0x823f48e8` looks only at the **global kind of the item in slots 8..11**, never at `char+0x314`: kinds 5, 9, 10, 11 (subweapon, glyph, spirit, beast) = use-counter level and progress (`0x823e5050`); kinds 6, 7, 8 (soul, dark magic, learning) = clamp(level - 1, 0, 8) / 8 with level = copies held (`0x823ca6d8`); an empty slot and every other kind (martial art 12, use item 13 ...) = no fill. The bar frame itself is printed in the page picture. The skill kind `char+0x314` only selects how weapon ATK reads mastery (COMBAT.md). Godot `Grimoire.exp_fraction` / `level_progress` has the same kinds, formula and thresholds; `grimoire_test` checks the progress values.
