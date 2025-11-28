---
helpfile_number: 2173
title: "BUILD-INFO"
exported: 2025-11-09 08:25:37
---
[2173 ] BUILD-INFO

## NAME

build-info - compact information about the build info command extension

## DESCRIPTION

 BUILD INFO
 The BUILD INFO command is used to get information about available lots
 or information about the home you are in, if you are the owner. With no
 argument, BUILD INFO shows basic information about all your homes and
 their locations (if available), and whether or not they can be managed
 using the BUILD command.
 BUILD INFO LOT [<direction>]
 This command shows information about all adjacent, available home lots
 if no direction is specified, or information about the available home
 lot in <direction>, if the direction is specified. This will display
 how many building points the lot or home costs, and if it is for sale.
 
 BUILD INFO ROOMS
 Displays information about all the rooms in the home in which you are
 standing.
 
 BUILD INFO ROOM [<label> or <direction>]
 Displays information about the room in <direction> or matching <label>.
 
 BUILD INFO KEYS
 Displays information about the home keys that have been issued for this
 home, and the registered owner of the keys. The owner listed may not be
 the player who currently possesses the key. Keys listed on this list
 may be disabled using the BUILD DELETE KEY command. There must be at
 least one key listed for the home.

## See Also

- [[2171 - build]]
- [[2172 - build]]
- [[2174 - build]]
- [[2175 - build]]
- [[2176 - build]]
- [[2177 - build]]
- [[2178 - build]]
- [[2179 - build]]
- [[2180 - build]]
- [[2181 - build]]
- [[2182 - build]]
- [[2315 - build add room direction label]]
 build set room - customize the current room
- [[2316 - build]]
