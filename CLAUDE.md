# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project

BlockRenderer is a client-side Minecraft mod that renders blocks and items to PNG images. It targets **Fabric** and **NeoForge** from a single codebase using the multi-loader layout.

Status: pre-development. Full docs are in [docs/](docs/README.md); read the relevant page before making design changes.

## Layout

- `common/`: all loader-agnostic logic (rendering, export, config, platform interfaces). Must never import `net.fabricmc.*` or `net.neoforged.*`.
- `fabric/`: Fabric entrypoint, Fabric API hooks, `fabric.mod.json`, platform implementations.
- `neoforge/`: NeoForge entrypoint, event subscribers, `neoforge.mods.toml`, platform implementations.
- `docs/`: project documentation.

## Commands

```bash
./gradlew build                 # build all loaders
./gradlew :fabric:runClient     # run Fabric dev client
./gradlew :neoforge:runClient   # run NeoForge dev client
```

## Conventions

- Java 21, official Mojang mappings everywhere.
- Put new features in `common` first. Loader modules should only contain wiring: entrypoints, registration and `platform` service implementations (via `ServiceLoader`, registered in `META-INF/services`).
- All versions go in `gradle.properties`, never hard-coded in build scripts.
- Mod ID: `blockrenderer`.
- GL/render calls only on the render thread; file I/O off it. Always restore the main render target and free `TextureTarget` / `NativeImage` resources.
- A change isn't done until it builds and works on **both** loaders.

## Docs

When you change architecture, commands, platform hooks or the rendering pipeline, update the matching file in `docs/` in the same change. Resolve **TBD** items in the docs as decisions are made.
