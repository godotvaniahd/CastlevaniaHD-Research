# Player attack contact audit

Run `tools_ext/py/python.exe -I tools/player_contacts.py` from the root with rebuilt JSON and Godot imports. Matrix uses zero-based file rows. Attributes and signed blow describe the input row. Reference and Godot columns describe the selected contact after known overrides. Frames are rounded at 59.94 Hz. Match covers the three compared columns only. Unprobed rows have only a mechanical table projection. A row can be passive, unused or a spawner. No hit count follows from this inventory.

## Animation contacts outside the item tables

PS3 GetAnimeAtkParam writes 50 at output +0x14 in all 12 base bodies (Soma 0x9b04, Fuma 0x55bc). DllFuma 0x680 calls the base at 0x5418 then skips its overrides for skeletons. Compare Xbox 0x83641238 calling 0x836440b0, and Soma 0x830a63d0. The selector at +4 maps through 0x821ca1e4. SetCollision (PS3 0x202530, Xbox 0x8244ac5c) adds 0x20000 for nonzero blow and stores the positive value at player +0x18. Vectors below are raw region inputs.

| Contact | Original and corrected mask | Blow and vector | Previous Godot | Regression |
|---|---|---|---|---|
| Base straight 0x2d | 0x80020044 | 50 (0,1) | hand speed and direction, replay 0x20040 | kick_hit_test, survival_replay_test |
| Base angled 0x2e | 0x80020044 | 50 (facing,1) | hand speed and direction, replay 0x20040 | shared branch, Fuma angled fixture |
| Living Fuma straight 0x2d | 0x80020024 | 50 (0,1) | blunt, hand blow | shared selector and straight branch |
| Living Fuma angled 0x2e | 0x80020024 | 50 (facing,1) | blunt, hand blow | fuma_test left kick |
| Living Fuma spin 0x20 | 0x80020024 | 50 (facing,0) | blunt, hand blow | fuma_test double jump with 50% slash resistance |

Player._kick_touches now passes the animation blow to CharacterAttack.hit_targets and HitCheck.mark_attack. EnemyBase.receive_hit applies the selector through CvDamage. AttackReplay.record_body carries the same mask through ReplayVictim to Pvp.victim_hit. The network fixture checks the remote mask and HP loss for the ordinary kick. The three-console survival_replay_test also relays Fuma from client C through the host to B with actual clips 7, 12 and 13. All three deliver one record per repeated call, slash mask 0x80020024, owner slot 2, the expected power and 0.1668 / 0.1 s interval, HP loss on B and cleanup on animation change. This tests the transmitted interval, not successive post-invulnerability hits. [Skeleton form](../COOP.md) blocks entry to the kicks and has no spin attack.

## Evidence and scope

The [Puppet Master test](soul/puppet-master.md) uses a full Player and an overlapping receiver. The generator requires both local swaps to finish without a contact and the Skeleton control to hit. Current totals are 326 matches, three non-contacts, 19 unprobed and zero mismatches among the sampled fields.

PS3 EBOOT compiled getters first. Attribute / signed Blow pairs at 5509c0 / 551140 (subweapon), 5297e0 / 5298e0 (martial), 527b4c / 527c4c (dark magic), 5289d8 / 528ad8 (spirit), 526cc0 / 526dc0 (beast), 52b618 / 52b718 (union). Glyph and soul blow 553120 / 552c20 and weapon 5549bc sign extend halfwords. Xbox patched bodies below decide gameplay.

- Player shots. 82534a18 and player DLL shell 8248e1c8 store 82533088 at +b0, 82533878 at +110 and 82533c60 at +114. Ordinary player base 80000002. Bits 0..7 shift by five, bit 8 unused, 9..11 shift by four, 12 maps to 800000. Negative blow from 82533418 sets 20000, magnitude goes to +18 for a valid player shot. Category 9 additionally sets 200000. No special -1 case after negation. Possession changes the owner branch. Full masks in hex preserve every bit for comparison.
- Hand swing. 8244a450 calls 8246c7d0. Nonzero signed blow sets 20000, only positive speed survives. Both Custos hands had 65236 instead of zero. Refreshing speed with flags also fixes stale starting Axe speed. Weapon and weapon skill columns compare the payload helpers only, excluding region prefixes. Body arts use 82451758, player base 80000004 and an extra 100000 on Sliding Kick. Uppercut inherited the equipped speed before the fix. The martial probe exercises helper outputs even for evasions.
- Shanoa. Seven glyphs had zero speed. Grando adds 8 after the builder, giving 8002020a. Maria and Yoko also lost eight speeds. PS3 ShotAxe 6fd368 reads +1a8/+1ac. Xbox 82498ea8 sets 8 and 824990f0 preserves it on both player axes. The subweapon probe calls BelmontSubweapons._configure for all 20 rows, which previously sent only element and strong bits. Neutral stage helpers remain separate.
- Alucard. PS3 73b8d0 and 73c9a8 pass (2,1) and (2,4). Xbox 82547580, 82547228 and 8253cc98 select those rows. Tap flames load (2,2) at 824d8640. Held Hellfire uses Dracula. All lacked flags and speed. Charlotte uses the tag helper in the probe. Piercing Beam and Nova Skeleton use glyph 3 at 8250c350. Sea Demon selects Ice Fang. Zhu Que selects Axe without the Axe class target bit.
- Soma. The probe casts level one and samples the last object, forcing arrows, flames, water and flies. Gergoth, Axe Knight, Sniper, Spittle Bone, Une, Fleaman and Merman previously delivered zero masks. Player arrows skip the enemy bit at 82497c10. Water uses (8,9) at 824f7098. Buer uses Une at 82516b28. R. Skele-Dragon overrides 15 frames via dllshotSoulFCwhitedra vt+16c with 0.75 minus 0.05 per level above one. Guardians sample one child, including Death's scythe.
- Skeleton. PS3 SkeltonBone 6fb048 calls 5838dc, tests mode 2 at 6fb190 and adds 8 at 6fb274. Xbox 8249dd88 uses soul 23. Local damage used zero and the replay victim used zero despite object 80000009. Correct ordinary / Survival values are 80000042 / 8000004a, blow 150. Skeleton form shares this path. ReplayVictim now gets the same mask.
- Resolution. CharacterSpells and SomaGuardian call HitCheck.mark_attack before receive_hit. Previously spells omitted the owner and guardians skipped the marker. PS3 Imp::OnHitCallback 105a20 and Xbox 8232a690 / 8231c6f8 resolve the attacking player through 82248c48 (shot +a4). Tests assert the owner and speed on a Bat and a bone. UnionObject forwards the corrected mask via CharacterAttack.hit_targets. No additional damage multiplier is assumed from the union bit.

Open verification work
