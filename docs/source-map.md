# Source Map

## Top-level packages

## `Legacy V2.0`

The core package owns the shared runtime object and most of the base systems.

Important locations:

- `src/scripts/Legacy.lua`: creates the `Legacy` root object and loads persisted state.
- `src/scripts/Legacy_Install.lua`: reacts to package downloads/imports and schedules optional package setup.
- `src/scripts/Legacy_Stats.lua`: builds the per-character stats snapshot.
- `src/aliases/`: high-level command groups for Targetting, Curing, NDB, Rift, Runes, Settings, Class Tracking, and Misc.
- `src/triggers/`: event handlers for login, prompts, room parsing, curing, NDB, tattoos, runes, and other core systems.
- `src/timers/`: background maintenance such as update checks.

Core subsystem deep dive:

- `src/aliases/Curing/`, `src/scripts/Curing/`, `src/triggers/Curing/`: `Legacy.Curing` and `Legacy.Settings.Curing`
- `src/aliases/NDB/`, `src/scripts/NDB/`, `src/triggers/NDB/`: `Legacy.NDB` and `Legacy.Settings.NDB`
- `src/aliases/Rift/`, `src/scripts/Rift/`: `Legacy.Rift`
- `src/aliases/Runes/`, `src/triggers/Runes/`: `Legacy.Runes`
- `src/aliases/Settings/`: package-wide settings and prompt controls

## `Basher`

Basher owns PvE automation and its supporting configuration.

Important locations:

- `src/scripts/Basher.lua`: setup, targeting, attack dispatch, rage logic, flee logic.
- `src/aliases/`: hunting commands and target list manipulation.
- `src/aliases/Config/`: per-class attack strings, rage thresholds, flee settings, and non-rage shieldbreak configuration.
- `src/aliases/Gold Tracker/`: group gold accounting and split helpers.
- `src/triggers/`: battle flow, class switching, gold tracking, shield state, and output rewrites.

## `Legacy UI V2.0`

Legacy UI owns display containers and UI-specific settings.

Important locations:

- `src/scripts/UI_Setup.lua`: creates Geyser and Adjustable containers and default UI settings.
- `src/scripts/Chat_Box_Messages.lua`: chat message routing and display logic.
- `src/scripts/Settings_box.lua`: UI settings display.
- `src/aliases/Change_border_color.lua`: mutates the active border color.

## `Trades`

Trades owns helper tables for multiple crafting and gathering skills.

Important locations:

- `src/scripts/Trades_Setup.lua`: creates `Legacy.Trades` and `Legacy.Settings.Trades` branches.
- `src/aliases/`: trade-specific commands, with skill folders for Conjuration, Extracting, Milling, and Tarot.
- `src/triggers/`: skill-specific output handling for Augmentation, Conjuration, Milling, and Tarot.

## Folder-to-object relationship

In most cases the folder names mirror the object tree they modify.

Examples:

- `Legacy V2.0/src/aliases/NDB/` primarily affects `Legacy.NDB` and `Legacy.Settings.NDB`.
- `Legacy V2.0/src/triggers/Curing/` primarily affects `Legacy.Curing` and `Legacy.Settings.Curing`.
- `Basher/src/aliases/Config/` primarily affects `Legacy.Settings.Basher`.
- `Trades/src/triggers/Conjuration/` primarily affects `Legacy.Trades.Conjuration` and `Legacy.Settings.Trades.Conjuration`.

When documenting or extending a feature, this naming convention is usually the fastest way to find the owning code.