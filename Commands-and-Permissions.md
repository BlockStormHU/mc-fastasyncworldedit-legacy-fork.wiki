# Commands and Permissions

FAWE keeps the whole WorldEdit 6 command set (`//set`, `//copy`, `//paste`, brushes, schematics and so on) and adds its
own. There are several hundred commands and nodes, so this page covers only the FAWE-specific ones and the nodes FAWE
declares itself. For the rest, see the classic FAWE wiki's
[Commands](https://github.com/boy0001/FastAsyncWorldedit/wiki/Commands) and
[Permissions](https://github.com/boy0001/FastAsyncWorldedit/wiki/Permissions) pages. The source of truth is the
`@Command` / `@CommandPermissions` annotations in
[`core/src/main/java/com/sk89q/worldedit/command/`](https://github.com/BlockStormHU/mc-fastasyncworldedit-legacy-fork/tree/master/core/src/main/java/com/sk89q/worldedit/command).

A WorldEdit alias that starts with `/` is typed with two slashes in chat. For example, the alias `/fast` is the
command `//fast`.

## FAWE commands

### General

| Command | Aliases | Permission | What it does |
|---|---|---|---|
| `/fcancel` | `/fawecancel`, `//cancel`, `//fcancel`, `//fawecancel` | `fawe.cancel` (ops always pass) | Cancels your running and queued edits |
| `//confirm` | | none | Confirms a command that asked for confirmation, for example a large edit |
| `//fast [on\|off]` | | `worldedit.fast` | Toggles fast mode: your edits skip history and edit restrictions |
| `/tips` | `//tips` | none | Toggles FAWE's tip messages for you |
| `//gmask [mask]` | `/gmask`, `/globalmask`, `//globalmask` | `worldedit.global-mask` or `worldedit.mask.global` | Sets a mask that applies to all your edits. No argument clears it |
| `//gtransform [transform]` | `/gtransform` | `worldedit.global-transform` or `worldedit.transform.global` | Sets a transform that applies to all your edits |
| `//lazycopy [-e] [-m <mask>] [-b]` | | `worldedit.clipboard.lazycopy` | Copies the selection without reading it all up front |
| `/download` | | `worldedit.clipboard.download` | Uploads your clipboard to the configured web service and gives you a download link (see `web.url` in [Configuration](Configuration)) |

### Region restrictions

| Command | Aliases | Permission | What it does |
|---|---|---|---|
| `/wea` | `//wea`, `/worldeditanywhere`, `//worldeditanywhere`, `//weanywhere` | `fawe.admin` | Toggles `fawe.bypass` on yourself, so region restrictions and limits stop applying |
| `/wer` | `//wer`, `/worldeditregion`, `//worldeditregion`, `/select`, `//select` | `fawe.worldeditregion` | Selects the region you are currently allowed to edit |

See [Region Restrictions](Region-Restrictions) for how the allowed regions are found.

### History and rollback

History is stored on disk by default (`history.use-disk`), and rollback needs the history database
(`history.use-database`). Both are on by default.

| Command | Aliases | Permission | What it does |
|---|---|---|---|
| `//frb <user> <radius> <time> [-r]` | `/frb`, `/fawerollback`, `//fawerollback`, `//rollback` | `worldedit.history.rollback` | Undoes a player's edits within a radius around you and a time window (`s`, `m`, `h`, `d`, `y`, e.g. `3d4h`). `*` means every player. `-r` restores (redoes) instead. A radius above 500 needs `fawe.admin` |
| `//frb #import` | | `worldedit.history.rollback` + `fawe.rollback.import` | Imports existing on-disk history into the rollback database |
| `/inspect` | `/tool inspect`, `/br inspect` | `worldedit.tool.inspect` | Binds the inspect tool to the held item, to inspect recorded edits (who changed a block, from what to what, and when). Needs `history.use-database` |

### Lighting and blocks

| Command | Aliases | Permission | What it does |
|---|---|---|---|
| `//fixlighting` | | `worldedit.light.fix` | Relights your selection, or the chunks around you if nothing is selected |
| `//getlighting` | | `worldedit.light.fix` | Shows the block light and sky light at your position |
| `//removelighting` | `//removelight` | `worldedit.light.remove` | Removes lighting in your selection |
| `//setblocklight <0-15>` | `//setlight` | `worldedit.light.set` | Sets block light in your selection |
| `//setskylight <0-15>` | | `worldedit.light.set` | Sets sky light in your selection |
| `//nbtinfo` | `//nbt` | `worldedit.nbtinfo` | Shows the NBT data of the block you look at |

### The `/fawe` command

`/fawe` is an alias of `/worldedit` (`/we`).

| Subcommand | Permission | What it does |
|---|---|---|
| `version` (`ver`) | none | Shows the FAWE version |
| `reload` | `worldedit.reload` | Reloads WorldEdit and FAWE configuration |
| `changelog` (`cl`) | `worldedit.changelog` | Shows the changelog |
| `debugpaste` | `worldedit.debugpaste` | Uploads `latest.log`, `config.yml` and your `message.yml` to the third-party paste service at athion.net and returns the link. Think before using this on a production server |
| `threads` | `worldedit.threads` | Prints all thread stacks |
| `tz` | none | Sets your timezone for snapshots |
| `help` | `worldedit.help` | Shows FAWE command help |
| `update` | none | Does nothing in this build. It always answers "No update is pending" |

### Large-scale and generator commands

| Command | Permission | Notes |
|---|---|---|
| `//anvil <subcommand>` | one `worldedit.anvil.*` node per subcommand, see the `@CommandPermissions` annotations in [`AnvilCommands.java`](https://github.com/BlockStormHU/mc-fastasyncworldedit-legacy-fork/blob/master/core/src/main/java/com/boydti/fawe/command/AnvilCommands.java) | Works directly on region files to edit huge areas (`replaceall`, `trimallair`, `deleteallunvisited`, `copy`, `paste` and more). Read the classic [Anvil API](https://github.com/boy0001/FastAsyncWorldedit/wiki/Anvil-API) page first and take a backup: these commands can damage worlds |
| `/cfi` (`/createfromimage`) | `worldedit.anvil.cfi` | Generates a world from heightmap images. Only registered when PlotSquared is installed. See [CreateFromImage](https://github.com/boy0001/FastAsyncWorldedit/wiki/CreateFromImage) |
| `//heightmapinterface [min] [max]` | `fawe.admin` | Generates files for the external HeightMap web interface |

Brushes (`/brush`, `/br`, `/tool`) are FAWE's extended brush set with `worldedit.brush.*` permissions. See the
classic [Brushes](https://github.com/boy0001/FastAsyncWorldedit/wiki/Brushes) page.

### Renaming commands

FAWE creates `plugins/FastAsyncWorldEdit/commands.yml`. It can override the aliases, usage and description of each
command. Ready-made translated versions are shipped for Russian (`ru/commands.yml`) and Spanish (`es/commands.yml`).

## FAWE permission nodes

These are the nodes declared in `plugin.yml` or checked in FAWE's own code.

| Node | Default | What it does |
|---|---|---|
| `fawe.admin` | op | Admin features: `/wea`, `//heightmapinterface`, rollback radius over 500, and FAWE's admin broadcast messages |
| `fawe.bypass` | false | Bypasses region restrictions and all limits. Children: `fawe.bypass.regions`, `fawe.limit.*` |
| `fawe.bypass.regions` | false | Bypasses region restrictions only |
| `fawe.limit.*` | (via `fawe.bypass`) | Unlimited edit limits |
| `fawe.limit.<group>` | none | Uses the limit group `<group>` from `config.yml` (see [Configuration](Configuration#limits)) |
| `fawe.cancel` | (via `fawe.permpack.basic`) | Use `/fcancel`. Ops can use it without the node |
| `fawe.worldeditregion` | (via `fawe.permpack.basic`) | Use `/wer` |
| `fawe.rollback.import` | none | Use `//frb #import` |
| `fawe.tips` | false | While a player has it, FAWE's tips are **not** shown. `/tips` toggles it |
| `fawe.<plugin>` | see [Region Restrictions](Region-Restrictions) | Allows editing inside that plugin's regions when region restrictions are on |
| `fawe.worldguard.member`, `fawe.plotsquared.member`, `fawe.askyblock.member` | none | Also allows editing where the player is only a member (WorldGuard, PlotSquared and ASkyBlock only; the other plugins use their own build rules) |
| `fawe.plotsquared.admin` | none | Allows editing in every PlotSquared plot |
| `fawe.freebuild`, `fawe.freebuild.<plugin>` | none | Used by the experimental freebuild restriction (`experimental.freebuild`) |
| `fawe.permpack.basic` | op | A bundle: `fawe.worldeditregion`, `fawe.cancel` and about 130 common `worldedit.*` nodes (selection, clipboard, region, generation, history, brushes, tools, navigation, utility). See [`plugin.yml`](https://github.com/BlockStormHU/mc-fastasyncworldedit-legacy-fork/blob/master/bukkit/src/main/resources/plugin.yml) for the full list |

`plugin.yml` also declares `fawe.plotsquared` (default true, child `fawe.plotsquared.trusted`), `fawe.plotme`
(default true) and `fawe.reload` (default false). Nothing in the code checks `fawe.plotsquared.trusted` or
`fawe.reload`. Reloading needs `worldedit.reload`.
