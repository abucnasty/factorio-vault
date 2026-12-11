# Debug options

Factorio features debug options that allow the player to observe directly how many aspects of the game work in their current base.

The default key to open the debug view configuration menu is "F4". The menu has two tabs: "Always" and "Debug". Anything checked in the "Always" tab will always be shown to you. Anything check in the "Debug" Tab will be shown to you if you press "F5" ([Factorio Wiki](https://wiki.factorio.com/Debug_mode)).

# Settings relevant for UPS/megabasing

Some of the settings in the debug view are very helpful while building a large base or for UPS optimisation.

## Show-wakeup-lists

Inserters are one of the main consumers for UPS is any base. The inserters are mostly controlled via "wakeup-lists" ([How inserters sleep and wake](https://abucnasty.dev/wiki/how-inserters-sleep-and-wake)). The option "show-wakeup-lists" shows you the state of the wakeup-lists the inserter currently is subscribed to. Each line represents a wakeup-list subscription. The lines come in three colors:

- Green (looking upstream, i.e., the inserter takes an item from this source)
- Yellow (looking downstream, i.e., the inserters will drop an item in this direction)
- Blue (special, e.g., turrets)

Every time the inserter gets an updated through one of the wakeup-lists it is subscribed to, the line "flickers". This flickering, representing updates from wakeup-lists, is the part the costs UPS. So if you want to check how your clocking is working out or if clocking is worth it, your goal is to reduce the flickering of the wakeup-list lines. Stable lines without flickering do not cost UPS.

## Show-time-usage

The summary of what in your base is actually costing UPS. This is the main menu you use to determine how to optimise your base.

Please be aware that the game code to obtain this data is not perfect and only a (pretty good) approximation of what is happening.

The numbers are to be read as: average / minimum / maximum.

The breakdown of the update time in the various categories (the most relevant ones are explained below) is not complete. There is some overhead that is part of the total sum of the update time but not part of any of the breakdown categories. But it appears that almost everything that can be influenced by the player has its own breakdown.

- Control behaviors: The updates within your circuit networks, e.g., clocks running or activation of entities.
- Transport lines: Belts, splitters etc. Long belts are very cheap. The UPS cost for transport lines is mostly determined by the amount of line breaks (e.g., splitters or different belts connecting) as well as how many inserters are taking from belts.
- Electric+heat+fluit+circuit: Only the highest of those metrics is the bottleneck for UPS, basically always the electric network. If the electric network is not the most expensive in this category, you really need to optimise your fluid or heat networks.
- Entity update: The sum of everything in "show-entity-usage"
- Space platform: basically the asteroid chunks (i.e., the stuff that is left after you shot down the asteroids) all around the platform and the collision of those chunks with the space platform.
- Logistic/construction manager: bots
- Chart update: The map that is actively revealed by the player, either by the player, by spidertrons, by roboports or by radar.

It appears that some part of the robotics network activity is in the "other" category that has no breakdown category.

## Show-entity-time-usage

The breakdown of the time usage of all entities, i.e., all the stuff placed by the player except for pipes, belts, wires and electricity. Most of it is self-explanatory, hence,in the following only some stuff is highlighted.

Compared to show-time-usage, there are now four numbers instead of three: average / minimum / maximum, **currently active entities**

- Furnaces: This includes recyclers. A "furnace" basically is a machine where the recipe is determined by the input.
- Assembling machine: Basically any production machine that is not a furnace, e.g., assemblers, foundries, emps, cryo plants, refineries, chemplants, biochambers, biter spawners
- Labs and agriculture towers have their own category
- Projectile: Anything that starts with a projectile, .e.g, a rocket or a railgun shell being shot. This includes that asteroids are hit, destroyed and the remains of the asteroid have new trajectories that are also calculated
- Asteroid: Calculation of the asteroids (asteroid chunks are included in "Space platform" in show-time-usage)
- Beam: Lasers
- Reactor: Nuclear reactors and heating towers
- Roboport: Only the roboports. Construction and logistic bots are in "Logistic/construction manager" in show-time-usage.
- Radar: Only the radar, the scanning/reveal activity is in "Chart update" in show-time-usage.

## Show-active-state

Shows if entities are currently active or not. An entity with a red circle on it is not active. Deactivated entities do not cost UPS. This option can also help to identify errors in large builds as it helps identify buildings that are not working.

## Show-transport-lines

Belts carry transport lines. Each side of a belt is a separate transport line and they function independently of each other. I.e., for performance purposes, it doesn't matter if you use one belt for two transport lines or only one side each of two belts.

A blue line indicates a running transport line, a white line is a stationary transport line.

## Show-transport-line-gaps

Shows gaps in transport line. Very helpful to identify if a belt lane is full or has gaps.

## Show-debug-infos-in-tooltips

Very helpful option for additional information if you hover over entities. Especially, it shows the overload multiplier of buildings (relevant for clocking) but also other information, like the greyness stage of trees ([Tree farms](https://abucnasty.dev/wiki/agriculture-tower-planting-pattern-and-clocking)) or the amount of chunks active around your space platform.

## Show-pollution-values

Shows the value of the pollution in each chunk. Can be helpful to determine where more tree farms are required as the games indicator of "full bright red" is already active at a value of 150. In a megabase due to the pollution from biolabs, you can easily reach five-digit-values per chunk.

## Show-trees-on-chunk-count

Shows the count of living trees in a chunk (no dead trees). Can be helpful to see how effective your tree farms are - optimally, a tree farm has very few alive trees and all trees die before the next planting cycle.

## Show-enemy-expansion-candidate-chunks

Shows all chunks where biters could expand to. This is very helpful to verify if you cleared all biters of your map. If there are no more expansion-candidate-chunks displayed on your map, no more enemies will appear.

## Show-tile-grid

Shows the tile grid of the game. Small black lines separate tiles. The thicker black lines separate chunks. A chunk is the base grid which many of the game mechanics are based on. E.g., for common radar with a continuous radar coverage of 3 that means that the three chunks around the chunk the radar is built in are revealed. It doesn't matter where in a chunk the radar is built.

## Show-selected-asteroid-collector-tracking

If you hover over an asteroid collector, you can see what the asteroid collector is tracking. Can help in determining how and where promethium chunks are missed. An asteroid collector filtered for promethium will only track promethium chunks -> as a result, this option is indirectly highlighting promethium chunks.
