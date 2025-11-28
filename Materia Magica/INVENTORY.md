---
helpfile_number: 1107
title: "INVENTORY"
exported: 2025-11-09 06:40:42
---
[1107 ] INVENTORY

## NAME

inventory - lists the items you are currently holding

## SYNOPSIS

 inventory
 inventory <keyword>
 inventory reorder <keyword>
 inventory search [<item name>]
 inventory search expired
 inventory search for affects <name of spell>
 inventory search for scrolls <name of spell>
 inventory search for spellbooks <name of spell>
 inventory search for affects <name of spell>
 inventory search for levels <level to search within 5 of>
 inventory search for weapons <name of weapon type>
 inventory search for wear <name of wear slot>
 inventory search for bindings

## DESCRIPTION

 This command lists the items that you are currently carrying as well
 as the total number and weight of all the items, and your overall carrying
 capacity. It does not show you items that you are wearing on your body
 - for a list of those items and where they are worn, you must use the
 EQUIPMENT command.
 INVENTORY <keyword> - allows you to only view items in your carried
 inventory that match the specified keyword. This search does not
 accept wildcard arguments.
 INVENTORY reorder <keyword> - moves the specified item to the top of
 your inventory list.
 INVENTORY search <keyword> - allows you to search all your carried
 items, their contents, and the contents of your rented lockers
 at once. This search does not accept wildcard arguments or partial
 keywords.
 INVENTORY search expired - allows you to display all expired items
 in your currently carried inventory. Expired items can be RENEWed
 at certain shopkeepers (see HELP SHOP for more information).

## See Also

- [[1155 - armor resistance (ar)]]
- [[1109 - equipment]]
- [[1124 - wear]]
 remove - remove an item from a worn or wielded position
 hold, wield, equip - synonyms for the wear command
 unequip - synonym for the remove command
- [[1137 - shop]]
- [[1403 - give]]
- [[1402 - drop]]
- [[1401 - get]]
- [[1394 - measurement]]
- [[1087 - general object manipulation commands]]
- [[2494 - eqdb]]
