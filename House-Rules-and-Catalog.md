# House Rules and Catalog

**Configure Settings → Module Settings → House rules and catalog → Edit** (GM). The window has two JSON boxes, one for the rules and one for the catalog. Only write the keys you change; everything else keeps its default.

- **Rules**, e.g. `{"costMult": 1.5, "turnDays": 14}`.
- **Catalog**, e.g. `{"chapel": {"cost": 800}, "rookery": {"disabled": true}}`. An entry with a new id and a `name` adds an expansion of your own. The window lists every expansion id.

## Seeing the defaults

The window scrolls (Save stays at the bottom) and shows, read-only:

- **Default rules:** every number the module uses.
- **Rules in use:** the defaults with your house rules and the Build pace and Prices settings applied: the numbers actually in effect.
- **Default catalog:** every expansion, by id.

Each of these, and the catalog in use, downloads as a JSON file, and each box has **Download these** for your own overrides. **Load a file** puts a JSON file you edited into either box (after checking it is valid JSON); **Save** keeps it.

## Useful keys

| Key | Default | Meaning |
| --- | --- | --- |
| `turnDays` | the system's turn length | days in a Bastion turn |
| `costMult` | 1 | multiplies every project's cost |
| `price` | from the Prices setting | `{ scale, power }`: price = scale × price^power |
| `pace` | from the Build pace setting | `{ scale, power }`: days = scale × days^power |
| `crewHireCost`, `crewUpkeep` | from the Prices setting | hiring a building crew, and its upkeep a turn |
| `maxHiredCrews` | 4 | building crews the party can hire |
| `maxExtraCrews` | 5 | extra crews one project can take |
| `extraCrewCostPct` | 0 | surcharge per extra crew on a project |
| `rushCostMult`, `rushTimeMult` | 1.5, 0.67 | a rushed project's cost and time |
| `repairMult` | 0.5 | a repair's share of the building's cost and time |
| `cancelRefundPct` | 50 | share of the spent gold given back on cancelling |
| `guardUpkeep`, `servantUpkeep` | 7, 1 | upkeep a turn |
| `dividendPct` | 25 | share of a turn's profit paid out to the party as a dividend |
| `workerWage` | 1 | GP a turn each worker is paid (industries) |
| `gemsMult` | 1.25 | how much more a Mine pays with gems |
| `surplusSaleMult` | 2 | income multiplier while a Quarry or Lumber Camp sells its surplus |
| `merchantVisitGold`, `merchantMarketMult` | 10 / 30 / 75 / 150, 1 / 2 / 4 | market fees a visiting merchant pays by tier, and the multiplier by market (Square, Hall, Town) |
| `questSlots`, `questOddsSmall`, `questOddsFull`, `questOddsPerLevel` | 9, 0.07, 0.68, 0.02 | places on the quest board, and the chance each gets a quest (small to fully built Bastion, plus a little per guild level above the first) |
| `questOfferTurns`, `questDifficulty`, `questGold`, `questGoldTier`, `questItemChance`, `questItemRarity`, `questMiles`, `questMaxMiles` | | how long offers stay, difficulty rolls, gold and its tiers by party level, item chances and rarities, and the distance of wild quests: see [Quest Board](Quest-Board) |
| `tradeMaxMiles`, `tradeRequestTurns` | 150, 3 | how far a settlement can be and still ask for a route, and how many turns an offer waits: see [Trade Routes](Trade-Routes) |

Download the default rules for every other key.
