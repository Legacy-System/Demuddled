# Alias Reference

This reference lists verified alias regexes found in the repository's alias manifests. Each entry includes a plain-language example and the main object branch it affects.

This is a technical reference, not a gameplay tutorial. Examples show the intended shape of the command, not every edge case.

## Core Legacy

### Root

- `^st (.+)$`: target a specific id or name through the targeting alias. Example: `st 12345`. Affects core targeting flow used across packages.

### Settings

- `^(legacy|Legacy)$`: open the main Legacy settings surface. Example: `legacy`. Affects package-wide settings discovery.
- `^lhelp$`: show Legacy help. Example: `lhelp`.

### Prompt

- `^lock\s?prompt$`: lock the prompt. Example: `lock prompt`. Affects prompt configuration.
- `^lprompt$`: toggle prompt handling. Example: `lprompt`. Affects prompt configuration.
- `^(?:prompt|Prompt)\s?(\w+)?$`: prompt mode/config command. Example: `prompt full`. Affects prompt configuration.

### Misc

- `^update$`: trigger update flow. Example: `update`.
- `^feedback (.+)$`: submit feedback text. Example: `feedback fix prompt widths`.
- `^(lideas|Lideas|lidea|Lidea)\s(.+)$`: submit ideas. Example: `lideas add more NDB filters`.
- `^extras$`: show or fetch extra packages. Example: `extras`.
- `^dform\s?(\w+)?$`: dragonform helper. Example: `dform red`.
- `^gtp$`: go-to-person helper. Example: `gtp`.
- `^dor\s?(.+)?$`: DOR helper. Example: `dor Cyrene`.
- `^(embrace death|edeath)$`: embrace death helper. Example: `edeath`.

### Class Tracking

- `^en (.+)`: enemy/class-tracking helper. Example: `en Tecton`. Primarily affects `Legacy.CT` and enemy tracking views.
- `^enteam$`: enemy composition helper. Example: `enteam`. Primarily affects `Legacy.CT`.

## Curing

### Main curing commands

- `^update curing prios$`: rebuild or refresh curing priorities. Example: `update curing prios`. Affects `Legacy.Curing.Prios` and related curing settings.
- `^pp$`: curing pause/toggle. Example: `pp`. Affects `Legacy.Settings.Curing`.
- `^cp$`: health and mana priority toggle. Example: `cp`. Affects `Legacy.Settings.Curing`.
- `^cset$`: load the curing set. Example: `cset`. Affects `Legacy.Settings.Curing` and the active curing set.

### Defenses

- `^dsave\s?(.+)?$`: save a defense set. Example: `dsave raid`. Affects `Legacy.Curing.Defs`.
- `^dset\s?(.+)?$`: load a defense set. Example: `dset raid`. Affects `Legacy.Curing.Defs`.
- `^defdel (.+)$`: delete a defense set. Example: `defdel raid`. Affects `Legacy.Curing.Defs`.
- `^defup$`: reapply saved defenses. Example: `defup`. Affects `Legacy.Curing.Defs`.
- `^defs$`: display tracked defenses. Example: `defs`. Reads `Legacy.Curing.Defs`.
- `^def$`: brief defense display. Example: `def`. Reads `Legacy.Curing.Defs`.
- `^keepup\s?(.+)?$`: keepup tuning. Example: `keepup on`. Affects defense maintenance settings.

### Tattoos and lust

- `^fixtats$`: tattoo repair helper. Example: `fixtats`. Affects tattoo maintenance flow.
- `^lustlist\s?(add|remove|clear)?\s?((\w+)|\(none\))?$`: manage lust whitelist entries. Example: `lustlist add Aegoth`. Affects `Legacy.Curing.Lust` and related settings.

## NDB

### Main NDB commands

- `^ndb\s(\w+)\s?(delete)?$`: manual lookup or delete. Example: `ndb Cooper` or `ndb Cooper delete`. Affects `Legacy.NDB.db` and related highlight flows.
- `^ndb$`: update NDB data for new players. Example: `ndb`. Affects `Legacy.NDB` and `Legacy.Settings.NDB`.
- `^qwp$`: list online players by city. Example: `qwp`. Reads `Legacy.NDB.db` and `Legacy.NDB.awake`.
- `^qwhom\s*(\w+)?$`: qwhom query. Example: `qwhom ashtan`. Reads grouped NDB data.
- `^(qw|qwc)$`: qwho/qwc trigger. Example: `qw`. Drives online-list population.
- `^(?:marks|Marks)\s?(\w+)?$`: list marks. Example: `marks all`. Reads `Legacy.NDB.db`.
- `^city\s?enemies (\w+)$`: search city enemies by prefix. Example: `city enemies Te`. Reads `Legacy.NDB.Enemies`.
- `^ar (\w+)$`: army-rank display. Example: `ar all`. Reads `Legacy.NDB.db` and `Legacy.NDB.awake`.

### NDB config

- `^ndbs\s?(\w+)?\s?(.+)?$`: inspect or change NDB formatting config. Example: `ndbs ash red` or `ndbs hidden`. Affects `Legacy.Settings.NDB.Config`.

## Rift

- `^vlist$`: show the venom list. Example: `vlist`. Reads `Legacy.Rift.Venoms`.
- `^elist$`: show the elixir list. Example: `elist`. Reads `Legacy.Rift.Elixirs`.

## Runes

- `^smudge$`: smudge helper. Example: `smudge`. Affects `Legacy.Runes.smudgelist` processing and smudge command dispatch.

## Basher

### Hunting

- `^hunt$`: toggle autonomous hunting. Example: `hunt`. Affects `Legacy.Settings.Basher.status`.
- `^huntprio\s?(.+)?$`: inspect or edit hunting priorities. Example: `huntprio`. Affects Basher target priority configuration.
- `^addtar$`: manually add a target. Example: `addtar`. Affects `Legacy.Basher.Targets`.
- `^bashexport$`: export target data. Example: `bashexport`. Affects Basher target persistence.
- `^bashimport$`: import target data. Example: `bashimport`. Affects Basher target persistence.
- `^bignore (.+)$`: ignore a mob name. Example: `bignore rat`. Affects `Legacy.Settings.Basher.Ignore`.

### Basher config

- `^battack (.+)$`: set the class attack string. Example: `battack kill`. Affects `Legacy.Settings.Basher.Classes[class].attack`.
- `^bshield (.+)$`: set the non-rage shieldbreak string. Example: `bshield raze`. Affects `Legacy.Settings.Basher.Classes[class].nrshieldbreak.cmd`.
- `^pre\s(.+)$`: set the pre-alias command string. Example: `pre stand/cloak`. Affects `Legacy.Settings.Basher.Classes[class].pre`.
- `^bflee\s?(\d+)?$`: toggle flee or set flee threshold. Example: `bflee 35`. Affects `Legacy.Settings.Basher.flee` and `Legacy.Settings.Basher.fleeAt`.
- `^bconfig$`: show clickable rage threshold config. Example: `bconfig`. Reads and mutates `Legacy.Settings.Basher.Classes[class].configRage`.
- `^lbasher$`: show current basher settings. Example: `lbasher`. Reads `Legacy.Settings.Basher`.
- `^brage$`: toggle rage usage. Example: `brage`. Affects `Legacy.Settings.Basher.useRage`.

### Gold tracker

- `^(gadd|gsub)\s(\d+)$`: add or subtract tracked gold. Example: `gadd 500`. Affects `Legacy.Settings.Basher.Gold`.
- `^gsplit$`: split tracked gold across the group. Example: `gsplit`. Reads `Legacy.Settings.Basher.Group` and `Legacy.Settings.Basher.Gold`.
- `^gpack (.+)$`: set the gold container. Example: `gpack backpack123`. Affects `Legacy.Settings.Basher.goldContainer`.
- `^greset$`: reset gold tracking state. Example: `greset`. Affects Basher gold-tracking fields.
- `^gtrack$`: toggle gold tracking. Example: `gtrack`. Affects `Legacy.Settings.Basher.goldtrack`.
- `^(add|remove) (\w+) (to|from) group$`: add or remove a group member. Example: `add Tecton to group`. Affects `Legacy.Settings.Basher.Group`.
- `^gshow$`: show current gold totals. Example: `gshow`. Reads Basher gold-tracking state.

## Legacy UI

- `^bcolor\s(.+)$`: change the border color. Example: `bcolor DarkSlateGray`. Affects `Legacy.UI.borderColor`.

## Trades

### Root

- `^butcher$`: butcher helper. Example: `butcher`. Affects the Trades package workflow.

### Milling

- `^mill$`: start the milling queue. Example: `mill`. Affects `Legacy.Settings.Trades.Milling`.
- `^mill\s?(\d+)\s?(red|green|gold|black|blue|yellow|purple)$`: queue inks to mill. Example: `mill 20 red`. Affects `Legacy.Settings.Trades.Milling.Inks`.
- `^millstop$`: stop milling. Example: `millstop`. Affects current milling state.

### Tarot

- `^inscribe (\d+) (\w+)$`: queue tarot inscription. Example: `inscribe 10 sun`. Affects `Legacy.Settings.Trades.Tarot.Cards` or related queue state.
- `^inscribe$`: start the queued inscription run. Example: `inscribe`. Affects tarot queue execution.

### Extracting

- `^ext$`: extracting helper. Example: `ext`. Affects trade extracting workflow.

### Conjuration

- `^conj (\d+) (\w+)$`: queue conjuration items. Example: `conj 5 Fist`. Affects `Legacy.Settings.Trades.Conjuration` queue state.
- `^conj$`: start conjuring. Example: `conj`. Affects `Legacy.Settings.Trades.Conjuration.status` and execution flow.

## Notes on scope

This reference is based on the repository's alias manifest files. It is reliable for registered alias regexes, but it is not a complete description of every clickable link or dynamically constructed command string inside the Lua code.