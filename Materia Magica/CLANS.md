---
helpfile_number: 1057
title: "CLANS"
exported: 2025-11-09 05:15:33
---
[1057 ] CLANS

## NAME

clan - view clan information, use clan commands and functions

## SYNOPSIS

 clan
 clan list [<#>]
 clan information [<#>]
 clan who <player name>
 clan request <clan name>
 clan where
 clan motd
 clan rules
 clan deposit <'gold' or 'gemstones'> <amount or 'all'>
 clan withdraw <'gold' or 'gemstones'> <amount> <reason>
 clan transfer <clan name or #> <'gold' or 'gemstones'> <amount> <reason>
 clan taxdeposit
 clan talk <message>
 clan gohall ['checkzone' or 'crosszone']
 clan security <'list' or 'set'> [<member name or security flag>] [<security
  flag> ...]
 clan quit
 clan balance
 clan addmember <name>
 clan delmember <name>
 clan set
 clan log
 clan chatlog

## DESCRIPTION

 Clans consist of a group of players who've come together to support each other
 in exploring Alyria. They all consist of members with a cause which they believe
 in, although the cause of each is different and sometimes difficult to 
 understand. Whatever your beliefs, thoughts or devotions are, there is most likely
 a particular clan to which you can relate.
 There is also a clan designed to help novice characters assimilate into the world
 of Alyria known as the Novice Clan. For more information on this clan see
 HELP NOVICE.
 
 JOINING A CLAN
  Most clans are happy to add new active members to their ranks. The best way to 
  start joining a clan is by sending a TELL to one of the clan's members when you
  see them online. Don't be afraid to express your interest! 
 ALLIANCES
  Multiple clans together can form Alliances. See CLAN ALLIANCES for more
  information.
 SUB-COMMANDS
 The following commands may be used by anyone, regardless of membership
 in a clan:
 LIST [<#>] - lists the current clans and brief information about each.
  Specifying a clan number displays more information about that specific clan.
 INFO [<#>] - lists public information about that clan. If no number
  is specified, your current clan information will be displayed.
 WHO <player name> - Displays which clan to which a specific character
  belongs, as well as their most current join date.
 REQUEST <clan name> - requests a clan from the Master of Clans. 
  See HELP CLAN OWNERSHIP for additional information on clan requesting.
 The following commands may only be used by clan members:
 MOTD - displays the message of the day for the clan.
 RULES - displays the rules for the clan.
 TALK <message> - sends a message over the clantalk channel.
  This full command may also be abbreviated to CT.
 GOHALL - transports the clan member to their clan hall
AUCTION: A clump of strange matter: going once (no bid received yet).
 CLAN GOHALL CROSSZONE - will allow you to recall cross-zone if you have
  the member permission to do so. There is a small clan gemstone fee to 
  use this command. Cross-zone is considered a distance greater than 750
  rooms from the entrance of the clan hall, or if the person is 
  transporting across planes or to the Great Alyrian Underground. 
  Worldgate locations have been known to provide power boosts to the 
  magic used for CLAN GOHALL.
 CLAN GOHALL CHECKZONE - will check to see if you are considered within
  normal GOHALL range of your clan hall or not, without actually 
  sending you there.         
 QUIT - removes you from your clan. When you quit in this manner, you will
  have to wait awhile before you will be allowed to join another clan 
  (this is to discourage clan hopping). This command only works at a 
  Master of Clans. 
 BALANCE - displays the current amount of gemstones and gold in the
  clan's accounts. This command only works at a Master of Clans. 
 DEPOSIT <'gold' or gemstones'> <amount or 'all'> - deposits the specified
  amount of clan gemstones or gold into your clan accounts.
 WITHDRAW <'gold' or gemstones'> <amount> <reason> - withdraws the
  specified amount of clan gemstones or gold from your clan accounts. 
 TRANSFER <clan name> <'gold' or 'gemstones'> <amount> <reason> -
  transfers <amount> of clan gemstones or gold into the requested clan's
  accounts, with reason <reason>.
 ADDMEMBER <player name> - adds a new member to the clan. The player must be
  in the same room as you, and you must be at a Master of Clans.
 DELMEMBER <player name> - removes a member from the clan. The player does
  not have to be online, but you must be at a Master of Clans.
 LOG [<message>] - Displays the clan log. The clan log keeps a record of the 
  past two weeks' clan activity. Log items older than two weeks are 
  automatically purged. Logs cannot grow beyond 500 lines. The log command 
  may also be used to record manually-added information.
 CHATLOG [<message>] - Display the clan chatlog. The clan chatlog keeps
  a record of the past months' clan chat activity. Log items than one month
  are automatically purged. Logs cannot grow beyond 500 lines. The chatlog 
  command may also be used to record manually-added information.
 SECURITY <'list' or 'set'> [<member name or security flag>] [<security flag> ...]
     Sets the security for a clan member. 
     See CLAN SECURITIES for more information.
 SET <setting> <value> - lets you change your clan's settings.
    See CLAN SETTINGS for more information.

## See Also

- [[1018 - rules]]
- [[1056 - clan halls]]
- [[2312 - clan set]]
- [[2313 - clan security]]
- [[2308 - clan lore]]
- [[2309 - clan ownership]]
- [[2333 - novice channel]]
- [[1846 - alliances]]
- [[1065 - classes]]
- [[1064 - class]]
- [[1067 - proving grounds]]
- [[1791 - vendor]]
- [[2265 - root hoard decay]]
- [[1129 - who]]
- [[2110 - dueling]]
- [[1084 - GENERAL]]
- [[2458 - social clans]]
- [[2516 - clan inherit]]
