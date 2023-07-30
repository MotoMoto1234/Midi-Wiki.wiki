Monster: Balhannoth  
```
Item:
  Tentacle:
    Item Details Tab:
      Duration: Permanent
    Effect Tab:
      Tentacle Effect:
        Duration Tab:
          Effect Duration(Seconds): 9999
          Effect Duration(Turns): 99
        Effects Tab:
          Attribute Key: macro.CE
            Change Mode: Custom
              Effect Value: Grappled
          Attribute Key: macro.CE
            Change Mode: Custom
              Effect Value: Restrained
          Attribute Key: flags.midi-qol.OverTime
            Change Mode: Override
              Effect Value: turn=end, rollType=skill, saveAbility=acr|ath, saveDC=@abilities.str.dc, actionSave=true, label=Tentacle Grapple


Item:
  Vanish:
    Item Details Tab:
      Target: Self
      Range: Self
      Duration: 10 Minutes
    Effects Tab:
      Vanish Effect:
        Duration Tab:
          Effect Duration(Seconds): 600
          Effect Duration(Turns): Rounds 100
          Special Duration: 1 Attack: Expires on the next Spell/Weapon Attack by the character
        Effects Tab:
          Attribute Key: macro.CE
            Change Mode: Custom
              Effect Value: Invisible
```

School of Enchantment, Wizard
```
Item:
  Hypnotic Gaze
    Item Details:
      Limited Uses: Blank of Blank per Blank(its parsed wrong by importer)
      Resource Consumption: Blank/Blank/Blank(It does not have a resource recovery, its fooling the parser with bad wording)
```

Stone golem
Medium needs to be large
Auto effects: 
Slow needs to target/range change and an overtime
Slam needs magic damage checkbox at bottom
Magic Resistance should be ok as is