# Gameplay data tables and text

Tools (Node, no deps): `tools/decode_tables.mjs`, `tools/decode_text.mjs`, `tools/join_text.mjs`. Output JSON lives in `assets/json/`.
```
node tools/decode_tables.mjs <extracted>/data assets/json
node tools/decode_text.mjs   <extracted>/data assets/json
node tools/join_text.mjs     assets/json            # adds name/desc -> *_named.json
```
All integers big-endian.

## Where to look for X (data before code; METHOD.md step 1b)
| Question | Where | Tool | Doc |
|---|---|---|---|
| Text, help tips, names, descs | `data/text/textres_<lang>.txrc`, cats 0-16 | `decode_text.mjs`, `join_text.mjs` | section 1 |
| Character start stats, start equipment, ids | `data/player/player_default.def` (decoded, section 4) | `decode_tables.mjs` | section 4 |
| Stat/damage formulas, GetStat | exe only | Ghidra | COMBAT.md, PLAYER_PHYSICS.md |
| Souls/skills/glyphs/subweapons | `*set.dat`, names cat 13/14 | `decode_tables.mjs` | section 2 (most field meanings open) |
| Weapons | `weaponset.dat`, cat 0/1 | `decode_tables.mjs` | sections 2, 6; COMBAT.md |
| Armor/accessories, use items, equipment effects | `guardset`, `useset`, cats 2-5 | `decode_tables.mjs` | section 2; effect list in COMBAT.md (unverified) |
| Enemy HP/ATK/DEF/resists/drops | `data/enemy/EnemyParam.dat` | `enemyparam_decode.mjs` | COMBAT.md "EnemyParam record"; sections 3, 6 |
| Enemy behavior/AI | exe | Ghidra | ENEMY_AI.md, ENEMIES.md |
| Stage spawns / objects | stage `set.dat` | `setdat.mjs` | STAGES.md "set.dat" |
| Room layout, collision | `.hit2` | `hit2bin.mjs`, `col.mjs` | STAGES.md |
| Animations, anim names, hitboxes | `.opd`, `.jnt2` | `opdinfo.mjs`, `opd2godot.mjs`, `jnt2.mjs` | SPRITES.md, JNT2.md (hitbox location: unverified) |
| Sounds, music, cues | XWB/XSB/xgs | `xwb.mjs`, `xsb.mjs`, `xgs.mjs` | AUDIO.md |
| Timings, triggers, conditions | exe only | Ghidra | GHIDRA.md |

Example, double jump: text has a "Double Jump" tip and OPDs have a second-jump anim for Soma/Alucard/Shanoa, but V saw (2026-10-17) Jonathan double jump too. A missing anim is not proof of a missing move: data narrows the question, V or the code settles it.

## 1. Text: `data/text/textres_<lang>.txrc` (de en es fr it ja)
Header: `"TXRC"`, u32 seed, u32 version=1, u32 hdrOff=0x20, u32 catOff=0x30, u32 idxOff=0x80, u32 dataOff, u32 0.
- At hdrOff: u16 categoryCount (17), u16 0. At catOff: categoryCount x {u16 count, u16 firstIndex}.
- At idxOff: one u32 per string (2284 total, same count/index in every language): bits 31..22 = byte length, bits 21..0 = offset from dataOff.
- **Obfuscation** (found in default.xex at 0x825b3a10 region): `plain[j] = file[p] ^ ((int8(file[7]) * floor(p/3) + int8(file[4 + p%3])) & 0xFF)` where `p` = absolute file position of the byte (offset + dataOff). So the per-file key is just the seed bytes 4..7. Strings are UTF-8 (ja too), `\n` = line break, no terminators. Verified for all 6 languages.
- Categories (en): 0 weapon names(141), 1 weapon descs(141), 2 armor/accessory names(257), 3 their descs, 4 use-item names(71), 5 descs, 6 character full names(10), 7 character bios, 8 character short names, 9 enemy names(56), 10 enemy descs, 11 button prompts(30), 12 short UI labels(197), 13 skill/soul/glyph/subweapon names(166), 14 their descs, 15 misc(7), 16 UI/system messages(638).
- Placeholder text `NO_DATA` marks unused slots.

## 2. `data/player/*set.dat`
Header 20 bytes: magic[4], u32 version, u32 count, u32 0, u32 0; then `count` fixed-size records (`filesize = 20 + count*recordSize`, checked by the tool).

| File | magic | ver | count | rec size | id/name link |
|---|---|---|---|---|---|
| weaponset | WEPN | 3 | 135 | 150 | no id prefix; name/desc = cat 0/1 [u32 at rec+0x38 / +0x3c] (text refs cat<<16+index; 6 names have no record; roadmap M2/12) |
| guardset | GURD | 1 | 231 | 78 | u32 id, u32 text_id; name = cat 2/3 [id] |
| useset | USEI | 1 | 62 | 58 | u32 id, text_id; name = cat 4/5 [text_id] |
| subweaponset | SWPN | 2 | 12 | 70 | no id prefix; name = cat 13/14 [`o24`] (not the record index: corrected 2026-10-26, characters/jonathan.md 4) |
| soulset | SOUL | 1 | 53 | 60 | id 13.. ; name = cat 13/14 [id], **except specialset: name = cat 4, description = cat 5 (corrected 2026-12-24, loot/README.md)** |
  soulset fields (2026-10-17): `o30` soul type **21 bullet / 22 enchant / 23 guardian** (CONFIRMED: 22 rows are all passive "Increase X" souls with MP 0; 23 rows are familiars/toggles); `o2a` **MP cost** (CONFIRMED: Skeleton 12 = V observed, Gergoth 50, Axe Knight 12, Fleaman 12 = Bkstunt FAQ); `o0c` effect class (1 attack, 3 stat up, 5 familiar, 6 resist, 14 guardian attack ...; INFERRED from descs). Skeleton soul = id 38. Others unnamed.
| glyphset GLYP 5 (62), spiritset SPRT 3 (62), beast4set BST4 5 (62), darkmagicset DKMG 5 (62), learningset LERN 23 (58), martialartsset MART 11 (60), unionset UNON 9 (36), specialset SPCL 9 (54), weaponskillset WSKL 25 (54) | | 1 | | | same: u32 id, u32 text_id, name = cat 13/14 [id] |
| personalskillset | PSKL | 1 | 3 | 12 | tiny; first u32 is a skill id (211,178,231) |

The ids are one global *skill id* space (0..165): subweapons 0-11, souls 13-61, specials 62-66.. (as text index only: they are treasures, not skills), dark magic 67.., learning 74.., glyph 99.., spirit 111.., weaponskill 114.., beast 138.., union 144.., martial arts 153.. (spot-checked: 13 Astarte, 99 Ignis, 111 Holy Flames, 138 Qing Long, 144 Holy Cross, 153 Uppercut).

Common record prefix (skill tables): u32 id, u32 text_id (== id), s16 o08 (varies, e.g. 100/-100/-300: probably MP/cost or sort key, sign unknown), then columns. **Field semantics beyond the prefix are NOT identified yet**; JSON exports every remaining 16-bit column as `oXX` (hex byte offset in record, signed 16-bit). Weapon record (tentative, from data patterns; no code confirmation): `o2c` = weapon index, `o30..o33` s32 `price` (28000, 19800, 7800, ...; 0 for unsellable), `o1c`/`o1e` = attack-like pair (Golden Axe 55/55, Masamune 20/20, Trident 3/23), `o3a`/`o3e` = icon/sprite id (== index for most), `o94` = linked texture/anim id. `o00` is a packed value (3,5,7,8 for early axes; 305 for Masamune): unknown. Skill tables: pairs like `o1c/o1e` where the second is 8x the first (6/48, 12/96) look like damage and a derived value. Exact meanings still need the code that consumes them (the loader at 0x8224d090 maps the file in place, so consumers read fields by raw offset; trace `lwz rX,off(rec)` users).
- **Update 2 (code, CONFIRMED, M1/10):** weaponset `rec+4` u32 = item type (axes 9, katanas 8, swords 4, knuckles 10, shield 0xe; `0x8246c700`), `rec+8` u32 = element/attack flags (low 12 bits elements, 0x2000 sfx variant), `rec+0x0c` u16 -> weapon attack object +0x18 (Axe 200, meaning GAP), `rec+0x24` u16 = MP cost (X/Y check), `rec+0x28` u8[2] = frames x 1/59.94 s passed as the hit-registration float (Axe 45), `rec+0x2e` u16 = extra-effect gate (GAP), `rec+0x4c+4*charId` u8[4] = weapon OPD numbers per character (Soma charId 1 -> `rec+0x50`; `wp/p_wp%.2x.opd`; Axe -> wp08). `o94` is not the OPD id. ATTACK_AND_CANDLES.md 1c.
- **Update (code, CONFIRMED):** weaponset record `0x0e..0x16` = STR, INT, CON, MND, LCK bonus, `0x18` HP, `0x1a` MP, `0x1c/0x1e` ATK min/max (grows with skill mastery), `0x20` DEF, `0x2a` weapon class+1. See COMBAT.md.

## 3. `data/enemy/EnemyParam.dat`
**All columns are decoded in COMBAT.md "EnemyParam record, all decoded columns"** (HP, ATK, DEF, reward, drop/rare/soul items + rates, 8 element resists, 3 ailment resists); named export `assets/json/EnemyParam_decoded.json` (`tools/enemyparam_decode.mjs`). The notes below are the older partial reading.
Header 12 bytes: "ENEM", u32 version=1, u32 count=53. Then 53 x 96-byte records; the last 16 bytes of each record are the NUL-padded asset name (`zombi`, `armc02`, `ya_skl`, ... `x1dr01`, `DRA3`). The first 80 bytes are exported as 40 s16 columns `oXX`.
- s32 @4 (`o04`,`o06`) looks like max HP (zombie 8, Puppet Master 2000, Legion 1800, final boss 1200-1500); s32 @12 is another small stat (0x24..0x40 in bosses).
- `o02` = bestiary picture number (code-confirmed, section 6), NOT a text index. Name join: section 6.
- HP = s32 at record offset 4 (`o04<<16 | o06`); s32 at offset 12 (`o0c`,`o0e`) is another small stat (exp/attack candidate, unverified).
- Values such as 262343 (0x40047) are two packed s16; use the `oXX` columns.

## 4. `data/player/player_default.def`
u32 count=6 at 0, then variable-length records (Soma 0x04, Alucard 0x158, Jonathan, Shanoa, Charlotte, AxeArmor). Record layout from the copier `0x8245d4a8` (into a 0x328 object, table `0x8291d968`; CONFIRMED 2026-10-17, roadmap M2/04):

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | character id (Soma 1, Alucard 2, Jonathan 3, Shanoa 6, Charlotte 7, AxeArmor 16); sets bit `1<<id` in `[0x8291d968+0x10]`; id-1 picks per-character path strings |
| 0x04 / 0x08 / 0x0c | u32 | text refs `cat<<16 | index`: cat 6 full name, cat 7 bio, cat 8 short name (index = character order 0..4) |
| 0x10 | s32 | -> float obj+0x28c (Soma 1, Alucard and AxeArmor -24, others 1; meaning open) |
| 0x14..0x1a | 4 x u16 | -> obj+0x290..0x296 (Soma 0,25,424,1; meaning open) |
| 0x1c / 0x1e | u16 | max HP / max MP (COMBAT.md) |
| 0x22..0x26 | u8 | STR, INT, CON, MND, LCK |
| 0x28 | u16 | 15 slot-enable bits -> bytes obj+0x2c8.. (Soma 0x7fff, Alucard/Shanoa 0x4fff, Jonathan/Charlotte 0x4ffc) |
| 0x2c | 15 x u32 | **start equipment**, global item ids (below), copied to obj+0x2d8; the stat rebuild `0x8245abe8` walks these 15 slots |
| 0x68 / 0x78 | char[16] | name, model path (`soma/p_soma`) |
| 0x88 | u8 | kind (Soma/Alucard 0, Charlotte 1, Jonathan/Shanoa 2) |
| 0x89 | u8 | count n, then n u32 ids at 0x8c: global text indices of the character's control prompts (cat 16, e.g. 1674 "Attack 1", 1852 "Move") |

**Global item id** (`0x8245abe8` / `0x823c8be8`): kind = first i with id < threshold[i], thresholds at exe `0x821d487c` = 1 41 51 551 1551 1651 1851 1861 2061 2161 2211 2221 2321 7321 8321 8331; local index = id - threshold[i-1]. Identified kinds: 3 = weaponset record (51..550), 4 = guardset row (551..1550), 5 = subweapon (1551..), 6 = soulset row (1651..), 7 = dark magic (1851..), 8 = learningset spell (1861..), 9 = glyph (2061..), 12 = martial art (2221..), 15 = personal skill (8321..). Kinds 1, 2, 10, 11, 13, 14 not identified (use items, spirit, beast, union likely).

Start equipment (slot 0/1 hands, 3 body, 8 skill, 12 RB; others 0):
| Character | Slot 0 | Slot 1 | Slot 3 | Slot 8 | Slot 12 |
|---|---|---|---|---|---|
| Soma | 56 weapon 5 Axe | 56 Axe | 753 guard 202 Tailcoat | 1674 soul 23 Skeleton | - |
| Alucard | 98 weapon 47 Alucart Sword | 172 weapon 121 Bare Knuckles | 747 guard 196 Casual Clothes | 1852 dark magic 1 Summon Spirit | 8321 personal skill 0 |
| Jonathan | 174 weapon 123 Vampire Killer | - | 712 guard 161 Cloth Tunic | 1551 subweapon 0 Knife | 2231 martial art 10 Guard |
| Shanoa | 66 weapon 15 Confodere | 66 Confodere | 747 Casual Clothes | 2061 glyph 0 Ignis | 2065 glyph 4 Magnes |
| Charlotte | 173 weapon 122 Book of Binding | - | 747 Casual Clothes | 1869 learning 8 Fireball | 8322 personal skill 1 |

Matches docs/guide.md default gear (weapon names via the fixed join, roadmap M2/12).

## 5. default.xex
`tools/xex_extract.mjs` (+ `tools/lzx.mjs`) decrypts (retail key, AES-CBC) and LZX-decompresses it to the PE image (patched 0.0.2.4: 9,961,472 bytes, `.text` at 0x82220000, `.pdata` 0x821fa200; launch 0.0.1.4: 9,830,400 bytes, `.text` 0x82210000; base 0x82000000, big-endian PowerPC). `tools/ppcdis.mjs <pe> <va> <n>` is a small integer-only disassembler (FP/VMX shown as .word). Not tested: uncompressed LZX blocks (type 3) and window sizes other than 32K.

## 6. Findings from the Ghidra pass (see GHIDRA.md, COMBAT.md, PLAYER_PHYSICS.md)
- **Weapon record**: field-by-field copy into the runtime weapon object at exe `0x8245d4a8` (table in COMBAT.md). Confirmed: rec+0x00 u32 = model/anim id, +0x10 s32, +0x14/16/18/1a u16, **+0x1c / +0x1e u16 -> floats (the attack-like pair)**, +0x22..+0x26 five u8 stat modifiers, +0x28 u16 = 15 flag bits, +0x88 u8, +0x89 u8 count n of extra u32 entries at +0x8c. `price` (o30..o33) is not touched by this copier.
- **EnemyParam record** (0x60 B): `rec+0x50` asset name, `rec+0x4c` s16 != 0 means the enemy is in the bestiary; for those the loader (`0x8224d090`) builds `data/opd/enemy/dictionary/enemy_%03d.dds` from `rec u32 @0` -> **o02 is the bestiary picture number, not a text index.** Pictures exist for numbers 0..52 only.
- **Enemy name table (done 2026-10-16)**: each of the 53 dictionary pictures (`enemy_000..052.dds`; 209024-byte files are ARGB1555 big-endian, decoded by `dds2png.mjs` since this fix) was viewed next to one frame of each enemy sprite and matched to text cat 9 using cat 10 descriptions. Picture order = text order except text 20 Coppelia, 50 Legion, 52 Brachyura (no picture; pictures 20..48 are text index +1 from pic 20, +2 from pic 28 region is NOT used: pic 20->21 ... pic 47->48, pic 48->49 Menace, pic 49->51 Astarte, 50->53, 51->54, 52->55). Asset -> text index is the hand-checked `ENEMY_TEXT` table in `tools/join_text.mjs` (field `text_index`, `display_name`, `name_confidence` CONFIRMED/LIKELY/unknown in `EnemyParam_named.json`). Corrections vs the old join: succ = Yorick (skull-chaser, not Succubus), sakyu = Succubus, wdrag = White Dragon, frank = The Creature, dula00 = Dullahan, mimi00 = Mimic, evil = Malachi (LIKELY), minoHD = Minotaur, majo = Witch, matan0 = Moldy Corpse (mushroom), cyupa = Cave Troll, honeb = Bone Pillar, grasha = Glasya Labolas, snip0 = Lerajie, troop = Gurkha Master, halfh = Dead Warrior (horse), pros = Persephone, oferia = Frozen Shade, harpy = Harpy. LIKELY (picture order/name only): sf_bor Ghost, nirus Fleaman, fu_he Ectoplasm, maze Aliorumnas, YA_SK7 Nova Skeleton, evil Malachi, x1dr01/DRA3 Dracula. Unknown: `syoku` (rec 13, no sprite dir, no picture). No row: Coppelia, Legion, Brachyura. Pictures 49 (Astarte, Egyptian dancer) has no EnemyParam row either.
- Player: `GetStat(n)` returns float `P[0x194+4n]` (n 0..43), speed percent bonuses live in `P+0x184..0x190`.

## 7. Game version
**Target = Dec 2011 title update (0.0.2.4)**; `rebuild_assets.mjs` overlays the TU files (EXTRACTION.md). CONFIRMED after the overlay: `subweaponset.o10` = 6,12,15,15,12,15,10,10,10,5,12,12 = the GameFAQs post-patch MP list (launch: 8,15,20,20,15,20,12,12,12,5,15,15). With `--no-tu` the data is the launch version, whose subweapon `o10` and Muramasa `o1c` match the pre-patch numbers of the [GameFAQs update list](https://gamefaqs.gamespot.com/boards/997663-castlevania-harmony-of-despair/57566650). This also makes `subweaponset.o10` = **MP cost** likely (INFERRED: 7 of 12 rows equal the listed pre-patch MP; Ricochet, Bible, Kunai, Paper Airplane differ, maybe name/row mismatch) and `weaponset.o1c` = ATK: CONFIRMED 2026-10-17 once names are joined by rec+0x38 (96 of 97 weapons in docs/guide.md match, Confodere differs; `o20` = DEF 97 of 97). The earlier mismatches came from the shifted name join (roadmap M2/12).

**DLC rows in the Godot tables:** `<table>_dlc_named.json` next to each `*_named.json` (DLC.md "In the Godot item tables"); `ItemCatalog.table(k)` appends them after the base rows (global id = kind base + H + row, DLC_IDS.md).

## 8. Shop catalogue (code `0x82435418`, prices `0x823c9c98`, 2026-10-24)
- **Shop field** (u16): weapon rec+0x92 (`o92`), guard +0x4a (`o4a`), subweapon +0x42, use item +0x36 (`o36`); read by `0x823ca840`. 1 = sold from the start, 2 = sold after Chapter 6 is cleared on Normal (save B+0x36c6), 0 = never sold. The Buy list shows only items the current character may equip (`0x823c98b0`). CONFIRMED.
- **Price** (u32): weapon rec+0x30 (`o30<<16 | o32`), guard +0x42, subweapon +0x1a, use item +0x2c (kinds 13 and 14). Money items (kind 1, ids 1-7) are worth 1, 10, 50, 100, 500, 1000, 2000. **Sell = price >> 2** per copy (`0x82438a78`); buy quantity 1..min(9 - owned, affordable) (`0x82436690`). CONFIRMED.  Sell list = owned copies above the equipped count with a price, no shop-field test (`0x8243b5a0`); the eighth catalog category Hunter Skills and the screen rules: [menus/shop.md](menus/shop.md) (2026-11-22).
- Weapons, field 1 (18): Battle Axe 4200, Axe 1200, Katana 4500, Blunt Sword 1800, Hrunting 10000, Jagdplaute 5600 (not Soma), Damascus Sword 6300, Broadsword 4300 (not Soma), Scimitar 2800 (not Soma), Gladius 7700, Long Sword 1800, Cestus 5280, Morning Star 7800, Handgun 12000, Claymore 8000, Alucart Shield 500 (not Soma), Combat Knife 3800, Lance 8000. The 14 Soma rows are exactly the captured Soma list (MENU_REFERENCE.md "Shop"), so the list ends at Handgun on a fresh save.
- Weapons, field 2 (11): Great Axe 19800, Kunitsuna 23000, Gram 18000 (not Soma), Laevatain 25000, Joyeuse 20000, Silver Gun 32000, RPG 150000, Dainslef 24000, Great Sword 20000, Estoc 33000, Trident 10000.
- Guards, field 1 (29): Head Glasses 500, Bandana 1000, Thick Glasses 1500, Ballroom Masque 2400, Sunglasses 2800; Chest Casual Clothes 400, Tailcoat 500, Leather Plate 1000, Copper Plate 2000, Justaucorps 4000, Surcoat 6200; Legs Sandals 500, Engineer Boots 1100, Iron Leggings 1600, Enamel Pinheels 1680; Back Cape 300, Hero's Cape 800, Cloth Cape 1000, Traveler Cape 2000, Assassin's Cape 4000; Accessories Pendant 500, Lucky Charm 1000, Pearl Ring 1500, Abalone Brooch 1800, Orchid Corsage 3200, Crystal Necklet 3800, Power Belt 4800, Flame Necklace 5400. Enamel Pinheels, Abalone Brooch and Orchid Corsage are not in the Soma capture (not equippable by Soma, INFERRED from the capture; the guard mask field was not read here).
- Guards, field 2 (14): Combat Beret 5200, Traveler's Hat 8000; Nun's Robes 7800, Chain Mail 8000, Sapphire Corset 8500, Silver Plate 14200, Mirror Cuirass 20000; Artemis Shoes 30000; Elven Cape 10000; Blessed Ring 6000, Immunity Ring 6000, Black Belt 20000, Soul Eater Ring 200000, Master Ring 200000.
- Use items, field 1 (9): Potion 200, High Potion 500, Super Potion 5000, Mind Up 300, High Mind Up 1000, Mana Prism 5000, Remedy 200, Uncurse Potion 50, Anti-Venom 50 (= the capture). No use item has field 2.
- List order on screen: grouped by item type (swords, great swords, knives, axes, katanas, lances, knuckles, maces, guns in the capture), INFERRED from the capture; the sort code was not read.
