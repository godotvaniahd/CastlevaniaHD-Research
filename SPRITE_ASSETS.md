# Baked sprite assets: players, attacks, effects

Generic baker `node tools/bake_opd_tree.mjs <opd src dir> <out dir> [--flat] [--skip a,b]` runs `opd2godot.mjs` (indexed frames + `palette.png`, drawn by `godot/formats/palette_sprite.gdshader`, SPRITES.md "Godot import") on every OPD below a directory and writes `<out>/index.json` (`assets[{id, folder, path, opd, frames, anims, palette}]`, `issues[]`). Id = lowercase OPD name without `p_`. Rebuild step 4c; all output git-ignored and in `tools/assets.sha256`.

| Source `data/opd/` | Output | Assets | Anims |
|---|---|---|---|
| `player` (not soma) | `godot/assets/players/<id>/` | 8: `aru_00`, `axe_pl`, `skl_pl`, `rplay` (Shanoa), `tpf` (Charlotte), `tpfb`, `tpm` (Jonathan?), `wp75` | 370 |
| `weapon/<folder>` | `godot/assets/fx/weapon/<folder>/<id>/` | 123 | 420 |
| `skill/<folder>` | `godot/assets/fx/skill/<folder>/<id>/` | 40 | 105 |
| `glyph`, `common`, `surface` | `godot/assets/fx/<name>/...` | 1, 3, 4 | 4, 73, 23 |

Soma stays at `godot/assets/soma/` (step 4; the player tree skips him). Enemies: ENEMIES.md.

## Gaps (no anims, frames only)
`players/tpfb` (21 frames, probably Charlotte's partner sprite, animated by code), `fx/weapon/ar/arsw01`, `fx/skill/es/es06`, `fx/skill/mg/mg06`, `fx/skill/ram/ram0b`, `fx/skill/rbc/rbc08`, `fx/surface/ui_btn0`, `fx/surface/ui_win0` (listed in each `index.json` `issues`). No OPD failed to bake. Character names are from folder names; mapping to roster not verified. Palette variants per character (which `.col` bank offset is which costume) not yet traced; the viewer's `P`/`O` shifts palette like for enemies.
**Update 2026-11-19 (CONFIRMED):** `fx/weapon/ar/arsw01` needs no anim table: the exe draws it through the static-frame sprite wrapper (`0x82483918`, vtable `0x821e1330`), whose id is a **frame index** (Vorpal Blade frame 0, Heaven's Sword frame 5, held). Any OPD loaded through `0x82483918` is drawn this way, whether it has anims or not (FACTS "P_ARSW01").

## Viewer
`godot --path godot res://debug/enemy_viewer.tscn` now browses enemies + players + fx (label shows group/folder). `-- --selftest` loads every asset of all groups headless.
