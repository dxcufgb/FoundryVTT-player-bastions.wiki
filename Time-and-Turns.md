# Time and Turns

## Two clocks

The **Bastion clock** setting decides how time passes at the Bastion:

- **Game clock (days):** with a calendar module (Simple Calendar, Calendaria, Seasons & Stars, Simple Timekeeping and the like), projects move on in Bastion turns as in-game time passes, and the page shows dates.
- **Long rests:** without a calendar module (the default, Automatic, picks this), the Bastion counts the party's long rests instead of days. Each long rest is a day of work on every running project, and the page shows "done after 3 more long rests" and no dates anywhere (a merchant leaves, a dispatch arrives "after 2 long rests"). A Bastion turn comes every 7 rests (the system's turn length).
  - Party members resting within half an hour of each other count as one rest.
  - The GM has an **A long rest passed** button for rests taken off the sheet.
  - A group rest with the system's "Bastion turn" box ticked also runs a turn.

## Bastion turns

The module wraps the system's Bastion turn: the GM's dnd5e **Bastion Turn** button runs this module's part too (setting **Also on the system's Bastion Turn button**). The **When time passes** setting decides what happens when in-game time passes a turn: nothing, ask the GM, or run the turn.

A turn:
- moves projects on (with the game clock) and starts queued ones as crews come free;
- turns finished rooms into dnd5e basic facility items on the owners' sheets and runs the system's facility orders;
- lets trade routes pay (or lapse, or be raided) and a settlement ask for a new one: see [Trade Routes](Trade-Routes);
- takes untaken quest offers off the board and, with **Roll for quests every turn**, rolls the board again: see [Quest Board](Quest-Board);
- pays income and upkeep, buys food with the treasury when the stores run dry (and lets people leave if it can't): see [Industries, Food and Sites](Industries-Food-and-Sites#food); counts neglect while the owners are away without orders;
- rolls a Bastion event: all 11 DMG Bastion events, with decision buttons in the chat card;
- brings merchants, who pay market fees into the treasury, and visitors;
- ends with a summary card in the chat.
