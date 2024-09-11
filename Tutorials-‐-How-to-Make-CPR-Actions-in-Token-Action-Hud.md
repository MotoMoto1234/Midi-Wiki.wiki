Optional: Toggle edit unlock CPR's action compendium for a future optional step  
![image](https://user-images.githubusercontent.com/116308065/236974738-7389f386-e93d-4e11-8432-a7d61139e6da.png)  


1. Click the folder macros button to the left of the hotbar:  
![image](https://user-images.githubusercontent.com/116308065/236974464-d0727ac9-0772-4a4d-b7a7-be9c64efa8b2.png)  

2. Make a macro folder called whatever, I called it Generic Actions:  
![image](https://user-images.githubusercontent.com/116308065/236974991-3b23c324-6a63-480c-86f6-b7f7b5d38158.png)  

3. Create a new macro using the macro button on the folders bar:  
![image](https://user-images.githubusercontent.com/116308065/236975079-6ba2a85b-5a6f-4952-81ce-9608c38cdc88.png)  

4(v11 CPR only). Copy and Paste the following code and edit the first line of the code to match the name of the generic action:  
```js
let featureName = 'Dash';
let feature = token.actor.items.getName(featureName);
if (!feature) {
    let featureData = await chrisPremades.helpers.getItemFromCompendium('chris-premades.CPR Actions', featureName, false);
    if (!featureData) return;
    feature = new CONFIG.Item.documentClass(featureData, {parent: token.actor});
    let targetUuids;
    if (game.user.targets.size === 0) {
        targetUuids = [token.document.uuid];
    } else {
        targetUuids = [game.user.targets.first().document.uuid];
    }
    let options = {
        'showFullCard': false,
        'createWorkflow': true,
        'targetUuids': targetUuids,
        'configureDialog': false,
        'versatile': false,
        'consumeResource': false,
        'consumeSlot': false,
        'workflowOptions': {
            'autoRollDamage': 'always',
            'autoFastDamage': true
        }
    };
    await MidiQOL.completeItemUse(feature, {}, options);
} else {
    await feature.use();
}
```  

4(V12 CPR only) Copy and Paste the following code and edit the first line of the code to match the name of the generic action:  
```js
let featureData = await chrisPremades.utils.compendiumUtils.getItemFromCompendium('chris-premades.CPRActions', 'Check Cover', {object: true});
await chrisPremades.utils.workflowUtils.syntheticItemDataRoll(featureData, actor, [game.user.targets.first() ?? _token])
```

![image](https://user-images.githubusercontent.com/116308065/236975246-4da5e5d6-9721-496e-a562-94a9139a355a.png)  

OPTIONAL: You can duplicate a generic action item, and change it, then store it in a compendium of your own, then pass that compendiums pack ID in place of `chris-premades.CPR Actions` in either v11 or v12 versions of the macro.  

OPTIONAL: Copy and paste the filepath of the generic action in the now unlocked CPR actions compendium and then paste the same path into the macros icon path  
![image](https://user-images.githubusercontent.com/116308065/236975532-24ac7ad6-ff35-435a-b083-8a0db493d568.png)  
Note: You can't get the filepath without first unlocking the CPR action compendium temporarily for this task  

5. Repeat this till you have made all of the macros in the macro folder  
![image](https://user-images.githubusercontent.com/116308065/236975716-d6d18fc3-4b56-4c2a-9ebe-db0db0f6b105.png)  

6. Navigate to the compendium sidebar and create a new Macro Compendium called whatever, I used "Generic Actions" note: this will show in the token action hud beware.  
![image](https://user-images.githubusercontent.com/116308065/236975974-d2c44d5f-b8ef-4732-ace9-97a798c66adc.png)  

7. Go back to the folder macro window and right click on the macro folder you made with all the macros in it and choose Export to Compendium and pick the compendium you just made in step 6.  
![image](https://user-images.githubusercontent.com/116308065/236976126-51884cca-ec60-4ebe-8236-0489a4a90edd.png)  
![image](https://user-images.githubusercontent.com/116308065/236976174-550ffde1-d6b6-4ccf-a0a0-8b5f2abe330c.png)  

8.  Unlock your Token Action Hud  
![image](https://user-images.githubusercontent.com/116308065/236976247-f4b24577-a8b3-4139-9fa7-50e7815a9746.png)  

9. Click the icon to the right of the lock, and in the next window make a new category called Generic Actions(or whatever)  
![image](https://user-images.githubusercontent.com/116308065/236976467-79bdb47c-7800-4b23-bc7e-b31c584f6005.png)  

10. Right click the newly created category, in that window click the white field and scroll down till you see your "Generic Actions" compendium or whatever you named the compendium in step 6  
![image](https://user-images.githubusercontent.com/116308065/236976657-693019f9-efc0-43b9-8135-e4abc3cbcce9.png)  

Addendum:  You also need to set player permissions to the Generic Actions Compendium.  
Also you may need to restart your client for changes to take effect with token action hud.  