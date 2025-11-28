---
helpfile_number: 2203
title: "SHIP-COURSES"
exported: 2025-11-09 08:26:37
last_updated: "Tue Nov  7 17:27:19 2023"
---
[2203 ] SHIP-COURSES
Last Updated [Tue Nov  7 17:27:19 2023]

## NAME

ship-courses - set courses for your ship to sail upon

## DESCRIPTION

SHIP COURSE <course name or number, 'list', 'reroute' or 'cancel'>
 Sets the current ship course, or cancels a current one. The course location
 must have been set previously using the SHIP MARK command. When a course is
 set, your ship will automatically sail for the marked coordinates. The ship
 will not, however, sail around obstacles, so you must keep an eye out when
 using this feature. Inflatable bumpers, available for sale at shipwrights,
 will provide leeway when running aground.
 Using SHIP COURSE REROUTE <#> lets you change the route number of existing
 routes. Route numbers are used to group sets of marks together.
SHIP MARK add <route #> <location name>
 Marks the current coordinates for future exploration using the SHIP COURSE
 command. You group marks together by specifying a route number of your
 choice. Marks that are grouped together become a "course", and the ship
 will automatically move from course mark to course mark until it reaches
 the end.
SHIP MARK coordinateadd  <route #> <x> <y> <name of location>
 Rather than needing to sail to a coordinate location to set a mark, a
 ship's captain may remotely record a coordinate mark.  Make sure that
 any marks set in this manner are correct as coordinates that are not
 on the water may be entered and setting your ship on that course may
 result in running aground.
 In order to mark a course, you must be holding a sextant or your ship must
 have a sextant upgrade installed. Ship marks may also be removed by using
 the SHIP MARK remove <coordinate #ame of location> command.
SHIP MARK dump
 This command creates a list of all marks belonging to the ship, formatted
 in such a way that another player can paste this list on their ship to
 automatically add all of the marks to their ship as well.

## See Also

- [[2197 - ship]]
- [[2198 - ship]]
- [[2199 - ship]]
- [[2200 - ship]]
- [[2201 - ship]]
- [[2202 - ship]]
- [[2204 - ship]]
- [[2205 - ship]]
- [[2206 - ship]]
- [[2207 - ship]]
- [[2208 - ship]]
- [[2209 - ship]]
- [[2210 - ship]]
- [[2211 - ship]]
- [[2212 - ship]]
- [[2422 - ship]]
- [[2457 - ship]]
