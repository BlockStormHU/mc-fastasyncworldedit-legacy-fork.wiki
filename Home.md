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

**No code changes.** The plugin code is the same as upstream at commit
[`d4fd5a1`](https://github.com/RefineDevelopment/FastAsyncWorldEdit-Legacy/commit/d4fd5a1fec09e8a74e82f9193ec56346d6cb9a72).
The only extra commit pins the GitHub Actions workflow to commit SHAs and adds a Dependabot config. BlockStorm keeps
the fork so it can build and publish its own release jars.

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
