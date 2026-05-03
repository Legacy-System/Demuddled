# Legacy Demuddled

This repository contains a set of Mudlet packages centered around a shared `Legacy` runtime object.

The main packages are:

- `Legacy V2.0`: core runtime object, persistence, settings, aliases, scripts, triggers, and timers
- `Basher`: autonomous hunting, target management, rage configuration, and gold tracking
- `Legacy UI V2.0`: UI containers and chat/display surfaces
- `Trades`: trade-skill helpers for milling, tarot, conjuration, augmentation, and related skills

## Documentation

Technical documentation lives in the `docs/` folder.

Recommended starting points:

- `docs/README.md`: documentation index
- `docs/object-model.md`: shared `Legacy` and `Legacy.Settings` object model
- `docs/source-map.md`: where major systems live in the repository
- `docs/alias-reference.md`: verified alias regexes and the objects they affect
- `docs/script-trigger-reference.md`: verified script and trigger registration surfaces

Package guides:

- `docs/packages/legacy-core.md`
- `docs/packages/legacy-subsystems.md`
- `docs/packages/basher.md`
- `docs/packages/legacy-ui.md`
- `docs/packages/trades.md`

## Repository structure

Each package follows the same general Mudlet layout:

- `src/aliases/`: user commands and clickable config surfaces
- `src/scripts/`: object creation and reusable behavior
- `src/triggers/`: text and event parsing
- `src/timers/`: periodic tasks where needed
- `*.json`: Mudlet registration manifests