---
helpfile_number: 2201
title: "SHIP-SAILING"
exported: 2025-11-09 08:26:33
last_updated: "Tue Nov  7 17:27:20 2023"
---
[2201 ] SHIP-SAILING
Last Updated [Tue Nov  7 17:27:20 2023]

## NAME

ship-sailing - compact information about sailing your ship

## DESCRIPTION

SHIP DIRECTION <direction name>
 Changes the direction (heading) of the ship. If the ship is medium-sized or
 larger, the ship cannot be going faster than speed SLOW when you wish to change
 heading, or it stands a chance of capsizing. Ships smaller than medium
 may change direction at speeds of HALF or less without running the risk of
 capsizing.
SHIP DIRECTION
 Cancels the ship's heading.  Ships may only do this if they are travelling at
 SLOW speed.  This command will allow ships using steam engines to idle in place
 by consuming fuel.  Ships under sail with no heading will begin to drift and
 can be pushed by both wind and currents.
SHIP SPEED <speed>
 Changes the speed of the ship. The speed of a sailing vessel is directly
 dependent on the wind direction - for example, if you are sailing directly
 against the wind, the ship will move very slowly. There is an upgrade
 available for most sail-powered ships that reduces the drag of the wind
 when you are sailing against it.
 Ships powered by steam and magic engines do not use sails so the wind
 direction doesn't impact them.
 Acceptable speeds are:
                        stop, slow, half, full, flank
 *More information about ship engines can be found in [2202] SHIP-SETUP help entry.
SHIP PLANK <victim name>
 Forces an undesirable off your ship. Splash!
SHIP ANCHOR
 Drops or raises the ship's anchor. Lowering the anchor will keep the ship
 from drifting in whatever direction the current is moving. In order to use
 some of the ship commands, you must be anchored at a dock with a
 shipwright. The ship may not be able to anchor in deep water.
CONTEXTUAL-DIRECTIONS AND SAILING
 When the SETting CONTEXTUAL-DIRECTIONS is enabled, if an Adventurer is capable of
 piloting a ship, inputting a direction on an anchored ship will raise a ship's 
 anchor, change the ship's heading to match the input direction, and accelerate
 SLOWly in that direction.
 
 Inputting the same direction again while the ship is moving will cause the ship to
 accelerate by one magnitude of speed (ex. from SLOW to HALF or from FULL to FLANK).
 Inputting a different direction from the ship's current heading will cause the 
 ship to reduce speed if necessary and change the ship's heading to the indicated
 direction.
 Using UP or DOWN while sailing a ship will set the ship's speed to STOP and remove
 the ship's heading.  Ships using engines will begin to idle, using their fuel to
 remain stationary.  Ships with no fuel or sails will begin to drift and are able
 to be pushed by wind and currents.

## See Also

- [[2197 - ship]]
- [[2198 - ship]]
- [[2199 - ship]]
- [[2200 - ship]]
- [[2202 - ship]]
- [[2203 - ship]]
- [[2204 - ship]]
- [[2205 - ship]]
- [[2206 - ship]]
- [[2207 - ship]]
- [[2208 - ship]]
- [[2209 - ship]]
- [[2210 - ship]]
- [[2211 - ship]]
- [[2212 - ship]]
- [[2422 - ship]]
- [[2457 - ship]]
