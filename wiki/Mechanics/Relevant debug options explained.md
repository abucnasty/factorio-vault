---
draft: true
---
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

## Show-entity-time-usage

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
