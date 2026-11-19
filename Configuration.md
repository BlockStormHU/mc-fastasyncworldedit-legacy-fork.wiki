# Configuration

FAWE's files live in `plugins/FastAsyncWorldEdit/`:

| File | |
|---|---|
| `config.yml` | Main settings, described below |
| `message.yml` | All FAWE and WorldEdit messages, editable |
| `<lang>/message.yml` | Translations: `cn`, `de`, `es`, `fr`, `it`, `nl`, `ru`, `tr` |
| `commands.yml` | Optional overrides for command aliases, usage and descriptions. Translated copies in `ru/` and `es/` |

WorldEdit keeps its own `plugins/WorldEdit/config.yml` (wand item, snapshots, `//calc` timeout and so on), which works
as in WorldEdit 6.

Reload with `/fawe reload` (permission `worldedit.reload`). If a change does not seem to apply after a reload, restart
the server.

## How config.yml is generated

The repository has no hand-written `config.yml`. The file is generated from the defaults in
[`Settings.java`](https://github.com/BlockStormHU/mc-fastasyncworldedit-legacy-fork/blob/master/core/src/main/java/com/boydti/fawe/config/Settings.java),
with a comment above each key. On every start and reload FAWE reads the file and writes it back, adding missing keys.
Key names are the Java field names in lower case with `-` instead of `_`, for example `MAX_MEMORY_PERCENT` becomes
`max-memory-percent`.

The first keys (`issues`, `wiki`, `date`, `build`, `commit`, `platform`) are informational and are overwritten on every
start. Changing them does nothing.

## Top-level keys

| Key | Default | |
|---|---|---|
| `language` | `""` | Message language: empty for English (`message.yml`), or `cn`, `de`, `es`, `fr`, `it`, `nl`, `ru`, `tr` |
| `update` | `confirm` | **Has no effect in this build.** There is no updater |
| `metrics` | `false` | Send anonymous usage statistics |
| `region-restrictions` | `false` | Limit edits to regions the player may build in. See [Region Restrictions](Region-Restrictions) |
| `prevent-crashes` | `false` | Skip chunks when memory is running out |
| `max-memory-percent` | `95` | Cancel players' edits when memory use goes above this percentage. Edits in `//fast` mode are not checked. `100` or `-1` disables it |

## Limits

`limits` holds named limit groups. `limits.default` applies to everyone. To give a group other limits, copy the
`default` block under a new name (for example `builder`) and give players the permission `fawe.limit.builder`. A player
with several groups gets the most generous value of each. `fawe.limit.*` or `fawe.bypass` removes all limits. In the
numeric keys, `-1` means unlimited.

| Key (`limits.default.…`) | Default | |
|---|---|---|
| `max-actions` | `1` | Edits a player can run at the same time |
| `max-changes` | `50000000` | Block changes per edit |
| `max-checks` | `50000000` | Blocks checked per edit (e.g. `//count`) |
| `max-fails` | `50000000` | Changes that may fail, e.g. outside allowed regions |
| `max-iterations` | `1000` | Brush iterations (e.g. `//brush smooth`) |
| `max-entities` | `1337` | Entities per edit |
| `max-blockstates` | `1337` | Tile entities per edit (chests, signs, spawners…) |
| `max-history-mb` | `-1` | Maximum size of the player's history, in MB |
| `max-expression-ms` | `50` | Time limit for `//calc` and other expressions |
| `speed-reduction` | `0` | Artificial delay per block (ms), for slow "cinematic" placement |
| `fast-placement` | `true` | Place whole chunks instead of single blocks. Turn off only for compatibility |
| `inventory-mode` | `0` | `0` creative, `1` take and give items, `2` only take items for placing |
| `confirm-large` | `true` | Ask for `//confirm` on very large edits (over 16384 chunks) |
| `strip-nbt` | `[]` | Block types whose NBT is stripped |

## Other sections

| Key | Default | |
|---|---|---|
| `clipboard.use-disk` | `true` | Keep clipboards on disk instead of in memory |
| `clipboard.compression-level` | `1` | `0` none, `1` fast, `2`–`17` slower |
| `clipboard.delete-after-days` | `1` | Delete clipboard files after this many days |
| `lighting.delay-packet-sending` | `true` | Send chunks to players only after relighting |
| `lighting.async` | `true` | Relight asynchronously |
| `lighting.mode` | `1` | `0` no relighting, `1` relight changed blocks and light sources, `2` relight everything (slow) |
| `lighting.remove-first` | `false` | Remove existing light before relighting |
| `tick-limiter.enabled` | `true`¹ | Limit falling blocks, physics and item spawns (not only WorldEdit) |
| `tick-limiter.interval` | `20` | Interval in ticks |
| `tick-limiter.falling` | `64` | Falling blocks per chunk per interval |
| `tick-limiter.physics-ms` | `10` | Physics time per interval (ms), redstone excluded |
| `tick-limiter.items` | `256` | Item spawns per chunk per interval |
| `tick-limiter.fireworks-load-chunks` | `false` | Allow fireworks to load chunks |
| `web.shorten-urls` | `false` | Shorter (guessable) download links |
| `web.url` | `https://athion.net/fawe/` | Third-party clipboard upload service used by `/download` |
| `web.assets` | `https://athion.net/assetpack/` | Third-party asset service |
| `extent.allowed-plugins` | `[]` | Plugins that may slow WorldEdit down without a console warning |
| `extent.debug` | `true` | Log when third-party extents are used |
| `queue.parallel-threads` | CPU count² | Threads used for placing blocks. `1` gives reliable `/timings` |
| `queue.target-size` | `64` | Start placing early when an edit touches more chunks than this |
| `queue.max-wait-ms` | `1000` | Start placing after this long, even if the edit is not finished |
| `queue.extra-time-ms` | `0` | Time per tick for chunk placement, `-50` to `50` |
| `queue.preload-chunks` | `32` | Chunks loaded ahead of an edit |
| `queue.discard-after-ms` | `60000` | Drop idle edit sessions left open by other plugins |
| `queue.progress.display` | `false` | Edit progress: `false`, `title` or `chat` |
| `queue.progress.interval` | `1` | How often progress is shown |
| `queue.progress.delay` | `5000` | Wait (ms) before showing progress |
| `history.use-disk` | `true` | Keep undo history on disk (unlimited undo, survives restarts) |
| `history.use-database` | `true` | Index history in a database. Needed for `//frb` and the inspect tool |
| `history.combine-stages` | `true` | Faster history recording |
| `history.compression-level` | `3` | `0`–`9`, higher is smaller and slower |
| `history.buffer-size` | `531441` | Compression buffer, `64` to `33554432` |
| `history.chunk-wait-ms` | `1000` | How long an edit waits for a chunk to load |
| `history.delete-after-days` | `7` | Delete history on disk after this many days |
| `history.delete-on-logout` | `true` | Drop in-memory history on logout (disk history stays) |
| `history.enable-for-console` | `true` | Record history for edits made by other plugins |
| `history.store-redo` | `true` | Store redo data (history about 20% larger) |
| `history.small-edits` | `false` | Assume edits are smaller than 4096×256×4096 (smaller history) |
| `paths.tokens`, `paths.textures`, `paths.heightmap`, `paths.history`, `paths.clipboard`, `paths.commands` | folder name of the same name | Folders, relative to the FAWE folder. `paths.clipboard` can point to a shared folder for several servers |
| `paths.per-player-schematics` | `true` | Each player gets their own schematic folder |
| `tab-completion.enabled` | `false` | Tab completion for WorldEdit commands³ |
| `tab-completion.max-time` | `50` | Time limit for one tab completion (ms) |
| `tab-completion.global-cooldown` | `true` | Pause tab completion for everyone after a timeout |
| `tab-completion.cooldown-length` | `150` | Length of that pause |
| `region-restrictions-options.mode` | `MEMBER` | `MEMBER` or `OWNER`. See [Region Restrictions](Region-Restrictions) |
| `experimental.anvil-queue-mode` | `false` | **Unsafe, obsolete.** Edit region files directly. Use `//anvil` instead |
| `experimental.dynamic-chunk-rendering` | `-1` | Paper only: raise chunk render distance by TPS and movement. Active when above `1` |
| `experimental.persistent-brushes` | `false` | Keep brushes bound to items |
| `experimental.disable-natives` | `false` | Do not load the bundled native libraries (zstd) |
| `experimental.keep-entities-in-blocks` | `false` | Keep entities inside non-air blocks when editing |
| `experimental.modern-craftscripts` | `false` | Experimental scripting for Java 9+ |
| `experimental.freebuild` | `false` | Freebuild region restriction, see [Region Restrictions](Region-Restrictions#freebuild) |

## Carbon lighting

If the server's Bukkit `World` API has a `getLightEngine()` method (a server fork running the Carbon lighting
engine), FAWE logs `Found Carbon lighting engine` on startup and hands relighting of edited chunks to Carbon. On a
normal Paper 1.8.8 server it logs `Carbon lighting engine not found`
and uses its own relighter as configured above.

## Notes

¹ On the very first start, when `config.yml` does not exist yet, the default is `false` if the server whitelist is on.
After that, the value in the file is used.

² Defaults to the number of processors on the machine where the file is first created.

³ In this build, WorldEdit tab completion stays off even with `enabled: true`. An internal flag starts in the
"disabled" state and is only reset after a timeout, which can't happen while it is disabled. Leave it at `false`.
