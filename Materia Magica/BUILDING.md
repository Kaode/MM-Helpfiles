---
helpfile_number: 1910
title: "BUILDING"
exported: 2025-11-09 08:17:08
---
[1910 ] BUILDING

## NAME

build - buy, construct, and manage homes, clanhalls

## SYNOPSIS

 build info
 build info lot [<direction>]
 build buy lot/home [<direction>]
 build set home title '<new title>'
 
 build info keys
 build add key <player name>
 build delete key <#>
 
 build info rooms
 build info room [<label> or <direction>]
 build add room <direction> <label>
 build delete room <direction>
 
 build add link <direction> <label>
 build delete link <direction>
 build add door <direction> <name>
 build delete door <direction>
 build furniture list
 build furniture info <# or name>
 build furniture buy <# or name>
 
 build set room label <new label>
 build set room name '<new room name>'
 build set room flag [<room flag name>]
 build set room sector [<sector name>]
 build set room description [<'commit'>]
 build set room keyword <keyword name>
 build set room level <min level> <max level>
 build set room size [<size name>]
 build set room shape [<shape name>]
 build set room recall
 
 build set exit type <direction> [<exit type name>]
 build set exit flag <direction> [<exit flag name>]
 build set door flag <direction> [<door flag name>]
 build set door name <direction> <door name>
 build set door key <direction>
 build set door material <direction> [<material name>]
 build set door openpassphrase <direction> <'passphrase' or 'none'>
 build set door closepassphrase <direction> <'passphrase' or 'none'>

## DESCRIPTION

 The BUILD command allows the Adventurer to create their own domicile,
 clanhall from the ground up. These locations can usually be RECALLed
 to (the Adventurer is teleported there) by using the RECALL command.
 
 The building created using the BUILD command can be a reflection
 of the Adventurer's taste and style, or it can be an exploration
 of something the Adventurer has always wanted to see in the world
 of Alyria.
 
 Building is commenced through the use of Building Points. Building
 Points are a way of condensing the magic, materials, and time required
 to build a home, add rooms, change room configurations, etc., down
 to a simple unit.
 
 Building Points can be obtained as rewards for certain quests
 or discoveries within the Alyrian realm. Vouchers that grant Building
 Points can be purchased through the use of Reward Units from the Van
 Pelt emporiums. These Vouchers can also be traded between Adventurers
 for other in-game items.
 Lots and homes that are available for sale will show up in the
 room description as 'Available Construction Lots/Homes' and the
 direction in which the lot or home lies from the current room.
 Lots will also appear as a green dollar sign in the room description
 compass, if it is displayed. You can find out information as to what
 homes/lots are available in your current location by typing BUILD
 INFO LOT.
 To locate available housing lots in a realty area, use the WHERE
 IS LOTS command.  While this command will point you towards an
 available lot, it may not be the closest one to the realty's exit.
 
 All homes are subject to review and editing or edit suggestions by
 the Immortals, for appropriate content, language, and so forth. When
 building your home please be courteous to your fellow players in your
 description choice.
 
 EXPERIMENTING WITH BUILD
  Rune Realty provides a sandbox where Adventurers can try out all of the
  build commands without spending any building points. This service can be
  used to experiment with room layouts, color combinations, and flags
  before spending building points in your own home. 
 
BUILD DEFINITIONS
 Directions
  Where <direction> is mentioned in the syntax information to follow,
  direction can be any one of the cardinal or ordinal directions, as well
  as 'up' or 'down'.
 
 Use of Quotes or Apostrophes for Multi-Word Phrases/Arguments
  When specifying room names, home titles, passphrases, or any argument
  that has spaces in it, you need to enclose it in quotes. If the
  argument itself has a quote or apostrophe in it, you need to enclose
  it in quotes or apostrophes other than the ones used in the argument.
  If the argument is just one word and has no spaces or apostrophes
  or quotes, you do not need to enclose it in quotes.
 A few examples:
  build set home title "Snordly's Audience Hall"
  build set home title Daggerdeaux
  build set room name 'The "Fearsome Antechamber" of Lilacs'
  build set door openpassphrase east 'is a nod as good as a wink'
  build set home title 'This Home Title Has Spaces'
 
 Home Titles
  Home titles are shown when you enter the home, as well as in your
  RECALL information. They are cosmetic and should reflect the nature
  of your home, e.g., "Snordly's Audience Hall", "Flork's Dilapidated
  Hut". Home titles cannot contain color codes or most punctuation,
  and must be from 3 to 60 characters long.
 
 Room Labels
  Room labels are used to distinguish between different rooms in the
  home. They must be 2 - 25 characters long, cannot contain spaces
  or most punctuation (although underscores and dashes are fine, as
  long as the label does not start with an underscore). Room labels are
  not shown to anyone but the owner of the home, and are used for
  room reference purposes only.
 Room Names
  Room names must be from 2 to 55 characters long, cannot contain
  color codes, cannot contain inappropriate language, and cannot
  contain many unusual punctuation characters.
 Room Descriptions
  Room descriptions must be between 60 to 4000 characters long,
  cannot contain inappropriate language, cannot have more than 12
  color codes, cannot contain certain reserved words or phrases,
  cannot begin with an underscore, and if color codes are used,
  they must be terminated at the end of the description with the
  reset color code.
 
 Door Names
  Door names are used to reference a door, e.g., 'stone", 'panel".
  Door names must be from 3 to 30 characters long, cannot contain
  spaces (they should be all one word, not a phrase), cannot contain
  color codes, cannot contain inappropriate language, and cannot
  contain punctuation characters. If unspecified, a door's name
  is set to 'door'. When the door flag 'window' is toggled, if the
  door name was 'door' previously, the door name will be automatically
 Door Passphrases
  Door passphrases must be from 5 to 80 characters long, cannot contain
  color codes and some punctuation characters, and cannot contain
  inappropriate language.
 Orphaned Rooms
  If you create a room that is orphaned, in that you have no available
  path to the front door of the home, you will be automatically recalled
  to the entrance room of the home as a safety feature, as will any
  guests you may have in the home at that time. Intentionally imprisoning
  or stranding players or NPCs in your home is not allowed.
 
FURTHER INFORMATION:
    For information on buying a new home, or managing your existing home, 
        see: BUYING AND MANAGING A HOME
    For information on creating and customizing rooms see: CREATING ROOMS
    For information on adding furniture to your home see: CREATING FURNITURE
    For information on linking rooms together see: LINKING ROOMS

## See Also

- [[1056 - clan halls]]
- [[2316 - build]]
- [[2315 - build add room direction label]]
 build set room - customize the current room
- [[1093 - homes]]
- [[2314 - build]]
- [[2221 - house keys]]
- [[2113 - amuletic powers]]
- [[2171 - build]]
- [[2430 - build furniture]]
- [[2437 - condos]]
- [[2438 - skill powers]]
- [[2486 - 4.99]]
