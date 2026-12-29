# Pets+

A Minecraft Fabric mod that lets friendly mobs sleep in normal beds.

## Features

- Non-hostile vanilla mobs can nap in any bed, in every colour
- No new blocks or recipes, your own bed works too
- One mob per bed, and players always come first
- Naps last 30 to 90 seconds
- A mob wakes up if it gets hurt or leashed

Villagers keep their normal sleeping behaviour. Water mobs can't use beds, because beds can't go underwater.

## Versions

| Minecraft | Loader |
|-----------|--------|
| 1.20.1 | Fabric |
| 1.20.4 | Fabric |

## Install

1. Install [Fabric Loader](https://fabricmc.net/use/) and [Fabric API](https://modrinth.com/mod/fabric-api).
2. Open the latest run under **Actions** and download the jar for your version from **Artifacts** (you need to be signed in to GitHub).
3. Unzip it and put the jar in your `mods` folder.

## How to use

Place a bed near an animal (within 8 blocks) and wait. Naps start at random.

## Building

The source for each version is in `fabric-1.20.1.zip` and `fabric-1.20.4.zip`. GitHub Actions unzips and builds them on every push. To build locally, use Java 17 or newer and Gradle 8.10:

```
unzip fabric-1.20.1.zip
cd fabric-1.20.1
gradle build
```
