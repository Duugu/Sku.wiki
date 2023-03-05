First, use a waypoint to that object (there are waypoints to all objects in the game) to navigate to its position.

Then you are using scan and interact with mouseover for interacting with objects in the game world, fishing, finding corpses and more.

Scanning is automatically turning your camera around you (and thus the mouse pointer) very fast.

While doing that it is constantly checking if the mouse pointer is getting over an object.

If that is the case it instantly stops turning, and thus your mouse pointer will be on the object.

With the mouse pointing on the object you then can press the new shortcut Shift + G (interact with mouse over) to right click on that object.

Shift + G is working like the shortcut G (interact with target), except it is interacting with the object under your mouse, instead of your current target.

Your character will either directly use the object (if you are in use range), or move to the object and use it then.

The scan stops on the first found object (see below for what objects the different scans are looking for).

You then can either press SHIFT + G to interact with that object, or using SHIFT + L to continue the scan to find another object of that type.

A running scan will be instantly stopped if you do start moving.

The different scans:

There are 8 different scans available. They have different ranges and accuracies and they are scanning for different objects. You will find details on them below this list.

Scan 1: SHIFT + U, 360 10 fast, herbs, mining nodes

Scan 2: SHIFT + I, 100 Front, fishing bobber

Scan 3: SHIFT + O, 360 10 fast, usable objects

Scan 4: SHIFT + P, 360 10 fast, lootable corpse, skinnable corpse

Scan 5: CONTROL + SHIFT + U, 360 30 fast, herb, mining nodes

Scan 6: CONTROL + SHIFT + O, 360 30 fast, usable objects

Scan 7: CONTROL + SHIFT + P, 360 30 fast, lootable corpse, skinnable corpse

Scan 8: CONTROL + SHIFT + I, 360 30 accurate, any

Details on the scans:

Each scan (1-8) consists of a specific scan type and a list of objects it is scanning for.

You can assign or adjust any combination of scan type and object(s) to each of those 8 scans. To do that go to Core > Scan settings and to the specific scan (1-8).

There are 5 different scan types to choose from. They differ in scan range, accuracy and speed.

Scan type 1: 100 front - 100 degrees in front of you, 5-45 meters range, takes up to 22 seconds. Used for fishing.

Scan type 2: 360 10, fast - 360 degrees around you, 0-10 meters, takes up to 10 seconds. Used for usual quick scanning of objects near you.

Scan type 3: 360 30, fast - 360 degrees around you, 3-30 meters, takes up to 15 seconds. Used for usual quick scanning of objects in up to 30 meters range.

Scan type 4: 360 10, accurate - 360 degrees degrees around you, 0-10 meters, takes up to 15 seconds. The more accurate version of scan type 2, if you can’t find an object with scan 2.

Scan type 5: 360 30, accurate - 360 degrees degrees around you, 3-30 meters, takes up 28 seconds. The more accurate version of scan type 3, if you can’t find an object with scan 3.

And there are 12 different object types you can choose to scan for:

corpse lootable: any corpse that is lootable

corpse skinnable: any corpse that is skinnable

corpse not lootable: any corpse that is NOT lootable

any creature: any creature (mob, npc, player, etc.)

quest object: any object in the game world that is required for any of your current quests

herb: any herb for herbalism (only herbs are considered that are set to On under Core > Options > Resource scanning > Herbs)

vein: any mining node (only mining nodes are considered that are set to On under Core > Options > Resource scanning > Mining nodes)

bobber: the fishing bobber

usable object: any object that is usable/clickable (for example a mailbox)

any object: any object in the game world

target creature: the creature your are currently targeting (mob, npc, player, etc.)

any: any object in the game world

Just go to Core > Scan settings and to the scan (1-8) you would like to configure/adjust. Then select a new scan type and/or add/remove object categories, to adjust that scan.

Helpful information on scanning:

Some “objects” don’t count as objects. Examples are mage portals, meeting stones, dungeon portals. To find them, use a scan that is scanning for “any”. (default: scan 8, Control + Shift + I)

Scanning is turning the camera. That is working perfect on flat terrain. It can be problematic if there slopes, in buildings, etc. If a fast scan isn’t detecting an object, just try an accurate scan.

It can also be difficult if objects are covered by other objects (like mobs or players). Or if there are several objects at the same place (like 2 or 3 corpses almost at the same position).

Small objects can be easily overlooked by fast scans. Set up scans to use an “accurate” scan type (4 or 5) to find those objects.

Scanning can fail in some cases. Then the camera is turning slightly to far. If you do a scan, and there is an object, but nothing happens with Shift + G, just retry the scan.

Scanning is finding a mob or object at the position where it is right now. If a mob is moving, then it naturally will move away from the mouse cursor if you don’t press Shift + G as fast as possible on finding it.

If you are continuing a scan, then only the first object of each type will be found, as the addon can’t differentiate between more objects of the same type. This only applies to objects. Not to corpses, mobs, etc.

If you would like to choose a new key binding for a specific scan, go to Core > Sku key binds > Bind key and filter for “scan”.

To change the sound on scanning go to Core > Options > Scan Background Sound

If you aren't successful with scanning, there most probably is no item to collect. The waypoints for those items are not showing the items. Those waypoints are just spawn points. That means, there COULD be an item at that point. But it might not be there. If someone else collected that item at that waypoint before you, then it may take a while until the items respawn. In those cases just open the audio menu and navigate to another waypoint for that object. Most objects do have many spawn points.