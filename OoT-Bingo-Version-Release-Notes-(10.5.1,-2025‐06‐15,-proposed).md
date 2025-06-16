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
- Adjusted the time of a couple long goals ("Clear 10 Silver Rupee Rooms", "Quiver (50)") after retimings.

# Normal Bingo

### Changed goals

**Open All 6 Gold Rupee Chests**
* Changed **time** from **18.5** to **16.5**
* Changed type **selfsynergy** from **-1** to **-3**

**Fill 20 Item Inventory Slots**
* Changed **time** from **19** to **18.5**
* Changed type **gfadult** from **2.5** to **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **botw** (was **0**)
* Added subtype **childreset** with value **0.5**
* Added subtype **shadowzl** with value **2**
* Added subtype **softsoil** with value **3**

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
* Changed **skill** from **0.5** to **1**
* Changed **time** from **18** to **17**
* Added type **endon** with value **-0.5**
* Added type **jjump** with value **1**
* Added subtype **saria** with value **1.5**
* Added subtype **shadowzl** with value **2**

**1 Unused Small Key in each Adult Dungeon**
* Added subtype **saria** with value **1.5**
* Added subtype **shadowzl** with value **2**

**Clear 10 Silver Rupee Rooms**
* Changed **skill** from **0.5** to **1**
* Changed **time** from **17.5** to **18.5**
* Changed type **bganon** from **-1.75** to **-0.75**
* Changed type **cganon** from **1.75** to **0.75**
* Added type **endon** with value **-0.5**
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
* Changed **time** from **15.5** to **16.5**
* Changed type **selfsynergy** from **-2** to **-1**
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

**9 Hearts (no duping)**
* Changed **time** from **15** to **18**
* Changed type **selfsynergy** from **-3** to **0**

**Obtain 4 Different Heart Containers**
* Changed **time** from **14.75** to **15.75**
* Changed type **selfsynergy** from **-1** to **0**
* Added subtype **aganon** with value **1.25**
* Added subtype **bganon** with value **-1.25**
* Added subtype **bosskey** with value **2**

**All 4 Market area Skulltulas**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **silverscalechild2** with value **6**

**All 9 Soft Soil Skulltulas**
* Changed **skill** from **1** to **1.5**
* Removed type **child2** (was **4**)
* Removed type **childchu** (was **0**)
* Added subtype **bosskey** with value **2**
* Added subtype **child2** with value **2**
* Added subtype **gfboth** with value **-0.25**
* Added subtype **hearts3** with value **1**
* Added subtype **hearts4** with value **0.5**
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
* Added type **endon** with value **-0.5**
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
* Changed **skill** from **0** to **0.5**
* Changed **time** from **12.5** to **13.5**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)

**Defeat Meg (Purple Poe)**
* Added type **jjump** with value **1**

**Obtain all 5 Small Keys in Shadow Temple**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)

**Obtain 16 Different Heart Pieces**
* Changed **time** from **12.25** to **10.25**
* Added type **gfboth** with value **-2**
* Added type **gfchild** with value **2**
* Changed type **selfsynergy** from **-1** to **-3**
* Added subtype **bosskey** with value **1**
* Added subtype **compass** with value **3**
* Added subtype **map** with value **3**
* Added subtype **spirithover** with value **1**
* Removed subtype **spirit** (was **1**)

**Nayru's Love**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)
* Changed rowtype **hookshot** from **2.5** to **1**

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
* Changed **time** from **10.5** to **9.5**
* Changed type **selfsynergy** from **-1** to **-2**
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
* Added type **jabu** with value **1.5**
* Added type **rang** with value **2.75**
* Added subtype **marketgs** with value **2**
* Changed rowtype **ms** from **100** to **0**

**All 4 Wasteland/ Colossus area Skulltulas**
* Removed type **childchu** (was **0**)
* Added subtype **gfboth** with value **-0.25**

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
* Changed **time** from **9.5** to **8.25**
* Added subtype **shadowzl** with value **2**

**Open 5 Gold Rupee Chests**
* Changed **time** from **8.75** to **7.75**
* Changed type **selfsynergy** from **0** to **-1**

**Double Magic**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)

**Double Defense**
* Added type **aganon** with value **1**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **aganon** (was **0.5**)
* Removed subtype **childchu** (was **-1.5**)

**Win Bombchu Bowling Prize**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
* Removed type **gtg** (was **1**)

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

**Gerudo's Card**
* Changed **skill** from **0** to **0.25**
* Changed **time** from **7.75** to **8**

**Map & Compass in Jabu-Jabu**
* Added type **hpttg** with value **4.5**

**3 Skulltulas in Water Temple**
* Changed subtype **bbprize** from **-4** to **-2**

**Open the Final Door of Light Trial**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)

**5 Maps**
* Changed **time** from **7** to **6.5**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)

**Obtain 12 Different Heart Pieces**
* Changed **time** from **7** to **6**
* Changed type **selfsynergy** from **-1** to **-2**
* Added subtype **bosskey** with value **1**
* Added subtype **compass** with value **1.5**
* Added subtype **gfboth** with value **-1**
* Added subtype **gfchild** with value **1**
* Added subtype **map** with value **1.5**

**Open 50 Rupee chest in Wasteland**
* Removed type **childchu** (was **0**)
* Added subtype **gfboth** with value **-0.25**
* Removed subtype **child2** (was **2**)

**Forest Medallion**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **hpttg** with value **3.75**
* Added subtype **sariattg** with value **3.75**
* Added subtype **silverscalechild2** with value **3**
* Removed subtype **botw** (was **-1**)
* Removed subtype **childchu** (was **-1**)
* Removed subtype **texttransfer** (was **3.75**)

**Defeat Dark Link**
* Changed subtype **bbprize** from **-4** to **-2**

**Longshot**
* Changed subtype **bbprize** from **-4** to **-2**

**Bronze Gauntlets**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **silverscale** with value **-6**
* Added subtype **silverscalechild2** with value **6**

**Open the Final Door of Fire Trial**
* Changed **skill** from **0.25** to **0.75**
* Changed **time** from **6.5** to **7**
* Changed subtype **gtunic** from **0.25** to **0.75**

**7 Songs**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)

**All 8 Kakariko area Skulltulas**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)

**37th Heart Piece (Child Fortress)**
* Removed type **childchu** (was **0**)
* Added subtype **gfboth** with value **-0.25**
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
* Changed **skill** from **0.25** to **0.75**
* Changed **time** from **4.5** to **5**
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
* Changed type **bbprize** from **2.5** to **1.5**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)

**Bullet Bag (50)**
* Added type **bulletbagchild2** with value **6**

**Map & Compass in Bottom of the Well**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)

# Short Bingo


### Changed goals

**4 Compasses**
* Changed **skill** from **-4** to **0**
* Added type **selfsynergy** with value **-4**

**Din's Fire**
* Added type **selfsynergy** with value **0**

**Farore's Wind**
* Added type **selfsynergy** with value **0**

**3 Songs**
* Added type **selfsynergy** with value **0**

**20 Different Skulltulas**
* Changed **skill** from **-2** to **0**
* Added type **selfsynergy** with value **-2**

**Obtain 12 Different Heart Pieces**
* Added type **selfsynergy** with value **0**

**Plant 7 Magic Beans**
* Changed **skill** from **-2** to **0**
* Added type **selfsynergy** with value **-2**

**Goron Bracelet**
* Added type **selfsynergy** with value **0**

**Clear 4 Silver Rupee Rooms**
* Added type **endon** with value **-1**
* Added type **selfsynergy** with value **0**

**Double Magic**
* Added type **selfsynergy** with value **0**

**Get Bombchu chest in Spirit Temple**
* Added type **endon** with value **-1**
* Added type **selfsynergy** with value **0**

**4 Maps**
* Changed **skill** from **-3** to **0**
* Added type **selfsynergy** with value **-3**

**6 Hearts**
* Changed **skill** from **-2** to **0**
* Added type **selfsynergy** with value **-2**

**Win Bombchu Bowling Prize**
* Added type **selfsynergy** with value **0**

**8 Magic Beans**
* Added type **selfsynergy** with value **0**

**Beat Jabu-Jabu's Belly**
* Changed **time** from **10.75** to **9.75**
* Changed type **endon** from **-1** to **-1.25**
* Added type **selfsynergy** with value **0**

**Defeat 3 Different Stalfos**
* Added type **endon** with value **-1**
* Added type **selfsynergy** with value **0**

**Skull Mask**
* Added type **selfsynergy** with value **0**

**Magic Bar**
* Added type **selfsynergy** with value **0**

**Beat Dodongo's Cavern**
* Changed **time** from **10** to **9**
* Added type **selfsynergy** with value **0**

**Zora's Sapphire**
* Added type **selfsynergy** with value **0**

**Gerudo's Card**
* Added type **selfsynergy** with value **0**

**1 Skulltula from each Child Dungeon**
* Changed **skill** from **-3.5** to **0**
* Added type **selfsynergy** with value **-3.5**

**Plant 6 Magic Beans**
* Changed **skill** from **-0.5** to **0**
* Added type **selfsynergy** with value **-0.5**

**Goron's Ruby**
* Added type **selfsynergy** with value **0**

**Defeat Barinade**
* Changed type **endon** from **-0.5** to **-0.75**
* Added type **selfsynergy** with value **0**

**All 7 Child Kakariko area Skulltulas**
* Added type **selfsynergy** with value **0**

**Saria's Song**
* Added type **selfsynergy** with value **0**

**Both Child Wasteland/ Colossus area Skulltulas**
* Added type **selfsynergy** with value **0**

**All 5 Child Death Mountain area Skulltulas**
* Added type **selfsynergy** with value **0**

**Map & Compass in Jabu-Jabu**
* Added type **endon** with value **-0.5**
* Added type **selfsynergy** with value **0**

**6 Different Unused Keys in Gerudo Training Grounds**
* Added type **selfsynergy** with value **0**

**15 Different Skulltulas**
* Changed **skill** from **-2** to **0**
* Added type **selfsynergy** with value **-2**

**3 Compasses**
* Added type **selfsynergy** with value **0**

**7 Different Bottled Contents**
* Added type **selfsynergy** with value **0**

**Keaton Mask**
* Added type **selfsynergy** with value **0**

**All 4 Lon Lon Ranch area Skulltulas**
* Added type **selfsynergy** with value **0**

**All 4 Skulltulas in Deku Tree**
* Added type **selfsynergy** with value **0**

**Beat the Deku Tree**
* Added type **selfsynergy** with value **0**

**Kokiri's Emerald**
* Added type **selfsynergy** with value **0**

**All 5 Skulltulas in Dodongo's Cavern**
* Added type **selfsynergy** with value **0**

**Defeat King Dodongo**
* Added type **selfsynergy** with value **0**

**Fill all 4 Bottle Slots**
* Added type **selfsynergy** with value **0**

**7 Magic Beans**
* Added type **selfsynergy** with value **0**

**Both Hyrule Field area Skulltulas**
* Added type **selfsynergy** with value **0**

**All 4 Skulltulas in Jabu-Jabu**
* Changed **time** from **7.75** to **8.75**
* Added type **selfsynergy** with value **0**

**Epona's Song**
* Added type **selfsynergy** with value **0**

**Boomerang**
* Added type **endon** with value **-0.5**
* Added type **selfsynergy** with value **0**

**5 Unused Keys in Gerudo Training Grounds**
* Added type **selfsynergy** with value **0**

**Requiem of Spirit**
* Added type **selfsynergy** with value **0**

**3 Maps**
* Added type **selfsynergy** with value **0**

**Milk**
* Added type **selfsynergy** with value **0**

**Ganon's Castle Boss Key**
* Added type **selfsynergy** with value **0**

**All 3 Child Lake Hylia Skulltulas**
* Added type **selfsynergy** with value **0**

**Defeat Big Octo**
* Added type **endon** with value **-0.5**
* Added type **selfsynergy** with value **0**

**Open 50 Rupee Chest in Wasteland**
* Added type **selfsynergy** with value **0**

**5 Hearts**
* Changed **skill** from **-2** to **0**
* Added type **selfsynergy** with value **-2**

**Obtain 8 Different Heart Pieces**
* Added type **selfsynergy** with value **0**

**6 Magic Beans**
* Added type **selfsynergy** with value **0**

**Blue Fire**
* Added type **selfsynergy** with value **0**

**Bomb Bag (30)**
* Added type **selfsynergy** with value **0**

**All 4 Child Zora's Domain area Skulltulas**
* Added type **selfsynergy** with value **0**

**37th Heart Piece (Child Fortress)**
* Added type **selfsynergy** with value **0**

**4 Unused Keys in Gerudo Training Grounds**
* Added type **selfsynergy** with value **0**

**200 Rupees**
* Changed **skill** from **-2** to **0**
* Added type **selfsynergy** with value **-2**

**Exactly 30 Deku Sticks**
* Added type **selfsynergy** with value **0**

**Defeat all Lizalfos in Dodongo's Cavern**
* Added type **selfsynergy** with value **0**

**Defeat a White Wolfos**
* Added type **endon** with value **-0.5**
* Added type **selfsynergy** with value **0**

**Adult's Wallet**
* Changed **skill** from **-2** to **0**
* Added type **selfsynergy** with value **-2**

**Plant 5 Magic Beans**
* Changed **skill** from **-0.5** to **0**
* Added type **selfsynergy** with value **-0.5**

**Both Child Gerudo Valley area Skulltulas**
* Added type **selfsynergy** with value **0**

**Defeat Queen Gohma**
* Added type **selfsynergy** with value **0**

**3 Unused Keys in Gerudo Training Grounds**
* Added type **selfsynergy** with value **0**

**Ruto's Letter**
* Added type **selfsynergy** with value **0**

**Ice Arrows**
* Added type **endon** with value **-0.5**
* Added type **selfsynergy** with value **0**

**Both Child Kokiri Forest area Skulltulas**
* Added type **selfsynergy** with value **0**

**Map & Compass in Deku Tree**
* Added type **selfsynergy** with value **0**

**Bullet Bag (40)**
* Added type **selfsynergy** with value **0**

**Map & Compass in Dodongo's Cavern**
* Added type **selfsynergy** with value **0**

**Silver Scale**
* Added type **selfsynergy** with value **0**

**Golden Scale**
* Added type **selfsynergy** with value **0**
* Added subtype **bottle** with value **1**

**Both Gerudo Valley HPs**
* Added type **selfsynergy** with value **0**

**2 Unused Keys in Gerudo Training Grounds**
* Added type **selfsynergy** with value **0**

**5 Magic Beans**
* Added type **selfsynergy** with value **0**

**Plant bean in Death Mountain Crater**
* Added type **selfsynergy** with value **0**

**Both Child Lost Woods area Skulltulas**
* Added type **selfsynergy** with value **0**

**Both HPs in Death Mountain Crater**
* Added type **selfsynergy** with value **0**

**Fairy Slingshot**
* Added type **selfsynergy** with value **0**

**Open 3 Gold Rupee Chests**
* Added type **selfsynergy** with value **0**

**Lon Lon Ranch HP**
* Added type **selfsynergy** with value **0**

**All 3 Skulltulas in Bottom of the Well**
* Added type **selfsynergy** with value **0**

**Plant 4 Magic Beans**
* Changed **skill** from **-0.5** to **0**
* Added type **selfsynergy** with value **-0.5**

**Red Potion**
* Added type **selfsynergy** with value **0**

**Green Potion**
* Added type **selfsynergy** with value **0**

**Bottled Fairy**
* Added type **selfsynergy** with value **0**

**Bottled Poe**
* Added type **selfsynergy** with value **0**

**Plant 3 Magic Beans**
* Changed **skill** from **-0.5** to **0**
* Added type **selfsynergy** with value **-0.5**

**Defeat a Skull Kid**
* Added type **selfsynergy** with value **0**

**2 Skulltulas in Lon Lon Ranch**
* Added type **selfsynergy** with value **0**

**Exactly 20 Deku Sticks**
* Added type **selfsynergy** with value **0**

**30 Deku Nuts**
* Added type **selfsynergy** with value **0**

**Lost Dog HP**
* Added type **selfsynergy** with value **0**

**Bullet Bag (50)**
* Added type **selfsynergy** with value **0**

**Fairy Ocarina**
* Added type **selfsynergy** with value **0**
* Added subtype **magic** with value **1**
* Removed subtype **bottle** (was **1**)

**Lens of Truth**
* Added type **selfsynergy** with value **0**

**Map & Compass in Bottom of the Well**
* Added type **selfsynergy** with value **0**

**99 Rupees**
* Added type **selfsynergy** with value **0**

**2 Shields**
* Added type **selfsynergy** with value **0**