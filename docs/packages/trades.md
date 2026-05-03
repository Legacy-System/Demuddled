# Trades

## Purpose

The Trades package adds helper state and automation scaffolding for crafting and gathering skills. It is organized as one shared package namespace with per-skill sub-objects.

## Runtime objects

`Trades_Setup()` creates:

- `Legacy.Trades`
- `Legacy.Settings.Trades`

It then seeds per-skill branches for:

- `Milling`
- `Tarot`
- `Augmentation`
- `Conjuration`
- `Remedies`
- `Transmutation`
- `Gathering`
- `Harvesting`
- `Toxicology`
- `Shipfitting`

The pattern is consistent:

- active logic tables live under `Legacy.Trades.<Skill>`
- player settings and queued work live under `Legacy.Settings.Trades.<Skill>`

## Skill branches

### Milling

Milling keeps queued ink work under:

- `Legacy.Settings.Trades.Milling.Inks`

The milling helper reads those queued entries, decides how long to wait per ink color, and emits queued mill commands. The package also tracks the active target ink via `Legacy.Settings.Trades.Milling.millFor` and uses helper values such as `Legacy.Trades.Milling.amount`.

### Tarot

Tarot uses:

- `Legacy.Settings.Trades.Tarot.Cards`

This branch appears to be the per-card settings store for tarot-related helpers.

### Augmentation

Augmentation creates a more structured object set:

- `Legacy.Settings.Trades.Augmentation.status`
- `Legacy.Settings.Trades.Augmentation.Items`
- `Legacy.Settings.Trades.Augmentation.itemID`
- `Legacy.Settings.Trades.Augmentation.augmentFor`
- `Legacy.Settings.Trades.Augmentation.currentaction`
- `Legacy.Settings.Trades.Augmentation.Steps`
- `Legacy.Trades.Augmentation.Items`
- `Legacy.Trades.Augmentation.AugChant()`

This split matters:

- `Settings` stores the live work order and current selection.
- `Legacy.Trades.Augmentation.Items` stores recipe-style definitions such as required actions, commodities, and creation syntax.

### Conjuration

Conjuration mirrors the same pattern as Augmentation:

- `Legacy.Settings.Trades.Conjuration.status`
- `Legacy.Settings.Trades.Conjuration.Items`
- `Legacy.Settings.Trades.Conjuration.conjureFor`
- `Legacy.Settings.Trades.Conjuration.currentaction`
- `Legacy.Settings.Trades.Conjuration.Steps`
- `Legacy.Trades.Conjuration.Items`
- `Legacy.Trades.Conjuration.ConjChant()`

`Legacy.Trades.Conjuration.Items` acts as a recipe catalog. Each recipe entry contains:

- `Actions`: ordered step ids
- `Comms`: commodity requirements
- `createsyntax`: the command used to begin creation

### Transmutation

Transmutation currently exposes:

- `Legacy.Settings.Trades.Transmutation.status`
- `Legacy.Trades.Transmutation.extracting()`

`extracting()` is an area-to-mineral lookup helper that uses `gmcp.Room.Info.area`.

### Other seeded branches

The package also pre-creates empty or lightly seeded branches for Remedies, Gathering, Harvesting, Toxicology, and Shipfitting. Those tables are part of the stable object model even where their feature coverage is currently smaller.

## Alias and trigger layout

The top-level alias manifest currently verifies only one root alias:

- `butcher`

Most trade command logic is organized in subfolders instead:

- `aliases/Conuration/`
- `aliases/Extracting/`
- `aliases/Milling/`
- `aliases/Tarot/`

Trigger logic is also split by skill under:

- `triggers/Augmentation/`
- `triggers/Conjuration/`
- `triggers/Milling/`
- `triggers/Tarot/`

The folder names are the best guide to the corresponding object branch.

## Skill discovery behavior

At the end of setup, the package compares GMCP skill groups against the trade branches it created and prints the overlapping skills as the currently relevant set. That makes the seeded branch list the package's built-in definition of which skills it knows about.

## Source layout

- `src/scripts/Trades_Setup.lua`: object creation, recipes, and setup output.
- `src/aliases/`: command entry points grouped by skill.
- `src/triggers/`: output handling grouped by skill.

## Extension guidance

When extending a trade skill:

- add long-lived recipe or helper logic under `Legacy.Trades.<Skill>`,
- add mutable queue or status state under `Legacy.Settings.Trades.<Skill>`,
- keep setup-time object creation in `Trades_Setup.lua`,
- and place command or output behavior in the matching alias or trigger skill folder.