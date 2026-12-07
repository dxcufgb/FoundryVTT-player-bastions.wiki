# Trade Routes

Trade routes are contracts with other settlements, always both ways: the Bastion sends goods and is paid in gold every turn (timber, cloth, wine, ore, spices), or the settlement sends food every day (grain, livestock) and the Bastion pays gold for it. They have a tab of their own on the Bastion page, **Trade Routes**, next to **Trade**.

## What you need

A **Trading Post**. Without one nobody asks and none can be sought, and players don't see the tab (the GM does, with a note). Each Trading Post (build up to five) handles three routes and earns 10 GP a turn in fees; the Trading Company handles two more.

One settlement can keep several routes at once, more the bigger it is: 3 for a hamlet, 6 for a village, 9 for a town, 12 for a city and 15 for a metropolis. The settlements list shows how many each has.

## Settlements

The GM keeps a list of settlements per Bastion under **Settlements to trade with** (name, distance in miles, size; a signpost icon when the size isn't known). Those, the Bastion's own settlement, map notes within 150 miles of its marker and the [place list](#the-place-list) can ask for a route at a turn. The GM can also make one ask now with **New request**.

Bigger and farther settlements and rarer goods pay more. Food comes at 30 a day from a village, 48 from a town and 75 from a city, and the Bastion pays 60% of the price of food bought when the stores run dry (as upkeep; a raided delivery isn't paid for).

## From request to contract

1. A settlement **asks for a route**. The owners **Accept** or **Decline** it on the tab; an unanswered or unsigned offer lapses after 3 turns.
2. The owners can also **Seek a route** with any listed settlement themselves: they pick the goods, and it starts as accepted.
3. Accepting means the party travels there to sign. With [Dxcufgb's Quest Log](https://github.com/dxcufgb/FoundryVTT-quest-log/wiki) active, accepting adds a side quest to travel there and sign, and signing completes it (an unsigned offer that lapses fails it).
4. The GM **signs the contract**: the setup is paid from the treasury, or waived (**Signed at no cost**).
5. An active route pays every turn. It can be cancelled (the setup isn't refunded). Caravans can be raided in dangerous land and stop in a siege.

## The place list

The world setting **Place list** (on by default) adds 175 towns, cities, villages and other settlements of Faerûn to every Bastion's settlements.

- A place counts as **marked** when a map note with its name stands on any scene. The module finds those by itself, and again whenever notes change.
- Wherever the GM uses a place that isn't marked, the GM is asked to mark it: pick the scene, go there and click its spot. A map note with its name and its size's icon is placed.
- That happens when founding a Bastion (the settlement's name field offers the list; a place fills its size, and its distance once it is on the Bastion's map), when adding a settlement to trade with (**From the place list**), and when making a settlement ask for a route.
- Places marked on the Bastion's own map have their distance measured from its marker. Random trade requests and quests only go to those, and the tab lists them within reach.
- A place off the Bastion's map can still be asked for a route: the GM types its miles in.

Turn the list off with **Place list → Off** in [Settings](Settings).
