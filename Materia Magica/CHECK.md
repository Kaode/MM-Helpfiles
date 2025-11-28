---
helpfile_number: 2155
title: "CHECK"
exported: 2025-11-09 08:25:02
---
[2155 ] CHECK

## NAME

check - report on various elements of your environment

## SYNOPSIS

 check
 check victim - returns your current victim's name
 check victimhp - returns your current victim's health %
 check victimaffects - returns your current victim's negative affects
 check coord - returns your current coordinates and area
 check lowest - returns the weakest formation member's name and health %
 check tank - lists formation members who are currently targeted
 check ranking - see a list of the 25 highest-ranked adventurers
 check gossip [<page offset>] [<type>] [<search filter>] - check in-game gossip
 check stats - lists your HP, SP, and ST
 check hp - lists current HP
 check sp - lists current SP
 check st - lists current ST
 check weapon - see your weapon damage and accuracy
 check armor - see your armor ratings for all item slots
 check equipment decay - see the most decayed piece of equipment
 check equipment missing - shows which equipment slots have nothing equipped
 check equipment stats <obj> - shows the affects on the piece of equipment
 check equipment value - show a detailed list of your inventory and its CPK values
 check help <help file> - shows a VI formatted version of the help file
 check room - see the exits from your room, its name, and area
 check who <online player> - See the level, race and class history of a player
 check item description <item> - shows the description of an item
 check item info <item> - shows information about an item
 check item relics <item> - shows what relics are placed in an item
 check item specific <item> - shows information specific to the type of item
 check item requirements <item> - shows requirements for use or wear of item
 check item set <item> - shows item set collection information
 check item affects <item> - shows affects that will be placed on the player 
    upon equipping an item
 check item lifespan <item> - shows the time remaining until an object 
    requires renewal
 check changes - see the last 50 changelog entries
 check changes page [<page offset>] - see 50 paginated changelog entries
 check changes change <change #> - see a specific changelog entry, by ID
 check changes search <pattern> - search for changelog entries matching a string
 check terrain [<direction>] - Wilds-only command to scan the terrain of adjacent rooms
 check wilds [<direction>] - Wilds-only command to scan for the names of adjacent rooms
 check entrances - list all of the area entrances currently visible to you in the wilds
 check worldgates - list all of the worldgates visible to you in the wilds
 check shipwreckage - list all shipwrecks and floating cargo visible to you in the wilds
 check cooldowns - list of all spells and proficiencies and the remaining cooldown time
 check eqlookup <id> - displays information for the specified item

## DESCRIPTION

 The check command is primarily for the benefit of sight-impaired players,
 mobile users and others may also find it useful. It reports on various
 environmental factors that may not be so obvious to those using a screen
 reader, or may be too verbose to report normally.
 * It is recommended that you couple use of these commands with the alias
   functionality (or keybindings) for optimal usage.
   
 Many of these commands cannot be abbreviated, and the ability to use the
 syntax of 2.<item> to indicate a second item with the same keyword is not
 currently available.
GENERAL CHECK COMMANDS
 The following commands are available to all.
 CHECK VICTIM - Returns the name of the mob or player that you are currently 
                fighting.
 CHECK VICTIMHP - Returns the percentage of Hit Points of the victim that you are
                  fighting.
 CHECK VICTIMAFFECTS - Returns a list of negative proficiencies and spells affecting
                       your current opponent.
 CHECK COORD - Returns the current room coordinates if the player is holding or
               has a sextant in their inventory.
 CHECK LOWEST - Returns the name and hp percent of the formation member with
                the lowest health by percent.
 CHECK TANK - Returns the form member who is currently taking damage against an
              opponent.
 CHECK RANKING - Shows a list of the top 25 players and their cumulative rank
                 score.
 CHECK GOSSIP [<page offset>] [<type>] [<search>] - Shows gossip of recent news
              from all over Alyria in reverse chronological order. Searches can
              be performed against the text body, and the results can be filtered
              by type. Available types: general, pk, clan, ship, ctf, faction,
              quest, global, boss, relic and class.
 CHECK STATS - Returns your current Hit Points, Spell Points, and Stamina.
 CHECK HP - Returns your current Hit Points.
 CHECK SP - Returns your current Spell Points.
 CHECK ST - Returns your current Stamina.
 CHECK WEAPON - Displays information about your currently equipped weapon,
                including weapon name, type, damage, and accuracy with that
                weapon.
 CHECK ARMOR - Displays a list of your armor resistance rating for piercing,
               bashing, slashing, and other exotic types of damage.
 CHECK EQUIPMENT DECAY - Displays the name and decay level of the most damaged
                         item currently equipped. Does not assess gear in your
                         inventory.
 CHECK EQUIPMENT MISSING - Displays any slots that are still available to wear
                           equipment, ensuring you are wearing gear to your full
                           capacity.
 CHECK EQUIPMENT STATS <item> - Displays special information about an item
                                such as what spell affects are cast upon the 
                                wearer.
 CHECK HELP <help file> - Displays a VI formatted version of the help file.
 CHECK WHO <online player> - Displays the player's name, level, race, history of
                             classes, and archon status if applicable.  Only
                             returns information for players currently online.
 CHECK ROOM - Displays room information for the player's current location
              including the room's name, the area, and available exits.
 CHECK ITEM DESCRIPTION <item> - Displays the complete role-play description of
                                 the item and item script information 
                                 (also known as the +++ ).
 CHECK ITEM INFO <item> - Displays lore information about an item such as type,
                          where an item is equipped, gold value, repair and
                          renewal information, level information, and specific
                          item attributes.
 CHECK ITEM RELICS <item> - Displays the current relics bound into an item, if
                            applicable, and the amount of total and currently
                            available relic slots.
 CHECK ITEM SPECIFIC <item> - Displays information specific to the type of item,
                              such as the minutes of light left in a light
                              source, the spell cast by a potion, or the armor
                              ratings on pieces of armor.
 CHECK ITEM REQUIREMENTS <item> - Displays requirements for wearing a piece of
                                  equipment (ie: race, class, level, etc.).
 CHECK ITEM SET <item> - Displays information on equipment sets such as what
                         wearing from a set, and any set bonuses.
 CHECK ITEM AFFECTS <item> - Displays the item's affects on a player such as
                             spells cast or any special enchantment on an item.
 CHECK ITEM LIFESPAN <item> - Displays the item's current default lifespan, if
                              applicable, or when the item will expire.
 CHECK CHANGES - Displays changes to the game in descending order.  The most 
                 current changes may not be in effect until the next official
                 reboot.
 CHECK CHANGES PAGE <page offset> - Displays additional pages of changes, reflecting
                                    less recent changes over time.
 CHECK CHANGES SEARCH <pattern> - Displays game changes containing the specified
                                  keyword or pattern.
 CHECK TERRAIN [<direction>] - Displays the types of terrain in the surrounding
                               wilds, up to 5 distance. Can be restricted by
                               direction.
 CHECK WILDS [<direction>] - Displays the names of rooms in the surrounding wilds,
                             up to 5 distance. Can be restricted by direction.
 CHECK ENTRANCES - Lists any visible area entrances visible from your location in
                   the wilds.
 CHECK WORLDGATES - Lists all worldgates visible to you in the wilds.
 CHECK SHIPWRECKAGE - Lists all shipwrecks and floating cargo visible to you in the wilds.
 CHECK COOLDOWNS - Lists all spells or proficiencies that are currently unable to be used
                   because they are on cooldown along with the time remaining on the cooldown
 CHECK EQLOOKUP <id> - Displays lore information about an item such as type, where an item
                       is equipped, gold value, repair and renewal information, level
                       information, and specific item attributes. Used in conjunction with
                       the EQDB command.

## See Also

- [[1725 - survey]]
- [[2379 - highlander]]
- [[1903 - sight]]
- [[2278 - the definition of a change]]
- [[2419 - equipment slots]]
- [[2494 - eqdb]]
- [[2508 - assess]]
