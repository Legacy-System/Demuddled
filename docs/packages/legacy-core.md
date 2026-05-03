# Legacy V2.0

## Purpose

`Legacy V2.0` is the core package. It is responsible for:

- creating the shared `Legacy` object,
- loading and saving persistent state,
- exposing the base command and trigger set,
- and bootstrapping optional packages when they are imported.

Without this package, the other packages in the repository do not have a stable root object to extend.

## Core objects

The loader initializes these major branches:

- `Legacy.Rift`: rift-related state and helpers.
- `Legacy.CT`: class tracking state, enemy tables, and timers.
- `Legacy.Curing`: afflictions, defenses, priority data, lust state, and curing settings.
- `Legacy.NDB`: name database tables, hidden flags, enemy caches, and character lookup state.
- `Legacy.Runes`: rune-related state, including `smudgelist`.
- `Legacy.Room`: room-related state.
- `Legacy.Q`: queue-related helpers.
- `Legacy.Settings`: persistent configuration root.
- `Legacy.Extras`: downloaded extras loaded by the installer.
- `Legacy.Vinfo`: version/update metadata used by the installer.

## Per-character object

`Legacy_Stats.lua` writes a normalized profile into `Legacy[gmcp.Char.Status.name]`.

This profile stores:

- the current class,
- weapon specialization for warrior classes,
- normalized vitals percentages,
- and class-specific resources parsed from GMCP charstats.

Other packages should treat this profile as the canonical place for character-specific runtime data.

## Settings branches

The loader explicitly creates and seeds several settings branches:

- `Legacy.Settings.Curing`
- `Legacy.Settings.Curing.SS`
- `Legacy.Settings.NDB`

Known core settings include:

- `Legacy.Settings.Curing.precacheCount`
- `Legacy.Settings.Curing.SS.Settings`
- `Legacy.Settings.NDB.tempHL`
- `Legacy.Settings.ignoreUpdates` when update prompts are evaluated

Additional settings are created deeper in the feature folders under aliases, scripts, and triggers.

## Bootstrapping behavior

`Legacy_Install.lua` acts as the integration point for downloaded packages and data files.

Its responsibilities include:

- loading downloaded announcement text into `Legacy.Announcement`
- loading downloaded version metadata into `Legacy.Vinfo`
- loading downloaded extras into `Legacy.Extras`
- scheduling optional package setup when `Trades.mpackage`, `Basher.mpackage`, or `Legacy UI.mpackage` is imported

That makes `Legacy_Install.lua` the file to inspect when optional packages are not initializing after import.

## Source layout

### Aliases

The root alias manifest only exposes `Targetting`, which maps `st <target>` to the targeting logic. Most of the real alias surface is split into subfolders:

- `Class Tracking/`
- `Curing/`
- `Misc/`
- `NDB/`
- `Rift/`
- `Runes/`
- `Settings/`

Those folders are the best starting point for user-facing configuration and command entry points.

For a deeper map of the core subsystems and a verified command reference, see:

- `docs/packages/legacy-subsystems.md`
- `docs/alias-reference.md`

### Scripts

Important root scripts:

- `Legacy.lua`: root object creation and persistence load.
- `Legacy_Install.lua`: import/update integration.
- `Legacy_Stats.lua`: character snapshot generation.

Additional behavior lives in subfolders for:

- `Class Tracking/`
- `Curing/`
- `Misc/`
- `NDB/`
- `Queueing/`
- `Rift/`

### Triggers

The root trigger manifest exposes `Login`, which reacts to lifecycle text such as `onLoad` and announcements. The rest of the trigger behavior is distributed into folders for:

- `Class Tracking/`
- `Curing/`
- `Gags/`
- `Misc/`
- `NDB/`
- `Party Target Follow/`
- `Prompt/`
- `Room/`
- `Runes/`
- `Tattoos/`

### Timers

The timer manifest contains:

- `Check for Updates`: active, runs every 30 minutes.
- `Double checking everything is loaded`: currently disabled.

## How to navigate the core package

Use this package when you need to answer one of these questions:

- Where is the `Legacy` root created?
- Where is persistent state loaded or saved?
- Where does a core subsystem such as Curing or NDB keep its tables?
- Which file loads optional packages?

Start in `src/scripts/` for object creation, then move to the matching alias or trigger folder for behavior and configuration.