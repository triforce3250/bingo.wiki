# TL;DR

Timing and synergy changes in a few areas. No new goals.

- Adjusted a few goal times which incorrectly included the `endon` time. Most notable are Beat Jabu goals and "Silver Gauntlets"
- Adjustments for new goal times after recent timings. Most notable are "5 Top Row Songs" and "4 Bottles of Milk"
- Added a few new synergies to handle RBA traps that require Back in Time showing up with Back in Time goals: `bulletbagchild2`, `silverscale`, `silverscalechild2`
  -  These are set up similar to the recently added `spiritzl` synergy which has the `min -2` synergy filter, which only activates if the targeted goal (Bullet Bag, Silver Scale) plus 2 goals with subtype synergy (expected to be an RBA trap goal + Back in Time goal) are all present
- Added a `jjump` synergy to account for antisynergies with "4 Bottles of Milk" and goals which do Jungle Jump
- Miscellaneous adjustments based on strong rows
  - Adding missing `marketgs` to ChildZL goals, Map/Compass/Boss Key synergies to X Different Heart Pieces goals, a few other missing or incorrect synergies
- Renamed a few synergies to clarify their usage. Notably `childchu` to `chucojiro` to reflect that this is for antisynergies with needing both Bottom of the Well bombchus and Cojiro, and `texttransfer` to `sariattg` and adding a `hpttg` for goals which use Glitched HP Text for Text Transfer Glitch (TTG). Removed some 0 synergies from the `chucojiro` column in cases where Child Cojiro is easily obtained, to avoid incorrect antisynergies
- Added a `shadowzl` synergy with `min -2` synergy filter to handle triple goal synergies which benefit from Shadow Temple with Zelda's Lullaby which weren't previously handled, specifically Boss Key goals
 
### Changed goals
 
**Fill 20 Item Inventory Slots**
* Removed type **botw** (was **0**)
* Added subtype **shadowzl** with value **2**
 
**5 Top Row Songs**
* Changed **time** from **18.25** to **14.25**
* Added type **czl** with value **5.75**
* Changed type **saria** from **4.75** to **2.75**
* Added type **sariattg** with value **4.5**
* Removed type **child2** (was **2.5**)
* Removed type **forest** (was **3**)
* Removed type **pg** (was **2.25**)
* Removed type **poachers** (was **3.5**)
* Removed type **texttransfer** (was **4.5**)
* Added subtype **child2** with value **2**
* Added subtype **swords** with value **0.5**
* Removed subtype **aganon** (was **0.25**)
* Removed subtype **bothzl** (was **-3.5**)
* Removed subtype **botw** (was **-1**)
* Removed subtype **childchu** (was **-1.5**)
* Removed subtype **chuczl** (was **1.5**)
* Removed subtype **czl** (was **3.5**)
 
**Defeat 10 Different Stalfos**
* Added type **jjump** with value **1**
* Added subtype **saria** with value **1.5**
* Added subtype **shadowzl** with value **2**
 
**1 Unused Small Key in each Adult Dungeon**
* Added subtype **saria** with value **1.5**
* Added subtype **shadowzl** with value **2**
 
**Clear 10 Silver Rupee Rooms**
* Changed type **bganon** from **-1.75** to **-0.75**
* Changed type **cganon** from **1.75** to **0.75**
* Added subtype **shadowzl** with value **2**
 
**7 Maps**
* Changed **time** from **17.5** to **16.5**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
* Changed rowtype **bottle** from **100** to **1**
 
**Open 3 Boss Key Doors**
* Added type **shadowzl** with value **2**
 
**All 3 Elemental Arrows**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **hpttg** with value **1.75**
* Added subtype **sariattg** with value **1.75**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)
* Removed subtype **texttransfer** (was **1.75**)
 
**All 8 Skulltulas in Bottom of the Well & Shadow Temple**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
* Added subtype **shadowzl** with value **2**
 
**1 Skulltula from each Adult Dungeon**
* Added subtype **saria** with value **1.5**
* Added subtype **shadowzl** with value **2**
 
**10 Songs**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **itemslots** with value **2**
* Removed subtype **childchu** (was **-1.5**)
* Removed subtype **chuczl** (was **1.5**)
 
**3 Swords, Tunics, Boots, and Shields**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **chucojiro** with value **-1**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**
* Removed subtype **childchu** (was **-1**)
 
**Two Fairy Spells**
* Changed subtype **child2** from **5.5** to **2.5**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **marketgs** with value **2**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)
 
**Beat Dodongo's Cavern & Fire Temple**
* Removed type **gfadult** (was **2**)
* Added subtype **gfadult** with value **2**
* Removed subtype **child2** (was **1.5**)
 
**Beat Jabu-Jabu's Belly & Water Temple**
* Changed **time** from **15.5** to **14.5**
* Added type **hpttg** with value **4.5**
 
**Obtain 4 Different Heart Containers**
* Added subtype **aganon** with value **1.25**
* Added subtype **bganon** with value **-1.25**
* Added subtype **bosskey** with value **2**
 
**All 4 Market area Skulltulas**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **silverscalechild2** with value **6**
 
**All 9 Soft Soil Skulltulas**
* Removed type **child2** (was **4**)
* Removed type **childchu** (was **0**)
* Removed type **zfchild** (was **1**)
* Added subtype **bosskey** with value **2**
* Added subtype **child2** with value **2**
* Added subtype **map** with value **3**
* Added subtype **swords** with value **0.5**
 
**Biggoron's Sword**
* Removed type **swords** (was **1**)
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **hpttg** with value **3.5**
* Added subtype **sariattg** with value **3.5**
* Added subtype **shadowzl** with value **2**
* Added subtype **swords** with value **1**
* Removed subtype **childchu** (was **-1.5**)
* Removed subtype **texttransfer** (was **3.5**)
 
**Green Gauntlets**
* Added type **chucojiro** with value **0**
* Added type **sariattg** with value **4.5**
* Removed type **childchu** (was **0**)
* Removed type **texttransfer** (was **4.5**)
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **child2** with value **2.5**
* Added subtype **map** with value **2**
* Added subtype **marketgs** with value **2**
* Added subtype **shadowzl** with value **2**
* Added subtype **silverscale** with value **-6**
* Added subtype **silverscalechild2** with value **6**
 
**All 5 Skulltulas in Water Temple**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)
 
**Map & Compass in Spirit Temple**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)
 
**Clear 8 Silver Rupee Rooms**
* Changed type **bganon** from **-1.75** to **-0.75**
* Changed type **cganon** from **1.75** to **0.75**
* Added subtype **shadowzl** with value **2**
 
**Din's Fire**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
* Changed subtype **marketgs** from **4** to **2**
* Added subtype **shadowzl** with value **2**
 
**Goron Bracelet**
* Added type **chucojiro** with value **0**
* Added type **sariattg** with value **4.5**
* Removed type **childchu** (was **0**)
* Removed type **texttransfer** (was **4.5**)
* Added subtype **map** with value **2**
* Added subtype **shadowzl** with value **2**
 
**All 5 Skulltulas in Shadow Temple**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)
 
**Open the Final Door of Spirit Trial**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)
 
**Quiver (50)**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)
 
**Defeat Meg (Purple Poe)**
* Added type **jjump** with value **1**
 
**Obtain all 5 Small Keys in Shadow Temple**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)
 
**Obtain 16 Different Heart Pieces**
* Added type **gfboth** with value **-2**
* Added type **gfchild** with value **2**
* Added subtype **bosskey** with value **1**
* Added subtype **compass** with value **3**
* Added subtype **map** with value **3**
 
**Nayru's Love**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)
 
**Fire Medallion**
* Removed subtype **child2** (was **1.5**)
 
**3 Swords & 3 Shields**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **chucojiro** with value **-1**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**
* Removed subtype **childchu** (was **-1**)
 
**Frog's HP**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **silverscalechild2** with value **6**
 
**Beat the Fire Temple**
* Removed subtype **child2** (was **1.5**)
 
**6 Maps**
* Changed **time** from **10.5** to **9.75**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
* Changed rowtype **bottle** from **1.5** to **1**
 
**Obtain 3 Different Heart Containers**
* Added subtype **aganon** with value **1.25**
* Added subtype **bganon** with value **-1.25**
* Added subtype **bosskey** with value **2**
 
**Light Arrows**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **hpttg** with value **4.25**
* Added subtype **sariattg** with value **4.25**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)
* Removed subtype **texttransfer** (was **4.25**)
 
**Saria's Song**
* Added type **chucojiro** with value **0**
* Added type **sariattg** with value **4.5**
* Removed type **childchu** (was **0**)
* Removed type **texttransfer** (was **4.5**)
* Added subtype **map** with value **2**
* Added subtype **shadowzl** with value **2**
 
**4 Bottles of Milk**
* Changed **skill** from **0.75** to **0.5**
* Changed **time** from **10.75** to **9**
* Added subtype **jjump** with value **-1**
 
**5 Zora area HPs**
* Added type **hpttg** with value **4.5**
* Added subtype **marketgs** with value **2**
* Changed rowtype **ms** from **100** to **2**
 
**All 4 Wasteland/ Colossus area Skulltulas**
* Removed type **childchu** (was **0**)
 
**8 Different Unused Keys in Gerudo Training Grounds**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)
* Changed rowtype **ms** from **7** to **4**
 
**Beat the Deku Tree & Forest Temple**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **silverscalechild2** with value **3**
 
**Defeat Volvagia**
* Removed subtype **child2** (was **1.5**)
 
**Blue Gauntlets**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **silverscale** with value **-6**
* Added subtype **silverscalechild2** with value **6**
 
**Spirit Temple Boss Key**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **hpttg** with value **4.5**
* Added subtype **sariattg** with value **4.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)
* Removed subtype **texttransfer** (was **4.5**)
 
**9 Songs**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **itemslots** with value **1**
* Removed subtype **childchu** (was **-1.5**)
 
**Farore's Wind**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)
 
**7 Different Unused Keys in Gerudo Training Grounds**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)
 
**Beat Jabu-Jabu's Belly**
* Changed **time** from **9.75** to **8.75**
* Added type **hpttg** with value **4.5**
 
**Forest Temple Boss Key**
* Added subtype **poachers** with value **2.25**
 
**4 Skulltulas in Shadow Temple**
* Added subtype **shadowzl** with value **2**
 
**Double Magic**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)
 
**Double Defense**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)
 
**Win Bombchu Bowling Prize**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
 
**Silver Gauntlets**
* Changed **time** from **8.75** to **7.75**
 
**Open the Final Door of Forest Trial**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
 
**Open 2 Boss Key Doors**
* Added type **shadowzl** with value **2**
 
**3 Swords & 3 Boots**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **chucojiro** with value **-1**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**
* Removed subtype **childchu** (was **-1**)
 
**Fire Arrows**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)
 
**Keaton Mask**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
* Added subtype **shadowzl** with value **2**
 
**All 4 Lon Lon Ranch area Skulltulas**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
 
**Defeat Barinade**
* Changed **time** from **8.5** to **8.25**
* Added type **hpttg** with value **4.5**
 
**Fairy Bow**
* Added type **jjump** with value **1**
 
**All 8 Death Mountain area Skulltulas**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
 
**Shadow Temple Boss Key**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)
 
**8 Songs**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)
 
**3 Boss Keys**
* Added type **shadowzl** with value **2**
 
**All 4 Gerudo Valley area Skulltulas**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
 
**Map & Compass in Jabu-Jabu**
* Added type **hpttg** with value **4.5**
 
**Open the Final Door of Light Trial**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)
 
**5 Maps**
* Changed **time** from **7** to **6.5**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
 
**Obtain 12 Different Heart Pieces**
* Added subtype **bosskey** with value **1**
* Added subtype **compass** with value **1.5**
* Added subtype **gfboth** with value **-1**
* Added subtype **gfchild** with value **1**
* Added subtype **map** with value **1.5**
 
**Open 50 Rupee chest in Wasteland**
* Removed type **childchu** (was **0**)
* Removed subtype **child2** (was **2**)
 
**Forest Medallion**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **hpttg** with value **3.75**
* Added subtype **sariattg** with value **3.75**
* Added subtype **silverscalechild2** with value **3**
* Removed subtype **botw** (was **-1**)
* Removed subtype **childchu** (was **-1**)
* Removed subtype **texttransfer** (was **3.75**)
 
**Bronze Gauntlets**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **silverscale** with value **-6**
* Added subtype **silverscalechild2** with value **6**
 
**7 Songs**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)
 
**All 8 Kakariko area Skulltulas**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
 
**37th Heart Piece (Child Fortress)**
* Removed type **childchu** (was **0**)
* Removed subtype **child2** (was **2**)
 
**Boomerang**
* Added type **hpttg** with value **4.5**
 
**4 Unused Keys in Forest Temple**
* Added subtype **saria** with value **1.5**
 
**500 Rupees**
* Changed subtype **bulletbag** from **-3** to **-6**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **chucojiro** with value **-1**
* Added subtype **silverscale** with value **-6**
* Added subtype **silverscalechild2** with value **6**
* Removed subtype **childchu** (was **-1**)
 
**All 5 Skulltulas in Dodongo's Cavern**
* Changed **skill** from **0** to **0.25**
* Changed **time** from **5.25** to **5.5**
 
**Beat the Forest Temple**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **silverscalechild2** with value **3**
 
**Water Medallion**
* Added subtype **hpttg** with value **4.5**
* Added subtype **sariattg** with value **4.5**
* Removed subtype **childchu** (was **-1**)
* Removed subtype **texttransfer** (was **4.5**)
 
**6 Songs**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)
 
**2 Boss Keys**
* Added type **shadowzl** with value **2**
 
**Clear 4 Silver Rupee Rooms**
* Added subtype **map** with value **2**
* Added subtype **shadowzl** with value **2**
 
**Bullet Bag (40)**
* Added type **bulletbagchild2** with value **6**
* Added subtype **cganon** with value **1**
* Added subtype **compass** with value **2**
* Added subtype **czl** with value **1**
* Added subtype **map** with value **2**
 
**Iron Boots**
* Changed rowtype **ms** from **2** to **1.25**
 
**Beat Dodongo's Cavern**
* Removed type **endon** (was **-1**)
* Removed type **gfadult** (was **2**)
* Added subtype **gfadult** with value **2**
 
**Defeat Phantom Ganon**
* Added subtype **bulletbagchild2** with value **2.5**
* Added subtype **silverscalechild2** with value **2.5**
 
**Plant bean in Death Mountain Crater**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
 
**Map & Compass in Shadow Temple**
* Added subtype **shadowzl** with value **2**
 
**4 Songs**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)
 
**Giant's Wallet**
* Changed subtype **bulletbag** from **-3** to **-6**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **chucojiro** with value **-1**
* Added subtype **silverscale** with value **-6**
* Added subtype **silverscalechild2** with value **6**
* Removed subtype **childchu** (was **-1**)
 
**4 Maps**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
 
**Blue Fire**
* Removed subtype **incmilkbottles** (was **-2**)
 
**All 3 Skulltulas in Ice Cavern**
* Changed rowtype **ms** from **1** to **2**
 
**Fairy Slingshot**
* Added subtype **cganon** with value **1**
* Added subtype **czl** with value **0.5**
 
**Map & Compass in Deku Tree**
* Added subtype **cganon** with value **1**
* Added subtype **czl** with value **0.5**
 
**Defeat Queen Gohma**
* Changed subtype **czl** from **0.5** to **1**
 
**3 Swords & 3 Tunics**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **chucojiro** with value **-1**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**
* Removed subtype **childchu** (was **-1**)
 
**Blue Potion**
* Added subtype **bulletbag** with value **-3**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**
* Removed subtype **childchu** (was **-1.5**)
 
**Silver Scale**
* Added type **silverscale** with value **100**
* Added type **silverscalechild2** with value **6**
* Removed type **cuccorba** (was **-6**)
 
**All 3 Skulltulas in Bottom of the Well**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
 
**Defeat King Dodongo**
* Removed type **endon** (was **-0.5**)
 
**3 Swords**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **chucojiro** with value **-1**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**
* Removed subtype **childchu** (was **-1**)
 
**Exactly 30 Deku Sticks**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **chucojiro** with value **-0.5**
* Removed subtype **childchu** (was **-0.5**)
 
**Quiver (40)**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)
 
**Bolero of Fire**
* Added subtype **lightarrow** with value **-1.5**
 
**Giant's Knife**
* Removed type **swords** (was **1**)
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**
* Added subtype **swords** with value **1**
 
**Bomb Bag (30)**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)
 
**Bullet Bag (50)**
* Added type **bulletbagchild2** with value **6**
 
**Map & Compass in Bottom of the Well**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
* Removed subtype **childchu** (was **-2.5**)
 
**4 Skulltulas in Shadow Temple**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **2** to **3**
 
**Mirror Shield**
* Changed **time** from **10** to **8**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **3.5** to **2**
* Added type **spirithover** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **0.75** to **1.5**
* Added subtype **spiritzl** with value **2**
 
**Silver Gauntlets**
* Changed **time** from **9.75** to **8.75**
* Added type **gfadult** with value **3**
* Changed type **spirit** from **3.25** to **2**
* Added type **spirithover** with value **0.5**
* Removed type **fortress** (was **3**)
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **0.75** to **1.5**
* Added subtype **spiritzl** with value **2**
 
**3 Tunics & 3 Boots**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1** to **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)
 
**5 Compasses**
* Changed subtype **hearts4** from **1** to **1.5**
* Changed subtype **skulls** from **1** to **1.5**
 
**Double Magic**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Added subtype **spiritzl** with value **2**
 
**Double Defense**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **0.25** to **0.5**
* Added subtype **spiritzl** with value **2**
 
**6 Different Unused Keys in Gerudo Training Grounds**
* Changed **jp** from **ゲルドの修練場の未使用の鍵6つ** to **ゲルドの修練場の未使用の鍵6つ(増殖禁止)**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)
* Changed subtype **hovers** from **0.75** to **0.5**
* Changed subtype **skulls** from **0.25** to **1**
 
**Beat Jabu-Jabu's Belly**
* Changed **time** from **8.75** to **9.75**
* Changed subtype **skulls** from **1.25** to **2.5**
 
**Defeat Amy (Green Poe)**
* Added type **gfadult** with value **3**
* Removed type **fortress** (was **3**)
* Changed subtype **skulls** from **0.5** to **1.5**
 
**Map & Compass in Fire Temple**
* Changed **time** from **8.75** to **7.25**
* Changed subtype **skulls** from **0.25** to **0.75**
 
**Desert Colossus HP**
* Changed **time** from **8.75** to **7.75**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **3** to **2**
* Added type **spirithover** with value **0.5**
* Removed type **fortress** (was **2.5**)
* Added subtype **hovers** with value **0.25**
* Added subtype **poachers** with value **0.25**
* Changed subtype **skulls** from **0.75** to **1.5**
* Added subtype **spiritzl** with value **2**
* Removed subtype **map** (was **3**)
 
**Defeat Nabooru-Knuckle**
* Changed **skill** from **1** to **0.75**
* Changed **time** from **9** to **8.75**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **8** to **5**
* Removed type **fortress** (was **2.5**)
* Changed subtype **skulls** from **0.5** to **2**
* Added subtype **spiritzl** with value **2**
 
**Open the Final Door of Forest Trial**
* Removed type **childreset** (was **1.25**)
* Added subtype **skulls** with value **0.5**
 
**20 Different Skulltulas**
* Added subtype **wallet** with value **1**
 
**Open 2 Boss Key Doors**
* Changed subtype **hearts4** from **0.25** to **1.25**
 
**3 Swords & 3 Boots**
* Added type **wallet** with value **1**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1** to **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)
 
**7 Hearts (no duping)**
* Changed **jp** from **ハート7つ** to **ハート7つ(複製禁止)**
* Added subtype **skulls** with value **1**
 
**Fire Arrows**
* Added type **gfadult** with value **2**
* Removed type **fortress** (was **3**)
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **itemslots** with value **0.5**
* Changed subtype **skulls** from **0.25** to **1**
 
**Keaton Mask**
* Changed **time** from **8** to **8.25**
* Changed type **chuczl** from **2** to **1.5**
* Added subtype **skulls** with value **1**
* Added subtype **spiritzl** with value **2**
 
**Defeat Barinade**
* Changed subtype **skulls** from **1.25** to **2.5**
 
**Fairy Bow**
* Changed subtype **skulls** from **1** to **2**
 
**Shadow Temple Boss Key**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **0.25** to **1.5**
* Added subtype **spiritzl** with value **2**
 
**1 Skulltula from each Child Dungeon**
* Changed subtype **skulls** from **2** to **3.5**
 
**8 Songs**
* Added type **storms** with value **1**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **spiritzl** with value **2**
 
**3 Boots**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1** to **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)
 
**7 Magic Beans**
* Removed type **childreset** (was **0.5**)
* Added subtype **childreset** with value **0.5**
 
**All 4 Gerudo Valley area Skulltulas**
* Added type **gfadult** with value **2**
* Added type **gfchild** with value **2**
* Removed type **fortress** (was **2**)
* Added subtype **poachers** with value **1**
* Changed subtype **skulls** from **2** to **3.5**
* Added subtype **softsoil** with value **1.5**
 
**Gerudo's Card**
* Added type **gfadult** with value **2.5**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Removed type **fortress** (was **2.5**)
* Changed subtype **skulls** from **0.5** to **1**
 
**5 Unused Keys in Gerudo Training Grounds**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)
* Removed type **longshot** (was **1.5**)
* Changed subtype **hovers** from **1.75** to **0.5**
* Added subtype **longshot** with value **1.5**
* Changed subtype **skulls** from **0.25** to **1**
 
**All 4 Skulltulas in Deku Tree**
* Removed type **quiver** (was **1.75**)
* Changed subtype **childreset** from **1.25** to **0.5**
* Added subtype **quiver** with value **0.5**
* Changed subtype **skulls** from **2** to **3**
 
**Map & Compass in Jabu-Jabu**
* Changed subtype **skulls** from **0.75** to **2.5**
 
**All 8 Death Mountain area Skulltulas**
* Changed **skill** from **0.5** to **1.25**
* Changed **time** from **7.5** to **8.5**
* Added type **childreset** with value **1.25**
* Changed subtype **skulls** from **4** to **5**
* Added subtype **softsoil** with value **2.5**
* Removed subtype **childreset** (was **1.25**)
 
**Get Bombchu chest in Spirit Temple**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **5** to **2**
* Removed type **fortress** (was **2.5**)
* Changed subtype **skulls** from **0.75** to **2**
* Added subtype **spiritzl** with value **2**
 
**Open the Final Door of Light Trial**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **0.25** to **0.5**
* Added subtype **spiritzl** with value **2**
 
**5 Maps**
* Changed subtype **skulls** from **0.5** to **1.5**
 
**Obtain 12 Different Heart Pieces**
* Added subtype **gfadult** with value **1**
* Added subtype **skulls** with value **1**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)
 
**All 4 Lon Lon Ranch area Skulltulas**
* Changed **time** from **6.75** to **8**
* Added subtype **childreset** with value **1**
* Changed subtype **rang** from **2.5** to **2.75**
* Changed subtype **skulls** from **2** to **3**
* Added subtype **zfchild** with value **2**
 
**All 4 Child Zora's Domain area Skulltulas**
* Changed subtype **skulls** from **2** to **3**
* Added subtype **softsoil** with value **0.75**
 
**Open 50 Rupee chest in Wasteland**
* Added type **childreset** with value **1.25**
* Added type **gfchild** with value **2.5**
* Removed type **fortress** (was **2.5**)
* Added subtype **gfadult** with value **0.25**
* Added subtype **poachers** with value **1.5**
* Changed subtype **skulls** from **0.5** to **1**
* Added subtype **softsoil** with value **2**
* Removed subtype **childreset** (was **1.25**)
 
**Forest Medallion**
* Added type **gfadult** with value **2**
* Removed type **fortress** (was **2**)
* Changed subtype **skulls** from **0.75** to **1.5**
 
**All 5 Skulltulas in Forest Temple**
* Changed type **forest** from **3** to **5**
 
**Defeat Dark Link**
* Changed **skill** from **0.25** to **0.75**
* Changed **time** from **6.75** to **6.5**
* Removed type **dc** (was **2**)
* Changed subtype **bbprize** from **-2** to **-4**
* Added subtype **dc** with value **2**
* Changed subtype **skulls** from **0.25** to **0.5**
* Removed subtype **botw** (was **-1**)
* Removed subtype **childchu** (was **-2.5**)
 
**Longshot**
* Changed **skill** from **0** to **0.75**
* Removed type **dc** (was **2**)
* Changed subtype **bbprize** from **-2** to **-4**
* Added subtype **dc** with value **2**
* Changed subtype **hovers** from **0.25** to **0.5**
* Changed subtype **skulls** from **0.25** to **0.5**
* Removed subtype **botw** (was **-1**)
* Removed subtype **childchu** (was **-2.5**)
 
**Bronze Gauntlets**
* Changed subtype **bulletbag** from **-3** to **-6**
 
**Open the Final Door of Fire Trial**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **0.25** to **0.5**
 
**7 Songs**
* Added type **storms** with value **1**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **spiritzl** with value **2**
 
**4 Compasses**
* Added subtype **skulls** with value **0.5**
 
**All 8 Kakariko area Skulltulas**
* Added subtype **childreset** with value **1**
* Added subtype **poachers** with value **2**
* Changed subtype **skulls** from **4** to **5**
* Added subtype **softsoil** with value **0.75**
 
**Epona's Song**
* Changed subtype **marketgs** from **2** to **3**
* Changed subtype **skulls** from **0.5** to **1.5**
* Changed subtype **songs10** from **3** to **6**
 
**Plant 5 Magic Beans**
* Added subtype **softsoil** with value **1.25**
 
**37th Heart Piece (Child Fortress)**
* Added type **gfchild** with value **2.5**
* Removed type **fortress** (was **2.5**)
* Added subtype **gfadult** with value **0.25**
* Added subtype **skulls** with value **1**
* Added subtype **softsoil** with value **1.5**
 
**4 Unused Keys in Gerudo Training Grounds**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)
* Removed type **longshot** (was **0.75**)
* Added subtype **longshot** with value **0.75**
* Changed subtype **skulls** from **0.25** to **1**
 
**Defeat Big Octo**
* Changed subtype **skulls** from **0.75** to **2.5**
 
**Boomerang**
* Changed subtype **skulls** from **1** to **2.5**
 
**4 Unused Keys in Forest Temple**
* Changed type **forest** from **3** to **5**
* Added type **incforestrooms** with value **100**
* Added type **meg** with value **1**
* Changed subtype **skulls** from **1.5** to **2.25**
 
**Beat the Shadow Temple**
* Changed **time** from **6** to **5.75**
* Changed subtype **poachers** from **0.25** to **0.5**
* Removed subtype **skulls** (was **0.25**)
* Changed rowtype **ms** from **3.75** to **10**
 
**Requiem of Spirit**
* Added type **gfadult** with value **2.5**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Changed type **spirit** from **2.5** to **2**
* Removed type **fortress** (was **2.5**)
* Changed subtype **map** from **2** to **3**
* Changed subtype **poachers** from **-0.25** to **0.25**
* Changed subtype **skulls** from **0.75** to **1.5**
* Added subtype **spiritzl** with value **2**
 
**Stone of Agony**
* Changed type **skulls** from **6** to **4**
 
**All 4 Lost Woods area Skulltulas**
* Changed subtype **skulls** from **2** to **3**
* Added subtype **softsoil** with value **1.25**
 
**3 Lake Hylia Skulltulas**
* Added subtype **softsoil** with value **1.5**
 
**3 Unused Keys in Gerudo Training Grounds**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)
* Changed subtype **hovers** from **0.75** to **0.5**
* Changed subtype **skulls** from **0.25** to **1**
 
**All 5 Skulltulas in Dodongo's Cavern**
* Changed subtype **skulls** from **2.5** to **3.75**
 
**Beat the Forest Temple**
* Changed subtype **skulls** from **0.75** to **1.5**
 
**Water Temple Boss Key**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)
* Changed subtype **skulls** from **0.25** to **1**
 
**Water Medallion**
* Added type **gfadult** with value **2**
* Removed type **fortress** (was **2**)
 
**Golden Gauntlets**
* Changed subtype **skulls** from **0.25** to **0.5**
 
**6 Songs**
* Added type **storms** with value **1**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **spiritzl** with value **2**
 
**Clear 4 Silver Rupee Rooms**
* Added type **gfadult** with value **1**
* Removed type **fortress** (was **1**)
* Added subtype **poachers** with value **0.5**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)
 
**Fill all 4 Bottle Slots**
* Added subtype **incmilkbottles** with value **100**
* Added subtype **softsoil** with value **0.75**
 
**Both Hyrule Field area Skulltulas**
* Changed **time** from **4.25** to **3.5**
* Added type **gfadult** with value **1**
* Removed type **fortress** (was **1**)
* Added subtype **poachers** with value **0.5**
* Changed subtype **skulls** from **1** to **1.5**
 
**All 3 Kokiri Forest area Skulltulas**
* Changed subtype **skulls** from **1.5** to **2**
* Added subtype **softsoil** with value **0.75**
 
**Bullet Bag (40)**
* Removed type **childreset** (was **1.25**)
* Added subtype **childreset** with value **0.5**
* Added subtype **skulls** with value **1**
* Removed subtype **czl** (was **3**)
 
**Milk**
* Added subtype **incmilkbottles** with value **100**
* Changed subtype **marketgs** from **2** to **3**
* Changed subtype **skulls** from **0.5** to **1.5**
 
**5 Magic Beans**
* Removed type **childreset** (was **0.5**)
* Changed subtype **child2** from **1** to **2**
* Added subtype **childreset** with value **0.5**
 
**Both Gerudo's Fortress area Skulltulas**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)
* Changed subtype **skulls** from **1.25** to **2**
 
**Ice Arrows**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)
* Changed subtype **hovers** from **0.75** to **0.5**
* Added subtype **itemslots** with value **0.5**
* Changed subtype **skulls** from **0.25** to **1**
 
**All 3 Skulltulas in Ice Cavern**
* Changed **time** from **4.25** to **3.75**
* Added subtype **incicspskulls** with value **100**
* Changed subtype **skulls** from **1.5** to **3**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)
 
**Map & Compass in Ice Cavern**
* Changed subtype **skulls** from **1** to **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)
 
**Iron Boots**
* Added type **incboot** with value **100**
* Changed subtype **skulls** from **1** to **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)
 
**Defeat a White Wolfos**
* Changed **time** from **4.75** to **4.25**
* Added type **endon** with value **-0.25**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)
* Changed subtype **hearts3** from **0.5** to **1.5**
* Changed subtype **skulls** from **0.25** to **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)
 
**Beat the Deku Tree**
* Changed subtype **czl** from **3** to **1.25**
* Changed subtype **skulls** from **0.25** to **1**
 
**Beat Dodongo's Cavern**
* Added type **gfadult** with value **2**
* Removed type **fortress** (was **2**)
 
**All 4 Skulltulas in Jabu-Jabu**
* Changed subtype **skulls** from **2** to **3**
 
**Defeat Phantom Ganon**
* Changed subtype **skulls** from **0.75** to **1.5**
 
**Plant bean in Death Mountain Crater**
* Added type **childreset** with value **1.25**
* Changed subtype **child2** from **2** to **3**
* Changed subtype **skulls** from **0.5** to **1**
* Added subtype **softsoil** with value **1.5**
* Removed subtype **childreset** (was **1.25**)
 
**Map & Compass in Shadow Temple**
* Changed subtype **poachers** from **0.25** to **0.5**
 
**Defeat Bongo-Bongo**
* Changed subtype **poachers** from **0.25** to **0.5**
* Removed subtype **skulls** (was **0.25**)
* Changed rowtype **ms** from **3.75** to **10**
 
**3 Songs**
* Added type **storms** with value **1**
* Added subtype **spiritzl** with value **2**
 
**4 Songs**
* Added type **storms** with value **1**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **spiritzl** with value **2**
 
**4 Maps**
* Added subtype **skulls** with value **0.5**
 
**Blue Fire**
* Removed type **aganon** (was **2.5**)
* Removed type **bganon** (was **-2.25**)
* Removed type **cganon** (was **2.25**)
* Added subtype **aganon** with value **2.5**
* Added subtype **bganon** with value **-2.25**
* Added subtype **cganon** with value **2.25**
* Added subtype **incmilkbottles** with value **-2**
* Changed subtype **skulls** from **0.75** to **1.5**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)
 
**7 Different Bottled Contents**
* Changed subtype **child2** from **3** to **1**
* Added subtype **incmilkbottles** with value **100**
 
**Cow in House**
* Added subtype **gfadult** with value **0.75**
* Removed subtype **fortress** (was **0.75**)
 
**Ruto's Letter**
* Added subtype **incmilkbottles** with value **100**
* Changed subtype **skulls** from **0.5** to **1**
* Added subtype **softsoil** with value **0.75**
 
**All 4 Adult Zora's Domain area Skulltulas**
* Changed subtype **skulls** from **2** to **3.5**
 
**Both Gerudo Valley HPs**
* Added type **gfadult** with value **1.5**
* Added type **gfboth** with value **-1.5**
* Added type **gfchild** with value **1.5**
* Removed type **fortress** (was **1.5**)
* Changed subtype **hovers** from **0.5** to **0.25**
* Changed subtype **skulls** from **0.25** to **1**
* Added subtype **softsoil** with value **1.5**
 
**Ice Cavern HP**
* Changed **time** from **3.5** to **3**
* Changed subtype **skulls** from **1** to **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)
 
**Fairy Slingshot**
* Added subtype **skulls** with value **1**
* Removed subtype **czl** (was **3**)
 
**Map & Compass in Deku Tree**
* Changed subtype **skulls** from **0.5** to **1**
* Removed subtype **czl** (was **3**)
 
**Defeat Queen Gohma**
* Changed subtype **czl** from **1** to **0.5**
* Changed subtype **skulls** from **0.25** to **1**
 
**Open 3 Gold Rupee Chests**
* Added type **storms** with value **1**
 
**3 Swords & 3 Tunics**
* Added type **wallet** with value **1**
* Changed subtype **skulls** from **0.5** to **1.5**
 
**Blue Potion**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **incmilkbottles** with value **100**
 
**Silver Scale**
* Changed type **cuccorba** from **-3** to **-6**
* Added subtype **softsoil** with value **0.75**
 
**All 3 Skulltulas in Bottom of the Well**
* Added subtype **incbotwspskulls** with value **100**
* Changed subtype **skulls** from **1.5** to **2.5**
 
**Ganon's Castle Boss Key**
* Changed subtype **skulls** from **0.25** to **0.5**
 
**3 Tunics**
* Changed subtype **skulls** from **0.5** to **1.5**
 
**2 Skulltulas in Lon Lon Ranch**
* Added subtype **childreset** with value **1**
* Changed subtype **skulls** from **1** to **1.5**
 
**Map & Compass in Dodongo's Cavern**
* Added subtype **skulls** with value **0.75**
 
**Zora Tunic**
* Changed subtype **skulls** from **0.25** to **1**
 
**Exactly 30 Deku Sticks**
* Added subtype **dc** with value **0.5**
* Changed rowtype **ms** from **2** to **0.5**
 
**Quiver (40)**
* Changed subtype **childchu** from **-2.5** to **-1.5**
 
**Minuet of Forest**
* Changed subtype **skulls** from **0.5** to **1.25**
 
**Giant's Knife**
* Added type **incknife** with value **100**
* Added type **wallet** with value **1**
* Removed type **incsword** (was **100**)
 
**Bomb Bag (30)**
* Added type **bbprize** with value **2.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
 
**Exactly 20 Deku Sticks**
* Added subtype **dc** with value **0.5**
* Changed rowtype **ms** from **1** to **0.5**
 
**Defeat a Skull Kid**
* Changed rowtype **ms** from **3.25** to **1**
 
**30 Deku Nuts**
* Added subtype **skulls** with value **0.5**

