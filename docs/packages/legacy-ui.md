# Legacy UI V2.0

## Purpose

The Legacy UI package adds visual containers and UI-specific settings on top of the core package. It is responsible for building the display surface rather than core gameplay logic.

## Runtime objects

`UI_Setup()` creates or seeds these branches:

- `Legacy.UI`
- `Legacy.UI[gmcp.Char.Status.name]`
- `Legacy.Settings.UI`
- `Legacy.Settings.UI.Chatbox`

Known settings fields include:

- `Legacy.UI.borderColor`
- `Legacy.Settings.UI.Chatbox.ignoreMobs`
- `Legacy.Settings.UI.whoInfo`

## UI containers and consoles

`UI_Setup.lua` builds Geyser and Adjustable UI objects directly on the `Legacy.UI` branch.

Verified examples include:

- `Legacy.UI.WhoHereContainer`
- `Legacy.UI.Map`
- `Legacy.UI.Denizens`
- `Legacy.UI.Item`

It also creates display widgets in the global UI scope, including:

- `Who`
- `Map`
- `Wilderness`
- `Ocean`
- `Mobs`
- `Items`

The setup script is therefore both the object initializer and the layout definition.

## Alias surface

The package has a small verified alias surface at the root manifest level:

- `bcolor <value>`: changes the UI border color.

That alias belongs to `Change_border_color.lua`, which acts as the main direct configuration entry point for `Legacy.UI.borderColor`.

## Script ownership

The root script manifest registers three scripts:

- `UI Setup`: layout creation and default settings.
- `Chat Box Messages`: chat routing and message display behavior.
- `Settings box`: UI settings display logic.

If a UI behavior is visual or layout-related, `UI_Setup.lua` is usually the first file to inspect. If it is about what text is shown in a UI box, inspect `Chat_Box_Messages.lua` or `Settings_box.lua`.

## Source layout

- `src/aliases/Change_border_color.lua`: user-facing border color mutation.
- `src/scripts/UI_Setup.lua`: container creation and initial UI settings.
- `src/scripts/Chat_Box_Messages.lua`: chat display handling.
- `src/scripts/Settings_box.lua`: settings display logic.
- `src/scripts/AK Display/`: auxiliary UI display scripts.
- `src/triggers/`: package-specific triggers registered through the UI package.

## Extension guidance

When adding new UI elements:

- put persistent display preferences under `Legacy.Settings.UI`,
- put long-lived container references under `Legacy.UI`,
- and keep the object creation in `UI_Setup.lua` so package initialization stays centralized.