## TL;DR

Compared to earlier proposals this year, this is a middle-of-the-road solution which does not add all newly timed goals ("Summon Pierre in 4 Adult Dungeons" and "Show the Map with all rooms visited in X" not included here due to further testing and discussion needed). 

In addition, at some point too many changes were made (likely to `timey` and some critical synergies that are hard to debug) that the balance tool failed to complete for almost all attempts. So, a new spreadsheet has been used for this which takes many but not all of the changes in earlier proposals: https://docs.google.com/spreadsheets/d/1WwH5h8Y2OZe3RxIubYDG-bp5A3tZjRN_csZa-_FA-CI/edit?gid=166040247#gid=166040247

If this is selected then the spreadsheet here will be copied into the main spreadsheet.

There were also major distribution and average iteration length issues with other candidates. Like 10.4, this uses partial frequency balancing, which means that this is not as balanced of a distribution as possible (a bit top heavy and lower representation of less frequent goals). Also, many goals have had their selfsynergy adjusted to improve goal distribution and promote goals which historically have had low distributions (7 Maps). To view goal distribution and metadata, see here:
https://docs.google.com/spreadsheets/d/1XPuFqNmK4VLS9HjxjJn3zUaT5OfwkpkoboXT4RMAkSo/edit?gid=0#gid=0

Example boards: https://docs.google.com/spreadsheets/d/1q82Sfg18hvRb8nM7b0k6fYfV7wHFmepx5ueeLpAD9gc/edit?gid=98586164#gid=98586164

There are still many, many synergy changes. Most of these fall into one of the categories below (copied from earlier proposal this year):

* **Increase goal length for the most challenging goals as a result of Anti-Bingo**. The goal lengths increased here are notably "All 4 Lon Lon Ranch area Skulltulas" and "All 8 Death Mountain area Skulltulas"
* **Increase anti-synergies for goals that require back in time**. This applies to Colored Gauntlets goals + Bullet Bag/Scale Upgrades which requires child2.
* **Separate synergies for Gerudo's Fortress to account for child (`gfchild`) or adult (`gfadult`)**. Previously, synergies were applied for trips to Gerudo's Fortress as different age, which was incorrect. An example of this is "37th Heart Piece (Child Fortress)" and "Both Gerudo's Fortress area Skulltulas". This was done in 10.4 for Zora's Fountain trips, and already exists for Ganon's Castle as well.
* **Increase `forest` synergy to avoid Forest Temple goal overlap**. In 10.4, many Forest Temple goal combinations were allowed. The `forest` or `meg` synergies were often too low, leading to many combinations of Forest Temple goals and too little synergy.
* **Remove extra `pg` synergy for BiT BA and Fire -> Forest WW goals**. These goals already have `child2` synergy (for goals that benefit from Back in Time BA) or `forest` synergy (for goals that benefit from Fire to Forest WW).
* **Fix `bothzl` for goals that can be done with Child ZL or Poacher's Saw RBA**. These goals are timed with the assumption of doing Poacher's Saw RBA (3.5 minutes from trading in Cojiro to Poacher's Saw which is faster than 5.75 minutes for Child ZL). However, the previous way synergies were set up would get subtype synergy from childzl, which is incorrect. An example of this is Ganondoor or Epona's synergy being applied to a Both ZL goal like Double Defense. To fix this, `czl` synergy becomes subtype synergy and `bothzl` synergy becomes redundant and is removed. This doesn't affect the synergy between Child ZL and "Both ZL" goals, and should simplify these synergy categories overall.
* **Retime sand goals.** Almost all goals going out to Spirit, and especially those doing Spirit Hover, have been retimed and shown to be off by ~2.5min in some cases (Defeat 4 Different Iron Knuckles was one major offender).

## Normal Bingo

### Added goals
* Goal *5 Top Row Songs* was added
* Goal *All 9 Soft Soil Skulltulas* was added
* Goal *4 Bottles of Milk* was added
* Goal *3 Swords* was added

### Changed goals

**Fill 20 Item Inventory Slots**
* Added type **gfadult** with value **2.5**
* Changed type **selfsynergy** from **-3** to **-4**
* Added type **spiritzl** with value **2**
* Removed type **bothzl** (was **-4.5**)
* Removed type **fortress** (was **3**)
* Removed type **jabu** (was **1.5**)
* Removed type **rang** (was **2.75**)
* Removed type **spirit** (was **2**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **child2** from **3** to **1**
* Changed subtype **czl** from **4.5** to **3.5**
* Changed subtype **longshot** from **3** to **2**
* Added subtype **rang** with value **2**
* Changed subtype **skulls** from **0.5** to **1.5**

**Open All 6 Gold Rupee Chests**
* Changed **time** from **18.25** to **18.5**
* Added type **endon** with value **-0.25**
* Added type **gfadult** with value **2.5**
* Changed type **selfsynergy** from **-2** to **-1**
* Added type **storms** with value **1**
* Removed type **fortress** (was **2.5**)

**Both Rusty Switches in Spirit Temple**
* Changed **time** from **18.25** to **16.75**
* Added type **gfadult** with value **2.5**
* Changed type **lightarrow** from **8** to **5**
* Removed type **fortress** (was **2.5**)
* Added subtype **longshot** with value **0.25**
* Changed subtype **skulls** from **1** to **2**
* Added subtype **spiritzl** with value **2**

**Clear 10 Silver Rupee Rooms**
* Added type **gfadult** with value **1.5**
* Changed type **spirit** from **2** to **7**
* Removed type **fortress** (was **1.5**)
* Changed subtype **bosskey** from **5** to **3**
* Changed subtype **compass** from **6.5** to **4**
* Changed subtype **map** from **9** to **6**
* Added subtype **poachers** with value **0.5**
* Added subtype **spiritzl** with value **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**3 Swords, Tunics, Boots, and Shields**
* Changed **time** from **17.25** to **15.5**
* Added type **gfadult** with value **2.5**
* Changed type **selfsynergy** from **-1** to **-2**
* Changed type **spirit** from **3.5** to **2**
* Added type **spirithover** with value **1**
* Added type **wallet** with value **1**
* Removed type **fortress** (was **2.5**)
* Added subtype **childchu** with value **-1**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1.5** to **3**
* Added subtype **spiritzl** with value **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**9 Hearts (no duping)**
* Changed **time** from **17** to **15**
* Changed subtype **skulls** from **1** to **2.5**

**30 Different Skulltulas**
* Changed **time** from **16.5** to **14.5**
* Added subtype **wallet** with value **1**

**All 3 Elemental Arrows**
* Changed type **endon** from **-0.75** to **-1**
* Added type **gfadult** with value **2**
* Removed type **fortress** (was **3**)
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **itemslots** with value **0.5**
* Changed subtype **skulls** from **0.25** to **1**
* Added subtype **spiritzl** with value **2**

**1 Skulltula from each Adult Dungeon**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)
* Removed type **gtg** (was **1**)
* Changed subtype **poachers** from **1** to **2**
* Added subtype **spiritzl** with value **2**

**10 Songs**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **2.5** to **2**
* Added type **storms** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **spiritzl** with value **2**

**Two Fairy Spells**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **2** to **1.5**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **7.75**)
* Removed type **fortress** (was **2.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **0.75** to **2.5**
* Added subtype **spiritzl** with value **2**
* Changed rowtype **ms** from **0** to **4.25**

**All 4 Market area Skulltulas**
* Changed **skill** from **0.5** to **0.25**
* Changed **time** from **16** to **15**
* Added type **storms** with value **1**
* Changed subtype **poachers** from **0.25** to **0.5**
* Added subtype **rang** with value **0.5**
* Changed subtype **skulls** from **2** to **3**

**Map & Compass in Spirit Temple**
* Changed **skill** from **0.75** to **0.5**
* Changed **time** from **15.75** to **14.25**
* Added type **gfadult** with value **3**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Removed type **fortress** (was **3**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **1** to **2**
* Added subtype **spiritzl** with value **2**

**Defeat 4 Different Iron Knuckles**
* Changed **time** from **16** to **13.5**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **4** to **3**
* Added type **spirithover** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1** to **1.5**
* Added subtype **spiritzl** with value **2**
* Changed rowtype **ms** from **7** to **2.75**

**Beat the Spirit Temple**
* Changed **skill** from **1** to **1.5**
* Changed **time** from **15.75** to **16.25**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **8** to **5**
* Added type **spirithover** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **skulls** from **0.5** to **2**
* Added subtype **spiritzl** with value **2**

**3 Shields & 3 Boots**
* Changed **time** from **15** to **13**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **3.5** to **2**
* Added type **spirithover** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1.5** to **3**
* Added subtype **spiritzl** with value **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**Obtain 4 Different Heart Containers**
* Added subtype **skulls** with value **1.75**

**1 Unused Small Key in each Adult Dungeon**
* Changed **time** from **14.25** to **17.25**
* Added type **gfadult** with value **2.5**
* Changed type **selfsynergy** from **-3** to **0**
* Removed type **fortress** (was **2.5**)
* Removed type **gtg** (was **1**)
* Changed subtype **poachers** from **1** to **2**
* Added subtype **spiritzl** with value **2**

**Open 3 Boss Key Doors**
* Changed **time** from **14.5** to **16.5**
* Changed type **selfsynergy** from **-2** to **0**
* Changed subtype **hearts4** from **1.25** to **2**

**7 Compasses**
* Changed **time** from **14.5** to **17.5**
* Changed type **selfsynergy** from **-3** to **0**
* Added type **spiritzl** with value **2**
* Changed subtype **hearts4** from **2** to **2.5**
* Changed subtype **skulls** from **1** to **3**

**7 Maps**
* Changed **time** from **14.5** to **17.5**
* Changed type **selfsynergy** from **-3** to **0**
* Changed subtype **skulls** from **0.75** to **3**

**Defeat 10 Different Stalfos**
* Changed **time** from **14** to **17**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Changed type **selfsynergy** from **-3** to **-1**
* Removed type **fortress** (was **3**)
* Changed subtype **bothzl** from **-2.5** to **-2**
* Changed subtype **czl** from **2.5** to **2**

**Biggoron's Sword**
* Added type **gfadult** with value **1.5**
* Added type **incknife** with value **100**
* Removed type **fortress** (was **2**)
* Removed type **incsword** (was **100**)
* Changed subtype **bbprize** from **-1.75** to **-6**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **skulls** from **0.5** to **1.5**
* Added subtype **spiritzl** with value **2**

**Green Gauntlets**
* Changed type **chuczl** from **2** to **1.5**
* Changed subtype **bulletbag** from **-3** to **-6**
* Changed subtype **skulls** from **0.5** to **1**
* Added subtype **softsoil** with value **1.5**
* Added subtype **spiritzl** with value **2**

**All 5 Skulltulas in Water Temple**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Removed type **poachers** (was **3.5**)
* Changed subtype **bbprize** from **-2** to **-4**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **irons** from **2** to **1**
* Added subtype **poachers** with value **2**
* Removed subtype **chuczl** (was **2**)
* Removed subtype **spirit** (was **-1**)

**Defeat Twinrova**
* Changed **skill** from **1** to **1.5**
* Changed **time** from **14.5** to **15**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **8** to **5**
* Added type **spirithover** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **skulls** from **0.5** to **2**
* Added subtype **spiritzl** with value **2**

**Clear 8 Silver Rupee Rooms**
* Added type **gfadult** with value **1.5**
* Changed type **spirit** from **2** to **5**
* Removed type **fortress** (was **1.5**)
* Added subtype **poachers** with value **0.5**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**Din's Fire**
* Changed type **chuczl** from **2** to **1.5**
* Removed type **bothzl** (was **-1.25**)
* Added subtype **bothzl** with value **-1.25**
* Changed subtype **skulls** from **0.5** to **1**
* Added subtype **softsoil** with value **1.5**
* Added subtype **spiritzl** with value **2**

**Goron Bracelet**
* Changed type **chuczl** from **2** to **1.5**
* Changed subtype **skulls** from **0.5** to **1**
* Added subtype **softsoil** with value **1.5**
* Added subtype **spiritzl** with value **2**

**Fire Medallion**
* Changed **skill** from **0.25** to **0.5**
* Changed **time** from **13.5** to **12.25**
* Changed subtype **skulls** from **0.25** to **1.5**
* Removed subtype **pg** (was **1**)

**Free all 9 Gorons in Fire Temple**
* Changed **time** from **13.5** to **12**
* Changed subtype **skulls** from **0.5** to **1.5**

**All 5 Skulltulas in Shadow Temple**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Added subtype **spiritzl** with value **2**

**All 5 Skulltulas in Spirit Temple**
* Changed **skill** from **0.75** to **0.5**
* Changed **time** from **13.25** to **10.5**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)
* Removed type **hovers** (was **2.5**)
* Added subtype **hovers** with value **1**
* Added subtype **spiritzl** with value **2**

**Open the Final Door of Spirit Trial**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **3.5** to **2**
* Added type **spirithover** with value **1**
* Removed type **fortress** (was **2.5**)
* Added subtype **botw** with value **-1**
* Added subtype **childchu** with value **-1.5**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1** to **1.5**
* Added subtype **spiritzl** with value **2**

**Open the Final Door of Shadow Trial**
* Changed **time** from **13.75** to **12.25**
* Changed type **lightarrow** from **8** to **5**
* Changed subtype **skulls** from **0.5** to **1.5**
* Removed subtype **pg** (was **2**)

**3 Shields & 3 Tunics**
* Changed **time** from **13** to **11**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **3.5** to **2**
* Added type **spirithover** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1** to **1.5**
* Added subtype **spiritzl** with value **2**

**8 Hearts (no duping)**
* Changed **time** from **12.75** to **11.75**
* Changed subtype **skulls** from **0.75** to **1.75**

**Quiver (50)**
* Added type **gfadult** with value **3**
* Removed type **fortress** (was **3**)
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **itemslots** with value **1**
* Changed subtype **skulls** from **0.25** to **1**

**Defeat Meg (Purple Poe)**
* Changed type **forest** from **3** to **5**
* Added subtype **bosskey** with value **2**
* Changed subtype **skulls** from **1.75** to **2.5**

**Beat the Fire Temple**
* Changed **skill** from **0.25** to **0.5**
* Changed **time** from **12.5** to **11.25**
* Changed subtype **skulls** from **0.25** to **1.5**
* Removed subtype **pg** (was **1**)

**Obtain all 5 Small Keys in Shadow Temple**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **1.5** to **3.5**
* Added subtype **spiritzl** with value **2**

**Open the Final Door of Water Trial**
* Changed **time** from **13** to **11.5**
* Changed type **lightarrow** from **8** to **5**
* Changed subtype **skulls** from **0.5** to **1.5**
* Removed subtype **pg** (was **2**)

**3 Swords & 3 Shields**
* Changed **time** from **11.75** to **11.5**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **3.5** to **2**
* Added type **spirithover** with value **1**
* Added type **wallet** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **0.75** to **1.5**
* Added subtype **spiritzl** with value **2**

**Obtain 16 Different Heart Pieces**
* Added type **gfadult** with value **2**
* Removed type **fortress** (was **2**)
* Changed subtype **skulls** from **0.75** to **1.75**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**Nayru's Love**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **2** to **1.5**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Removed type **fortress** (was **2.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **0.5** to **1**
* Added subtype **spiritzl** with value **2**

**All 5 Lake Hylia Skulltulas**
* Added subtype **softsoil** with value **1.5**

**Defeat Volvagia**
* Changed **skill** from **0.25** to **0.5**
* Changed **time** from **12** to **10.75**
* Changed subtype **skulls** from **0.25** to **0.75**
* Removed subtype **pg** (was **1**)

**All 5 Skulltulas in Fire Temple**
* Changed **time** from **12** to **10.5**

**6 Compasses**
* Changed subtype **hearts4** from **1** to **2**
* Changed subtype **skulls** from **1** to **2.5**

**Frog's HP**
* Added type **storms** with value **1**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1** to **1.5**

**Defeat both Flare Dancers**
* Changed **time** from **11.5** to **10**
* Changed subtype **skulls** from **0.5** to **1.5**

**Blue Gauntlets**
* Changed **time** from **11.5** to **10.75**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **3.25** to **2**
* Added type **spirithover** with value **0.5**
* Removed type **fortress** (was **2.5**)
* Changed subtype **bulletbag** from **-3** to **-6**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **0.75** to **1.5**
* Added subtype **spiritzl** with value **2**

**Spirit Temple Boss Key**
* Changed **time** from **11.5** to **10.75**
* Added type **gfadult** with value **3**
* Added type **spirithover** with value **1**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Removed type **fortress** (was **3**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **0.25** to **2**
* Added subtype **spiritzl** with value **2**

**Open 5 Gold Rupee Chests**
* Changed **time** from **10.5** to **8.75**
* Added type **endon** with value **-0.25**
* Added type **gfadult** with value **2.5**
* Changed type **selfsynergy** from **-2** to **0**
* Added type **storms** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **skulls** from **0.25** to **1**

**3 Shields**
* Changed **time** from **10.5** to **8.5**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **3.5** to **2**
* Added type **spirithover** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **poachers** from **0.25** to **0.5**
* Added subtype **skulls** with value **1.5**
* Added subtype **spiritzl** with value **2**

**6 Maps**
* Changed subtype **skulls** from **0.75** to **2.5**

**Obtain 3 Different Heart Containers**
* Added subtype **skulls** with value **1**

**Light Arrows**
* Changed type **endon** from **-0.75** to **-1**
* Added type **gfadult** with value **1.5**
* Removed type **fortress** (was **2**)
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **skulls** from **0.25** to **1**
* Added subtype **spiritzl** with value **2**
* Removed subtype **chuczl** (was **2**)

**Saria's Song**
* Changed type **chuczl** from **2** to **1.5**
* Changed subtype **skulls** from **0.25** to **1**
* Added subtype **spiritzl** with value **2**

**5 Zora area HPs**
* Added subtype **skulls** with value **2.5**
* Added subtype **softsoil** with value **0.75**

**All 4 Wasteland/ Colossus area Skulltulas**
* Added type **childreset** with value **1.25**
* Added type **gfchild** with value **2.5**
* Changed type **spirit** from **2.5** to **2**
* Removed type **fortress** (was **2.5**)
* Added subtype **gfadult** with value **0.25**
* Added subtype **poachers** with value **1.5**
* Changed subtype **skulls** from **2** to **3**
* Added subtype **softsoil** with value **3**
* Removed subtype **childreset** (was **1.25**)

**8 Different Unused Keys in Gerudo Training Grounds**
* Added type **gfadult** with value **3**
* Removed type **fortress** (was **3**)
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **hovers** from **0.75** to **0.5**
* Changed subtype **skulls** from **0.25** to **1**

**Open Forest Temple Boss Key Door**
* Removed type **pg** (was **1**)
* Changed subtype **bbprize** from **-2** to **-4**
* Changed subtype **skulls** from **1** to **2**

**9 Songs**
* Added type **storms** with value **1**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **spiritzl** with value **2**

**Farore's Wind**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **0.5** to **1.5**
* Added subtype **spiritzl** with value **2**

**All 8 Zora's Domain area Skulltulas**
* Changed subtype **skulls** from **4** to **6.5**
* Added subtype **softsoil** with value **0.75**

**7 Different Unused Keys in Gerudo Training Grounds**
* Added type **gfadult** with value **3**
* Removed type **fortress** (was **3**)
* Added subtype **botw** with value **-1**
* Added subtype **childchu** with value **-1.5**
* Changed subtype **hovers** from **0.75** to **0.5**
* Changed subtype **skulls** from **0.5** to **1**

**Win Bombchu Bowling Prize**
* Changed **skill** from **0.5** to **0.75**
* Changed **time** from **10** to **8.75**
* Added type **gfchild** with value **1**
* Removed type **fortress** (was **1**)
* Added subtype **softsoil** with value **1**

**Forest Temple Boss Key**
* Added type **gfadult** with value **1**
* Removed type **fortress** (was **1**)
* Changed subtype **bbprize** from **-2** to **-4**
* Changed subtype **skulls** from **1** to **2**

**Obtain all 5 Small Keys in Forest Temple**
* Changed type **forest** from **3** to **5**
* Changed subtype **skulls** from **1** to **2**

**Map & Compass in Forest Temple**
* Changed type **forest** from **3** to **5**
* Changed subtype **skulls** from **1** to **2.5**

**Obtain all 8 Small Keys in Fire Temple**
* Changed **time** from **10** to **8.5**
* Changed subtype **skulls** from **0.5** to **0.75**

**Megaton Hammer**
* Changed **time** from **10** to **8.5**
* Changed subtype **skulls** from **0.25** to **0.75**

**3 Skulltulas in Water Temple**
* Changed **skill** from **0.5** to **0.75**
* Changed **time** from **9.5** to **7.5**
* Changed type **longshot** from **2** to **4**
* Removed type **dc** (was **2**)
* Changed subtype **bbprize** from **-2** to **-4**
* Added subtype **dc** with value **2**
* Changed subtype **irons** from **2** to **1**
* Changed subtype **skulls** from **1.5** to **2.25**
* Removed subtype **botw** (was **-1**)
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

## Short Bingo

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