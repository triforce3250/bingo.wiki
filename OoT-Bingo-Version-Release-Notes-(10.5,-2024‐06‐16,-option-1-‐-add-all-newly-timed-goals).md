# TL;DR

The changes here are accumulated over the last 6+ months since the release of Bingo Version 10.4. These include findings from the Anti-Bingo Tournament, such as increasing length of hard goals and fixing bad synergies. There are many minor fixes, which will be summarized in a list below.

There are a number of new goals added. 

Many goals in Short Bingo have also been retimed after a long period of inactivity. Goals which were too long to be in any cards have been moved out of the goal list.

Common themes:

* **Increase goal length for the most challenging goals as a result of Anti-Bingo**. The goal lengths increased here are notably "All 4 Lon Lon Ranch area Skulltulas" and "All 8 Death Mountain area Skulltulas"
* **Increase anti-synergies for goals that require back in time**. This applies to Colored Gauntlets goals + Bullet Bag/Scale Upgrades which requires child2.
* **Separate synergies for Gerudo's Fortress to account for child (`gfchild`) or adult (`gfadult`)**. Previously, synergies were applied for trips to Gerudo's Fortress as different age, which was incorrect. An example of this is "37th Heart Piece (Child Fortress)" and "Both Gerudo's Fortress area Skulltulas". This was done in 10.4 for Zora's Fountain trips, and already exists for Ganon's Castle as well.
* **Increase `forest` synergy to avoid Forest Temple goal overlap**. In 10.4, many Forest Temple goal combinations were allowed. The `forest` or `meg` synergies were often too low, leading to many combinations of Forest Temple goals and too little synergy.
* **Remove extra `pg` synergy for BiT BA and Fire -> Forest WW goals**. These goals already have `child2` synergy (for goals that benefit from Back in Time BA) or `forest` synergy (for goals that benefit from Fire to Forest WW).
* **Fix `bothzl` for goals that can be done with Child ZL or Poacher's Saw RBA**. These goals are timed with the assumption of doing Poacher's Saw RBA (3.5 minutes from trading in Cojiro to Poacher's Saw which is faster than 5.75 minutes for Child ZL). However, the previous way synergies were set up would get subtype synergy from childzl, which is incorrect. An example of this is Ganondoor or Epona's synergy being applied to a Both ZL goal like Double Defense. To fix this, `czl` synergy becomes subtype synergy and `bothzl` synergy becomes redundant and is removed. This doesn't affect the synergy between Child ZL and "Both ZL" goals, and should simplify these synergy categories overall.

Metadata and frequency data: https://docs.google.com/spreadsheets/d/1AbeUzobSpxN115MONHm5lBCDxAzXwHXF5DcnqiWsmtA/edit?gid=0#gid=0

### Added goals
* Goal *Summon Pierre in 4 Different Adult Dungeons* was added
* Goal *All 9 Soft Soil Skulltulas* was added
* Goal *2 Fairy Spells* was added
* Goal *Visit all rooms in Fire Temple* was added
* Goal *Visit all rooms in Forest Temple* was added
* Goal *4 Bottles of Milk* was added
* Goal *Visit all rooms in Jabu-Jabu* was added
* Goal *3 Swords* was added

### Removed goals
* Goal *Two Fairy Spells* was removed

### Changed goals

**Fill 20 Item Inventory Slots**
* Added type **gfadult** with value **3**
* Removed type **bothzl** (was **-4.5**)
* Removed type **fortress** (was **3**)
* Changed subtype **czl** from **4.5** to **3.5**

**Open All 6 Gold Rupee Chests**
* Changed **time** from **18.25** to **18.5**
* Added type **endon** with value **-0.25**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**Both Rusty Switches in Spirit Temple**
* Added type **gfadult** with value **2.5**
* Changed type **lightarrow** from **8** to **5**
* Removed type **fortress** (was **2.5**)

**Clear 10 Silver Rupee Rooms**
* Added type **gfadult** with value **1.5**
* Removed type **fortress** (was **1.5**)

**3 Swords, Tunics, Boots, and Shields**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**All 3 Elemental Arrows**
* Changed type **endon** from **-0.75** to **-1**
* Added type **gfadult** with value **3**
* Removed type **fortress** (was **3**)
* Added subtype **itemslots** with value **0.5**

**1 Skulltula from each Adult Dungeon**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**10 Songs**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**Map & Compass in Spirit Temple**
* Added type **gfadult** with value **3**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Removed type **fortress** (was **3**)
* Added subtype **czl** with value **3.5**

**Defeat 4 Different Iron Knuckles**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**Beat the Spirit Temple**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**3 Shields & 3 Boots**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**1 Unused Small Key in each Adult Dungeon**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**7 Maps**
* Changed **time** from **14.5** to **17.5**
* Changed type **selfsynergy** from **-3** to **0**

**Defeat 10 Different Stalfos**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)
* Changed subtype **czl** from **2.5** to **2**
* Removed subtype **bothzl** (was **-2.5**)

**Biggoron's Sword**
* Added type **gfadult** with value **2**
* Added type **incknife** with value **100**
* Removed type **fortress** (was **2**)
* Removed type **incsword** (was **100**)
* Changed subtype **bbprize** from **-1.75** to **-6**

**Green Gauntlets**
* Changed subtype **bulletbag** from **-3** to **-6**

**All 5 Skulltulas in Water Temple**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **czl** with value **3.5**

**Defeat Twinrova**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**Clear 8 Silver Rupee Rooms**
* Added type **gfadult** with value **1.5**
* Removed type **fortress** (was **1.5**)

**Din's Fire**
* Removed type **bothzl** (was **-1.25**)

**Fire Medallion**
* Removed subtype **pg** (was **1**)

**All 5 Skulltulas in Shadow Temple**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **czl** with value **3.5**

**All 5 Skulltulas in Spirit Temple**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**Open the Final Door of Spirit Trial**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**Open the Final Door of Shadow Trial**
* Changed type **lightarrow** from **8** to **5**
* Removed subtype **pg** (was **2**)

**3 Shields & 3 Tunics**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**Quiver (50)**
* Added type **gfadult** with value **3**
* Removed type **fortress** (was **3**)
* Added subtype **itemslots** with value **1**

**Defeat Meg (Purple Poe)**
* Changed type **forest** from **3** to **5**

**Beat the Fire Temple**
* Removed subtype **pg** (was **1**)

**Obtain all 5 Small Keys in Shadow Temple**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **czl** with value **3.5**

**Open the Final Door of Water Trial**
* Changed type **lightarrow** from **8** to **5**
* Removed subtype **pg** (was **2**)

**3 Swords & 3 Shields**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**Obtain 16 Different Heart Pieces**
* Added type **gfadult** with value **2**
* Removed type **fortress** (was **2**)

**Nayru's Love**
* Added type **gfadult** with value **2.5**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Removed type **fortress** (was **2.5**)
* Added subtype **czl** with value **3.5**

**All 5 Lake Hylia Skulltulas**
* Added subtype **softsoil** with value **0.75**

**Defeat Volvagia**
* Removed subtype **pg** (was **1**)

**Blue Gauntlets**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)
* Changed subtype **bulletbag** from **-3** to **-6**

**Spirit Temple Boss Key**
* Added type **gfadult** with value **3**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Removed type **fortress** (was **3**)
* Added subtype **czl** with value **3.5**

**Open 5 Gold Rupee Chests**
* Changed **time** from **10.5** to **10.75**
* Added type **endon** with value **-0.25**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**3 Shields**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**Light Arrows**
* Changed type **endon** from **-0.75** to **-1**
* Added type **gfadult** with value **2**
* Removed type **fortress** (was **2**)
* Removed subtype **chuczl** (was **2**)

**All 4 Wasteland/ Colossus area Skulltulas**
* Added type **gfchild** with value **2.5**
* Removed type **fortress** (was **2.5**)
* Added subtype **softsoil** with value **1**

**8 Different Unused Keys in Gerudo Training Grounds**
* Added type **gfadult** with value **3**
* Removed type **fortress** (was **3**)

**Open Forest Temple Boss Key Door**
* Removed type **pg** (was **1**)

**Farore's Wind**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **czl** with value **3.5**

**7 Different Unused Keys in Gerudo Training Grounds**
* Added type **gfadult** with value **3**
* Removed type **fortress** (was **3**)

**Win Bombchu Bowling Prize**
* Added type **gfadult** with value **1**
* Added type **gfboth** with value **-1**
* Added type **gfchild** with value **1**
* Removed type **fortress** (was **1**)

**Forest Temple Boss Key**
* Added type **gfadult** with value **1**
* Removed type **fortress** (was **1**)

**Obtain all 5 Small Keys in Forest Temple**
* Changed type **forest** from **3** to **5**

**Map & Compass in Forest Temple**
* Changed type **forest** from **3** to **5**

**Mirror Shield**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**Silver Gauntlets**
* Added type **gfadult** with value **3**
* Removed type **fortress** (was **3**)

**Double Magic**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **czl** with value **3.5**

**Double Defense**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **czl** with value **3.5**

**6 Different Unused Keys in Gerudo Training Grounds**
* Changed **jp** from **ゲルドの修練場の未使用の鍵6つ** to **ゲルドの修練場の未使用の鍵6つ(増殖禁止)**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)

**Defeat Amy (Green Poe)**
* Added type **gfadult** with value **3**
* Removed type **fortress** (was **3**)

**Desert Colossus HP**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**Defeat Nabooru-Knuckle**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**7 Hearts (no duping)**
* Changed **jp** from **ハート7つ** to **ハート7つ(複製禁止)**

**Fire Arrows**
* Added type **gfadult** with value **3**
* Removed type **fortress** (was **3**)
* Added subtype **itemslots** with value **0.5**

**Keaton Mask**
* Changed **time** from **8** to **8.25**

**Shadow Temple Boss Key**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **czl** with value **3.5**

**7 Magic Beans**
* Removed type **childreset** (was **0.5**)
* Added subtype **childreset** with value **0.5**

**All 4 Gerudo Valley area Skulltulas**
* Added type **gfadult** with value **2**
* Added type **gfchild** with value **2**
* Removed type **fortress** (was **2**)
* Added subtype **softsoil** with value **0.75**

**Gerudo's Card**
* Added type **gfadult** with value **2.5**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Removed type **fortress** (was **2.5**)

**5 Unused Keys in Gerudo Training Grounds**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)

**All 8 Death Mountain area Skulltulas**
* Changed **skill** from **0.5** to **1.25**
* Changed **time** from **7.5** to **8.5**
* Added subtype **softsoil** with value **1.5**

**Get Bombchu chest in Spirit Temple**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**Open the Final Door of Light Trial**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **czl** with value **3.5**

**All 4 Lon Lon Ranch area Skulltulas**
* Changed **time** from **6.75** to **8**
* Changed subtype **rang** from **2.5** to **2.75**
* Added subtype **zfchild** with value **2**

**Open 50 Rupee chest in Wasteland**
* Added type **gfchild** with value **2.5**
* Removed type **fortress** (was **2.5**)

**Forest Medallion**
* Added type **gfadult** with value **2**
* Removed type **fortress** (was **2**)

**All 5 Skulltulas in Forest Temple**
* Changed type **forest** from **3** to **5**

**Bronze Gauntlets**
* Changed subtype **bulletbag** from **-3** to **-6**

**All 8 Kakariko area Skulltulas**
* Added subtype **softsoil** with value **0.75**

**Plant 5 Magic Beans**
* Added subtype **softsoil** with value **0.75**

**37th Heart Piece (Child Fortress)**
* Added type **gfchild** with value **2.5**
* Removed type **fortress** (was **2.5**)

**4 Unused Keys in Gerudo Training Grounds**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)

**4 Unused Keys in Forest Temple**
* Changed type **forest** from **3** to **5**
* Added type **meg** with value **1**

**Requiem of Spirit**
* Added type **gfadult** with value **2.5**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Removed type **fortress** (was **2.5**)

**Stone of Agony**
* Changed type **skulls** from **6** to **4**

**All 4 Lost Woods area Skulltulas**
* Added subtype **softsoil** with value **1.25**

**3 Lake Hylia Skulltulas**
* Added subtype **softsoil** with value **0.75**

**3 Unused Keys in Gerudo Training Grounds**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)

**Water Temple Boss Key**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)

**Water Medallion**
* Added type **gfadult** with value **2**
* Removed type **fortress** (was **2**)

**Clear 4 Silver Rupee Rooms**
* Added type **gfadult** with value **1**
* Removed type **fortress** (was **1**)

**Fill all 4 Bottle Slots**
* Added subtype **incmilkbottles** with value **100**

**Both Hyrule Field area Skulltulas**
* Added type **gfadult** with value **1**
* Removed type **fortress** (was **1**)

**All 3 Kokiri Forest area Skulltulas**
* Added subtype **softsoil** with value **0.75**

**Bullet Bag (40)**
* Removed type **childreset** (was **1.25**)
* Added subtype **childreset** with value **0.5**
* Removed subtype **czl** (was **3**)

**Milk**
* Added subtype **incmilkbottles** with value **100**

**5 Magic Beans**
* Removed type **childreset** (was **0.5**)
* Added subtype **childreset** with value **0.5**

**Both Gerudo's Fortress area Skulltulas**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)

**Ice Arrows**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)
* Added subtype **itemslots** with value **0.5**

**Defeat a White Wolfos**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)

**Beat the Deku Tree**
* Changed subtype **czl** from **3** to **1.25**

**Beat Dodongo's Cavern**
* Added type **gfadult** with value **2**
* Removed type **fortress** (was **2**)

**Plant bean in Death Mountain Crater**
* Changed subtype **child2** from **2** to **3**
* Added subtype **softsoil** with value **0.75**

**3 Songs**
* Removed subtype **bothzl** (was **-1.25**)

**4 Songs**
* Removed subtype **bothzl** (was **-1.5**)

**Blue Fire**
* Removed type **aganon** (was **2.5**)
* Removed type **bganon** (was **-2.25**)
* Removed type **cganon** (was **2.25**)
* Added subtype **aganon** with value **2.5**
* Added subtype **bganon** with value **-2.25**
* Added subtype **cganon** with value **2.25**
* Added subtype **incmilkbottles** with value **-2**

**7 Different Bottled Contents**
* Added subtype **incmilkbottles** with value **100**

**Cow in House**
* Added subtype **gfadult** with value **0.75**
* Removed subtype **fortress** (was **0.75**)

**Ruto's Letter**
* Added subtype **incmilkbottles** with value **100**

**Both Gerudo Valley HPs**
* Added type **gfadult** with value **1.5**
* Added type **gfboth** with value **-1.5**
* Added type **gfchild** with value **1.5**
* Removed type **fortress** (was **1.5**)

**Fairy Slingshot**
* Removed subtype **czl** (was **3**)

**Map & Compass in Deku Tree**
* Removed subtype **czl** (was **3**)

**Defeat Queen Gohma**
* Changed subtype **czl** from **1** to **0.5**

**Blue Potion**
* Added subtype **incmilkbottles** with value **100**

**Silver Scale**
* Changed type **cuccorba** from **-3** to **-6**

**Exactly 30 Deku Sticks**
* Added subtype **dc** with value **0.5**

**Giant's Knife**
* Added type **incknife** with value **100**
* Removed type **incsword** (was **100**)

**Exactly 20 Deku Sticks**
* Added subtype **dc** with value **0.5**

**Defeat a Skull Kid**
* Changed rowtype **ms** from **3.25** to **1**

# Short Bingo

### Added goals
* Goal *20 Different Skulltulas* was added
* Goal *Clear 4 Silver Rupee Rooms* was added
* Goal *Defeat 3 Different Stalfos* was added
* Goal *6 Different Unused Keys in Gerudo Training Grounds* was added
* Goal *Exactly 30 Deku Sticks* was added
* Goal *Exactly 20 Deku Sticks* was added

### Removed goals
* Goal *Spooky Mask* was removed
* Goal *Two Fairy Spells* was removed
* Goal *Nayru's Love* was removed
* Goal *Defeat 5 Different Stalfos* was removed
* Goal *4 Songs* was removed
* Goal *Both HPs in Lost Woods* was removed
* Goal *9 Magic Beans* was removed
* Goal *6 Unused Keys in Gerudo Training Grounds* was removed
* Goal *30 Deku Sticks* was removed
* Goal *20 Deku Sticks* was removed

### Changed goals

**Din's Fire**
* Changed **time** from **17.5** to **12.75**

**Farore's Wind**
* Changed **time** from **17.25** to **12.75**

**3 Songs**
* Changed **time** from **13.5** to **12.75**

**Silver Gauntlets**
* Changed **time** from **13.75** to **12.75**

**Goron Bracelet**
* Changed **time** from **13** to **12**

**Double Magic**
* Changed **time** from **12.75** to **11.75**

**Magic Bar**
* Changed **time** from **11** to **10**

**Defeat a Skull Kid**
* Changed **time** from **10** to **2**
* Removed type **saria** (was **2.75**)
* Removed type **zl** (was **5.5**)
* Added subtype **saria** with value **1**

**Beat Jabu-Jabu's Belly**
* Changed **time** from **9.25** to **9.75**

**Defeat Barinade**
* Changed **time** from **9.25** to **9.5**

**Map & Compass in Jabu-Jabu**
* Changed **time** from **8.5** to **8.75**

**15 Different Skulltulas**
* Added type **incskulls** with value **100**

**7 Different Bottled Contents**
* Changed **jp** from **** to **ビンに詰めたアイテム7種類**

**5 Unused Keys in Gerudo Training Grounds**
* Changed **time** from **7** to **7.25**

**Boomerang**
* Changed **time** from **6.75** to **7.25**

**Defeat Big Octo**
* Changed **time** from **6.25** to **6.75**

**Open 50 Rupee Chest in Wasteland**
* Changed **jp** from **** to **幻影の砂漠の50ルピーの宝箱を開ける**
* Changed **time** from **6** to **6.75**

**2 Unused Keys in Gerudo Training Grounds**
* Changed **time** from **5.25** to **4.25**

**Hookshot**
* Changed **time** from **5** to **7.5**

**Milk**
* Changed **time** from **4.75** to **6.5**

**Bottled Poe**
* Changed **time** from **3** to **2.5**

**Open 3 Gold Rupee Chests**
* Changed **jp** from **** to **金ルピーの宝箱を3つ開ける**

**2 Skulltulas in Lon Lon Ranch**
* Changed **jp** from **** to **ロンロン牧場エリアの黄金のスタルチュラ2匹**

**Fairy Ocarina**
* Changed **time** from **0.5** to **1**

**Lens of Truth**
* Changed **time** from **0.25** to **1.25**

