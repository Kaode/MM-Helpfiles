---
helpfile_number: 2178
title: "BUILD-SETDOOR"
exported: 2025-11-09 08:25:47
---
[2178 ] BUILD-SETDOOR

## NAME

build-setdoor - compact information about the build set door command extension

## DESCRIPTION

 BUILD SET DOOR FLAG <direction> [<door flag name>]
 [Building Point Cost Varies]
 Toggles a door flag on the door in <direction> ON or OFF. Using this command
 without specifying a door flag will list the available door flags, as well
 as the building point cost for each. 
 
 BUILD SET DOOR NAME <direction> <door name>
 [50 Building Points]
 Sets the door name for the door in <direction>. This is the keyword used to
 reference the door.
 BUILD SET DOOR KEY <direction>
 [50 Building Points]
 Toggles the door in <direction>'s key requirement. If ON, you will need
 an active home key (listed on the home's keyring) to unlock/lock the door.
 
 BUILD SET DOOR MATERIAL <direction> [<material name>]
 [Building Point Cost Varies]
 Sets the material on the door in <direction>. Using this command without
 specifying a door material will list the available door materials, as well
 as the building point cost for each.
 BUILD SET DOOR OPENPASSPHRASE <direction> <'passphrase' or 'none'>
 [300 Building Points]
 Sets the passphrase required to unlock the door (if locked) in <direction>.
 If set, the passphrase must be spoken aloud (using the SAY command) in order
 to unlock the door. This will allow you to unlock doors without using a key,
 but if set, a key can still be used. You must enclose a multi-word passphrase
 in quotes.
 Specifying 'none' as the passphrase will clear the door's open passphrase.
 BUILD SET DOOR CLOSEPASSPHRASE <direction> <'passphrase' or 'none'>
 [300 Building Points]
 Sets the passphrase required to lock the door (if unlocked) in <direction>.
 If set, the passphrase must be spoken aloud (using the SAY command) in order
 to lock the door. This will allow you to lock doors without using a key, but
 if set, a key can still be used. You must enclose a multi-word passphrase
 in quotes.
 Specifying 'none' as the passphrase will clear the door's close passphrase.

## See Also

- [[2171 - build]]
- [[2172 - build]]
- [[2173 - build]]
- [[2174 - build]]
- [[2175 - build]]
- [[2176 - build]]
- [[2177 - build]]
- [[2179 - build]]
- [[2180 - build]]
- [[2181 - build]]
- [[2182 - build]]
- [[2315 - build add room direction label]]
 build set room - customize the current room
- [[2316 - build]]
