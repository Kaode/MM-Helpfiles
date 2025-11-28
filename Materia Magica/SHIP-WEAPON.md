---
helpfile_number: 2207
title: "SHIP-WEAPON"
exported: 2025-11-09 08:26:45
last_updated: "Tue Nov  7 17:27:18 2023"
---
[2207 ] SHIP-WEAPON
Last Updated [Tue Nov  7 17:27:18 2023]

## NAME

ship-weapon - compact information about the ship weapon command extension

## DESCRIPTION

SHIP WEAPON
 Displays a list of currently installed weapons banks, the ammunition they
 use, range, potential damage, accuracy percentage, the time it takes to
 reload between shots, the current time remaining to reload, and highlights
 depleted ammunition resources in red lettering.
 
 By default, ships do not come with weapons installed. They must be
 purchased at a shipwright. Some shipwrights carry different weapons than
 others, depending on availability. Weapons available to ships include
 cannon, ballistae (ship-sized crossbows), fire launchers, and harpoons.
 Weapons take specific types of resources to fire. These resources must be
 in the ships' holds. The most common resource is black powder, but other
 ship weapon-related resources include cannon balls, ballista bolts, and
 sulfur mix.
 Harpoons, when fired and successfully landed, can have a grappling effect
 on the target ship, keeping it from moving at all or moving away quickly
 while the harpoon stands fast within the hull.
 When a ship is hit with a successful fire launcher volley, the ship may
 catch fire. Each round the ship is on fire, additional damage to the ship
 may result.
                 
SHIP WEAPON PRIORITY <weapon bank name> <priority>
 As it is only possible to fire one weapon bank at a time, it is useful to
 designate a "firing order". This command sets the priority of a specific
 weapon bank to a number from 0 to 10.  Higher priority weapon banks will be
 selected for firing first when the SHIP FIRE command is issued without
 specifying a weapon bank. A priority of 0 means that this weapon will never
 be automatically chosen.
 
SHIP WEAPON UNINSTALL <weapon bank name>
 A weapon bank can be uninstalled from the ship by using the SHIP WEAPON
 <weapon bank name> uninstall command. Uninstalling a weapon removes it
 permanently from the ship.

## See Also

- [[2197 - ship]]
- [[2198 - ship]]
- [[2199 - ship]]
- [[2200 - ship]]
- [[2201 - ship]]
- [[2202 - ship]]
- [[2203 - ship]]
- [[2204 - ship]]
- [[2205 - ship]]
- [[2206 - ship]]
- [[2208 - ship]]
- [[2209 - ship]]
- [[2210 - ship]]
- [[2211 - ship]]
- [[2212 - ship]]
- [[2422 - ship]]
- [[2457 - ship]]
