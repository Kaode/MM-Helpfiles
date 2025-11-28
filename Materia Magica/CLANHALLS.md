---
helpfile_number: 1056
title: "CLANHALLS"
exported: 2025-11-09 05:14:55
---
[1056 ] CLANHALLS

## NAME

clan halls - information on purchasing and modifying clan-owned structures

## SYNOPSIS

Lorem Ipsum

## DESCRIPTION

All clans need a place to gather, and that is why most newly-formed clans
set their sights on building their own clan hall in which members can
congregate, learn, and play. A clan's hall should represent the individual
nature of the clan and the tastes of those dwelling within it.
Each clan may have only one clan hall. As this clan hall increases in
size, so does the maximum number of members of the clan.
Once a clan hall is available to a clan, clan members may use the CLAN
GOHALL command to immediately teleport themselves from wherever they
are in Alyria back to the clan hall. The effective range of this is about
750 rooms from the entrance of the clan hall. Anything else will be
considered "cross zone", including alternate planes and transportation
from the Great Alyrian Underground. See HELP CLANS for more information.
CHOOSING YOUR CLAN HALL LOCATION
Empty clan halls are located randomly within the wilderness of Alyria.
Like homes, there are a limited number of locations where new clan halls
are allowed to be opened. As these spots change often, be sure to email
admin@materiamagica.com and query about the current available locations.
There is no guarantee that their clan will be placed where they want it,
but the Game Services team will make every effort.
MEMBER LIMITS
The maximum number of members a clan can have is determined by the size 
of the hall. The base amount is 28 members; 1 additional member slot is
added for every 2 rooms past 5; alternately,
Maximum members = 28 + (#rooms - 5) / 2
CHANGING CLAN TYPE
You may ONLY change your clan type during a hall upgrade.  As this is
a substantial restructure of your clan, you are encouraged to not take
this decision lightly.  The fee for changing your clan type is 5,000 
clan gemstones.
EDITING AND EXPANDING YOUR CLAN HALL
This is now done via the BUILD system. Maleficarum roots, or clan gem-
stones are converted directly into Building Points when a change is made,
at a ratio of 1 gemstone to 6 Building Points. For more information, type
HELP BUILD.
FURNITURE
Furniture for your clan hall can be purchased from Gaston's shop in 
Lowangen, on Dargon Walk. You can obtain generic furniture to be ON/IN/
AT, save-location item chests and other utilities such as a one-week
reagent vendor, one-week test dummy and more!
ROOMS
Clan hall rooms are considered part of the world of Materia Magica and
therefore must follow some basic guidelines. Rooms must have from
5-15 lines of description. The description must not contain anachronistic
references and must be "in character" with the rest of the game.
Room names and descriptions cannot contain color codes.
EXTENDED ROOM KEYWORDS AND DESCRIPTIONS
Rooms may have extended keywords attached to descriptions added to them.
These extended keywords can be used to further elaborate on an item
mentioned in the room's description. For instance, if you have described
a table in the room description but do not want to put an actual table
in the room (as a piece of furniture), you may add a keyword such as
"table" attached to a description for that table. If someone were to
LOOK TABLE, they would then see the description for the table that you
provided. Extended descriptions may not have color codes in them and
must be from 3-20 lines long. This can be done via the BUILD system.
ROOM ATTRIBUTES, CLASS I
Rooms come with no attributes by default, save that they are INDOORS.
AUCTION: Sanna has put a clump of strange matter up for auction. Minimum bid is 50 gp.
 dark       - people need a light to see in the room
 safe       - no one may attack or use offensive magics in the room
 outdoors   - room is set as "outdoors" meaning you can see weather
              from it - useful for courtyards, etc.
 private    - only two characters may be in the room at one time
 solitary   - only one character may be in the room at one time
              (useful, perhaps, for a bathroom)
 high-regen - characters regenerate hp, spell points, and stamina
              at twice the normal rate in this room
 low-regen  - characters regenerate hp, spell points, and stamina
              at half the normal rate in this room
 silence    - characters may not speak or cast spells requiring verbal
              components within this room
 reinforced - room and all within it are protected from earthquake damage
 icy        - the floor in the room is slippery
 no-mob     - npcs cannot enter the room
 no-mount   - mounts and mounted characters cannot enter the room
 no-emote   - characters may not use the "emote" command, or socials,
              within this room
 no-chat    - players cannot enter the chat rooms from this room (can
              only be set on rooms already set as SAFE rooms)
 no-form    - characters cannot enter into a formation in this room;
              existing formations may be broken up by a "strange wind".
 no-trap    - traps (such as snares) may not be set in this room.
 no-track   - while in this room, one cannot be tracked
ROOM ATTRIBUTES, CLASS II
 anti-magic     - spells cannot be cast within the room
 death-trap     - anyone entering the room will die on the next tick.
                  Death traps can be placed anywhere in a hall, however
                  there must be a path into the hall that does not require
                  travelling into or through a death trap.
 falling-rocks  - rocks occasionally fall on people who move or speak
                  within this room
 tangle-vine    - a tangle vine will appear within the room, occasionally
                  snaring those who enter
 fear           - characters will have an unreasonable fear, that may cause
                  them to flee
 disorient      - the room is disorienting, exits may not be what they seem
 icestorm       - a continual icestorm roars through the room
 thunderstorm   - a continual thunderstorm roars through the room
 momentary-
 darkness       - room is continually affected by a 'momentary darkness'
                  spell
 player-kill-
 lawful         - sets the room as appropriate for LPK (see HELP PK)
 player-kill-
 neutral        - sets the room as appropriate for NPK (see HELP PK)
 half-pk-damage - any pk combat performed within the room will have half the
                  normal damage (cannot be combined with double-pk-damage)
 double-pk-     - any pk combat performed within the room will have double
 damage           the normal damage (cannot be combined with half-pk-damage)
 windy          - prevalent 'strange wind' blows visitors to their knees
 magic-unstable - magical items don't work in this room, spells have a greater
                  chance of backfiring
 post office    - sets the room to permit the sending and receiving of mail
Clan halls may NOT have CPK rooms or individual traps, so please do
not ask. They are not to be used as places to trap players and/or to
ambush them.
DOORS and DOOR ATTRIBUTES
Doors may be added at any room exit. One-word keywords may be added
for either side of a door - for instance, a hidden door could be called
a "panel", while the other side of the door could look like a normal
one, and be called "door". You must specify a single keyword when
buying a door. 
Front doors (the entrance to your clan hall) are closed and locked by
default. They come with no special attributes and one key. Front
doors may not be made invisible through use of a "hidden", "buried",
or "illusion-disguised" flag, but interior doors can. 
 locked    - locks the door; door is openable using your clan hall key
 passproof - keeps the entrance from being crossed by someone who is
             affected by the PASS DOOR spell.
 bashproof - keeps the door from being bashed open
 magic-
 resistant - keeps the door from being MAGIC LOCKed/MAGIC UNLOCKed
                   or KNOCKed/BAR/red
 hidden    - the door does not show up until it is searched for; front doors
          (street entrance) may not be hidden
 buried    - the door does not show up until it is dug for using a spade
 illusion-
 disguised - the door cannot be seen unless the viewer is under the
             effects of a 'detect illusion' spell
DOOR KEYS
Door keys come in sets of five for 750 clan gemstones.  When the clan hall 
is purchased, you will be provided with one key for every clan member 
unless otherwise specified. The key must also have a door to go with it, 
meaning you will have had to specify the front door be locked in order to 
get the keys. When the clan hall is upgraded, additional keys will be 
provided based on the new available slots in the clan.
CHANGING LOCKS
A clan may change all locks inside the hall to use a new key at the cost of 
3,000 clan gemstones + (500 clan gemstones * CLAN CLASS SIZE).  For example,
a Class C Clan Hall (3) would cost 3,000 + (500 * 3) = 4,500 clan gemstones.
In addition to all the locks being changed in the hall, the clan will be
provided with all new keys for each available slot in the clan, occupied or
not. Changing locks is inclusive; it does not incur additional clan hall
change fees.
WINDOWS
Windows may be added instead of a door exit. They cannot be passed through,
but people can LOOK through them and see the description of the room on
the other side of the window. They must be used on adjacent rooms. An
example of where this would work nicely would be in a hall with a central
courtyard - the courtyard might have one door leading to the rest of the
hall, and three walls with windows that let people in the courtyard see
the room on the other side of the wall, and vice versa. Windows cost
150 clan gemstones to add and you cannot add them on a wall that already
has a door or other exit. Windows cannot be added facing the wilderness
or otherwise outside the clan hall.
SPECIAL DOOR ATTRIBUTES
You can choose, instead of using a key, to have a verbal command to
open a door in your clan hall (except for entrance doors). Doors can
be opened with a phrase, and closed with a different phrase. An example:
'Open sesame', you say.
There is a *click* from the north door. (Door is now unlocked)
'Close sesame', you say.
There is a *click* from the north door. (Door is now locked)
Doors must have the "locked" attribute in order to be able to add
passphrases. To add an open and close passphrase it is 500 clan
gemstones per door, which includes both opening and closing phrases.
The passphrase is bound by the public channel rules of the game
(see HELP RULES).
FOUNTAINS
Four types of fountains may be purchased for your hall. Only one fountain
may be purchased per room. Fountains can be described similarly to furniture,
and must contain keywords, a short description, long description, and a full
description of 5-20 lines. Fountain descriptions may not contain color codes.
 Normal fountain  - normal water fountain: 500 clan gemstones
 Blood fountain   - fountain that expresses blood (for fey, drow, dracon):
                    650 clan gemstones
 Refresh fountain - fountain that has curative properties of the "Refresh"
                    spell: 1,250 clan gemstones
 Healing fountain - fountain that has curative properties of the "Cure light"
                    spell: 2,500 clan gemstones
Custom-built furniture (for decoration only) may be purchased at
the cost of 500 clan gemstones each. You may have a maximum of two
pieces of furniture per room. Suggestions for furniture include: beds,
lamps, rugs, artwork. Furniture cannot be a container. Furniture
must be described by the player, and must contain keywords, a short
description, long description, and a full description of 5-20 lines.
Furniture descriptions cannot contain color codes.
SPECIAL FURNITURE
These items are not included in the limit of 2-furniture items per
room. They do not have customizable descriptions, and only one of each
may be placed in a single clan hall. You must have at least a Class C clan
hall in order to obtain any of the special furniture items.
 Save-Item Containers
 A special container that saves items placed in it between reboots.
 This container comes with a lock that is keyed to your main clan
 hall key. This container will hold 35 items not weighing more than
 30 stones. Only one of these containers may be purchased per clan hall,
 at a cost of 9,000 clan gemstones.
 Trophy Cases
 A special container that can be closed and locked, yet the contents
 can still be viewed from outside by LOOKing at the container. These
 trophy cases will only hold items of type TREASURE, holding 25 items
 weighing no more than 20 stones total. This container will save items
 between reboots, and comes with a lock that is keyed to your main
 clan hall key. Only one trophy case may be purchased per clan hall, at
 a cost of 6,500 clan gemstones.
 Document Cases
 A special container that will only contain items of type PARCHMENT,
 and can be closed and locked. The document case will save items between
 reboots, and will hold up to 50 parchments weighing no more than 2 stones
 total. This container comes with a lock that is keyed to your main clan hall
 key. Only one document case may be purchased per clan hall, at a cost of
 5,000 clan gemstones.
 Grandfather Clocks
 A large clock that tells time and chimes the hour, this clock may
 be added to your clanhall at a cost of 1,500 clan gemstones.
 FRUIT AND SEED BEARING TREES
 Special trees can be purchased for 2,000 clan gemstones each. These
 trees will produce seeds or fruit on a regular basis. The currently 
 available trees are:
 moon oak       - produces acorns, which can be planted to grow into
                  other moon oak trees
 orange tree    - produces edible oranges
 lemon tree     - produces edible lemons
 apple tree     - produces edible apples
 Trees must be placed in a room with the OUTDOORS attribute and you are
 limited to one tree per room.
SPECIAL FURNITURE AND CREATURES
Special furniture may be purchased at clan shops, which accept maleficarum
roots as payment. This special furniture may do any number of things, such
as set up a postmaster, a blackjack dealer, or a barber in a clanhall, or
other things. Only owners may purchase items from the clan shops, and the
furniture can only be built in the clan's clanhall, by an owner. Custom
creatures are not available for clanhalls.
MOVING A HALL
Through the use of powerful magics discovered by the Council of Seven
in the Grimoirium Magica, clan owners now have the ability to request a
clan hall be moved to any available hall location. This service does not
come cheaply and will cost the clan owners 20% of full current value of
the  clanhall. Due to the nature of this spell it contaminates the clan hall
and because of this it may not be requested again for four Alyrian years.

## See Also

- [[1067 - proving grounds]]
- [[1910 - build]]
- [[2312 - clan set]]
