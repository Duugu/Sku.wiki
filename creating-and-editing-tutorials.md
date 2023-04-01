# Introduction on creating and editing tutorials
This guide is intended for tutorial authors only. It is not relevant for tutorial users. The use of tutorials is self explaining.

## How tutorials work
A tutorial is a fixed sequence of any number of steps. In each of these steps, the player is provided with information and instructions. The player is then supposed to carry out these instructions. Example: "Target the quest giver in front of you to accept your first quest. To do this, press CTRL + SHIFT + TAB". The tutorial recognises if the player has completed all activities from the current step. As soon as this is the case, it plays a success sound. Then the player can use a shortcut key to switch to the next step. He then will hear the instructions for the next step, perform them, proceed to the next step, and so on. Each tutorial step only continues if the conditions or instructions of the current step have been fulfilled.

Now please try out a tutorial to get an impression. There is at least one demo tutorial that comes with the Sku-Addon. It is intended for human warriors. Create a new human warrior on any given server to take the tutorial. It has to be a human warrior. The tutorial will be suggested to you automatically. The demo tutorial is short and has only 8 steps. It only serves as a demonstration.

## How to create a tutorial
Your job when creating a tutorial is to define the individual steps. Among other things, you can define a start text. This is the text that the player hears when he gets to the corresponding tutorial step (in the example above "Press CTRL + SHIFT + TAB to target the NPC"). You also need to define one or more "triggers" for each step. Triggers are conditions that must be met in order to move to the next tutorial step. In our example, the trigger could be "the player has pressed CTRL + SHIFT + TAB". Or "the player has switched target". You need to set these two elements, the start text and a trigger, for every single step of the tutorial. In addition, you can adjust a few more settings, which we will get to later.

The step by step procedure is as follows:

Open the "Adventure Guide > Tutorials" menu. There are two submenus. "Tutorial list" is for the players. There you can find all available tutorials and use them. "Tutorial Editor" is for authors. There you create new tutorials. So, select "Adventure Guide > Tutorials > Tutorial Editor". In this menu you will find the following options:
- New: Create a new tutorial
- Existing: Edit existing tutorials
- Import: Import a tutorial (this works like with auras - you can export and import tutorials to share them)

Let's create a new tutorial first. Go to "Adventure Guide > Tutorials > Tutorial Editor > New" and press ENTER. A text input window will open. There you will enter the name for your new tutorial. This name will also be visible to the players who use the tutorial.

You will then be back at "Tutorial Editor". Now go to "Adventure Guide > Tutorials > Tutorial Editor > Existing" to edit the new tutorial. There you will find a list of all existing tutorials. Tutorials can be stored in two places. There are Sku standard tutorials. These are supplied with the Sku addon. They are always there and they are read-only. Such addons are prefixed with "Sku" in the list. And there are your own tutorials. These are saved in your local Sku profile and you can edit them. They are prefixed with "Custom". Your new tutorial should appear in the list with the prefix "Custom". Go right to see what you can do with your new tutorial.

The first menu item is "Steps". We'll look at that now. The other menu items will be discussed later. Under Steps you will find all the steps of your tutorial. As already mentioned, each step has a start text and at least one trigger. On "Steps" go right to create a first step.

There is only the option "New". Press ENTER there to start the step creation. A window will pop up where you have to enter the step name. This name is not shown to the players. It is only visible to you and is used to internally maintain an overview of the steps. For example, if the player is supposed to target an NPC in this step, then a good step name would be: "Take NPC to target". So, enter a reasonable step name and press ENTER.

Now you have created the first step and are back on the "Steps" menu. Go right to the list of steps. The first item is again "New". Now go down. There you will find the newly created step.

The step is empty. It has nothing except its title. You now have to define the start text (what the player hears) and the trigger(s) (what he should do) for the step. Go right to configure that.

Under each step, the first two menu options are "Start text" and "Triggers". First set a start text. On "Start text", go right to "Enter text" and press ENTER. Then enter the text you want the user to hear at the start of this step. Example "You now have to target the NPC in front of you. To do this, press CTRL + SHIFT + TAB."

When you've done that, go down one menu item to "Triggers". Go to the right to create a new trigger for this step. The second item there is "New". You will use this to add a new trigger to the step. A trigger is a condition. It consists of two parts. The element to be checked and the value against which you want to check the element. For a new trigger, you first have to select the item. What you want to check.

On "New" go right. You will find a rather long list of all the elements you can check against. This can be panels in the game, or events, or some text in voice outputs, or the name of your target, or any number of other things. We want to use our trigger to detect if the player has targeted the NPC. There is a game event for this. In the list, go down to "Game Event". Go to the right to select a value against which you want to check. You will find a list of all game events. Go to the entry "Player target changed". The list is very long. It is filterable. Filter by "target" to find the entry "player target changed" faster. Now we have selected an item (game event) and a value "player target changed"). That is our trigger. Press ENTER to create the trigger.

You will end up on the Trigger menu. Go right again. Now go down. There you will find the menu item "New". As before, you could use that to create more triggers. But instead, go down further. There's the first trigger you've created: "1 Game Event: Player Target Changed".

So, that's it for the creation of our first, extremely simple, tutorial with only one step. We have created a new tutorial with a name that is visible to the players. We have created a step in the tutorial with a title that is only visible to us. And we defined a start text in the step that is read out to the players, and a trigger that has to be true before the player can advance to the next step.

You now could create as many more steps as you want. You also could set a few other attributes. When you are done, you will find the new tutorial under "Adventure Guide > Tutorials > Tutorial List > Custom" and you can start it there.

However, it is saved in your local profile and therefore is only available to you. If you would like to make it available to others, you need to export the tutorial. Go to "Adventure Guide > Tutorials > Tutorial Editor > Existing" and to your tutorial. Then go right and down to "Export". Then press ENTER. Copy the data. Paste it outside of the game into a text file.

You can share the text file with other players or the Sku team. Other players can import your tutorial via the text file. To do this, they simply go to "Adventure Guide > Tutorials > Tutorial Editor > Import". Or the Sku-Team can permanently embed your tutorial in the addon. Then it is always available for everyone without import.
Advanced settings for tutorials, steps, and triggers

When editing a tutorial under "Adventure Guide > Tutorials > Tutorial Editor > Name of your tutorial", there are various other options for the tutorial. Most of them are self-explanatory. Here are the others:
- Start over: Simply start this tutorial from step one. To easily test your tutorial during development.
- Play Intro for First Time Users: Plays a short introduction for the player before your tutorial, explaining how to use the tutorial. Off by default.
- Show for: Sets filter conditions for your tutorial. These are race, class, and skills. Your tutorial will only be shown to players if they meet the conditions. For example, if you set "human" and "warrior" because your tutorial is for human warriors, only those will see it. By default, no conditions are set.
- Lock keyboard during tutorial output: Whenever the tutorial plays a text, such as the start text of a step, it locks all keys. The player cannot do anything while the tutorial is playing. The default setting is "On".

When you create or edit the steps in a tutorial under "Adventure Guide > Tutorials > Tutorial Editor > Name of your tutorial > Steps > Step number and name", there are various options. The option "Do not cancel current outputs" is set to "Yes" by default. Tutorial outputs don't cancel running audio outputs. They are put into the output queue instead.
Finally, when you create the triggers in a tutorial under "Adventure Guide > Tutorials > Tutorial Editor > Name of your tutorial > Steps > Step number and name > Triggers" there is a setting "All required". It is set to "Yes" by default. This means that if there are multiple triggers in this step, all triggers need to be true for the step to be considered as completed.

## Info on some trigger elements and values
Most of the trigger elements are self explaining. However, you need to know a few details about some of them:
- Info Step: This trigger has no condition. It is used for steps where you just want to communicate something to the player without waiting for any activity. The player can immediately switch to the next step.
- Target unit name: Here you can check two values. "Open text input" gives you the option to enter a name or part of a name. For example, "mail vendor". With "Id of your current target", you are checking against the unique and language-independent NPC ID of your current target instead. The advantage of this is that no one has to translate the name or part of the name you have entered when translating the tutorial.
- TTS string: Checks all TTS outputs of the addon whether the text you entered is included. Upper and lower case are ignored.

## A few tips for creating good tutorials
- Try to keep the start texts of the steps with your explanations and instructions for the player short. No one can follow long texts.
- Always try to place the required activity (e.g. "press CTRL + SHIFT + TAB") at the end of the start text. If you place it at the beginning of a longer text, the player will have forgotten it by the time the text is over.
- Try to avoid very general triggers to prevent mis-triggers. For example, if you would like the player to press RIGHT ARROW to go to the "Accept" menu item, don't just use "key pressed: Right arrow" as the trigger. There are many scenarios in which the player can press RIGHT ARROW without getting to "Accept". In that case, he is stuck in the tutorial. Always try to use triggers that are as unique as possible. In our example, this would be two triggers for the step: 1. "Key pressed: Right arrow" and 2. "TTS string: Accept".
- You can use placeholders in your start texts. Currently, the following placeholders are available:
   - %name%: Will be replaced by the name of the player
   - %class%: Will be replaced by the class of the player
   - %SKU_KEY_TUTORIALSTEPFORWARD%: Will be replaced by the shortcut key for advancing to the next step
   - %SKU_KEY_TUTORIALSTEPREPEAT%: Will be replaced by the shortcut key for repeating the instructions of the current step.
