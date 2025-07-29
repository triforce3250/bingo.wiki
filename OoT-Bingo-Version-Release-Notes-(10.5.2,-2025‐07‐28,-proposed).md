# TL;DR

Timing and synergy changes in a few areas, mostly for new Fire Temple Ledge Cancel Hookshot Jump.

- For Fire Temple goals which benefit from the Fire Jump, reduce `timey` by 2min, increase `skill` by 0.5min. Overall this reduces the `time` by 1.5min. This also includes goals which use hammer. Fire Temple goals which just go to the boulder maze room ("Open All 6 Gold Rupee Chests", "All 5 Skulltulas in Fire Temple") reduce `timey` by 1.5min and increase `skill` by 0.5min
- Adjust related synergies: increase `ms` for child Fire Temple, modify and standardize `gtunic`, adjust `poachers` and `lightarrow` for goals where Hammer LACS BA was an alternative
- Tweak a few other synergies: make `poachers` synergy regular instead of subtype for "All 5 Skulltulas in Water Temple," add a `barinade` synergy for "Obtain X Different Heart Containers" and Defeat Barinade goals
- A couple other misc synergy tweaks

### Changed goals

**Open All 6 Gold Rupee Chests**
* Changed **skill** from **0.25** to **0.75**
* Changed **time** from **16.5** to **15.5**
* Added subtype **gtunic** with value **0.25**
* Changed rowtype **bottle** from **1** to **2**

**Both Rusty Switches in Spirit Temple**
* Changed **skill** from **0.75** to **1.25**
* Changed **time** from **16.75** to **15.25**
* Removed type **lightarrow** (was **5**)
* Changed subtype **gtunic** from **0.75** to **0.25**
* Added subtype **lightarrow** with value **2.5**
* Removed subtype **poachers** (was **1.5**)
* Changed rowtype **ms** from **5** to **7**

**Obtain 4 Different Heart Containers**
* Added type **barinade** with value **3**
* Changed rowtype **ms** from **5.5** to **4**

**Two Fairy Spells**
* Removed subtype **gtunic** (was **0.25**)

**Beat Jabu-Jabu's Belly & Water Temple**
* Added type **barinade** with value **3**

**All 5 Skulltulas in Water Temple**
* Added type **poachers** with value **3.5**
* Removed subtype **poachers** (was **2**)

**Fire Medallion**
* Changed **skill** from **0.5** to **1**
* Changed **time** from **12.25** to **10.25**
* Changed rowtype **hookshot** from **0.5** to **1.75**
* Changed rowtype **ms** from **4.75** to **6.75**

**Free all 9 Gorons in Fire Temple**
* Changed subtype **gtunic** from **0.75** to **0.5**

**Open the Final Door of Shadow Trial**
* Changed **skill** from **0.75** to **1.25**
* Changed **time** from **12.25** to **10.75**
* Removed type **lightarrow** (was **5**)
* Changed subtype **gtunic** from **0.75** to **0.25**
* Added subtype **lightarrow** with value **2.5**
* Removed subtype **poachers** (was **2.5**)
* Changed rowtype **hookshot** from **1** to **2.5**
* Changed rowtype **ms** from **5** to **7**

**Beat the Fire Temple**
* Changed **skill** from **0.5** to **1**
* Changed **time** from **11.25** to **9.75**
* Changed type **endon** from **-1** to **-0.5**
* Changed rowtype **hookshot** from **0.25** to **1.75**
* Changed rowtype **ms** from **4** to **6**

**Open the Final Door of Water Trial**
* Changed **skill** from **0.5** to **1**
* Changed **time** from **11.5** to **10**
* Removed type **lightarrow** (was **5**)
* Changed subtype **gtunic** from **0.75** to **0.25**
* Added subtype **lightarrow** with value **2.5**
* Removed subtype **poachers** (was **2.5**)
* Changed rowtype **hookshot** from **0.5** to **2**
* Changed rowtype **ms** from **5** to **7**

**Defeat Volvagia**
* Changed **skill** from **0.5** to **1**
* Changed **time** from **10.75** to **9.25**
* Changed rowtype **hookshot** from **0.25** to **1.75**
* Changed rowtype **ms** from **4.25** to **6.25**

**All 5 Skulltulas in Fire Temple**
* Changed **skill** from **0.5** to **0.75**
* Changed **time** from **10.5** to **10.75**
* Changed subtype **gtunic** from **0.75** to **0.25**
* Changed subtype **itemslots** from **1** to **2**

**Obtain 3 Different Heart Containers**
* Added type **barinade** with value **3**
* Changed rowtype **ms** from **4** to **2.5**

**Farore's Wind**
* Removed subtype **gtunic** (was **0.25**)

**Defeat both Flare Dancers**
* Changed **skill** from **0.25** to **0.75**
* Changed **time** from **10** to **8.5**
* Changed subtype **gtunic** from **0.75** to **0.25**
* Changed subtype **itemslots** from **4** to **3.25**
* Changed rowtype **hookshot** from **0.25** to **1.75**
* Changed rowtype **ms** from **3.25** to **5.25**

**Double Defense**
* Removed subtype **gtunic** (was **0.25**)

**6 Different Unused Keys in Gerudo Training Grounds**
* Removed type **quiver** (was **0.75**)
* Added subtype **quiver** with value **0.75**

**Beat Jabu-Jabu's Belly**
* Added type **barinade** with value **3**

**Defeat Barinade**
* Added type **barinade** with value **3**

**Obtain all 8 Small Keys in Fire Temple**
* Changed subtype **gtunic** from **0.75** to **0.5**

**Megaton Hammer**
* Changed **skill** from **0.25** to **0.75**
* Changed **time** from **8.5** to **7**
* Changed subtype **gtunic** from **0.75** to **0.25**
* Changed rowtype **hookshot** from **0.25** to **1.75**
* Changed rowtype **ms** from **2.5** to **4.5**

**Map & Compass in Fire Temple**
* Changed **skill** from **0** to **0.5**
* Changed **time** from **7.25** to **6.25**
* Changed subtype **gtunic** from **0.75** to **0.25**
* Changed rowtype **hookshot** from **0.25** to **1.75**
* Changed rowtype **ms** from **2.75** to **4.75**

**Open the Final Door of Fire Trial**
* Changed subtype **gtunic** from **0.75** to **0.5**

**Fire Temple Boss Key**
* Removed subtype **gtunic** (was **0.25**)

**Bolero of Fire**
* Removed subtype **gtunic** (was **0.25**)

**Bomb Bag (30)**
* Removed type **bbprize** (was **1.5**)
* Added subtype **bbprize** with value **1.5**