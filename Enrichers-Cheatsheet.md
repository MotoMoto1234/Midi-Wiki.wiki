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