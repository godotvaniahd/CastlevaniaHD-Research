# Enemy and boss sprites (baked)

`node tools/enemies2godot.mjs <extracted data> <assets/json/EnemyParam_named.json> godot/assets/enemies` (rebuild step 4b) bakes every OPD under `data/opd/enemy/*` and `data/opd/boss/*` with `opd2godot.mjs` (indexed frames + `palette.png`, see SPRITES.md "Godot import"), writes `<asset>/enemy.json` (kind, folder, OPD, frame/anim counts, matched EnemyParam record incl. HP) and `enemies/index.json`.
- Asset id = lowercase OPD name without `p_` (`zombi`, `man00`, `brau00`, `doku`...); boss folders get the prefix `boss_` (`boss_last`, `boss_man00` collide with enemy ones otherwise). 67 assets, 681 animations.
- Stats join: EnemyParam row whose name equals the OPD or folder name (case-insensitive, `_` and trailing digits ignored; exact match first so `x1dr00`/`x1dr01` stay apart). HP = s32 `o04<<16|o06` (DATA_TABLES.md section 3). Brauner's side OPDs (`doku`, `noroi`, `okunoe`, `sekika`) share the `brau` row.
- No EnemyParam row (checked in-game name unknown): `arlau`, `man00` (enemy), `mum`, `yeti`, `boss_asyu`, `boss_man00`, `boss_region`, `boss_regionprot`, `boss_sgami00/01`. EnemyParam rows with no asset: `syoku` (name unknown, already noted).
- No anims in the OPD (joint/skeleton animated, `jnt2`): `final00`, `ent00`, `troop` play in `jnt_viewer.tscn` from `skeleton.json` (JNT2.md); `okunoe` has no jnt2 (open).
- Palettes: each `.col` is a 4096-entry bank; enemies mix several palettes per sprite (imp: body, wings, smoke). The runtime recolour choice (blue/red zombie etc.) is unknown, so the viewer's `P`/`O` shifts every pixel by one palette (16 entries) to look for variants; shifts past the used palettes show garbage/black. Real mapping needs code tracing.

## Viewer
`godot --path godot res://debug/enemy_viewer.tscn`: Left/Right asset, Up/Down animation, P/O palette offset, B hit boxes (OPD box rects, meaning unconfirmed), label with name and HP. `-- --selftest` loads all 67 assets headless (prints `67 assets, 681 anims, 0 failures`).

Behaviour (state machines, speeds, attacks, drops, respawn): ENEMY_AI.md.
