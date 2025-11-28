---
helpfile_number: 1401
title: "GET (TAKE)"
exported: 2025-11-09 08:02:11
---
[1401 ] GET (TAKE)

## NAME

get - get an object or amount of coins

## SYNOPSIS

 get <object name or 'all'>
 get <#>.<object name or item type> [<container name>]
 get all.<object name or item type> [<container name>]
 get <number> coins

## DESCRIPTION

 GET allows you to pick an object up from the ground or from inside a
 container, such as a chest or a bag. Be careful when picking up an
 unknown item, however; if the item is cursed with evil magic, you
 might not be able to let go of it.
 Use 'get <#.<object name>' or 'get all.<object name>' to reference
 a specific item when duplicate items are present, or all objects
 of the same name.
 As an example, to collect gold coins from a corpse of a slain NPC,
 you would type 'get gold corpse'. To collect a specific item from
 the same corpse, you might type 'get <object name> corpse'.
 You can also reference items using quotes around the full short
 description instead of just name keywords. For example, if the item 
 is called "a wizard's cloak", you can reference it by typing:
 get "a wizard's cloak".

## See Also

- [[1404 - put]]
- [[1403 - give]]
- [[1402 - drop]]
- [[1107 - inventory]]
- [[1024 - set]]
- [[1124 - wear]]
 remove - remove an item from a worn or wielded position
 hold, wield, equip - synonyms for the wear command
 unequip - synonym for the remove command
- [[1087 - general object manipulation commands]]
- [[2565 - acquisitive]]
