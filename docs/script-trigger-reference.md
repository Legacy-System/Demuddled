# Script and Trigger Reference

This reference covers the registered script and trigger surfaces in the repository. It is intended to answer two technical questions:

- where a package's runtime behavior is registered,
- and whether that behavior is owned by a script, a trigger, or a script that internally registers event handlers.

## How to read this file

The repository uses three common behavior patterns:

- manifest-registered scripts in `scripts.json`
- manifest-registered text triggers in `triggers.json`
- event handlers created inside scripts with `registerAnonymousEventHandler(...)`

The last case matters because several systems feel like trigger-driven logic while actually being owned by a script file.

## Legacy V2.0

### Root scripts

Verified root scripts from `Legacy V2.0/src/scripts/scripts.json`:

- `Legacy`: root object creation and persistence loading.
- `Legacy_Install`: package import/update integration.
- `Legacy_Stats`: per-character profile and vitals snapshot generation.

### Root triggers

Verified root trigger from `Legacy V2.0/src/triggers/triggers.json`:

- `Login`: reacts to `onLoad` and announcement text, negotiates GMCP support, seeds initial config, and raises `LoggedIn`.

### Major script subfolders

Key script groupings under `Legacy V2.0/src/scripts/`:

- `Curing/`: affliction state, cures, priorities, defense tracking, and swap logic.
- `NDB/`: currently small, but owns the `Unhide` script and NDB support logic.
- `Rift/`: Rift inventory normalization from GMCP.
- `Class Tracking/`: class-tracking support scripts.
- `Misc/`: package-level support helpers.
- `Queueing/`: queue-related logic.

Verified Curing root script registrations:

- `CuringSwaps`
- `Aff Gained`
- `Aff Remove`
- `Legacy Aff Prompt`
- `Prioing Functions`
- `Affliction Prio List Reset`
- `Active cures`

Verified NDB script registrations:

- `Unhide`

Verified Rift script registration:

- `RiftCheck()`

### Major trigger subfolders

The core package pushes most text parsing into nested trigger folders. Important groups include:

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

Important nested trigger groups under `Curing/` include:

- `Active Cures/`
- `Curing Priorities/`
- `Curing Status/`
- `Curing stopwatches/`
- `Defenses/`
- `Force Predict/`
- `Lust/`
- `Misc/`
- `gags/`

Important nested trigger groups under `NDB/` include:

- `City Enemy Charge List/`
- `Honours/`
- `Qwhom/`

### Ownership notes

Representative ownership examples:

- `Aff_Gained.lua` is a script, but it internally registers `gmcp.Char.Afflictions.Add` handlers and mutates `Legacy.Curing.Affs`.
- `RiftCheck().lua` is a script, but it owns the `gmcp.IRE.Rift` event path and rebuilds `Legacy.Rift` tables.
- NDB parsing of qwho, honours, and charge-list output is trigger-driven, so parser defects usually live in trigger folders rather than the small script surface.

## Basher

### Root scripts

Verified root script from `Basher/src/scripts/scripts.json`:

- `Basher`: package setup and main hunting logic.

The main script owns:

- target selection,
- flee handling,
- rage selection,
- GMCP event handlers for mob lists, room info, item add/remove, and vitals,
- and the core `Legacy.Basher` object lifecycle.

### Script subfolders

Verified script subfolder:

- `Rainbow Crits/`: additional display behavior for crit output.

### Root triggers

Verified root triggers from `Basher/src/triggers/triggers.json`:

- `Mob Slain`: pattern `^You have slain (.+), retrieving the corpse\.$`
- `Group kill`: pattern `^.+ been slain by (\w+)\.$`
- `Class switch`: pattern `^You are now a member of the (\w+) class\.`

These root triggers mainly reset targeting state, update target lists, or initialize class-specific Basher settings.

### Trigger subfolders

Key Basher trigger groupings:

- `Battle Rage/`
- `Gags/`
- `Gold Tracking/`
- `Misc/`
- `Rewrites/`
- `Shield/`

These folders hold most of the combat-text parsing and display cleanup around the core script loop.

### Ownership notes

Basher is script-owned first and trigger-owned second.

- `Basher.lua` drives behavior through GMCP.
- root triggers such as `Mob Slain` and `Group kill` clean up combat state after text lines confirm a kill.
- trigger subfolders provide supplementary parsing for shield, gold, battle rage, and output rewrites.

## Legacy UI V2.0

### Root scripts

Verified root scripts from `Legacy UI V2.0/src/scripts/scripts.json`:

- `UI Setup`
- `Chat Box Messages`
- `Settings box`

These are the main functional entry points for the UI package.

### Script subfolders

Verified script subfolder registration:

- `AK Display/`: `Legacy AK Display`

### Triggers

The root trigger manifest is present but currently returns no registered entries from the workspace read, which suggests either an empty manifest or trigger definitions handled elsewhere in the package.

### Ownership notes

This package is script-dominant.

- `UI_Setup.lua` owns container creation.
- `Chat_Box_Messages.lua` owns routed display behavior.
- `Settings_box.lua` owns settings display.

If a UI bug is not clearly text-pattern-driven, inspect scripts before looking for triggers.

## Trades

### Root scripts

Verified root script from `Trades/src/scripts/scripts.json`:

- `Trades Setup`

`Trades_Setup.lua` is the central object-construction file for `Legacy.Trades` and `Legacy.Settings.Trades`.

### Script subfolders

Verified nested script registrations:

- `Conjuration/`: `Conjuration Functions`
- `Augmentation/`: `Augmentation Functions`

These subfolders are where skill-specific helper routines are registered beyond the top-level setup.

### Root triggers

The root trigger manifest is present but currently returns no registered entries from the workspace read. The active trigger surface is concentrated in skill subfolders.

### Trigger subfolders

Key trigger groups under `Trades/src/triggers/`:

- `Augmentation/`
- `Conjuration/`
- `Milling/`
- `Tarot/`

Verified examples from nested trigger manifests:

- `Milling Complete`: matches the milling completion line.
- `Millings count`: matches `^You take (\d+|a) (\w+) ink(?:s)? from (.+)\.$`
- `Gag milling`: suppresses or absorbs milling noise and alias chatter.
- `Balance Recovery Milling`: resumes milling flow when balance returns.
- `out of reagents`: handles reagent exhaustion and clears the current milling target.
- `Balance Recovery Conjuration`: resumes conjuration flow when balance returns.
- `Conjuration done`: matches `^The ouroboros flashes and (.+) appears within it\.$`

### Ownership notes

Trades splits work very clearly:

- setup and object creation are script-owned,
- queue execution helpers live in skill scripts and aliases,
- progress detection and recovery are trigger-owned inside skill folders.

## Practical routing guide

Use this rule set when debugging behavior:

- If a table is missing or empty, start in the owning script.
- If a table exists but never updates after game output, start in the trigger folder for that subsystem.
- If behavior depends on GMCP rather than line text, start in the script even if the effect feels reactive.
- If behavior is package initialization, start with the root setup script and the package import flow in `Legacy_Install.lua`.