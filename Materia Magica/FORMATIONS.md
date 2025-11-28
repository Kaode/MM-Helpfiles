---
helpfile_number: 1074
title: "FORMATIONS"
exported: 2025-11-09 05:34:14
last_updated: "Mon Jun 26 04:34:46 2023"
---
[1074 ] FORMATIONS
Last Updated [Mon Jun 26 04:34:46 2023]

## NAME

formation - view and control a formation of characters and creatures

## SYNOPSIS

formation
formation report
formation where
formation follow <character name> 
formation reform <character name> <new position> 
formation swap <character name> <other character name> 
formation leader <character name> 
formation split <amount of gold> 
formation talk <argument> 
formation structure <structure name> 
formation recruit <character name>

## DESCRIPTION

 A FORMATION is a group of 2 to 9 players traveling together, following a
 leader.  All members of the formation share EXPERIENCE points equally,
 based on level.  However, if there exists a difference of more than 10
 levels between any two group member, all players will receive less
 experience and the division will be skewed. Experience will only be
 shared among group members who are in the room at the time of the
 killing blow, regardless of whether they were fighting or not. 
 Gold can be 'FORMATION SPLIT' equally among the formation by any member.
 To make a formation, a leader must be selected.  All members of the
 formation must then 'FORM FOLLOW' the leader.
 All formation structures are based on a 5x5 box. There are 5 different 
 structures that the formation leader may select from. The leader may
 arrange the players to their liking within the available positions
 for the chosen structure.
 The leader has formation commands REFORM and UNFORM to position players
 within the formation and to remove them.
 FORMATION
     Shows you each members' position in the formation.
 FORMATION REPORT
     Shows statistics on all formation members. The form leader's name
     will appear in white.
 FORMATION WHERE
     Displays a list of all members of the formation and their specific
     locations, based on proximity to you.
 FORMATION FOLLOW <player>
     Asks the player if you can join their formation. Use formation
     follow self to leave the formation.
 FORMATION RECRUIT <player>
     Asks the player if they would like to join your formation.
 
 FORMATION REFORM <member> <position>
     This will move the selected member to the position number indicated.
     The following diagrams show the different structures and the
     positions available within each one.
 FORMATION SWAP <member> <other member>
     This will move each member into the others' position.
 FORMATION LEADER <character name>
     Changes the form leader to <character name>
 FORMATION SPLIT <amount of gold>
     Splits <x> coins amongst the formation.
 FORMATION TALK <argument>
     Sends a message to all formation members. May also be abbreviated
     to formtalk <argument>, or ';'.
A series of distant explosive thumps vibrate the ground.
     All Adventurers in the formation draw straws, ostensibly to determine
     who gets a piece of loot. No mechanics are attached to this command,
     beyond identifying a random member of the formation.
 FORMATION STRUCTURE <number>
     This will select one of 5 structures for the formation, as follows:
     box                           shield
     [fl ][fc ][fr ][   ][   ]     [ffl][fl ][fc  ][fr ][ffr]
     [cl ][cc ][cr ][   ][   ]     [   ][cl ][cc  ][cr ][   ]
     [bl ][bc ][br ][   ][   ]     [   ][   ][bc  ][   ][   ]
     [   ][   ][   ][   ][   ]     [   ][   ][    ][   ][   ]
     [   ][   ][   ][   ][   ]     [   ][   ][    ][   ][   ]
     delta                         snare
     [   ][   ][fc ][   ][   ]     [ffl][   ][   ][   ][ffr] 
     [   ][cl ][cc ][cr ][   ]     [fl ][   ][   ][   ][fr ]
     [fbl][bl ][bc ][br ][fbr]     [   ][cl ][cc ][cr ][   ]
     [   ][   ][   ][   ][   ]     [   ][   ][bc ][   ][   ]
     [   ][   ][   ][   ][   ]     [   ][   ][   ][   ][   ]
     bow
     [   ][fl ][fc ][fr ][   ]
     [ffl][   ][cf ][   ][ffr]
     [   ][   ][cc ][   ][   ]
     [   ][   ][cb ][   ][   ]
     [   ][   ][cfb][   ][   ]
 FORMATION UNFORM <member>
     Removes the named member from the formation.

## See Also

- [[1077 - formtalk]]
- [[1856 - beacon]]
- [[2341 - situational presence]]
- [[1237 - attack]]
- [[1566 - hands of wind]]
- [[2000 - ominous]]
 forming while in combat
- [[1102 - pets]]
- [[2468 - weapon characteristics]]
