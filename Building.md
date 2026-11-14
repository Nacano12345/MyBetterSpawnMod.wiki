# Building

## Requirements

- JDK 21
- Gradle wrapper (included)

## Build all versions

```bash
./gradlew buildAll
```

Output:

```text
versions/1.21.1/build/libs/betterspawn-1.2.0+1.21.1.jar
versions/1.21.4/build/libs/betterspawn-1.2.0+1.21.4.jar
versions/1.21.11/build/libs/betterspawn-1.2.0+1.21.11.jar
```

The project uses a shared `common` source set plus three NeoForge ModDevGradle version
subprojects. The Gradle toolchain will resolve JDK 21 if the local JDK is missing.

Build one version:

```bash
./gradlew :versions:1.21.1:build
```

## Run

```bash
./gradlew :versions:1.21.11:runClient
./gradlew :versions:1.21.11:runServer
```

The default game directory is `run/<version>/`. `-PgameDir` overrides it for every
version subproject.

## Running on a native filesystem

The project itself can live on any filesystem, but Minecraft region writes can fail on
some FUSE/NTFS mounts with:

```text
java.io.IOException: Value too large for defined data type
  at RegionFile.write(...)
```

Use a game directory on a native filesystem (for example btrfs/ext4):

```bash
cp -a run /home/<user>/BetterSpawn-run
./gradlew :versions:1.21.11:runClient -PgameDir=/home/<user>/BetterSpawn-run
```

`-PgameDir` applies to both `runClient` and `runServer`; the build output stays in the
project directory.

If a copied world still fails on a specific region, back up the world and remove the
affected region file (for example `region/r.0.-1.mca`). Only that region's chunks are
affected.

## Data generation

The MDK run config includes:

```bash
./gradlew :versions:1.21.11:runData
```

The generated resources go to that version project's `src/generated/resources`.

## CI

The GitHub Actions workflow runs `./gradlew buildAll` on pushes and pull requests.
Release tags build all supported versions and attach every jar to one GitHub Release.
