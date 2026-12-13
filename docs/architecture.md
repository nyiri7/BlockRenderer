# Architecture

## Branch model

The repository has four branches on `origin`:

| Branch | Based on | Contents |
|---|---|---|
| `main` | — | Repository-wide files (e.g. `README.md`, `LICENSE`, `.gitignore`). No source code, no jars. |
| `shared` | `main` | Code used by both loaders, `docs/`, `CLAUDE.md`. |
| `fabric` | `shared` | `shared` + Fabric-specific code and the Fabric Gradle build. |
| `neoforge` | `shared` | `shared` + NeoForge-specific code and the NeoForge Gradle build. |

```
main ──merge──▶ shared ──merge──▶ fabric
                       └─merge──▶ neoforge
```

Merges only flow **downward**, from the more general branch to the more specific one:

| Merge | Allowed |
|---|---|
| `main` → `shared` | Yes (`git merge main` on `shared`) |
| `main` → `fabric` / `neoforge` | Yes, though going through `shared` is preferred |
| `shared` → `fabric` / `neoforge` | Yes (`git merge shared`) |
| `shared` → `main` | No |
| `fabric` / `neoforge` → `shared` or `main` | No |
| `fabric` ↔ `neoforge` | No |

`main` holds no source code and no jars, so merging it down only brings repository-wide files such as the README or license. Built jars are published as releases, never committed (see [release.md](release.md)).

## What lives where

### `shared`

```
BlockRenderer/            (shared)
├── src/main/java/<base package>/blockrenderer/
│   ├── render/           # Off-screen rendering, pixel readback
│   ├── export/           # PNG writing, file naming, batch export
│   ├── config/           # Config values
│   ├── client/           # Keybind/command logic
│   └── platform/
│       └── Platform.java # Interface each loader implements
├── src/main/resources/
│   └── blockrenderer.mixins.json   # Mixins on vanilla classes
├── docs/
├── CLAUDE.md
└── .gitignore
```

Code on `shared` compiles against vanilla Minecraft only and must not import `net.fabricmc.*` or `net.neoforged.*`. `shared` has no Gradle build of its own; it's compiled as part of each loader branch.

### `fabric` and `neoforge`

Everything from `shared`, plus:

```
├── src/main/java/<base package>/blockrenderer/platform/
│   ├── FabricPlatform.java / NeoForgePlatform.java   # Platform implementation
│   └── BlockRendererFabric.java / BlockRendererNeoForge.java  # Entrypoint
├── src/main/resources/
│   ├── fabric.mod.json               (fabric)
│   └── META-INF/neoforge.mods.toml   (neoforge)
├── build.gradle
├── settings.gradle
├── gradle.properties
└── gradlew, gradle/wrapper/
```

The base package is TBD (e.g. `com.<author>.blockrenderer`).

## Shared code vs platform code

Anything that needs a loader API goes in the loader branch's `platform/` package. Shared code reaches it through the interface on `shared`:

```java
public interface Platform {
    String name();
    boolean isModLoaded(String modId);
    Path configDir();
}
```

Each loader branch implements it (`FabricPlatform`, `NeoForgePlatform`) and sets the instance once at startup in its entrypoint.

Loader branches add **new files** only; they never edit files that come from `shared`. That keeps `git merge shared` free of conflicts.

## Making changes

| Change | Where | Then |
|---|---|---|
| Repository-wide files (README, license, `.gitignore`) | Commit on `main` | `git merge main` on `shared`, then `git merge shared` on both loader branches |
| Shared code, mixins on vanilla, docs, `CLAUDE.md` | Commit on `shared` | `git merge shared` on `fabric` and `neoforge`, build and test both |
| Fabric-only code or build | Commit on `fabric` | — |
| NeoForge-only code or build | Commit on `neoforge` | — |

If you find a bug in shared code while working on a loader branch, fix it on `shared` and merge it in, rather than editing it on the loader branch. Using a separate worktree for `shared` makes this quick (see [development.md](development.md)).

If a change to `Platform` needs new implementations, merge `shared` into each loader branch and add the implementation there in the same sitting, so the loader branches keep building.

## Flow of a render

1. User triggers an export (keybind or command), registered by the loader branch's entrypoint.
2. `client` collects the targets (one stack, or all items in a namespace).
3. For each target, `render` draws it into an off-screen framebuffer on the render thread.
4. Pixels are read back and handed to `export`, which writes the PNG off the render thread.
5. Progress and results are reported in chat.

See [rendering.md](rendering.md) for details.
