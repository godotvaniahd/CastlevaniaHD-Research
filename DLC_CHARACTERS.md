# DLC character packs (Julius, Maria, Richter, Yoko, Simon, Getsu Fuma)

Status 2026-10-28: **assets and catalogue only**, no gameplay code. Source: the six `... Character Pack (World) (Addon).zip` in `game/dlc/` (git-ignored), one STFS package each (DLC.md). Extraction, sprite bake, base-record decode and anim-id tables are done by `tools/dlc_characters.mjs`, run as `rebuild_assets.mjs` step 5f (`--dlc-characters-only` runs it alone, `--dlc-only` runs 5d, 5e, 5f). The tool writes `assets/json/dlc_characters.json` (full file list, decoded `player_<name>.def`, English text, sprite and anim-table results), adds the baked sprite sets to `godot/assets/players/` (+ `index.json`), the Simon / Fuma weapon sprites to `godot/assets/fx/weapon/wp/` (+ its `index.json`), the menu portraits to `godot/assets/ui/menu/` and the six anim-id tables to `godot/assets/players/animmap.json` under the character name (`Julius`, `Maria`, `Richter`, `Yoko`, `Simon`, `Fuma`). Output is git-ignored; `tools/assets.sha256` was not updated (V runs `--update-manifest`). No code (`re/xe_decompiled.c`, Ghidra) was opened for this task: everything below is read from package data, plus DLL image strings.

## Summary (CONFIRMED from the package files unless tagged)
| Character | Pkg | char id | Own sprite set (OPD, palette, CSR sheets) | Frames / anims | DLL | Shot DLLs | Base sprite sets named by the DLL | `player_*.def` |
|---|---|---|---|---|---|---|---|---|
| Julius Belmont | 11 | 4 | `juli` (`julius/p_juli.opd`, `c_juli.col`, 34 CSR) | 244 / 49 | `dllJulius.dll` | none | `data/opd/weapon/wp/p_wpa9.opd` (base set, `fx/weapon/wp/wpa9`) | 168 B |
| Maria Renard | 12 | 9 | `2p_0` (`maria/P_2P_0.OPD`, `C_2PLAY.COL`, 8 CSR) | 124 / 47 | `dllMaria.dll` | none | none | 160 B |
| Richter Belmont | 13 | 5 | `0s_ric` (`ric/P_0S_RIC.OPD`, `c_0s_ric.col`, 29 CSR) | 251 / 62 | `dllRichter.dll` | none | `data/opd/weapon/wp/p_wp74.opd` (base set, `fx/weapon/wp/wp74`) | 168 B |
| Yoko Belnades | 14 | 8 | `yoko` (`yoko/p_yoko.opd`, `c_yoko.col`, 12 CSR) | 160 / 40 | `dllYoko.dll` | none | none | 156 B |
| Simon Belmont (8-bit) | 15 | 10 | `simon` (`simon/p_simon.opd`, `c_simon.col`, 2 CSR) + weapon sets `wpaa`, `wpab`, `wpac` | 40 / 28 (+ 6/2, 6/2, 24/2) | `dllSimon.dll` | `dllshotFCvkshot.dll` (loads `p_simon.opd`) | none | 164 B |
| Getsu Fuma | 16 | 11 | `fuma` (`fuma/p_fuma.opd`, `c_fuma.col`, 2 CSR) + weapon set `wpad` | 69 / 35 (+ 15/3) | `dllFuma.dll` | `dllshotFCmdaiko`, `FCgshuriken`, `FChadouken`, `FCcurseexpl` (each loads `p_fuma.opd`) | none | 156 B (it exists: `player_fuma.def`) |

- **Every character has its own new sprite set**; none is built on Jonathan's `tpm` set. Julius and Richter reuse only base weapon-effect sets (`wpa9` = 123 frames, 9 whip anims named `muchi ...`; `wp74` = 13 frames, no anims), which the base extraction already baked. Their DLLs name those two OPD paths as strings (INFERRED role: the whip; the weapon-sprite owner was not traced).
- All six OPDs bake without issues (`players/index.json` `issues` unchanged); the palettes are the OPD's own. The Richter folder also contains an unreferenced `c_yoko.col` (leftover; the OPD uses `c_0s_ric.col`). Richter ships 29 of the CSR names `s0_ri_00..19` + `SO_RI_1A..1F` (`s0_ri_0b`, `17`, `18` absent), Julius 34 of `f_juli00..22` (`f_juli1e` absent); the bake reports no missing sheet, so those indexes are unused. The anim names baked into `object.json` are Shift-JIS romaji / mojibake as for the base sets (Julius `muchi`, Richter `MUCHI`, `KICK`, `COMMAND0..5`, Maria `SHOT`, `SING`, Yoko mostly unreadable).
- **Anim-id tables** (DLL anim id -> OPD anim index; 268 entries `{u32 anim (255 none), u32 mode}`, same layout as the base DLLs, CHARACTERS.md "Anim id map"): found by scanning each DLL image for the unique 268-entry run that starts `{0,0},{255,0},{x,2}` with every value below the OPD anim count (Jonathan's table starts the same way, so the rule is validated there). One unique hit per DLL: Julius `0x832d22b8` (69 ids used), Maria `0x83482180` (73), Richter `0x83362240` (75), Yoko `0x833f21b0` (84), Simon `0x835a1dd0` (52), Fuma `0x83631d90` (53). Addresses are the DLLs' own load addresses (DLC DLLs are unpatched). Whether each id means the same as in the base DLLs (id 0 idle, ...) is INFERRED from the shared head; verify when a state is wired. The shot DLLs' tables were not looked for.
- Not done: nothing failed to extract. Voice banks `VX_*` / `VXJ_*` (English / Japanese XACT; cue names in the `.xsb`: Julius `VX_JUL_CHAT_01..09`, `FINISH1/2`, `REVIV_FROM/TO`, `START_WAZA`, `ANSWER_WAZA` and one cue per other character; Simon `VX_CIM_ATK` / `VX_CIM_DAM` x 7 variants) are extracted but not converted to audio (roadmap M2/21), except Yoko's `VX_YOKO`, Maria's `VX_MARIA`, Simon's `VX_CIMON` and Richter's `VX_RICHTER` (rebuild step 5f, 2026-11-01; Simon's DLL names only `VX_CIM_DAM`, characters/simon.md 9; Richter's table is the full ATK / DAM / OUT pattern `VX_RIC_*`, characters/richter.md 9). The two music packs are separate (DLC.md).

## Base record (`data/player/player_<name>.def`)
Same layout as one record of `player_default.def` (DATA_TABLES.md 4), with the file header `u32 count = 1` and the record at byte 4. CONFIRMED by layout identity with the base file (name and model strings at +0x68 / +0x78 land on the right text, mask `0x4ffc` as Jonathan / Charlotte, ids resolve to sensible items); the copier code was not re-read for the DLC files. Decoded by `decodeDef` in `tools/dlc_characters.mjs`. Stat labels INT / CON / MND / LCK as in COMBAT.md (INFERRED there).

| | Julius | Maria | Richter | Yoko | Simon | Fuma |
|---|---|---|---|---|---|---|
| character id (rec +0x00) | 4 | 9 | 5 | 8 | 10 | 11 |
| text refs (+0x04 / +0x08 / +0x0c) | package text cats 0, 1, 2 | same | same | same | package text cats 6, 7, 8 | same |
| +0x10 s32 / +0x14..0x1a 4 x u16 (meaning open) | 1 / 0, 25, 242, 33 | -22 / 0, 38, 123, 1 | -24 / 0, 38, 243, 30 | 1 / 0, 22, 156, 1 | 1 / 0, 0, 31, 1 | 1 / 1, 0, 52, 2 |
| Max HP / MP | 300 / 100 | 300 / 100 | 300 / 100 | 300 / 100 | 300 / 100 | 300 / 100 |
| STR / INT / CON / MND / LCK | 7 / 7 / 4 / 4 / 5 | 5 / 6 / 2 / 6 / 8 | 8 / 5 / 5 / 5 / 4 | 4 / 8 / 4 / 6 / 5 | 7 / 7 / 5 / 4 / 4 | 7 / 7 / 4 / 5 / 4 |
| Slot-enable mask (+0x28) | 0x4ffc | 0x4ffc | 0x4ffc | 0x4ffc | 0x4ffc | 0x4ffc |
| Slot 0 weapon | 174 = weapon 123 Vampire Killer (base) | 128 = weapon 77 Doves (base) | 174 Vampire Killer | 164 = weapon 113 Belnades Staff (base) | 194 = weapon 143 Vampire Killer (DLC row) | 195 = weapon 144 Pulse Blade (DLC row) |
| Slot 3 body | 712 Cloth Tunic | 747 Casual Clothes | 712 Cloth Tunic | 747 Casual Clothes | 714 Leather Plate | 728 = guard 177 Samurai Plate (base) |
| Slots 8 / 9 / 10 / 11 | 8: 1551 Knife | 8: 2215 Hymn, 9: 2212 Zhu Que, 10: 2211 Qing Long, 11: 2213 Bai Hu | 8: 1551 Knife | 8: 2161 Holy Flames, 9: 2163 Holy Lightning, 10: 2161 Holy Flames, 11: 2162 Blue Splash | 8: 1556 Bible, 9: 1552 Axe, 10: 1554 Cross, 11: 1553 Holy Water | 8: 1568 War Drum, 9: 1570 Throwing Star, 10: 1568 War Drum, 11: 1569 Hexplosives |
| Slot 12 (RB) | 8323 = personal skill 2 | 2214 Xuan Wu | 2223 = martial art 2 Spin Kick | - | - | - |
| Name / model | `Julius` / `julius/p_juli` | `Maria` / `maria/p_2p_0` | `Richter` / `ric/p_0s_ric` | `Yoko` / `yoko/p_yoko` | `Simon` / `simon/p_simon` | `Fuma` / `fuma/p_fuma` |
| kind (+0x88) / count n (+0x89) | 2 / 6 | 2 / 4 | 2 / 6 | 2 / 3 | 2 / 5 | 2 / 3 |
| id list (+0x8c, n x u32) | 1551..1556: Knife, Axe, Holy Water, Cross, Ricochet Rock, Bible | 2211, 2212, 2213, 2215: Qing Long, Zhu Que, Bai Hu, Hymn | 1551..1556 (as Julius) | 2161..2163: Holy Flames, Blue Splash, Holy Lightning | 1551, 1552, 1553, 1554, 1556: Knife, Axe, Holy Water, Cross, Bible | 1568..1570: War Drum, Hexplosives, Throwing Star |

Notes:
- Names come from the item catalogue (`ItemCatalog` ids, DLC rows included). **Kinds 10 and 11 (ids 2161..2210, 2211..2220) are INFERRED to be `spiritset` and `beast4set`**: the base tables have 3 and 5 rows and Yoko's / Maria's lists index exactly those. Maria's list omits Xuan Wu (2214) although it is in her RB slot.
- Julius's personal skill: the base `personalskillset.dat` (3 rows `{o00, o02, o04, o06, o08, o0a}`) already holds the row he needs: row 2 = `{0, 231, 0, 0, 0, 0}`, against row 0 (Alucard) `o02 211, o08 15` and row 1 (Charlotte) `o02 178, o08 10`. `o08` = MP cost (INFERRED, CHARACTERS.md), so Julius's skill would cost 0 MP. The base data holds a Julius slot before the DLC.
- Richter's RB slot holds a martial art (like Jonathan's Guard); Julius's a personal skill (like Alucard / Charlotte); Maria's and Yoko's slots 8..11 are pre-filled with their beasts / spirits.
- Julius's and Richter's start loadout equals Jonathan's (Vampire Killer, Cloth Tunic, Knife) except for the RB slot. Simon starts with the DLC Vampire Killer (weapon row 143) and four of his five listed subweapons.
- Text (`textresNN_en.txrc`, `tools/decode_text.mjs`): Julius "Julius Belmont", bio ("The only man to completely destroy Dracula. He can lash his whip in all directions; just hold down the attack button and use the directional pad. Julius's whip can also be used to latch onto and hang from magnets; just keep the button held down."), "Julius". Maria: bio = magical experiments, commands the Four Sacred Beasts of Chinese lore. Richter: brute force approach, a wide variety of Martial Arts. Yoko: fire, ice and lightning magic. Simon and Fuma packs hold more categories: cats 0 / 1 = the DLC weapon name and description ("Vampire Killer", "Pulse Blade"), cats 6 / 7 / 8 = name, bio, short name; Fuma's cats 13 / 14 = four sub-weapon names and descriptions: War Drum "Attack with sound waves.", Hexplosives "Launch explosives along the ground.", Throwing Star "Attack enemies from afar.", **Demon Top** "Spin and bash into enemies." The item table `subweaponset_dlc16.dat` has only three rows, so Demon Top has no item row (open). Text ref format INFERRED from the values: Julius .. Yoko `(package * 1024 + local cat) << 16 | index` (`0x2c00` = 11 * 1024), Simon / Fuma use the base cats 6 / 7 / 8 inside their package text (`0x3c06` = 15 * 1024 + 6).
- `credit11_def.dat` (Julius only, 396 B): `ffffffff, 0x5dc0 (24000), 0x42c80000 (100.0f)`, then three 128-byte strings `Japanese Cast`, `Tetsu Inada`, `` (a credits page entry; Julius's Japanese voice actor, roles INFERRED from the strings).
- Weapon rows: Julius, Richter, Maria and Yoko use base rows only. Simon's `weaponset_dlc15` row 143 + `weaponskillset_dlc15` (1 row) and Fuma's `weaponset_dlc16` row 144 + `subweaponset_dlc16` rows 17..19 are already in the item tables (DLC.md, DLC_TABLES.md). Both new weapon rows have model fields `o00` / `o02` = 0, as the base Vampire Killer: the weapon-sprite link goes through the DLL, not the record.

## Weapon / shot sprites
| Set | Folder (`godot/assets/fx/weapon/`) | Frames | Anims (as baked) | Owner (INFERRED from the pack) |
|---|---|---|---|---|
| `wpaa` | `wp/wpaa` | 6 | `attack`, `attack  down` | Simon, Vampire Killer whip level 0 (leather; CONFIRMED, characters/simon.md 2) |
| `wpab` | `wp/wpab` | 6 | `attack 2`, `attack 2  down` | Simon, whip level 1 (short chain) |
| `wpac` | `wp/wpac` | 24 | `attack 3`, `attack 3  down` | Simon, whip level 2 (long flashing chain) |
| `wpad` | `wp/wpad` | 15 | `attack`, `attack  jump`, `attack  down` | Fuma's Pulse Blade swings |
| `wpa9` (base) | `wp/wpa9` | 123 | 9 `muchi ...` whip anims | named by `dllJulius.dll` |
| `wp74` (base) | `wp/wp74` | 13 | none | named by `dllRichter.dll` |

Simon's and Fuma's player sets are small (40 and 69 frames, 28 and 35 anims, against 244 / 251 for Julius / Richter). Fuma's four shot DLLs (`mdaiko` = War Drum, `gshuriken` = Throwing Star, `curseexpl` = Hexplosives, `hadouken` = no matching item row; names INFERRED from file names and item text) all load `p_fuma.opd`, so the projectiles are drawn from the player's own set; Simon's `vkshot` loads `p_simon.opd`.

## Menu art
`chara_SELnn`, `ui_charann`, `ui_facenn`, `g_facenn` with nn = character id - 1 (HUD.md): Julius 03, Richter 04, Yoko 07, Maria 08, Simon 09, Fuma 10 (base 00 Soma, 01 Alucard, 02 Jonathan, 05 Shanoa, 06 Charlotte). Converted to `godot/assets/ui/menu/*.png` by the tool; the HUD and Grimoire already build these names from the character id.

## Files per package
Grouped rows: consecutive CSR sheets of the same size are one row (`first .. last`; names may skip an index, the full list is in `assets/json/dlc_characters.json`). Types: OPD / CSR / COL = SPRITES.md, DDS = ARGB texture (`dds2png.mjs`), XSB / XWB = XACT (AUDIO.md), TXRC = text (`decode_text.mjs`), DLL = XEX player / shot module. The `data/dll/shot/` and `data/item/` files of Fuma and Simon are listed in their tables.

### Julius: package 11 (54 files, 7521698 bytes)

| Path | Files | Size each (B) | Type |
|---|---|---|---|
| `000info/package11.dat` | 1 | 13 | data table |
| `data/credit/credit11_def.dat` | 1 | 396 | credits page record (name list) |
| `data/menu/chara_SEL03.dds` | 1 | 2523264 | DDS menu texture |
| `data/menu/g_face03.dds` | 1 | 83072 | DDS menu texture |
| `data/menu/ui_chara03.dds` | 1 | 2523264 | DDS menu texture |
| `data/menu/ui_face03.dds` | 1 | 307328 | DDS menu texture |
| `data/opd/player/julius/c_juli.col` | 1 | 16416 | COL palette |
| `data/opd/player/julius/f_juli00.csr` .. `f_juli22.csr` | 34 | 8752 | CSR sprite sheet 128x128 (SPRITES.md) |
| `data/opd/player/julius/p_juli.opd` | 1 | 29346 | OPD sprite object set (SPRITES.md) |
| `data/player/dllJulius.dll` | 1 | 196608 | XEX player/shot DLL (PowerPC) |
| `data/player/player_julius.def` | 1 | 168 | character base record (DATA_TABLES.md 4) |
| `data/sound/VX_JULIUS.xsb` | 1 | 22671 | XACT sound bank (cue names) |
| `data/sound/VX_JULIUS.xwb` | 1 | 911360 | XACT wave bank (XMA) |
| `data/sound/VXJ_JULIUS.xsb` | 1 | 26208 | XACT sound bank (cue names) |
| `data/sound/VXJ_JULIUS.xwb` | 1 | 581632 | XACT wave bank (XMA) |
| `data/text/textres11_de.txrc` | 1 | 416 | TXRC text (per language) |
| `data/text/textres11_en.txrc` | 1 | 368 | TXRC text (per language) |
| `data/text/textres11_es.txrc` | 1 | 400 | TXRC text (per language) |
| `data/text/textres11_fr.txrc` | 1 | 384 | TXRC text (per language) |
| `data/text/textres11_it.txrc` | 1 | 416 | TXRC text (per language) |
| `data/text/textres11_ja.txrc` | 1 | 400 | TXRC text (per language) |

### Maria: package 12 (27 files, 7388827 bytes)

| Path | Files | Size each (B) | Type |
|---|---|---|---|
| `000info/package12.dat` | 1 | 13 | data table |
| `data/menu/chara_SEL08.dds` | 1 | 2523264 | DDS menu texture |
| `data/menu/g_face08.dds` | 1 | 83072 | DDS menu texture |
| `data/menu/ui_chara08.dds` | 1 | 2523264 | DDS menu texture |
| `data/menu/ui_face08.dds` | 1 | 307328 | DDS menu texture |
| `data/opd/player/maria/C_2PLAY.COL` | 1 | 16416 | COL palette |
| `data/opd/player/maria/F_2P_0.CSR` .. `F_2P_7.csr` | 8 | 8752 | CSR sprite sheet 128x128 (SPRITES.md) |
| `data/opd/player/maria/P_2P_0.OPD` | 1 | 20839 | OPD sprite object set (SPRITES.md) |
| `data/player/dllMaria.dll` | 1 | 196608 | XEX player/shot DLL (PowerPC) |
| `data/player/player_maria.def` | 1 | 160 | character base record (DATA_TABLES.md 4) |
| `data/sound/VX_MARIA.xsb` | 1 | 27292 | XACT sound bank (cue names) |
| `data/sound/VX_MARIA.xwb` | 1 | 966656 | XACT wave bank (XMA) |
| `data/sound/VXJ_MARIA.xsb` | 1 | 27787 | XACT sound bank (cue names) |
| `data/sound/VXJ_MARIA.xwb` | 1 | 624640 | XACT wave bank (XMA) |
| `data/text/textres12_de.txrc` | 1 | 240 | TXRC text (per language) |
| `data/text/textres12_en.txrc` | 1 | 240 | TXRC text (per language) |
| `data/text/textres12_es.txrc` | 1 | 272 | TXRC text (per language) |
| `data/text/textres12_fr.txrc` | 1 | 256 | TXRC text (per language) |
| `data/text/textres12_it.txrc` | 1 | 272 | TXRC text (per language) |
| `data/text/textres12_ja.txrc` | 1 | 192 | TXRC text (per language) |

### Richter: package 13 (49 files, 7461358 bytes)

| Path | Files | Size each (B) | Type |
|---|---|---|---|
| `000info/package13.dat` | 1 | 13 | data table |
| `data/menu/chara_SEL04.dds` | 1 | 2523264 | DDS menu texture |
| `data/menu/g_face04.dds` | 1 | 83072 | DDS menu texture |
| `data/menu/ui_chara04.dds` | 1 | 2523264 | DDS menu texture |
| `data/menu/ui_face04.dds` | 1 | 307328 | DDS menu texture |
| `data/opd/player/ric/c_0s_ric.col` | 1 | 16416 | COL palette |
| `data/opd/player/ric/c_yoko.col` | 1 | 16416 | COL palette |
| `data/opd/player/ric/P_0S_RIC.OPD` | 1 | 32789 | OPD sprite object set (SPRITES.md) |
| `data/opd/player/ric/s0_ri_00.csr` .. `SO_RI_1F.csr` | 29 | 8752 | CSR sprite sheet 128x128 (SPRITES.md) |
| `data/player/dllRichter.dll` | 1 | 196608 | XEX player/shot DLL (PowerPC) |
| `data/player/player_richter.def` | 1 | 168 | character base record (DATA_TABLES.md 4) |
| `data/sound/VX_RICHTER.xsb` | 1 | 24959 | XACT sound bank (cue names) |
| `data/sound/VX_RICHTER.xwb` | 1 | 833536 | XACT wave bank (XMA) |
| `data/sound/VXJ_RICHTER.xsb` | 1 | 19301 | XACT sound bank (cue names) |
| `data/sound/VXJ_RICHTER.xwb` | 1 | 628736 | XACT wave bank (XMA) |
| `data/text/textres13_de.txrc` | 1 | 272 | TXRC text (per language) |
| `data/text/textres13_en.txrc` | 1 | 272 | TXRC text (per language) |
| `data/text/textres13_es.txrc` | 1 | 304 | TXRC text (per language) |
| `data/text/textres13_fr.txrc` | 1 | 272 | TXRC text (per language) |
| `data/text/textres13_it.txrc` | 1 | 272 | TXRC text (per language) |
| `data/text/textres13_ja.txrc` | 1 | 288 | TXRC text (per language) |

### Yoko: package 14 (31 files, 7257703 bytes)

| Path | Files | Size each (B) | Type |
|---|---|---|---|
| `000info/package14.dat` | 1 | 13 | data table |
| `data/menu/chara_SEL07.dds` | 1 | 2523264 | DDS menu texture |
| `data/menu/g_face07.dds` | 1 | 83072 | DDS menu texture |
| `data/menu/ui_chara07.dds` | 1 | 2523264 | DDS menu texture |
| `data/menu/ui_face07.dds` | 1 | 307328 | DDS menu texture |
| `data/opd/player/yoko/c_yoko.col` | 1 | 16416 | COL palette |
| `data/opd/player/yoko/f_yoko00.csr` .. `f_yoko0B.csr` | 12 | 8752 | CSR sprite sheet 128x128 (SPRITES.md) |
| `data/opd/player/yoko/p_yoko.opd` | 1 | 23346 | OPD sprite object set (SPRITES.md) |
| `data/player/dllYoko.dll` | 1 | 192512 | XEX player/shot DLL (PowerPC) |
| `data/player/player_yoko.def` | 1 | 156 | character base record (DATA_TABLES.md 4) |
| `data/sound/VX_YOKO.xsb` | 1 | 19844 | XACT sound bank (cue names) |
| `data/sound/VX_YOKO.xwb` | 1 | 940032 | XACT wave bank (XMA) |
| `data/sound/VXJ_YOKO.xsb` | 1 | 20312 | XACT sound bank (cue names) |
| `data/sound/VXJ_YOKO.xwb` | 1 | 501760 | XACT wave bank (XMA) |
| `data/text/textres14_de.txrc` | 1 | 208 | TXRC text (per language) |
| `data/text/textres14_en.txrc` | 1 | 224 | TXRC text (per language) |
| `data/text/textres14_es.txrc` | 1 | 240 | TXRC text (per language) |
| `data/text/textres14_fr.txrc` | 1 | 224 | TXRC text (per language) |
| `data/text/textres14_it.txrc` | 1 | 224 | TXRC text (per language) |
| `data/text/textres14_ja.txrc` | 1 | 240 | TXRC text (per language) |

### Simon: package 15 (33 files, 5951455 bytes)

| Path | Files | Size each (B) | Type |
|---|---|---|---|
| `000info/package15.dat` | 1 | 13 | data table |
| `data/dll/shot/dllshotFCvkshot.dll` | 1 | 180224 | XEX player/shot DLL (PowerPC) |
| `data/item/weaponset_dlc15.dat` | 1 | 170 | data table |
| `data/item/weaponskillset_dlc15.dat` | 1 | 74 | data table |
| `data/menu/chara_SEL09.dds` | 1 | 2523264 | DDS menu texture |
| `data/menu/g_face09.dds` | 1 | 83072 | DDS menu texture |
| `data/menu/ui_chara09.dds` | 1 | 2523264 | DDS menu texture |
| `data/menu/ui_face09.dds` | 1 | 307328 | DDS menu texture |
| `data/opd/player/simon/c_simon.col` | 1 | 16416 | COL palette |
| `data/opd/player/simon/f_simon00.csr` .. `f_simon01.csr` | 2 | 8752 | CSR sprite sheet 128x128 (SPRITES.md) |
| `data/opd/player/simon/p_simon.opd` | 1 | 5658 | OPD sprite object set (SPRITES.md) |
| `data/opd/weapon/wp/c_wpaa.col` | 1 | 16416 | COL palette |
| `data/opd/weapon/wp/c_wpab.col` | 1 | 16416 | COL palette |
| `data/opd/weapon/wp/c_wpac.col` | 1 | 16416 | COL palette |
| `data/opd/weapon/wp/f_wpaa.csr` .. `f_wpac.csr` | 3 | 8752 | CSR sprite sheet 128x128 (SPRITES.md) |
| `data/opd/weapon/wp/p_wpaa.opd` | 1 | 1232 | OPD sprite object set (SPRITES.md) |
| `data/opd/weapon/wp/p_wpab.opd` | 1 | 1232 | OPD sprite object set (SPRITES.md) |
| `data/opd/weapon/wp/p_wpac.opd` | 1 | 3290 | OPD sprite object set (SPRITES.md) |
| `data/player/dllSimon.dll` | 1 | 192512 | XEX player/shot DLL (PowerPC) |
| `data/player/player_simon.def` | 1 | 164 | character base record (DATA_TABLES.md 4) |
| `data/sound/VX_CIMON.xsb` | 1 | 1044 | XACT sound bank (cue names) |
| `data/sound/VX_CIMON.xwb` | 1 | 8192 | XACT wave bank (XMA) |
| `data/sound/VXJ_CIMON.xsb` | 1 | 1058 | XACT sound bank (cue names) |
| `data/sound/VXJ_CIMON.xwb` | 1 | 8192 | XACT wave bank (XMA) |
| `data/text/textres15_de.txrc` | 1 | 336 | TXRC text (per language) |
| `data/text/textres15_en.txrc` | 1 | 320 | TXRC text (per language) |
| `data/text/textres15_es.txrc` | 1 | 352 | TXRC text (per language) |
| `data/text/textres15_fr.txrc` | 1 | 336 | TXRC text (per language) |
| `data/text/textres15_it.txrc` | 1 | 352 | TXRC text (per language) |
| `data/text/textres15_ja.txrc` | 1 | 352 | TXRC text (per language) |

### Fuma: package 16 (26 files, 6428608 bytes)

| Path | Files | Size each (B) | Type |
|---|---|---|---|
| `000info/package16.dat` | 1 | 13 | data table |
| `data/dll/shot/dllshotFCcurseexpl.dll` | 1 | 184320 | XEX player/shot DLL (PowerPC) |
| `data/dll/shot/dllshotFCgshuriken.dll` | 1 | 180224 | XEX player/shot DLL (PowerPC) |
| `data/dll/shot/dllshotFChadouken.dll` | 1 | 180224 | XEX player/shot DLL (PowerPC) |
| `data/dll/shot/dllshotFCmdaiko.dll` | 1 | 180224 | XEX player/shot DLL (PowerPC) |
| `data/item/subweaponset_dlc16.dat` | 1 | 230 | data table |
| `data/item/weaponset_dlc16.dat` | 1 | 170 | data table |
| `data/menu/chara_SEL10.dds` | 1 | 2523264 | DDS menu texture |
| `data/menu/g_face10.dds` | 1 | 83072 | DDS menu texture |
| `data/menu/ui_chara10.dds` | 1 | 2523264 | DDS menu texture |
| `data/menu/ui_face10.dds` | 1 | 307328 | DDS menu texture |
| `data/opd/player/fuma/c_fuma.col` | 1 | 16416 | COL palette |
| `data/opd/player/fuma/f_fuma00.csr` .. `f_fuma01.csr` | 2 | 8752 | CSR sprite sheet 128x128 (SPRITES.md) |
| `data/opd/player/fuma/p_fuma.opd` | 1 | 8960 | OPD sprite object set (SPRITES.md) |
| `data/opd/weapon/wp/c_wpad.col` | 1 | 16416 | COL palette |
| `data/opd/weapon/wp/f_wpad.csr` | 1 | 8752 | CSR sprite sheet 128x128 (SPRITES.md) |
| `data/opd/weapon/wp/p_wpad.opd` | 1 | 2151 | OPD sprite object set (SPRITES.md) |
| `data/player/dllFuma.dll` | 1 | 192512 | XEX player/shot DLL (PowerPC) |
| `data/player/player_fuma.def` | 1 | 156 | character base record (DATA_TABLES.md 4) |
| `data/text/textres16_de.txrc` | 1 | 576 | TXRC text (per language) |
| `data/text/textres16_en.txrc` | 1 | 544 | TXRC text (per language) |
| `data/text/textres16_es.txrc` | 1 | 576 | TXRC text (per language) |
| `data/text/textres16_fr.txrc` | 1 | 576 | TXRC text (per language) |
| `data/text/textres16_it.txrc` | 1 | 576 | TXRC text (per language) |
| `data/text/textres16_ja.txrc` | 1 | 560 | TXRC text (per language) |

