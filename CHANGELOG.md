# Changelog

All notable user-facing changes to FS25 Transaction Log are documented here.

For release notes prior to 1.1.0.0, see the [GitHub releases page](https://github.com/rittermod/FS25_TransactionLog/releases).

## 2.0.0.0-dev.5:
- Fixed the transaction log not being saved with your savegame when certain other mods are installed, such as Soil Compaction.

## 2.0.0.0-dev.4:
- Added a View button in the transaction log (Right Shift + T) that cycles the list between Individual, Day, Month, and Year - the combined views total income and expenses per day, month, or year and show each period's closing balance, so you can compare periods and spot recurring costs at a glance.
- Changed a production's recurring running costs to record which production they came from (the where), as internal groundwork for transaction enrichment. Captured behind the scenes; not shown in the log yet, so no visible change for players.
- Changed automatic water supply for animal husbandries to record the water fill type (the what) and which husbandry the cost came from (the where), as internal groundwork for transaction enrichment. Captured behind the scenes; not shown in the log yet, so no visible change for players.
- Fixed selling at a selling station alongside Precision Farming paying out over and over - the trailer now empties in one go and the sale is credited once. Previously the unload never finished, so the money kept being added until you drove away.
- Fixed a zero-value transaction (e.g. a production selling a 0-value output) creating a throwaway empty batch. No change to the saved or exported log for players.

## 2.0.0.0-dev.3:
- Added the mechanism that will attach a transaction's subject (what) and location (where) at capture, as internal groundwork for transaction enrichment. Not active yet; no change for players.
- Changed buying field inputs (fuel, seed, fertilizer, water, lime) at a buying station to record which input was bought as the transaction's subject, as internal groundwork for transaction enrichment. Captured behind the scenes; not shown in the log yet, so no visible change for players.
- Changed direct sales of a production's outputs (e.g. a bakery selling bread) to record which output was sold and which production it came from, as internal groundwork for transaction enrichment. Captured behind the scenes; not shown in the log yet, so no visible change for players.
- Changed sales at a selling point to record which fill type was sold (e.g. Barley) as the transaction's subject, as internal groundwork for transaction enrichment. Captured behind the scenes; not shown in the log yet, so no visible change for players.
- Changed sales at a selling point to also record where they happened (the selling station's name) alongside the fill type, as internal groundwork for transaction enrichment. Captured behind the scenes; not shown in the log yet, so no visible change for players.
- Changed buying or selling animals at the animal dealer to record which animal was traded (e.g. a Holstein cow) as the transaction's subject, as internal groundwork for transaction enrichment. Captured behind the scenes; not shown in the log yet, so no visible change for players.
- Changed buying or selling a vehicle, tool, or placeable to record which item it was (e.g. a specific tractor or barn) as the transaction's subject, as internal groundwork for transaction enrichment. Captured behind the scenes; not shown in the log yet, so no visible change for players.
- Locked in the shape a transaction's subject (what) will use: a display name, a kind (fill type, animal, or store item), and a best-effort id. This widens the earlier fill-type-only groundwork so future detail can also cover bought/sold vehicles, tools, and placeables. Not populated yet; no change for players.
- Changed batching to keep transactions with a different subject (what) or location (where) in separate groups instead of merging them, and raised the concurrent-batch limit (50 to 512) so the finer grouping cannot force a group to flush early. Not active yet; no change for players.
- Reworked how a transaction's fields are passed at capture (named fields instead of positional order) to prevent mix-ups as more detail is added, as internal groundwork for transaction enrichment. No change for players.
- Changed the save file and network layer to carry what a transaction was about (fill type / animal) and where it happened (placeable), as internal groundwork for upcoming transaction detail. Not populated yet; no change in singleplayer.
- Fixed the transaction log window (Right Shift + T) and comment input failing to open when the mod loads before other Ritter mods.

## 2.0.0.0-dev.2:
- Added a "join a farm" hint in the log for players not in a farm, instead of an empty table.
- Changed the transaction log so players see and export only their own farm's transactions in multiplayer.
- Changed server-side automatic CSV exports to split per farm - one file per farm each day/month/year, so no auto-export file mixes different farms' transactions.
- Changed clearing the transaction log to be admin-only in multiplayer, and clearing now wipes it for every player (handled on the server).
- Changed mod settings to be changeable only by a farm admin in multiplayer; the change is saved on the server and applied to every player's settings menu.
- Changed transaction comments so farm managers can add and edit them in multiplayer, syncing to everyone on that farm.
- Changed Add Comment and Export to be shown only to farm managers in multiplayer (workers no longer see them).
- Fixed mod settings being saved to the wrong folder; a misnamed settings file left by an earlier version is moved to the correct place automatically when you load, with no settings lost.

## 2.0.0.0-dev.1:
- Added the network event layer that will carry transactions between host and clients, as internal groundwork for multiplayer. Not active yet; no change in singleplayer.
- Changed the storage format for the 2.0 line, so transaction logs from earlier versions are not carried over (breaking change).
- Improved transaction types and categories to display in your current game language, instead of the language they were recorded in.
- Changed first load after updating to automatically export your existing log to CSV and start a fresh log (an on-screen message names the exported file).
- Changed each transaction to carry a stable internal id, so saved and exported logs keep their original capture order regardless of how the viewer is sorted (groundwork for multiplayer).
- Changed balance capture, save/load, and settings persistence to run only on the game host/server, as internal groundwork for multiplayer. No change in singleplayer.
- Changed the host to record every farm's transactions and deliver each new entry only to the farm it belongs to, as internal groundwork for multiplayer. Not active yet; no change in singleplayer.
- Changed players joining or switching farms to receive a snapshot of their farm's transaction history, so each player's log matches their own farm, as internal groundwork for multiplayer. Not active yet; no change in singleplayer.

## 1.1.0.1:
- Removed leftover debug loglevel setting to clean up log output.

## 1.1.0.0:
- Transaction Log now supports automatic CSV export on daily, monthly, or yearly intervals configurable in the in-game settings menu. Auto-exports are saved with timestamped filenames (e.g., "auto_20241209" for daily) and include transactions from the time period.
