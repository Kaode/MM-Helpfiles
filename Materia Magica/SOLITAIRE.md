---
helpfile_number: 1888
title: "SOLITAIRE"
exported: 2025-11-09 08:16:28
---
[1888 ] SOLITAIRE

## NAME

solitaire - grab a pack of cards and play solitaire

## DESCRIPTION

 Solitaire is one of the many games played throughout the world of Alyria.
 Solitaire sets are produced by the followers of Uath and can be purchased
 at your neighborhood REWARD UNIT shop.
 Solitaire is a general term for a card game played by one person. There
 are many variants. Currently Uath's Solitaire set can be used to only one
 variant: Rakshasa Solitaire. More variants playable by the same set may
 be offered as upgrades for purchase in the future.
 Solitaire, like some other Alyrian games, implements system of rewards
 for players who achieve high scores. For details, see the item's shop
 description.
 COMMANDS
 The Solitaire set is operated via the USE command. You can issue a command
 to the Solitaire set by typing USE SOLITAIRE <command>. It may be helpful
 to create ALIASES for frequently used commands such as MOVE and VIEW. See
 HELP ALIASES for more details.
 The following commands are available for the Solitaire set:
 
  SETVARIANT <variant>
  SETTINGS
  RULES
  VIEW
  SHOW <target>
  RESIGN
  HIGHSCORES [<type>]
  HIGHSCORES 'rewards'
  
 Additionally, the following settings are available:
 
  SETDISPLAY <mode>
  ANONYMOUS
  SETCOLOR <suit> <color>
  AUTOVIEW
 SETVARIANT <variant>
     Sets the variant of Solitaire.
 RULES
     Shows the rules for the currently selected variant.
 VIEW
     View the current game board.
 SHOW <target>
     Show the current game board to another person in the room.
 
 RESIGN
     Give up the current game. This records your current score.
 
 HIGHSCORES [<type>]
     Without specifying a type, this command shows your personal high score
     and your rank in each of the supported high scores tables. You can
     additionally specify the type of high score board, and the board will
     be displayed. The available types are shown on the command menu of the
     Solitaire set.
 HIGHSCORES 'rewards'
     The 'rewards' option lists all rewards granted by this item for the
     currently selected variant. The command also lists all rewards granted
     for the selected variant to the player who is issuing command.
 
 SETDISPLAY <mode>
     Sets the display mode. The available display modes depend on the
     variant. The different display modes affect the size/width of
     each card displayed. Players who have wide screens may prefer
     a wider display mode.
 ANONYMOUS
     Toggles anonymous high score reporting. If Anonymous score reporting
     is enabled, your scores high scores will still appear on the high score
     tables and will still be associated with you. However, if anyone else
     tries to view a score that has been reported anonymously, they will see
     Anonymous in place of your name.
  
 SETCOLOR <suit> <color>
     Allows for changing the color code of each suit. Valid suits are: hearts, 
     diamonds, clubs, and spades. Almost any single character color code is 
     valid (e.g. W, c, etc.).
  
 AUTOVIEW
     Toggles the automatic displaying of the board after making a move.
     Turning this off may reduce spam.

## See Also

- [[1719 - game]]
- [[1813 - dartboard]]
- [[1062 - tag]]
- [[1790 - alyrian chess]]
- [[1862 - Fnargh]]
- [[1889 - rakshasa solitaire]]
- [[1718 - capture the flag]]
- [[2501 - blackjack]]
