# Release

## Versioning

`<mod version>+<minecraft version>`, e.g. `1.0.0+1.21.1`. Mod version follows semantic versioning. Set it in `gradle.properties`.

## Steps

1. Update `version` in `gradle.properties`.
2. Add an entry to `CHANGELOG.md`.
3. Run `./gradlew build` and test both jars in a clean (non-dev) instance.
4. Tag the release: `v<version>`.
5. Upload `fabric/build/libs/*.jar` and `neoforge/build/libs/*.jar` to the distribution sites (Modrinth / CurseForge, TBD), marking each with the correct loader and game version.

Upload only the main jars, not the `-sources` or `-dev` jars.
