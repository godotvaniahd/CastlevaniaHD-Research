# Save data: layout, save moments, Godot model

Exe 0.0.2.4 (`re/xe_decompiled.c`, PE `_scratch/rebuild/default.pe` for tables and vtables), 2026-10-23. Godot: `godot/save/save_data.gd` (class `SaveData`), test `godot/tests/save/save_data_test.gd`. Open work: roadmap M1/74.

## 1. The file
- Save object = singleton `0x82223348()` = `0x82933588` (S). The saved part is the **block B = S + 0x1018, 0x3b00 bytes** (ends at S + 0x4b18). CONFIRMED.
- Save job `0x8259cc08` (vtable `0x821f3fd8`, job type 2 of `0x8259e7b8`) creates the content `dchd_savedata` (display name "Save Data", needs 0x3b00 bytes free) and writes B to `save:\savedata.dat`. Load job `0x8259cf98` (type 3) reads the same 0x3b00 bytes back into B. Other job types: 1 storage device select (`0x8259c9d0`), 4 "does the save exist" (`0x8259d410`), 5..8 replays (`0x8259d5c8`, `0x8259da80`, `0x8259de38`, `0x8259e280`; files `replay` content, separate from the save). CONFIRMED (vtables read from the PE).
- Only one save per profile: the save and load jobs use one fixed content name and file path and take no slot parameter. CONFIRMED.
- `S+0x4b18` (the byte right after B) = 1 after a successful save or load ("save exists"); `0x823dbc00` asks "Create save data now?" (text 16/404) while it is 0. CONFIRMED.
- Trial build (`S+0x4b50` set) never saves: `0x823dbc00` / `0x823dbcc0` return at once. CONFIRMED.
- The original file is the raw block (no header seen in the write call). INFERRED; the content package around it (STFS) is not read here.

## 2. Block layout (offsets from B; save-object offset = B + 0x1018)
Init `0x82224608` (new save), copies `0x82477d00` / `0x82478148` / `0x82478540` (replay header record / swap / restore: they copy exactly these fields, which confirms the per-character strides).

| B offset | Size | Field | Per char? | Tag |
|---|---|---|---|---|
| 0x00 | 9 B | **Button map**, one byte per action (Attack 1, Attack 2, Personal Skill, Hunter Skills, Jump, Use item, Back-dash, Confirm action, Display phrases); value 0-8 = A, B, X, Y, LB, RB, LT, RT, Back (pad buttons 13, 14, 15, 16, 7, 8, 9, 10, 6); defaults `{2,3,5,1,0,6,4,7,8}` (`0x821d471c`). Controller Settings `0x823e6eb0`: pressing a button on a row assigns it and swaps with the row that had it (`0x823e7c60`); row 10 Defaults resets these 9 bytes | shared | CONFIRMED |
| 0x09 | 1 B | **Vibration**, 0 = Off at init; every rumble (`0x82444f20`) checks it; switching it on plays a test rumble | shared | CONFIRMED |
| 0x0c | 4 x u32 | Window colours, RGBA, the alpha byte is the transparency: selection frame, selection BG, display frame, display BG = `ffb300ff 0033ff99 0066ffff ffffffff` (`0x821d4764`; = the capture's 100/70/0, 0/20/100 at 60, 0/40/100, 100/100/100 at 100); Window Settings `0x823f5108` saves when one changed | shared | CONFIRMED |
| 0x1c | 3 B | Sound Settings Music, SFX, Voices volume 0-100, 100 each via `0x823df8a0` (table `0x821d4774`); Sound page `0x823f0158` rows 0-2 | shared | CONFIRMED |
| 0x1f | 1 B | Sound Settings "Play All SFX" toggle (row 3), 0 = Off | shared | CONFIRMED |
| 0x20 | 4 B + 1 B | Camera zoom slots 0-3 `{3, 0, 2, 0xff}` (3 Full Screen, 0 Actual Size, 2 3x, 0xff Off; 1 = 2x) and Transition Time at 0x24 = 3 (x 0.1 s) (CAMERA.md: menu `0x824244f0`, loader `0x82476de0`) | shared | CONFIRMED |
| 0x25 | 1 B | Show / hide member windows, default 1 (`0x82427ea0`, text 358; saved only when changed) | shared | CONFIRMED |
| 0x28 | 16 x 15 u32 | **Equipment**: global item id per character and slot, `B + 0x28 + (id-1)*0x3c + slot*4` (`0x82224948`; slots EQUIP_RULES.md 2) | per char | CONFIRMED |
| 0x3e8 | 0x208b B | **Item bytes** (= S+0x1400 + global id): high nibble = count or soul level, bit 0x1 = seen, bit 0x2 = owned once (FACTS) | shared | CONFIRMED |
| 0x2474 | u32 | **Gold** (= S+0x348c), clamp 99 999 999 | shared | CONFIRMED |
| 0x2478 | 16 x u32 | Play time, whole seconds, added as the stage clock passes them (`0x825950b0`), clamp 3 599 999 | per char | CONFIRMED |
| 0x24b8 | 16 x u32 | Kills: +1 (`0x82224ae8`, from the enemy death paths `0x82248d48`), clamp 999 999; total of all 16 >= 10 000 -> achievement 0xb | per char | CONFIRMED |
| 0x24f8 | 16 x u32 | **Damage Dealt**: every hit adds its damage number to the attacking local player's character (`0x82248e90` from the enemy damage paths `0x82246df0` etc., PvP `0x824626f0`), clamp 99 999 999; shown by the Grimoire (`0x823ee6e0`) | per char | CONFIRMED |
| 0x2538 | 16 x 15 B | One byte per character and slot (read `0x823eac40`, written `0x823eb730`: an equip screen value; the Grimoire compares it with its working copy to decide whether to save, `0x823ef5d0`) | per char | OPEN meaning |
| 0x2628 | 16 B | Start equipment given (`0x82224dd0` sets it after the first pass) | per char | CONFIRMED |
| 0x2638 | 16 x 50 u32 | **Use counters** per character x local skill id (subweapons, kinds 9..11): +points per shot hit, cap 99999; level = thresholds 16..99999 (`0x8245d008` writer, `0x823ca6d8` reader; characters/jonathan.md 4); built for subweapons: `SaveData.subweapon_counter` / `subweapon_level` / `add_subweapon_points` | per char | CONFIRMED |
| 0x32b8 | 16 B | Copies of the slot-14 use item set into the Item slot, clamped to the owned count (`0x82224dd0`, `0x82224f48` case 14); each LT use takes one from the inventory and one from here, at 0 the slot is emptied (`0x8245b100`) | per char | CONFIRMED |
| 0x32c8 | 1 B | Last character id: 1, or 2 in the trial (`0x822244b0` reads it at boot) | shared | CONFIRMED |
| 0x32c9 | 16 B | Colour variant per character id (`B+0x32c8+id`): written by the colour popup (`0x82411980`), copied to S+0xfc2 when the character is picked; reaches the player only as its palette (`player+0x58`) | per char | CONFIRMED |
| 0x32dc | 64 x s32 | **High Score** at `+ (chapter-1)*8 + hard*4`; -1 = unset. Results Total, kept when higher, on results 1, -1, -2, -4 (not -3 Exit Game), not in a replay or Survival (`0x82479998` state 18) | shared | CONFIRMED |
| 0x33dc | 64 x u32 | **Best Time** at `+ (chapter-1)*8 + hard*4`, centiseconds (elapsed capped at the limit x100, clamp 599 999), kept when lower, clears only; 600000 at init = unset (`--:--.--`) | shared | CONFIRMED |
| 0x34dc | 32 x 3 u32 | **Music Settings** choice per chapter and slot (Sound page copies and compares it, `0x823ef8f0`, `0x823f2c08`); the page is enabled outside a stage once a chapter is cleared | shared | CONFIRMED field; slot meaning (stage / boss / extra) INFERRED |
| 0x365c | 32 x 3 B | 0 at init (next to the music choices) | shared | OPEN |
| 0x36bc | 32 x 2 B | **Chapter cleared** flag at `+ (chapter-1)*2 + hard`, set on result 1 (not trial, not replay); chapter N (2..6) is selectable when N-1 is cleared on that difficulty, Hard needs chapter 6 cleared on Normal, and that flag (B+0x36c6) also opens the shop items with shop field 2 (`0x82435418`; `0x82479998`, `0x824073a0`; menu record `[S+0x4b1c]+0x48` holds pointers to these pairs) | shared | CONFIRMED |
| 0x36fc | 1 B | Last chapter chosen (`0x822244b0` checks it against the stage list) | shared | CONFIRMED |
| 0x3700 | 256 u32 | **Monster kills** per EnemyParam index: +1 when an enemy of that kind dies (`0x82246df0`, once per enemy; `0x82285218`), clamp 999 999. A Monster Compendium row shows `???` while it is 0 (`0x823f82a0`) | shared | CONFIRMED |

- Items, souls and gold are **one table for all characters**; only equipment, the counters and the colour are per character. CONFIRMED (single table, per-character strides above).
- Character id = first u32 of the 0x328-byte character record (S+0xfc0 = record index, S+0xfc1 = id); per-character index = id - 1, clamped to 15 (`0x82477d00`). Soma = 1. INFERRED (the full build defaults to 1; SomaSouls.SOMA_CHAR).
- Count cap `0x823c9800` by kind: kinds 0..2 -> 0 (money and kind 2 never get a count), kind 13 (use items) -> 9 except Water of Life (local 22, `0x823ca478`) -> 0, kind 15 (personal skills) -> 1, every other kind -> 9, ids past 8330 -> 0. CONFIRMED.
- Acquire `0x82224b48`: count = clamp(old + delta, 0, cap); bit 0x1 when old or the clamped new count is above 0; bit 0x2 when it goes from 0 to above 0 (300 such items -> achievement 9). Low bits are never cleared. CONFIRMED.
- Start equipment `0x82224dd0` / `0x82224c80` (first time a character is used): each slot's start item is acquired once unless the same group already holds it (a two-hander in both hands counts once), items 0x620..0x622, 0x871..0x873, 0x8a3..0x8a5, 0x8a7 outside the hands are set to 4. Soma: Axe x1 (two-handed, slots 0 and 1), Tailcoat x1, Skeleton soul level 1 (slot 8). CONFIRMED.

## 3. When the game saves
Every save goes through job 2; job 2 is started only by the saver `0x823dbcc0` (request `0x823dbc00`) and by the boot flow. CONFIRMED (caller list of `0x8259e7b8`). Save points (screens that request a save):

| Moment | Screen | Tag |
|---|---|---|
| Boot, Press Start: sign in, pick a device, load (job 3); no save -> new block (`0x82224608`) and an immediate save | `0x824802f8` | CONFIRMED |
| **Results screen**: A, or online 30 s without input (the timer runs only while S+0xfc6, the solo flag, is 0: no auto-advance in solo); then the next screen. X (pad 0xf, not Y; corrected 2026-11-22, menus/results.md) saves a replay instead (when one was recorded) | `0x8241e600` (results class; Total `0x8241fcf8`) | CONFIRMED (solo meaning of 0xfc6 INFERRED) |
| Exit Shop (Buy / Sell / Exit Shop), **only when something was bought or sold** in this visit (list flag `+0x16`; state 2 -> 3 save -> 5 leave) | `0x82436c38` | CONFIRMED |
| B on the Grimoire's top list, **only when this character's equipment changed** (15 equip words, the 15 bytes at 0x2538 or the Item-slot count, `0x823ef5d0`); never in a stage (below) | `0x823edaa8` | CONFIRMED |
| Controller Settings Done (or B), only if the 9 button bytes or the vibration byte changed | `0x823e6eb0` | CONFIRMED |
| Sound Settings Done / B when a volume, Play All SFX or a music choice changed (`0x823f2c08`); Window Settings when a colour word changed; Member Windows when changed; Camera Settings | `0x823f0158`, `0x823f5108`, `0x82427ea0`, `0x824248f8` | CONFIRMED |
| Main menu Storage Device flow: after a device is picked it saves onto it | `0x8243dee8` (state 5) | CONFIRMED request, meaning INFERRED |

- **No autosave in a stage and none at exit**: no other caller starts job 2. CONFIRMED.
- **Save message** (`0x823dbcc0`): a "Saving…" popup (text 11/21, lobby popup type 4) while job 2 runs, at least 1.0 s (state 7 counts 1.0 s down while the popup's bar fills 0 -> 100, then waits for the job; full flow in menus/save-popups-notices.md); errors 16/391, 16/389, 16/591, 16/601; a first save asks "Create save data now?" (16/404). "Save complete." (11/22) and 16/402 are never referenced by code; 11/29 is the replay-film save message (`0x82430328`). CONFIRMED.
- **Nothing is saved inside a stage**: the stage start sets `S+0xfc7 = 1` (`0x82479998`), the stage teardown clears it (`0x8247c4e0`), and the saver returns at once while it is set (`0x823dbc00` / `0x823dbcc0`). So equipment changed at a book fountain (and any options changed there) reach the file at the next Results save. CONFIRMED.
- Loot is written into the in-memory block the moment it is picked up (`0x82460f40` -> `0x82459050` -> `0x82224b48`). Death and clear end in Results, and Results A saves, so that loot is kept. **Exit Game from the pause menu loses it**: the stage result becomes -3, which skips the splash, the records and Results (no save), and the session task returns to the title screen (`0x8247f3d8` -> scene 1 `0x8247fe00`); after Press Start the title flow runs the load job again (`0x824802f8` state 7, job 3), which reads the last saved block back over the in-memory one. CONFIRMED (code path); matches the web hint in roadmap M1/62.

## 4. Godot model (`SaveData`)
- One `SaveData` holds the 0x3b00-byte block itself (`block`, big-endian like the original, so an original block keeps its meaning) and typed accessors at the offsets above. Unknown regions round-trip untouched.
- Source of truth: `Player.gold` is a property over `save.gold()` / `set_gold()` (clamp 0..99 999 999); `SomaSouls.level_of` reads the soul's item nibble and `absorb` calls `acquire(+1)` (the old `absorbed` dictionary is only a test override); item pickups (`Pickup.apply`) and chest items (`GimmickChest._give`) call `acquire(+1)`; the F4 model (`DebugInventoryModel`) is a view of the save: its bag is the item counts (one entry per copy) and every equip change writes the character's 15 equip words. The HUD shows no save value (gold is shown in menus only, MENU_REFERENCE.md 3).
- Counters: `StageSession` adds a kill to Soma's counter and to the monster counter of the dead enemy's EnemyParam index (`SaveData.add_monster_kill`, B+0x3700, M3/06) per enemy death and adds play time per whole second of the stage clock. Held-once bits are written by `acquire` (bit 0x1) and read by the Item Compendium.
- File: `user://save/savedata.rchd` = `"RCHD"`, u32 format version (1), u32 block size (0x3b00), block. An unknown version or size is refused (no partial read) and `boot()` renames such an unreadable file to `savedata.rchd.unreadable-<unix time>` before it writes the new save (never overwritten); a bare 0x3b00-byte file is read as an original block. Written through a `.tmp` file and a rename.
- Moments: `SaveData.boot()` in `main.gd` loads the file or creates a new save (Soma's start equipment) and writes it at once (the boot save). `SaveData.save_point()` writes on Results "Next" (the results save point) and when the F4 menu closes (stand-in for closing the Grimoire). Nothing is written in a stage or on quit (Esc), like the original. `save_point()` does nothing before `boot()`, so headless tests never touch `user://`.
- Gaps (roadmap M1/74): the results 30 s auto-advance (online only), options / camera save points (those screens do not exist yet; the Exit Shop save point exists since M3/07; the Grimoire B save point exists since M3/05), Damage Dealt (B+0x24f8) is written per enemy hit since M3/05 (`SaveData.record_damage`); the OPEN regions above, other characters (only Soma is initialised), the 10 000-kill and 300-item achievements.
