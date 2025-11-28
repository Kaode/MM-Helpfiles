---
helpfile_number: 2315
title: "BUILD - CREATING ROOMS"
exported: 2025-11-09 08:30:08
last_updated: "Tue Nov  7 17:26:22 2023"
---
[2315 ] BUILD - CREATING ROOMS
Last Updated [Tue Nov  7 17:26:22 2023]

## NAME

build add room <direction> <label> - create a new room
 build set room - customize the current room

## SYNOPSIS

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

## DESCRIPTION

 BUILD INFO ROOMS
  Displays information about all the rooms in the home in which you are
  standing.
 
 BUILD INFO ROOM [<label> or <direction>]
  Displays information about the room in <direction> or matching <label>.
 
 BUILD ADD ROOM <direction> <label>
  [750 Building Points]
  Adds a new room in <direction> with the room label <label>. You cannot
  add a room in a direction if there already is a room in that direction.
  A link will be created from the current room to the newly created room.
 
 BUILD SET ROOM DESCRIPTION [<'commit'>]
  [65 Building Points]
  Changes the description for the room. This command will put you in the
  game's text editor (also used via the WRITE command, among others). From
  there you may edit and change the room description as you see fit.
 
 You may re-enter the editor as often as you like. The room description
 will not be changed until you finish editing and issue the
 BUILD SET ROOM DESCRIPTION COMMIT command. At that point the description
 will be validated, and if it passes validation, you will be charged
 the appropriate number of building points.
 BUILD SET ROOM KEYWORD <keyword name>
  [50 Building Points]
  Keywords are used to enhance description in the room. When you define a
  keyword via this command, you are put into the game's text editor where
  you can edit the description of the keyword. This is what will be displayed
  when someone LOOKs at the keyword. The keyword should be mentioned in the
  room's description so people know to look at it.
 
 Using BUILD SET KEYWORD <keyword name> on an existing keyword will allow
 you to edit that keyword instead of creating a new one. Keywords are
 specific to the room in which they are defined.
 
 BUILD SET ROOM LEVEL <min level> <max level>
  [150 Building Points]
  Sets the minimum and maximum level of the room. Be careful not to set the
  level range so you cannot enter the room!
 
 BUILD SET ROOM SIZE [<size name>]
  [Building Point Cost Varies]
  Without an argument, this command will display a list of room sizes
  and the building point cost for each.
 
  With an argument, this command allows you to change the room size. This
  is mostly a cosmetic setting, but it does affect how much stamina it takes
  to move through the room.
 BUILD SET ROOM SHAPE [<shape name>]
  [Building Point Cost Varies]
  Without an argument, this command will display a list of room shapes
  and the building point cost for each.
 
  With an argument, this command allows you to change the room shape. This
  is a cosmetic setting.
 
 BUILD SET ROOM RECALL
  [2000 Building Points]
  Sets the current room as the home's RECALL room. This is the room that
  you will appear in if you RECALL into the home. The home's RECALL room may
  not be deleted (at least, while it is set as the recall room).
 
 BUILD SET ROOM LABEL <new label>
  [10 Building Points]
  Changes the label for the current room to <new label>. This label is used
  to reference the room via the BUILD commands and is not displayed to anyone
  except the home owner. It can be viewed with HOME INFO ROOM or HOME INFO
  ROOMS.
 BUILD SET ROOM NAME '<new room name>'
  [35 Building Points]
  Changes the room name to '<new room name>'. The new room name must be
  enclosed in quotes.
 BUILD SET ROOM FLAG [<room flag name>]
  [Building Point Cost Varies]
    - Without an argument, displays the room flags available and the building
      point cost for each. 
    - With an argument, toggles the room flag <room flag name> ON or OFF.
 BUILD SET ROOM SECTOR [<sector name>] 
  [Building Point Cost Varies]
  Without an argument, displays the room sectors available and the building
  point cost for each.
  With an argument, changes the room sector to <sector name>. Different
  sectors have different qualities. Some can be damaging, so choose with
  caution.
 
 BUILD DELETE ROOM <direction>
  [75 Building Points]
  Deletes the room in <direction>. Please note that ANY ITEMS in the room
  will be moved to the RECALL ROOM for the home. Any orphaned home visitors
  will be returned to the RECALL room. The entry room to the home may not
  be deleted, nor may the current room set as the RECALL room.

## See Also

- [[1910 - build]]
- [[2314 - build]]
- [[2171 - build]]
- [[2172 - build]]
- [[2173 - build]]
- [[2174 - build]]
- [[2175 - build]]
- [[2176 - build]]
- [[2177 - build]]
- [[2178 - build]]
- [[2179 - build]]
- [[2180 - build]]
- [[2181 - build]]
- [[2182 - build]]
- [[2316 - build]]
