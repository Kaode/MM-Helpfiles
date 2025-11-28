---
helpfile_number: 2314
title: "BUYING AND MANAGING A HOME"
exported: 2025-11-09 08:30:06
last_updated: "Tue Nov  7 17:26:23 2023"
---
[2314 ] BUYING AND MANAGING A HOME
Last Updated [Tue Nov  7 17:26:23 2023]

## NAME

build-buy - how to purchase a housing lot and keys

## SYNOPSIS

 build info
 build info lot [<direction>]
 build buy lot/home [<direction>]
 build set home title '<new title>'
 
 build info keys
 build add key <player name>
 build delete key <#>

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
 
 BUILD BUY LOT <direction>
  [9,000 Building Points, but may vary depending on location]
  To buy a lot and build a home, you must be in a room that has adjacent
  lots available. You can see the cost of the lot in building points by
  using the BUILD INFO LOT command.
 
 When purchased, you will be debited the building points and a 1-room
 home will be built for you on the lot, by the building imps. You will
 receive the key to the front door and can then enter the home and set
 things the way you like them. The home will appear on your RECALL list
 at this point, as well.
 
 BUILD BUY HOME [<direction>]
  [Gold Pieces Cost Varies]
  To buy a pre-made home, you will use gold pieces instead of building
  points. You must be in a room that has an adjacent home for sale, or
  in the home itself. You can see the cost of the home in gold by
  using the BUILD INFO LOT command.
 
 When purchased, you will be debited the gold fee and you will become
 owner of the home. The home will, at this point, appear on your RECALL
 list as well.
 
 BUILD INFO KEYS
  Displays information about the home keys that have been issued for this
  home, and the registered owner of the keys. The owner listed may not be
  the player who currently possesses the key. Keys listed on this list
  may be disabled using the BUILD DELETE KEY command. There must be at
  least one key listed for the home.
 
 BUILD ADD KEY <player name>
  [125 Building Points]
  Creates a key that is linked to your home, and will lock/unlock all doors
  in your home. The <player name> can be any valid player name, but it should
  be used to record who you give the key to.
 BUILD DELETE KEY <#>
  [50 Building Points]
  Deletes the key specified by <#> (The number is obtained via HOME INFO
  KEYS). Once deleted from the home's key 
ring, it will not work to
  lock/unlock any rooms within the home.
 
 BUILD SET HOME TITLE <new title>
  [100 Building Points]
  Sets the home title to <new title>. This is the name of the home that is
  shown whenever you or anyone else enters the home via recall or on foot.

## See Also

- [[1910 - build]]
- [[2315 - build add room direction label]]
 build set room - customize the current room
- [[2316 - build]]
