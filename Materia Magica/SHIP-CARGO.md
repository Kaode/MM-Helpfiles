---
helpfile_number: 2204
title: "SHIP-CARGO"
exported: 2025-11-09 08:26:40
last_updated: "Tue Nov  7 17:27:19 2023"
---
[2204 ] SHIP-CARGO
Last Updated [Tue Nov  7 17:27:19 2023]

## NAME

ship-cargo - covers purchase and management of ship's cargo

## SYNOPSIS

 ship cargo
 ship cargo dump <cargo resource type> <amount>
 ship salvage
 shop cargo list
 shop cargo default <inventory #> <quantity to buy up to>
 shop cargo buy

## DESCRIPTION

 SHIP CARGO
 Displays the ship's cargo manifest, which shows what cargo is currently
 stored on the ship. The information shown includes units of cargo listed by
 resource type as well as the weight of the cargo on the ship. The more and
 heavier the cargo, the more reduced the ship's top speed may become, or in
 the case of steam ships, the more fuel you may burn to move the ship.
 SHIP CARGO DUMP <cargo resource type> [<amount>]
 If you need to dump your ship's cargo for whatever reason, you may use the
 SHIP CARGO DUMP command. This will dump any amount of cargo you specify (or
 all of that type of cargo, if not specified) into the ocean. Dumped cargo
 is not retrievable.
 SHIP SALVAGE
 When a ship that is carrying cargo is destroyed, some of the cargo may be
 left behind in the form of a large steamer trunk floating in the water,
 possibly along with other debris left from the destruction. The cargo that
 is left behind may be salvaged into your ship's holds by using the SHIP
 SALVAGE command in the same room as the trunk. There must be enough room in
 your ship's holds to contain the contents of the trunk.
 SHOP CARGO LIST
 Displays a list of purchasable ship cargo and the default amount the
 player wishes to purchase from a Trader merchant.  This list is displayed
 in actual units wanted aboard the ship and a cargo buy will calculate
 according to the amount of an item purchased when buying one unit of
 the item from a cargo trader.
 SHOP CARGO DEFAULT <inventory #> <quantity to buy up to>
 This command sets the maximum number of a material to automatically
 purchase for a particular ship.  The maximum default amount for any
 single item is 4999.  The inventory number is the item's list order
 number in the shop list at the cargo trader. Set the default number
 to the number of items the ship should carry in its cargo, ignoring
 the differences for items that come in packages of more than one unit.
 Example: A small keg of black powder is item 1 on the shop list.
 To set a cargo default for this item, enter SHOP CARGO DEFAULT 1 200
 to purchase up to 200 of this item for your ship.
 SHOP CARGO BUY
 Purchases all items in the ship cargo list up to the default amount
 specified.  This command will purchase items in the order they appear in
 the shop's purchasing list.  If the ship already has at least as many
 of an item as specified on the default list, it will not purchase any
 more of those items. Items purchased cannot exceed the amount or weight
 limits of a ship's hold and it is up to the player to balance their
 default cargo amounts accordingly.
 Shop cargo manifests are specific to a ship and require a ship's title in
 hand to manage cargo defaults. Each ship's default cargo list must be
 set by the ship's captain at a shipyard's resource trader.  A ship's
 default cargo list will be transferred with the ship in the event that it
 is sold to another player.

## See Also

- [[2197 - ship]]
- [[2198 - ship]]
- [[2199 - ship]]
- [[2200 - ship]]
- [[2201 - ship]]
- [[2202 - ship]]
- [[2203 - ship]]
- [[2205 - ship]]
- [[2206 - ship]]
- [[2207 - ship]]
- [[2208 - ship]]
- [[2209 - ship]]
- [[2210 - ship]]
- [[2211 - ship]]
- [[2212 - ship]]
- [[2422 - ship]]
- [[1137 - shop]]
- [[2457 - ship]]
