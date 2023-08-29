Macropass  
```
    preItemRoll: Called before the item is rolled (*)
    templatePlaced: Only callled once a template is placed
    preambleComplete: Called after all targeting is complete
        preAttackRoll: Called before the attack roll is made
        preCheckHits: Called after the attack roll is made but before hits are adjudicated
        postAttackRoll: Called after the attack is adjudicated
        preDamageRoll: Called before damage is rolled
        postDamageRoll: Called after the damage roll is made
    preSave: Called before saving throws are rolled
        postSave: Called after saves are rolled
    damageBonus: Called when computing the actor damage bonus but the macro is only called when the specific item is rolled
        preDamageApplication: Called before Damage Application
        preActiveEffects: Called before applying active effects
        postActiveEffects: Called after applying active effects
        all: Called at each of the above
```
Console commands to get data of things:
Token:
```
_token.actor
```
Item:
```
_token.actor.items.getName('name of the Item')
```
Effect on actor:
```
_token.actor.effects.getName('name of the effect')
```


Console commands to get info:  

MidiQOL.MQOnUseOptions  

DAE.daeSpecialDurations()  