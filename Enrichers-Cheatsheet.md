```
[[lookup @name]]
[[lookup @item.name]]
[[/damage 3d6 + 9 type=cold average=true]]
```


skill and check
```
// Example: Make a dexterity check
[[/check ability=dexterity]]
[[/check dexterity]]
[[/check dex]]
// Example: Add a DC to a dexterity check
[[/check ability=dexterity dc=20]]
[[/check dexterity 20]]
[[/check DC 20 Dexterity]]
// Example: Make an acrobatics check using default ability, using either check or skill keyword
[[/check skill=acrobatics]]
[[/check acrobatics]]
[[/skill skill=acrobatics]]
[[/skill acrobatics]]
// Example: Specify an alternate ability on a skill check
[[/skill ability=strength skill=intimidation dc=20]]
[[/skill DC 20 Strength (Intimidation)]]
[[/skill strength intimidation 20]]
// Example: Use multiple skills in a check using default abilities
[[/check skill=acr/ath dc=15]]
[[/check acrobatics athletics 15]]
[[/skill skill=acr/ath dc=15]]
[[/skill acrobatics athletics 15]]
// Example: Use multiple skills with a single ability
[[/check ability=str skill=dec/per dc=15]]
[[/check strength deception persuasion 15]]
[[/skill ability=str skill=dec/per dc=15]]
[[/skill strength deception persuasion 15]]
// Example: Use a tool when making a skill check
[[/check skill=sur tool=navg]]
[[/check skill=sur tool=navg rules=2024]]
// Example: Passive check
[[/skill skill=perception dc=15 passive=true]]
[[/skill DC 15 passive Perception]]
// Example: Use a formula for the DC
[[/check int dc=@abilities.charisma.dc]]
[[/check cha dc="8 + @prof"]]
// Example: Tool & Vehicle checks
[[/tool ability=dexterity tool=thief]]
[[/tool ability=strength vehicle=water]]
// Example: Link to a check activity, either explicitly or automatically
[[/check activity=RLQlsLo5InKHZadn]]
[[/check]]
```
Saves
```
// Example: Create a dexterity saving throw
[[/save ability=dexterity]]
[[/save dexterity]]
[[/save dex]]
// Example: Use multiple abilities for the save
[[/save ability=str/dex dc=20]]
[[/save strength dexterity 20]]
// Example: Add a DC to the save
[[/save ability=dexterity dc=20]]
[[/save dexterity 20]]
[[/save DC 20 Dexterity]]
// Example: Link to a save activity, either explicitly or automatically
[[/save activity=RLQlsLo5InKHZadn]]
[[/save]]
// Example: Make a concentration saving throw with and without a DC
[[/concentration dc=15]]
[[/concentration 15]]
[[/concentration]]
// Example: Use a different ability with a concentration save
[[/concentration ability=cha]]
[[/concentration charisma]]
```
Attack
```
// Example: Fixed +5 to hit
[[/attack formula=5]]
[[/attack +5]]
// Example: Use a specific attack mode
[[/attack formula=5 attackMode=thrown]]
[[/attack 5 thrown]]
// Example: Link to specific activity on item, using its to hit value
[[/attack activity=jdRTb04FngE1B8cF]]
[[/attack]]
// Example: Display the extended attack description
[[/attack activity=jdRTb04FngE1B8cF format=extended]]
[[/attack extended]]
```
Damage and Heal
```
// Example: Simple damage formula
[[/damage formula="1d6 + 2" type=fire]]
[[/damage formula=1d6+2 type=fire]]
[[/damage 1d6 + 2 fire]]
// Example: Displaying average damage
[[/damage formula=2d6 type=radiant average=true]]
[[/damage 2d6 radiant average]]
// Example: Presenting two different damage type options when rolling
[[/damage formula=1d10 type=bludgeoning|slashing]]
[[/damage formula=1d10 type=bludgeoning/slashing]]
[[/damage 1d10 bludgeoning slashing]]
// Example: Including two different damage rolls
[[/damage formula="1d6 + 2" type=piercing & formula=1d4 type=fire average=true]]
[[/damage 1d6 + 2 piercing & 1d4 fire average]]
// Example: Standard healing
[[/heal formula="2d4 + 2" type=healing]]
[[/heal formula="2d4 + 2"]]
[[/heal 2d4 + 2 healing]]
[[/heal 2d4 + 2]]
[[/damage formula="2d4 + 2" type=healing]]
[[/damage 2d4 + 2 healing]]
// Example: Temp HP
[[/heal formula=10 type=temphp]]
[[/heal 10 temp]]
[[/damage formula=10 type=temphp]]
[[/damage 10 temp]]
// Example: Link to a activity with damage (attack, damage, or save), either explicitly or automatically
[[/damage activity=RLQlsLo5InKHZadn]]
[[/damage]]
// Example: Specify an attack mode when linking to an activity
[[/damage activity=RLQlsLo5InKHZadn attackMode=twoHanded]]
[[/damage twoHanded]]
// Example: Use the extended enricher format
[[/damage activity=RLQlsLo5InKHZadn extended]]
[[/damage extended]]
// Example: Link to a heal activity, either explicitly or automatically
[[/heal activity=jdRTb04FngE1B8cF]]
[[/heal]]
```