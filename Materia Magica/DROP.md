---
helpfile_number: 1402
title: "DROP"
exported: 2025-11-09 08:02:13
---
[1402 ] DROP

## NAME

drop - drop an object or amount of coins

## SYNOPSIS

 drop <object name or 'all'>
 drop <number> coins

## DESCRIPTION

 DROP drops an object that you are carrying, or gold coins, on the
 ground. To drop everything, you can DROP ALL. If the item or items
 you are trying to drop are cursed with evil magic, you may not be
 able to let go of it.
 Use 'drop #.<object name>' or 'drop all.<object name>' to reference
 a specific item when duplicate items are present, or all objects
 of the same name.
 You can also reference items using quotes around the full short
 description instead of just name keywords. For example, if the item 
 is called "a wizard's cloak", you can reference it by typing:
 drop "a wizard's cloak".
 Be careful when dropping items in places you haven't been, or
 otherwise suspicious-looking rooms. Some places have magical spells
 placed on them that will send anything dropped in them to the
 Ethereal Void, where they have a good chance of being destroyed
 by the wights and ethereal vapors there. A good way to test and
 see if you can safely drop an item in the room is to drop a single
 gold coin (DROP 1 COIN) and see if it survives. 
 Some items may have the 'KEPT' attribute, which means that they'll
 remain in your inventory even if you type 'DROP ALL' - you'll have
 to drop the item individually if you wish to dispose of it.

## See Also

- [[1404 - put]]
- [[1403 - give]]
- [[1401 - get]]
- [[1107 - inventory]]
- [[1124 - wear]]
 remove - remove an item from a worn or wielded position
 hold, wield, equip - synonyms for the wear command
 unequip - synonym for the remove command
- [[1838 - item attributes]]
- [[1087 - general object manipulation commands]]
