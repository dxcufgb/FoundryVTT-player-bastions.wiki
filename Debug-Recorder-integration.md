# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional. If Dxcufgb's Debug Recorder isn't installed, or isn't recording, nothing changes. Recordings never contain names, notes, letters, image paths or URLs: only counts, booleans, numbers, document ids and the module's own ids.

**Snapshot**

- **Who and where:** `version`, `isGM`, `responsibleGM`, `activeGMPresent`, `system`, `systemVersion`, `dnd5eBastionsEnabled`, `clockMode`, `calendarModules` (a count), `quench`
- **Settings:** `clock`, `buildPace`, `buildPrice`, `timePrompt`, `payAsYouBuild`, `strictDispatch`, `processSystemTurns`, `houseRuleKeys`, `catalogOverrides` (counts)
- **Rules in use:** `turnDays`, `price`, `pace`, `crewHireCost`, `crewUpkeep`
- **Per Bastion** (by document id): `structure`, `terrain`, `grounds`, `mapGround`, `presence`, `turn`, `restsSinceTurn`, `owners`, `bastionEffects`, `bastionEffectsOn`, `insideMarks` (counts), `features`, `damaged`, `walled`, `projects` (by state), `projectKinds`, `queue`, `crews` (`total`, `used`, `hired`, `over`), `treasury`, `food`, `dispatches` (by status), `tradeRoutes` (by state), `quests` (by state), `eventsPending`, `siege`, `merchant`, `hasMarker`, `hasMap`, `mapSceneExists`, `layoutItems`, `historyEntries`. A record that can't be read shows as `snapshotError` on its own.
- **Other:** `openSheets`
- **Errors:** `errors` = `{counts, last, lastAt}`, with codes such as `action.<name>`, `socket.relay`, `socket.timeout`, `map.build`, `map.refresh`, `effects.sync`

**Breadcrumbs:** `action.run` (the action's name, `ok`, `ms`, `relayed`, `byGM`), `action.unknown`, `socket.relay.send`, `socket.noGM`, `error.caught`, `module.ready`, `founded`, `projectStateChanged`, `postTurn`, `restCounted`, `projectFinished`, `mapBuilt`, `dispatchSent`, `eventRolled`, `eventResolved`, `siegeStarted`, `siegeEnded`, `bastionDeleted`, `tradeRouteRequested`, `tradeRouteAccepted`, `tradeRouteSigned`, `tradeRouteEnded`, `questsRolled`, `questAccepted`, `questEnded`, `placeMarked`
