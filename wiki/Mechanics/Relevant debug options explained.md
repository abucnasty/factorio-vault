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



Transport line + gaps

Debug infos

active state

pollution values

expansion candidates

UPS breakdowns: what is in what category, special cases
