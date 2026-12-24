# FastAsyncWorldEdit Legacy

FastAsyncWorldEdit (FAWE) is a Bukkit plugin that hooks into WorldEdit 6 and makes its edits fast and asynchronous:
blocks are placed chunk by chunk off the main thread, history and clipboards can live on disk, and admins can put
limits on what each group of players may do. It was created by Jesse Boyd (Empire92).

This repository is **BlockStorm's fork of
[RefineDevelopment/FastAsyncWorldEdit-Legacy](https://github.com/RefineDevelopment/FastAsyncWorldEdit-Legacy)**, the
legacy FAWE codebase kept for **Paper 1.8.8** servers. It is not the modern FAWE project and does not support newer
Minecraft versions. For those, use the current
[IntellectualSites FastAsyncWorldEdit](https://github.com/IntellectualSites/FastAsyncWorldEdit).

## What this fork changes

This fork modifies the original project (first on 2026-11-15, last on 2026-12-23):

- **Removed code:** the unused schematic sync and statistics network code (`SchemSync`, `Metrics`).
- **Bug fix:** `//fixlighting` relights every chunk on Carbon.
- **Build:** releases are started by hand, pull requests are built, actions are pinned and updated by Dependabot.

The changes upstream made to the older legacy FAWE (Paper 1.8.8 build, Gradle Kotlin DSL, the Carbon lighting hook,
TileEntity and height map fixes) are listed in the [Original README](Original-README).

## Pages

- [Installation](Installation): requirements, download, first start, building from source
- [Commands and Permissions](Commands-and-Permissions): the FAWE-specific commands and permission nodes
- [Configuration](Configuration): `config.yml` keys and defaults, limits, language files
- [Region Restrictions](Region-Restrictions): limiting edits to a player's own claims, plots or regions
- [Original README](Original-README): upstream's README, unchanged

## Other documentation

This legacy build keeps the WorldEdit 6 and classic FAWE command set. For the full list of commands, brushes, masks
and patterns, see:

- The classic FAWE wiki: [boy0001/FastAsyncWorldedit/wiki](https://github.com/boy0001/FastAsyncWorldedit/wiki)
  ([Commands](https://github.com/boy0001/FastAsyncWorldedit/wiki/Commands),
  [Permissions](https://github.com/boy0001/FastAsyncWorldedit/wiki/Permissions),
  [Brushes](https://github.com/boy0001/FastAsyncWorldedit/wiki/Brushes),
  [Patterns](https://github.com/boy0001/FastAsyncWorldedit/wiki/WorldEdit-and-FAWE-patterns),
  [Masks](https://github.com/boy0001/FastAsyncWorldedit/wiki/WorldEdit---FAWE-mask-list))
- The [WorldEdit documentation](https://worldedit.enginehub.org/en/latest/). It describes WorldEdit 7, so some
  commands and syntax differ from WorldEdit 6.

Where the old wikis and this build disagree, the code in this repository wins.
