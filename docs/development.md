# Development

## Requirements

- **JDK 21** (required by Minecraft 1.20.5+ and current NeoForge)
- Git
- An IDE with Gradle support (IntelliJ IDEA recommended, with the Minecraft Development plugin)

## Setup

Shared code is on `shared`; each loader's buildable project is on `fabric` or `neoforge`. Using one worktree per branch avoids constant branch switching:

```powershell
git clone <repo-url> BlockRenderer-shared
cd BlockRenderer-shared
git checkout shared
git worktree add ../BlockRenderer-fabric fabric
git worktree add ../BlockRenderer-neoforge neoforge
```

Open `BlockRenderer-fabric` and `BlockRenderer-neoforge` in IntelliJ as separate Gradle projects. The first import downloads and decompiles Minecraft, which takes a while. Edit shared code in `BlockRenderer-shared` (it has no build of its own).

`main` only holds repository-wide files (README, license, `.gitignore`); change those there and merge `main` into `shared`.

## Gradle tasks (on either loader branch)

| Task | What it does |
|---|---|
| `./gradlew build` | Builds the mod jar |
| `./gradlew runClient` | Starts a dev client for this branch's loader |
| `./gradlew clean` | Removes build output |

The built jar ends up in `build/libs/`.

## Versions

Versions (Minecraft, loader, Fabric API or NeoForge, mod version) live in each branch's `gradle.properties`. Keep the Minecraft version and mod version the same on both branches.

## Mappings

Both loader branches use **official Mojang mappings**, so the code from `shared` compiles the same way on each.

## Changing shared code

1. Commit the change on `shared` and push it.
2. On `fabric`: `git merge shared`, build and test.
3. On `neoforge`: `git merge shared`, build and test.

Never edit shared files on a loader branch, and never merge a loader branch back into `shared`. Details are in [architecture.md](architecture.md#making-changes).

## Testing changes

Test every shared change on **both** loader branches after merging it. Rendering bugs often show up on only one loader (different render pipelines, mixins or mod interactions).

Checklist:
- Render a plain block (e.g. stone), a transparent block (glass), a block with a block-entity renderer (chest), a 2D item (stick) and a tinted item (leather armor, grass).
- Batch export a full namespace (`minecraft`) and check for missing or blank images.
