# API

```js
const api = game.modules.get("dxcufgbs-player-bastions").api;   // also on globalThis.DxcufgbsPlayerBastions
```

| Member | What it does |
| --- | --- |
| `openDashboard()` | Opens the Bastion list |
| `openBastion(entryId, { tab })` | Opens a Bastion's page |
| `openWizard(options)` | Opens the founding wizard (GM) |
| `allBastions()` | The Bastions' journal entries |
| `getBastion(entryOrIdOrActor)` | `{ entry, record, stats, ctx }`, or `null` |
| `ownerActors(entryId)` | The owning characters |
| `siegeHoldout(entryId, forceKeyOrForce)` | `{ days, reason, ... }` for a preset force key (`bandits`, `raiders`, `warband`, `giants`, `dragon`, `company`, `army`) or your own force |
| `act(action, data)` | Runs an action (below). A GM runs it at once; a player's request is sent to the GM's client, which checks the player's rights |
| `runTurn(entryId, options)` | Runs a Bastion turn (GM) |
| `forceEvent(entryId, key)` | Applies one Bastion event (GM) |
| `buildMap(entryId)` | Draws or redraws the battle-map scene (GM) |
| `viewMap(entryId)` | Shows the battle-map scene |
| `mapPlan(entryId)` | The battle map as geometry, in squares |
| `runSelfTests()` | Runs the module's tests (Quench when active, else the built-in runner) |
| `places` | The place list: `list` (every place: `{ id, name, size, region }`), `marks(placeId)` (where it is marked: `[{ sceneId, noteId }]`), `ensureMarked(placeId, opts)` (asks the GM to mark it if it isn't) and `mark(placeId, point)` (GM) |
| `core` | The pure engine: `computeStats`, `holdout`, `quote`, `quoteDispatch`, `advanceTurn`, `fullBuild(location, { rules, catalog, structure })` (everything a site allows, with its stats, gold and food), `RIVER_KEEP` (the reference site), `quests` (the quest board's rolls), the catalog and rules data and more |

## Actions

Every change to a Bastion is an action. **GM** actions need a GM; **owner** actions need a player who owns the Bastion (or the GM).

| Action | Who | Data |
| --- | --- | --- |
| `found` | GM | `{ answers }` (the wizard's answers) |
| `updateRecord` | GM | `{ entryId, changes }` |
| `moveMarker` | GM | `{ entryId, sceneUuid, x, y }` |
| `deleteBastion` | GM | `{ entryId, confirm: "DELETE" }` |
| `planProject` | owner | `{ entryId, opts: { expansionId, kind, size, count, featureId, rush } }` |
| `removeProject` | owner | `{ entryId, projectId }` (only your own unpaid plans; the GM any) |
| `fundProject` | owner | `{ entryId, projectId, amount, actorId, from }` |
| `queueProject` | owner | `{ entryId, projectId, op }`: `add`, `remove`, `up`, `down`, `first`, `last` |
| `hireCrews` | owner | `{ entryId, crews, actorId, from }`: the number of hired crews wanted; `from` is `treasury`, a character, or `free` (GM) |
| `construction` | GM | `{ entryId, projectId, action, extraCrews }`: `start`, `queue`, `pause`, `resume`, `cancel` |
| `finishProject` / `finishAllProjects` | GM | `{ entryId, projectId }` / `{ entryId }` |
| `addSystemFacility` | owner | `{ entryId, uuid, actorId }`: gives a character a dnd5e special facility from a world item or compendium (needs the level and a free slot) |
| `saveSettlement` / `removeSettlement` | GM | `{ entryId, settlement: { id?, name, distance, size } }` / `{ entryId, id }`: the settlements to trade with |
| `requestTradeRoute` | GM | `{ entryId, key, goods, distance }`: a settlement asks for a route now (`distance` in miles for a place off the Bastion's map) |
| `proposeTradeRoute` | owner | `{ entryId, key, goods }`: the owners seek a route with a settlement |
| `tradeRoute` | owner | `{ entryId, routeId, op }`: `accept`, `decline`, `withdraw`, `cancel` |
| `signTradeRoute` | GM | `{ entryId, routeId, from }`: `from` is `treasury` (the setup is paid, the default) or `free` (waived) |
| `rollQuests` | GM | `{ entryId }`: rolls the Adventurers' Guild's board |
| `questOp` | owner | `{ entryId, questId, op }`: `accept`, `decline`, `abandon` |
| `endQuest` | GM | `{ entryId, questId, outcome, goldTo, itemTo, gold }`: `outcome` is `completed`, `failed` or `removed`; `goldTo` `treasury` or `owners`; `itemTo` `vault` or an owner's actor id |
| `pinQuest` | GM | `{ entryId, questId, sceneUuid, x, y }`: pins a quest's place |
| `setInside` | owner | `{ entryId, actorId, inside }`: marks a character as inside or outside the Bastion |
| `saveBastionEffect` / `toggleBastionEffect` / `removeBastionEffect` | GM | `{ entryId, effect: { id?, name, img, description, disabled, changes } }` / `{ entryId, effectId, disabled }` / `{ entryId, effectId }`: see [Bastion Effects](Bastion-Effects) |
| `deposit` / `claimDividend` | owner | `{ entryId, actorId, amount }` / `{ entryId }` |
| `hire` | owner | `{ entryId, guards, servants }` |
| `setPresence` / `chooseMaintain` / `setStanding` | owner | `{ entryId, presence }` / `{ entryId, on }` / `{ entryId, orders }` |
| `sendDispatch` | owner | `{ entryId, method, actorId, orders, gold, distance, slotLevel }` |
| `setDispatchStatus` | GM | `{ entryId, dispatchId, status }` |
| `buy` | owner | `{ entryId, index, actorId, payFrom }` |
| `advanceTurn` | GM | `{ entryId, turns }` |
| `longRest` | the character's owner | `{ actorUuid }`: a long rest the character finished (sent by the module after a dnd5e long rest) |
| `countRest` | GM | `{ entryId }`: "A long rest passed" |
| `startSiege` / `siegeDay` / `endSiege` | GM | `{ entryId, forceKey, force }` / `{ entryId }` / `{ entryId, outcome }` |
| `resolveEvent` | owner | `{ entryId, eventId, choice, count }` |

Actions resolve to `{ ok: true, ... }` or `{ ok: false, reason }`.

## Hooks

All with the module id as prefix, e.g. `Hooks.on("dxcufgbs-player-bastions.postTurn", fn)`. Most pass the Bastion's journal entry first.

| Hook | Arguments |
| --- | --- |
| `founded` | `entry` |
| `projectStateChanged` | `entry, project, from, to` |
| `projectFinished` | `{ entryId, projectId, completed, layoutChanged }` (`projectId` is `null` for Finish all) |
| `tradeRouteRequested`, `tradeRouteAccepted`, `tradeRouteSigned`, `tradeRouteEnded` | `entry, route` (`route.ended` says how it ended) |
| `questsRolled` | `entry, { count, removed, odds, scale }` |
| `questAccepted`, `questEnded` | `entry, quest` |
| `placeMarked` | `{ placeId, sceneId, noteId }`, when the GM marks a place of the place list on a map |
| `postTurn` | `{ entryId, report, event }` |
| `restCounted` | `{ entryId, counted, rests, completed, layoutChanged, turnDue }` (long-rest clock) |
| `dispatchSent` | `entry, ...` |
| `eventRolled`, `eventResolved` | `entry, ...` |
| `merchantArrived`, `visitorArrived` | `entry, ...` |
| `siegeStarted`, `siegeDay`, `siegeEnded` | `entry, ...` |
| `mapBuilt` | `entry, scene, plan` |
| `mapLookChanged` | `{ entryId }` |
| `bastionDeleted` | `{ entryId, name }`, just before a Bastion is deleted |

## Stored data

One journal entry per Bastion, in the module's folder. The Bastion is in the entry's flag `flags.dxcufgbs-player-bastions.record`; the owners' players get Observer. Rooms are native dnd5e facility items on the owners' sheets, flagged with the Bastion's id. The [Bastion Codex](Facilities-and-the-Codex) is a compendium of journal entries with the module's own page types (`facility` and `inhabitant`).

Bastion effects are Active Effects on the owner characters, flagged `bastionEffect`; a quest's pin is a GM-only map note, flagged `questPin`.
