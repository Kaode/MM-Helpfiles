---
helpfile_number: 1130
title: "WHERE"
exported: 2025-11-09 07:44:05
---
[1130 ] WHERE

## NAME

where - display list and location of nearby visible players or directions
         to a near-by feature or location

## SYNOPSIS

 where
 where <search string>
 where is <search string> ['track']

## DESCRIPTION

 The WHERE command will report a list of players and their specific
 locations, based on their proximity to you. This command may
 be used once every thirty seconds.
 The WHERE command also accepts string search arguments, where
 <search string> is a player name or partial name.
 Strings can include the following wildcards:
     * Matches everything (e.g., *fred*, or fred* or *fred)
     ? Matches a single character (e.g., fr?d)
 The WHERE IS command accepts a number of search arguments and
 provides directions directly to or within a room of the nearest
 location in the town the player is in.  Available options
 include questmaster, fountain, or post-office.
 The WHERE IS command also works in realty areas to direct the
 player either to the nearest exit or to an available housing
 lot.  This lot may not be the closest lot to the entrance of
 the realty area.

## See Also

- [[2054 - feign presence]]
- [[1334 - track]]
- [[1129 - who]]
- [[1989 - bleakness]]
- [[2290 - areas]]
