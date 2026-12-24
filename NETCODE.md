# Original netcode (Xbox 360 exe): how online co-op works on the wire

What the ORIGINAL game does, read from the patched exe 0.0.2.4 (`re/xe_decompiled.c`, `ppcd.py` listings, `.rdata` reads of `_scratch/rebuild/default.pe`). Our own protocol is in [COOP.md](COOP.md) ("Prototype", "A real stage online", "Lobby (ours)"); where ours differs, see "Ours vs the exe" at the end. Tags as in METHOD.md: **CONFIRMED** = read from code / data with the address; **INFERRED** = from usage, reason given; **[web]** / **INFERRED** = outside sources. Task: roadmap M5/30 (2026-12-06, Opus).

Not checked: `tools_ext/HarmonyRecomp/generated/` (the recompiled game code is the same code as `re/xe_decompiled.c`, so it adds nothing for the protocol); `docs/guide.md` / COMMUNITY_RESEARCH.md have nothing on the wire protocol (grep: no hits for packet / host migration / latency).

## 1. Layers
| Layer | What | Evidence |
|---|---|---|
| Xbox LIVE | sign-in, sessions (create / search / join / details / start / end / delete / modify / arbitration / **migrate host**), QoS ping to pick a team; no game server | imports `XamSessionCreateHandle`, `XamSessionRefObjByHandle`, `XMsgStartIORequest(0xfb, 0xb00xx)` wrappers `0x82751eb0` (create 0xb0010), `0x82752060` (modify 0xb0018), join / leave 0xb0012 / 0xb0013, start / end `0x82752560` (0xb0014) / `0x82752600` (0xb0015), migrate `0x827c9120` (0xb001e); `NetDll_XNetQosLookup`. CONFIRMED. HarmonyRecomp reimplements exactly these calls (`sessions.cpp` `HandleXgi`) and says so: README "Sessions and matchmaking: create, search, join, details, host migration" |
| Session library | a linked session helper (code `0x82786000..0x8278f000`) runs the LIVE operations as a state machine (`+0xc4` = next step); it is the only caller of the migrate wrapper (`0x8278b708`) | CONFIRMED (callers); what triggers the library's migrate step: not read (see 6) |
| Socket | one game socket, VDP (protocol 254, plain UDP on a PC) on **port 1000**; overlapped `WSASendTo` / `WSARecvFrom` | exe wrappers `0x82753550` (send) / `0x827534f8` (recv); transport code `0x827a6ec8` (send loop, socket `+0x118`) / `0x827a7db8` (receive, packet buffers 0x4f0 B, data at `+0x24`). CONFIRMED. Port 1000 and VDP: HarmonyRecomp `gamesock.cpp` header + README ("plain UDP on port 1000 directly between the PCs"); a working reimplementation, not exe code, so tagged INFERRED for the port |
| Session net object | `[0x82613970()+4]`: sends a buffer to one member or to all (vt+100), max payload `+0x1b0`; callbacks `+0x18c` / `+0x190` / `+0x194` (member left = `0x8247d450`) / `+0x1a4` (`0x82224450`, invite) | CONFIRMED (`0x824417d0`, `0x824796c8`) |
| **Game message layer** | 6-bit **channel** + 10-bit length header, one handler per channel | below. CONFIRMED |
| Members | session members object `[0x82903500]`: vt+0x34 member count, vt+0x40(user) -> member -> vt+0x78 = **network id** (`0x82441b00` = own id, 0 = none), vt+0x7c(id) -> member -> vt+0x28 = **is host** (`0x82441f48`), vt+0x20 = round-trip time (ms), vt+0x68 = session state (4..6 = in a running game, `0x82441fb0`) | CONFIRMED |
| Peer manager | `[0x8291d95c]` (0x340 B): per remote member (max 6, stride 0x70 from `+0x94`): id, last packet time `+0x98`, a 16-entry ring {time, x, y} of its positions and a 60-entry trail; plus the local trail | CONFIRMED (`0x82441280`, `0x82441158`, `0x82441038`, `0x82440b70`) |

- **Topology: full mesh.** Every send names a target member or "all" (`0xffff` / -1); every handler receives the sender's member id and acts on it directly (players are looked up by sender id, `0x8247bd18`); no relay through the host was found for any channel. INFERRED (the session object's internals were not read; nothing in the game layer relays). HarmonyRecomp's game socket also sends directly PC to PC (`gamesock.cpp` `WSASendTo` to the address the game names).
- **Host = the LIVE session host** (`0x82441f48(0x82441b00())`); there is no separate game-level host election. CONFIRMED.
- **Clock for time stamps:** `0x825fcf60` = milliseconds from the CPU time base (49.875 MHz); stamps on the wire are ms (x 1000, `0x820f4e74`; back with x 0.001, `0x821de404`). The peer manager's own clock `0x82440f20` (s). CONFIRMED.

### Message header and sender
`0x82441518(channel, data, length, target)`: header u16 = `channel << 10 | length` (channel < 0x3c, length <= the net object's max), then the payload, padded to an even size; target `0xffff` / -1 = every member, else one member id. Before each send it pokes the voice / chat object `[0x8291da84]+4` (vt+0x4c(0), vt+0x48(1)). CONFIRMED.
`0x82441618(handler, channel, context)` registers `handler(sender id, data, length, context)` for a channel in the table at `[0x8291da84]+8` (12 B per entry, count `+0x188`); `0x82441690(channel)` removes it. CONFIRMED.

## 2. Channels (complete list of registrations and send sites)
79 send sites and 23 registrations were found (`grep Function_82441518(` / `Function_82441618(`); every channel below has its sender and handler named. "All" = sent to every member.

| Ch | Name (ours) | Direction | Size | Sender (trigger, rate) | Handler | Tag |
|---|---|---|---|---|---|---|
| 0 | player message, raw | each console -> all | 5 B header + body | stage loop `0x82479998` (play state), see 3 | `0x8247c840` -> unpack `0x82440108` | CONFIRMED |
| 1 | player message, zlib | each console -> all | u16 raw size + zlib data | same, when compression succeeds (`0x825f2038`; zlib 1.2.3 is linked: strings `0x820ea7b0` / `0x820ea907`) | `0x8247c8c8` (inflate `0x825f20b8`) -> `0x82440108` | CONFIRMED |
| 2 | loadout | each console -> all | 0x6e | at stage start with ch 6 (`0x8247be48`) and from `0x82417208`; 15 equip words (id x 0x10000 + slot, from `+0x9c8`) + 50 B of the DLL status block (DLL vt+0x150: `+0x14`, flag `+0x18`, `+0x1c..+0x28` and 44 more stat values as bytes) | `0x8247c9c0` -> `0x8247d988` | CONFIRMED |
| 3 | enemy damage | each console -> all | 1 + 7n (n <= 36 per packet) | enemy manager flush `0x8224dce8` every frame: {enemy net id u16, f32 damage dealt by this console since the last send, hit flags byte (`+0x230 & 7`)}, **per enemy at most once per 1.0 s** (`0x82102fdc`), only when damage > 0 or flags | `0x8224b5f0`: enemy `+0x240` += damage, flags ORed into `+0x244` | CONFIRMED |
| 4 | session start data | host -> all | 0x15 | `0x82479998` @ ~372429 and `0x8240...` @ 295783 | `0x8247ca48`: once (`+0xeb`): seed / ids (`0x825c07c8`, `0x82401e90`), 16 B key, chapter byte -> save `+0xfc3`, Hard = bit 7 -> `+0xfc4` | CONFIRMED (fields partly) |
| 5 | lobby | both | 9..0xe | lobby code (`0x8240...`, `0x8247cb18` replies) | `0x8247cb18`: u16 sub-kind 0..5 (member card + settings, card, chapter request (host only), ready flag, member settings + host reply, host roster info); rules in MENU_REFERENCE.md "Multiplayer lobby from the exe" | CONFIRMED (handler); per-field meaning: M5/19 docs |
| 6 | stage-start barrier | client -> all, then host -> all | 4 (ms clock) | `0x8247be48`, see 5 | `0x8247d240` | CONFIRMED |
| 7 | stage result | host -> all | 4 (result code) | stage loop when the host's `0x8247c050` reports an end | `0x8247d3a0` (listing; not in the decompile): copies the code to stage-flow `+0x94`, sets `+0x8c` | CONFIRMED |
| 8 | results status | each -> all | 5 | stage-end page 0x25 `0x82420c18` every **500 ms**: {Results Total u32, bits: done, session ended} | `0x8247d3d0` -> `0x82402090` (member entry) | CONFIRMED (menus/online-results-extras.md) |
| 9 | enemy death | each console -> all | 1 + 10n (n <= 25) | flush `0x8224dce8`: {net id, u32 `+0x238`, u32 `+0x23c`} when the enemy died on this console (`+0x230 & 0x80`, set once by the base death `0x82247990`) | `0x8224b478`: enemy vt+0x5c, then kill credit `0x8224dbe0` for `+0x23c` and `+0x238` | CONFIRMED |
| 0xa | boss / big-enemy packs | host -> all (owner class) | 5..0x2c | boss classes (`0x8225d988`, `0x82261d20`, `0x82269360` Brauner, `0x82290b58` / `0x8229ceb8` Gergoth, `0x8229e548` Menace, `0x822ad018` / `0x822aeea8` / `0x822b3218` Puppet Master, `0x822ba9a0` Death, ...) | per class (`0x8225dfa0`, `0x82261a80`, `0x822707e0`, `0x8229c698`, `0x822aad78`, `0x822b8958`, `0x822c5ac8`) | CONFIRMED (sites); layouts per class (e.g. puppet.md "Online packs": byte kind, ms stamp, packed position, target net id) |
| 0xb | Dragon zombies pack | host -> all | 0x28 | `0x822796e0` (x1dr00 / x1dr01) | `0x82279878` | CONFIRMED (site) |
| 0xc | pack | host -> all | 0x10 | `0x82280340` (x1dr01) | `0x822804a0` | CONFIRMED (site) |
| 0xd | DRA3 pack | host -> all | 0x14 | `0x8228c970` (DRA3) | `0x8228cac0` | CONFIRMED (site) |
| 0xe | object (gimmick) relay | sender console -> all | 0x10 + payload | `0x82377978`: mailbox messages of placed objects, see 4 | `0x82377d00` -> the object's receive slot | CONFIRMED |
| 0xf | enemy class message | host (or owner) -> all | 0xc..0x1c | named enemies (`0x822ea628` fu_sg / YA_SK7, `0x822ecbf0` Amalaric, `0x82309240` Dullahan, `0x823109b0` Final Guard, `0x8231dc28` demons, `0x8232a738` Imp, `0x82332338` / `0x82335718` Maze witch / mimic, `0x823435e8` Persephone, `0x823497f8` Sakyu, `0x82355e58` Succubus, ...) | `0x8224b838`: enemy whose net id = u32[0] -> enemy vt+0x80 | CONFIRMED |
| 0x10 | zone spawn | host -> all | 8 + 9n | spawn zones `0x82249ef8` (and the Medusa-head zone `0x822c6c00`): {zone id `+0xfc`, spawn count `+0xd4`, 24-bit ms stamp} + per spawn {packed position, 24-bit `+8` of the spawn entry}, **only on the host** (`0x8243f6d0` + `0x82441f48`) | `0x8224b730`: zone whose `+0xfc` = u16[0]: `+0xd4` = u16[1], zone vt+0x4c | CONFIRMED (sender gate, handler); whether a client's zone also spawns by itself: not read (gap 7) |
| 0x11 | phrase | sender -> all | 8 | phrase wheel `0x825ad338` (not while recording a film): {index, own id} | `0x8247d630`: object message **0x113** to that member's player -> speech bubble (`0x82461410`, text table `0x82103814`) | CONFIRMED (menus/pause.md + handler) |
| dyn | DLL enemy channel | host -> all | var | DLL enemy wrapper `0x82254750` sends on its own channel `[+0xf3dc]` | `0x822546d8` (registered with that channel) -> DLL vt+0x14c etc. (DLL_FCfranc.md "Online path") | CONFIRMED (site) |

## 3. The player stream (channels 0 / 1)
**Message kinds** (builder `0x82461f50(player, kind, buffer, full)`, size `0x82461ed8`, each starts with a 4-char tag from `.rdata 0x821e9378..0x821e93a0`):

| Kind | Tag | Raw size | Packed body | Content (raw struct offsets) | Trigger |
|---|---|---|---|---|---|
| 0 | `PAMA` | 0x61 | 0x43 + trail | position `+0x8d4/+0x8d8`; velocity (DLL vt+0x270); HP (vt+0x294), MP (vt+0x298); status word `+0x1c` (facing bit 31 (vt+0x288), DLL state byte bits 23..30 (vt+0x3c0), bits 15..22 (vt+0x36c), dead 0x400, skeleton 0x200, Water of Life held 2, input mode 3 (`+0x94c == 3`) 4, two-hand flag 8, Dual Crush standby `+0xa68` 0x10, Cape bits 0x1000 / 0x800, bits 5..8 (`0x82463e50`), bits 13..14 (vt+0x35c)); STR / INT (`0x82452658` / `0x824526d0`); `+0x20` (vt+0x1d8); two held-object net handles + parts (`+0x968`, vt+0x360); body point (`0x82452748`); Dual Crush partner `+0xa70`; weapon bytes (vt+0x16c / +0x170), `0x8244d4e8`, `+0xa64`; `+0xa88` / `+0xa8c`; `+0xb20` (byte); vt+0x144; level factors (`0x82451908(0/1)`, `0x82451ba8`); vt+0x408 pair | every **> 100 ms** (`0x825fcf60` difference) **or** at once when the DLL state byte changed (`0x82479998` ~373008) |
| 1 | `PAAT` | 0x11 | 9 | attack kind `+0xab0` (top nibble), facing, a point (DLL vt+0x3dc) | queued (`+0xaa8` / `+0xaac` = 1) |
| 2 | `PADM` | 0x25 | 0x24 | damage taken: DLL vt+0x3ec, `+0xab0`, hit flags `+0xb40..+0xb46` (7 bits), knock floats `+0xb48 / +0xb4c / +0xb50 / +0xb60 / +0xb64` (as s16), `+0xb54 / +0xb58`, `+0xb5c & 3` | queued (= 2) |
| 3 | `PASH` | (n+1) x 0x14 + 1 | 9 + 20n | the shots this player spawned since the last send (list `+0x9f8..+0x9fc`, 0x14 B each, n <= 31), facing / two flag bits, position | queued (= 3); every spawn (also the skeleton bone, COOP.md "Bone throw") |
| 4 | `PAUI` | 0x11 | 0x10 | item use: item `+0xab4`, target `+0xab8`, `+0xaf4 / +0xaf8`; cleared after the send | queued (= 4); Water of Life (COOP.md "Revive") |
| 5 | `PARC` | 9 | 8 | two s16 `+0xaf4 / +0xaf8` (meaning not read) | queued (= 5) |

- **Packing** (`0x8243f738`): wire = 4-byte ms stamp + 1 byte kind + packed body (positions as 16-bit pairs in 0.1 px (x 10, `0x821f89d0`), velocities x 10 as s16, HP / MP x 100 as u16, other floats scaled to bytes), and for kind 0 also the sender's **Results Total** (Kill + Gold + Item + Time Bonus + No Damage, `0x82223f00 + 0x82223ff8 + 0x822240f0 + save +0x4bc8 + +0x4bc4`) as u32 at body `+0x3f`. When the peer manager exists, a **position trail** follows: count byte, u32 (peer-clock ms / 1000), then each recorded own position as packed u32 (`0x82441038`; the stage loop records the body point every **> 64 ms**, `0x82479998` ~372960, ring of 60). CONFIRMED.
- **Send loop** (stage loop `0x82479998`, play state): PAMA under the rule above, then up to **two** queued event kinds per frame from `+0xaa8` / `+0xaac` (6 = empty). Each packet is first zlib-compressed into save `[+0x4b1c]+0x530` (1024 B); success -> channel 1 with a u16 raw size prefix, failure -> channel 0 raw; always to all. CONFIRMED.
- **Receive** (`0x82440108`): kind > 5 is dropped; PAMA is unpacked into the raw struct, the sender's Total goes into the **score table** save `+0x4bd0` (6 x {u8 net id, s32 Total}, `0x82224158`; read only in Survival: `0x825950b0` round end and `0x825b21c8`, both gated on play mode 2, SURVIVAL.md), the trail into the peer manager (`0x82441158`), the stamp into the peer's position history (`0x82441280`); every kind is queued on that player's copy (`0x824638f8`: only a copy, `+0x930 != 1`, max 10 queued) and applied by `0x824626f0`. CONFIRMED.
- **Applying PAMA on a copy** (`0x824626f0` kind 0): skeleton bit -> `0x8244ece0` (become / leave skeleton); dead bit clear while the copy is dead -> `0x8244e608` (respawn); STR / INT into `+0x908 / +0x90c` (used for the copy's shot damage, COOP.md "Bone damage"); Cape bits; held weapons (DLL vt+0x168); `+0xa60 / +0xa64`; status bits 5..8 -> DLL vt+0x3fc; held objects by net handle; body point -> DLL vt+0x228; Dual Crush standby / partner (`0x8244fd40` start); Water of Life flag (bit 2, not on a skeleton); ailment bits `+0x4b` (`0x8244dca0`); bit 4 -> input mode `+0x94c` = 3 (and `0x82464870(+0x9e0, 1)`), cleared -> 0 / 1; then HP (vt+0x48), MP (vt+0x4c), facing (vt+0x3c), position `+0x8d4/+0x8d8` and velocity (vt+0x38) when the DLL state allows (`0x82463b40`; else the position is kept as a target `+0xabc..+0xac4`). CONFIRMED (code); field meanings where named in COOP.md.
- **Rate and size**: PAMA 10 Hz or faster on state changes; packed body 0x43 B + 5 B header + trail (1 + 4 + 4 per 64 ms sample) before zlib. INFERRED total about 1 KB/s per player per peer (not measured).
- **Remote player motion (checklist 4)**: no interpolation or prediction code was found in the copy path: each PAMA sets HP / MP / facing and (state permitting) position and velocity directly, and the copy's own DLL keeps running its states between messages (the state byte arrives in every PAMA). INFERRED (absence in `0x824626f0`; the DLL side of a copy was not read). **Lag compensation for targeting**: `0x82440b70(clock, out, member)` returns that member's position from the history at **clock - 0.5 s** (`0x82103838`); used online by the base enemy target point `0x822438f0`, the spawn-zone player test `0x82249ef8`, and enemy / object classes (`0x824c68e8`, `0x824ec708`, 20 more sites). CONFIRMED (code); "so AI sees a remote player where it was 0.5 s ago" is the reading.

## 4. Who simulates what
| Thing | Original (exe) | Evidence | Tag |
|---|---|---|---|
| Own player (input, physics, HP / MP, death, skeleton timer, respawn) | each console for its own player; copies follow PAMA / PADM | `+0x930` gates everywhere; COOP.md "Death and skeleton form" | CONFIRMED |
| Damage to a player | judged on the **victim's** console (local `0x8244bf10`); a copy takes the result from PADM / PAMA (`0x824626f0`) | COOP.md "Death" | CONFIRMED |
| Player shots / souls / subweapons | spawned by the owner's console, sent as PASH; every console replays them (a copy's shot uses the copy's synced INT) | `0x8244ca98`, COOP.md "Bone throw" / "Bone damage" | CONFIRMED |
| **Ordinary enemies** (set.dat / zone enemies without a net-message slot: zombies, skeletons, ...) | **every console runs them itself**: same set.dat, same spawn order, same **net id** (enemy manager counter `+0x288`, assigned at spawn `0x8224c478`; DLL enemies take a block); their AI / Think has no host check; **no position or state stream exists for them** | `0x8224c478` (id), no `0x82441f48` call in the base enemy code (`0x82240000..0x82256000` callers: only the zone spawner `0x82249ef8`, the DLL ctor `0x82250b78`, `0x82254f80`) | CONFIRMED (no stream, ids); "AI runs everywhere" INFERRED from the absence of a host check |
| Damage to an ordinary enemy | only **this console's own player's** hits lower its HP here (`0x82246df0`: attacker = local player -> HP and the outgoing sum `+0x22c`; attacker = a remote player's attack -> **no HP change and no hit reaction** unless `param_8`, which only multi-part DLL enemies pass, `0x82254240`); the ch 3 sums from the others are **applied only to bosses** (`+0xec`, base update `0x82253b50` @ the `+0x240` block; boss classes apply it themselves). **Read 2026-12-07 (M5/35):** Gergoth applies the sum itself in `0x8228fd28` (online and model-ready `+0xf41c`: HP `+0x98` -= `+0x240`, then unless phase 2 `+0xf3c1` HP is raised to max HP x 0.5 = the same 50 % floor as a local hit); Menace in its tick `0x8229e898` (online and skeleton up `+0xf424`: HP -= `+0x240`). The sum is one scalar per enemy (ch 3 has no part field): leg / weak-point multipliers and part HP are worked out by the attacker's console in its own hit routine (Menace vt+0x30 `0x822a98a8`: online, a weak-point break also sends a state message through `0x82441518(10, ..., 0x2c)` after the host check `0x82441b00` / `0x82441f48`, payload not read = INFERRED state sync) | `0x82246df0`, `0x82253b50`, `0x82254240` | CONFIRMED (code). Player-visible consequence INFERRED: two players' hits on the same normal enemy do not add up; each console's copy dies from its own player's damage, and the first death is broadcast (next row). **V's eye** (question 1) |
| Enemy death | the console whose copy dies sends ch 9; every other console kills its copy (enemy vt+0x5c) | `0x82247990`, `0x8224b478` | CONFIRMED |
| Kill credit / Kill Score | the killing console's death scorer credits only its own player (M5/25, RESULTS.md); the ch 9 receivers credit their local player too when it is the enemy's recorded attacker `+0x23c` / owner `+0x238` (`0x8224dbe0`: Kill Score `+0x2b0` += EnemyParam rec+0x18, per-character kill count, boss achievement 4) | `0x8224dbe0`, `0x822478a0` | CONFIRMED |
| Boss damage | pooled: every console sends its players' damage once a second (ch 3), every console subtracts the others' sums | as above | CONFIRMED |
| Boss / named-enemy AI | **host only**: the classes with a net-message slot check `0x82441f48(0x82441b00())` and send their state changes / targets as packs (ch 0xa..0xf, dyn); the others replay them (gergoth.md: "AI runs only on the host"; puppet.md "Online packs") | 168 host-check call sites, all in those classes, the game flow, menus and a few gimmicks (list in the M5/30 task file) | CONFIRMED |
| Spawn-zone respawns | decided by the host, sent as ch 0x10 | `0x82249ef8` | CONFIRMED (sender); client side gap 7 |
| Enemy targeting | each console for its own enemy copies, over all players; remote players at their 0.5 s-old history position | `0x822438f0`, `0x82440b70` | CONFIRMED |
| Enemy stats (N-player scaling) | each console at spawn from the session member count (COOP.md "Enemy stat scaling") | `0x82240538` | CONFIRMED (M5/15) |
| Drops / loot | each console rolls for its own local player (chests: COOP.md "Boss chest" / treasureBox.md; enemy drop `0x82242f18` reads the local player) | V-OBSERVED + those docs | CONFIRMED. **Enemy drop (read 2026-12-06):** `0x82242f18` takes the local player (`0x8245cce8` = the slot whose player has `+0x930 == 1`) for LCK, Thief Rings **and the permission kind** = that player's **current** DLL `vt+0x240()` (character id; `0x823c98b0(item, kind)` for rare and common), never a fixed Soma. A ch 9-killed copy **does** roll: `0x8224b478` calls enemy vt+0x5c; the base enemy vtable `0x821e1500` slot +0x5c = `0x822404d8` (once, guard `+0x1d2`) -> vt+0x98 `0x824ccc48` (tail jump) -> vt+0x88 = the death entry (base `0x82247990`; the class death entries found (`0x82254578`, `0x822555b8`, `0x82260eb0`, `0x8226af80`, `0x82285218`, `0x82290f48`, `0x822a2878`, `0x822bb2a8`) all call `0x82247990`), which calls the item roll `0x82242f18` and the soul roll `0x82243248` for this console's local player. So every console rolls for its own player when its copy dies, killer's console or not. (Whether a copy that already died from HP on this console and then gets a ch 9 for the same enemy runs the death twice was not read; `+0x1d2` only guards vt+0x5c itself.) |
| World events (candles, levers, break walls, switches, chests, push boxes, balance, cells, search light, boss -> maiden) | the console where it happens posts the object message; `0x82377978` relays it on ch 0xe with {object net id `+0x8c`, kind, ms stamp, size}; the others feed it to their copy of the object | message -> kind: 0x209 -> 1 (open / toggle), 0x20a -> 2 / 3, 0x20d -> 4 / 0x20e -> 5 (balance totals), 0x20f -> 6 (erase wall / survival item, 16 B), 0x205 -> 8 (cell impulse), 0x210 -> 9 (cell break batch), 0x104 -> 10 (collect), 0x211 -> 0xb (maiden boss call), 0x214 -> 0xc, 0x215 -> 0xd (boss finished), 0x216 -> 0xe (push box), 0x219 -> 0x10 (search light); not relayed when the sender is a valid object with flag bit 0 unless forced | CONFIRMED (relay); per object: its gimmick doc |
| Stage clock | **each console runs its own** (no clock channel exists); the starts are aligned by the ch 6 barrier (client starts 1 s after the host's go minus half the round trip); penalties: every console counts every skeleton death (local hit `0x8244bf10` and the copy's synced hit `0x824626f0` both add `+0x54`) | channel list, `0x8247d240`, COOP.md "Death" | CONFIRMED (no clock message, start rule); "clocks stay close" INFERRED |
| Stage result | **host only**: a client's game flow ignores its own stage result (`[0x8291d9c8]+0x4c`) except **-3 (Exit Game)**, which ends only that console's stage; the host's `0x8247c050` takes the result and sends it on ch 7; clients end when it arrives | `0x82479998` ~372896..372935, `0x8247d3a0`, `0x8247c050` | CONFIRMED |
| Scores | **each console counts its own** (kills by own attacks, own gold / items, own No Damage flag `+0x4bcc`, own Time Bonus from its own clock) and shows its own; each player's Total travels in every PAMA (table `+0x4bd0`, shown only in Survival) and on ch 8 at the stage-end page | RESULTS.md (corrected 2026-12-06), `0x8243f738`, `0x82420c18` | CONFIRMED |
| Results wait | page 0x25: each console sends ch 8 every 500 ms; waits for all members' done bits; after 30 s the host drops members with no entry | menus/online-results-extras.md | CONFIRMED |

### Co-op regression checks on 2026-12-22

The following messages implement the shared-host model in NC-1. These are our protocol choices. All peers should run the same build. The tests use local ENet peers.

- **Enemy and shot movement.** NetSession._send_enemies compares each host position and the last position sent to that peer with its current 1500 px interest box. A teleport out of range used to leave a harmful copy nearby until the two-second refresh. The host now sends the departure, then culls further far movement. SHOT_NEW establishes the initial shot position, SHOT_DEL retires the cache entry and attach clears both caches. The periodic refresh still repairs packet loss. In shot_sync_test both copies stayed nearby before the fix. Both now leave, stay culled for the next distant change and follow a forced refresh. real_stage_online_test passed HP replication and bandwidth checks on 00_00, 00_01 and 00_05. enemy_objects_sync_test covers host-only effects and shots. With one physics step per multiplayer poll the two delivery probes took 42 and 24 ms on a local run. These figures do not predict internet latency.
- **Boss defeat.** The stage timer reads the focus boss completion flag (0x825950b0, STAGES.md). Gergoth sets it after the death animation (0x82294a98). Replaying a kill on a puppet does not guarantee completion. StageObjects now signals the host decision once. BOSS_COMPLETE sets the guest stage flag and the existing stage update forces the doors open and starts chest appearance. The guest ignores local puppet completion. This keeps HP zero separate from the end of the animation.
- **Arena floor.** The host relays accepted floor messages in order as BOSS_FLOOR with the floor index, stomp or crack byte and impact point. The guest calls the same GimmickFafniFloor.message handler (original 0x207, 0x823b3de0). Generic field resync skips the floor state because direct assignment would bypass tile edits and collider updates. Before the fix boss_progression_test failed the stomp, crack and guest chest checks. Afterward the two peers agree on both quad shapes, their removal, cleared tiles and stage completion. Events from non-host peers are ignored.
- **Mimic.** In chapter 4 a guest could wake its puppet alone. Both opener directions failed mimic_chest_test. CHEST_REQ now reaches the host before the live type 6 branch. A successful wake sends MIMIC_OPEN with the chest and opener indices. Both consoles use the same reveal path and neither queues loot. A missing or removed Mimic retains the ordinary chest path. See enemies/mimi00.md for the PS3 ReceiveMessage check and Xbox 0x209. The offline mimic_exe_test and ordinary net_session_test also passed.

### Unreliable packet budget (2026-12-23)

The old host sent each peer an entire ENEMIES refresh in one message. In shot_sync_test the largest serialized update was 20,896 bytes. ENet warned about unreliable sends above its 1,392-byte MTU. The local payload budget is 1,200 bytes, leaving space for framing.

NetSession._enemy_packets measures the serialized envelope and complete entries, including kill credit and shot look data. It fills one batch at a time in enemy order followed by shot order. Each batch uses the existing ENEMIES format with both lists. A receiver applies it immediately without waiting for any other batch. Missing updates still heal on the existing refresh schedule. The bandwidth counters include the repeated envelopes.

NetTransport.send checks the final serialized size on both ENet and WebRTC. An indivisible oversized message, including a large visual keyframe or gimmick digest, goes through reliable delivery. Such messages can still fragment. Regular enemy and shot batches retain unreliable ordered delivery. No new message tags or lobby version are required.

The same two-peer shot test peaked at 1,200 bytes after batching. It covers the exact boundary, a single oversized entry, mixed lists, interest changes, refresh and removal. The three-peer real_stage_online_test passed the existing bandwidth limits for 00_00, 00_01 and 00_05. These measurements cover application payloads on local peers. They do not measure wire overhead or real internet loss.

### Boss forms and reused actors (2026-12-23)

Dracula in 00_08 has one stage index. The controller delegates hurt boxes and contact damage to its current sibling form. Sending only the controller left the guest on form one. The controller now sends the current phase, target label, completion and the active form's pose in ENEMIES field 11. The guest hides the other siblings and keeps their AI off. A zero-HP form can still be transforming, so the guest rebuilds its grid and glow from the current morph progress. The host alone decides when to switch forms. The final form packs part animation numbers, frames, visibility and offsets, then the guest rebuilds the arm links from the claw positions. The test snapshot measured 744 bytes before the message envelope. The aggregate send warning from this run led to the [packet budget fix](#unreliable-packet-budget-2026-12-23).

Menace in 00_02 keeps five LastBomb slots. When the first zero-HP snapshot already showed S_FADE, the local kill callback overwrote it with S_DYING. Copies now keep the received state. The host still runs the death transition. The existing ready and launch snapshots restore HP, sprite visibility and contact on the same slot.

The direct boss_actor_sync_test covers skipped updates, morph progress, contact, completion and two launches. The two-peer enemy_objects_sync_test jumps to form three, moves a claw without moving the controller, and retires and relaunches one bomb. These tests use controlled host states. The next pass covered the other chapter bosses and both Medusa pools.

#### Boss collision and pooled actors

The host sends the following state in the existing enemy snapshot. Guests use the same local box builders as the host. Region order matters because a player hit carries the index of the struck part.

| Chapter actor | Guest behavior verified |
| --- | --- |
| Puppet Master | Limb points and hand frames rebuild the rotated doll weak region. A switch decision closes it. |
| Menace | Standing changes which body records register. The attack window boosts the specified joints. A broken weak point retains its index. |
| Legion | The shell mask controls collision independently of piece visibility. Core exposure, palette and satellite pose follow the host. |
| Astarte | The sweep adds a contact rectangle and switches the strong hit flag together. |
| Brauner | The death substate closes vulnerability while the painting remains visible. |
| Death | The slam circle can hit while the body is harmless. The guest also receives the phase and room lock. |
| Beelzebub | Each limb has its own offset, visibility and hit record. The hanging chains use the host anchors. |
| Retro Dracula | The blink machines select the head or demon region independently of visibility. The demon contact multiplier follows the host. |
| Ryukotsu | Extra attack rectangles and flags come from the pre-update pass. The body frame can change later in the same tick. |

Only the host schedules zone respawns. A guest used to start the timer for enemies such as Mummy and Nova Skeleton that count from the kill. The Medusa zone could also move its heads on local activation. Normal Medusa heads now carry their alpha and stone variant, so the 127.5 threshold and petrification follow the current occupant. Retro heads carry their vertical offset and contact flags through blink and reuse.

Beelzebub flies and Legion humans use the existing shot variable stream. Their sprite animation alone cannot tell the guest whether the hit regions are active. A fly slot can be reused during the previous fly's fade. Each generation keeps a separate shot id until its own removal.

The direct boss_regions_sync_test and local two-peer enemy_objects_sync_test cover controlled transitions, including a stationary weak-point change and overlapping fly generations. Before batching, the latter run reported an unreliable send of 19,397 bytes against an MTU of 1,392. The tests do not establish behavior under real packet loss. Full fights on separate consoles and audiovisual timing remain open.

### Chest requests and interrupted stages (2026-12-23)

The opener owns its position. The host checks the body centre at press time (GimmickChest.reaches, original region check 0x82372980) and keeps the latest movement snapshot. Previously a duplicate CHEST_REQ moved the remote copy back even when the chest was already open. The two-peer net_session_test reproduced the rewind before the fix. Replaying a request and its response now preserves the newer position and queues one reward. Host requests must match the sender’s roster slot, and only the host sends the opening result. These are Godot transport rules.

Chests use the reliable opening events, outside the generic candle and gimmick digest. The three-peer gimmick_digest_test verifies that separation. A guest can receive the opening while waiting to start (stage_start_barrier_test). After host loss the guest ignores late boss completion and floor messages. Returning to the lobby releases the previous stage’s chest roll references. Both transition checks failed before the fixes in lobby_stage_test. The separate host_loss_test confirms the network notice and no record for an interrupted run. Run the barrier test with a real-time clock because it measures elapsed milliseconds.

### Player copies through death and revive (2026-12-23)

player_form_sync_test runs three ENet peers on 00_00. One client dies wearing the Cape of Invisibility, becomes a skeleton and is revived by the other client, so the Water of Life use passes through the host. Five checks failed on all three consoles before the fixes.

| Rule | Xbox | PS3 twin | Fault |
|---|---|---|---|
| The Cape fade is 0 at once while dead or a skeleton | `0x82452f48` (vt+0x9c, vt+0xa8) | Player::PostUpdateCamouflage `0x1fca38` | The lens material stayed up, was saved as the body material and came back after the revive |
| No body trail on a skeleton | `0x82464e20` (vt+0xa8) | PLAYER::EFFECT::Blur::IsForceEnd `0x5230dc` (IsGrave, IsSkeleton, IsInvisible) | The trail kept running |
| A skeleton is drawn with palette row 0 | `0x82449c30` | not read | Copies used the player's colour row |
| The comrade panel ring shows for a skeleton | `0x825aacd8` | not read | The HUD read a property that does not exist |

The held item icon, the use sound (once per console), full HP and the cleared flag passed before and after. phrase_sync_test covers the phrase wheel. The Dll enemy player record had the same missing property for its skeleton byte; no built enemy reads that byte yet.

### Dropped and overtaken state messages (2026-12-23)

These are faults of our transport, not rules of the original.

- **ENet packet throttle.** When the round trip time rises, ENet lowers a peer's throttle and drops unreliable packets at the sender. After the stage load the host stood at 0 of 32 for both clients: 30 player updates arrived at the host and none or one at the other client in a second. NetTransport._keep_streams now sets the deceleration to 0. enet_throttle_test sends 30 updates each way over a slow local link: 0 to 3 arrived on a throttled side before, 30 after. WebRTC has no such throttle.
- **Full effect state in every message.** The host's player effects and its enemies' effects shared one delta table and each collection erased the other's entries. All 152 of 152 messages carried full state, often above the unreliable budget. Each source now forgets only its own nodes: 2 of 42.
- **Overtaking.** A large VIS keyframe goes out reliable, small updates unreliable, so an older update could free what a newer keyframe had built. VIS now ends with a number that rises per sender. An older message is not applied, except that a late keyframe still builds a replica the newest message lists. Clients without the number are accepted.

The last two are covered by attack_visual_sync_test. Local peers only; not measured on a real internet link.

### Attack effects of other players (2026-12-23)

Ours, not rules of the original. attack_visual_gaps_test puts each object on the client and looks for it on the host. These did not show before:

- **Classes defined inside another script** (Sniper soul arrow, Merman soul water, Spittle Bone soul flame, many particles). They have no path of their own. NetVisuals._outer_path finds the loaded character script that holds them, once per class.
- **Player shots that reuse an enemy script** (Yorick, Specter, Cave Troll and Mummy souls, Indra's arcs, the Daybreak ghost) when a client cast them. CharacterSpells._add_shot and AttackFx.tag mark them.
- **Line trails, edge ribbons, Charlotte's fire trail and Sickle Moon sparks.** Trails cross as one packed list: 30 points take 512 bytes, 1,844 before.
- **Replicas kept hidden.** A replica stayed hidden when its owner held any object that cannot cross, needed or not. That hid 11 of the 20 classes that draw themselves, flame blobs included. Generators, stage data, materials and the attack walker no longer count, and each script lists the rest in NET_SKIP.
- **Parts found by name.** Godot does not accept a generated name for another node, so a replica built such a part again with every message. NetVisuals._part now keeps a map.
- **Movement dust.** A copy starts the dust of the slide, back-dash and heavy landings from the state it is sent.

**Self-running effects** (const NET_RUNS, so far FxBlob) are sent when they start and then run by themselves on every console. Before, enemy flame blobs alone took up to 25 KB in every message, all reliable, and other reliable messages waited up to 2.9 s behind them.

**Dual Crush unions** are not streamed. As in the original (PASH, section 3) every console runs the object itself: UNION carries the slot, move, side, partner and push point, the copy hits nothing. Streamed, an Aura Blast took about 1 MB a message. union_visuals_test runs all nine moves on three consoles: same class, place, drawing classes and length (within 12 frames). The Megiddo dome, also Dracula's, now draws in one call per pass: 10 ms to 2 ms a frame, same picture (one pixel of 921,600 differs by more than 2 of 255).

**Sounds of a copy.** An effect that sounds when it is built (Heaven's Sword's flare) did so again as a copy, and the other console announced it as its own player's: four plays on two consoles instead of two. A copy built from the stream is silent now (Player._streamed), its owner announces the sound. Building all 61 streamed effect classes bare raised no script error.

The test sweeps every drawing class outside the unions. A render of four of them beside their replicas matched. Still missing on the other console: the dust of the Belmont arts.

### Cost and lost messages (2026-12-24)

Ours. Measured on the host with two guests on 00_00, 00_01 and 00_05, headless on V's PC:

| Part | Before | After |
|---|---|---|
| Gimmick digest, one tick every 2 s | 8.0 to 8.5 ms | 1.1 to 1.3 ms |
| Collecting enemy effects, every state tick | 0.6 to 1.2 ms | 0.1 to 0.4 ms |
| Whole state tick, median | 1.5 to 2.2 ms | 1.0 to 1.2 ms |

Both read the property list of every object each time. StageObjects.script_vars keeps the names per script. An enemy's afterimage trail now goes out only while a guest is within 1,500 px of the enemy, like its other parts.

An enemy change went out once, unreliable. When the message with a death or a last step was lost, the guest waited for the 2 s refresh. A change that nothing follows for 4 state ticks is now sent once more. Sending it again at once cost 5 to 7 % more bandwidth, because every animation step went out twice. enemy_stream_loss_test drops such messages.

### Bad links and needless repairs (2026-12-24)

Ours. bad_link_test plays 00_00 with 60 to 140 ms delay each way and 5 % of the unreliable messages lost. After 12 s of fighting, levers, candles and a penalty, both consoles agree on enemies, gimmicks, clock, player copies and shots (seven seeds). It delays delivered messages inside one process; a real connection is still unproven.

The 2 s gimmick digest compared values that belong to each console: clouds, animated decoration, the nudge count of a cell and a frame number. On 00_02 an idle guest asked for about 68 nodes with every digest, 12.5 KB/s of reliable answers, and its cell walls were set back each time. These classes now name what is shared in NET_VARS. gimmick_quiet_test checks 00_00, 00_02 and 00_03. In an idle sample of every stage only moving traps (guillotine, fire pillar, spiked ceilings, lightning) still ask now and then; 00_06 sent no digest in that sample.

### What a guest may send (2026-12-24)

Ours. NetSession._may_pass checks every message before it is handled or relayed. A guest listens to the host only. The host accepts the message types in SHAPES, with finite numbers and the right field types, and only about the sender's own slot (OWN). Sprite and effect entries are checked field by field, and a replica can only come from the effect folders. A member that greets again is ignored; before, it was refused and kicked. An unknown character becomes Soma.

packet_fuzz_test sends 120 garbage messages of each of 41 types and spoilt copies of real ones. Before, garbage in the lobby raised 113 script errors and the stage never started. Now there are none and play goes on. The contents of attack records and effect variables are not checked in depth.

### Enemy sounds (2026-12-24)

The original runs ordinary enemies on every console, so everyone hears them. Our guests heard only what their own console plays: hits they land, deaths, and shots that sound when they appear. Attack cues, boss voices and everything a shot plays later stayed on the host.

The host now hands on what an enemy plays in its think or on a hit (SePlayer.enemy_scope) and what its shots play (SePlayer.enemy_play, enemy_loop). ENEMY_SE carries the cues of one state tick to each guest within 1,500 px, ENEMY_LOOP starts and stops a loop with its owner. Attacks and unions that every console runs are left out. A guest drops a cue it played itself within 0.2 s and 96 px, and the other way round. In a 24 s sample on 00_01 this took about 700 bytes a second. enemy_sound_sync_test covers it; the hit sounds of another player's attacks are still not sent.

### Holds (2026-12-23)

The Imp possesses, the Succubus kisses and Asyu charms on the host, which marked only its copy of a guest. The guest kept control and lost no HP, and the escape presses were read from the host's pad. The original sends the Imp's latch and stop as net messages (abort `0x8232a738` on channel 0xf, receiver `0x8232aee8`; PS3 Imp::SendBrainwashData, SendBrainwashStopData). The Succubus and Asyu messages of the original were not read.

HOLD tells the guest's console who holds its player and to which side it is driven. DRAIN makes that console take a kiss with its own equipment. HOLD_STOP reports the tenth press. An enemy lets go of a member that leaves. The layouts are ours. player_hold_test failed 9 checks before and none after.

### Clock values out of order (2026-12-23)

CLOCK goes out unreliable at 2 Hz and reliable on an event. An older value that arrived after a penalty took it back, or stopped the clock, until the next one. A client now ignores a value smaller than the last (host_clock_test).

### When a member leaves (2026-12-23)

The original posts the notice to the member's object and does not remove it in that path (section 6). Its HUD panel stays too, as ours does. In the PS3 demo GameSequence::Internal::releasePlayer(uchar) and destroyOthersGauge(uint) would remove one player and one gauge, but no call and no pointer leads to them, while playerLeaveCallback is installed through the TOC (checked 2026-12-24; the Xbox twins of the two were not looked for). We hide the copy, so nothing may react to it. leaver_inert_test covers three consoles in co-op and in Survival:

- Dual Crush: the leaver's record is cleared. Before, a partner waiting in READY stayed there for good, unable to act or be hit.
- The copy is no Dual Crush partner and no Water of Life target, stands on no floor or switch, and is parked outside the stage once the notice ends. Late packets are ignored.
- Survival: the attacks its console recorded end. A held one had no end without its owner's release.

## 5. Stage start
1. Lobby (ch 5) and the host's start data (ch 4: chapter, Hard, a 16 B key / seed) — MENU_REFERENCE.md.
2. **Barrier** `0x8247be48` (game flow): a client sends ch 6 {ms clock} plus its loadout (ch 2) and re-arms after 1000 ms (so it repeats every second until the host goes); the host waits until every other member has sent ch 6 (`+0x11`) or has left (`0x82441be0` == -1 marks it gone, `+0x10`), then sends ch 6 + its own ch 2 and starts. A client receiving the host's ch 6 (`0x8247d240`) starts at **now + 1000 - min(RTT, 2000) / 2 ms** (RTT = member vt+0x20), game-flow state 7. CONFIRMED.
3. Every console builds the same stage, spawns the same enemies with the same net ids and its players in roster order (COOP.md, `0x8245cfa0`).

## 6. Host loss, player drop, late join (checklist 6)
- **No game-level host migration.** In the lobby, losing the team shows "The team has been disbanded." also **"when the client would become host"** (network error table `0x82442670`, MENU_REFERENCE.md "Losing the team", M5/19 CONFIRMED). In a stage, the game flow checks every frame (states 6..11, online): signed out of LIVE (`0x824420f0` false) or a session error (`[0x829034c8]` / `[0x829036a4]`, e.g. a failed send `0x82441710` sets 0xf) -> the error code goes to the lobby record `+0xf8 / +0xfc`, stage-flow `+0x9c` = 1 -> state 12 (stage end) -> the network error notice (page 0x2b / 0x2c, menus/network-error.md). The session library does contain the LIVE migrate call (`0x8278b708` -> `0x827c9120`, XSessionMigrateHost), and HarmonyRecomp implements it, but nothing in the game layer re-elects a host or hands host-only state (boss AI, zones, result) to another console. CONFIRMED (lobby text rule, stage check); "migration is library-only, never used to continue a stage" INFERRED (what the library's migrate step is triggered by was not read).
- **Host-loss screen flow: the notice replaces Results** (read 2026-12-06 for M5/35 MA-3, CONFIRMED). (1) The check above (`0x82479998`, top, states 6..11 only) writes the error code (`[0x829034c8]` / `[0x829034cc]`, or 0xffffffff / 0xffffffff when signed out) into lobby record `+0xf8` / `+0xfc` and sets stage-flow byte `+0x9c` = 1, then state = 12. (2) State 12 (`0x8247ae40`, jump table `0x821df530`, base `0x82479be4`; state 17 = `0x8247b3b8`, 18 = `0x8247b45c`) reads the stage result: online it copies `[0x8291d9c8]+0x4c` into stage-flow `+0x94` only when non-zero; result **0** -> state **17** directly with **no result splash** (splash kind stays -1, the `0x825a2a60` splash object is not made), stage-end kind save `+0xfbc` = **0**, and the session-record / stats write block (`0x824021f8` .. `0x8247d6c8`) is skipped (it needs a non-zero kind). Result 1 / -1 / -2 / 2 / 3 / 4 / -3 / -4 go to states 13..16 / 19 with their splash. (3) States 17 / 18 fade out; state 18 adds the Time / No Damage bonuses only for a result > 0 and writes the best-time / best-score records and calls `0x82476960` only for result 1 or a negative result, so result 0 writes **no record**. States 20..22 tear the stage down and the task returns 0. (4) The stage task's end callback `0x8247ec70` (online session task table `0x82202eb0`, next to the task update `0x8247ee40` at `0x82202ec0`) chooses the next page: lobby record `+0xf8 != 0` **or** session error `[0x829036a4] != 0` -> session task state **7** -> `0x82417900(book, 1)` = **page 0x2b** (riffle) -> 0x2c (notice); only with neither set -> state **5** -> book start page **0x25** (Results). So a client that loses the host mid-stage **never enters page 0x25**: no splash, no bonuses, no Results, no record, straight to the network notice after the stage fade. The same callback test also sends a session error that appears **after** the result (states 12..22, outside the stage check) to the notice instead of Results (the splash and record of that result have already run then). Stage-flow `+0x94` being 0 at the jump (no result yet) is INFERRED from the flow: a result in state 11 moves the flow to 12 at once, so states 6..11 have none; its init was not traced.
- **Result -4 is NOT a network drop.** It is set by the stage timer `0x825950b0` only when save `+0xfc8` (= **replay playback**, menus/loading.md: page 0x23 = replay start sets it) and the film object `[0x8291d9c0]` reports an error (`+4`: bit 4 = film marked broken, `0x824768e8` from the pause rows; bit 8 = the playback check of the local player's input mode / state / position bytes failed, `0x82476de0`). So -4 = "replay out of sync / film broken". CONFIRMED (corrects COOP.md / FACTS / RESULTS.md, which read `[0x8291d9c0]` as a network object and `+0xfc8` as "client").
- **Player drop** (member leaves mid-stage): the session's leave callback `0x8247d450` removes the member from the team list (`+0x11c`) and posts object message **0x116** to that player's object -> speech bubble "%s has left the team." (text 0x100174, `0x82461670`). The player object itself is not removed by this path (INFERRED from `0x8247d450`; its copy simply stops receiving messages). Enemies already spawned keep their stats; new spawns use the new member count (COOP.md "Enemy stat scaling"). After a host leaves, the clients hit the stage-error path above. CONFIRMED (callback, bubble).
- **Late join**: no in-stage join path was found: players are built at stage load from the roster, the ch 6 barrier only waits for members present at the start, and joining is a lobby action ("Finalize closes the team to joiners", FACTS). The co-op session's LIVE flags (join-in-progress disabled or not) were not read: the session library builds them (`0x827861d0` area); the solo stats session uses 0x706 (stats + invites / presence / join-in-progress disabled, `0x82442f00`). INFERRED: no late join.

## 7. warpFrame remote view (checklist 5)
The warping console rewrites its own body sprite (frame / layer / depth / additive / scale / rotation) locally ([gimmicks/warpFrame.md](gimmicks/warpFrame.md) "Save / online"). The player stream carries none of these: PAMA has no sprite-frame, layer, scale or rotation fields; it carries the **input-mode bit 4** (`+0x94c == 3`, `0x82461f50`) and the position. A remote console therefore sets the copy's input mode to 3 (`0x824626f0`), keeps drawing the copy's normal body (its DLL state from the state byte) and then sees the position change at the next PAMA after the teleport: **a jump, no swirl** (the copy's draw is not touched by warpFrame on that console, which has no online slot). CONFIRMED (fields sent / applied); what the input-mode-3 call `0x82464870(+0x9e0, 1)` changes on the copy's look was not read (gap 6).

## 8. Gaps (named, with what was tried)
1. **Normal-enemy damage not shared** (section 4) is a code reading; whether players see it (each player must deal the full HP alone, the first copy to die kills it everywhere) is not V-observed. Tried: every `0x82246df0` caller (`param_8` only from `0x82254240`, multi-part DLL enemies) and every `+0x240` reader (base: boss only; the others are boss classes). Question for V.
2. Session library internals (`0x82786000..0x8278f000`): when it calls XSessionMigrateHost, and the co-op session flags. Tried: callers of the migrate wrapper (one function, reached from six library steps); not traced further.
3. Per-field meaning of ch 4 / ch 5 / ch 2's stat block, PARC, and PAMA's `+0x2c..+0x36` / `+0x48` / `+0x49` / `+0x58` / `+0x5c`: read as offsets only.
4. The class layouts of ch 0xa..0xf / dyn: only Puppet Master's is in its doc; the rest per class (enemy docs list them as M5 online branches).
5. Mesh vs star at the session object (vt+100) level: game layer only.
6. `0x82464870(+0x9e0, 1)` on a copy entering input mode 3 (warpFrame look on the remote side).
7. Whether a client's spawn zone also spawns by itself (the ch 0x10 receiver `vt+0x4c` and the client branch of `0x82249ef8` were not read).
8. ~~Whether enemy vt+0x5c (the ch 9 remote kill) runs the drop roll for the local player.~~ Resolved 2026-12-06: yes, via vt+0x98 -> vt+0x88 -> `0x82247990` (section 4 "Drops / loot"). Not checked: DLL enemies (wrapper `0x82252a68`) and classes that override vt+0x5c / vt+0x98 themselves; only the base vtable and the eight death entries above were read.
9. HarmonyRecomp `generated/` not grepped (same code as the decompile); its README and `src/netplay/` were.

## 9. Ours vs the exe (builder fix list)
Our design (COOP.md "Session design", "Prototype", "A real stage online") was written before this read. Differences, each with the exe rule; items marked **(design)** change the architecture and need V's call before anyone builds them (DECISIONS.md if kept).

| # | Ours | Exe | Action |
|---|---|---|---|
| NC-1 | Host runs every enemy; clients show puppets from a 30 Hz snapshot stream (ENEMIES, interest 1500 px) | every console runs ordinary enemies itself, no enemy stream; host-only AI only for bosses / named classes (state packs) | **(design)** keep ours (robust on real networks, already audited) and record it in DECISIONS.md, or move ordinary enemies to local simulation. V's call |
| NC-2 | All hits on an enemy go to the host (HIT), HP shared | normal enemies: only the console's own player's hits count, no sharing; bosses: damage pooled once per second | **(design)** with NC-1. If V confirms gap 1 in play, our shared HP is an easier game than the original |
| NC-3 | Enemy death: host's kill replayed on puppets | first console whose copy dies broadcasts ch 9; receivers kill theirs and credit their local player if it is the enemy's recorded attacker | ours matches in effect; **credit is NOT killer-only yet**: our `own_hit` is sticky (set by any local hit, never cleared), so with shared HP every console that hit the enemy is credited (M5/35 F-2, fix MA-2) |
| NC-4 | One host clock streamed at 2 Hz (CLOCK) | each console runs its own clock from an aligned start (host go + 1000 - RTT/2 ms); penalties counted on every console from the synced skeleton deaths | keep the host clock (V: small lag fine). **Not equivalent today:** a client's skeleton death never reaches the host's clock, so the -3:00 is lost (M5/35 F-3, fix MA-1; the exe counts every skeleton death on every console). Optional: align the client start by RTT/2 + 1 s like the exe (M5/35 MA-7 barrier) |
| NC-5 | `END` result from the host; client -4 when the host vanishes; client Exit = leave | result from the host (ch 7), a client's own -3 Exit ends only its stage; host loss -> stage end + network error notice ("The team has been disbanded." / "Network error."), **not** a -4 result | fix: drop "-4 = host lost"; on host loss end the stage and show `NetworkNotice` with the exe reason (16/556 when the host left); -4 stays replay-only (replays are cut, DECISIONS) |
| NC-6 | Pause Exit online: host's Exit aborts for everyone (-3 broadcast), client's Exit leaves (INFERRED, V unsure) | the host's own -3 goes through ch 7 like any result, so **everyone ends with -3**; a client's -3 ends only its own stage (it leaves) | ours matches; upgrade the FACTS line from INFERRED to CONFIRMED |
| NC-7 | Per-player scores; Results "Players" list | per-player counters on each console (= ours); each Total in every PAMA and in ch 8 (500 ms on the stage-end page); the table is shown only in Survival | done 2026-12-07 (M5/35 MA-9): `STAGE_END` (stage_end_wait.gd) is the ch 8 equivalent and feeds the Results "Players" list, which stays our addition; the `SCORE` message is gone |
| NC-8 | Player stream 30 Hz, star through the host (relay) | PAMA 10 Hz + on state change, events as separate messages, full mesh, zlib | keep ours (star needed for NAT / WebRTC); optional: send PLAYER on state change too |
| NC-9 | World events through the host (WORLD_REQ -> WORLD) + GIM digest | the acting console relays the object message to all directly (ch 0xe) | keep ours (same effect; host ordering is stricter) |
| NC-10 | Zone respawns: host's puppets (`reset()`) | host decides and sends ch 0x10 | matches |
| NC-11 | Enemy targeting on the host over current copy positions | each console over the players' 0.5 s-old positions (remote) | no change needed while NC-1 stays (host targets on its own copies) |
| NC-12 | Member leaves mid-stage: copy hidden | team-list removal + bubble "%s has left the team." over that player; copy not removed | add the bubble (text 0x100174) on the leaver's copy before hiding it |
| NC-13 | Late join refused | no in-stage late join | matches |
| NC-14 | warpFrame swirl only local | same: remote sees input mode 3 and a position jump | matches (check our copy jumps, no swirl) |
| NC-15 | M5/24 scaling = session member count at spawn | same (M5/15) | matches at stage load; after a member leaves co-op never uses the smaller count (`members_fn` wired for Survival only, M5/35 MA-5) |

**Added by the M5/35 audit (2026-12-06, roadmap M5/35; all CONFIRMED rules, mechanism ours):**
| # | Ours | Exe | Action |
|---|---|---|---|
| NC-16 | no stage-start barrier: each console builds and starts alone | ch 6 barrier: clients repeat {ms clock} every 1 s, the host waits for every member, clients start at now + 1000 - RTT/2 (section 5) | MA-7 |
| NC-17 | phrase wheel bubble / voice only on the sender's console | ch 0x11 {index, id} to all, every console shows the bubble over that member (`0x8247d630`) | MA-11 |
| NC-18 | a client's skeleton death adds no -3:00 online | every console counts every skeleton death (local + copy hit) | MA-1 |
| NC-19 | after a leave: all-dead never fires for an alive leaver, scaling count not reduced, other clients never told, no bubble | team list shrinks (`0x8247d450`), "every present player", new spawns use the new member count | MA-4 / MA-5 |
| NC-20 | enemy drop rolled with Soma's kind for every character | each console rolls for its local player (V-OBSERVED: current character's pool) | MA-6 |
| NC-21 | host loss in a co-op stage ends with result -4 -> Failed splash, Results, record write | stage-flow state 12 + network notice, no result | NC-5 / MA-3 |

**Status 2026-12-14 (M5/36 C5):** NC-5 = MA-3 and NC-12 = MA-4 are **built and tested** (`tests/net/host_loss_test.gd`, `tests/net/leave_notice_test.gd`, green 2026-12-14); likewise NC-3 (MA-2 `kill_credit_test`), NC-4 (MA-1 `skeleton_penalty_test`), NC-15 (MA-5 `member_left_rules_test`) and NC-16..21 (MA-7, 11, 1, 4 / 5, 6, 3). The "Action" cells above are the original wording. Still V's call, nothing built: NC-1 / NC-2 (enemy model, shared HP interim).
