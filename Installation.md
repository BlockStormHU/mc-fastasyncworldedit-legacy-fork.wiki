# Installation

## Requirements

| | |
|---|---|
| **Server** | Paper 1.8.8. The plugin is compiled against the Paper 1.8.8 API and server, and its block queue is written for 1.8 internals. Other versions are not supported. |
| **Java** | Java 8 or newer, whatever your Paper 1.8.8 server runs on. The jar is built as Java 8 bytecode. |
| **WorldEdit** | WorldEdit for Bukkit **6.1.x** (FAWE was written against 6.1.4 and downloads 6.1.7.2 itself, see below). FAWE does not include WorldEdit. |

Optional plugins FAWE can work with:

| Plugin | Used for |
|---|---|
| WorldGuard, PlotSquared, PlotMe, Residence, GriefPrevention, ASkyBlock | [Region restrictions](Region-Restrictions) |
| PlotSquared | Also needed for the CreateFromImage (`/cfi`) generator, which is only registered when PlotSquared is installed |
| ProtocolLib | Optional packet listener used by `/cfi` |

## Incompatible plugins

On startup FAWE removes these plugins from the plugin list so they never load:

- **AsyncWorldEdit** (anything whose name starts with `AsyncWorldEdit`). It does the same job and the two break each other.
- **BetterShutdown**, because it ships badly shaded WorldEdit command classes.

## Download

BlockStorm's builds are published as GitHub releases. At the time of writing, the latest build is
[**FastAsyncWorldEdit build 1.1 (e6d9435)**](https://github.com/BlockStormHU/mc-fastasyncworldedit-legacy-fork/releases/tag/build-1.1-e6d9435):

| File | |
|---|---|
| `FastAsyncWorldEdit-bukkit-26.11.15-e6d9435-1334-24.1.2.jar` | The plugin |
| `FastAsyncWorldEdit-bukkit-26.11.15-e6d9435-1334-24.1.2.jar.MD5` | MD5 checksum of the jar |

Every push to `master` builds a new release, so check the
[releases page](https://github.com/BlockStormHU/mc-fastasyncworldedit-legacy-fork/releases) for anything newer.

Upstream publishes its own builds on the
[RefineDevelopment releases page](https://github.com/RefineDevelopment/FastAsyncWorldEdit-Legacy/releases). Those are
upstream's files, not BlockStorm's, and come from the same code.

## Installing

1. Stop the server.
2. Put WorldEdit 6.1.x in `plugins/`. Version 6.1.7.2 is on
   [dev.bukkit.org](https://dev.bukkit.org/projects/worldedit/files/2431372).
3. Put the FAWE jar in `plugins/`. Remove AsyncWorldEdit if you have it.
4. Start the server. FAWE loads at `STARTUP`, before WorldEdit and WorldGuard, and creates its folder
   `plugins/FastAsyncWorldEdit/` with `config.yml`, `message.yml`, `commands.yml` and the translation folders.
5. Stop the server, adjust the [Configuration](Configuration), and start it again. You can also reload with
   `/fawe reload` (permission `worldedit.reload`).

**If WorldEdit is missing**, FAWE tries to download `worldedit-bukkit-6.1.7.2.jar` from the CurseForge CDN, saves it as
`plugins/WorldEdit.jar` and loads it. If the download fails, FAWE prints `INSTALL WORLDEDIT` in the console and does not
enable. On a server without outbound internet access, install WorldEdit yourself (step 2).

FAWE may also download PacketListenerAPI and MapManager into `plugins/` the first time someone opens the `/cfi` image
viewer.

## Building from source

The project uses Gradle (wrapper 8.13) with the Kotlin DSL. CI builds it with JDK 17 (Temurin).

```bash
git clone https://github.com/BlockStormHU/mc-fastasyncworldedit-legacy-fork.git
cd FastAsyncWorldEdit-Legacy
./gradlew build
```

The shaded plugin jar and its `.MD5` file are written to the `jars/` folder in the repository root:

```text
jars/FastAsyncWorldEdit-bukkit-<version>.jar
```

The version is calculated from the git history (date, short commit hash, commit count and a semver guess), so build
from a full clone. A shallow clone or a source zip gives a wrong version, or `unknown` if there is no git data at all.

The build downloads dependencies from several Maven repositories (Paper, EngineHub, CodeMC, a RefineDevelopment repo
and others, listed in `build.gradle.kts`), and some legacy plugin APIs come from the `libs/` folder. If one of those
repositories is down, the build fails.
