# Legacy Demuddled Technical Documentation

This documentation describes the repository in terms of the runtime objects it creates, the folder layout that owns those objects, and the configuration surfaces exposed through aliases, scripts, triggers, and timers.

## Documentation map

- `object-model.md`: shared runtime model for `Legacy`, `Legacy.Settings`, and per-character state.
- `source-map.md`: where to find major features in the repository.
- `alias-reference.md`: verified alias regexes, examples, and the object branches they mutate.
- `script-trigger-reference.md`: verified script and trigger registration surfaces, grouped by package.
- `packages/legacy-core.md`: the main `Legacy V2.0` package.
- `packages/legacy-subsystems.md`: deeper object-level map for Curing, NDB, Rift, Runes, and Settings.
- `packages/basher.md`: autonomous hunting, target lists, rage configuration, and gold tracking.
- `packages/legacy-ui.md`: UI containers, chat box handling, and display settings.
- `packages/trades.md`: trade skill state, per-skill settings, and setup behavior.

## Repository layout

The workspace is split into Mudlet package directories:

- `Legacy V2.0/`: the core package. It builds the global `Legacy` object, loads saved state, and owns the largest set of aliases, scripts, triggers, and timers.
- `Basher/`: adds autonomous PvE logic under `Legacy.Basher` and `Legacy.Settings.Basher`.
- `Legacy UI V2.0/`: adds UI state and Geyser/Adjustable containers under `Legacy.UI` and `Legacy.Settings.UI`.
- `Trades/`: adds trade skill helpers under `Legacy.Trades` and `Legacy.Settings.Trades`.

Each package follows the same Mudlet-oriented structure:

- `src/aliases/`: user commands and clickable configuration helpers.
- `src/scripts/`: object creation, setup, and reusable logic.
- `src/triggers/`: line- and event-driven behavior.
- `src/timers/`: periodic tasks, only present where needed.
- `*.json`: Mudlet manifest files that register top-level objects inside each folder.

## Runtime pattern

All optional packages extend the shared `Legacy` table created by `Legacy V2.0`.

- Core state lives under `Legacy`.
- Persistent configuration lives under `Legacy.Settings`.
- Character-specific runtime state lives under `Legacy[gmcp.Char.Status.name]`.
- Optional packages attach their own namespaces such as `Legacy.Basher`, `Legacy.UI`, and `Legacy.Trades`.

The installer script in the core package also acts as the package loader. When Mudlet imports optional packages, `Legacy_Install.lua` schedules the matching setup function:

- `Trades_Setup()` for Trades
- `Basher_Setup()` for Basher
- `UI_Setup()` for Legacy UI

That means the optional packages assume the core `Legacy` object already exists.

## What this docs set focuses on

This is not a user guide for every command. It is a technical map of:

- which Lua tables exist at runtime,
- which files own those tables,
- which alias/config objects mutate those tables,
- and where to look when extending or debugging a feature.