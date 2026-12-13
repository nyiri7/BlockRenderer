# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project

BlockRenderer is a client-side Minecraft mod that renders blocks and items to PNG images. It supports **Fabric** and **NeoForge**. Code used by both loaders lives on a `shared` branch; each loader has its own branch built on top of it.

Status: pre-development. Full docs are in [docs/](docs/README.md); read the relevant page before making design changes.

## Branches

The `origin` remote has four branches:

| Branch | Based on | Contents |
|---|---|---|
| `main` | — | Repository-wide files (e.g. `README.md`, `LICENSE`, `.gitignore`), this `CLAUDE.md` and the specs in `specs/`. No source code and no jar files. |
| `shared` | `main` | Loader-independent code and `docs/`. |
| `fabric` | `shared` | `shared` plus the Fabric-specific code and build. |
| `neoforge` | `shared` | `shared` plus the NeoForge-specific code and build. |

Merges only go one way:

```
main ──merge──▶ shared ──merge──▶ fabric
                       └─merge──▶ neoforge
```

- `main` can be merged into `shared`, `fabric` and `neoforge`. Prefer `main` → `shared`, then `shared` → the loader branches.
- Never merge in the other direction: not `shared` into `main`, not `fabric`/`neoforge` into `shared` or `main`, and not `fabric` and `neoforge` into each other.
- Never commit source code or jar files to `main`. Built jars are published as releases, not committed (see `docs/release.md`).
- Check the current branch (`git branch --show-current`) before editing: it tells you which code you may change.

## What goes where

- **On `main`:** specs (what the mod should do: goals, requirements, done criteria) in `specs/`, and this `CLAUDE.md`. Write and commit specs on `main` only, then merge `main` into `shared` and `shared` into both loader branches.
- **On `shared`:** the `render/`, `export/`, `config/` and `client/` packages, the `Platform` interface in `platform/`, mixins on vanilla classes, `docs/`. Code here must not import `net.fabricmc.*` or `net.neoforged.*`.
- **On `fabric` / `neoforge` only:** the `Platform` implementation and entrypoint in `platform/`, the loader metadata (`fabric.mod.json` / `META-INF/neoforge.mods.toml`), access wideners/transformers, and the Gradle build (`build.gradle`, `settings.gradle`, `gradle.properties`, wrapper).

## Workflow

- **Adding or changing a spec (or `CLAUDE.md`):** commit it on `main`, merge `main` into `shared`, then merge `shared` into `fabric` and into `neoforge`. Never write specs on `shared` or a loader branch.
- **Changing shared code or docs:** commit it on `shared`, then merge `shared` into `fabric` and into `neoforge` (`git merge shared`), and build and test both.
- **Loader-only changes:** commit directly on `fabric` or `neoforge`.
- **Never edit shared files on a loader branch.** If a shared file needs a fix while you're on a loader branch, make the fix on `shared` and merge it in. Editing it on the loader branch makes the branches drift and causes conflicts.
- A shared feature isn't done until `shared` is merged into both loader branches and works on both loaders.

## Commands (on `fabric` or `neoforge`)

`shared` has no build of its own; its code is compiled on the loader branches.

```bash
./gradlew build       # build the jar into build/libs/
./gradlew runClient   # run a dev client for this branch's loader
```

## Conventions

- Java 21, official Mojang mappings on both loader branches.
- All versions go in `gradle.properties`, never hard-coded in build scripts.
- Mod ID: `blockrenderer`.
- GL/render calls only on the render thread; file I/O off it. Always restore the main render target and free `TextureTarget` / `NativeImage` resources.

## Docs

`docs/` lives on `shared`; `CLAUDE.md` and `specs/` live on `main`. Docs describe how the mod works; specs describe what it should do. When you change architecture, commands, platform hooks or the rendering pipeline, update the matching doc on `shared` and merge it into both loader branches. Resolve **TBD** items in the docs as decisions are made.
