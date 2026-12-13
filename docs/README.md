# BlockRenderer Documentation

BlockRenderer is a Minecraft mod for **Fabric** and **NeoForge**. Code used by both loaders lives on the `shared` git branch; `fabric` and `neoforge` build on top of it, and `main` holds repository-wide files (README, license) that are merged down into the others.

> **Status:** Pre-development. These docs describe the planned design. Items marked **TBD** are still open; update them as decisions are made.
>
> These docs live on the `shared` branch and reach the loader branches by merging `shared` into them. Edit them on `shared` only.

## Contents

| Document | What it covers |
|---|---|
| [overview.md](overview.md) | What the mod does, goals and non-goals |
| [architecture.md](architecture.md) | Branch model, what lives where, and how changes flow between branches |
| [development.md](development.md) | Setting up, building, running and debugging |
| [rendering.md](rendering.md) | How blocks and items are rendered to images |
| [platform-differences.md](platform-differences.md) | Fabric vs NeoForge API differences |
| [release.md](release.md) | Versioning and publishing releases |
