# Equipment table (all weapons, armour, accessories, use items, subweapons)

Source: `assets/json/weaponset_named.json`, `guardset_named.json`, `useset_named.json`, `subweaponset_named.json` (rebuild output; names and descriptions from the text tables). Row numbers are record indexes within each set, not global item ids (see `docs/DATA_TABLES.md` section 4 and `docs/ITEM_CATALOG.md`).

Only the fields marked as documented have a known meaning. Other columns are raw field values, not yet decoded:
- weapons: item type = u32 at rec+4 = `o04:o06` (low half `o06`; axes 9, katanas 8, swords 4, knuckles 10, shield 14), `o1c` = ATK (the earlier `o04` / `o0c` readings were wrong: `o0c` is the hit-registration u16, Axe 200), `o24` = MP cost (documented in `docs/DATA_TABLES.md`). Stat bonuses while equipped, each hand (a two-hander once): `o0e` STR, `o10` INT, `o12` CON, `o14` MND, `o16` LCK, `o18` HP, `o1a` MP; `o20` DEF (`0x8245df78`, `0x8245aa88`, CONFIRMED). Rows with a bonus and the Godot gap: PLAYER_SYSTEMS.md 9, PSY-1.
- subweapons: `o10` = MP cost (confirmed against the post-patch list in `docs/DATA_TABLES.md`).
- armour, accessories and use items: all raw; their stat and effect meanings are open (see the open tasks listed in the doc footer).

## Weapons (135)

| idx | name | type o04 | attack o0c | MP o24 | description |
|---|---|---|---|---|---|
| 0 | Death Scythe | 0 | 200 | 0 | Scythe used by Death to gather souls. |
| 1 | Golden Axe | 0 | 200 | 0 | Axe, crafted from gold, with astounding destructive power. |
| 2 | Great Axe | 0 | 200 | 0 | Huge war axe. It is exceptionally heavy. |
| 3 | Bhuj | 0 | 200 | 0 | Heavy war axe. |
| 4 | Battle Axe | 0 | 200 | 0 | Double-edged axe designed for combat. |
| 5 | Axe | 0 | 200 | 0 | Heavy single-edged axe. |
| 6 | Muramasa | 0 | 100 | 0 | Sword with a macabre reputation. |
| 7 | Yasutsuna | 0 | 100 | 0 | Doujikiri Yasutsuna, a sword said to have cut off a demon's arm. |
| 8 | Osafune | 0 | 100 | 0 | Japanese sword with the full name of Bizen Osafune Nagamitsu. |
| 9 | Kunitsuna | 0 | 100 | 0 | Onimaru Kunitsuna, a sword said to have slain Oni demons. |
| 10 | Masamune | 0 | 100 | 0 | Famed Japanese samurai sword. |
| 11 | Kotetsu | 0 | 100 | 0 | Sword named after the legendary swordsmith, Nagasone Kotetsu. |
| 12 | Katana | 0 | 100 | 0 | Traditional sword used by samurai. |
| 13 | Blunt Sword | 0 | 100 | 0 | Sword with a dull cutting edge. |
| 14 | Takemitsu | 0 | 100 | 0 | Bamboo sword. |
| 15 | Confodere | 0 | 100 | 0 | Rapier glyph. |
| 16 | Alucard Sword | 0 | 100 | 0 | Alucard's favorite sword. |
| 17 | Valmanway | 0 | 100 | 0 | Sword whose name means "Blessed Wind." |
| 18 | Kaladbolg | 0 | 100 | 0 | Demonic sword tempered by faeries. |
| 19 | Badelaire | 0 | 100 | 0 | Sword whose power increases based on your total play time. |
| 20 | Burtgang | 0 | 100 | 0 | Sword blessed by divinity, designed primarily for defense. |
| 21 | Mystletain | 0 | 100 | 0 | Sword hewn from the wood of a divine tree. |
| 22 | Fragarach | 0 | 100 | 0 | Demonic sword in the shape of a cross. |
| 23 | Gram | 0 | 100 | 0 | A deadly aura surrounds this  infamous blade. |
| 24 | Ice Brand | 0 | 100 | 0 | Demonic sword that freezes all that it touches. |
| 25 | Laevatain | 0 | 100 | 0 | Intensely hot sword that scorches everything it touches. |
| 26 | Joyeuse | 0 | 100 | 0 | Extravagantly beautiful sword. Quite valuable. |
| 27 | Hrunting | 0 | 100 | 0 | Frightening sword that contains venom in its blade. |
| 28 | Agni's Flame | 0 | 100 | 0 | Flaming blade of the fire god Agni. |
| 29 | Indra's Light | 0 | 100 | 0 | Lightning sword of the storm god Indra. |
| 30 | Holy Sword | 0 | 100 | 0 | Blessed cross hilt, strong against undead creatures. |
| 31 | Mormegil | 0 | 100 | 0 | Dark blade, strong against holy foes. |
| 32 | Rahab's Frost | 0 | 100 | 0 | Icy blade made from the fang of the water-dragon Rahab. |
| 33 | Harper | 0 | 100 | 0 | Weapon legends say was used to killed Medusa. |
| 34 | Vorpal Blade | 0 | 100 | 0 | Slices cleanly through enemies. |
| 35 | Sword of Hador | 0 | 100 | 0 | Sword with a hilt crafted to resemble a red serpent. |
| 36 | Talwar | 0 | 100 | 0 | Curved Indian sword. |
| 37 | Jagdplaute | 0 | 100 | 0 | Elegant yet deadly sword. |
| 38 | Bastard Sword | 0 | 100 | 0 | A standard blade. |
| 39 | Damascus Sword | 0 | 100 | 0 | Superior sword that never loses its razor-sharp edge. |
| 40 | Bekatowa | 0 | 100 | 0 | Plain, easy-to-wield war sword. |
| 41 | Broadsword | 0 | 100 | 0 | A simple sword, often used by mercenaries. |
| 42 | Saber | 0 | 100 | 0 | Light sword used by cavalry riders. |
| 43 | Cutlass | 0 | 100 | 0 | Standard cavalry sword. |
| 44 | Scimitar | 0 | 100 | 0 | Curved, single-edged sword. |
| 45 | Gladius | 0 | 100 | 0 | Sword used in ancient Rome. |
| 46 | Long Sword | 0 | 100 | 0 | A common type of sword. |
| 47 | Alucart Sword | 0 | 100 | 0 | Resembles a certain family heirloom... |
| 48 | Milican's Sword | 0 | 100 | 0 | Sword that sometimes turns those it strikes to stone. |
| 49 | Short Sword | 0 | 50 | 0 | Standard sword with a short blade. |
| 50 | Tyrfing | 0 | 50 | 0 | Dark, cursed sword. |
| 51 | Mach Punch | 0 | 50 | 0 | Enables punches to be thrown at the speed of sound. |
| 52 | Fist of Tulkas | 0 | 50 | 0 | Blessed by Tulkas the Valar. |
| 53 | Whip Knuckle | 0 | 50 | 0 | Enables quick, whip-like punches. |
| 54 | Kaiser Knuckle | 0 | 50 | 0 | Imbues knuckles with divine rage. |
| 55 | Jewel Knuckles | 0 | 50 | 0 | Jewel reinforced knuckles. |
| 56 | Cestus | 0 | 50 | 0 | Hard knuckle guards worn by ancient boxers. |
| 57 | Blue Knuckles | 0 | 50 | 0 | Specially designed for devastating uppercuts. |
| 58 | Brass Knuckles | 0 | 50 | 0 | Metal weapon that adds sting to your punches. |
| 59 | Knuckle Dusters | 0 | 50 | 0 | Iron-studded brass knuckles. |
| 60 | Mjollnjr | 0 | 200 | 0 | Mighty hammer of the thunder god. |
| 61 | Morning Star | 0 | 200 | 0 | Club with a vicious, spike- studded head. |
| 62 | Moon Rod | 0 | 200 | 0 | Scepter adorned with lunar markings. |
| 63 | Holy Rod | 0 | 200 | 0 | Scepter anointed with divine power. |
| 64 | Star Flail | 0 | 200 | 0 | Flail topped with spiked balls. |
| 65 | Mace | 0 | 200 | 0 | A large club. |
| 66 | Silver Gun | 0 | 100 | 0 | Shoots silver bullets that have been ritually blessed. |
| 67 | Throwing Sickle | 0 | 100 | 0 | Small throwing sickle used by ninjas. |
| 68 | RPG | 0 | 400 | 0 | Rocket-propelled grenade. |
| 69 | Chakram | 0 | 100 | 0 | Throwing weapon with a sharp, circular blade. |
| 70 | Handgun | 0 | 100 | 0 | Fires 9mm rounds. |
| 71 | Tomahawk | 0 | 100 | 0 | Battle axe designed for throwing. |
| 72 | Nebula | 0 | 150 | 0 | A chain that binds and destroys evil. |
| 73 | Garian Sword | 0 | 150 | 0 | Flexible, articulated sword made for executions. |
| 74 | Whip Sword | 0 | 150 | 0 | Weapon with a whip-like blade. |
| 75 | Tonfa | 0 | 150 | 0 | Strike your enemies twice. |
| 76 | Nunchakus | 0 | 150 | 0 | Only a true master can wield a weapon this deadly. |
| 77 | Doves | 0 | 50 | 0 | Lovely white birds that answer their master's call. |
| 78 | Claimh Solais | 0 | 200 | 0 | An indefatigable sword. Its blade glitters with light. |
| 79 | Final Sword | 0 | 200 | 0 | Blade favored by the Final Guards. |
| 80 | Balmung | 0 | 200 | 0 | Demonic dragon-slaying sword. |
| 81 | Ascalon | 0 | 200 | 0 | Dragon-slaying sword. |
| 82 | Dainslef | 0 | 200 | 0 | Demonic sword of finality. |
| 83 | Durandal | 0 | 200 | 0 | Sword of giants that was tempered by fairies. |
| 84 | Great Sword | 0 | 200 | 0 | Massive sword designed to smash through its targets. |
| 85 | Daybreak | 0 | 200 | 0 | Enchanted sword with the power to summon an undead army. |
| 86 | Obsidian Sword | 0 | 200 | 0 | Two-handed blade, forged of volcanic glass. |
| 87 | Terror Bear | 0 | 200 | 0 | Insidious stuffed toy filled  with iron sand. |
| 88 | Zweihander | 0 | 200 | 0 | German two-handed sword. |
| 89 | Flamberge | 0 | 200 | 0 | Flame-edged sword. |
| 90 | Claymore | 0 | 200 | 0 | Large Scottish blade. |
| 91 | Falchion | 0 | 200 | 0 | Norman sword with a wide, crescent-shaped blade. |
| 92 | Alucard Shield | 0 | 0 | 0 | Strong against all attacks. |
| 93 | Herald Shield | 0 | 0 | 0 | Shield with heart crest. |
| 94 | Goddess Shield | 0 | 0 | 0 | Engraved with a divine image. |
| 95 | Shaman Shield | 0 | 0 | 0 | Shield used in magic rituals. |
| 96 | Skull Shield | 0 | 0 | 0 | Shield adorned with skull and crossbones. |
| 97 | Axe Knight Shield | 0 | 0 | 0 | Favorite shield of the axe- wielding terrors. |
| 98 | Dark Shield | 0 | 0 | 0 | Unholy dark shield. |
| 99 | Fire Shield | 0 | 0 | 0 | Flame-imbued shield. |
| 100 | Iron Shield | 0 | 0 | 0 | Shield of hard metal. |
| 101 | Knight Shield | 0 | 0 | 0 | Armored knight’s shield. |
| 102 | Medusa Shield | 0 | 0 | 0 | Gorgon-headed shield. |
| 103 | Leather Shield | 0 | 0 | 0 | Leather shield with low DEF. |
| 104 | Alucart Shield | 0 | 0 | 0 | Resembles a certain family shield... |
| 105 | Cinquedea | 0 | 50 | 0 | Elaborate dagger encrusted with jewels. |
| 106 | Shotel | 0 | 50 | 0 | Abyssinian curved sword. |
| 107 | Were Bane | 0 | 50 | 0 | Strong against werebeasts. |
| 108 | Cutall | 0 | 50 | 0 | Short sword of East Indian origins. |
| 109 | Combat Knife | 0 | 50 | 0 | Flat combat dagger. |
| 110 | Holbein Dagger | 0 | 50 | 0 | Enables a swift slashing attack. |
| 111 | Baselard | 0 | 50 | 0 | Dagger with an I-shaped shaft. |
| 112 | Knife | 0 | 50 | 0 | Cheap pocket knife. |
| 113 | Belnades Staff | 0 | 100 | 0 | A Belnades clan treasure. |
| 114 | Kris Naga | 0 | 100 | 0 | Beautifully adorned stiletto knife. |
| 115 | Estoc | 0 | 100 | 0 | Blade primarily designed as a stabbing weapon. |
| 116 | Small Sword | 0 | 100 | 0 | Light and easy-to-handle sword. |
| 117 | Main Gauche | 0 | 100 | 0 | Sword designed for superior defense. |
| 118 | Fleuret | 0 | 100 | 0 | A small sword. |
| 119 | Rapier | 0 | 100 | 0 | Thrusting sword with a tapered blade. |
| 120 | Heaven's Sword | 0 | 100 | 0 | A demon-slaying sword once wielded by an angel. |
| 121 | Bare Knuckles | 0 | 50 | 0 | Your bare fists. |
| 122 | Book of Binding | 0 | 75 | 0 | Book that gains strength as it captures new spells. |
| 123 | Vampire Killer | 0 | 150 | 0 | Legendary whip and the bane of all vampires. |
| 124 | Gungner | 0 | 150 | 0 | Divine thunderbolt that pierces everything it touches. |
| 125 | Longinus | 0 | 150 | 0 | Spear of divinity. |
| 126 | Geiborg | 0 | 150 | 0 | Spear tempered by witches. |
| 127 | Brionac | 0 | 150 | 0 | Demonic five-pronged spear. |
| 128 | Trident | 0 | 150 | 0 | Three-pronged spear. |
| 129 | Lance | 0 | 150 | 0 | Spear used by cavalry knights. |
| 130 | Halberd | 0 | 150 | 0 | Polearm ending in a wide axe blade. |
| 131 | Partisan | 0 | 150 | 0 | A polearm fitted with a broad blade. |
| 132 | Spear | 0 | 150 | 0 | A standard spear. |
| 133 | Lapiste | 0 | 150 | 0 | Pulverize enemies with giant fists of stone. |
| 134 | Pneuma | 0 | 200 | 0 | Create squalls to sweep enemies away. |

## Armour and accessories (231)

| idx | name | o08 | o0a | o0c | o0e | o10 | o12 | description |
|---|---|---|---|---|---|---|---|---|
| 0 | Artemis Shoes | 0 | 1 | 4 | 0 | 0 | 480 | Shoes blessed by a goddess. |
| 1 | Winged Boots | 406 | 1 | 4 | 1 | 0 | 2047 | Boots that increase running speed. |
| 2 | Diamond Shoes | 3 | 1 | 4 | 0 | 0 | 480 | A pair of sparkling, diamond- encrusted shoes. |
| 3 | Moonwalkers | 305 | 1 | 4 | 36 | 0 | 2047 | Boots that enhance the back-dash ability. |
| 4 | Platinum Leggings | 1 | 1 | 4 | 0 | 0 | 1599 | Leggings crafted of the gray-white metal. |
| 5 | Samurai Leggings | 2 | 1 | 4 | 0 | 0 | 1567 | Leggings worn by the anicent warriors of the East. |
| 6 | Gold Leggings | 4 | 1 | 4 | 0 | 0 | 1599 | Leggings crafted of the  precious metal. |
| 7 | Mercury Boots | 306 | 1 | 4 | 1 | 0 | 2047 | Boots that allow their wearer to move faster. |
| 8 | Slick Boots | 303 | 1 | 4 | 2 | 0 | 2045 | Boots that enhance sliding ability. |
| 9 | Spiked Boots | 301 | 1 | 4 | 3 | 0 | 1599 | Boots that deal extra damage when kicking. |
| 10 | Succubus Boots | 2 | 0 | 4 | 0 | 0 | 480 | Boots once worn by a vile temptress. |
| 11 | Oxfords | 5 | 1 | 4 | 0 | 0 | 2047 | Thick-soled leather shoes. |
| 12 | Royal Sandals | 3 | 1 | 4 | 0 | 0 | 2047 | Sandals decorated with precious gems. |
| 13 | Silver Leggings | 5 | 1 | 4 | 0 | 0 | 1599 | Leggings crafted of the lustrous metal. |
| 14 | Combat Boots | 9 | 1 | 4 | 0 | 0 | 1599 | Boots with a knife pocket.  Designed for combat. |
| 15 | Engineer Boots | 8 | 0 | 4 | 0 | 0 | 1599 | Sturdy boots with steel plating in the toes. |
| 16 | Nun's Shoes | 5 | 1 | 4 | 0 | 0 | 480 | Shoes designed for a woman of the cloth. |
| 17 | Prima Shoes | 7 | 1 | 4 | 0 | 0 | 480 | The ultimate toe shoes,  reserved for prima ballerinas. |
| 18 | Glamorous Pumps | 8 | 1 | 4 | 0 | 0 | 480 | Absolutely fabulous high-heeled shoes. |
| 19 | Hiking Boots | 10 | 1 | 4 | 0 | 0 | 1599 | Heavy, thick-treaded boots. |
| 20 | Steel Greaves | 6 | 1 | 4 | 0 | 0 | 1599 | Steel armor for the legs. |
| 21 | Enamel Pinheels | 7 | 1 | 4 | 0 | 0 | 480 | Shiny enamel pinheels. |
| 22 | Glass Shoes | 6 | 1 | 4 | 0 | 0 | 480 | An impractically fragile pair of shoes. |
| 23 | Inuit Boots | 8 | 1 | 4 | 0 | 0 | 2047 | Boots made of seal fur. |
| 24 | Sandals | 10 | 1 | 4 | 0 | 0 | 2047 | Comfy-looking sandals made of leather. |
| 25 | Silent Sandals | 10 | 1 | 4 | 0 | 0 | 480 | Shoes with unusual soles that let the wearer walk silently. |
| 26 | Wingtips | 9 | 1 | 4 | 0 | 0 | 1599 | For the fashionably-dressed vampire hunter. |
| 27 | Simon's Sandals | 0 | 1 | 4 | 0 | 0 | 540 | Sandals passed down through generations of Belmonts. |
| 28 | Minerva Greaves | 0 | 1 | 4 | 0 | 0 | 32 | Full leg protection blessed by a war goddess. |
| 29 | Combo Boots | 401 | 1 | 4 | 4 | 0 | 1599 | Gain strength by continous kicks without touching the ground. |
| 30 | Valkyrie Greaves | 1 | 1 | 4 | 0 | 0 | 32 | Full leg protection blessed by a war maiden. |
| 31 | Crimson Greaves | 4 | 1 | 4 | 0 | 0 | 32 | Full leg protection cast in a deep red material. |
| 32 | Iron Leggings | 7 | 1 | 4 | 0 | 0 | 1599 | Iron-clad shin protection. |
| 33 | Sabrina Shoes | 9 | 1 | 4 | 0 | 0 | 480 | Flats with no heel. |
| 34 | Gambler Glasses | 99 | 0 | 1 | 5 | 0 | 2047 | Enable the wearer to see enemy item drop percentages. |
| 35 | Royal Crown | 407 | 1 | 1 | 0 | 0 | 2047 | Crown encrusted with precious jewels from all over the world. |
| 36 | Arachne Hennin | 2 | 1 | 1 | 0 | 0 | 480 | Beautiful hat created by Arachne the weaver. |
| 37 | Attica Helmet | 1 | 1 | 1 | 0 | 0 | 1567 | Helmet with a feathered crest. |
| 38 | Diamond Tiara | 3 | 1 | 1 | 0 | 0 | 448 | Tiara encrusted with hard diamonds. |
| 39 | Holy Veil | 305 | 1 | 1 | 0 | 0 | 480 | Veil imbued with hidden power. |
| 40 | Midnight Tiara | 1 | 1 | 1 | 0 | 0 | 480 | Tiara with sparkling jewels set against a black material. |
| 41 | Muse's Tiara | 0 | 1 | 1 | 0 | 0 | 448 | Tiara blessed by a goddess. |
| 42 | Princess Tiara | 2 | 1 | 1 | 0 | 0 | 448 | Tiara covered with brilliant gems. |
| 43 | Samurai Helmet | 2 | 1 | 1 | 0 | 0 | 1567 | The traditional helmet of samurai warriors. |
| 44 | Shogun Helmet | 3 | 1 | 1 | 0 | 0 | 1567 | Helmet worn by the tyrant shogun Nobunaga. |
| 45 | Silk Hat | 4 | 1 | 1 | 0 | 0 | 1567 | Hat of a true aristocrat. |
| 46 | Skull Mask | 7 | 1 | 1 | 0 | 0 | 2047 | Frightening mask designed to  resemble a human skull. |
| 47 | Traveler's Hat | 2 | 0 | 1 | 0 | 0 | 2047 | Wide-brimmed hat, perfect for the well-traveled man. |
| 48 | Uraeus | 107 | 1 | 1 | 0 | 0 | 2047 | Egyptian royal crown adorned with a golden cobra. |
| 49 | Viking Helmet | 5 | 1 | 1 | 0 | 0 | 1567 | Distinct two-horned helm worn by Viking warriors. |
| 50 | Witch's Hat | 5 | 0 | 1 | 0 | 0 | 480 | Traditional pointed hat of the dark sisterhood. |
| 51 | Ballroom Masque | 8 | 1 | 1 | 0 | 0 | 1023 | Mask worn by nobles at  formal dances. |
| 52 | Combat Beret | 5 | 0 | 1 | 0 | 0 | 2047 | Standard-issue military beret. |
| 53 | Iron Helmet | 6 | 1 | 1 | 0 | 0 | 1599 | Simple helm made of the tough metal. |
| 54 | Monocle | 8 | 1 | 1 | 0 | 0 | 543 | A lens for one eye. A favorite among distinguished gentlemen. |
| 55 | Mourning Veil | 4 | 1 | 1 | 0 | 0 | 480 | A black veil of sadness. |
| 56 | Open Veil | 3 | 1 | 1 | 0 | 0 | 480 | Head covering that frames the face. |
| 57 | Porkpie Hat | 7 | 1 | 1 | 0 | 0 | 1023 | Felt hat with a small brim. |
| 58 | Stone Mask | 8 | 1 | 1 | 0 | 0 | 2047 | Creepy mask used in ancient rituals. |
| 59 | Fedora | 9 | 1 | 1 | 0 | 0 | 2047 | Fashionable hat that just feels right with a whip. |
| 60 | Goggles | 7 | 1 | 1 | 0 | 0 | 2047 | Protective eyewear that provides safety. |
| 61 | Nun's Habit | 6 | 1 | 1 | 0 | 0 | 480 | Head covering worn by devout sisters. |
| 62 | Clover Tiara | 7 | 1 | 1 | 0 | 0 | 480 | Tiara made of flowers. |
| 63 | Head Guard | 7 | 1 | 1 | 0 | 0 | 1567 | Protects the head from sudden  impact. |
| 64 | Pearl Tiara | 6 | 1 | 1 | 0 | 0 | 448 | Tiara adorned with pearls. |
| 65 | Sunglasses | 6 | 0 | 1 | 0 | 0 | 1023 | Stylish frames that protect the eyes from ultraviolet rays. |
| 66 | Thick Glasses | 9 | 0 | 1 | 0 | 0 | 2047 | Pair of glasses with very thick lenses. |
| 67 | Bandana | 10 | 1 | 1 | 0 | 0 | 1567 | Piece of cloth to protect the forehead. |
| 68 | Glasses | 10 | 0 | 1 | 0 | 0 | 2047 | Make you look older and wiser. |
| 69 | Velvet Ribbon | 9 | 1 | 1 | 0 | 0 | 480 | A fine ribbon, soft to the touch. |
| 70 | Simon's Bandanna | 0 | 1 | 1 | 0 | 0 | 540 | Bandanna passed down through generations of Belmonts. |
| 71 | Minerva Mask | 0 | 1 | 1 | 0 | 0 | 32 | Mask was blessed by a war goddess. |
| 72 | Valkyrie Mask | 1 | 1 | 1 | 0 | 0 | 32 | Mask was blessed by a war maiden. |
| 73 | Crimson Mask | 4 | 1 | 1 | 0 | 0 | 32 | A translucent crimson mask. |
| 74 | Dragon Helm | 1 | 1 | 1 | 41 | 0 | 1027 | Frightens enemies, lowers DEF. |
| 75 | Silver Crown | 5 | 1 | 1 | 0 | 0 | 448 | Boosts INT. |
| 76 | Velvet Hat | 9 | 1 | 1 | 0 | 0 | 2047 | Stylish hat that is soft to the touch. |
| 77 | Leather Hat | 10 | 1 | 1 | 0 | 0 | 2047 | Tanned leather hat. |
| 78 | Circlet | 8 | 1 | 1 | 0 | 0 | 1023 | Add some style to your brow with  this simple metal hoop. |
| 79 | Steel Helm | 10 | 1 | 1 | 0 | 0 | 2047 | Standard adventurer’s helm. |
| 80 | Chaos Ring | 403 | 1 | 5 | 6 | 0 | 2047 | Increases MP recovery speed. |
| 81 | Satan's Ring | 306 | 1 | 5 | 0 | 0 | 1 | Ring once worn by the dark lord. |
| 82 | Soul Eater Ring | 403 | 0 | 5 | 10 | 0 | 1 | Ring that improves the odds a defeated foe will leave behind a soul. |
| 83 | Megingiord | 0 | 1 | 5 | 0 | 0 | 2047 | Belt worn by a deity of war. It amplifies power. |
| 84 | Black Belt | 0 | 0 | 5 | 0 | 0 | 2047 | Worn by skilled fighters. |
| 85 | Flame Necklace | 4 | 0 | 5 | 0 | 0 | 2047 | Necklace that symbolizes fire. |
| 86 | Gold Stud | 6 | 1 | 5 | 0 | 0 | 2047 | Stud earring made of solid gold. |
| 87 | Rosary | 1 | 1 | 5 | 0 | 0 | 2044 | Beads with a cross made of silver. |
| 88 | Tear Of Blood | 1 | 1 | 5 | 0 | 0 | 1 | Jewel the color of blood. |
| 89 | Platinum Stud | 5 | 1 | 5 | 0 | 0 | 2047 | Expensive stud earring made of  platinum. |
| 90 | Power Belt | 5 | 0 | 5 | 0 | 0 | 2047 | Belt that provides support to muscles. |
| 91 | Red Scarf | 4 | 1 | 5 | 0 | 0 | 2047 | Crimson scarf with an air of  melancholy about it. |
| 92 | Bloody Stud | 7 | 1 | 5 | 0 | 0 | 2047 | Ruby earring of deepest red. |
| 93 | Scarf | 9 | 1 | 5 | 0 | 0 | 2047 | Scarf made of knitted wool. |
| 94 | Silver Stud | 8 | 1 | 5 | 0 | 0 | 2047 | Earring made of shining silver. |
| 95 | Neck Warmer | 9 | 1 | 5 | 0 | 0 | 2047 | Keeps out the cold. Made of a new synthetic material. |
| 96 | Skull Necklace | 7 | 1 | 5 | 0 | 0 | 2047 | A macabre piece of jewelry. |
| 97 | Hoop Earring | 10 | 1 | 5 | 0 | 0 | 2047 | Large, circular earring. |
| 98 | Lucky Charm | 10 | 0 | 5 | 0 | 0 | 2047 | Good-luck charm for prosperity. |
| 99 | Pendant | 10 | 1 | 5 | 0 | 0 | 2047 | A plain pendant. |
| 100 | Turquoise Stud | 8 | 1 | 5 | 0 | 0 | 2047 | Stud earring embedded with a blue-green gem. |
| 101 | Gold Ring | 304 | 1 | 5 | 11 | 0 | 2047 | Ring that increases your luck with money. |
| 102 | Master Ring | 405 | 0 | 5 | 12 | 0 | 1980 | Ring that increases the mastery received. |
| 103 | Miser Ring | 407 | 1 | 5 | 13 | 0 | 2047 | Ring that boosts your attack damage based on your current wealth. |
| 104 | Thief Ring | 402 | 1 | 5 | 14 | 0 | 2047 | Ring that increases your chances of finding rare items. |
| 105 | Astral Ring | 2 | 1 | 5 | 15 | 0 | 2047 | Consume HP instead of MP when using magic. |
| 106 | Blessed Ankh | 104 | 1 | 5 | 37 | 0 | 2047 | Increases the effectiveness of recovery items. |
| 107 | Diamond Brooch | 2 | 1 | 5 | 0 | 0 | 480 | Brooch with the blinding glare of a 100-carat diamond. |
| 108 | Sage Ring | 106 | 1 | 5 | 6 | 0 | 2047 | Increases MP recovery speed. |
| 109 | Venus Brooch | 0 | 1 | 5 | 0 | 0 | 480 | Jewelry blessed by Venus, goddess of love and beauty. |
| 110 | Astral Brooch | 105 | 1 | 5 | 17 | 0 | 2047 | Converts damage taken into  MP boost. |
| 111 | Charm Necklace | 5 | 0 | 5 | 0 | 0 | 2047 | Necklace that resists curses. |
| 112 | Crystal Necklet | 6 | 1 | 5 | 0 | 0 | 2047 | Necklace containing pure, crisp winter air. |
| 113 | Heart Brooch | 4 | 1 | 5 | 18 | 0 | 2047 | Increases your chances of finding hearts. |
| 114 | Hercules Ring | 301 | 1 | 5 | 19 | 0 | 2047 | Lets you ignore blows like a  mighty god. |
| 115 | Moon Brooch | 2 | 1 | 5 | 0 | 0 | 480 | Elegant brooch that twinkles with the light of the moon. |
| 116 | Rose Corsage | 9 | 1 | 5 | 0 | 0 | 480 | Corsage fashioned from high-quality, delicate materials. |
| 117 | Skull Ring | 6 | 1 | 5 | 21 | 0 | 2047 | Curses its wearer. |
| 118 | Tough Ring | 401 | 1 | 5 | 23 | 0 | 2047 | Shortens the time you spend stunned after taking damage. |
| 119 | Abalone Brooch | 8 | 0 | 5 | 0 | 0 | 480 | Brooch made from shells from the Mediterranean Sea. |
| 120 | Blessed Ring | 3 | 0 | 5 | 0 | 0 | 2047 | Ring that neutralizes curses. |
| 121 | Immunity Ring | 3 | 0 | 5 | 0 | 0 | 2047 | Ring that neutralizes poison attacks. |
| 122 | Platinum Chain | 3 | 1 | 5 | 0 | 0 | 2047 | Platinum necklace with a Victorian design. |
| 123 | Studded Choker | 7 | 1 | 5 | 0 | 0 | 2047 | Choker with metal studs, for the rebels out there. |
| 124 | Forget-Me-Not | 7 | 1 | 5 | 0 | 0 | 480 | Necklace patterned after a beautiful flower. |
| 125 | Laurel Brooch | 9 | 1 | 5 | 0 | 0 | 480 | Valuable antique brooch. |
| 126 | Pearl Ring | 8 | 1 | 5 | 0 | 0 | 2047 | Ring set with a single pearl. |
| 127 | Orchid Corsage | 6 | 0 | 5 | 0 | 0 | 480 | Corsage fashioned from the finest materials. |
| 128 | White Corsage | 10 | 1 | 5 | 0 | 0 | 480 | Made up of small, snowy white flowers. |
| 129 | Sunstone | 105 | 1 | 5 | 24 | 0 | 2047 | Improves status from sunrise until sunset. |
| 130 | Bloodstone | 1 | 1 | 5 | 42 | 0 | 2 | Improves blood-healing ability. |
| 131 | Moonstone | 105 | 1 | 5 | 25 | 0 | 2047 | Improves status from sunset until sunrise. |
| 132 | Staurolite | 201 | 1 | 5 | 26 | 0 | 1564 | Strengthens power of the Cross  subweapon. |
| 133 | Death's Robe | 405 | 1 | 2 | 0 | 0 | 2047 | Raiment once worn by Death. |
| 134 | Dracula's Tunic | 406 | 1 | 2 | 0 | 0 | 3 | Garment imbued with  Dracula's dark power. |
| 135 | Eversing | 205 | 1 | 2 | 0 | 0 | 1 | Armor tempered by a waterfall over many millennia. |
| 136 | Demon's Mail | 0 | 1 | 2 | 0 | 0 | 1059 | Suit of mail imbued with  dark powers. |
| 137 | Aquarius | 2 | 1 | 2 | 0 | 0 | 481 | Water-resistant robe imbued with  elemental power. |
| 138 | Gold Plate | 2 | 1 | 2 | 0 | 0 | 1031 | Breastplate covered in real gold. |
| 139 | Serenity Robe | 1 | 1 | 2 | 0 | 0 | 481 | Blessed frock that calms the spirit. |
| 140 | Three 7s | 203 | 1 | 2 | 0 | 0 | 2047 | Clothes that bring good luck. |
| 141 | Wyrm Robe | 2 | 1 | 2 | 0 | 0 | 480 | Fire-resistant robes made from the hide of a wyrm. |
| 142 | Chain Mail | 6 | 1 | 2 | 0 | 0 | 1564 | Mail made up of a mesh of metal links. |
| 143 | Cuirass | 4 | 1 | 2 | 0 | 0 | 1564 | Torso armor with a rounded profile. |
| 144 | Hauberk | 4 | 1 | 2 | 0 | 0 | 1564 | Chain mail made for easy movement. |
| 145 | Silver Plate | 5 | 1 | 2 | 0 | 0 | 1567 | Breastplate made of sterling silver. |
| 146 | Army Jacket | 7 | 1 | 2 | 0 | 0 | 1599 | Woven with a special fabric that resists cuts. |
| 147 | Breastplate | 6 | 1 | 2 | 0 | 0 | 1564 | An apron fashioned from iron. |
| 148 | Kung Fu Suit | 5 | 1 | 2 | 0 | 0 | 1564 | Looks like it can make you stronger. |
| 149 | Mage Robe | 5 | 1 | 2 | 0 | 0 | 480 | Robe worn by mages. |
| 150 | Olrox's Suit | 304 | 1 | 2 | 0 | 0 | 3 | Suit favored by Count Olrox. |
| 151 | Ring Mail | 5 | 1 | 2 | 0 | 0 | 1596 | Suit with metal rings sewn on. |
| 152 | Steel Plate | 7 | 1 | 2 | 0 | 0 | 1567 | Breastplate made of quality steel. |
| 153 | Copper Plate | 9 | 1 | 2 | 0 | 0 | 1567 | Breastplate made of burnished  copper. |
| 154 | Elfin Robe | 5 | 1 | 2 | 0 | 0 | 480 | Garment woven by elves. |
| 155 | Iron Plate | 8 | 1 | 2 | 0 | 0 | 1567 | Standard breastplate made of iron. |
| 156 | Ninja Suit | 7 | 1 | 2 | 0 | 0 | 2044 | Ninja's combat outfit. |
| 157 | Pitch Black Suit | 7 | 1 | 2 | 0 | 0 | 3 | Suit the color of inky darkness. |
| 158 | Scale Mail | 8 | 1 | 2 | 0 | 0 | 1564 | Mail suit with scale-like plates sewn on. |
| 159 | Silk Robe | 8 | 1 | 2 | 0 | 0 | 480 | Robe made of woven silk. |
| 160 | War Fatigues | 6 | 1 | 2 | 0 | 0 | 2047 | Sturdy clothes made for military use. |
| 161 | Cloth Tunic | 10 | 1 | 2 | 0 | 0 | 2047 | Simple garment made of cloth. |
| 162 | Gym Clothes | 9 | 1 | 2 | 0 | 0 | 2047 | Athletic training suit. |
| 163 | Leather Plate | 9 | 1 | 2 | 0 | 0 | 1599 | Breastplate made of tanned leather. |
| 164 | Berserker Mail | 405 | 1 | 2 | 43 | 0 | 1599 | Armor that increases damage, both dealt and received. |
| 165 | Feather Gear | 404 | 1 | 2 | 27 | 0 | 2047 | Magical clothes that extend the  distance you fall back when hit. |
| 166 | Healing Mail | 402 | 1 | 2 | 9 | 0 | 1596 | Armor that heals HP as the wearer walks. |
| 167 | Impervious Mail | 406 | 1 | 2 | 28 | 0 | 1599 | Armor that can completely block some attacks. |
| 168 | Robe Decollete | 407 | 1 | 2 | 6 | 0 | 480 | Elegant dress for the most formal of events. |
| 169 | Ancient Armor | 405 | 1 | 2 | 29 | 0 | 1599 | Any damage taken reduces HP by  20% of maximum HP. |
| 170 | Europa's Dress | 0 | 1 | 2 | 0 | 0 | 320 | A beautiful one-piece dress blessed by a goddess. |
| 171 | Heavy Armor | 0 | 1 | 2 | 30 | 0 | 1599 | Cumbersome armor. High defense, but slows down the wearer. |
| 172 | Lorica | 1 | 1 | 2 | 0 | 0 | 1564 | Armor with a muscular design. Worn by Roman officers. |
| 173 | Princess Coat | 1 | 1 | 2 | 0 | 0 | 480 | Coat with an ornate, feminine cut. |
| 174 | Clown Shirt | 4 | 1 | 2 | 0 | 0 | 480 | Cheerful-yet-horrifying shirt. |
| 175 | Dalmatica | 2 | 1 | 2 | 0 | 0 | 480 | Garment with wide sleeves, worn by religious orders. |
| 176 | Miko Dress | 2 | 1 | 2 | 0 | 0 | 480 | Clothes worn by Shinto priestesses. |
| 177 | Samurai Plate | 2 | 1 | 2 | 0 | 0 | 1567 | Traditional body armor worn by samurai warriors. |
| 178 | Cocktail Dress | 4 | 1 | 2 | 0 | 0 | 480 | The perfect dress for an elegant night on the town. |
| 179 | Kalasiris | 107 | 1 | 2 | 0 | 0 | 2047 | Translucent robe worn by ancient Egyptian nobility. |
| 180 | Mirror Cuirass | 2 | 0 | 2 | 0 | 0 | 1599 | Mirrored armor that protects the wearer from petrification. |
| 181 | Wedding Dress | 3 | 1 | 2 | 0 | 0 | 480 | A pure-white bridal dress. |
| 182 | Bathrobe | 5 | 1 | 2 | 0 | 0 | 480 | A soft, luxurious terrycloth robe. |
| 183 | Frilly Camisole | 4 | 1 | 2 | 0 | 0 | 480 | Camisole with cute frills. |
| 184 | Lilith Corset | 5 | 1 | 2 | 0 | 0 | 192 | Corset worn by the enchanting demon. |
| 185 | Nun's Robes | 6 | 0 | 2 | 0 | 0 | 96 | Outfit worn by women of the cloth. |
| 186 | Sapphire Corset | 6 | 1 | 2 | 0 | 0 | 192 | Elaborate corset decorated with sapphires. |
| 187 | Sequined Dress | 4 | 1 | 2 | 0 | 0 | 480 | Dress covered with glittering sequins. |
| 188 | Spiked Mail | 401 | 1 | 2 | 32 | 0 | 1564 | Armor studded with sharp spikes. Wear with caution. |
| 189 | Tuxedo Coat | 4 | 1 | 2 | 0 | 0 | 1567 | The finest of formalwear, in classic black (of course). |
| 190 | Biker's Jacket | 6 | 1 | 2 | 0 | 0 | 2047 | Jacket with protective padding. |
| 191 | Dancer's Blouse | 7 | 1 | 2 | 0 | 0 | 480 | Light blouse favored by dancers. |
| 192 | Justaucorps | 8 | 1 | 2 | 0 | 0 | 1023 | Extravagantly decorated 17th century coat. |
| 193 | Poncho | 8 | 1 | 2 | 0 | 0 | 1023 | Simple piece of clothing: A blanket with a hole on top. |
| 194 | Silk Negligee | 5 | 1 | 2 | 0 | 0 | 480 | Silk garment designed for comfortable sleeping. |
| 195 | Surcoat | 7 | 1 | 2 | 0 | 0 | 2047 | A garment bearing a noble family crest. |
| 196 | Casual Clothes | 10 | 0 | 2 | 0 | 0 | 2047 | Clothes worn regularly. |
| 197 | Cotehardie | 10 | 1 | 2 | 0 | 0 | 480 | Tight, form-fitting dress for the well-dressed lady. |
| 198 | Cotton Apron | 9 | 1 | 2 | 0 | 0 | 480 | The maid who owned this obviously quit a long time ago. |
| 199 | Hobo's Clothes | 10 | 0 | 2 | 0 | 0 | 2047 | Ragged, worn clothes. Your mother would be ashamed. |
| 200 | Houppelande | 9 | 1 | 2 | 0 | 0 | 1023 | Roomy robe with large, hanging  sleeves. |
| 201 | Kirtle | 9 | 1 | 2 | 0 | 0 | 1023 | A plain, long dress. |
| 202 | Tailcoat | 10 | 0 | 2 | 0 | 0 | 1 | Just an everyday coat. Stylish, but offers little protection. |
| 203 | Simon's Plate | 406 | 1 | 2 | 0 | 0 | 540 | Breastplate passed down through generations of Belmonts. |
| 204 | Minerva Mail | 406 | 1 | 2 | 0 | 0 | 32 | Armor blessed by a war goddess. Prevents the effects of Curse. |
| 205 | Valkyrie Mail | 1 | 1 | 2 | 0 | 0 | 32 | Armor blessed by a war maiden. It prevents poison effects. |
| 206 | Crimson Mail | 3 | 1 | 2 | 0 | 0 | 32 | Beautiful suit of armor in translucent red. |
| 207 | Alucard Mail | 0 | 1 | 2 | 0 | 0 | 2 | Strong against fire, lightning, and ice attacks. |
| 208 | God's Garb | 0 | 1 | 2 | 0 | 0 | 2047 | Boosts all resistances. |
| 209 | Diamond Plate | 1 | 1 | 2 | 0 | 0 | 1599 | Diamond breastplate. |
| 210 | Platinum Mail | 1 | 1 | 2 | 0 | 0 | 1599 | Platinum breastplate. |
| 211 | Mojo Mail | 2 | 1 | 2 | 0 | 0 | 1599 | Increases magic attack power. |
| 212 | Brilliant Mail | 4 | 1 | 2 | 33 | 0 | 1564 | Increases subweapon strength. |
| 213 | Lightning Mail | 3 | 1 | 2 | 0 | 0 | 1599 | Strong against lightning attacks. |
| 214 | Fire Mail | 3 | 1 | 2 | 0 | 0 | 1599 | Strong against fire attacks. |
| 215 | Holy Mail | 3 | 1 | 2 | 0 | 0 | 1599 | Strong against holy attacks. |
| 216 | Ice Mail | 3 | 1 | 2 | 0 | 0 | 1599 | Strong against ice attacks. |
| 217 | Fury Plate | 6 | 1 | 2 | 34 | 0 | 1599 | Boosts DEF when you take damage. |
| 218 | Black Cloak | 0 | 1 | 3 | 0 | 0 | 3 | Cloak the color of inky darkness. |
| 219 | Crimson Cloak | 1 | 1 | 3 | 0 | 0 | 3 | Cloak that has a vivid red hue. |
| 220 | Traveler Cape | 6 | 1 | 3 | 0 | 0 | 2047 | Sturdy cape popular with travelers. |
| 221 | Assassin's Cape | 5 | 1 | 3 | 0 | 0 | 2047 | Stealthy cape favored by assassins. |
| 222 | Elven Cape | 2 | 1 | 3 | 0 | 0 | 2047 | Cape that provides special protection against magic. |
| 223 | Paludamentum | 0 | 1 | 3 | 0 | 0 | 2047 | Roman general's cloak. |
| 224 | Cape of Invisibility | 102 | 1 | 3 | 35 | 0 | 2047 | Magic cape that renders its wearer invisible. |
| 225 | Holy Mantle | 3 | 1 | 3 | 0 | 0 | 2047 | Long cape worn by high-ranking  clergy. |
| 226 | Blue Cape | 7 | 1 | 3 | 0 | 0 | 2047 | Beautiful blue cape. |
| 227 | Hero's Cape | 9 | 1 | 3 | 0 | 0 | 2047 | Flashy velvet cape. |
| 228 | Cape | 10 | 1 | 3 | 0 | 0 | 2047 | Simple but sturdy cape. |
| 229 | Cloth Cape | 8 | 1 | 3 | 0 | 0 | 2047 | Well-made but shabby looking cape. |
| 230 | Blood Cloak | 4 | 1 | 3 | 17 | 0 | 2047 | Converts damage taken into hearts. |

## Use items (62)

| idx | name | o08 | o0a | o0c | o0e | o10 | o12 | description |
|---|---|---|---|---|---|---|---|---|
| 0 | High Potion | 40 | 1 | 0 | 3 | 0 | 60 | Restores a lot of HP. |
| 1 | Potion | 40 | 1 | 0 | 5 | 0 | 25 | Restores a little HP. |
| 2 | Steamed Mussel | 33 | 1 | 1 | 5 | 0 | 50 | White wine brings out this mussel's sweet flavor. |
| 3 | Escargot | 32 | 1 | 1 | 3 | 0 | 80 | A snail cooked in butter sauce. |
| 4 | Fried Crab Claw | 32 | 1 | 1 | 3 | 0 | 70 | Fresh out of the fryer and juicy as can be. |
| 5 | Remedy | 40 | 1 | 0 | 9 | 3 | 0 | Cures all negative status ailments. |
| 6 | Canelé | 34 | 1 | 2 | 9 | 0 | 15 | A French pastry first devised long ago in a convent. |
| 7 | Bagel Sandwich | 32 | 1 | 2 | 3 | 0 | 80 | A megaton bagel that's several sizes too big for your mouth. |
| 8 | Popcorn | 33 | 1 | 2 | 5 | 0 | 40 | The perfect size and fluffiness for throwing. |
| 9 | Berry Mousse Cake | 32 | 1 | 3 | 3 | 2 | 80 | Gold-ribbon winner in countless cake-baking contests. |
| 10 | Chocolate Cruller | 33 | 1 | 3 | 9 | 2 | 25 | Lovingly embellished with just the right amount of chocolate. |
| 11 | Strawberry Donut | 33 | 1 | 3 | 9 | 2 | 35 | Packed with chunks of berry and splashed with chocolate. |
| 12 | Chocolate Donut | 33 | 1 | 3 | 9 | 2 | 35 | Made with real Belgian chocolate! |
| 13 | Tiramisu | 31 | 0 | 3 | 5 | 2 | 50 | Italian cheesecake one might describe as "stupidly delicious." |
| 14 | Plain Cruller | 33 | 1 | 3 | 9 | 2 | 20 | A choux pastry with a nice, light texture. |
| 15 | Plain Donut | 33 | 1 | 3 | 9 | 2 | 30 | A crisp donut. |
| 16 | Berry Cruller | 33 | 0 | 3 | 9 | 2 | 25 | The sauce's tart flavor makes for a perfect match. |
| 17 | Green Tea Cruller | 33 | 1 | 3 | 9 | 2 | 25 | Accented with fragrant, green tea-flavored chocolate. |
| 18 | Mango Mousse Cake | 32 | 1 | 3 | 3 | 2 | 80 | So tropical, you'll want a little umbrella for your drink. |
| 19 | Mint Mousse Cake | 32 | 1 | 3 | 3 | 2 | 80 | Delectable proof that some patissiers were born for baking. |
| 20 | Licorice | 33 | 1 | 3 | 9 | 2 | 10 | A chewy treat with a one-of-a- kind aroma that can't be beat. |
| 21 | Red Licorice | 33 | 1 | 3 | 9 | 2 | 15 | Kids and adults love this straw- berry treat's singular smell. |
| 22 | Water of Life | 39 | 1 | 10 | 1 | 4 | 1 | Brings a dead comrade back to life. |
| 23 | Boneless Ham | 31 | 1 | 4 | 3 | 0 | 129 | A real ham for a real hungry person. It weighs a ton. |
| 24 | Roast Beef | 31 | 1 | 4 | 3 | 0 | 129 | Cooked with incredible precision; only a hint of pink remains. |
| 25 | Kiwi | 33 | 1 | 5 | 5 | 1 | 40 | Full of vitamins that are great for the skin. |
| 26 | Olives | 34 | 1 | 6 | 9 | 1 | 20 | Make these the center of your favorite salad or hors d'oeuvre. |
| 27 | Caesar Salad | 33 | 1 | 6 | 3 | 1 | 50 | A salad made mainly with lettuce and topped with cheese aplenty. |
| 28 | Gazpacho | 33 | 1 | 7 | 3 | 0 | 60 | A cold soup made from the ripest of tomatoes. |
| 29 | California Roll | 34 | 1 | 7 | 9 | 0 | 20 | A sushi roll garnished with tobiko. |
| 30 | Quiche | 33 | 1 | 7 | 5 | 0 | 50 | A harmonious marriage of egg and a fragrant crust. |
| 31 | Pizza | 32 | 1 | 7 | 3 | 0 | 70 | The ultimate pizza, made with buffalo mozzarella. Who knew? |
| 32 | Shrimp Cocktail | 31 | 1 | 7 | 1 | 0 | 100 | So perfectly cooked, you won't be able to control yourself. |
| 33 | Rusty Food Tin | 0 | 0 | 1 | 5 | 0 | -100 | Are you brave enough to open it? |
| 34 | Super Potion | 40 | 1 | 0 | 1 | 0 | 9999 | Restores all HP. |
| 35 | Mind Up | 40 | 1 | 0 | 5 | 1 | 20 | Restores a little MP. |
| 36 | High Mind Up | 40 | 1 | 0 | 3 | 1 | 50 | Restores a lot of MP. |
| 37 | Mana Prism | 40 | 1 | 0 | 1 | 1 | 9999 | Restores all  MP. |
| 38 | Uncurse Potion | 40 | 0 | 0 | 9 | 3 | 0 | Nullifies the effects of curses. |
| 39 | Anti-Venom | 40 | 0 | 0 | 9 | 3 | 0 | Cures poison. |
| 40 | Hamburger | 34 | 1 | 2 | 5 | 0 | 15 | A classic burger, topped with lettuce and tomato. |
| 41 | Fried Chicken | 34 | 1 | 2 | 5 | 0 | 18 | Crisply fried chicken thigh. |
| 42 | Hot Dog | 34 | 1 | 2 | 5 | 0 | 18 | Delicious! Just don't ask what's in it. |
| 43 | Caviar | 30 | 1 | 8 | 1 | 0 | 200 | Sturgeon eggs. One of the world's three great delicacies. |
| 44 | Truffle | 30 | 1 | 8 | 1 | 0 | 200 | Rare black mushroom. One of the  world's three great delicacies. |
| 45 | Foie Gras | 30 | 1 | 8 | 1 | 0 | 200 | Duck liver paste. One of the  world's three great delicacies. |
| 46 | Cream Puff | 33 | 1 | 3 | 9 | 2 | 15 | Soft, fluffy, and sweet. |
| 47 | Pudding | 33 | 0 | 3 | 5 | 2 | 15 | It wiggles and jiggles. |
| 48 | Spoiled Milk | 0 | 0 | 9 | 3 | 0 | -300 | Its expiration date is from three years ago. |
| 49 | Cream Soda | 34 | 1 | 9 | 3 | 1 | 3 | Topped with a cherry. |
| 50 | Tea | 34 | 1 | 9 | 9 | 1 | 1 | Sip slowly and relax. |
| 51 | Coffee | 34 | 1 | 9 | 9 | 1 | 1 | Decaffeinated coffee. |
| 52 | Milk | 34 | 1 | 9 | 9 | 1 | 2 | Low-fat milk, good for your bones. |
| 53 | Tasty Meat | 31 | 1 | 4 | 3 | 0 | 129 | Restores 129 HP. |
| 54 | Rotten Meat | 0 | 0 | 4 | 9 | 0 | -29 | A slab of rotting beef. |
| 55 | Meat Strip | 34 | 1 | 4 | 9 | 0 | 29 | Restores 29 HP. |
| 56 | Strawberry | 34 | 1 | 5 | 9 | 1 | 30 | A plump, sweet strawberry. |
| 57 | Grapes | 33 | 1 | 5 | 3 | 1 | 60 | Bursting with flavorful juice. |
| 58 | Melon | 31 | 1 | 5 | 1 | 1 | 120 | A melon of the finest quality. |
| 59 | Amanita | 0 | 0 | 6 | 9 | 1 | -20 | A toxic mushroom that induces hallucinations. |
| 60 | Beef Curry | 31 | 1 | 7 | 3 | 0 | 100 | Mouth-wateringly delicious. |
| 61 | Ramen | 31 | 1 | 7 | 3 | 0 | 100 | Noodles floating in a broth made  using pork bones. |

## Subweapons (12)

| idx | name | o08 | o0a | o0c | o10 MP | o12 | description |
|---|---|---|---|---|---|---|---|
| 0 | Knife | 50 | 4 | 24 | 6 | 260 | Throwing weapon used by hunters. |
| 1 | Axe | -300 | 8 | 64 | 12 | 516 | Throwing weapon that is especially effective against overhead targets. |
| 2 | Holy Water | 150 | 10 | 60 | 15 | 772 | Blessed water that wards off evil. |
| 3 | Cross | 200 | 10 | 60 | 15 | 772 | Holy cross that dispels evil. |
| 4 | Ricochet Rock | 150 | 6 | 48 | 12 | 772 | Weapon that bounces back after hitting walls. |
| 5 | Bible | 150 | 8 | 48 | 15 | 1284 | Book containing words that exorcise evil. |
| 6 | Boomerang | -200 | 6 | 48 | 10 | 516 | Throwing weapon that returns to the thrower in an arc. |
| 7 | Shuriken | 100 | 5 | 30 | 10 | 1284 | Throwing weapon used by ninjas. |
| 8 | Kunai | 100 | 5 | 30 | 10 | 1028 | A ninja's knife; it is also a deadly throwing weapon. |
| 9 | Paper Airplane | 50 | 4 | 32 | 5 | 260 | Not terribly intimidating, but just might put someone's eye out. |
| 10 | Wrecking Ball | -400 | 9 | 72 | 12 | 772 | A steel ball with devastating destructive power. |
| 11 | Grenade | -400 | 10 | 60 | 12 | 772 | Explodes for fire damage one second after the pin is pulled. |

Names: text cat 13 index `o24` (corrected 2026-10-26, characters/jonathan.md 4 "Row names"; text "Stopwatch" has no record).

## Open
- Stat effects of armour and accessories (which field is which stat, sign, and the Feather Gear sign question in `docs/roadmap/M2`).
- Use-item effects (`docs/COMBAT.md` list is unverified).
- Per-character equip restrictions (weapon record bits, M3 equip menu).
- Meaning of the raw `o08`-`o12` columns in the armour, accessory, use-item and subweapon sets.
- DLC item tables (`*_dlc02..04.dat`) are NOT in this table: the DLC is deferred (docs/DLC.md), nothing from it is decoded yet.

## Equip screen in Godot (M3/05)
The Grimoire (Offensive / Defensive Gear) equips from the owned items by slot with the per-character mask and slot class (EQUIP_RULES.md); the stat page and the current -> after preview follow `GrimoireStats`. See [MENU_REFERENCE.md](MENU_REFERENCE.md) "Godot Grimoire".
