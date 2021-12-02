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

### Milestone 9 - Shade Hunter
~~- Implement the Hunter base class with skills up to level 25 (example only)~~  
- Finish character art for Shade Hunter  

### Milestone 10 - Forest Healer (healer)
~~- Implement the Cleric base class with skills up to level 25 (example only)~~  
- Finish character art for Forest Healer  

### Milestone 11 - Bastard Fist (melee DPS)
~~- Implement the Bard base class with skills up to level 25 (example only)~~
- Finish character art for Bastard Fist  

### Milestone 12 - Enemies
- Finish abilities for 4 enemies (Kobold, Ratkin, Raklak, and _____)  
- Finish enemy art for the above enemies  

### Milestone 13
- Implement a pause menu and save / load  
~~- Change to team turn based, and not one at a time combat.~~  
~~- Fix Stun not working~~  

### Milestone 14 - Major GUI update
- Make GUI theme and splash art load in:  
    ~~- Sketch out everythings final location, if different from EO~~  
    - Pick fonts  
    ~~- Design theme box for characters~~  
    ~~- Design HP / MP bars~~  
    - Design enemy labels and ~~HP bars~~  
    - Design buttons for turn actions  
    - Design skill selection boxes  
    - Design target arrow and code it  
    ~~- Have character splash art appear on their turn~~  
    - have some indication and timing for movement and damage of target/attacker respectively.  
    - Design and code Dialogue box 

### Milestone 15
- Decide on 2D / 3D for overworld
- Implement a small basic room scene
- One location can be interacted with to start battle scene
- Win/Lose returns you to the small basic room
- One other location can be interacted with to change party composition

### Milestone 15
- Implement loot
- Implement saved status of loot
- Implement another location in small room with potions and bombs that can be purchased

### Milestone 16 - Refinement
- Update the row switch code to respect the characters original location in the line
- Add some kind of effect or animation to procs (Ire, Combos, Overcharge, etc...)
- Fix any bugs in the issue log