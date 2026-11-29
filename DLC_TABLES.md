# DLC item tables (`data/item/*_dlcNN.dat`)

Decoder: `tools/decode_dlc_tables.mjs`. Output (generated, git-ignored under `assets/`): `assets/json/dlc/<table>_dlcNN.json` plus `assets/json/dlc/index.json`.
```
node tools/decode_dlc_tables.mjs <DLC root> [out dir=assets/json/dlc]
```
`<DLC root>` = one folder per extracted DLC package (`tools/stfs_extract.mjs` output), each with `data/item/` and `data/text/`. The local copy used: `_scratch/dlc/out` (main checkout). Run on 2026-10-23: 25 of 25 item tables decoded, 0 errors, 0 warnings.

Only the 25 item tables in packages 02, 03, 04, 07, 15 and 16 exist. Packages 01, 11-14, 28 and 29 have no `data/item/`. The base table families `unionset`, `spiritset`, `beast4set`, `darkmagicset` and `martialartsset` have no DLC copy.

## Output format
Per table: `{file, package, magic, version, count, recordSize, table, header_0x0c_raw, header_0x10_raw, nameJoin, records[]}`. Each record is `{index, documented, name, desc, raw}`:
- `index`: local position in the file (0-based). No global id is assigned here.
- `documented`: fields with a known meaning, see the layouts below. The `stored_*` names are the raw u32 as stored in the file, not a global id.
- `name`, `desc`: text join (below). `null` when the id has no text in that package.
- `raw`: every 2-byte column as signed s16, named `oXX` (hex byte offset), the same convention as `assets/json/*.json` from `tools/decode_tables.mjs`.

## Header (20 bytes, big-endian)
| Offset | Field | Base tables | DLC tables |
|---|---|---|---|
| 0x00 | magic (4 chars) | e.g. `WEPN` | same magic as the base table (`GURD`, `SOUL`, `USEI`, `SWPN`, `GLYP`, `LERN`, `SPCL`, `WSKL`) |
| 0x04 | version | 1 or 2 or 3 | DLC: 1 for GLYP/GURD/SOUL/USEI/LERN/SPCL/WSKL, 3 for WEPN and SWPN. Base: WEPN 3, SWPN 2 (`docs/DATA_TABLES.md` section 2) |
| 0x08 | count | | CONFIRMED: `(filesize - 20) / count` equals the base record size for all 25 files |
| 0x0c | **raw u32, nonzero in DLC** | 0 | see "Header word 0x0c" below |
| 0x10 | u32 | 0 | 0 in all 25 files |

The record sizes are the base sizes (`weaponset` 150, `guardset` 78, `soulset` 60, `useset` 58, `subweaponset` 70, `glyphset` 62, `learningset` 58, `specialset` 54, `weaponskillset` 54). All 25 files parse with these sizes. The version 3 DLC weapon and subweapon files parse with the base layouts: base `WEPN` is also v3, and the base `SWPN` (v2) has the same 70-byte layout and the same `o2e`/`o30` tag bytes.

### Header word 0x0c (raw, not decoded)
The value equals the base row count of that table plus the number of DLC rows of the same table in the earlier packages (package number order). Base counts: weapon 135, guard 231, soul 53, subweapon 12, use 62, glyph 5, learning 23, special 9, weaponskill 25. Checked on all 25 files:
- weapons: dlc03 135 (2 rows), dlc04 137 (4), dlc07 141 (2), dlc15 143 (1), dlc16 144 (1).
- guards: dlc02 231 (5), dlc03 236 (4), dlc04 240 (5), dlc07 245 (5).
- souls: dlc02 53 (3), dlc03 56 (4), dlc04 60 (20), dlc07 80 (10).
- subweapons: dlc02 12 (1), dlc04 13 (4), dlc16 17 (3).
- use items: dlc03 62, dlc04 63. Glyphs: dlc02 5, dlc03 6, dlc07 7. Learning: dlc04 23. Special: dlc04 9, dlc07 11. Weapon skill: dlc15 25.

This looks like a stored start index of the DLC rows in one global numbering. That reading is INFERRED from the numbers only. The tool does not use it. The ID scheme is being worked out in another session.

## Layouts (documented = code-confirmed for the base table; DLC rows assumed to use it, unverified for DLC content)
Record offsets are from the record start (the file's byte 20 + index x size).

**weaponset (WEPN v3, 150 B; no id prefix).** Documented: `model_or_anim_id` u32@0x00 (CONFIRMED base); `item_type` u32@0x04 (CONFIRMED base: axes 9, katanas 8, swords 4, knuckles 10, shield 0x0e); `element_flags` u32@0x08 (low 12 bits elements, CONFIRMED base); `attack_object` u16@0x0c (CONFIRMED base); `bonus_str/int/con/mnd/lck` u16@0x0e..0x16 (CONFIRMED base); `hp` u16@0x18, `mp` u16@0x1a; `atk_min`/`atk_max` u16@0x1c/0x1e (CONFIRMED base); `def` u16@0x20 (CONFIRMED base); `mp_cost` u16@0x24 (documented base, from the MP check); `class_plus_1` u16@0x2a (CONFIRMED base, value is class+1). `price_tentative` s32@0x30 (tentative, base value list only). Name ref u32@0x38 (text cat << 16 | index), desc ref u32@0x3c. Per-character weapon OPD bytes at 0x4c + 4 x charId (not exported as fields, in `raw`).

**subweaponset (SWPN v3, 70 B; no id prefix).** Documented: `mp_cost` u16@0x10 (CONFIRMED base post-patch list, `docs/DATA_TABLES.md` section 7); `name_index` u16@0x24 (text index, see join). Other columns raw. Like base, the `o2e`=0x5559 and `o30`=0x3030 bytes are the same in DLC.

**soulset (SOUL v1, 60 B).** Documented: `stored_id` u32@0x00, `stored_text_id` u32@0x04 (stored as found, local); `effect_class_inferred` u16@0x0c (INFERRED from descriptions in base); `mp_cost` u16@0x2a (CONFIRMED base); `soul_type` u16@0x30 (CONFIRMED base: 21 bullet, 22 enchant, 23 guardian). All 37 DLC souls (3 + 4 + 20 + 10 rows) are 21/22/23.

**guardset (GURD v1, 78 B).** Documented: `stored_id`, `stored_text_id`; `effect_type` u16@0x0e and `effect_value` s16@0x2c (CONFIRMED base, the armour effect list in `docs/COMBAT.md`). Unrecorded: the armour effect names of effect types are not decoded here.

**useset (USEI v1, 58 B), glyphset (GLYP v1, 62 B), learningset (LERN v1, 58 B), specialset (SPCL v1, 54 B), weaponskillset (WSKL v1, 54 B).** Documented: `stored_id` u32@0x00, `stored_text_id` u32@0x04. Everything else raw.

## Text join (`textresNN_en.txrc`, same format as base)
Each package's own `data/text/textresNN_en.txrc` (NN = the package number) gives the names, using the base categories:
- weapons: name = cat 0, desc = cat 1, index from the ref at 0x38 / 0x3c (cat << 16 | index). CONFIRMED against the stored refs (dlc03 "Alucard Sword +1", "Kaiser Knuckle +1"; dlc04 "Dextro Custos", "Sinestro Custos", "Valmanway +1", "Claimh Solais +1"; dlc16 "Pulse Blade").
- guards: name = cat 2, desc = cat 3, index = stored id. (dlc04 "Retro Armor", "Feather Boots"...)
- use items: name = cat 4, desc = cat 5, index = stored text id.
- souls, glyphs, learning, special, weaponskill: name = cat 13, desc = cat 14, index = stored id. The soul ids are a local index into the package's cat 13 list: dlc04 souls 0-19 map to "R. Black Knight".."R. The Count", learning 24-26 to "R. Fireball", "R. Summon Skeleton", "R. Deathscythe". LIKELY (names fit the packages; no code check).
- subweapons: name = cat 13, desc = cat 14, index = `name_index` (raw u16@0x24). dlc04 subweapons (index 20-23) = "R. Boomerang", "R. Fire Bomb", "R. Axe", "R. Dagger". The rule that uses the record index instead gives wrong names there ("R. Black Knight" for the first record), so it is not used. Base subweapons are not changed (see open items).

Package cat 13 lists are in this order: souls first, then subweapon names, then learning names (dlc04: 0-19 souls, 20-23 subweapons, 24-26 learning).

## Results per file
| File | Pkg | Magic | Ver | Count | Rec size | Word 0x0c | Named |
|---|---|---|---|---|---|---|---|
| glyphset_dlc02.dat | 02 | GLYP | 1 | 1 | 62 | 5 | 1/1 |
| guardset_dlc02.dat | 02 | GURD | 1 | 5 | 78 | 231 | 5/5 |
| soulset_dlc02.dat | 02 | SOUL | 1 | 3 | 60 | 53 | 3/3 |
| subweaponset_dlc02.dat | 02 | SWPN | 3 | 1 | 70 | 12 | 1/1 |
| weaponset_dlc03.dat | 03 | WEPN | 3 | 2 | 150 | 135 | 2/2 |
| glyphset_dlc03.dat | 03 | GLYP | 1 | 1 | 62 | 6 | 1/1 |
| guardset_dlc03.dat | 03 | GURD | 1 | 4 | 78 | 236 | 4/4 |
| soulset_dlc03.dat | 03 | SOUL | 1 | 4 | 60 | 56 | 4/4 |
| useset_dlc03.dat | 03 | USEI | 1 | 1 | 58 | 62 | 1/1 |
| weaponset_dlc04.dat | 04 | WEPN | 3 | 4 | 150 | 137 | 4/4 |
| guardset_dlc04.dat | 04 | GURD | 1 | 5 | 78 | 240 | 5/5 |
| learningset_dlc04.dat | 04 | LERN | 1 | 3 | 58 | 23 | 3/3 |
| soulset_dlc04.dat | 04 | SOUL | 1 | 20 | 60 | 60 | 20/20 |
| specialset_dlc04.dat | 04 | SPCL | 1 | 2 | 54 | 9 | 2/2 |
| subweaponset_dlc04.dat | 04 | SWPN | 3 | 4 | 70 | 13 | 4/4 |
| useset_dlc04.dat | 04 | USEI | 1 | 1 | 58 | 63 | 1/1 |
| glyphset_dlc07.dat | 07 | GLYP | 1 | 1 | 62 | 7 | 1/1 |
| guardset_dlc07.dat | 07 | GURD | 1 | 5 | 78 | 245 | 5/5 |
| soulset_dlc07.dat | 07 | SOUL | 1 | 10 | 60 | 80 | 10/10 |
| specialset_dlc07.dat | 07 | SPCL | 1 | 1 | 54 | 11 | 1/1 |
| weaponset_dlc07.dat | 07 | WEPN | 3 | 2 | 150 | 141 | 2/2 |
| weaponset_dlc15.dat | 15 | WEPN | 3 | 1 | 150 | 143 | 1/1 |
| weaponskillset_dlc15.dat | 15 | WSKL | 1 | 1 | 54 | 25 | 0/1 |
| subweaponset_dlc16.dat | 16 | SWPN | 3 | 3 | 70 | 17 | 3/3 |
| weaponset_dlc16.dat | 16 | WEPN | 3 | 1 | 150 | 144 | 1/1 |

Decoded names are listed in the JSON. Notable items: The Legend of Fuma (pkg 07) armour (Fuma's Armor/Helm/Greaves, Ebisu and Bishamon Raiment), Origins (pkg 04) Reverse souls and subweapons, and the Simon 8-bit weapon (pkg 15, Vampire Killer).

## Self-checks run by the tool
- Size: `(filesize - 20)` = count x base record size for all 25 files.
- Header word 0x10 is zero in all 25 files (warning otherwise).
- Soul `soul_type` in {21, 22, 23} for all 37 DLC souls.
- Name refs in range (missing names become `null`, not errors).

## Open (not decided, carried on overnight)
- **weaponskillset_dlc15, stored id 129 (0x81)**: no text in the package (cat 13 is empty in textres15) and base cat 13 index 129 is `NO_DATA`, so the name stays `null`. Either the id is an index into a text list we have not found, or the name is not in the data. The stored value is in the global weapon-skill id range of the base table (114..137), so it may be a global id; not assigned here. Needs the ID-scheme session's answer.
- **Header word 0x0c** (see above): read as a stored start index, not confirmed. Only the ID-scheme session can confirm the mapping.
- **Base subweapon join**: resolved 2026-10-26: base subweapon names join on `o24` too (characters/jonathan.md 4 "Row names"; `tools/join_text.mjs` changed). Record 4 = Ricochet Rock, 11 = Grenade; "Stopwatch" (text 4) has no record.
- **Guard effect types**: `effect_type` values are raw. Mapping to effect names is the base list in `docs/COMBAT.md` (the list is partly unverified there).
- **Weapon bonus/stat fields and `price_tentative`**: layouts assumed from base; DLC values are plausible (e.g. Alucard Sword +1 ATK 60/60, Kaiser Knuckle +1) but not checked in game.
- Glyph and special names (`Acerbatus`, `Luminatio`, `Globus`, special ids that reuse soul names) are LIKELY from the cat 13 join, not confirmed.
