# Table of Contents
- [How do I navigate using waypoints, routes and close routes?](https://github.com/Duugu/Sku/wiki/How-To-Navigation#how-do-i-navigate-using-waypoints-routes-and-close-routes)
- [How do I navigate to my corpse on death?](https://github.com/Duugu/Sku/wiki/How-To-Navigation#how-do-i-navigate-to-my-corpse-on-death)

# How do I navigate using waypoints, routes and close routes?
There are basically three options to navigate to destinations: routes, close routes, and waypoints.

## Waypoints
Waypoints (SHIFT + F9 or Navigation > Waypoints > Select) are just single locations. Every creature, NPC, object, etc. in the game has a waypoint with coordinates assigned to it. If you select a waypoint, a beacon will lead you in a straight line to that position. That can work, but in most cases it won't, because there are obstacles in your way and you get stuck. Buildings, fences, trees, walls and millions of other structures. You even could be in the middle of a cave, and your destination waypoint is outside of that cave. You obviously can't move in a straight line to the destination waypoint in such scenarios.

## Routes
For such scenarios there are routes. Routes are paths over multiple linked waypoints. There is a very, very large network of such linked waypoints, that virtually links almost every waypoint with all other waypoints. Those routes (paths via many linked waypoints) are pre-built by sighted players with blind navigation in mind. That means they are always safe to follow. If you're using a route to your target destination, the addon leads you via those linked waypoints to that destination. There won't be any obstacles if you follow a route. The route will safely lead you around everything where you could get stuck.

There are different ways to start a route. Via the questlog. Or via Navigation > Follow route > Destinations by distance (SHIFT + F10). Let's assume you're using Navigation > Follow route > Destinations by distance to get a route to a specific destination.

Navigation > Follow route > Destinations by distance first shows an entry point. That usually is the closest waypoint to your current position that is linked to the routes network (not all waypoints are linked to the network). The menu entry could be something like x meters, auto or x meters. It doesn't really matter, because that's just the entry point where your route will start. Go right, and the addon shows a list of all destinations (sorted by distance) that could be reached via the network of linked waypoints from that entry point. Find your destination in that list. Type the name of your target or a part of that name, to have the list filtered, if you can't find it. Then choose the destination and press enter to start following a route to that destination.

Doing that via the quest log basically is the same. Just choose a quest start, quest target, or quest end first. You will find the same thing there (an entry point and in its submenu the destinations that can be reached from there).

Then the addon calculates a safe route over two or many linked waypoints to that destination. There won't be any obstacles, you won't be stuck in a cave, or whatever. Just follow the route from one waypoint to the next.

## Close routes
The third option is close routes. As stated, not all waypoints are connected to the routes network. So, there are waypoints you can't directly get to via routes. An example for that is Quick Waypoint 4. If you die, Quick Waypoint 4 is automatically set to the position of your corpse. It obviously won't be pre-linked to the network. That is what close routes are good for. A close route leads you via the routes network as close as possible to the unlinked destination waypoint. Then, in a last step, it leads you from there to the actual destination waypoint in a straight line. That means, it's like a route (safe to follow, no obstacles) except the very last step (one waypoint to your destination left). That last step is just like following a waypoint. There could be obstacles if you're unlucky. However, in most cases it does the trick.

## Conclusion
Always try to use a route first. If there isn't any route to your destination, try to use a close route. If that doesn't work, OR if you are quite sure that there are no obstacles, try to use a waypoint.

# How do I navigate to my corpse on death?
If you're dying, and you will die a lot :D, you first need to release your spirit. The audio menu will open with a dialog to do that. (Text: 6 Minutes until release, go down to release spirit, go right to left click, press enter).

You then will be teleported to the next graveyard as a ghost and have two options: you can get back to your corpse to resurrect there, or you can talk to a spirit healer at the graveyard, to be resurrected right there.

## 1. Get back to your corpse
You usually will try to get back to your corpse as a ghost. For that the addon automatically sets a waypoint named Quick waypoint 4 to the position of your corpse. You need to navigate to that waypoint. It is selected as default, and you already should hear the beacon. Do not try to follow that beacon, because it is a beacon directly to that waypoint (read How to navigate using waypoints, routes and close routes first if you have no idea what that means). You most probably will get stuck before you're reaching it.

Use a close route to Quick Waypoint 4 instead. Press SHIFT + F9 to open the waypoint selection menu. Find Quick waypoint 4 in that list (filter with quick). Move right. Do NOT select Select, because that would start a navigation directly to that waypoint, which most probably won't work. Move down to Close routes instead. There move right twice to get a list of all routes that will lead you close to your corpse (Quick waypoint 4). Usually the first one is the best. Select that to start the navigation via that route to your corpse.

Follow the route to your corpse. If you are getting at least 35 meters close to your corpse, the game will show a popup to resurrect. The audio menu opens, go down to Accept, and right to Left click. Then press enter, and you are resurrected.

## 2. Resurrect at the graveyard
If you die at a place with many mobs around, resurrecting at your corpse may be quite challenging or even impossible. You probably will instantly be attacked by all mobs nearby and get killed again. Or you probably died at a place where you just can't navigate back to your corpse.

In such cases you can resurrect at the graveyard. However, that has some drawbacks: All of your items (even those in your bags) will take some damage (20%). That raises your repair costs. And, starting from level 11, you will get a 10 minute debuff on resurrecting at a graveyard. That debuff lowers all of your stats to a point where you basically can't fight anymore, and need to wait 10 minutes until you lose that debuff.

There is an npc named spirit healer at each graveyard. Just target that npc (/tar spirit) and press g to interact. The audio menu opens, showing a dialog. Go right, down, right, down, right, down to Return me to life. Go right to Left click and press ENTER to use that. The game warns you twice that there are drawbacks. Go down to Accept and right to Left click, to confirm that. Do that again to confirm the second warning, and you are resurrected.