# DLC item global ids

Status 2026-10-23 (overnight session). Answers: how the DLC item and soul tables get their ids, the id of every DLC item, and whether any clashes with a base id. Docs only; no game data is committed. Table layout and names come from the DLC item decode on branch `claude/dlc-item-decode-98cd3d` (`docs/DLC_TABLES.md`, not on this branch).

Target: patched title update 0.0.2.4 `default.xex` (the build used for all exe addresses). Addresses are exe VAs.

## Result

- **Global item id** of DLC row `i` in file `<table>_dlcNN.dat` = `BASE[kind] + H + i`, where `H` = the file's header word at byte `0x0c` (the DLC start index) and `BASE[kind]` = the kind's first id (table `0x821d4878`). **CONFIRMED** from code (section 2).
- `H` in every DLC file equals the base row count plus the DLC rows of the same table in earlier packages (package number order). All 25 item files satisfy this (section 4). **CONFIRMED** from the data; the code reads `H` as the start index (section 2).
- **No clash with base item ids.** Each kind's DLC rows start after its base rows (`H >= base count`), sit inside the kind's id range, and no id is used twice. No kind range is near full (section 5). The only collision candidates are in the skill-id space, not the item-id space (section 5).
- 85 DLC item ids: weapons 186-195, armour 782-800, subweapons 1563-1570, souls 1704-1740, learning spells 1884-1886, glyphs 2066-2068, use items 2383-2384, specials 7330-7332. The weapon skill table (`weaponskillset`, package 15) is not an item kind: its one row has no item id (section 6).
- **Ids come from the files**, not from load order: `H` is stored in each file. An unmounted package leaves a gap in the numbering, and its ids are not reused by another package.

## 1. Files and packages

Item tables: `data/item/<table>_dlcNN.dat` in packages 02, 03, 04, 07, 15, 16 (25 files, section 6). Same magic and layout as the base tables in `data/player/` (`docs/DATA_TABLES.md` section 2). The extracted copies are in `_scratch/dlc/out/*/data/item/` (git-ignored).

## 2. How the game loads and indexes them (code)

Ghidra project `tools_ext/proj` (xe), copied to a scratch project per run. Functions that Ghidra had not created were created in memory (read-only; nothing saved).

**Kind and local index.** `0x823c8be8` (id to local index): kind = the first `i` with `id < BASE[i+1]`; local index = `id - BASE[i]`. `BASE` = `0x821d4878`: `0 1 41 51 551 1551 1651 1851 1861 2061 2161 2211 2221 2321 7321 8321 8331`. CONFIRMED (decompile). Kind `i` covers `[BASE[i], BASE[i+1])`, the same numbering as `godot/items/item_catalog.gd`.

**Kind to table, record size and object.** `0x823c9448` (item id to one 16-bit record field: the item record accessor). Its switch names the table for each kind and the record size passed to the lookup `0x8246d8e8`:

| Kind | Range | Table | Record size | Object (`.data`) | Code |
|---|---|---|---|---|---|
| 3 | 51..550 | weaponset (WEPN) | 150 | `0x8291d970` | `0x823c9448` case 3 |
| 4 | 551..1550 | guardset (GURD) | 78 | `0x8291d984` | case 4 |
| 5 | 1551..1650 | subweaponset (SWPN) | 70 | `0x8291d96c` | case 5 |
| 6 | 1651..1850 | soulset (SOUL) | 60 | `0x8291d994` | case 6 |
| 8 | 1861..2060 | learningset (LERN) | 58 | `0x8291d988` | case 8 |
| 9 | 2061..2160 | glyphset (GLYP) | 62 | `0x8291d980` | case 9 |
| 13 | 2321..7320 | useset (USEI) | 58 | `0x8291d9a4` | case 0xd |
| 14 | 7321..8320 | specialset (SPCL) | 54 | `0x8291d998` | case 0xe |

Kind 13 = use items: CONFIRMED by this dispatch (it reads `useset`); the chest gimmick's use of `useset` from 2321 agrees. Kinds 7, 10, 11 and 12 call other tables that have no DLC copy (dark magic, spirit, beast, martial arts). The weapon skill object (`0x8291d9a8`) is loaded like the others, but no item kind reads it (section 6).

**Load.** `0x823c8b40..0x823c8bc4` walks a vector of 36-byte package records. A record is used when `(flags & 0x201) != 0` and its word at `+0x20` is non-zero (INFERRED: `+0x20` is the DLC number NN, `flags` = mounted/owned). For each one it calls `0x823c85a0`, which for each table object does:
- `0x8246cfb8`: tries `<root>:\data\item\<table>_dlcNN_base.dat` (format `0x821e9738`) into the object's base slot. No DLC package contains a `_base` file, so this loads nothing here.
- `0x8246d160`: tries `<root>:\data\item\<table>_dlcNN.dat` (format `0x821e974c`). The table name comes from the strings at `0x821e9690` weaponset, `0x821e95e8` subweaponset, `0x821e9898` guardset, `0x821e9978` soulset, `0x821e98d0` learningset, `0x821e9864` glyphset, `0x821e9a44` useset, `0x821e99a8` specialset, `0x821e9a74` weaponskillset, `0x821e9908` martialartsset, `0x821e99e0` spiritset; the folder prefix is `0x821e9728`. The object gets an entry (60 bytes; NN, file name, magic, min version, flags) in a vector sorted by NN (`0x8246d9c8`, insert `0x8246d4a8`).
- Minimum file version (the `param_5` of the calls): 3 for weaponset and subweaponset, 1 for the others.

**Parse.** `0x8246d530` walks the entries; for each one not yet loaded it calls `0x8246cea0`, which checks the header magic (`0x82755e50` against the table's magic string) and `version >= min`. On success it stores in the entry:
- `+0x20` = file word `0x0c` (`H`), the **start index**;
- `+0x24` = `H + count - 1`, `+0x28` = `H + count`;
- `+0x2c` = the parsed file object `P`, where `P+0x14` = first record, `P+8` = count, `P+0xc` = `H`.

CONFIRMED (decompile of `0x8246cea0`, `0x8246d530`, `0x8246d9c8`).

**Lookup.** `0x8246d8e8(F, vector, index, recsize)`: if `index` is below the count of the base file `F`, the record is at `F+0x14 + index*recsize` (base tables have `H` = 0, so `index` is the local index). Otherwise it finds the entry with `+0x20 <= index <= +0x24` and returns `P+0x14 + (index - H)*recsize`. CONFIRMED (decompile). So a DLC item id resolves to a DLC record exactly when `index = id - BASE[kind]` lies in `[H, H+count)`.

**Consequence.** The global id of DLC row `i` is `BASE[kind] + H + i`. The item-id helper `0x823c8be8` (many callers, among them the item record accessor `0x823c9448`) produces the same `index` for base and DLC rows, so this is the id the game uses. CONFIRMED (code path); not yet seen running in game.

## 3. Header word 0x0c

Base tables: `0` at `0x0c` (the base count is the first DLC start). DLC files: the start index. Other header words: word `0x10` = 0 in all 25 files; word `0x04` = version; word `0x08` = count (`(size - 20) / recsize` = count, as in the base).

## 4. Chain check (script, CONFIRMED on all 25)

For each table type, sorted by package number: `H(first DLC) = base count`, and `H(next) = H(prev) + count(prev)`. Result: 25 of 25 match. The `H` values: weapon 135, 137, 141, 143, 144; guard 231, 236, 240, 245; soul 53, 56, 60, 80; subweapon 12, 13, 17; use 62, 63; glyph 5, 6, 7; learning 23; special 9, 11; weaponskill 25. Base counts (base headers): weapon 135, guard 231, soul 53, subweapon 12, use 62, glyph 5, learning 23, special 9, weaponskill 25.

## 5. Clash check

- **Item ids vs base item ids: none.** For each kind the DLC ids start at `BASE[kind] + base count`, the next free id, so they never reuse base ids `BASE[kind] .. BASE[kind] + base count - 1`. CONFIRMED (script).
- **Kind ranges:** every DLC id is inside its kind's range: weapons 186-195 in 51..550; armour 782-800 in 551..1550; subweapons 1563-1570 in 1551..1650; souls 1704-1740 in 1651..1850; learning 1884-1886 in 1861..2060; glyphs 2066-2068 in 2061..2160; use items 2383-2384 in 2321..7320; specials 7330-7332 in 7321..8320. Nothing overflows into the next kind.
- **Record id field (not the item id):** the first u32 of a DLC record (`stored_id`) is not the item id. It is a per-package text-list index (`DLC_TABLES.md`). Base soul, learning and special records store skill ids (soul 13..66, learning 74..96, special 62..70). DLC values overlap those numbers: e.g. dlc04 soul stored ids 13..19 and learning stored ids 24..26 (base soul ids 24..26 exist). Whether any code reads this field as a skill id is **open** (section 7). Godot did (2026-10-31): `SomaSouls.row()` keyed DLC rows by it, so DLC soul 'R. Phantom Bat' (stored 14) replaced Gergoth (14) and the Gergoth soul cost 12 MP; it now keys base rows only.
- **Weapon skill 129:** `weaponskillset_dlc15` stores 129, which is a base weapon-skill id (base ids 114..137). Weapon skills are not items (no kind reads them), so this is a skill-space clash candidate, not an item clash. Open.

## 6. Table of every DLC item

Columns: `ID` = global item id (CONFIRMED, section 2). `Row` = position in the file. `Local` = `H + row`, the index used by `0x8246d8e8`. Names come from the DLC decode join: weapons CONFIRMED by the stored text ref; the rest LIKELY from the package text (DLC_TABLES.md). `Stored id` / `Stored text` = the raw u32 at record `+0` / `+4` (blank for weapons, whose name ref is at `+0x38`).

The weapon skill row has no item id: it is the only DLC table row that no item kind reads.

| ID | Kind | Magic | Pkg | File | Row | Local | Name | Stored id | Stored text |
|---|---|---|---|---|---|---|---|---|---|
| 186 | 3 weapon | WEPN | 03 | weaponset_dlc03.dat | 0 | 135 | Alucard Sword +1 |  |  |
| 187 | 3 weapon | WEPN | 03 | weaponset_dlc03.dat | 1 | 136 | Kaiser Knuckle +1 |  |  |
| 188 | 3 weapon | WEPN | 04 | weaponset_dlc04.dat | 0 | 137 | Dextro Custos |  |  |
| 189 | 3 weapon | WEPN | 04 | weaponset_dlc04.dat | 1 | 138 | Sinestro Custos |  |  |
| 190 | 3 weapon | WEPN | 04 | weaponset_dlc04.dat | 2 | 139 | Valmanway +1 |  |  |
| 191 | 3 weapon | WEPN | 04 | weaponset_dlc04.dat | 3 | 140 | Claimh Solais +1 |  |  |
| 192 | 3 weapon | WEPN | 07 | weaponset_dlc07.dat | 0 | 141 | Yasutsuna +1 |  |  |
| 193 | 3 weapon | WEPN | 07 | weaponset_dlc07.dat | 1 | 142 | Muramasa +1 |  |  |
| 194 | 3 weapon | WEPN | 15 | weaponset_dlc15.dat | 0 | 143 | Vampire Killer |  |  |
| 195 | 3 weapon | WEPN | 16 | weaponset_dlc16.dat | 0 | 144 | Pulse Blade |  |  |
| 782 | 4 armour/accessory | GURD | 02 | guardset_dlc02.dat | 0 | 231 | Simon's Cloak | 0 | 0 |
| 783 | 4 armour/accessory | GURD | 02 | guardset_dlc02.dat | 1 | 232 | Impervious Helm | 1 | 1 |
| 784 | 4 armour/accessory | GURD | 02 | guardset_dlc02.dat | 2 | 233 | Slide Boots | 2 | 2 |
| 785 | 4 armour/accessory | GURD | 02 | guardset_dlc02.dat | 3 | 234 | Artemisian Ring | 3 | 3 |
| 786 | 4 armour/accessory | GURD | 02 | guardset_dlc02.dat | 4 | 235 | Apollonian Ring | 4 | 4 |
| 787 | 4 armour/accessory | GURD | 03 | guardset_dlc03.dat | 0 | 236 | Fool's Tablet | 0 | 0 |
| 788 | 4 armour/accessory | GURD | 03 | guardset_dlc03.dat | 1 | 237 | Sonic Boots | 1 | 1 |
| 789 | 4 armour/accessory | GURD | 03 | guardset_dlc03.dat | 2 | 238 | Daikoku Raiment | 2 | 2 |
| 790 | 4 armour/accessory | GURD | 03 | guardset_dlc03.dat | 3 | 239 | Benten Raiment | 3 | 3 |
| 791 | 4 armour/accessory | GURD | 04 | guardset_dlc04.dat | 0 | 240 | Retro Armor | 0 | 0 |
| 792 | 4 armour/accessory | GURD | 04 | guardset_dlc04.dat | 1 | 241 | Retro Helm | 1 | 1 |
| 793 | 4 armour/accessory | GURD | 04 | guardset_dlc04.dat | 2 | 242 | Retro Boots | 2 | 2 |
| 794 | 4 armour/accessory | GURD | 04 | guardset_dlc04.dat | 3 | 243 | Retro Cloak | 3 | 3 |
| 795 | 4 armour/accessory | GURD | 04 | guardset_dlc04.dat | 4 | 244 | Feather Boots | 4 | 4 |
| 796 | 4 armour/accessory | GURD | 07 | guardset_dlc07.dat | 0 | 245 | Fuma's Armor | 0 | 0 |
| 797 | 4 armour/accessory | GURD | 07 | guardset_dlc07.dat | 1 | 246 | Fuma's Helm | 1 | 1 |
| 798 | 4 armour/accessory | GURD | 07 | guardset_dlc07.dat | 2 | 247 | Fuma's Greaves | 2 | 2 |
| 799 | 4 armour/accessory | GURD | 07 | guardset_dlc07.dat | 3 | 248 | Ebisu Raiment | 3 | 3 |
| 800 | 4 armour/accessory | GURD | 07 | guardset_dlc07.dat | 4 | 249 | Bishamon Raiment | 4 | 4 |
| 1563 | 5 subweapon | SWPN | 02 | subweaponset_dlc02.dat | 0 | 12 | Javelin |  |  |
| 1564 | 5 subweapon | SWPN | 04 | subweaponset_dlc04.dat | 0 | 13 | R. Boomerang |  |  |
| 1565 | 5 subweapon | SWPN | 04 | subweaponset_dlc04.dat | 1 | 14 | R. Fire Bomb |  |  |
| 1566 | 5 subweapon | SWPN | 04 | subweaponset_dlc04.dat | 2 | 15 | R. Axe |  |  |
| 1567 | 5 subweapon | SWPN | 04 | subweaponset_dlc04.dat | 3 | 16 | R. Dagger |  |  |
| 1568 | 5 subweapon | SWPN | 16 | subweaponset_dlc16.dat | 0 | 17 | War Drum |  |  |
| 1569 | 5 subweapon | SWPN | 16 | subweaponset_dlc16.dat | 1 | 18 | Hexplosives |  |  |
| 1570 | 5 subweapon | SWPN | 16 | subweaponset_dlc16.dat | 2 | 19 | Throwing Star |  |  |
| 1704 | 6 soul | SOUL | 02 | soulset_dlc02.dat | 0 | 53 | Fish Head | 2 | 2 |
| 1705 | 6 soul | SOUL | 02 | soulset_dlc02.dat | 1 | 54 | Killer Fish | 3 | 3 |
| 1706 | 6 soul | SOUL | 02 | soulset_dlc02.dat | 2 | 55 | Ukoback | 4 | 4 |
| 1707 | 6 soul | SOUL | 03 | soulset_dlc03.dat | 0 | 56 | Slogra | 1 | 1 |
| 1708 | 6 soul | SOUL | 03 | soulset_dlc03.dat | 1 | 57 | Gaibon | 2 | 2 |
| 1709 | 6 soul | SOUL | 03 | soulset_dlc03.dat | 2 | 58 | Warg | 4 | 4 |
| 1710 | 6 soul | SOUL | 03 | soulset_dlc03.dat | 3 | 59 | Beelzebub | 5 | 5 |
| 1711 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 0 | 60 | R. Black Knight | 0 | 0 |
| 1712 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 1 | 61 | R. Axe-Man | 1 | 1 |
| 1713 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 2 | 62 | R. Vampire Bat | 2 | 2 |
| 1714 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 3 | 63 | R. Dragon Cannon | 3 | 3 |
| 1715 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 4 | 64 | R. Raven | 4 | 4 |
| 1716 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 5 | 65 | R. Fish Man | 5 | 5 |
| 1717 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 6 | 66 | R. Ghost | 6 | 6 |
| 1718 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 7 | 67 | R. Medusa | 7 | 7 |
| 1719 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 8 | 68 | R. Hunchback | 8 | 8 |
| 1720 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 9 | 69 | R. Eagle | 9 | 9 |
| 1721 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 10 | 70 | R. Black Leopard | 10 | 10 |
| 1722 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 11 | 71 | R. Skeleton | 11 | 11 |
| 1723 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 12 | 72 | R. Skele-Dragon | 12 | 12 |
| 1724 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 13 | 73 | R. Zombie | 13 | 13 |
| 1725 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 14 | 74 | R. Phantom Bat | 14 | 14 |
| 1726 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 15 | 75 | R. Queen Medusa | 15 | 15 |
| 1727 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 16 | 76 | R. Mummy Man | 16 | 16 |
| 1728 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 17 | 77 | R. The Creature | 17 | 17 |
| 1729 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 18 | 78 | R. Grim Reaper | 18 | 18 |
| 1730 | 6 soul | SOUL | 04 | soulset_dlc04.dat | 19 | 79 | R. The Count | 19 | 19 |
| 1731 | 6 soul | SOUL | 07 | soulset_dlc07.dat | 0 | 80 | Kung Fugu | 2 | 2 |
| 1732 | 6 soul | SOUL | 07 | soulset_dlc07.dat | 1 | 81 | Hellmont | 3 | 3 |
| 1733 | 6 soul | SOUL | 07 | soulset_dlc07.dat | 2 | 82 | Flying Flower | 5 | 5 |
| 1734 | 6 soul | SOUL | 07 | soulset_dlc07.dat | 3 | 83 | Pejora's Mask | 6 | 6 |
| 1735 | 6 soul | SOUL | 07 | soulset_dlc07.dat | 4 | 84 | Peepillary | 7 | 7 |
| 1736 | 6 soul | SOUL | 07 | soulset_dlc07.dat | 5 | 85 | Gyropyre | 8 | 8 |
| 1737 | 6 soul | SOUL | 07 | soulset_dlc07.dat | 6 | 86 | Decapiclops | 9 | 9 |
| 1738 | 6 soul | SOUL | 07 | soulset_dlc07.dat | 7 | 87 | Ryukotsuki | 10 | 10 |
| 1739 | 6 soul | SOUL | 07 | soulset_dlc07.dat | 8 | 88 | Oxocutioner | 11 | 11 |
| 1740 | 6 soul | SOUL | 07 | soulset_dlc07.dat | 9 | 89 | Chimyriad | 12 | 12 |
| 1884 | 8 learning spell | LERN | 04 | learningset_dlc04.dat | 0 | 23 | R. Fireball | 24 | 24 |
| 1885 | 8 learning spell | LERN | 04 | learningset_dlc04.dat | 1 | 24 | R. Summon Skeleton | 25 | 25 |
| 1886 | 8 learning spell | LERN | 04 | learningset_dlc04.dat | 2 | 25 | R. Deathscythe | 26 | 26 |
| 2066 | 9 glyph | GLYP | 02 | glyphset_dlc02.dat | 0 | 5 | Globus | 1 | 1 |
| 2067 | 9 glyph | GLYP | 03 | glyphset_dlc03.dat | 0 | 6 | Acerbatus | 0 | 0 |
| 2068 | 9 glyph | GLYP | 07 | glyphset_dlc07.dat | 0 | 7 | Luminatio | 0 | 0 |
| 2383 | 13 use item | USEI | 03 | useset_dlc03.dat | 0 | 62 | Philosopher's Stone | 0 | 0 |
| 2384 | 13 use item | USEI | 04 | useset_dlc04.dat | 0 | 63 | R. Meat Strip | 0 | 0 |
| 7330 | 14 special | SPCL | 04 | specialset_dlc04.dat | 0 | 9 | R. Axe-Man | 1 | 1 |
| 7331 | 14 special | SPCL | 04 | specialset_dlc04.dat | 1 | 10 | R. Vampire Bat | 2 | 1 |
| 7332 | 14 special | SPCL | 07 | specialset_dlc07.dat | 0 | 11 | Luminatio | 0 | 0 |
| - | undefined undefined | WSKL | 15 | weaponskillset_dlc15.dat | 0 | 25 | NO NAME | 129 | 129 |

The weapon skill row (`weaponskillset_dlc15`, stored id 129) is the one row with no item id.

## 7. Open choices (recorded, not asked overnight)

1. **Mounted packages (INFERRED):** the 36-byte package records (walked at `0x823c8b40`) carry the DLC number and a flags word; which of them are set for an owned package is not traced. The ids do not depend on it, so the item catalog can hold all 25 files.
2. **Record `stored_id` use:** whether any code reads the record id field as a skill id (soul effect class, learning or special dispatch) is not traced. If it does, the DLC values clash with base skill ids (section 5). Next: find the readers of the record's `+0x00` for soul, learning and special records (the record reader is `0x8246d8e8`, its callers).
3. **Weapon skill ids (129):** which reader uses the DLC weapon skill rows (its object `0x8291d9a8` is loaded, but no item kind reads it). Next: find the weapon skill reader.
4. **Names of non-weapon DLC rows** are the decode's join (LIKELY), not checked in game.
5. **`_base` loader path** (`0x8246cfb8`): no package has `_dlcNN_base.dat`. If one appears in a later patch it would fill the base slot of its table; the item catalog does not handle that.

## Method

- Ghidra 11.3.2 headless on `tools_ext/proj` (xe, patched default.xex). One project copy per run, `APPDATA`/`LOCALAPPDATA` per run (`docs/GHIDRA.md`). Missing functions were created in memory by walking back to a `mfspr r12,LR` prologue; the project was never saved.
- Decompiled: `0x823c8be8`, `0x823c9448`, `0x823c85a0`, `0x823c8940`, `0x823c8bb0` (loop), `0x8246cfb8`, `0x8246d160`, `0x8246cea0`, `0x8246d530`, `0x8246d8e8`, `0x8246d9c8`, `0x8246d4a8`, `0x82755e50`.
- Table data: `tools/decode_dlc_tables.mjs` from branch `claude/dlc-item-decode-98cd3d` (run on `_scratch/dlc/out`), then the chain, range and clash checks above. The ids table is generated from those decoded JSON files; the generator is not committed (it only reads git-ignored data).
