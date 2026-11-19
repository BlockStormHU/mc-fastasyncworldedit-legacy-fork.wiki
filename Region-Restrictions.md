# Region Restrictions

With region restrictions on, a player can only WorldEdit inside regions they may build in: their WorldGuard regions,
PlotSquared plots, Residence residences and so on. Edits outside those regions are cancelled. This is **off by
default**.

## Turning it on

1. Set `region-restrictions: true` in `config.yml`.
2. Choose who counts as allowed with `region-restrictions-options.mode`:
   - `MEMBER` (default): owners, and members too where the plugin supports it (see below)
   - `OWNER`: owners only
3. Give players the `fawe.<plugin>` permission for each plugin whose regions they may edit in.
4. Restart the server.

Players with `fawe.bypass` or `fawe.bypass.regions` are not restricted. Admins with `fawe.admin` can toggle
`fawe.bypass` on themselves with `/wea`. `/wer` (permission `fawe.worldeditregion`) selects the region you are
allowed to edit.

## Supported plugins

FAWE checks for these plugins on startup and uses each one that is installed and enabled.

| Plugin | Permission | Allowed |
|---|---|---|
| WorldGuard | `fawe.worldguard` | The region the player is standing in, if they own it, its ID is their name, or it is owned by `*`. Members too if the player has `fawe.worldguard.member`. The WorldGuard check ignores `mode` |
| PlotSquared | `fawe.plotsquared` | Plot owners. In `MEMBER` mode also trusted players, and members with `fawe.plotsquared.member`. `fawe.plotsquared.admin` allows every plot. Plots with the `no-worldedit` flag are blocked for everyone except `fawe.plotsquared.admin` |
| PlotMe | `fawe.plotme` | Plot owners. In `MEMBER` mode, players the plot allows |
| Residence | `fawe.residence` | Residence owners. In `MEMBER` mode, players with the `build` flag |
| GriefPrevention | `fawe.griefprevention` | Claim owners. In `MEMBER` mode, players who may build in the claim |
| ASkyBlock | `fawe.askyblock` | Island owners. In `MEMBER` mode, island members with `fawe.askyblock.member` |

`fawe.plotsquared` and `fawe.plotme` default to `true` in `plugin.yml`. The others have no default, so give them
through your permissions plugin.

## Freebuild

`experimental.freebuild: true` (needs a restart) adds an experimental restriction that asks other plugins' block-break listeners whether
the player could break the blocks. It needs `fawe.freebuild`, plus `fawe.freebuild.<plugin>` (lower-case plugin name)
for each plugin whose listener should be asked. It only works in `MEMBER` mode. It is marked experimental upstream and
has not been tested in this fork.
