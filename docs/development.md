# Development

## Requirements

- **JDK 21** (required by Minecraft 1.20.5+ and current NeoForge)
- Git
- An IDE with Gradle support (IntelliJ IDEA recommended, with the Minecraft Development plugin)

## Setup

```powershell
git clone <repo-url>
cd BlockRenderer
./gradlew build
```

Open the root folder in IntelliJ as a Gradle project. Let the first import finish; it downloads and decompiles Minecraft, which takes a while.

## Common Gradle tasks

| Task | What it does |
|---|---|
| `./gradlew build` | Builds jars for all loaders |
| `./gradlew :fabric:runClient` | Starts a Fabric dev client |
| `./gradlew :neoforge:runClient` | Starts a NeoForge dev client |
| `./gradlew clean` | Removes build output |

Built jars end up in `fabric/build/libs/` and `neoforge/build/libs/`.

## Versions

All versions live in `gradle.properties` (Minecraft, Fabric Loader, Fabric API, NeoForge, mod version). Change them there, never in individual build files.

## Mappings

The project uses **official Mojang mappings** in all modules so common code compiles the same way for both loaders.

## Testing changes

Always test a change on **both** loaders before merging. Rendering bugs often show up on only one (different render pipelines, mixins or mod interactions).

Checklist:
- Render a plain block (e.g. stone), a transparent block (glass), a block with a block-entity renderer (chest), a 2D item (stick) and a tinted item (leather armor, grass).
- Batch export a full namespace (`minecraft`) and check for missing or blank images.
