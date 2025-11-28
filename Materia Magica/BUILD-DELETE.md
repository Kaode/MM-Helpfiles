---
helpfile_number: 2175
title: "BUILD-DELETE"
exported: 2025-11-09 08:25:41
---
[2175 ] BUILD-DELETE

## NAME

build-delete - compact information about the build delete command extension

## DESCRIPTION

 BUILD DELETE DOOR <direction>
 [25 Building Points]
 Deletes the door in <direction>, if one exists.
 
 BUILD DELETE LINK <direction>
 [35 Building Points]
 Deletes the link between rooms in <direction>, if one exists. Any
 orphaned home visitors will be returned to the home's RECALL room.
 
 BUILD DELETE ROOM <direction>
 [75 Building Points]
 Deletes the room in <direction>. Please note that ANY ITEMS in the room
 will be moved to the RECALL ROOM for the home. Any orphaned home visitors
 will be returned to the RECALL room. The entry room to the home may not
 be deleted, nor may the current room set as the RECALL room.
 BUILD DELETE KEY <#>
 [50 Building Points]
 Deletes the key specified by <#> (The number is obtained via HOME INFO
 KEYS). Once deleted from the home's key ring, it will not work to
 lock/unlock any rooms within the home.

## See Also

- [[2171 - build]]
- [[2172 - build]]
- [[2173 - build]]
- [[2174 - build]]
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
