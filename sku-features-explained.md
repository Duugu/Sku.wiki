# Sku features explained

Below are details on some major features. Most of the texts are directly from the sku release notes. Please take them with a grain of salt, as there could have been changes since release.
Some feature sections have an UPDATES sub section at the end. The Updates section has some important changes on the feature since it was released.

# Table of Contents
- [Chat](https://github.com/Duugu/Sku/wiki/sku-features-explained#Chat)
- [Soft Targeting](https://github.com/Duugu/Sku/wiki/sku-features-explained#Soft-Targeting)
- [Private Sku Target Markers](https://github.com/Duugu/Sku/wiki/sku-features-explained#Private-Sku-Target-Markers)
- [Turn to Unit](https://github.com/Duugu/Sku/wiki/sku-features-explained#Turn-to-Unit)
- [Dial Targeting](https://github.com/Duugu/Sku/wiki/sku-features-explained#Dial-Targeting)
- [Waypoint Layers](https://github.com/Duugu/Sku/wiki/sku-features-explained#Waypoint-Layers)
- [Fall detection](https://github.com/Duugu/Sku/wiki/sku-features-explained#Fall-detection)
- [Quest notifications](https://github.com/Duugu/Sku/wiki/sku-features-explained#Quest-notifications)
- [Auto turn towards the current beacon](https://github.com/Duugu/Sku/wiki/sku-features-explained#Auto-turn-towards-the-current-beacon)
- [Scanning for herbs and mineral veins](https://github.com/Duugu/Sku/wiki/sku-features-explained#Scanning-for-herbs-and-mineral-veins)
- [Tooltips](https://github.com/Duugu/Sku/wiki/sku-features-explained#Tooltips)
- [Wiki](https://github.com/Duugu/Sku/wiki/sku-features-explained#Wiki)
- [LFG tool](https://github.com/Duugu/Sku/wiki/sku-features-explained#LFG-tool)
- [Notify on resources like mining nodes or herbs](https://github.com/Duugu/Sku/wiki/sku-features-explained#Notify-on-resources-like-mining-nodes-or-herbs)
- [Set Quick Waypoint to coordinates](https://github.com/Duugu/Sku/wiki/sku-features-explained#Set-Quick-Waypoint-to-coordinates)
- [Health monitor](https://github.com/Duugu/Sku/wiki/sku-features-explained#Health-monitor)
- [Power monitor](https://github.com/Duugu/Sku/wiki/sku-features-explained#Power-monitor)
- [Combat Monitor](https://github.com/Duugu/Sku/wiki/sku-features-explained#Combat-Monitor)
- [Debuff monitor](https://github.com/Duugu/Sku/wiki/sku-features-explained#Debuff-monitor)
- [Party monitor](https://github.com/Duugu/Sku/wiki/sku-features-explained#Party-monitor)
- [Auction house](https://github.com/Duugu/Sku/wiki/sku-features-explained#Auction-house)
- [Special tasks](https://github.com/Duugu/Sku/wiki/sku-features-explained#Special-tasks)
- [Calendar](https://github.com/Duugu/Sku/wiki/sku-features-explained#Calendar)

# Chat
The chat and all features described below are now usable in combat.
The chat now has all chat messages sorted in tabs. That way you can create different tabs for different chat content and get more overview.
As default there is only one chat tab named “Default”, with all chat messages. You could for example create a second chat tab, named “Party and Raid”, with only that chat it.
The chat still opens with Shift + F2.
On Shift + F2 the addon first reads the name of the current tab and then the first (newest) chat line.
You can use arrow down/up to move to the next/previous chat line.
If you have more tabs then just Default (you need to create them), you can use arrow Right and Left to switch to those other tabs. Then just use Down/Up to read the chat lines in that tab.
## Chat tabs
To see all current tabs go to Chat > Tabs. If you haven’t created additional tabs, then the only tab there is “Default”.
You can create additional tabs using the New Tab menu under Chat > Tabs.
Message types for tabs
Every tab has its own settings for what messages should be shown in that specific tab.
Go to Chat > Tabs > Default > Message Types to see what message types are shown in this tab.
The categories like Combat, PvP, Other, etc. and the different chat types under those categories are the same that the blizzard interface is using.
Every chat typ can have a specific action assigned. “Text” means, that the message type is shown in the specific tab. “Audio” means, the tab shows the message type, AND the messages are read out loud. And “Silent” means, that chat tab is not showning those messages, and they are not read out.
Just browse the categories and message types of the Default chat tab, and set them to actions that you find appropiate.
## Chat channels for tabs
The same system is there for all chat channels you’ve joined.
Go to Chat > Tabs > Default > Channels and see what channels have what action for this tab.
## Whispers
There are a bunch of new settings for the chat under Chat > Options > Chat settings.
One of those is “Show whispers in new tab”, which is On as default.
Every whisper that your are receiving (or you are sending) will be shown in a new tab with this setting.
So, if you do receive a whisper from Palabob, then that whisper (and the full following conversation, if there is any) is not shown in your “Default” tab, but in a new tab with the name of that player.
Turn “Show whispers in new tab” off, to have all whispers in the default tab inline, instead in new tabs.
chat Line context menu
Every chat line in every tab has a new audio context menu with actions.
To open the line context menu press Control + Enter. Then use arrow Down/up as usual, to browse the options. To select/use an option, press Control + Enter on that option. To leave the line context menu and get back to the chat lines use arrow left.
Some context menu options are:
- send message to channel
- whisper sender
- invite sender
- copy sender name
- copy this chat line
- copy all chat lines
- add sender to friend list
- ignore sender
Not all of them are always availabe. Example: “Ignore sender” isn’t available for System chat messages. :D
## History
And finally, the chat history for all tabs is saved between sessions. There are up to 100 old messages in each tab.


# Soft Targeting
Soft Targeting is a new way to automatically target items like enemies, players, NPCs and objects without scanning or pressing a button. With Soft Targeting, the game will automatically target anything that is in a certain area in front of you.
## Overview:
In traditional targeting, you press TAB or CTRL + TAB to target something. This target is locked until you remove it with ESC or switch to another target with TAB. All your activities (spells, attacks, etc.) are performed on this locked target. This traditional target or targeting still exists. From now on, however, we no longer call it „target“ (or „targeting“) but „Hard Target“ or „Hard Targeting“ for better differentiation.
Soft Targeting is an additional target or an additional way to target something. With the old Hard Target and the new Soft Target you can have two targets at the same time.
You do not actively select the Soft Target via TAB. It is always automatically the next appropiate item in your line of sight. If Soft Targeting is enabled, the game permanently selects the next item in front of you as the Soft Target. The Hard Target, the one you select using TAB, remains unaffected. If you have not selected a Hard Target with TAB, all actions go to the automatically selected Soft Target. If you have explicitly selected a Hard Target, all actions go to this Hard Target as before.
If Soft Targeting is activated, you can always make the automatically selected Soft Target become your Hard Target by pressing TAB (or CTRL + TAB for friends). So, there are now two “targets”. The previous Hard Target that you select, and a dynamically changing Soft Target that the game automatically selects and changes.
## How it works
Soft Targeting is performed separately for enemies (mobs, hostile players), friends (NPCs, friendly players) and interaction items (quest items, herbs, mining nodes, portals, quest givers, etc. - simply everything you can interact with) and can be separately enabled and configured for all three categories. So, for example, you can enable it for enemies, disable it for friends and enable it for interaction items. By default, it is disabled for enemies and friends, and enabled for interaction items.
You can enable and disable Soft Targeting via three new key bindings. These are not assigned by default. You will find them under Core > Sku key bindings. And you can enable/disable Soft Targeting via the menu under Options > Options > Soft Targeting. In this menu you will also find settings for the Soft Targeting categories (enemy, friend, interaction). The settings are mostly the same for all three. You can set a range in front of you in which the game selects Soft Targets (5, 15 or 180 degrees) and a max distance (enemy and friend up to 60 meters, interact up to 18 meters).
Since the Soft Targets are selected automatically by the game without your intervention, the addon announces the Soft Target in the same way as the Hard Targets (that are explicitly selected by you), with name, level, etc., when the Soft Target is changing. In addition, it does play a short sound before each Soft Target output so that you can distinguish between the hard and soft target outputs.
The settings in the menu are mostly to control when and how the game plays these outputs on new soft targets. You can disable the sound. Or use only the sound and disable the name. Or change the sound. Or have no announcement at all for certain Soft Targets. (For example, Friend Soft Targets have “Players” and “Pets” disabled by default. Otherwise you would have a lot of spam in crowded places with a lot of Soft Target changes). Just review the settings.
As there can now be two targets with (the Hard Target and the Soft Target), and there could be a lot of Soft Target changes, depending on the amount of items around you, there are also two new key bindings under Core > Sku Key Bindings to provide more overview. One to announce your current Hard Target again, and one to announce the current Soft Target again. Both are unassigned by default.
There are also two general settings for Soft Targeting in the menu:
“Auto set hard target to soft target for”. By default, the game does not automatically make a new Soft Target your Hard Target. With this option you can activate this for enemies or friends (not for both). Your Hard Target will automatically change with every Soft Target change. Unless you have locked a Hard Target by pressing TAB or CTRL + TAB. In this case, the Hard Target will no longer change automatically.
“No soft targeting if”. As mentioned, as long as Soft Targeting is enabled, the game permanently selects the items in front of you as Soft Targets. Even if you have actively selected (locked) a Hard Target. If new/more items enter or leave the field of view, the Soft Target changes automatically. And the new Soft Target is announced. With this setting, this no longer happens as long as you have a locked Hard Target (i.e. you have actively pressed TAB or CTRL + TAB to hard target something).
- The default key bind for Enable/disable Enemy Soft Targeting has been set to SHIFT I.
- The default key bind for Enable/disable Interac Soft Targeting has been set to SHIFT O.
- The default key bind for Enable/disable Friends Soft Targeting has been set to SHIFT P.
## Additional information:
Important: If you exclude specific items (e.g. “units” in interaction, or „players“ in enemies), then Soft Targeting for these items will still be done by the game, and may block other Soft Targets. There is just no announcement of the Soft Target change anymore. That’s all. Example: If you have enabled Soft Targeting for Interaction, the game automatically is soft targeting all interactable items. This could be a mailbox or a quest giver. If you are turning towards a mailbox, it becomes the Soft Target (because you can interact with it). However, if there is a quest giver in straight line between you and the mailbox, then the quest giver becomes the Soft Target (because you can interact with it too, and Soft Targeting always selects the closest matching item in line of sight). The quest giver therefore blocks the mailbox as a soft target. This happens even if you have only selected “Objects and lootable/skinnable” for Interact and not “Objects and lootable/skinnable and units”. This setting only applies to the outputs. Not to the actual selection of targets by the soft targeting feature.
You can interact with Interact Soft Targets as usual with the G key. Without having to take them to the Hard Target with TAB / CTRL+ TAB. However, this is not possible with enemies or friends Soft Targets. You have to take them to your Hard Target using TAB / CTRL + TAB.
As mentioned, Interact Soft Targeting applies not only to objects in the game world, but also to NPCs you can interact with in some way. Vendors, quest givers, guards (they have a dialogue), corpses (can be looted), etc.
When fishing, Interact Soft Targeting immediately will find the bobber (and you can press G without scanning). However, sometimes the the bobber will fly a little further than the maximum range of 18 meters for Interact Soft Targeting. In this case, Soft Targeting will not detect it. Just cast again until the bobber ends up within the 18 meters range.
## UPDATES
Fixed an issue with enabling/disabling the soft targeting categories via key binds or changing settings via the menu where settings were not applied correctly on login/reload.
Changed the maximum range for interact soft targeting from 18 to 15 meters, as it turned out that this is the maximum.
Fixed the “Do soft targeting if > No hard target locked” option (that is the default value) to ignore interact soft targets if you are targeting something. This should fix the issue where you could not attack hard targets using G if there was some interactable soft target (corpse, box, etc.) in front of you.
Fixed an issue where the addon was not playing the target sound/name for corpses on interact soft targeting
Added CTRL + SHIFT + N as the default key bind for Enable/disable Interact Soft Targeting. Only applies to new users or users who not already have bound a key for this.
Added the option “Chat notification on enabling/disabling soft targeting categories” to the overall soft targeting settings (default: on).
I have fixed some code that sometimes was missing target changes and was outputting incorrect “enabled/disabled” messages to chat in some scenarios. That should have fixed the interact soft targeting issues.
Additionally I’ve renamed the global soft targeting option “Do soft targeting if” to “Do interact soft targeting if” to make clear that it is just about interact and not for enemy and friends.
Important: as it turned out some of you are not aware of the “Do interact soft targeting if” option or its impact, and therefore by mistake assuming that interact soft targeting unintended was disabled.
That is not the case. If you have the “Do interact soft targeting if” setting set to “No hard target locked” (that is the default), then interact soft targeting will be paused as long as you are hard targeting something (by pressing tab or control tab).
That is intended. You wouldn’t be able to use G for enemies without having interact soft targeting paused while hard targeting some unit.
Therefore you need to clear your hard target (escape) to continue interact soft targeting.
So, interact soft targeting not working while hard targeting something is no error. Interact soft targeting is not disabled in that case. It is just paused. There is no sense in pressing the Enable interact soft targeting key. It is enabled. Just paused. You just need to clear your hard target.
As it sometimes is required to have a friendly hard target locked and still to do interact soft targeting (for example if you are /follow a player and still would like to find objects), I have added a third available option to the “Do interact soft targeting if” setting. That is “No attackable hard target locked” (from now on that is the default for new profiles). That one is pausing interact soft targeting only if you are hard targeting an attackable unit.

# Private Sku Target Markers
Sku target markers are similar to the games target markers (Skull, Cross, Moon, etc.), but they are using colors instead of symbold and they private to you. They are not visible for other players. The colors are: White, Red, Blue, Green, Purple, Yellow, Orange
The Sku target markers are to uniquely mark and identify units. Example, if you are fighting three Young Boars, you can privately mark the first one with White, the second with Red, and the third with Blue. The sku target markers are added before the mob name. Similar to the standard raid target markers. So, with the second Young Boar marked with “Blue”, you will hear “Blue Young Boar Level…” on targeting that boar. That way you can uniquely identify all mobs, even if they have the same name.
As stated, the Sku markers are private and additionally to the games standard target markers. So, even in a group they won’t mix up with the standard target markers, an won’t confuse other players.
There are two ways to set sku target markers:
There are 8 new key binds for them: Core > Sku key binds > bind key > Set Sku target marker x. (Just filter for “sku target marker”)
There is a new option to auto-assign them: Mob > Options > Auto set private Sku raid targets on in combat targets without a raid target. Default: Off. With this set to On, the addon will auto assign a Sku marker to every unit that is in combat with you and don’t have and marker (Sku or Game) yet. Markers will be removed if a unit dies.
There is a sku key bind to additionally clear all assigned Sku markers at once.
## Some more details:
A unit can’t have a sku marker and a game marker. Therefore the games target markers are overriding the sku target markers. If you have privately marked a mob as blue, and you or someone else is marking that mob as the default target marker “Skull”, then Blue will just be replaced by Skull.
The default games Remove Target Marker feature is used to remove a sku marker. That is under Core > Game key binds > Assign key > Target markers > Remove target marker. The default binding is Control + numpad 0.
Good to know: for easier referencing the sku target markers are using the same colors as the games target marker symbols have: Skull = White, Cross = Red, Square = Blue, Triangle = Green, Diamond = Purple, Star = Yellow, Circle = Orange, Moon = Grey

# Turn to Unit
This is auto turning you to units like your target, party members, mobs with game markers like Skull, or mobs with sku markers like Blue.
The feature is not 100% accurate. Sometimes it is turning you straight to the unit. Sometimes it ends up left or right of the unit. It gets less accurate the closer the unit is. It gets less accurate the faster the speed setting is (see below). It depends on your machines speed/your fps. Faster is more accurate. Low fps can lead to completely inaccurate results.
It works reliably with units up to 41 meters away. If the unit is more than 41 meters away, the success rate will be quite worse. It works everywhere. Open world, dungeons, even battlegrounds. It works for all unit types. However, the unit must by on your physical level. Units above or below you, or units behind walls etc. won’t work.
There are 6 new keybindings to use this feature: Sku key binds > Turn to unit 1-6. They are are bound to no key by default. Each keybind is turning you to a different unit (see below). 1 is your target, 2 is skull, 3 is cross, 4 is square, and 5 & 6 are nothing
There are settings under Core > Options > Turn to target:
Unit selection: This is where you set the units for the 6 key bindings. The default units for key 1-6 are: target, skull, cross, square, nothing, nothing
Speed: the faster, the less accurate
Enhanced settings: do not touch unless prompted


# Dial Targeting
It's “dial targeting”, because you are “dialing” the target via the numpad using the raid members number.
It is disabled as default. You need to explicit enable the feature via Core > Dial Targeting. Can be set to auto enable in parties, raids, both or never.
With Dial Targeting you’re using the numpad to target any specific raid member in any raid size (10, 25, 40) by just typing the raid members number.
The raid members number is just a running number. Members 1-5 in raid group 1 have the raid member numbers 1 to 5. Members 1-5 in raid group 2 are 6 to 10. Members in raid group 3 are 11 to 15, and so on.
Typing the raid members number always uses two digits, with a leading zero for numbers below 10. So, to target raid member 1, you will enter 0 1 (zero one). Two is 0 2 (zero two) and raid member 9 is 0 9 (zero nine). Raid member 10 is 1 0 (one zero), and so on.
As stated, Dial Targeting is disabled as default. To enable the feature, go to Core > Dial Targeting. You will also find other self explaining options there.
Dial Targeting has three numpad keys with custom actions:
- Numpad zero twice (aka raid member number 0 0) is always you.
- Numpad decimal separator (English) or Numpad comma (German) is resetting the input and clearing your target. That is, for example, if you started with typing 1, and then, before typing in the second number for the raid member, would like to start over to choose 0 and 1 instead. With resetting the input the addon then will take the next number not as the second, but as the first.
- Numpad Enter is to re-target the the last target you’ve selected via Dial Targeting
If Dial Targeting is enabled, all existing key binds on numpad keys will be temporary disabled. The old key binds will be restored after Dial Targeting was disabled.
If you are enabling dial targeting, you of course can’t use the sku menu script shortcuts for numpad 7-9 (clicking on the ground, turning to beacon). With menu script r3.12 or higher they will be automatically disabled while Dial Targeting is enabled. With older menu script versions you need to manually exit the script (ALT + ESCAPE) to have dial targeting working.
In parties (if enabled for parties) Dial Targeting is using one digit party member numbers (1-4 for party member 1 to 4, and 0 for yourself).


# Waypoint Layers
Waypoints can now have layer numbers. Layer numbers need to be manually assigned by the mapper. By default, they are neither there for existing waypoints nor for new waypoints. The layer number or just “layer” of a waypoint indicates its elevation. “Layer 0” means that this waypoint is at the default level. This usually is the ground level/floor. “Layer 1” is one level above the ground level. And “Layer minus 1” is one level below ground level. So in the inn, the ground floor would be “Layer 0”, the basement would be “Layer minus 1” and stairs up would be “Layer 1”. The layer numbers are not real height information in the world. They only represent “logical waypoint levels”. They are not meant to show you how high up in meters you are. They are meant to show you which waypoints are on the same layer. At places where several waypoints or routes are on top of each other. So, for example, if you are in the basement of the inn, you should find an entry point with “layer -1” upon starting a route in order to get a working route. The layer numbers are pronounced to you at several points:
In route and quest navigation before waypoints as abbreviations: Examples: “L 0” stands for “layer 0”, “L minus 1” stands for “layer minus 1”, etc.
When you target an NPC or mob, the layer number is appended to the end of the name.
Unfortunately, for technical reasons, the addon can only determine the precise layer number for unique names (names that only exist once). This is the case with all navigation lists (route, close route, quest destinations, etc.), but not with NPCs/mobs in the world that you are targeting. If the name of your target is there several times (for example, a guard in Dalaran), the addon tries to find the matching NPC/mob. However, this can be inaccurate. If this is the case, there is a “U” after the layer number. For “uncertain”. Example: “L 0 U”. This means that you should take the layer number with a certain amount of scepticism. :)
We will assign layer numbers only at places where several waypoints/routes can overlap. Examples: Buildings with several floor, mines and caves where there are also routes above on the ground level, towers with several floors, etc. If a waypoint has no layer information, then nothing is pronounced. Therefore, no layer information before a waypoint does not mean that it is on the default layer (0), but that the waypoint simply has no layer information. If the waypoint had layer information and was on the standard layer, then there explicit “L 0” would be pronounced. We will try to add layers to the existing waypoints/routes where this is necessary (buildings, caves, etc.).


# Fall detection
The addon will now default make a rising sound as soon as you start falling. Even if it only is like falling down a step. The sound will start small and get higher fast. There are new settings under Core > Options > Fall detection settings. They are pretty self explaining. To set up the old behavior (voice and delay of 1 sec), set Sound output to off and Delay to 1000.


# Quest notifications
Under Quests > Options > Quest notifications. (default: off)
Quest notifications are auto anouncing quests nearby you that are available to accept or ready for hand in.
The idea is, to not only “play the list of available quests”, but instead realize that there are available quests around by just walking around and exploring the area.
For that there are audio beacons added to the quest givers with available quest / quests to turn in and the addon is printing the quest in chat.
I tried to design the beacons as conservative as possible, as in some areas could be several available quests at one place, and therefore serveral simultanous beacons.
As default the beacons at 50 volume of usual beacons, and they are only active in 180 degrees in front of you. The maximum range for available quests is 30 meters. The maximum range for quests to hand in is 60 meters.
That should keep the audio clutter in areas with many quests low. If you still uncomforable with the beacons, there are a lot of options to change their appearance under Quests > Options > Quest notifications. Separately for available quests and completed quests. The options should be pretty self explaining.
So, as stated, for now the feature is disabled for both types as default. Get to Quests > Options > Quest notifications, enable it, adjust the settings if required, and please provide feedback if the feature provides any value and/or what should be changed.


# Auto turn towards the current beacon
Note: You need to install and use the newest script version for this feature. Wow menu 2.11 or higher.
You now can use the I key or Numpad 9 to automatically turn your character towards the current beacon. Both keys are fixed and can’t be adjusted.
Turning your character takes around 0.3 seconds on each use.
The feature isn’t 100% accurate. It is possible, that the character sometimes isn’t heading excactly at the beacon, but a few degrees left or right from the beacon. Repeatingly pressing the key could help.
The feature heavily depends on your game frame rate. High frame rates will make it more accurate. With low frame rates it is getting less accurate.
The feature can be used while you are moving and is spammable. You can move and constantly press I or Numpad9 to turn towards the current beacon every 0.3 seconds.
That will work quite good if the beacons are not to close to each other or if you are moving slowly.
Spamming it while moving can be difficult if the beacons are very close and/or you are moving fast (riding or flying).
You should use this feature wisely. For sighted players it could look slightly like a bot in some scenarios. Especially if the waypoints are very close to each other. I would suggest to avoid running and spamming it in crowed placed with lots of players. Stop and using it to turn is no problem. Beside that running and spamming could look strange to sighted players, it isn’t working that good at places like cities, as waypoints there are usually quite close.


# Scanning for herbs and mineral veins
If you have mining and/or herbalism, then you have the Find Herbs/Find Minerals skills/spells. On enabeling those, nearby spawns of herbs/mineral veins will appear on the minimap, if you’re getting close to them. “Close” can be something between 60 and 140 meters.
There are two new shortcuts to let the addon automatically scan and find those herbs and mineral veins on the minimap, and output the results:
- CTRL + SHIFT + R: do a 50 meters range scan around your position
- CTRL + SHIFT + F: do a 140 meters range scan around your position
As long as the check is running there is a sound.
The check can only done out of combat. It is automatically stopped if you get in combat during check.
The 50 meters range takes <1 second. The 140 meters range takes 4 seconds.
The addon will voice output all found ressource types.
Caution: Please don’t hold Control durching the check. That will lead to empty results! (The scan is based on the game tooltip, and that is cleared while you hold Control.)
There are new options to control the herb/mineral vein types that the scan is detecting: Core > Options > Ressource Scan
There you can enable all different herb/mineral vein node types. As default all herbs and nodes are enabled.
## UPDATES
The resource scan feature for herbs and mining nodes had some bug fixes and was been significantly enhanced:
There are still two scan types:
CTRL + SHIFT + R: do a 50 meters range scan around your position
CTRL + SHIFT + F: do a 120 meters range scan around your position
The found resources (herbs, mining nodes) are now listed with a number, direction and distance for each. Example: 1 Peacebloom northwest 35 meter
And the 4 quick waypoints are automatically set to the first 4 found resources per scan. resource one is quick waypoint one, two is two and so on.
You then can just start a usual navigation to that quick waypoint (Shift F5 to F8 for Quick Waypoint 1 to 4) to get to the resource.
The directions, distances and quick waypoint positions are not 100% accurate. Depending on the distance they could be differ by up to 10 meters from the actual position of the herb or mining node.
As a rule of thumb: the close a resource is, the less accurate the direction, distance and position.
The accuracy of that information also highly depends on the scan speed. The faster the scan speed, the more unreliable the direction, distance and position.
There is a setting to adjust the resource scanning speed: Core > Options > resource scanning > Accuracy. The default value is 3, which is a good tradoff between speed and accuracy. You can adjust that setting from 1 (very accurate, but very slow) to 5 (quite inaccurate, but very fast) if you would like to have more accurate or faster resource scans.


# Tooltips
There is a new key for showing/reading tooltips: SHIFT + PAGE DOWN SHIFT + PAGE DOWN starts automatically reading the full tooltip from the current line without having to hold down the SHIFT key or arrowing down to the next line.
You can use SHIFT + PAGE DOWN at any place with a tooltip to have it opened and read from the first line.
Or you could use SHIFT (hold) + DOWN as before, arrowing down through tooltip lines and use SHIFT + PAGE DOWN at any line to start auto reading from that line.
If the auto read mode is active, then you can use SHIFT (hold) + UP/DOWN at any point to stop the auto read and manually go through the lines as usual.
Or you can just use SHIFT + PAGE DOWN again to stop the auto-read.

# Wiki
This is a new main menu entry (SHIFT + F1, then DOWN to Tutorials and Wiki). It is intended to provide additional/complementary information, that is not directly related to actual gameplay.
For now there is only a wiki with a lot of articles from wowpedia.com, providing more information and context on the game world.
Other planned, but not yet implemented, features are: a browsable history/log of all of your activities in the game, and our FAQ ingame.
There is a new key bind, to access the Link History (see below): SHIFT + F4
The wiki and links to wiki articles in tooltips:
Wiki articles: You will find a list of available wiki articles under Adventure Guide > Wiki > All articles. There are almost 16k articles for english and almost 4k german articles.
Just go to the list, and arrow down to see the available articles. Or, probably better, as there are a lot of articles, filter the list as usual.
The actual article for each entry can be read via its tooltip. You can use all common tooltip features (SHIFT + UP/DOWN to get to the next line, CTRL + SHIFT for sections, etc.) - including the new SHIFT + PAGE DOWN feature to read the full tooltip without holding the shift key.
The content of the articles was auto-imported from wowpedia.com. There was an automatic clean-up on the wiki content, to remove everything that can’t be shown/read (like tables, images, videos, etc.). That automatic clean-up should have removed most parts that can’t be read in our tooltips. However, there can be things left. Like HTML tags, external URLs and more. That is expected and shouldn’t happen much. If you find articles that can’t be read due to a lot of clutter, please report them.
Most of the content provides details on the game you are playing. But it virtually could be anything. Even on external stuff like the WoW trading card game or trivia or whatever. It’s just what the wiki had. There was no human review.
It even could be that there are some wiki articles that are related to later Warcraft addons (like the upcoming Lich King).
Wiki articles can have any size - from a single line to many hundreds of lines.
Links in wiki articles: As with any wiki the articles have lot of links, referencing other articles. If you are reading an article, the TTS will list all links in the current line at the end of that line.
It will say “Links: x, y, z…”.
You then can use the new key binds SHIFT + RIGHT and SHIFT + LEFT to scroll through the links in the current line.
If you would like to follow a link, then select the link with SHIFT RIGHT/LEFT and then, on the link, press the new key bind SHIFT + ENTER. That instantly loads the linked article to the tooltip.
Then just read the new article in the tooltip as usual.
If you would like to get back to the previous article, you can use the new key bind SHIFT + BACKSPACE. That loads the previous article to the tooltip.
Tip: You don’t have to wait until the current line is fully read to access the links. You can use SHIFT + LEFT/RIGHT at any point to select the links of that line. Even if the TTS still is reading.
Links in other parts of the game: As the main idea of the wiki was to provide you more context on the game while you’re playing, from now on every term that has an article will be linked to the wiki article.
All tooltip texts in the game are continously parsed on terms with wiki articles. If there is such a term, you will find the link listed in the tooltip.
That applies to all tooltips. Items in your bags, items at vendors, text on the overview page, etc. Just to every text that is shown by Sku.
It also applies to every audio output that is played by the sku addon. No matter if it is an area name on entering a new area, or a mob name on targeting that mob, or what ever.
If the addon recognizes a wiki term in such outputs, it plays a sound and adds that term to a list of recent seen links.
You will find that list under Adventure Guide > Wiki > Link history. It has all recently seen terms with wiki articles. The most recent term is at the top of the list. The oldest at the bottom.
Just open the tooltip of an entry in the link history list to read the wiki article.
Some additionl details on links: - The addon plays an audio notification on every linked term in outputs. But only once for each new term. The second time that a term appears somethere, it will be added to the link history list, but there won’t be the link sound. The list of those “seen” links (no sound) is account wide (not just per character). - The sound on links can be changed or even silenced: Adventure Guide > Options > Link History > Sound on new link in history. - You can disable the announcement of links at the end of tooltip lines: Adventure Guide > Options > Links > List links in tooltips. The links are still be available, but the addon won’t auto-read them anymore. - If you are using the new auto-read feature for tooltips (SHIFT + PAGE DOWN), then the addon never reads links at the end of the a line. But the links are still there and can be used. - There are more options. For example to use the link sound in tooltip lines, instead of having the addon read the word “Links”. 

# LFG tool
The LFG tool is a very complex feature. I did a bunch of test, but of course not in every situation.
Please carefully test every possible scenario. Solo, in parties, as a leader, as a party member, etc. If possible do that with assistance of a sighted player, to check if everything is working as intended!
Usage:
The LFG window is bound to the key I as default. As that key is used by the sku addon for the “turn to beacon” feature, you need to bind the LFG windows to a new key to use it. There is a new binding named “TOGGLE LFG WINDOW” (under Core > Game key binds > assign key > interface).
To enlist yourself (if not in a party) or the full party (as a leader):
- open the LFG window
- go to “Enlist” and select your role(s)
- go down and select a category for your post (dungeons, raids, Quest & zones, PvP, Custom)
- go down and select actions from that category. Cou can check/uncheck as much categories as you want. You need to select at least one activity.
- go down and enter a commen for your post (option, except for category “custom”). Caution: you need to exit the comment enter mode with Escape. Not with Enter!
- go down and select “List self” or “List group” if you are in a party
Your LFG request will be listed. There will be a addon error. That seems to be a bug in the Blizzard interface. Please just ignore that.<
To browse the list of available LFG posts:
- go to browse
- go down and select a category
- (optional) select the activities you are interested in. If you don’T select activities the list will contain all activities from the selected category (for example all dungeons in the world).
- go down to “results”, go right and down to see the list of found LFG requests. If there is only one entry “Refresh list”, then the list is empty. Select another category with more LFG posts (dungeons should be quite busy). Each result entry has a tooltip with more details.
- Go right on any result entry and do a left click to open the context menu and select actions for that entry (Request invite, Whisper party leader, etc.)

# Notify on resources like mining nodes or herbs
If you are moving the feature is permanently scanning for resource that are popping up on the minimap. You are notified If there are new resources, and can then do the usual resource scan to get it.
The default setting is Off. Enable it under core > options > resource scanning > notify on resources.
There is a new key bind for this feature: core > sku key binds > bind key > toggle notify on resources
It is scanning for the same resources that are enabled for the usual scans (core > options > resource scanning > mining/herbs).

# Set Quick Waypoint to coordinates
Navigation > Waypoints > Set Quick Waypoint to coordinates. To set quick waypoints to x and y coordinates. Coordinates are always for your current zone! It is not possible to set waypoints to coordinates in other zones.

# Health monitor
Core > Monitor > Player > Health is to output your current health. 
There are two output volumes (Continuous, Event) that are adjustable from 10% to 100%.
The feature is continuously outputting your health from 0 to 9 using the “Continuous” volume, where 0 means 0% and 9 means 90% health. 100% health is announced as “full”. If you health actually changes it is outputting your new health using the “Event” volume. The default value for “Continuous” is 50%, the default for “Event” is 80%.
There are some more settings, like the voice, only in dungeons/raids, etc.
All settings are saved per character.
The slash command to enable/disable the feature is “/sku mon,health”
## UPDATES
Added an “Event Steps” setting to Core > Monitor > Player > Health and Power. That is the number of steps on from 0 to 100 the addon is announcing values. 10 means every 10 percent, 5 means every 20 percent, 2 means every 50 percent. The default value for Health is 10, the default for Power is 5.
Added a new option to Core > Monitor > Player > Health/Power: “Continuous output start at”. Possible values are “Never” and 0-10. The default is never. The continuous output starts if the health/mana is equal/below the value. The old “Continuous output” Yes/No option was removed, as it is not longer required with this change. If you had “Continuous output” enabled, you need to set up that again via the new “Continuous output start at”.
Added a health monitor for your pet under Core > Monitor > Pet > Health

# Power monitor
Added Core > Monitor > Player > Power to monitor your power ressource (Mana, Rage, Energy, Runic Power). Works the same way as Player > Health, except there is an option to choose the power/resource type. The default is your main resource. Default voice is Kimberly. To avoid extensive audio clutter the addon tries to speak both, continuous health and power at the same time, if both are enabled. That of course only works if the “Continuous output seconds” setting for both is the same or a multiple. (hp 3 secs / power 3 secs, 3 / 6, 3 / 9, etc.)


# Combat Monitor
Core > Monitor > Combat
The combat monitor is for all general combat events like threat warning, aggro gained or lost, enemies added to combat, enemies casting, enemies dead, party members dead, etc.
The combat monitor is off as default and all options are off as default. You need to enable the Combat monitor itself and all settings you would like to use.
There are two main menus: Hostile for everything that is about mobs/enemies and Friendly for everything that is about your party/raid members.
The options should be quite self explaining. Just take your time and browse through them, and enable what is usefull for you. Then test and adjust.
“Core > Monitor > Combat > Friendly > Distance to party member” is to set an out of range warning for one party or raid member that you are usually following. With that option enabled, and “Set unit for out of range” set to the group member, you will be notified if that group member is getting more than the specified distance away from you.
There are new sku key binds specifically for the combat monitor:
There is a new sku key bind “Combat monitor set current target as follow target” for the “Distance to party member” feature. There’s also a slash command for that: /sku mon,combat,follow,target
There is a new sku key bind to instantly output the number of creatures in combat: “Combat monitor; output current number of enemies in combat”
Combat monitor settings are for party and raid groups. There is no difference.
Combat monitor outputs are always first in our output queue.
Combat monitor settings are saved per character and talent spec.


# Debuff monitor 
Core > Monitor > Player / Party > Debuffs. Default: disabled.
It is basically working as Health, Mana, etc. and is announcing dispellable debuffs for you and/or group members.
No debuffs types are enabled as default. You explicit need to select the debuff types that you would like to monitor. (Magic, Diseases, Poison, Curse)
There is only a single output if a debuff of some type is applied, renewed, or if the stack number changes. No continous output as default. Use “Continuous output starts after seconds” to have a continous output started if the debuff type wasn’t removed after x seconds.
The default output for Player is the full word (Magic, Disease, Poison, Curse).
The default output for Party is just the first character (M for Magic, D for Disease, P for Poison, C for Curse) and the party members number. Example: D3 means, party member 3 has some disease debuff. There is on option to switch to full words instead of just the first character.
For Party you are always party member 1. Other party members are 2 to 5
I did a lot of test for the debuff / dispell monitor feature, but it is of course difficult to test. Even more for parties. Please test and provide feedback / report errors

# Party monitor
Core > Monitor > Party > Health
This concept again is to lower the clutter and output spam to a level where you would be able to use it to monitor and heal even in raids of 10, 15 or even more members without being overloaded by the audio outputs. At the moment it is just for partys with 5 players. I will extend it to 10 player raids in the next step, if the concept turns out to be usefull.
This party health output style is outputting numbers (1, 2, 3, 4, 5) in different pitch levels for party members.
However, is it not speed up on low health like Audio QS. Instead it is outputting the party members number once on every event (damage or healing). Example: if party member 2 is taking damage (or is healed) it doing a single “2” output.
Each number is recorded in 15 different pitch levels. There is a very, very low pitched “2” and a very high pitched “2” (and 13 pitch levels in between). Very low means very high health. Very high means very low heals.
So, the output for party member 2 starts with a very low “2” at 100% and gets higher and higher every time the party member 2 is taking damage.
That way there is less audio spam, as the addon has not to constantly repeat the unit number, but you are still able to get the current health from the outputs pitch level if something happens.
To conclude: The outputs are not continously, as with Audio QS. Instead they are event based. There is (or can be, depending on your setting) a single output on every event (unit is getting damage or is being healed). If nothing happens, a unit taking damage or heal, there is no output for that unit.
There are several settings to control/restrict the output, to minimize the amount of outputs to what you actually need to know, avoiding clutter from stuff that isn’t important.
Most of those setting are per role (tank, heal, damager). That way are able to set different values per role. Example: Output on every event for tanks, only on +/- 5% health change for healers, and only on +/- 20% heal change for damagers.
The addon is auto detecting the role of each party member. It is using a combination of amount of damage taken in all previous fights and overall max health for each member.
As there is no damage if you just joined a party, there will be no role assigned during the first few fights. If the addon “learns” more, it will start to assign roles to party members.
The auto role assignment may not be 100% accurate at all times. (For example if there boosting groups and players with much higher levels and therefore much more health than the tank. Or of some non-tank party member is taking massive amounts of damage. Or if there just isn’t enough data from fights.) Your can alternatively use the Role assignment option to manually assign fixed roles to the party members.
Additionally to the single party member number output on each event (damage or heal) you can set up a continous output starting at a specific health percentage at a specific rate. Example: You can set up the pitched number output starting from 50% or less health every 3 seconds.
The “Continuous output start at” setting is role specific, and provides an option to set the percent health value to start the continous output from.
The “Continuous output every seconds” settings is for all roles, and just is the amount of seconds between the continuous outputs.
The “Event output limitation” setting again is role specific. It is to limit the amount of events (damage/healing) with outputs. It provides two settings per role:
- “minimum percent health difference since previous event”: This is the minimum percentage of health change since the previous output. Example: if a unit has 100% health, and this is set to 15, then the first output will be at 85%, the second at 70%, and so on.
- “minimum pitch steps difference since previous event”: As mentioned, there are 15 different pitch levels (roughly every 6% health). This is the minimum pitch level change since the previous output. Example: If a unit has 100% health, and this is set to 2, then the first output will be at 88% (2 x 6 = 12), the next at 76%, and so on.
The two event output setting need to be both true to have an output triggered. If percent health is set to 1% and pitch steps is set to 0, there would be an output on every 1% change (percent is >= 1, and step is >= 0). However, if pitch steps is set to 1, then there won’t be any output if the pitch hasn’t been changing by at least 1 step, no matter if the percent health has been changed by 1% or more.
Both settings may sound similar, but they are not. Always consider both values, and what will happen if you are changing them.
The “Prio output” setting is role specific. It controls if outputs for roles are priorized. Usually outputs will happen in the order they are occurring. If the damager is hitted first, and then the tank, the addon will ouput the damagers number and than the tanks number. If you set Prio Output for some role to Yes, then those outputs are always placed at the first position of the output queue.
The “Percent delay for next output in queue” setting is for all roles. It controls how “fast” the addon is outputting numbers if there is more than one output in the queue (for example if all party members are taking aoe damage at the same time). The addon tries to not overlap the outputs. There is a delay of 0.2 seconds after each output before the next number is outputted. That is 100%. If you lower this setting the next number will be outputted early. The outputs can start overlapping at ~80%.
As usual you are always party member 1. The party leader is always party member 2 (except if your are the leader, of course). Therefore it could be a great idea to make the tank the party leader. That way you always have the tank as party member 2.
As stated, the outputs are event based. If nothing happens, there is no output. But sometimes it can be helpful to have a quick overview of the partys health, even if nothing happens. Therefore there is a new Sku key bind for this feature, Trigger monitor party continous output, that is not bound as default. Bind it, to trigger a single full party health output on request at any time.
## UPDATES
Changes for Core > Monitor > Party > Health:
Renamed “Silent on 100 and 0 percent” to “Continous silent on 100 and 0 percent”, as it applies on continous outputs only and not on event outputs.
Added a new setting: Add sound on 100 percent. Default: Yes. Adds a very short pop sound to the number if the party member is at 100 percent health.
Added a new setting: Add Dead on 0 percent. Default: Yes. Adds the word Dead to the number if the party member is at 0 percent health.
A triggered full output (via the “Trigger monitor party continous output” key bind) now ignores the Prio settings and outputs members ordered from 1-5.
Added a new slash command to enable/disable the party health monitor: /sku mon,party,health
Added a new slash command to print the auto-detected roles to chat: /sku mon,party,roles,print
Added a new slash command to reset the auto-detected roles: /sku mon,party,roles,reset


# Auction house
The full auction house feature was updated. The “processing” sound has been changed. An additional sound for “processing completed” has been added.
The general speed has not been changed. That is not possible. Blizzard is throtteling addons on querying the auction house. That throtteling is dynamic. It depends on the number of players on the server, on the auction house workload and more. The same query can take 5 seconds or 25 seconds. That is expected and no error. It is dynamic and depends on the current workload!
The required time for queries also depends on the amount of auctions (and therefore on the server population, as high pop servers will have much more auctions than low pop servers).
The more auctions a query is returning, the longer the query takes. Querying all auctions from “Trade goods” with tens of thousands of auctions swill of course take much more time than querying the “Shields” category with just a few auctions.
To overcome this there are new menus to show, find and filter auctions. Those will speed up the process for most items/queries by just using more specific queries.
The auctions menu still has 3 main menus: Auctions, Bids, and Sales.
Bids (auctions that you have bid on) and Sales (auctions you have posted) are unchanged. The are working as before. The Auctions menu has been changed. It now has 5 entries:
Filter and sort (unchanged):
To filter the queried auctions in the lists below.
Auctions by item:
This menu is to query the auction house for a specific item that you are interested in (faster than querying all items from a category).
It contains all auction house categories and a fixed list of all items of each category.
The items list in each category is NOT what is in the auction house. It is just a fixed list of all items in that category from the items database. You need to go into the submenu of an item to see the actual running auctions for that item.
The first menu entry “all” is listing all auctions from that category (as before).
On selecting an item the addon will output the number of actual auctions for each item in that list. That may take a few seconds.
Auctions by seach string:
this menu is querying the auction house for some search term of your choice. Select “enter search string”, type in the search term, and wait. Go down if the search is completed, to see the returned auctions. Repeat to search for something else.
Auctions from full scan: This menu contains all auction house categories and all auctions in each category from the last full scan (see next bullet point below).
As the data is from a full scan, the menu is extremly fast and there are no queries. You don’t need to wait.
However, as the data is from the last full scan, the auctions in this menu could be quite outdated. That depends on when you did the last full scan. Keep that in mind, if you are using the menu. If you want up to date data, do a full scan first.
If you haven’t done a full scan since login, the menu is empty. In that case, start a full scan first.
Start full scan:
This is starting a full auction house scan. A full scan is getting all auctions at once. Therefore the full scan can take a few seconds or several minutes. That totally depends on the server population, the number of auctions, the workload, etc. If the full scan is running, just wait for it to be completed. Do not do other stuff or try to check auction house categories.
A full scan can be done once once in 15 minutes. If you are trying to do it earlier, it will fail.
Logging out to the character selection screen and back in with the character will reset the 15 minutes timer.
Price data in item tooltips:
The recent item price data is from the last full scan. If you haven’t done a full scan in the current session, then there is no recent price data. The recent item price data is cleared on logout/reload.
The history item price data is from all previous full scans. Every full scan data is added to the history data (up to 500 auctions per item). The history data is saved between game sessions/reloads.

# Special tasks
This feature is guiding you in tasks/quest/scenarios where no coordinates and therefore waypoints and routes available.
An example is one of the very first death knight quests, “Death comes from above”, in the death knight starting area.
The feature automatically detects those scenarios and is starting the correspondant special task. It then is providing instructions via voice. All instructions are added to the chat too, if you need to re-check them.
The feature is telling you how much you need to turn left and right and move forward.
You need to exactly follow the instructions. If the feature says “do not use any other keys except left, right and forward”, then do not use any other keys until the task is completed or canceled. Under no circumstances. The feature will break if you are using other movement keys (like backward, strafe, autorun, etc.).
The feature will output your direction and forward movement every time you are stopping turning/movement.
For the example quest “Death comes from above” in the death knight starting area, the special task will start if you are entering the orb, and getting control over the orb (will take a few seconds, just wait).
The first step will be to turn to 144 degrees. Use left/right to turn exactly (+/- 2 degrees) to turn to 144. DO NOT MOVE. Only turn. On turn steps do not use any other keys than left and right.
If you have hit 114 the feature detects that an moves to step 2. That will be to move forward from 3.4 to 0. 3.4 is the overall time you need to press the forward key in seconds. You can do that in small incremental steps. Press forward very short. The number will decrease. Do that again, and again, until the number is 0. Do not move further than 0. Caution! You need to hit 0 EXACTLY, or the feature will break! Do not move further. No even 0.1 seconds. On move forward steps do not use any other keys than Forward. Not backward, not left/right, not strafe… nothing. just forward.
If you reach 0 the feature will move to step 3 and will provide the relevant instructions on what to do. Step 3 will be a turning step again. Proceede as above. Just complete all steps, and the quest should be done.
Remember: do not use any other keys than the key or keys that are valid for the current step while on a special task. If the step is turning, use turn left/right only. If the step is moving forward, use moving forward only. If you use other keys, the feature will break. You would have to abort the quest and start over.

# Calendar
Ingame calendar under Core > Calendar. At the moment you can read calendar events and react to them. You can’t create own events. I will add that in a later step.
All calendar events are listed under Core > Calendar > Events. Each event has a tooltip with all details. If you can react (sign-up, decline, etc.) on an event then the events submenu has those options.
All calendar data is synced from the server. Therefore it may take a few seconds before details are available. In that case the menu will show “Querying” and there is a sound until the data is synced.
There are options for notifications on new calendar events under Core > Calendar > Options. Notifications are Off by default. The calendar will be checked for new events every 2 minutes.
The Core > Calendar > New events menu has new events only. Events are “New” until you are accessing the event in the calendar menu or logout.
There are some options to filter the shown events under Core > Calendar > Options. As default the calendar is showing Player, Guild and Holiday events.