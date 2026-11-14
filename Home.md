# Proto781M's Better Spawn

A NeoForge mod for Minecraft 1.21.1, 1.21.4, and 1.21.11 that replaces the vanilla
spawn algorithm with a data-driven, per-dimension spawn and respawn system.

## What it does

- Loads **JSON spawn rules** per dimension, with a configurable search method and fallback.
- Provides **eight spawn methods**: `default`, `top`, `fixed`, `portal_type`, `cave`,
  `floating_island`, `water_world`, `platform`.
- Stores **three layers of spawn data**: per-dimension world spawns, per-player world
  spawns, and command / bed / anchor slots.
- Keeps vanilla `/setworldspawn` and `/spawnpoint` working by mirroring their changes.
- Provides configurable command-spawn modes: exact, bed/anchor-like search, or world-spawn template search.
- Can optionally override the vanilla `/spawnpoint` and `/setworldspawn` command roots.
- Can inspect and edit spawn data for offline players through `/betterspawn offline`.
- Includes `/gotodim` for testing rules without committing a spawn point.
- Has an experimental singleplayer/LAN **spawn dimension** selector in the create-world
  screen.

## Requirements

- Minecraft 1.21.1, 1.21.4, or 1.21.11
- NeoForge 21.1.265+, 21.4.161+, or 21.11.48+
- Java 21 (one jar per Minecraft version)

## Wiki

- [Commands](Commands)
- [Spawn templates](Spawn-Templates)
- [Spawn methods](Spawn-Methods)
- [Configuration](Configuration)
- [Experimental spawn dimension](Spawn-Dimension)
- [Diagnostics](Diagnostics)
- [Building from source](Building)
- [Architecture](Architecture)
- [Changelog](Changelog)
