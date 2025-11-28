---
helpfile_number: 2334
title: "HEALING"
exported: 2025-11-09 08:30:44
last_updated: "Tue Nov  7 17:26:12 2023"
---
[2334 ] HEALING
Last Updated [Tue Nov  7 17:26:12 2023]

## NAME

healing - all characters in Alyria passively regenerate over time

## SYNOPSIS

be.

## DESCRIPTION

 Most things in Alyria passively regen over time.
 
 Hit Point Regeneration:
  Hit Point regeneration is constrained by a character's maximum HP regen, which is calculated as:
  - The baseline is 350;
  - +hp-regen-max;
  - +(Fast Healing skillpower);
  - +(100 if good in a Sanctified room;
  - +(Bless skillpower);
 
  Possible exceptions:
  - Characters that are stunned regen 1hp/tick.
  - Characters that are incapacitated regen -1hp/tick (closer to death).
  - Characters that are in no-regen rooms heal 0hp/tick.
  - NPCs can be set to not regen passively.
 
  The baseline healing amount is the greater of: 5, OR ((max hp - current hp) / [15 - (Vitality / 2)]).
  In Anomalous-regen rooms (within the Sigil Underground), Courage dictates HP regen instead of Vitality.
  - +[fast healing%]/100;
  - *2 if good in a Sanctified room;
  - *2 in a high-regen room;
  - /2 in a low-regen room;
  - *2 if sleeping, *1 if resting, /3 if fighting, /2 otherwise;
  - /4 if Poisoned;
  - /6 if Plagued;
  - /2 if Hasted (Halflings have Zeal)
  - if on healing furniture, +[furniture healing modifier%]/100;
  - if in fire and Lava Walking, +[lava walk bonus];
  - if underwater a Sahuagin or Otolithic Growthed, and chance(st*10/max st), +((level/10) + 8);
  - *(hp-regen-percent / 100);
  - +hp-regen;
  - +bathe bonus, if affected by it
  - Finally constrained to the hp-regen-max, noted above.
 
 Spell Point Regeneration:
 Hit Point regeneration is constrained by a character's maximum HP regen, which is calculated as:
  - The baseline is 350;
  - +hp-regen-max;
  - +(Fast Healing skillpower);
  - +(100 if good in a Sanctified room;
  - +(Bless skillpower);
 
 
  - The maximum amount of SP that can be regenerated is as follows:
    - The baseline is 250;
    - +sp-regen-max;
    - +125 if in a sanctified room and not evil;
    - +(meditation skillpower) if chance(meditation% + knowledge).
  - Characters that are in no-regen rooms heal 0sp/tick.
  - Characters that are stunned regen 0sp/tick.
  - NPCs can be set to not regen passively.
  
  - The baseline SP regen amount is as follows: the greater of 5, or ((max sp - current sp) / [15 - (14, if sanity <= 4,
                      13, if sanity <= 7,
                      12, if sanity <= 9,
                      11, if sanity <= 12,
                      10, if sanity <= 14,
                      9, if sanity <= 16,
                      8, if sanity <= 18,
                      7, if sanity <= 20,
                      6, if sanity <= 21,
                      5, if sanity <= 23,
                      4, if sanity <= 25)]). The amount is then modified by:
  - *[between 0.66 and 1.22], dependent on moon phases (new moons is lower, full higher);
  - *2, if good and in a sanctified room;
  - *3 if sleeping, *1 if resting, /3 if fighting, /2 otherwise;
  - /2 if a non-sahuagin who is underwater;
  - *3 in a fast-regen room;
  - /2 in a slow-regen room;
  - *1.72 if affected by meditation, if chance (meditation% + knowledge)
  - /4 if poisoned;
  - /4 if plagued;
  - +[furniture healing modifier%]/100, if on healing furniture;
  - *1.05 if a Vandyne follower in an illuminated room
  - +(amulets of spell-points bonus)
  - *(sp-regen-percent / 100);
  - +sp-regen;
 - Finally constrained to the sp-regen-max, noted above.

## See Also

- [[1825 - famine]]
- [[1721 - sanctify]]
- [[1114 - sit]]
 rest - rest on an object, or the ground
 sleep - sleep on an object, or the ground
 stand - stand on an object, or the ground
 wake - wake up from a sleeping position, or wake another up
- [[1529 - plague]]
- [[1530 - poison]]
- [[2224 - zeal]]
- [[1521 - haste]]
- [[2081 - otolithic growth]]
- [[1934 - bathe]]
- [[2325 - glory of the seelie]]
- [[1948 - religious spells]]
- [[1941 - illumination]]
- [[1354 - meditation]]
- [[1351 - fast healing]]
- [[1080 - phases of the moon]]
- [[1136 - drink]]
 eat - nourish your character with food or a pill
 fill - fill an empty container or lamp with liquid
 empty - empties a container filled with liquid
- [[1522 - heal]]
- [[2402 - chlorophyllic tendencies]]
- [[2514 - lunar independence]]
- [[2524 - home on the range]]
- [[2946 - anomalous regeneration]]
