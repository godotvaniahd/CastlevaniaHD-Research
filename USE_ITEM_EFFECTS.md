# Use items: effect code, field map and per-item effects

Covers the 62 base records (global ids 2321..2382) and the separate DLC Philosopher's Stone path. For DLC ids see [DLC_IDS.md](DLC_IDS.md).

Tags: **CONFIRMED** = read from exe or DLL code, or from the data record. **INFERRED** = deduced; the reason is in the row or the text.

## Sources and method
- **exe**: `re/xe_decompiled.c` (Ghidra export of the title-update `default.xex`, patched 0.0.2.4 addresses, 12866 functions). Read with the search tool; no new headless Ghidra run was made in this session.
- **Soma DLL**: the patched `dllSoma.dll` (title update, base `0x83090000`) from `_scratch/rebuild/extracted/data/player_dll/`. The vtable slots were read from the PE image (`tools/xex_extract.mjs` + a small PE reader). The handlers were disassembled with `tools/ghidra/ppcd.py`. The reader was checked against the `vt+0x14c` (`0x830a6060`) and `vt+0x154` (GetStat) addresses already in `COMBAT.md`. Other characters' DLL vtables were not checked.
- **Record fields**: the JSON key `oNN` is the byte offset `0xNN` of the 58-byte (`0x3a`) record. Fields are big-endian (PowerPC). A 32-bit read at `0x1a` / `0x16` covers the two u16 fields `o1a|o1c` and `o16|o18`.

## Global id and record lookup (CONFIRMED)
- Kind = first `i` with `id < threshold[i]` in `0x821d487c`. Kind 13 is `2321..7320`, so the use-item local index is `id - 2321` (`0x911` is the base). This confirms the guess in `ITEM_CATALOG.md`: kind 13 = use items. Kind 14 uses a 54-byte table (`0x8291d998`, size `0x36`) and is not this doc.
- Record lookup: `Function_8246D8E8(table, table+0xc, localId, 0x3a)` (`0x8246d8e8`). The useset table pointer is the global `0x8291d9a4`.
- Field accessors: `0x8246ef98` = o10, `0x8246f000` = o12.

## Call paths (CONFIRMED)
| Path | Address | What it does |
|---|---|---|
| Quick use (player button) | `0x82448f08` (448 B) | Quick slot id at `inv+0x38` is kind 13 and the count `inv+0x4c` is above 0. Input bit `0x800` (`vt+0x43c`) and flag `player+0xb24 & 4` set. Calls `0x8245b100(inv, id, 1)`. Which pad button is the bit: not checked here (`CONTROLS.md` says LT). |
| Collect item (message `0x104`) | `0x82460f40` (1228 B) | Pickups go to the inventory (`0x82459050`). Exception: `0x823ca478` is true only for local index `0x16` (Water of Life), which is used at once: `0x8245b100(inv, id, 0)`. **Second branch (read 2026-11-01, decompile `Function_82460F40`):** when the message byte `param_2 + 0x18` is non-zero the item is ALSO used at once (`0x8245b100(inv, id, 0)`), the inventory add (`0x82459050`) happens only when it is 0. **Who sets the byte (traced 2026-11-01, CONFIRMED):** message 0x104 has two senders. `0x82374ed0` (the touch of a pickup object, family `0x82374718` / `0x82374960`, covers candle drops, placed `setItem` items and enemy drops, all one object) maps the pickup's category (`obj+0x44`) to the sound id and the byte: category 2 (hearts), 13 (use items) and 14 (specials) give byte 1, gold (1) and every other category (3..12, 15) give 0. `0x822398d0` (line ~18773, chest open) always sends byte 0 (chest loot goes to the inventory). So: touching a food (category 13) in a level uses it at once and never stores it; V-OBSERVED 2026-11-01 (Xenia) agrees. Godot: `Pickup.apply` -> `UseItem.apply_effect` (HP / MP part, no consume). Open: category 14 touched = `0x8245b100` on a special (that function is only traced for kind 13; whether it does anything and whether the special is lost is NOT traced); Godot still stores it (hidden-spot specials, `alucard_spell_pickup_test`). |
| Core effect | `0x8245b100` (2984 B) | All effects below. `param3 = 1`: consume one item when an effect applied. `param3 = 0`: apply, never consume. |
| Gate | `0x8245b100` start | Target player must have DLL `vt+0x9c == 0` (not dead) and `vt+0xa8 == 0` (not skeleton). Both flags are CONFIRMED in `COOP.md`, so skeletons cannot use items. |
| Remote apply / revive | `0x824626f0` (4612 B) | Applies item effects received from another console and handles the Water of Life revive (`COOP.md` CONFIRMED). Not traced in full. |
| Menu preview | `0x823e4ab0` (932 B) | Reads o10 and o12 to show the HP / MP amount (type 0/2 = HP, 1/2 = MP, 3 and 4 show nothing). |
| Quick-use visual and HUD | `0x824490c8` (372 B) | For local index 0 (High Potion), 1 (Potion) and 0x22 (Super Potion) it spawns the **heal circle** `0x82509b08` ("What a used item shows"). It sets the player use state `+0xaa8 = 4`, item id `+0xab4 = id` and amount `+0xaf4`. Only when `+0x930 == 1` (local) and game mode is not 2. |

## Godot (M3/05)
`items/use_item.gd` handles immediate and timed recovery, consumption and ailments. See [Godot status](#godot-status) and M1/73.

## Philosopher's Stone (CONFIRMED, 2026-12-21)

The DLC item is global 2383 (kind 13, local 62, package 03). Its special path precedes the ordinary use-item handler.

- **Eligibility.** Xbox `0x823c9b14..0x823c9b54` checks that the row exists. Only local 62 requires character 8 (Yoko) or 9 (Maria). PS3 `Item::Manager::IsEnableEquipForPlayer` at `0x001af09c` checks unsigned `character − 8 ≤ 1` for this row. Local 63, R. Meat Strip, takes the ordinary permission path. Neither this test nor the effect handler uses o34 as a character mask.
- **Cost.** `0x8245b100` returns the result of `0x82449240` immediately for local 62. The latter requires local control (+0x930 = 1), a nonzero inventory count (high nibble at work +0x1d4f = +0x1400 + 2383), and at least 50 via DLL vt+0x90. It subtracts 50 via vt+0x94. The floats at `0x821c4524 / 0x821c4444` are +50 and −50. Astral Ring redirects these calls to HP minus one and HP spending, so 51 HP suffices and 50 fails (Maria `0x83493548 / 0x834935d8`, Yoko `0x83402650 / 0x834026e0`).
- **Effect.** At `0x824492f8..0x82449304`, r4 = 2 and r5 = 5 request [Heal](attacks/spell/heal.md) through `0x8244ca98`. There is no ordinary inventory decrement. The 50 is a cost, not a fixed recovery amount. PS3 `PLAYER::Equip::UseItem` branches to `Player::UseSageStone` at `0x0055d5fc`. This calls `SaveData::GetItemNum` and then `Player::ShootWeapon` with the same id and type at `0x0020af8c`.
- **Heal strength (read 2026-12-24, CONFIRMED).** The request level is stack `r1+100` = r30 = the count nibble at work +0x1d4f capped at 9 (`0x82449270..0x82449288`), so **level = Stones held**; type = level - 1 (`0x8246fb18`), hit key 6 (`r1+108`). Power = the category-8 formula (`0x82533878`): d = -30 - 10 x 0.125 x type x mastery, then d + (d/64 + 0.25) x INT. Mastery `0x82451ba8` = copies held (cap 9 each) over 9 x count of the user's own skill list: Yoko 2161..2163, Maria 2211, 2212, 2213, 2215 (`player_yoko.def` / `player_maria.def` +0x90).

## Ordinary effect order inside `0x8245b100` (kind 13 branch, CONFIRMED)
1. Read the record: type o10, amount o12, period o14, duration o18, stat values o1e / o20 / o22 / o24 / o26, ailment mask o1c.
2. **HP** (type 0 or 2). If amount > 0 and GetStat `0x25` (Blessed Ankh) is above 0: amount `*= 1 + k*stat25` (`k` = float 0.01 at `0x821c8af0`, verified in the Xbox image. PS3 `PLAYER::Equip::UseItem` checks stat 0x25 and scales the amount at `0x0055d714..0x0055d730`). **The scaled amount also feeds the MP block when type is 2.**
   - Period o14 = 0: `0x8244e268(amount, player)` runs if HP > 0 (HP is set through the DLL). Negative amounts stop at HP 1 (`amount = -(HP-1)`). The item counts as applied even at full HP.
   - Period > 0: deferred, see step 4.
3. **MP** (type 1 or 2). Period 0: `0x8244e3c8(amount, player)`. Period > 0: deferred.
4. **Deferred timed entry** (period > 0, or duration > 0 with the stat block): a 0x70-byte entry is built on the stack (layout in the DLL section) and passed to DLL `vt+0x13c(DLL, &entry)`. This sets `v`, which makes the effect count as applied.
5. **Stat values** (duration o18 > 0): for each value > 0, the popup `0x82454070(player, k)` runs with k = 0..4 (visual types 5..9). All five values are written into the entry, including negative ones.
6. **Ailments** for i = 0..2 with the mask array `{0x400, 0x200, 0x800}` (listing `0x8245bac4`; 0 poison, 1 curse, 2 stone; [PLAYER_AILMENTS.md](PLAYER_AILMENTS.md)):
   - type 3 (cure): if the player has ailment i (DLL `vt+0x148(i)`), `0x8244dca0(0, player, i, 0)` clears it (`vt+0x140(i, 0)`).
   - other types: if the player does not have ailment i, `0x8244dca0(0, player, i, 1)` applies it. Immunity: GetStat `0x26 + i` must be 0. Applies only if not already set.
7. **Consumption** (only `param3 = 1` and an effect applied): inv `+0x4c` count minus 1, and at 0 `0x8245a7d0(…, 0xe)`; then `0x82459188(player inventory, id, 1)` removes one from the inventory.
8. **Sound** SE `0xb7` at the player if amount >= 0 (`0x82453918` = the sound push `0x82250ad8`; was read as a "message"); use voice DLL `vt+0x460` -> `0x82453960`; kind 13 calls `0x824490c8` (potions).

## DLL side (Soma, patched TU; CONFIRMED by disassembly unless marked)
| Slot | Address | Role |
|---|---|---|
| `vt+0x13c` | `0x830a50c0` | If `obj+0x58` (mover `P`) is set, tail-calls `0x830a84c0` with `P` and the entry pointer. `0x830a84c0` inserts the entry into the timed list (`P+0x244..0x24c`, 0x70-byte items). PS3 Soma calls the corresponding method `SetLifeTimeEffect` (`0x7980`). |
| `vt+0x140` | `0x830a5fc8` | `set(i, flag)`: bit `i` of `P+0x130` set or cleared. Returns early if `P+0x134` is non-zero. |
| `vt+0x148` | `0x830a6030` | `has(i)`: bit `i` of `P+0x130`. |
| `vt+0x84` | `0x830a4938` -> `0x830a8378` | HP apply: `P+4 += delta`, clamped to `[0, P+0x10 + P+0x1c]` (base max + bonus max). If HP < 1 the routine clears all timed entries (CONFIRMED, [death path](PLAYER_DEATH.md)). |
| `vt+0x154` | `0x830a6098` | GetStat (see `COMBAT.md`). |
| `vt+0x294` | `0x830a55a0` | Current HP (`P+4`). |

**Entry layout** (0x70 bytes, the stack block passed to `vt+0x13c`; offsets from the Ghidra locals, all 4-byte aligned, CONFIRMED except where marked):
- `+0x0c, +0x10, +0x14, +0x18, +0x1c`: stat values o1e, o20, o22, o24, o26 (floats). The DLL sums these into STR, INT, CON, MND and LCK respectively.
- `+0x54`: HP per tick (o12, when type 0/2 and period > 0). `+0x58`: MP per tick (o12, type 1/2 and period > 0).
- `+0x60`: period (o14). `+0x64`: timer, 0. `+0x68`: duration (o18). `+0x6c`: second timer, 0. These match the regen-list fields in `COMBAT.md`.
- Period and duration are in seconds. The expiration check runs first.

### Timed recovery and stat changes (CONFIRMED, 2026-12-21)

Patched Soma loads frame delta from DLL object +0x234 into f1 before the virtual call at `0x830a4548`. PlayerStatus slot +0x10 points to `0x830a7e40`, which saves that delta in f29. The host limits the step in seconds (`0x82222c08`, player audit).

1. Add dt to elapsed time +0x6c. When elapsed ≥ duration, erase the entry before any tick (`0x830a7fb4..0x830a7fd0`, `0x830a8058..0x830a80ac`).
2. Otherwise add dt to +0x64. When it reaches the period, apply +0x54 HP and +0x58 MP once and subtract one period, preserving the remainder (`0x830a7fd4..0x830a8050`). If Milk reaches 30 seconds exactly as its next 3-second tick falls due, the tick is skipped.
3. Rebuild timed contributions from surviving entries. The five signed values at +0x0c through +0x1c add to P+0xe8 through +0xf8 (`0x830a80e8..0x830a81b8`). The getters at vt+0x30c..0x31c add the corresponding equipment contribution. Licorice gives +3 INT and −3 LCK for 300 seconds, Red Licorice +5 INT and −5 LCK for 300 seconds. Only the popup requires a positive value.

PS3 Soma `PlayerStatus::UpdateTimeRevise` (`0xb4c8`) agrees on the two timer comparisons and period subtraction. The Xbox comparisons, subtraction and five stat additions match byte for byte in the available Charlotte, Jonathan, Julius, Maria, Richter, Shanoa, Simon, Soma and Yoko images. This comparison covers those instruction ranges only.

## Field map (use record)
| Field | Meaning | Read at | Tag |
|---|---|---|---|
| o08, o0a, o0c, o0e | not read by the use path | - | open |
| o10 (u16) | type: 0 HP, 1 MP, 2 HP+MP, 3 cure only, 4 no branch (Water of Life, see text) | `0x8246ef98` in `0x8245b100`, `0x824490c8`, `0x823e4ab0` | CONFIRMED |
| o12 (s16) | amount: HP / MP points (negative = damage, floor HP 1); deferred per-tick amount when o14 > 0 | `0x8246f000` in `0x8245b100`, `0x824490c8`, `0x823e4ab0`, `0x82509b08` | CONFIRMED |
| o14 (u16) | period: deferred if above 0 | `0x8245b100` (v) | CONFIRMED, seconds |
| o18 (u16, low half of `0x16`) | duration of stat values and deferred entry (o16 is 0 in all rows) | `0x8245b100` (v) | CONFIRMED, seconds |
| o1c (u16, low half of `0x1a`) | ailment bits: `0x400` = ailment 0 POISON, `0x200` = ailment 1 CURSE, `0x800` = ailment 2 STONE (o1a is 0 in all rows; corrected 2026-11-02: the loop array is {0x400, 0x200, 0x800}) | `0x8245b100` loop `0x8245bac4`, `0x8244dca0` | CONFIRMED (names = the game's status texts) |
| o1e (s16) | STR (popup type 5, entry `+0x0c`) | `0x8245b100` (v) | CONFIRMED |
| o20 | INT (popup 6, entry `+0x10`) | `0x8245b100` (v) | CONFIRMED |
| o22 | CON (popup 7, entry `+0x14`) | `0x8245b100` (v) | CONFIRMED |
| o24 | MND (popup 8, entry `+0x18`) | `0x8245b100` (v) | CONFIRMED |
| o26 | LCK (popup 9, entry `+0x1c`) | `0x8245b100` (v) | CONFIRMED |
| o2e | not read by the use path (price-like: 30..5000) | - | open |
| o30 | equals the zero-based row index in all 62 base records. No use in the traced effect path | `useset_named.json` | CONFIRMED data only |
| o34 | raw field, absent from the traced equip permission and use checks | `0x823c9b14`, `0x8245b100` | meaning open |
| o36, o38 | not read by the use path | - | open |

Ailment immunity uses GetStat `0x26`, `0x27`, `0x28` for ailments 0, 1, 2 (`0x8244dca0` CONFIRMED; `COMBAT.md` lists the same stats).

## Per-item effects (62 rows, generated from `useset_named.json`)
The effect abbreviations b0 through b4 mean STR, INT, CON, MND and LCK. Period and duration are seconds.

Columns: id, name, o10 type, o12 amount, o14 period, o18 duration, stat values o1e / o20 / o22 / o24 / o26, ailment bits o1c, raw o34, decoded effect. The decoded effect follows the code above (CONFIRMED). Ailment bits: `0x200` = curse (Uncurse Potion), `0x400` = poison (Anti-Venom), `0x800` = stone; built in `PlayerAilments.item` (2026-11-02).

| id | name | type | amount | period | duration | stat values | bits | o34 | effect |
|---|---|---|---|---|---|---|---|---|---|
| 0 | High Potion | 0 | 60 |  |  | 0 / 0 / 0 / 0 / 0 |  | 3 | HP +60 |
| 1 | Potion | 0 | 25 |  |  | 0 / 0 / 0 / 0 / 0 |  | 1 | HP +25 |
| 2 | Steamed Mussel | 0 | 50 |  | 300 | 0 / 0 / 5 / 5 / 0 |  | 2 | HP +50; stat buffs b2+5 b3+5 for 300 |
| 3 | Escargot | 0 | 80 |  | 480 | 0 / 0 / 0 / 10 / 0 |  | 2 | HP +80; stat buffs b3+10 for 480 |
| 4 | Fried Crab Claw | 0 | 70 |  | 600 | 0 / 0 / 10 / 0 / 0 |  | 2 | HP +70; stat buffs b2+10 for 600 |
| 5 | Remedy | 3 (cure) | 0 |  |  | 0 / 0 / 0 / 0 / 0 | 0x600 | 2 | cure: curse (0x200), poison (0x400) |
| 6 | Canelé | 0 | 15 |  | 300 | 0 / 0 / 2 / 0 / 0 |  | 1 | HP +15; stat buffs b2+2 for 300 |
| 7 | Bagel Sandwich | 0 | 80 |  | 480 | 0 / 0 / 5 / 0 / 0 |  | 2 | HP +80; stat buffs b2+5 for 480 |
| 8 | Popcorn | 0 | 40 |  | 480 | 0 / 0 / 1 / 0 / 0 |  | 1 | HP +40; stat buffs b2+1 for 480 |
| 9 | Berry Mousse Cake | 2 (HP+MP) | 80 |  | 600 | 0 / 4 / 0 / 0 / 8 |  | 3 | HP +80; MP +80; stat buffs b1+4 b4+8 for 600 |
| 10 | Chocolate Cruller | 2 (HP+MP) | 25 |  | 300 | 0 / 1 / 1 / 0 / 0 |  | 1 | HP +25; MP +25; stat buffs b1+1 b2+1 for 300 |
| 11 | Strawberry Donut | 2 (HP+MP) | 35 |  | 300 | 0 / 2 / 0 / 0 / 2 |  | 1 | HP +35; MP +35; stat buffs b1+2 b4+2 for 300 |
| 12 | Chocolate Donut | 2 (HP+MP) | 35 |  | 300 | 0 / 2 / 2 / 0 / 0 |  | 1 | HP +35; MP +35; stat buffs b1+2 b2+2 for 300 |
| 13 | Tiramisu | 2 (HP+MP) | 50 |  | 480 | 0 / 4 / 0 / 0 / 4 |  | 2 | HP +50; MP +50; stat buffs b1+4 b4+4 for 480 |
| 14 | Plain Cruller | 2 (HP+MP) | 20 |  | 300 | 0 / 1 / 0 / 0 / 0 |  | 1 | HP +20; MP +20; stat buffs b1+1 for 300 |
| 15 | Plain Donut | 2 (HP+MP) | 30 |  | 300 | 0 / 2 / 0 / 0 / 0 |  | 1 | HP +30; MP +30; stat buffs b1+2 for 300 |
| 16 | Berry Cruller | 2 (HP+MP) | 25 |  | 300 | 0 / 1 / 0 / 0 / 1 |  | 1 | HP +25; MP +25; stat buffs b1+1 b4+1 for 300 |
| 17 | Green Tea Cruller | 2 (HP+MP) | 25 |  | 300 | 0 / 1 / 0 / 1 / 0 |  | 1 | HP +25; MP +25; stat buffs b1+1 b3+1 for 300 |
| 18 | Mango Mousse Cake | 2 (HP+MP) | 80 |  | 600 | 0 / 4 / 0 / 8 / 0 |  | 3 | HP +80; MP +80; stat buffs b1+4 b3+8 for 600 |
| 19 | Mint Mousse Cake | 2 (HP+MP) | 80 |  | 600 | 0 / 4 / 0 / 4 / 4 |  | 3 | HP +80; MP +80; stat buffs b1+4 b3+4 b4+4 for 600 |
| 20 | Licorice | 2 (HP+MP) | 10 |  | 300 | 0 / 3 / 0 / 0 / -3 |  | 1 | HP +10; MP +10; stat buffs b1+3 b4-3 for 300 |
| 21 | Red Licorice | 2 (HP+MP) | 15 |  | 300 | 0 / 5 / 0 / 0 / -5 |  | 1 | HP +15; MP +15; stat buffs b1+5 b4-5 for 300 |
| 22 | Water of Life | 4 (none here) | 1 |  |  | 0 / 0 / 0 / 0 / 0 |  | 1 | no branch in 8245B100 (special path, see text) |
| 23 | Boneless Ham | 0 | 129 |  | 600 | 0 / 0 / 5 / 0 / 0 |  | 3 | HP +129; stat buffs b2+5 for 600 |
| 24 | Roast Beef | 0 | 129 |  | 600 | 3 / 0 / 3 / 0 / 0 |  | 3 | HP +129; stat buffs b0+3 b2+3 for 600 |
| 25 | Kiwi | 1 (MP) | 40 |  | 480 | 0 / 0 / 0 / 3 / 0 |  | 1 | MP +40; stat buffs b3+3 for 480 |
| 26 | Olives | 1 (MP) | 20 |  |  | 0 / 0 / 0 / 0 / 0 |  | 1 | MP +20 |
| 27 | Caesar Salad | 1 (MP) | 50 |  |  | 0 / 0 / 0 / 0 / 0 |  | 2 | MP +50 |
| 28 | Gazpacho | 0 | 60 |  |  | 0 / 0 / 0 / 0 / 0 |  | 2 | HP +60 |
| 29 | California Roll | 0 | 20 |  |  | 0 / 0 / 0 / 0 / 0 |  | 1 | HP +20 |
| 30 | Quiche | 0 | 50 |  |  | 0 / 0 / 0 / 0 / 0 |  | 2 | HP +50 |
| 31 | Pizza | 0 | 70 |  | 480 | 2 / 0 / 0 / 0 / 0 |  | 2 | HP +70; stat buffs b0+2 for 480 |
| 32 | Shrimp Cocktail | 0 | 100 |  |  | 0 / 0 / 0 / 0 / 0 |  | 3 | HP +100 |
| 33 | Rusty Food Tin | 0 | -100 |  |  | 0 / 0 / 0 / 0 / 0 | 0x400 | 1 | HP -100; apply if not already: poison (0x400) |
| 34 | Super Potion | 0 | 9999 |  |  | 0 / 0 / 0 / 0 / 0 |  | 3 | HP +9999 |
| 35 | Mind Up | 1 (MP) | 20 |  |  | 0 / 0 / 0 / 0 / 0 |  | 1 | MP +20 |
| 36 | High Mind Up | 1 (MP) | 50 |  |  | 0 / 0 / 0 / 0 / 0 |  | 2 | MP +50 |
| 37 | Mana Prism | 1 (MP) | 9999 |  |  | 0 / 0 / 0 / 0 / 0 |  | 3 | MP +9999 |
| 38 | Uncurse Potion | 3 (cure) | 0 |  |  | 0 / 0 / 0 / 0 / 0 | 0x200 | 1 | cure: curse (0x200) |
| 39 | Anti-Venom | 3 (cure) | 0 |  |  | 0 / 0 / 0 / 0 / 0 | 0x400 | 1 | cure: poison (0x400) |
| 40 | Hamburger | 0 | 15 |  | 480 | 0 / 0 / 2 / 0 / 0 |  | 1 | HP +15; stat buffs b2+2 for 480 |
| 41 | Fried Chicken | 0 | 18 |  | 480 | 0 / 0 / 5 / 0 / 0 |  | 1 | HP +18; stat buffs b2+5 for 480 |
| 42 | Hot Dog | 0 | 18 |  | 300 | 0 / 0 / 3 / 0 / 0 |  | 1 | HP +18; stat buffs b2+3 for 300 |
| 43 | Caviar | 0 | 200 |  | 1800 | 0 / 12 / 0 / 0 / 7 |  | 5 | HP +200; stat buffs b1+12 b4+7 for 1800 |
| 44 | Truffle | 0 | 200 |  | 1800 | 0 / 0 / 0 / 0 / 12 |  | 5 | HP +200; stat buffs b4+12 for 1800 |
| 45 | Foie Gras | 0 | 200 |  | 1800 | 0 / 12 / 0 / 0 / 7 |  | 5 | HP +200; stat buffs b1+12 b4+7 for 1800 |
| 46 | Cream Puff | 2 (HP+MP) | 15 |  | 300 | 0 / 0 / 0 / 0 / 1 |  | 1 | HP +15; MP +15; stat buffs b4+1 for 300 |
| 47 | Pudding | 2 (HP+MP) | 15 |  | 480 | 0 / 5 / 0 / 0 / 5 |  | 1 | HP +15; MP +15; stat buffs b1+5 b4+5 for 480 |
| 48 | Spoiled Milk | 0 | -300 |  |  | 0 / 0 / 0 / 0 / 0 | 0x400 | 1 | HP -300; apply if not already: poison (0x400) |
| 49 | Cream Soda | 1 (MP) | 3 | 3 | 60 | 0 / 0 / 0 / 0 / 0 |  | 1 | MP +3 (every 3, 60 long) |
| 50 | Tea | 1 (MP) | 1 | 3 | 90 | 0 / 0 / 0 / 0 / 0 |  | 1 | MP +1 (every 3, 90 long) |
| 51 | Coffee | 1 (MP) | 1 | 3 | 90 | 0 / 0 / 0 / 0 / 0 |  | 1 | MP +1 (every 3, 90 long) |
| 52 | Milk | 1 (MP) | 2 | 3 | 30 | 0 / 0 / 0 / 0 / 0 |  | 1 | MP +2 (every 3, 30 long) |
| 53 | Tasty Meat | 0 | 129 |  | 600 | 5 / 0 / 0 / 0 / 0 |  | 3 | HP +129; stat buffs b0+5 for 600 |
| 54 | Rotten Meat | 0 | -29 |  |  | 0 / 0 / 0 / 0 / 0 | 0x400 | 1 | HP -29; apply if not already: poison (0x400) |
| 55 | Meat Strip | 0 | 29 |  | 300 | 3 / 0 / 0 / 0 / 0 |  | 1 | HP +29; stat buffs b0+3 for 300 |
| 56 | Strawberry | 1 (MP) | 30 |  | 300 | 0 / 0 / 0 / 3 / 1 |  | 1 | MP +30; stat buffs b3+3 b4+1 for 300 |
| 57 | Grapes | 1 (MP) | 60 |  | 480 | 0 / 0 / 0 / 5 / 0 |  | 2 | MP +60; stat buffs b3+5 for 480 |
| 58 | Melon | 1 (MP) | 120 |  | 600 | 0 / 0 / 0 / 5 / 0 |  | 1 | MP +120; stat buffs b3+5 for 600 |
| 59 | Amanita | 1 (MP) | -20 |  |  | 0 / 0 / 0 / 0 / 0 | 0x400 | 1 | MP -20; apply if not already: poison (0x400) |
| 60 | Beef Curry | 0 | 100 |  | 600 | 15 / 0 / 0 / 0 / 0 |  | 3 | HP +100; stat buffs b0+15 for 600 |
| 61 | Ramen | 0 | 100 |  | 600 | 10 / 0 / 10 / 0 / 0 |  | 3 | HP +100; stat buffs b0+10 b2+10 for 600 |

Per-item rule: type 3 items apply their ailment cure only (no HP / MP). Type 4 (Water of Life) has no branch in `0x8245b100`; its revive is in `0x824626f0` (see `COOP.md`).

## Conflicts with other docs
- **Ailment names (resolved 2026-11-02).** There is no conflict: the loop array is {0x400, 0x200, 0x800} (listing `0x8245bac4`), so ailment 0 = mask `0x400` = poison (Anti-Venom), ailment 1 = `0x200` = curse (Uncurse Potion); stats `0x26` poison, `0x27` curse, `0x28` stone as COMBAT.md says. Names also confirmed by the game's status texts ([PLAYER_AILMENTS.md](PLAYER_AILMENTS.md)).
- **Remedy text vs code.** Remedy says "cures all negative status ailments", but its mask `0x600` has no bit `0x800` (ailment 2, the stone path `0x8244dca0` idx 2). No use item sets or clears ailment 2 in this path.

## Other checks
1. Type 2 items (donuts, crullers, Cream Puff, Pudding, Berry Mousse Cake, etc.) apply the same amount to HP and MP, and the Blessed Ankh scale also reaches MP. This is what the code does; V should check it in game.
2. Water of Life revive and MP: `0x824626f0` (not traced in full); see `COOP.md`.
3. o0e (values 1, 3, 5, 9), o08, o0c, o2e (price-like), o36, o38: not read by the use path. The purpose of o34 is unknown. Character eligibility is covered above.
4. Player ailment timers and state fields (`player+0x9e8`, `+0x9ec`): traced 2026-11-02, [PLAYER_AILMENTS.md](PLAYER_AILMENTS.md).
5. DLL `vt+0x460` + `0x82453960` = the use voice (Soma only, FACTS); there is no use animation.
6. The timed update comparison covers nine Xbox DLLs. The Stone cost trace covers both eligible characters.

## Godot status
Built 2026-12-24 (`tests/items/timed_and_weapon_stats_test.gd`): Blessed Ankh scales types 0 and 2 only; a timed entry ends before its last tick, ticks at most once per update and is cleared at HP below 1; the five signed stat values apply for the duration and stack. Philosopher's Stone: `UseItem._philosophers_stone` (`tests/items/philosophers_stone_test.gd`). What an item shows: built 2026-12-25 (next section).

## What a used item shows (read and built 2026-12-25, CONFIRMED; `items/potion_effect.gd`, `UseItem._show`, `PlayerStatusLook.healed`, test `items/use_item_look_test`)
Before that the Godot game showed and played nothing at all.
- **Number**: HP `0x8244e268` -> `0x82454000(player, 0, -amount)` = green number (row 0xff), also at full HP and with the full amount; a loss (Rotten Meat) is red. MP `0x8244e3c8(player, amount, flag 1, 0)` -> `0x82454000(player, 1, -amount)` = the digits' own blue. The item is the only caller with flag 1 (hearts, curse, MP-on-hit pass 0: no number).
- **Glow** `0x824530c0(player, kind)`: the look object `0x8222c8f8` (PLAYER_AILMENTS.md 6) for 1.5 s with type 0 = **00 ff 00** (HP) or 3 = **00 00 ff** (MP) of the table `0x821de410`; a further heal while it runs restarts its fade-in from the present strength (`+0x48`) with the new colour (`+0x74`). Gate `0x82453440` (alive, no skeleton, no Cape of Invisibility). Every positive `0x8244e268` does this, so Charlotte's Heal, the Succubus and the Persephone soul glow too.
- **Stat texts** `0x82454070(player, k)`: the text object of GUARD (`0x8222d7b8`) with type 5..9; frames (first language) `0x231` STR, **`0x243` INT, `0x23d` CON, `0x237` MND**, `0x249` LCK, type 10 `0x24f` "300"; at the body point, 8 px lower per popup of this update (`+0xb88`, shared with the numbers).
- **Potion effect** (local 0 High Potion, 1 Potion, 0x22 Super Potion): `0x82509b08` (0.8 s, no picture of its own) makes `0x822383e8` at the point where the player stood: `data/opd/common/potion_effect00.dds` (128 px spiral) and `potion_effect01.dds` (256 px ring), 1 s, blend `0x10706` (normal alpha), layer 5. Spiral alpha 1275 t to 0.2 s, then 318.75 (0.8 - (t - 0.2)); ring 850 t to 0.3 s, then 510 (0.5 - (t - 0.3)). Per update: scales - 0.005 from 1; ring 0.02 rad, spiral 0.1 rad + 0.0004 more each time, clockwise (update `0x82238780`, draw `0x822389f0`).
- **The circle heals other players**: box slot `0x82509e58` = a circle of radius **80** px at the user, flags `0x40000000` (meets players), power = **minus the item's amount**, re-hit 0.9 s (so once), 0.8 s. Not built (online play: BUILD_QUEUE group 6).
