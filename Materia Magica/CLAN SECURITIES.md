---
helpfile_number: 2313
title: "CLAN SECURITIES"
exported: 2025-11-09 08:30:04
last_updated: "Tue Nov  7 17:26:23 2023"
---
[2313 ] CLAN SECURITIES
Last Updated [Tue Nov  7 17:26:23 2023]

## NAME

clan security - Sets the security for a clan member

## SYNOPSIS

  clan security <'list' or 'set'> [<member name or security flag>] [<security flag> ...]
  clan security list
  clan security list <security flag>
  clan security set <member name> <security flag>

## DESCRIPTION

 A clan leader may grant securities to particular clan members allowing
 them to take advantage of the clans resources, as well as to take on
 managment roles within the clan. Some of these securities are harmless
 (such as the ability to CLAN GOHALL) while others could allow a wayward 
 clan member to do significant damage (such as the ability to remove clan
 members or withdraw gold). Great care should be taken when granting members
 potentially damaging securities.
 
 SECURITY <'list' or 'set'> [<member name or security flag>] [<security
 flag> ...] - sets the security for a clan member.
    
 CLAN SECURITY LIST - by itself displays a list of clan members and their
 associated security flags.   
 CLAN SECURITY LIST <security flag> - will display a list of the clan
 members who have the specified security flag.
 
 CLAN SECURITY SET <member name> <security flag ...> - toggles the
 security flag(s) for that particular member. If 'none' is specified
 as a security flag, the security flags for that member will be
 cleared.
 You cannot change your own security flags unless you are a clan owner,
 and you cannot set security flags on others that you yourself do not
 have (unless you are a clan owner).
 Available security flags are:
   clantalk - the ability to use the clantalk command.
   alliancetalk - the ability to use the alliancetalk command.
   content-filter - the ability to set the clan channel content or color
                    filter
   log - the ability to review and add to the clan log.
   chatlog - the ability to review and add to the clan chatlog.
   gohall - the ability to use clan hall recalling
   extended-gohall - the ability to use cross-zone clan hall recalling
   addmember - the ability to add new members to the clan.
   delmember - the ability to remove members from the clan.
   balance - the ability to view the clan balance of gold and gemstones.
   transfer - the ability to transfer clan gemstones or gold to another clan.
   withdraw - the ability to withdraw gold or gemstones from the clan account.
   tax-deposit - the ability to make the monthly tax deposit.
   alliance - Give the clan member the ability to access ALLIANCE commands.
   shoptender - Give the clan member the ability to lease and manage a shop 
                for The clan. Shoptenders have full access to all vendor
                commands related to the clan shop. See HELP VENDOR for
                information on managing shops.
   shopstocker - Give the clan member the ability to stock the clan's shop, 
                 e.g., use the VENDOR STOCK command. This flag only grants
                 access that vendor command. See HELP VENDOR for information
                 on managing shops.
   security - the ability to modify security flags for all clan members.     
   setinfo - the ability to set the clan information.
   setmotd - the ability to set the clan MOTD.
   setrules - the ability to set the clan rules.
   setpkill - the ability to set the clan Player Killing status.
   setmotto - the ability to modify the clan motto.
   settitle - the ability to modify the clan title.    
   seturl - the ability to modify the clan URL.
   setannouncement - the ability to modify the clan announcement.
   settype - the ability to set the TYPE of the clan.
   setrank - the ability to set the rank of a member of the clan.

## See Also

- [[1057 - clan]]
- [[2312 - clan set]]
- [[2308 - clan lore]]
- [[2309 - clan ownership]]
- [[2333 - novice channel]]
- [[1846 - alliances]]
- [[1067 - proving grounds]]
- [[1791 - vendor]]
- [[2516 - clan inherit]]
