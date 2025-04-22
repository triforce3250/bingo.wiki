# TL;DR

Timing and synergy changes in a few areas. No new goals.

- Adjusted a few goal times which incorrectly included the `endon` time. Most notable are Beat Jabu goals and "Silver Gauntlets"
- Adjustments for new goal times after recent timings. Most notable are "5 Top Row Songs" and "4 Bottles of Milk"
- Added a few new synergies to handle RBA traps that require Back in Time showing up with Back in Time goals: `bulletbagchild2`, `silverscale`, `silverscalechild2`
  -  These are set up similar to the recently added `spiritzl` synergy which has the `min -2` synergy filter, which only activates if the targeted goal (Bullet Bag, Silver Scale) plus 2 goals with subtype synergy (expected to be an RBA trap goal + Back in Time goal) are all present
- Added a `jjump` synergy to account for antisynergies with "4 Bottles of Milk" and goals which do Jungle Jump
- Miscellaneous adjustments based on strong rows
  - Adding missing `marketgs` to ChildZL goals, Map/Compass/Boss Key synergies to X Different Heart Pieces goals, a few other missing or incorrect synergies


### Changed goals

**Fill 20 Item Inventory Slots**
* Removed type **botw** (was **0**)

**5 Top Row Songs**
* Changed **time** from **18.25** to **14.25**
* Added type **czl** with value **5.75**
* Removed type **child2** (was **2.5**)
* Removed type **forest** (was **3**)
* Removed type **pg** (was **2.25**)
* Removed type **poachers** (was **3.5**)
* Removed type **saria** (was **4.75**)
* Added subtype **child2** with value **2**
* Added subtype **saria** with value **2.75**
* Added subtype **swords** with value **0.5**
* Removed subtype **aganon** (was **0.25**)
* Removed subtype **bothzl** (was **-3.5**)
* Removed subtype **botw** (was **-1**)
* Removed subtype **childchu** (was **-1.5**)
* Removed subtype **chuczl** (was **1.5**)
* Removed subtype **czl** (was **3.5**)

**Defeat 10 Different Stalfos**
* Added type **jjump** with value **1**

**10 Songs**
* Added subtype **itemslots** with value **2**

**3 Swords, Tunics, Boots, and Shields**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**

**Two Fairy Spells**
* Changed subtype **child2** from **5.5** to **2.5**
* Added subtype **marketgs** with value **2**

**Beat Dodongo's Cavern & Fire Temple**
* Removed type **gfadult** (was **2**)
* Added subtype **gfadult** with value **2**

**Beat Jabu-Jabu's Belly & Water Temple**
* Changed **time** from **15.5** to **14.5**

**Obtain 4 Different Heart Containers**
* Added subtype **bosskey** with value **2**

**All 4 Market area Skulltulas**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **silverscalechild2** with value **6**

**All 9 Soft Soil Skulltulas**
* Removed type **child2** (was **4**)
* Removed type **zfchild** (was **1**)
* Added subtype **child2** with value **2**
* Added subtype **swords** with value **0.5**

**Biggoron's Sword**
* Removed type **swords** (was **1**)
* Added subtype **swords** with value **1**

**Green Gauntlets**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **marketgs** with value **2**
* Added subtype **silverscale** with value **-6**
* Added subtype **silverscalechild2** with value **6**

**Din's Fire**
* Changed subtype **marketgs** from **4** to **2**

**Defeat Meg (Purple Poe)**
* Added type **jjump** with value **1**

**Obtain 16 Different Heart Pieces**
* Added subtype **bosskey** with value **1**
* Added subtype **compass** with value **3**
* Added subtype **map** with value **3**

**3 Swords & 3 Shields**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**

**Frog's HP**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **silverscalechild2** with value **6**

**Obtain 3 Different Heart Containers**
* Added subtype **bosskey** with value **2**

**4 Bottles of Milk**
* Changed **skill** from **0.75** to **0.5**
* Changed **time** from **10.75** to **9**
* Added subtype **jjump** with value **-1**

**5 Zora area HPs**
* Added subtype **marketgs** with value **2**

**Beat the Deku Tree & Forest Temple**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **silverscalechild2** with value **3**

**Blue Gauntlets**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **silverscale** with value **-6**
* Added subtype **silverscalechild2** with value **6**

**9 Songs**
* Added subtype **itemslots** with value **1**

**Beat Jabu-Jabu's Belly**
* Changed **time** from **9.75** to **8.75**

**Forest Temple Boss Key**
* Added subtype **poachers** with value **2.25**

**Silver Gauntlets**
* Changed **time** from **8.75** to **7.75**

**3 Swords & 3 Boots**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**

**Defeat Barinade**
* Changed **time** from **8.5** to **8.25**

**Fairy Bow**
* Added type **jjump** with value **1**

**Obtain 12 Different Heart Pieces**
* Added subtype **bosskey** with value **1**
* Added subtype **compass** with value **1.5**
* Added subtype **map** with value **1.5**

**Forest Medallion**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **silverscalechild2** with value **3**

**Bronze Gauntlets**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **silverscale** with value **-6**
* Added subtype **silverscalechild2** with value **6**

**500 Rupees**
* Changed subtype **bulletbag** from **-3** to **-6**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **silverscale** with value **-6**
* Added subtype **silverscalechild2** with value **6**

**All 5 Skulltulas in Dodongo's Cavern**
* Changed **skill** from **0** to **0.25**
* Changed **time** from **5.25** to **5.5**

**Beat the Forest Temple**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **silverscalechild2** with value **3**

**Clear 4 Silver Rupee Rooms**
* Added subtype **map** with value **2**

**Bullet Bag (40)**
* Added type **bulletbagchild2** with value **6**
* Added subtype **compass** with value **2**
* Added subtype **map** with value **2**

**Beat Dodongo's Cavern**
* Removed type **endon** (was **-1**)
* Removed type **gfadult** (was **2**)
* Added subtype **gfadult** with value **2**

**Defeat Phantom Ganon**
* Added subtype **bulletbagchild2** with value **2.5**
* Added subtype **silverscalechild2** with value **2.5**

**Giant's Wallet**
* Changed subtype **bulletbag** from **-3** to **-6**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **silverscale** with value **-6**
* Added subtype **silverscalechild2** with value **6**

**Blue Fire**
* Removed subtype **incmilkbottles** (was **-2**)

**3 Swords & 3 Tunics**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**

**Blue Potion**
* Added subtype **bulletbag** with value **-3**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**

**Silver Scale**
* Added type **silverscale** with value **100**
* Added type **silverscalechild2** with value **6**
* Removed type **cuccorba** (was **-6**)

**Defeat King Dodongo**
* Changed **time** from **3** to **2.5**

**3 Swords**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**

**Exactly 30 Deku Sticks**
* Added subtype **bulletbagchild2** with value **3**

**Bolero of Fire**
* Added subtype **lightarrow** with value **-1.5**

**Giant's Knife**
* Removed type **swords** (was **1**)
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**
* Added subtype **swords** with value **1**

**Bullet Bag (50)**
* Added type **bulletbagchild2** with value **6**