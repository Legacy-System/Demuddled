# Legacy Core Subsystems

This document expands the `Legacy V2.0` package guide with more detail about the main internal subsystems that are exposed as branches on the shared `Legacy` object.

## Curing

### Object branches

Curing primarily owns:

- `Legacy.Curing`
- `Legacy.Curing.Affs`
- `Legacy.Curing.Defs`
- `Legacy.Curing.Prios`
- `Legacy.Curing.Lust`
- `Legacy.Settings.Curing`
- `Legacy.Settings.Curing.SS`

### What the scripts do

The `src/scripts/Curing/` folder contains the core state mutation logic.

Verified script responsibilities:

- `Aff_Gained.lua`: updates `Legacy.Curing.Affs` from `gmcp.Char.Afflictions.Add`, respects `Legacy.Settings.Curing.IgnoredAffs`, triggers special behavior such as `touch hope` for amnesia, and optionally drives text-to-speech via `Legacy.Settings.Curing.ttsAffs`.
- `Aff_Remove.lua`: complementary removal logic for clearing afflictions.
- `Legacy_Aff_Prompt.lua`: prompt-facing curing display state.
- `Prioing_Functions.lua`: priority logic for the curing subsystem.
- `CuringSwaps.lua`: cure/action swap logic.
- `Active_cures.lua`: active cure state tracking.
- `Affliction_Prio_List_Reset.lua`: reset support for the priority tables.

### Where user-facing controls live

The alias surface is split between `src/aliases/Curing/` and its subfolders.

Verified top-level curing aliases:

- `update curing prios`: update priority definitions.
- `pp`: pause or toggle curing behavior.
- `cp`: health and mana priority toggle.
- `cset`: load the current curing set.

Verified nested curing aliases:

- `dsave [name]`: save a defense set.
- `dset [name]`: load a saved defense set.
- `defdel <name>`: delete a saved defense set.
- `defup`: re-apply the saved defenses.
- `defs`: display tracked defenses.
- `def`: brief defense display.
- `keepup [value]`: adjust keepup behavior.
- `fixtats`: tattoo repair helper.
- `lustlist [add|remove|clear] [name|(none)]`: manage the lust whitelist.

### Trigger ownership

`src/triggers/Curing/` holds the event-driven layer for:

- active cures,
- curing priorities,
- curing status,
- stopwatches,
- defenses,
- force-predict handling,
- lust logic,
- and curing-related gags.

If the question is "where is affliction state stored?" start in scripts. If the question is "what text or event flips it?" start in triggers.

## NDB

### Object branches

NDB primarily owns:

- `Legacy.NDB`
- `Legacy.NDB.db`
- `Legacy.NDB.Enemies`
- `Legacy.NDB.Hidden`
- `Legacy.NDB.qwhom`
- `Legacy.NDB.awake`
- `Legacy.NDB.hidden`
- `Legacy.Settings.NDB`
- `Legacy.Settings.NDB.Config`

### What the subsystem is for

NDB acts as a name database and player metadata layer. It stores lookup results, online lists, city alignment, marks, army rank, hidden-player handling, and visual formatting preferences for known names.

### Verified alias surfaces

Top-level NDB aliases:

- `ndb <name> [delete]`: manual lookup or delete flow.
- `ndb`: full update for new players and online data.
- `qwp`: list online players by city.
- `qwhom [value]`: query the grouped qwhom view.
- `qw` or `qwc`: run qwho/qwc flow.
- `marks [value]`: display marks, optionally broader scopes.
- `city enemies <prefix>`: search city enemy data by prefix.
- `ar <city|all>`: display online army-rank data.

Nested NDB config alias:

- `ndbs [group] [value]`: inspect or change NDB display colors and formatting under `Legacy.Settings.NDB.Config`.

### Verified behavior and data ownership

Representative files show the subsystem split clearly:

- `Manual_Lookup.lua`: reads and displays `Legacy.NDB.db[person]`, then calls `Legacy.NDB.lookup(person)` and `Legacy.Settings.NDB.newHL(person)`.
- `Update_new_players.lua`: refreshes online data, seeds `Legacy.NDB.hidden` and `Legacy.NDB.awake`, calls `Legacy.NDB.lookup` for discovered players, and finishes with `Legacy.Settings.NDB.highlights()`.
- `List_every_city_and_their_people.lua`: groups online entries by city using `Legacy.NDB.db` and colors them from `Legacy.Settings.NDB.Config`.
- `AR_check.lua`: filters online entries by `ArmyRank` and city.
- `Marks.lua`: groups marked players by mark type and city color.
- `Change_colours.lua`: directly mutates `Legacy.Settings.NDB.Config.<group>.color`, `.bold`, `.italics`, and `.underline`.

### Scripts and triggers

The dedicated script surface is small and currently verified through `src/scripts/NDB/Unhide.lua`, which iterates `Legacy.NDB.hidden` and queues `honour` commands.

Triggers own the parsing layer for:

- qwho/qwc capture,
- honour parsing,
- hidden city and army-rank capture,
- and city enemy charge-list parsing.

If NDB data looks wrong, start in the relevant trigger folder first, because most of the database content is parser-driven.

## Rift

### Object branches

Rift primarily owns:

- `Legacy.Rift`
- `Legacy.Rift.Elixirs`
- `Legacy.Rift.Salves`
- `Legacy.Rift.Venoms`
- `Legacy.Rift.Herbs`
- `Legacy.Rift.Minerals`
- `Legacy.Rift.Reagents`
- `Legacy.Rift.Inks`
- `Legacy.Rift.Commodities`
- `Legacy.Rift.Ingredients`
- `Legacy.Rift.Shipcomms`
- `Legacy.Rift.Crystals`
- `Legacy.Rift.Elist`
- `Legacy.Rift.Vlist`

### What the script does

`src/scripts/Rift/RiftCheck().lua` rebuilds the Rift data tables from `gmcp.IRE.Rift.List`. It categorizes items into typed tables by item name and stores the counts under the matching branch.

That makes `RiftCheck()` the canonical inventory normalization pass for Rift data.

### Verified alias surface

The root Rift aliases are:

- `vlist`: venom list display.
- `elist`: elixir list display.

Those commands are simple entry points into the normalized `Legacy.Rift` tables.

## Runes

### Object branches

Runes primarily owns:

- `Legacy.Runes`
- `Legacy.Runes.smudgelist`
- `Legacy.Runes.where`

### Verified behavior

The main user-facing alias is:

- `smudge`: smudge helper

The alias implementation checks the current class, inspects `Legacy.Runes.smudgelist`, and sends either a totem smudge or ground smudge command depending on `Legacy.Runes.where`.

### Trigger ownership

The `src/triggers/Runes/` folder contains behavior for:

- rune removal,
- clearing the smudge list,
- string reformatting,
- totems,
- and totem cleanup.

That means the Runes subsystem is small but strongly trigger-driven.

## Settings and prompt controls

### Object branches

The Settings folder is less a standalone subsystem and more a command surface for package-wide knobs. It interacts with multiple branches, especially prompt-related state and global configuration.

### Verified alias surfaces

Top-level settings aliases:

- `legacy` or `Legacy`: show Legacy settings.
- `lhelp`: show help.

Prompt-specific aliases:

- `lock prompt`: lock the prompt layout.
- `lprompt`: toggle prompt handling.
- `prompt [value]`: prompt configuration and display mode.

These commands are the main route into prompt customization and top-level settings discovery.

## Class Tracking and Misc

These two folders are also part of the core package's alias surface even though they are not full object branches in the same way as Curing or NDB.

Verified Class Tracking aliases:

- `en <value>`: enemy qwho/class-tracking helper.
- `enteam`: enemy composition helper.

Verified Misc aliases:

- `update`
- `feedback <text>`
- `lideas <text>` and `lidea <text>`
- `extras`
- `dform [value]`
- `gtp`
- `dor [value]`
- `embrace death` or `edeath`

These are useful command surfaces to document because they are part of the core package's public interface even when their object ownership is spread across other branches.