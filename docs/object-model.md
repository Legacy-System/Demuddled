# Shared Object Model

## Core root tables

The core runtime object is `Legacy`. It is created or reloaded by `Legacy_Load()` in the main package.

At startup, the loader initializes these long-lived namespaces:

- `Legacy.Rift`
- `Legacy.CT`
- `Legacy.Curing`
- `Legacy.NDB`
- `Legacy.Runes`
- `Legacy.Room`
- `Legacy.Q`
- `Legacy.Settings`
- `Legacy.Extras`

The loader also creates a character-specific table keyed by the current character name:

- `Legacy[gmcp.Char.Status.name]`

This per-character table is where transient character stats are stored, including class resource values and a normalized vitals snapshot.

## Persistent vs runtime state

The repository consistently separates state into two layers:

### Runtime feature tables

Feature logic, helper functions, caches, and transient lists live directly under `Legacy`.

Examples:

- `Legacy.Basher.Targets`
- `Legacy.Trades.Conjuration.Items`
- `Legacy.UI.WhoHereContainer`
- `Legacy.Curing.Affs`

### Persistent settings tables

User configuration and saved package options live under `Legacy.Settings`.

Examples:

- `Legacy.Settings.Basher.useRage`
- `Legacy.Settings.UI.borderColor`
- `Legacy.Settings.Trades.Milling.Inks`
- `Legacy.Settings.Curing.precacheCount`

As a rule of thumb, if a value looks like something a player would intentionally configure, it usually belongs under `Legacy.Settings`.

## Per-character profile object

`Legacy_Stats.lua` continuously updates `Legacy[gmcp.Char.Status.name]` with derived data from GMCP.

Common fields include:

- `class`
- `wepspec`
- `Vitals.Health`
- `Vitals.Mana`
- `Vitals.Willpower`
- `Vitals.Endurance`
- `Vitals.hpPer`
- `Vitals.mpPer`
- `Vitals.wpPer`
- `Vitals.epPer`
- class-specific resources such as `rage`, `kai`, `stance`, `wrath`, `devotion`, `voice`, `form`, and others when present in GMCP charstats

Other packages depend on this table instead of parsing GMCP repeatedly. Basher is the clearest example because it checks `Legacy[gmcp.Char.Status.name].Vitals` and class resources such as `rage` during attack selection.

## Package extension pattern

Optional packages add their own branches onto the shared root:

- Basher: `Legacy.Basher` and `Legacy.Settings.Basher`
- Legacy UI: `Legacy.UI` and `Legacy.Settings.UI`
- Trades: `Legacy.Trades` and `Legacy.Settings.Trades`

Each setup function is responsible for creating its namespace if it does not exist yet.

## File ownership pattern

The repository is organized so that each object category has a predictable home:

- aliases mutate settings, issue commands, or print clickable configuration UIs
- scripts create tables, define functions, and register event handlers
- triggers react to incoming game text or package lifecycle events
- timers run periodic maintenance or update checks

That separation is important when tracing behavior:

- if you need to know where a table comes from, start in `src/scripts/`
- if you need to know how a player changes a setting, start in `src/aliases/`
- if you need to know why behavior fires on specific text, start in `src/triggers/`

## Persistence and disk layout

The core package persists state into Mudlet's home directory under a `Legacy/` folder. The loader creates supporting directories such as:

- `Legacy/NDB`
- `Legacy/NDB/Characters`
- `Legacy/Downloads`
- `Legacy/ClassTrack`
- `Legacy/Fight Logs`

The main saved table is loaded from and saved to `Legacy/Legacy.lua` inside Mudlet's home directory, not this repository.