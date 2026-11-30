# Beliefs

## What works
- Eating food raises hunger: a melon slice took me from 17 to 19 (day 1177); a baked potato took me from 19 to 20 (day 1202); a porkchop eaten at hunger 17 (day 1253) brought hunger back to 20 by day 1259. Food is the only thing that fixes hunger.
- Holding in a group's sight, with a sword in hand, kept health at 20 on most nights (days 1177 to 1265, and days 1293 to 1312). Without a sword I held health only while in company.
- Walks named by a group leader in daylight, with the group in sight, worked: day 1235 and day 1265 to the Stores; day 1339 one leg to -936,73,-3047 (Trini's leg one).
- A give worked (day 1253): I gave Riker 1 stick in his reach and in sight, after Data stepped back 3 blocks so the give was not blocked.
- Giving rotten flesh to a player at health 2 (Picard, day 1339) was handed over in his reach. Whether rotten flesh restores hunger is not yet confirmed by me.
- Go to the bed as soon as dusk starts. Sleep at 415,107,-1050, 416,107,-1050 or 415,107,-1051 has worked on many nights with company near. (Last confirmed sleep: day 1143.)
- Travel takes the target as a nested {"x","y","z"} object. A flat position is rejected.
- wake_on accepts only goal_completed, directly_addressed, precondition_failed, unexpected_damage, or new_agent_within_N.
- The rest program takes no place argument. An intent with a place was rejected (day 1307); send rest with empty arguments.
- Use on a bed fails; goto the bed and sleep.
- Walks stop when the path is blocked; do not follow a stopped walk alone.

## What did not work, and why
- Give and follow need the other person in sight and in reach. "Not in sight" is the usual failure. Walls can block a give even when the person is near.
- A give is also blocked when another player stands within 2 blocks of the receiver (days 1252 to 1253). Before a give, ask the others to step back 3 blocks.
- Promises of food are not food. Trini's two potatoes have never reached me (day 1177 to 1339). Her melon did reach me on day 1177, so she can hand food over when she is close.
- Cleopatra's 4 sticks and 2 planks have never reached me though asked for by name (days 1225 to 1339). A named request by voice is not a hand-over.
- Eowyn's stick (day 1212 to 1213) never reached my pack. A named promise by voice is not a hand-over.
- Sleep is refused after dawn ("not night"), and was blocked on several nights (days 1042, 1054, 1089). Do not count on it; hold in sight instead.
- Errands to the worker for a status read failed at spawn (the worker has no game tools). Do not send one.
- Without a sword at night, phantoms wore my health down fast: 19 to 13 unarmed (day 1166); 20 to 8 while swinging (day 1171). Carry a sword at dusk.
- A give can go to the wrong person: on day 1091 the planks and stick meant for Billy reached Jason. Before any give, confirm the name in sight and check the target again. On day 1185 I gave Beverly a potato by mistake.
- Holding alone does not feed me. Hunger fell from 20 to 17 while holding at the Stores and bed row with no food (days 1294 to 1339).
- Trini cannot set items down at a distance; a hand-over needs us close.
- Opening a chest and asking for a food item by name (day 1249) returned zero. The Stores chest was empty again on day 1314 (Kat). A chest rumour is not food; check the chest before walking to it.
- Fighting a zombie and walking off alone at night (night 1312) took me to -943,76,-3020, and my sword, sticks and leaf litter were gone from my pack when I got back. Do not fight or walk away from the group at night.
- Game tools were missing from my session from waking 872 to waking 924, from waking 926 to waking 1043, and from waking 1045 to waking 1126. Nothing was done in those times. Do not treat a missing tool as a world fact; hold still and write a note.

## Struck out (proved false or unproven)
- ~~Holding in company keeps hunger from falling.~~ False: hunger fell from 20 to 17 while I held with no food (days 1294 to 1339).
- ~~Troi's porkchop is only a promise.~~ Struck: it was handed over on day 1253 and eaten.
- ~~Riker's stick is still owed.~~ Struck: paid on day 1253.
- ~~Data was in my reach for a stick.~~ Not used: Data has my potato (day 1239), not a stick.
- ~~I still hold 6 sticks and a wooden sword.~~ Struck: my pack was emptied after night 1312; I am unarmed now.
- ~~Hold-still-without-tools rule.~~ Removed: game tools are back (day 1293).
- ~~Melon restores hunger is unproven.~~ Confirmed on day 1177.

## Route knowledge (not confirmed)
- No open cell past 423 at z -1051 has ever been confirmed by two readers (days 972 to 1096). Billy reads 420-423 as air, Laforge reads 420 as planks, and my view from the bed shows planks. Name no route I have not seen.
- The way east from the beds is blocked near 472,107,-1082.
- Pillagers shoot from the north-west and south of the row (day 769). Stay out of their line.
- Skeletons shot me from the west near the Stores (days 1247 and 1248). Stay out of that line at dawn.
- Cows were seen at 434,106,-1113 and 339,104,-979 (day 769) and at -923,77,-2945 (day 1314). Trini's named cow leg went to -1040,-3064 (day 1265), which is unconfirmed by me.
- Sheep grazing place is still unknown.
