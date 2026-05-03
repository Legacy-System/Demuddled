# Basher

## Purpose

The Basher package adds autonomous hunting support to the shared `Legacy` object. It manages:

- area-specific target lists,
- current target selection,
- attack queuing,
- rage attack thresholds,
- flee logic,
- ignored mobs,
- and optional group gold tracking.

## Runtime objects

`Basher_Setup()` creates or seeds these branches:

- `Legacy.Basher`
- `Legacy.Basher.Targets`
- `Legacy.Settings.Basher`
- `Legacy.Settings.Basher.Classes`

Important runtime and helper fields include:

- `Legacy.Settings.Basher.possibleTargets`: current room candidates keyed by item id.
- `Legacy.Settings.Basher.currentTar`: current target id.
- `Legacy.Settings.Basher.desc`: current target description.
- `Legacy.Settings.Basher.queued`: whether a basher command is already queued.
- `Legacy.Settings.Basher.shield`: whether the current target is treated as shielded.
- `Legacy.Settings.Basher.fleeing`: whether an emergency flee is in progress.
- `Legacy.Settings.Basher.fleeExit`: cached exit used for fallback movement.
- `Legacy.Settings.Basher.Predictions`: small state table used by class logic.

The main behavior functions are also attached inside the package namespace or settings branch:

- `Legacy.Basher.Target()`
- `Legacy.Basher.Attack()`
- `Legacy.Basher.flee(room)`
- `Legacy.Settings.Basher.Mobs()`
- `Legacy.Settings.Basher.mobAdd()`
- `Legacy.Settings.Basher.mobRemove()`
- `Legacy.Settings.Basher.mobCount()`
- `Legacy.Settings.Basher.failsafes()`
- `Legacy.Settings.Basher.FleeTracker()`
- `Legacy.Settings.Basher.Rage()`

## Persistent settings

Basher stores user-facing configuration under `Legacy.Settings.Basher`.

Common settings include:

- `status`: on/off state for autonomous hunting.
- `useRage`: whether rage attacks are allowed.
- `flee`: whether auto-flee is allowed.
- `fleeAt`: HP percentage threshold for flee logic.
- `powerThrough`: whether hunting continues when HP data is missing.
- `rainbows`: whether rainbow crit output is enabled.
- `Ignore`: mob names that should be skipped.
- `Group`: group members used by gold tracking.
- `Gold`: tracked group gold total.
- `goldContainer`: pack/container target used by the gold tracker.
- `Classes[className]`: per-class attack profile.

## Per-class attack profile

`Legacy.Settings.Basher.Classes[gmcp.Char.Status.class]` is the most important configuration object for combat behavior.

It contains at least:

- `attack`: the normal attack string used by the `basher` alias.
- `pre`: an optional pre-send prefix.
- `nrshieldbreak.cmd`: non-rage shieldbreak command.
- `configRage.bigDamage`: HP threshold for the heavy rage attack.
- `configRage.smallDamage`: HP threshold for the lighter rage attack.
- rage attack entries such as `miasma`, `burrow`, `howlslash`, and other class-specific actions when `Legacy.Settings.Basher.Rage()` populates them

The package uses `desc` fields like `Big Damage`, `Small Damage`, `Shieldbreak`, `Conditional`, and `Gives Affliction` to decide which rage action to queue.

## Alias surfaces

### Main aliases

Verified top-level aliases from the manifest:

- `hunt`: toggles `Legacy.Settings.Basher.status`.
- `huntprio [value]`: displays or edits hunting priorities.
- `addtar`: manually adds a target.
- `bashexport`: exports hunting target data.
- `bashimport`: imports hunting target data.
- `bignore <mob>`: adds or manages ignored mobs.

### Config aliases

`src/aliases/Config/` is the package's primary configuration layer. These files mutate `Legacy.Settings.Basher` directly.

Key files and responsibilities:

- `Attack_set.lua`: writes the per-class `attack` string.
- `Bashing_prealias.lua`: writes the per-class `pre` string.
- `Set_Non-rage_Shield_break.lua`: writes `nrshieldbreak.cmd`.
- `Toggle_using_Rage.lua`: toggles `useRage`.
- `Flee.lua`: toggles auto-flee or sets `fleeAt`.
- `Config_Display.lua`: clickable UI for `configRage.bigDamage` and `configRage.smallDamage`.
- `Legacy_Basher_current_settings.lua`: clickable summary of the current Basher configuration.

### Gold tracker aliases

`src/aliases/Gold Tracker/` handles the accounting side of Basher. The folder name matches the state it manipulates:

- `Legacy.Settings.Basher.Group`
- `Legacy.Settings.Basher.Gold`
- `Legacy.Settings.Basher.goldContainer`
- `Legacy.Settings.Basher.goldtrack`

This feature is documented here because it is packaged with Basher and exposed through the Basher settings UI.

## Event model

Basher relies heavily on GMCP event handlers registered in `Basher.lua`.

Examples:

- `gmcp.Char.Items.List`: refreshes room mob candidates.
- `gmcp.Room.Info`: refreshes target selection, flee tracking, and failsafes.
- `gmcp.Char.Items.Add`: adds a fresh mob to candidate targets.
- `gmcp.Char.Items.Remove`: removes or clears a mob target.
- `gmcp.Char.Vitals`: drives the main attack loop.

This means the owning code is script-based even when the effect feels like a trigger.

## Source layout

- `src/scripts/Basher.lua`: setup plus the main logic loop.
- `src/aliases/`: target list commands and toggles.
- `src/aliases/Config/`: per-class and global settings.
- `src/aliases/Gold Tracker/`: group gold bookkeeping.
- `src/triggers/`: battle, shield, group kill, class switch, gold tracking, gags, and rewrites.

## Extension guidance

When extending Basher, use these rules:

- Add persistent knobs under `Legacy.Settings.Basher`.
- Add per-class combat strings under `Legacy.Settings.Basher.Classes[className]`.
- Add reusable selection or attack helpers under `Legacy.Basher` or `Legacy.Settings.Basher` if they already behave like package-local methods.
- Put command entry points in aliases and keep object creation in `Basher.lua`.