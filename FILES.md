# Source files

`game/base/` holds `Castlevania - Harmony of Despair (World) (XBLA).zip` (190 MB) = one STFS `LIVE` package (TitleID 58410A7A, type XBLA 0x000D0000, name "Castlevania HD"), 378 MB. Extraction: see EXTRACTION.md. Extracted tree is 2161 files / 353 MB (keep outside git).

## Package root
`default.xex` (XEX2, 3.4 MB), `ArcadeInfo.xml`, `nxeart` (nested LIVE package, avatar/art), icons/result PNGs (`x_*.png`, `32_/64_*.png`), `data/`.

## data/ layout and magics (by extension)
| Path / ext | Count | Magic / note |
|---|---|---|
| `data/arc/*.arc` | 27 | `19 75 11 20` archive, decoded in ARC_AND_TEXTURES.md |
| `*.csr` / `*.CSR` | 913 | sprite sheets (SPRITES.md) |
| `*.opd` / `*.OPD` | 330 | frames/anims (SPRITES.md) (`data/opd/<boss,enemy,player,skill,weapon,...>`) |
| `*.col` / `*.COL` | 315 | palette banks (SPRITES.md), not collision |
| `*.dds` | 375 | DDS, not tiled (ARC_AND_TEXTURES.md) |
| `*.uvb` | 13 | UV tables, no magic |
| `*.jnt2` | 10 | joint skeletons (JNT2.md) |
| `*.hit2` | 6 | `*HT*` stage hit data (`data/stage/stageXX_YY_hit.hit2`) |
| `*.txrc` | 6 | `TXRC` text resources per language (`data/text/textres_de.txrc`...) |
| `data/enemy/EnemyParam.dat` | 1 | `ENEM` enemy param table |
| `data/player/*set.dat`, `player_default.def` | ~17 | weapon/soul/glyph/skill set tables (gameplay data!) |
| `*.xwb` / `*.xsb` / `*.xgs` | 55/51/1 | XACT wave bank (magic `DNBW` = little-endian/reversed 'WBND'), sound bank, project |
| `data/player_dll/dll*.dll` | 6 | actually XEX2 modules (per-character code, e.g. dllAlucard) |

## Observations
- 2D sprites with `csr`/`opd` animation data. Characters implemented as separate XEX DLLs -> RE needed for exact moves.
- Stages: stage00_{00,01,02,05,07,08} bg/fg arcs + hit2.

## Tools
Actually used: own Node tools (tools/), Ghidra + XEXLoaderWV (GHIDRA.md), vgmstream-cli + ffmpeg (AUDIO.md).
