# Stage objects (gimmicks), UI, title, fonts, stage extras -> Godot

Built by `tools/ui2godot.mjs` (rebuild step 5b; stage extras in step 5). All output is under `godot/assets/` (git-ignored, regenerated, in `tools/assets.sha256`). Sprite objects are baked exactly like Soma/enemies (SPRITES.md): `object.json` + `frames/NNN.png` indexed (R/G = palette-bank entry) + `palette.png`, rendered with `godot/formats/palette_sprite.gdshader` / `OpdLoader`. Plain DDS -> RGBA PNG (`dds2png`, mip 0).

## Layout
| Output | Source | Notes |
|---|---|---|
| `gimmicks/<dir>/...` | `data/gimmick/<dir>` | OPD objects (indexed) + DDS textures, same relative layout. A folder with several OPDs gets one subdir per OPD (`gear0/p_gear0`, `bbrock/...`, `candle/dest00..36`, `gearobj`, `sluice` ...). 42 top-level dirs |
| `gimmicks_arc/<arc>/` | `arc/cell0_0x, cell1_0x, viscera, sp00, wpicture` | DDS from the gimmick arcs (cell/viscera/sp00/wpicture textures; `.model`/`.grp2it` meshes not converted) |
| `ui/menu/*.png` | `data/menu/*.dds` | 200+ menu textures: credits pages, character select (`chara_SEL*`, `g_face*`, `ui_face*`, `ui_chara*`), map frames (`map1_l/r`, `map2_l/r`), `ui_hpgage*`, `membergauge*`, `controller*`, `book*`, `shop*`, `result*`, `rank*`, `ascii16/32`, `title_m_*` ... |
| `ui/opd_menu/<opd>/` | `data/opd/menu` | OPD objects: `p_ui_menu0`, `p_ui_equip0`, `p_ui_bloody`, `p_ui_select0`, `p_p_start`, `p_pen2`, `ui_card00/01`, `ui_flag00`, `ui_guid00`, `ui_obj00`... (several `.col` palettes: `c_ui_*`, `c_pen2`, `ui_*`) |
| `ui/title/<opd>/` | `data/opd/title` | `p_presstart0` ("press start") |
| `ui/arc/<arc>/` | `arc/title_base, title_logo_e/j, seq_logo` | title wall, castle logos, copyright, ESRB, 1080p logo |
| `ui/fonts/<name>.fnt/.png` | `arc/font.arc` (.kbf + .dds) | BMFont text format, see below |
| `stageNN*/stageNN_MM_far.png`, `mapNN_MM.png` | `data/stage/*_far.dds`, `map*.dds` | far parallax and map screen of the 6 base stages (00_02 has no far layer) |
| item icons | `gimmicks/icon/icon00_{armor,item,sub,weapon}.png` | icon atlases (TU versions); cell layout not decoded |

## Class -> gimmick folder (set.dat classes)
From STAGES.md (INFERRED from the .rdata path strings next to each class vtable): attackBreakWall cemet00+bwall, balance libra, bell, bossDoor shutter, candle, chandelier chand, cloud, eraseWall ewall, firePillar fire00, footBreakFloor bbrock, footSwitch/switch switch, gearobj, gear0, ironMaiden ironma, light wpicture00, lightningWeather thunder, menuSwitch menu00, moveFloor movef00, ceilingEgypt/Guillotine/Pocky needleCeil (houtyo00, tenjo, toge), furiko, guillotine gilotine, PushBox box00, rotateNeedle rotatd, shutterV/H shutter, treasureBox coffer, turnFloor yuka0, warpMirror wmirror00, drawBridge bridge, elevator elev0, fafniFloor gyuka0, sluice, sluiceWater ahiru, piano, hammer, clockHand clockhand00, SearchLight search00. `opdObject` points at `opdobj`, which does not exist in `data/gimmick` (it loads an OPD named per object).
Folders with no class found: `bijou0`, `cell0`, `icon` (item icons, used by menus/HUD), `laaob`, `maobj0`, `paobj` (names suggest boss/area objects; the `laaob`/`maobj0`/`paobj` classes are probably the 49 unmapped set.dat classes).

## Gaps / not converted
- Palette selection for gimmicks follows the CSR cell tables like enemies; runtime recolours (if any) unknown.
- `p_ui_select0` references `f_ui_select01.csr`, absent from the package: those parts are skipped (1 warning in the build).
- `.model`/`.grp2it` meshes (sp00, wpicture: 3D light/picture objects), `.gsp` shaders, `.uvb` not converted. DDS `*_nrm` normal maps are converted as plain RGBA (not meaningful as colour).
- UI layout/animation logic (which frame/anim is which menu element) and the icon atlas cell tables are not decoded.
- 2 CSR 3-page sheets (`candle/dest03/11`): only page 0's cell table applied (SPRITES.md).

## .kbf bitmap font metrics (VERIFIED by rendering text with the result)
Big-endian. One `.kbf` per font plus `<name>.0.dds` atlas (DXT1, white glyphs on black, no alpha; R = coverage).
```
0x00  "kbf\0" "00"           magic/version
0x0c  u8 lineMetric  u8 pitchX  u8 ?  u8 lineH = pitchY   (mlscv 43,43,43,38; heiseigothic 25,25,25,26; garricob 29,26,26,26; convsym 27,52,52,28; arrab 38,38,38,32)
      byte 0x0c = the text engine's line metric (font class vtable 0x821f6ff0: vt+0x14 0x82632f80 returns it, vt+0x18 byte 0x0d; CONFIRMED 2026-12-04)
0x10  u8 ascent? u8 descent? u8 ? u8 0     (mlscv 17,17,9; arrab 15,15,8; heiseigothic 10,11,4): font vt+0x1c / +0x20 / +0x24 return bytes 0x10 / 0x11 / 0x12; 0x10 + 0x11 is the row lift of 0x82371880 (names INFERRED)
0x14  u32 glyphCount
0x18  u32 end of glyph table (=0x20 + 16*count)
0x1c  u32 ? (table end rounded up / data size)
0x20  glyph[count], 16 bytes each:
        u32 codepoint (Unicode, e.g. 0xffe5)
        u16 0
        u8  w, u8 h       glyph size in pixels
        s8  xoffset       left bearing (negative allowed)
        u8  yoffset       pixels from line top to glyph top (baseline = yoffset+h of capitals)
        u8  xadvance
        5 bytes 0
after the table: a short name table ("mlscv.0") naming the atlas texture
```
Atlas: glyphs sit on a regular grid, **index in the table** = cell: `cols = floor(texW / pitchX)`, cell `(i % cols, i / cols)`, pitch = byte 0x0d across x byte 0x0f (line height) down (VERIFIED 2026-10-24 by rendering every font: byte 0x0e scrambles mlscv/arrab and shifts heiseigothic/kakougothic rows, e.g. katakana A came out as small a; garricob has 0x0e = 0x0f so it looked right; byte 0x0c gave scrambled glyphs), glyph pixels start 1 px inside the cell: rect = `(col*pitchX+1, row*pitchY+1, w, h)`. Fonts (arc `font.arc`): `heiseigothic_l` (37x38 cells, 4096x4096 atlas), `heiseigothic` / `kakougothic` (25x26, 2048x3072; ~7484 glyphs, full Japanese + Latin), `mlscv` (43x38, Latin, serif, title/menus), `arrab` (38), `garricob` (29x26), `convsym` (27x52, symbols/buttons). Which font is used where: not traced (default `heiseigothic` for body text is a guess).
Font table (exe `0x828f56fc`, ids = the arc name prefixes): 0 heiseigothic_l, 1 heiseigothic, 2 kakougothic, 3 mlscv, 4 arrab, 5 garricob, 6 convsym. Text calls pass a style 0..2; when the language (`0x82931b84`) is not Japanese, styles 0..2 become 3..5 (`0x82370628`, `0x82370b80`), so the English build draws style 0 in **mlscv** (menu lists, top-bar hints: the bold serif in the captures), 1 in arrab, 2 in garricob; 6 = convsym (button symbols). CONFIRMED (code); which screen element uses style 1 or 2 is not mapped.

`tools/ui2godot.mjs` writes BMFont text (`.fnt` + `.png`, white RGB, alpha = coverage; glyph rect = ink + 1 px of the empty cell border (avoids flat-clipped round bottoms when scaled); `lineHeight=cellH`, `base` = median bottom of A-Z) that Godot loads as a `FontFile` (verified with a text renderer: "Castlevania: Harmony 0123 jg", "Soma Cruz HP 100"). Kerning not present in the format.
