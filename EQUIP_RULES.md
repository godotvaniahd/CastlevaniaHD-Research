# Equip rules (per character, per slot, two hands)

Traced from the title-update exe (default.xex, patched 0.0.2.4). Addresses are patched-exe addresses. Tags: **CONFIRMED** (read from code or data bytes), **INFERRED** (deduced, reason given), **OPEN** (not settled; see the last section).

Scope: who may equip what, where it goes, and how the hands work. The character DLL (dllSoma and the other five) is not involved in the equip check. Equipment *data* is in [EQUIPMENT.md](EQUIPMENT.md) and [DATA_TABLES.md](DATA_TABLES.md) section 4.

## Method and sources

- Code: `re/xe_decompiled.c` (committed, produced by `tools/ghidra/decomp_exe_overnight.bat` from the `projx` Ghidra project). Read by function. Jump tables and small helpers were checked by disassembly of the patched PE (`_scratch/rebuild/default.pe`, `tools/ghidra/ppcd.py`) because the decompiler output duplicates labels there.
- Data: `assets/json/*_named.json` (rebuild output). Masks and fields below were read from these JSON files and re-checked against the byte layout.
- Not done: a fresh headless Ghidra run on a copy of `tools_ext/proj`. The committed decompile came from the same project, so this did not change the findings.
- Cross-check: docs/guide.md "Equipped by" lines for all 263 weapon entries (script in the session notes, not committed). See "Guide cross-check".

## 1. Summary

- **Who can equip an item**: a bit test on a per-item mask. Bit `char - 1` of the mask (low 16 bits of a u32 in the item record) must be set. The mask is different per item kind, so it is one field per table. CONFIRMED.
- **Where an item goes**: the item's kind decides a *slot class*, and the slot must be in that class. Weapons go to hands 0/1; armour to 2..7; subweapons, dark magic and learning spells to bullet slots 8..11; souls and glyphs to 8..13 depending on their class; personal skills to 12; slot 14 takes one kind. CONFIRMED (code and jump tables), kind names partly INFERRED.
- **Hands**: 15 slots, 0 and 1 are hands. A one-handed weapon takes one hand. A two-handed weapon (flag `0x2000`) is written to both hands and the other hand is reset when it is replaced. The empty-hand value is item 172 (Bare Knuckles) when the hand's enable bit is set, else 0. CONFIRMED.
- **Character id matters**: yes, through the per-character mask bit. CONFIRMED. The start loadout skips the check (section 8, INFERRED).
- **Correction**: the roadmap M2 note said the restriction is "weapon record 0x28 bits". It is not: the gate is the per-kind mask (`o36` for weapons). Weapon `+0x28` is still unidentified.

## 2. Slots (15 per character)

Slot index = word index in the equip array (`+10` header, 15 words per character). Names are INFERRED from the item classes that land there.

| Slot | Name (INFERRED) | Filled by (kind -> class, section 3) |
|---|---|---|
| 0 | Right hand (X or Y, see OPEN) | weapon (kind 3) |
| 1 | Left hand | weapon (kind 3); also the fallback/second hand of a two-hander |
| 2 | Head | guard, `o0c` = 1 (crowns, helms, tiaras) |
| 3 | Body | guard, `o0c` = 2 (tunics, tailcoat, casual clothes) |
| 4 | Cloak / cape | guard, `o0c` = 3 |
| 5 | Legs / feet | guard, `o0c` = 4 (boots, leggings, shoes) |
| 6, 7 | Accessory (ring, necklace, belt) | guard, `o0c` = 5; either slot |
| 8, 9, 10, 11 | Bullet slots B, Held Up, Left/Right, Held Down (ATTACK_AND_CANDLES.md) | subweapon, dark magic, learning spell, most souls, glyphs other than local 4, kind 10, kind 11 except local 3 |
| 12 | RB / personal slot | guardian and familiar souls, personal skill (15), glyph local 4 (Magnes), martial arts local 2 and 10, kind 11 local 3 |
| 13 | Enchant | enchant (stat-up) souls |
| 14 | One slot for kind 13 | kind 13 (2321..7320) |

Kinds: thresholds at `0x821d487c` (16 words: `1 41 51 551 1551 1651 1851 1861 2061 2161 2211 2221 2321 7321 8321 8331`). Kind i = first i with id < threshold[i]; local index = id - threshold[i-1] (`0x823c8be8`, `0x823c8be8`). CONFIRMED. Kind 3 = weapon, 4 = guard, 5 = subweapon, 6 = soul, 7 = dark magic, 8 = learning spell, 9 = glyph, 12 = martial art, 15 = personal skill (FACTS / DATA_TABLES.md). Kinds 1, 2, 10, 11, 13, 14 are still unidentified in DATA_TABLES.md; this doc uses their slot classes (section 3) and leaves their names OPEN.

## 3. Item kind -> slot class (`0x823c96c8`)

Entry `0x823c96c8(item id)`: finds the kind, then jumps through a 16-byte table at `0x821dedd8` (one byte per kind, target = `0x823c9738 + byte`). Result = the slot class, or -1 (no slot). CONFIRMED (table bytes read from the PE).

| Kind | Items | Slot class |
|---|---|---|
| 0, 1, 2, 14 | use items, unidentified ranges | -1 (never equipped) |
| 3 | weapon | 0 (hands 0/1) |
| 4 | guard row | guard `o0c`: 1 -> 2, 2 -> 3, 3 -> 4, 4 -> 5, 5 -> 6, else -1 (`0x8246e588` reads `o0c`) |
| 5 | subweapon | 8 (bullets 8..11) |
| 6 | soul | by soul class `o0c` (`0x8246ea48` reads `o0c`): class group A {3,4,6,7,8,11,12} -> 13; group B {5,9,10,13,14} -> 12; others -> 8 (`0x8246ec70`) |
| 7 | dark magic | 8 |
| 8 | learning spell | 8 |
| 9 | glyph | local index 4 -> 12; others -> 8 |
| 10 | (unnamed) | 8 |
| 11 | (unnamed) | local index 3 -> 12; others -> 8 |
| 12 | martial art | local 2 (Spin Kick) and local 10 (Guard) -> 12; other arts -> -1 |
| 13 | (unnamed, 2321..7320) | 14 |
| 15 | personal skill | 12 |

Soul groups agree with the soulset type `o30`: type 21 = bullet souls (class 1, 2 -> 8), type 22 = enchant (-> 13), type 23 = guardian (-> 12). Checked in the JSON: Ghost, Bat, White Dragon, Persephone, Medusa Head, Final Guard, Death, Brauner, Buer are type 23 (slot 12); Imp, Treant, Succubus, Mimic, Peeping Eye, Ectoplasm, Zombie are type 22 (slot 13). CONFIRMED.

**Slot acceptance** `0x8245a328(item, slot)`: uses the class from above. **Built for every kind 2026-12-24** (`DebugInventoryModel.slot_class`, masks of kinds 10 / 11 at rec+0x2a; `slot_class_test`): before, the Grimoire lists refused glyphs, spirits, beasts and the RB martial arts, so Shanoa, Yoko and Maria could not change their B buttons.

- class 0 -> slots 0 and 1
- class 6 -> slots 6 and 7
- class 8 -> slots 8, 9, 10, 11
- any other class -> exactly that slot (`slot == class`)
- -1 -> no slot

CONFIRMED (decompile of `0x8245a328`, branch shape checked).

## 4. Character mask per kind (`0x823c98b0(item id, char)`)

Character is 1-based (Soma 1, Alucard 2, Jonathan 3, Shanoa 6, Charlotte 7, AxeArmor 16). Check: `(1 << (char - 1)) & field`. The field is the **low 16 bits** of a u32 read at the offset below (the u32 also contains the next field, which is ignored because char ids are 1..16).

| Kind | Table (record size) | u32 at | Low 16 bits = | Other rule |
|---|---|---|---|---|
| 3 weapon | weaponset (150, `0x8291d970`) | `+0x34` | `o36` | none |
| 4 guard | guardset (78, `0x8291d984`) | `+0x10` | `o12` | none |
| 5 subweapon | subweaponset (70, `0x8291d96c`) | `+0x1e` | `o20` | none |
| 6 soul | soulset (60, `0x8291d994`) | `+0x08` | `o0a` | none |
| 7, 8, 9, 10, 11 | darkmagic (7), learningset (8), glyphset (9), two unnamed tables (10, 11) | `+0x2a` | `o2c` | none |
| 12 martial art | martialartsset (60) | `+0x28` | `o2a` | none |
| 13 | (table `0x8291d9a4`) | - | - | all present rows pass for any character except local 62 (Philosopher's Stone), restricted to Yoko and Maria |
| 0, 1, 2, 14, >=15 | - | - | - | return 1 for 0,1,2,14; return 0 for the default (kind 15 personal skill) |

CONFIRMED (field offsets and bit test read from `0x823c98b0`). Note: kind 15 falls to the default and returns 0 here. Personal skills therefore fail this check, and the start loadout does not call it (section 6).

Mask values are checked against the start equipment:

| Start item | Mask | Bit set |
|---|---|---|
| Soma Axe (weaponset 5) | `o36` = 1 | bit 0 (Soma) |
| Alucard Alucart Sword (47) | 2 | bit 1 (Alucard) |
| Jonathan Vampire Killer (123) | 28 = 0b11100 | bits 2, 3, 4 (Jonathan, chars 4 and 5) |
| Shanoa Confodere (15) | 32 | bit 5 (Shanoa) |
| Charlotte Book of Binding (122) | 64 | bit 6 (Charlotte) |
| Soma Tailcoat (guard 202) | `o12` = 1 | bit 0 |
| Alucard/Shanoa/Charlotte Casual Clothes (196) | 0x7ff | bits 0..10 |
| Jonathan Knife (subweapon 0) | `o20` = 0x21c | bits 2, 3, 4, 9 |
| Soma Skeleton (soul 23) | `o0a` = 1 | bit 0 |
| Shanoa Ignis (glyph 0), Magnes (glyph 4) | `o2c` = 0x20 | bit 5 |
| Alucard Summon Spirit (darkmagic 1) | `o2c` = 2 | bit 1 |
| Charlotte Fireball (learning 8) | `o2c` = 0x40 | bit 6 |
| Jonathan Guard (martial 10) | `o2a` = 4 | bit 2 |

Every start item in DATA_TABLES.md section 4 has its character bit set, except the personal skills (kind 15, which have no mask check; section 8).

### Counts per character (from the masks)

| Character (id) | weapons | guards | subweapons | souls | learning | dark magic | glyphs | martial |
|---|---|---|---|---|---|---|---|---|
| Soma (1) | 80/135 | 147/231 | 0/12 | 53/53 | 0 | 0 | 0 | 0 |
| Alucard (2) | 76/135 | 141/231 | 0 | 0 | 0 | 5/5 | 0 | 0 |
| Jonathan (3) | 1/135 | 151/231 | 12/12 | 0 | 0 | 0 | 0 | 5/11 |
| Shanoa (6) | 4/135 | 181/231 | 0 | 0 | 0 | 0 | 5/5 | 0 |
| Charlotte (7) | 1/135 | 149/231 | 0 | 0 | 23/23 | 0 | 0 | 0 |
| AxeArmor (16) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

These are mask counts only (before the slot check). The counts for Jonathan's weapons are low; see OPEN (chars 4 and 5). AxeArmor has no item with its bit set: bit 15 is 0 in every weapon, guard, subweapon, soul, learning, dark magic, glyph and martial art row (checked in the JSON). Other ids seen in the masks: weapons use 1..9 and 12; guards 1..11; subweapons 3, 4, 5, 10; martial arts 3, 4, 5, 9.

## 5. Two hands and the two-handed flag

- Two-handed flag: the weapon record u32 at `+0x08` (`o0a` bit `0x2000`), read by `0x8246c768`. CONFIRMED. 22 weapons have it (Death Scythe, Golden Axe, Great Axe, Bhuj, Battle Axe, Axe, Tonfa, Nunchakus, Claimh Solais, Final Sword, Balmung, Ascalon, Dainslef, Durandal, Great Sword, Daybreak, Obsidian Sword, Terror Bear, Zweihander, Flamberge, Claymore, Falchion; Muramasa was listed here by mistake: its flag is 0x4201, no 0x2000). The guide calls Obsidian Sword "Two-handed blade" (guide.md), which matches.
- Equip one hand (`0x82224948`, section 7): the item goes to the slot. Then the **other** hand is handled:
  1. if the other hand's current item is two-handed, the other hand is reset to the fallback (`0x822248a8`);
  2. if the new item is two-handed, the other hand gets the same item (the 2H weapon occupies both hands; Soma start: slot 0 = slot 1 = Axe).
- Fallback value `0x822248a8(char, hand)`: returns 172 (Bare Knuckles, global id 172 = weapon 121) for hand 0 or 1 when the enable bit (below) is set for the current player object, else 0. Other slots: 0. CONFIRMED value. The enable check uses `0x8245c6e8()` (the current player index), not the `char` argument. INFERRED that this is the intended behaviour (see OPEN).
- Unequip (`0x82224a50`): the hand is set to the fallback. If the removed item was two-handed, the other hand is also set to the fallback. CONFIRMED.
- Two one-handed weapons may be held in both hands (Shanoa Confodere x2 at start; `o0a` = 0x4005, no 0x2000). CONFIRMED by start data.
- Which hand is X and which Y: the attack input is pressed bit 5 -> slot 0, bit 6 -> slot 1 (ATTACK_AND_CANDLES.md, CONFIRMED). The pad label is INFERRED from the guide (X = right hand). See OPEN.

## 5b. Godot Grimoire (M3/05)
The Grimoire applies sections 2-5 per slot: mask per character (`ItemDef.can_equip`), slot class, one copy per slot (two-hander counts once), two-hander in both hands. The record +0x28 bits (section 6) are not used as a gate; an emptied hand is written as its fallback (`DebugInventoryModel.hand_fallback`: Bare Knuckles 172 when the character's record +0x28 bit of that hand is set, else 0; built 2026-11-28, `y_slot_test`, `grimoire_test`); unequipping a hand that already holds the fallback changes nothing.

## 6. Slot-enable bits per character

- Character record `+0x28` (u16, 15 bits) is copied by `0x8245d4a8` into the character object at `obj + 0x2c8 + slot` (one byte per slot, 1 = enabled). CONFIRMED.
- Values (CONFIRMED from `player_default.def`): Soma `0x7fff` (all 15 on); Alucard and Shanoa `0x4fff` (bits 0..11 and 14 on, so slots 12 and 13 off, slot 14 on); Jonathan and Charlotte `0x4ffc` (bits 2..11 and 14 on, so slots 0 and 1 off).
- Readers found: the hand fallback `0x822248a8`, and the bit is also copied by `0x8245d4a8`. INFERRED meaning: "this hand can fall back to bare hands". That fits Jonathan and Charlotte having no bare-hand fallback in slot 1, but their slot 0 weapon is still written by the equip path, which does not test this bit. OPEN.
- The bit is not a general "slot allowed" gate: Alucard's personal skill sits in slot 12 with that bit off. OPEN.

## 7. Equip write paths

| Function | Role | Tag |
|---|---|---|
| `0x823ebcc8` (called with the equip slot object and the item id) | top level: `char = *(byte*)(0x82223348() + 0xfc1)`, `slot = param+0x15c`; item 0 = clear | CONFIRMED |
| `0x82224948(table, char, slot, item)` | equip into the global per-character table: rejects char > 16 or slot > 14; calls `0x823c98b0(item, char)`, then `0x8245a328(item, slot)`; stores at word `(char-1)*15 + slot + 10` | CONFIRMED |
| `0x82224a50(table, char, slot)` | clear, with the two-hander rule | CONFIRMED |
| `0x8245a7d0`, `0x8245a400` | live path, when the character has a running object (`obj+0x9c8`): the object's own equip array | CONFIRMED that they exist; checks not traced (OPEN) |
| `0x8245abe8` | stat rebuild: walks the 15 start/current ids and applies each item's stats (`0x8245df78`) | CONFIRMED |
| `0x8245d4a8` | character copier: start ids (+0x2c) to obj, slot-enable bits (+0x28) | CONFIRMED |

Rule in `0x823ebcc8`: when the character has no live object (`0x8245cd58(...)` gives nothing, or `obj+0x9c8` is 0), the table path `0x82224948` runs. Otherwise the live path runs. The menu path at the book fountain is probably the table path (INFERRED), the in-stage path is the live path. OPEN.

`0x8245a400` refuses the change when the character id is 16 (AxeArmor): `if (vt+0x240() != 0x10) ...`. CONFIRMED. So AxeArmor cannot change equipment through the live path.

## 8. Start equipment

- The start ids (player_default.def `+0x2c`, 15 u32) are copied as they are (no check). INFERRED from the code: the start path (`0x8245abe8` / copier) does not call `0x823c98b0` or `0x8245a328`. So the start loadout is not validated by these checks. Section 4 mask values and the start table agree anyway (CONFIRMED by table comparison).
- A consequence: Soma's Axe (two-handed, mask bit 0) sits in both hands at start; Alucard's Bare Knuckles in slot 1 is the fallback item itself.

## 9. Guide cross-check (docs/guide.md "Equipped by")

- 263 weapon entries with an "Equipped by" line were compared with `o36`. Map: Soma 1, Alucard 2, Jonathan 3, Shanoa 6, Charlotte 7; the guide also names Maria (Doves, mask 256 = bit 8, so id 9) and Yoko (Belnades Staff, mask 128 = bit 7, so id 8). Both agree with the mask once mapped.
- 256 entries agree exactly. **7 differ**, all where the guide says Soma (and Alucard) but the mask does not include Soma's bit: Fist of Tulkas, Jewel Knuckles, Knuckle Dusters, Star Flail, Flamberge, Obsidian Sword, Takemitsu. The mask is `2` (Alucard only). OPEN: guide or exe is wrong for these, or the title update changed them.

## 10. Open choices (no one to ask overnight; recorded, not decided)

1. **Live equip path** (`0x8245a400`, `0x8245a7d0`): the per-character mask and slot checks (`0x823c98b0`, `0x8245a328`) are not called in the parts read. Needs a trace of the kind switch (cases 3..15) before saying whether an in-stage equip can put a weapon in the wrong character's list. Until then the debug menu (no per-character rule) is at least as permissive as the exe's table path.
2. **Personal skills (kind 15)** fail `0x823c98b0`, yet they are start items. Whether personal skills can be equipped at all in a normal change is open.
3. **Ids 4, 5, 8..12 in masks**: ids 4, 5, 10, 11 and 12 are not in `player_default.def`. Yoko (8) and Maria (9) are matched by the guide. The guide's "Equipped by" lists also name Richter, Julius, Simon and Getsu Fuma; those are not mapped to ids here. See docs/DLC.md before naming any of them.
4. **Martial arts**: only Spin Kick (local 2) and Guard (local 10) have a slot (12), and Spin Kick's mask is bit 4, not Jonathan's bit 2. Jonathan's other arts are not equippable by this table. Guard is the only one that matches Jonathan.
5. **Kind 13 (resolved 2026-12-21).** Slot 14 holds use items. See [Philosopher's Stone](USE_ITEM_EFFECTS.md#philosophers-stone-confirmed-2026-12-21) for the local 62 exception and both console checks.
6. **X and Y**: slot 0 vs slot 1 for X/Y is INFERRED (guide: X right hand), not confirmed from the pad code.
7. **Enable bit meaning**: section 6. Jonathan's and Charlotte's slot 0 are "disabled" but hold their main weapon.
8. **Fallback uses the current player** (`0x8245c6e8`) not the character argument: a possible bug if the menu edits another character's table.
9. **Guide mismatches** (7 weapons, section 9).
10. **0x821ca4f0 word-kind table** (FACTS): it maps the equip word index to a kind, and disagrees with the class table for some words (e.g. word 3 = body guard, but the table says kind 6). Not used by the table path; the live path uses it for the stat cache. Not resolved.

## Code map

| Address | Name in decompile | What |
|---|---|---|
| `0x821d487c` | - | kind thresholds (16 u32) |
| `0x821dedd8` | - | kind -> slot-class jump offsets (16 bytes) |
| `0x823c8be8` | `0x823c8be8` | global id -> local index |
| `0x823c96c8` | `Function_823C96C8` | item -> slot class |
| `0x823c98b0` | `Function_823C98B0` | char bit test per kind |
| `0x8245a328` | `Function_8245A328` | slot accept (class vs slot) |
| `0x8246e588` | `Function_8246E588` | guard row `o0c` (armour class) |
| `0x8246ea48` / `0x8246ec70` | - | soul class `o0c` / class group |
| `0x8246c768` | `Function_8246C768` | weapon record u32 at `+8` (2H flag) |
| `0x8246d8e8` | `Function_8246D8E8` | record lookup (table, index, record size) |
| `0x822248a8` | `Function_822248A8` | hand fallback (172 or 0) |
| `0x82224948` | `Function_82224948` | equip into table |
| `0x82224a50` | `Function_82224A50` | clear from table |
| `0x823ebcc8` | `Function_823EBCC8` | top level equip (table or live) |
| `0x8245a400` | `Function_8245A400` | live equip (refuses char 16) |
| `0x8245a7d0` | `Function_8245A7D0` | live clear |
| `0x8245abe8` | `Function_8245ABE8` | stat rebuild over the 15 ids |
| `0x8245d4a8` | `Function_8245D4A8` | character copier, slot-enable bits |
