
# Release 1
# In Work  

### Milestone 28 - QoL
~~- Add a way to view Party menu while at town~~  
~~- Update skill tree to improve visibility of available upgrades.~~  
~~- fix whatever is causing xp to fail to apply sometimes around lv 2.~~  
~~- Fix saves not working~~ 
~~- Fix cutoff in battlelog~~  
~~- Update Equipment menu to show all slots even when empty~~ 
~~Update EnemyDict to not use statically typed everything for monsters, reference skill / item dict. May be better to transfer these to resources?~~   
~~- Include fine grained position / scale values for monsters.~~   
~~- Adjust starting stats to better differentiate classes (ie Fel Mage shouldn't have such high defense)~~  
~~- Go through all screens and make sure buttons are highlighted by default and controller can work on them~~  
~~- add camera movement for selecting a target and remove the target list, so its a proper pointer.~~  
- Add same targetting system for ally targets as well. 



### Milestone 29 - MAW Update
- Implement Boss "MAW Effigy". 
- Implement some way to hunt the Effigy in the mission. Should be actively pursuing them, not wandering around until they show up. Think Madoka witch labyrinths. Have story or puzzles or combat depending on which major lamentation it is.

### Milestone 30 - Glories Update  
- Create 1-2 basic Glories that enemies drop. 
- Include UI for upgrading Glories, and have the stat bonuses provided increase when necessary. 
- Implement a consumable item that can be used to unlock a Glory slot for a character (start with 1- max 8?)



### Milestone 32 - Sound FX
~~- Add Sound FX to buttons, selections~~
- Add SFX to attacks
- Add basic music tracks to levels and combat

### Milestone 33 - Char Customization
- Update char create to have 5 color channels modified by shaders. Colors can be loot, with a post game item that unlocks full color wheel.
- add accessory flags
- add overall skins
-update everywhere the art appears to use this image instead of a hardcoded asset
- implement a consumable that let's you change colors later (maybe)
- accessories are free to change any time.

### Milestone 35 - The Big UI Update
- Review all screens in game and create UI assets for them. Build the artstyle and world. 

### Milestone 36 - Class Assets
- Finalize class assets for the 9 classes in game currently.

# Update 1.1

### Affinity System
- implement an affection system. Improves some stats and adds some lore / dialogue.
- should be done from the inn
- update innkeeper asset to not be Amalgamate

### New Class - TBD
- Skills and Asset for a new class

### New Boss - TBD
- Story, mission, Asset, and Fight for a new boss.

### New Enemies - TBD
- New mobs and an unlock of a new area

### New Glories - TBD
-  New glories that drop from the new area and boss

### New Equipment - TBD
- New weapons and eqp from the new area and boss.

***
# Completed
### Milestone 1 - DONE
~~- Working Title Screen~~  
~~- Basic battle scene with 1 enemy and 1 player character~~  
~~- GUI should allow Attack option only~~  

### Milestone 2 - DONE
~~- Update battle scene to have 5 player characters and 5 enemies~~  
~~- Enemies and Players added dynamically and not hardcoded~~  
~~- Player cycles through each character and chooses which enemy to attack~~  
~~- Some degree of logic or random attack choices by the enemy~~  
~~- Update WIN/LOSE to occur when all units fall on either side~~  

### Milestone 3 - DONE
~~- Implement 5 player classes. Start basic with Fighter, Mage, Tank, Healer, Support.~~    
        ~~- Make it so the UI can react to whatever number of party members there are, and not bug out if any are missing.~~  
~~- Add ability list that can be scrolled through and selected. For now make all copies of attack but with different names and damage amounts. Add an MP cost~~  
       ~~- Make at least one ability a heal.~~  
~~- Make BattleLog scroll, or at least retain the past two items. should be an append() function.~~ 
~~- Implement an MP bar~~  

### Milestone 4 - DONE
~~- Implement a Defend option~~  
        ~~- Consider overall stat buffs, and how best to integrate them~~  
~~- Implement a Flee option~~  
        ~~- Changes scenes back to the start menu.~~   
~~- Implement an Items option~~
    ~~- Add some basic items like potions and bombs for now. Use Singleton resource for inventory management~~  

### Milestone 5 - DONE
~~- Implement a front row and back row for both sides~~  
~~- Make Enemies more likely to attack front row~~  
        ~~- Consider overall aggro calculation. front row should innately have more. Switching should reduce aggro. Tank should have 1 ability to increase aggro.~~  
~~- Implement a Switch option which will move a character from front to back / back to front~~  
~~- add switch and rows to UI~~  

### Milestone 6 - Status Effects and Stat balancing - DONE
~~- Implement a Poison status effect (damage over time)~~  
~~- Implement a Stun status effect (misses next turn)~~  
~~- Implement a Blind status effect (ACC Down)~~  
~~- Implement a Burned status effect (damage over time)~~  
~~- Any others etc~~  
~~- Reblance stats, ~~how damage is calculated~~, how damage abilities scale... consider long term development and how it will impact between lv 1 and 100~~

### Milestone 7 - Fortress - DONE  
~~- Implement the Fortress base class with skills up to level 25 (example only)~~  
~~- Finish character art for Fortress~~  

### Milestone 8 - Fel Mage - DONE
~~- Implement the Fel Mage base class with skills up to level 25 (example only)~~  
~~- Implement working elemental resitances and assign a weak / strong element to each enemy~~  
~~- Finish character art for Fel Made~~  

### Milestone 9 - Shade Hunter - DONE  
~~- Implement the Hunter base class with skills up to level 25 (example only)~~  


### Milestone 10 - Forest Healer (healer) - DONE  
~~- Implement the Cleric base class with skills up to level 25 (example only)~~  


### Milestone 11 - Bastard Fist (melee DPS) - DONE  
~~- Implement the Bastard Fist base class with skills up to level 25 (example only)~~


### Milestone 12 - Enemies
~~- Finish abilities for 3 enemies (Pylon, Brainrot, and Misalignment)~~
~~- Basic enemy art for the above enemies~~  

### Milestone 13 - DONE  
~~- Change to team turn based, and not one at a time combat.~~  
~~- Fix Stun not working~~  

### Milestone 14 - DONE  
~~- Create Dungeon scene and ability to move around it~~  
~~- Create ability to create tiles based on tilemap and have diffrent meshes load in~~  
~~- RNG battles~~

### Milestone 15 - DONE  
~~- Implement a save system for characters and party composition.~~  
~~- Implement a basic Inventory~~  
~~- Save / Load is persistant between games~~  

### Milestone 16 - Character Creation Update - DONE  
~~- Implement basic character creation~~  
~~- Player party is now dynamically created each launch, and no longer a static object.~~  

### Milestone 17 - True Party Members in Combat Update  - DONE
~~- Ensure combat points to individual unit stats, and not the classes static stats.~~  
~~- Clean up the class / entity files~~  
~~- Implement a basic "level up" system with stat increases~~  

### Milestone 18 - Loot and Character Unlocks Update - DONE. 
~~- Implement loot from fights~~  
~~- Create Character unlock screen. Uses loot to unlock char, and have them now be an option on Character create.~~  
~~- Update Character create screen to cost gold to hire a new unit, and only unlocked classes are selectable.~~  
~~- Update Character create screen to include art, and a overview of the character. Scrollable list would be nice.~~ DONE  

### Milestone 20 - Display and Controller Update - DONE
~~- Update Display settings to restrict resizing to reasonable sizes only (" In project settings go to Display -> Window and everything you need is there. You can set Windowed, disable Resizable and set Stretch Mode to disabled.")~~
~~- Update UI elements if needed to fit within above settings~~
~~- Update controls so everything can work with controller (including on-screen keyboard - https://github.com/martinfuchs/Godot-Onscreen-Keyboard)~~

### Milestone 20.5 - Combat FX  - DONE
~~- Add Combat FX to attacks - system is in place, uses largely placeholder assets but it works.~~

### Milestone 20.6 - UI Update  - DONE
~~- Apply very basic theming to the UI so it's kind of less boring~~

### Milestone 21 - Skills / Classes Revamp - DONE
~~- Implement Skills as Resources, and Skill actions within "Skillbooks". Skillbooks can be the jobs original script, and new ones can be added as needed for categories like items / passives / active skills from glories etc.~~ 
~~- Make class abilities modular, to allow for any class to use them. Allows for cross classing in future, and more flexible ability / class interactions.~~
~~- Update combat to be significantly more flexible. Current system is biggest problem with the game right now, where all skills / passives need to be coded very deliberately and it will quickly get out of control. Done - implemented the auras system and various checkpoints where ability auras are consulted for a broad range of possible effects!~~

### Milestone 22 - Gear Update - DONE  
~~- Implement flexible Item Resources to store and create items.~~  
~~- Create a "Gear" menu showing what's equipped~~  
~~- Establish flexible system for gear to provide stat bonuses and ensure it's reflected in Combat~~  
~~- Add ability for equipped gear to enable skills.~~  
~~- Create some Gear items dropped rarely by mobs.~~  
~~- Include ability to equip / unequip gear from this menu, or from the inventory.~~ 
~~- Balance drops from enemies based on what you can get from Blacksmith.~~
~~- Bosses should drop blueprints for rare gear or glories~~

### Milestone 23 - Ability Unlock Update - DONE 
~~- Create Ability learning screen.~~  
~~- Skill Trees should be updated, so that correct skill tree is loaded for each character~~  
~~- Indicate Character name on the skill tree screen so it's obvious who you're upgrading~~  
~~- Include UI and variables to allow for characters to have access to more than one skillbook.~~  
~~- Finish porting remaining core 5 class skills over to new system~~    
~~- Implement "scales with" stat in skill files~~  
~~- Fix skill tree bugs (crash on too many skills, red lines don't work properly)~~  
~~- Implement basic skill upgrading, with modifier changes for each skill. (don't do anything complicated for now, just small stat buffs). Increase MPCost per level as well.~~   
~~- Implement level / path restrictions for learning skills. (can be built into the .tres)~~
~~- Go back and clean up skill files to standardize to above and the newer simplified targetting / damage functions. (done everyone but Fortress)~~

### Milestone 24 - Mission Select Update - DONE
~~- Create a "Mission Rewards" screen for end of each battle.~~  
~~- Create a final mission rewards screen on completing a mission with a summary of everything done.~~  
~~- Create a basic screen for Mission Select~~  
~~- Create a way to leave the Mission. ("Win" condition).~~ 

### Milestone 24.5 - Level up Visibility - DONE
~~- Update the end of mission screen to include XP gain animations for whole party.~~

### Milestone 25 - Blacksmith Update - DONE
~~- Create a shopkeeper asset (placeholder is fine)~~  
~~- Create a basic interface for viewing owned blueprints, whether or not you have sufficient resources to craft them, and the ability to craft and equip them~~  
~~- Allow purchasing potions and other simple items~~
~~- Allow selling items~~
~~- Show Dregs in top right at all times~~

### Milestone 26 - Inn Update - DONE
~~- Create an innkeeper asset (placeholder is fine)~~
~~- Create a simple interface for resting, recovering MP / HP. Should cost some resources like Etrian.~~ 

### Milestone 27 - Dungeon Crawling update - DONE
~~- Add enemy level scaling based on difficulty selected, and increase end of mission rewards based on this.~~  
~~- create loot tables (dictionary with vertex2 value for amount and drop rate)~~  
~~- Add treasure chests to dungeon tiles. They can contain random loot, and occasionally Ruinous Citrine or Dregs.~~  
~~- enable more than one map layout.~~  
~~- update loot tables to have something worth farming as mission drops (class parts, affinity items, weapon parts etc)~~ 
~~- add mining nodes, and a system for other events in the future. Mining nodes have unique resources.~~
~~- add an exit method that isn't the pause menu.~~

### Milestone 31 - First start - DONE
~~- have a flag in Globals which toggles on / off first start for testing~~
~~- when flag is on play "MADE WITH HATE" intro splash screen, and black screen with the intro story.~~
~~- in either case have dregs in starting inventory to build first party.~~
~~- gray out non-guild buttons on first start~~