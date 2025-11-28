---
helpfile_number: 2174
title: "BUILD-ADD"
exported: 2025-11-09 08:25:39
---
[2174 ] BUILD-ADD

## NAME

build-add - compact information about the build add command extension

## DESCRIPTION

 BUILD ADD ROOM <direction> <label>
 [750 Building Points]
 Adds a new room in <direction> with the room label <label>. You cannot
 add a room in a direction if there already is a room in that direction
 - the exit must be free and clear.
 
 BUILD ADD LINK <direction> <label>
 [75 Building Points]
 Creates a link (also called an exit) between the current room and
 the room specified by <label>, in <direction>. A link cannot already exist
 between the two rooms, and rooms cannot link to themselves.
 BUILD ADD DOOR <direction> <name>
 [100 Building Points]
 Creates a door in the exit in the specified <direction>. An exit (link)
 must exist in <direction> in order to create a door.
 
 BUILD ADD KEY <player name>
 [125 Building Points]
 Creates a key that is linked to your home, and will lock/unlock all doors
 in your home. The <player name> can be any valid player name, but it should
 be used to record who you give the key to.

## See Also

- [[2171 - build]]
- [[2172 - build]]
- [[2173 - build]]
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
