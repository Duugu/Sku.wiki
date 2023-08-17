# Table of Contents
- [How do I navigate using waypoints, routes and close routes?](https://github.com/Duugu/Sku/wiki/How-To-Navigation#how-do-i-navigate-using-waypoints-routes-and-close-routes)
- [How do I navigate to my corpse on death?](https://github.com/Duugu/Sku/wiki/How-To-Navigation#how-do-i-navigate-to-my-corpse-on-death)
- [How to ride the deeprun tram?](https://github.com/Duugu/Sku/wiki/How-To-Navigation#how-to-use-the-deeprun-tram)
- [How to ride the elevator in Thunder Bluff](https://github.com/Duugu/Sku/wiki/How-To-Navigation#How-to-ride-the-elevator-in-Thunder-Bluff)
- [What are the different beacon types and what does near and far mean?](https://github.com/Duugu/Sku/wiki/How-To-Navigation#What-are-the-different-beacon-types-and-what-does-near-and-far-mean)



# How do I navigate using waypoints, routes and close routes?
There are basically three options to navigate to destinations: routes, close routes, and waypoints.

## Waypoints
Waypoints (SHIFT + F9 or Navigation > Waypoints > Select) are just single locations. Every creature, NPC, object, etc. in the game has a waypoint with coordinates assigned to it. If you select a waypoint, a beacon will lead you in a straight line to that position. That can work, but in most cases it won't, because there are obstacles in your way and you get stuck. Buildings, fences, trees, walls and millions of other structures. You even could be in the middle of a cave, and your destination waypoint is outside of that cave. You obviously can't move in a straight line to the destination waypoint in such scenarios.

## Routes
For such scenarios there are routes. Routes are paths over multiple linked waypoints. There is a very, very large network of such linked waypoints, that virtually links almost every waypoint with all other waypoints. Those routes (paths via many linked waypoints) are pre-built by sighted players with blind navigation in mind. That means they are always safe to follow. If you're using a route to your target destination, the addon leads you via those linked waypoints to that destination. There won't be any obstacles if you follow a route. The route will safely lead you around everything where you could get stuck.

There are different ways to start a route. Via the questlog. Or via Navigation > Follow route > Destinations by distance (SHIFT + F10). Let's assume you're using Navigation > Follow route > Destinations by distance to get a route to a specific destination.

Navigation > Follow route > Destinations by distance first shows an entry point. That usually is the closest waypoint to your current position that is linked to the routes network (not all waypoints are linked to the network). The menu entry could be something like x meters, auto or x meters. Ignore the entry point for now (more below). Go right, and the addon shows a list of all destinations (sorted by distance) that could be reached via the network of linked waypoints from that entry point. Find your destination in that list. Type the name of your target or a part of that name, to have the list filtered, if you can't find it. Then choose the destination and press enter to start following a route to that destination.

Doing that via the quest log basically is the same. Just choose a quest start, quest target, or quest end first. You will find the same thing there (an entry point and in its submenu the destinations that can be reached from there).

Then the addon calculates a safe route over two or many linked waypoints to that destination. There won't be any obstacles, you won't be stuck in a cave, or whatever. Just follow the route from one waypoint to the next.

## Close routes
The third option is close routes. As stated, not all waypoints are connected to the routes network. So, there are waypoints you can't directly get to via routes. An example for that is Quick Waypoint 4. If you die, Quick Waypoint 4 is automatically set to the position of your corpse. It obviously won't be pre-linked to the network. That is what close routes are good for. A close route leads you via the routes network as close as possible to the unlinked destination waypoint. Then, in a last step, it leads you from there to the actual destination waypoint in a straight line. That means, it's like a route (safe to follow, no obstacles) except the very last step (one waypoint to your destination left). That last step is just like following a waypoint. There could be obstacles if you're unlucky. However, in most cases it does the trick.


## Entry points: the most important thing for route navigation
So, Shift F9 is providing a list of waypoints that you could navigate to. In a straight line from your current position to the destination waypoint. If you are not on a flat surface, without any obstacles between you and the destination waypoint, then that won’t work. Either because there are obstacles like fences, trees, buildings and walls, or because your target waypoint it on top of a high bridge and you below the bridge in the water.

That means, you need to take a route. A route is leading you along predefined paths over linked waypoints to your destination. Those predefined paths over linked waypoints are what we call routes. Routes are always free of obstacles, as the person who has linked the waypoints did that with blind navigation in mind. Waypoints are only linked to other waypoints, if there are no obstacles between them.

All the links between waypoints (we have more than 50,000 of those links) are building a network. Even if a waypoint you would like to navigate to isn’t linked to something nearby your current position you can reach that. You just take some other linked (!) waypoint nearby your position, get to that waypoint, and then you are navigating over many linked waypoints in between your starting waypoint and the destination waypoint.

The only thing you need for that is a linked waypoint nearby your current position, your entry point to the network. The closer to your position, the better, as you need to get to that entry point without any help.

If you press Shift F10, then you start a new route via the network of linked waypoints. Press Shift F10 and immediately hold on! Don’t instantly go to the next submenu. 
Check what the menu first shows on Shift F10. It is a list with just one waypoint. That is your entry point to the routes network. Your entry point always is the closest waypoint to your current position that is linked to the routes network. From there you can reach every other waypoint in the network via one or many of those safe links.

That means, on Shift F10, don’t go instantly right. First mind what the shown entry point is. And if that entry point even is appropriate!

Let’s assume you are swimming in the water way below of the bridge to the city gates of Stormwind. You press shift f10, and the menu is showing a Stormwind City Guard as your closest entry point (the closed connected waypoint to your current position). Then that means, you could start a nice little route from that entry point, IF (and only IF!) you could get to that Guard. Because the guard is the entry point. The safe routes navigation starts from there. The way TO that Guard (the entry point) isn’t safe or free of obstacles. Your need to get to that Guard without any help!

Now let’s consider if a Stormwind City Guard is supposed to swim in the water deep below the bridge to the Stormwind city gate. I am not an expert, but I guess he is not. That guard most probably is ON TOP of the bridge. You are not. Your are below the bridge in the water. 

So, would that guard make a good entry point to the routes network, to navigate from there via safe routes? Of course not. How should you get to the guard? That is your entry point. You would have to move to it, to start the route navigation. It’s somewhere on top of the bridge. Above you. You would have to move to the end of the bridge, over the bridge, and to the guard. And all that without support. Because the safe routes are starting from the entry point. Not from your current position.

What you need to do is, you first of all need to check the entry point on Shift F10. Is that entry point reachable? Is it on your current level if you are in a building? Is it on top of the mountain and you are in a cave deep in that mountain? Or is it in the cave? Is it at the water level, if you are swimming? Or could it be on top of the bridge that is crossing the waters?

One way to do that is, to just tab target around to find NPCs or mobs. If you can target it with tab, then it most probably is on your level, in the cave, in the room you are currently in or near you in the water and not on top of the bridge above you. And then it could serve as an entry point for a route, as you would be able to get to that entry point to start the safe route navigation from there.

If your current entry point on Shift F10 isn’t applicable (because it is the guard on the bridge above you) then find a more appropriate waypoint. Get to that waypoint (via Shift F9, the navigation to a waypoint). Then, at the position of that waypoint try Shift F10 again. Has the entry point changed to that waypoint? Nice, take a route from there. The shown entry point on Shift F10 still is inappropriate (for example another guard)? Try to find another mob or npc in your area. Get there, try Shift f10 again.
Do that until you found an entry point that is on your current level. Then take a route from there.

One more tipp on entry points: Many points are just named "Auto". Those points don't serve well as entry points, as you can't decide by their name if they are appropiate. Try to find a waypoint with a name, to get an idea if it is an appropiate entry point.

And, that all is only required if you are in an area where entry points could be inappropiate. Like a building with several floors. Or a cave, where other waypoints could be above the cave on the surface. 

If you are  in the middle of nowhere, with nothing above or below your, then in most cases any close linked waypoint can serve as an appropiate waypoint to start a route navigation. 

## Conclusion
Always try to use a route first. Always, always, really always mind the entry point of your route! If there isn't any route to your destination, try to use a close route. If that doesn't work, OR if you are quite sure that there are no obstacles, try to use a waypoint.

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

# How to use the deeprun tram
If you are in Stormwind and want to get to Ironforge, just replace the names in the instructions below.
1. In Ironforge take a route to "passage from tinker town ironforge to deep tram"
2. At the destination move forward into a portal. you will hear the music change or even stop on going through that.
Don't move once the game has loaded the new zone. 
3. Press shift f10. You should be at "0 meter passage deeprun tram to ironforge". Go right and select "pier deeprun tram to stormwind city".
4. Carefully navigate to the destination waypoint of that route. Turn exactly to the beacon. Don't overrun the waypoints! As precisely as possible.
5. At the "pier deeprun tram to stormwind city" waypoint don't move or turn anymore! Press shift f10 again. Select "on the deep tram in ironforge" as the destination and start a route. But don't move now! Stand still!! 🙂
6. Stay at your current position, with the running route navigation, and wait for the tram to arrive. You will hear a "clash/clonk" sound if the tram arrives. Then follow the beacon into the tram. You will have ~10 seconds for that, until the tram departs again. Be fast but still as precise as possible! Don't move or turn anymore if you are the destination waypoint!
7. Wait for the tram to depart. You will hear a "swooosh" sound if the tram departs. You are now on the tram and on your way to stormwind. 
8. While on the tram, open the Shift + F9 waypoint list (not the shift + f10 routes, the waypoints!). Then look for the waypoint named "pier stormwind" and select that one. On arriving in in Stormwind you will hear that "clash/clonk" sound again. 
9. The selected "pier stormwind" waypoint will be a few meters away. Get to that waypoint, to leave the tram. You have ~10 seconds.
10. Then just press shift f10, and select "entry and exit deeprun tram to stormwind city" as the destination. Get to that destination. 
11. Move a few meters forward from there, to get though the portal to stormwind, and you are there. 

# How to ride the elevator in Thunder Bluff
Video tutorial: https://youtu.be/UEkgrypKvR4

# What are the different beacon types and what does "near" and "far" mean?
First of all, there are two different beacon types with different sounds and fixed "reach" distances. "Small" beacons have that heartbeat sound. You need to get 1 meter close to the beacon to have it considered as "reached" and the next beacon starting. "Big" beacons have a gong sound. With those beacons you need to get 10 meters close to the beacon to "reach" it. The big beacons are used very rarely. You easily could play hours without ever getting a "big" beacon. But you for sure will realize the different beacon sound if it happens. You can't change anything on behaviour. This is just fyi.

And there is that feature that sometimes is saying "near" and "far" if you are following a route. That applies only on small beacons. The standard ones with the heartbeat sound. This feature is automatically evaluating the current route and decides if you need navigate carefully, or not. If it is realizing that you don't need to navigate very carefully, then it is auto-changing the "reached distance" for standard/heartbeat beacons from 1 meter to 4 meters. In that case it is saying "far". If the feature is realizing that you are in a difficult area, and need to hit the beacons very precisely to have the current route working, the it is auto-changing the beacons "reached distance" to 1 meter and is saying "near". So, "near" means, from now on you need to get 1 meter close to the beacons to have them considered as reached, and "far" means you only need to get to 4 meters.
This feature can be manually toggled with control + shift + Q. To "always far", "always near" and "auto".