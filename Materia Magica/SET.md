---
helpfile_number: 1024
title: "SET"
exported: 2025-11-09 04:53:54
last_updated: "Fri Jan 19 12:53:13 2024"
---
[1024 ] SET
Last Updated [Fri Jan 19 12:53:13 2024]

## NAME

set - toggles player settings on or off

## SYNOPSIS

 set <option> <'on', 'off', or 'toggle'>

## DESCRIPTION

 SET lets you toggle environment settings that are used to customize how the game
 appears to you, among other things. Typing SET with no arguments will show your
 current settings.
 Display settings affect the visual display, client-side output, and contains
 several settings useful to VI players.  HELP DISPLAY SETTINGS (or SET 2) for
 more information and detailed descriptions of these settings.
 Game settings affect your character's interaction with the world and with
 other players.  HELP GAME SETTINGS for more information and detailed
 descriptions of these settings.
 List of settings:

## DESCRIPTION

       autoloot - When you kill something, automatically loot its corpse
        automap - Replaces the wilds vmap with paragraph descriptions
       automail - When someone mails you a parchment, also email you with the parchment's body
       automail - When someone mails you a parchment, also email you with the parchment's body
        autosac - When you kill something, automatically sacrifice its corpse
      autosplit - When you take gold, automatically split it evenly with your formation
          brief - Do not display room descriptions or Adventurer titles, for brevity
      challenge - Allow others to challenge you to Arena combat
          color - Toggle your client display between 16-colors or black-and-white
        compact - Omit redundant newlines in your client's output
        compass - View the Compass next to Room Information
 expire-warning - At the Quit prompt, receive warnings about expiring and expired items
extended-prompt - See the prompt with vital stats. May not be compatible with VI clients
extended-prompt - See the prompt with vital stats. May not be compatible with VI clients
mounts-follow-paths - When a mount is galloping, have it automatically follow roads
channel-prefixes - View and use channel prefixes
         novice - Restrict shortened commands for simplicity
         paging - Allow other Adventurers to Page you, which produces an audible noise from your client
personal-filter - Engages a language filter for tell, whisper, and sayto
          quiet - Do not receive tells or most global communications
   refuse-items - Adventurers cannot give you items
  refuse-summon - Adventurers cannot target you with the summon command
  refuse-summon - Adventurers cannot target you with the summon command
show-honorifics - Show honorific titles next to Adventurers' names
show-color-alternatives - Instead of color-coded output, see summarized contextual data
     show-exits - Display exit data in a summarized format on one line
show-npc-titles - Indicates if a mob is a shop, a trainer, or a quest master
    show-titles - See other Adventurers' titles
          sound - Permit your client to play sound, as relevant
     superbrief - Don't display the map when running through the wilds
     block_size - Set the bitrate at which data is sent to your client.
    page_length - Set how many lines of output your client receives at once, before getting the Paging prompt. Set with no value to calibrate
 sight-impaired - Register yourself as a VI Player. Alters your output to be more compatible with VI Clients. Not visible to other Adventurers.
      256-color - Enable 256-colors for richer color data
     echo-ticks - Echo a 'Tick' to your client every 15 seconds. Acts as a 'heartbeat' if your ISP doesn't obey keep-alive connections
contextual-directions - Directional input is more contextually-aware, permitting easier navigation
 click-to-renew - Click on an expired item's expiration in lore, in order to renew it
show-shifted-restrings - Have your own restrung items displayed to others while you are shifted
show-affect-spoilers - When an affect wears off, show the name of the affect in addition to its wear-off message.
 personal_color - Set which color you would like to use as your default. (help 256-colors)
no-clickable-links - Screen-reading clients may have issues parsing clickable GMCP links.
begrudge-ignored - Those you ignore should be exiled. They can no longer see or participate in your auctions.
 curio-override - When off prevents replacing a filled curio.

## See Also

- [[1387 - set superbrief]]
- [[1016 - termreset]]
- [[1098 - ansi]]
AUCTION: Sanna has put an extradimensional ooze up for auction. Minimum bid is 50 gp.
- [[2333 - novice channel]]
- [[1018 - rules]]
- [[1059 - dismount]]
- [[1112 - look]]
- [[1133 - title]]
- [[1158 - mail]]
- [[1781 - page]]
- [[1128 - commands]]
- [[1396 - ignore]]
- [[1115 - say]]
 tell - sends a message to a specific character, privately
 reply - replies to the last message you received via tell
 sayto - directs your 'say' to a specific target
- [[1401 - get]]
- [[1097 - ansi]]
- [[2396 - contextual]]
- [[2377 - game settings]]
- [[2376 - display settings]]
- [[1782 - sound]]
