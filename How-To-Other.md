
# Table of Contents
- [Installing NVDA Sapi?](https://github.com/Duugu/Sku/wiki/How-To-Other#installing-nvda-sapi)
- [How to create an aura](https://github.com/Duugu/Sku/wiki/How-To-Other#how-to-create-an-aura)
- [How to set auto casting for pet spells to on/off](https://github.com/Duugu/Sku/wiki/How-To-Other#how-to-set-auto-casting-for-pet-spells-to-onoff)
- [Last resort if your character is stuck](https://github.com/Duugu/Sku/wiki/How-To-Other#Last-resort-if-your-character-is-stuck)
- [How to unlearn professions](https://github.com/Duugu/Sku/wiki/How-To-Other#How-to-unlearn-professions)


# Installing NVDA Sapi
First, download the required file: https://tiflojuegos.com/download/get/1697/nvda-sapi
Extract NVDA sapi and make sure that the folder is called only NVDA sapi, then move it to your C: drive.
After moving the folder to your c drive, enter into the folder and open up both 32 and 64 bit reg files, press yes on both two files.
In the ingame Sku menu (Shift + f1) go to Chat > Options > TTS pause tags and set that to Off.
Then select NVDA sapi as your sapi voice (Chat > Options > TTS voice) and you are ready to go!

# How to create an aura
Under "Auras > New" you can crate as many "Auras" as you like. Auras are unique monitoring units that are activated under specified conditions.
Each aura has one or more conditions and actions. If all conditions of an aura are true, then the actions of the aura are performed. Conditions can be things like "spell name", "item name", "target", etc. Actions can either give output stuff in chat or audio.

Creating an aura:
IMPORTANT: In this menu, the ENTER and RIGHT/LEFT ARROW keys have different meaning. Always move right using the right arrow, not enter. ENTER completes the creation.

- Go to Auras > New Aura and go right on If
- Set up at least on condition for the aura. Every condition always consists of three elements:
	- Attribute: the property to which the condition refers. Examples: Spell name, aura type (buff or debuff), event type.
	- Operator: The operator that is used to evaluate the actual attributes value with the value you defined. Examples "equal", "unequal", "greater than", "less than".
	- Value: the value that is avaluated agains the current value of the attribute via the operator.
- Example: "Attribute" is "Spell Name", "Operator" is "Equal", and "Value" is "Arcane Intellect". The final condition would be "If spell name equals arcane intellect".

So, if you go right from New Aura > If, then you are in the list of attributes and need to select an attribute for the first condition. Then you go to the right and select an operator. Then you go to the right and select a value. That specifies your first condition. Then, if you go right again, the attributes list comes again and you could set a second condition (with attribute, operator, and value) for the aura.

If you don't want to set any addition conditions, you need to set the action that will be executed if all conditions are true. To do this, select the attribute "Action" in the attribute list and go to the right again. Then there's a list with all actions that are available (audio output, chat output, etc). Select an action from the list and go to the right again. You will find all values that you can add to the output. Examples: "Spell name", "Target", etc. If you go to the right again, all attribute values will be listed again, and you can select another attribute value to output. If you have selected at least one condition (attribute, operator, value) and one action, you can complete the creation of the new aura with ENTER.

# How to set auto casting for pet spells to on/off
/petautocastoff spellname<br>
/petautocaston spellname<br>
/petautocasttoggle spellname<br>

# Last resort if your character is stuck
If your character is totally stuck, or your can't get back to your corpse and to a spirit healer, or all of that, you can use the Blizzard stuck character service to have your character moved to some safe place. 
- Logout with that character.
- Go to https://eu.battle.net/support/en/help/wf/wow/586/834
- Login with your battle.net account, if you are not logged in.
- Select Continue at the bottom of that page.
- Find the character in the list and click on Select Character.
- Click on Move Character.
There is some unkown limit on how fast you can use that service. You most probably can't use it every minute.<br>
And the page is slow. Just wait if it is loading.

# How to unlearn professions
Warning! Using the scripts below will unlearn skills without any further check. Be really careful to not unlearn the wrong skill!

First use the following script to list all available skills with their IDs:
/script for x=1,GetNumSkillLines() do local n=GetSkillLineInfo(x) print(x,n) end

The skills and IDs will be printed to chat. Find the profession that you would like to unlearn and its ID. Like "7 Leatherworking", where 7 is the id. Then use the following script with that ID, to unlearn that profession without any additional check:
/script AbandonSkill(id)

Replace id by the actual ID of the profession you would like to unlearn.
If everything was working well, there should be a message like "You have unlearned xy" in chat.
Please be aware, that all scripts are case sensitive. 