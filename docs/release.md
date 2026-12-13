# Release

## Versioning

`<mod version>+<minecraft version>`, e.g. `1.0.0+1.21.1`. Mod version follows semantic versioning. Set it in `gradle.properties` on **both** loader branches; they must match.

## Jar names

- `blockrenderer-fabric-<version>.jar`
- `blockrenderer-neoforge-<version>.jar`

## Steps

1. Make sure `shared` is merged into both `fabric` and `neoforge`, and add a `CHANGELOG.md` entry on `shared` (then merge it in again).
2. On each loader branch: update `version` in `gradle.properties`, commit, and tag it (`fabric-v<version>`, `neoforge-v<version>`).
3. On each loader branch: run `./gradlew build` and test the jar from `build/libs/` in a clean (non-dev) instance.
4. Push the branches and tags.
5. Publish the two jars (see below).

Jars are never committed to any branch. Publish only the main jars, not the `-sources` or `-dev` jars.

## Distribution (TBD)

Where jars are published is still open. Options: GitHub Releases (one release per version, with both jars attached), Modrinth, CurseForge. On mod sites, mark each jar with the correct loader and game version.
