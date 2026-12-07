# Quest Board

An **Adventurers' Guild** puts a **Quest Board** tab on the Bastion page: odd jobs the party can take, with a giver, a place, a difficulty and a reward. Players see the tab once the Bastion has a guild (or a quest); the GM always sees it.

## The Adventurers' Guild

A building in the Trade and income group with three levels: **Notice board and hiring desk**, **Hiring hall** and **Adventurers' guildhall**. It needs workers (2, 5, then 9: beds, food and wages), and its cut of every contract (10, 24, then 40 GP a turn) pays for them with a little to spare. See [Industries, Food and Sites](Industries-Food-and-Sites).

## The board

The GM's **Roll for quests** fills up to 9 places on the board, less the quests the party has already taken. Each place gets a quest with a chance that grows with the size of the Bastion:

- A Bastion with only its first building has nothing about half the time and almost never more than three quests.
- A fully built one almost always has quests, and more than five about two times in three.
- Each guild level above the first adds a little.

Offers nobody takes leave the board after 2 turns (3 with a hiring hall), and a new roll replaces them. Nobody posts quests while the Bastion is under siege. The world setting **Roll for quests every turn** rolls the board at the end of every Bastion turn; with it off, the GM rolls by hand. The tab shows the odds behind the last roll.

## Quests

Escorts, fetching and delivering orders, beast and outlaw bounties, lost items, rescues, lairs to clear, guard duty, investigations, scouting, heirlooms, reagents and messages. Each has:

- a **giver**, and a **place**: one of the Bastion's settlements within reach (the nearest one when none is), or a spot in the wild some miles off in a compass direction, by the Bastion's terrain;
- its own **difficulty**: trivial, easy, moderate, hard or deadly, rolled on its own and never from the Bastion's size;
- **gold** that grows with difficulty and with the party's level (levels 1–4, 5–10, 11–16, 17–20);
- for easy quests and harder, a **chance of an item**, rolled from the item compendiums when the quest is done: a potion or scroll for easy ones, up to rare at levels 1–4 for deadly ones, one rarity higher for each level band above. Only deadly quests reach legendary.

## Taking and finishing quests

- **Owners** take (**Take this quest**), turn down (**Turn it down**) or give up (**Give up the quest**, which counts as failed) quests.
- **The GM** marks a taken quest **Quest completed** (the gold goes to the owners in equal shares or to the treasury; an item to a character or the Bastion's vault) or **Quest failed** (nothing is paid), or removes it from the board.
- With [Dxcufgb's Quest Log](https://github.com/dxcufgb/FoundryVTT-quest-log/wiki) active, a taken quest becomes a side quest there and closes with it.

## Map pins

A quest's place is pinned on the map for the GM only (a note only the GM sees, with a journal page of the quest, in a folder called **Bastion Quests**):

- a wild place at its miles and direction from the Bastion's marker;
- a settlement beside its map note, or a note of the same name on any scene.

When the place can't be found, a dialog asks for the scene, goes there and places the pin where the GM clicks. **Pin its place on a map (GM only)** does the same by hand. Deleting the Bastion removes its pins.

Every number here is a [house rule](House-Rules-and-Catalog): `questSlots`, `questOddsSmall`, `questOddsFull`, `questOddsPerLevel`, `questOfferTurns`, `questDifficulty`, `questGold`, `questGoldTier`, `questItemChance`, `questItemRarity`, `questMiles` and `questMaxMiles`.
