# Architecture

## Project layout

The project uses the standard multi-loader layout (as in the [MultiLoader-Template](https://github.com/jaredlll08/MultiLoader-Template)): one shared module plus one thin module per loader.

```
BlockRenderer/
├── common/      # Loader-agnostic code: rendering, export, config model, commands logic
├── fabric/      # Fabric entrypoints, Fabric API hooks, fabric.mod.json
├── neoforge/    # NeoForge entrypoints, event subscribers, neoforge.mods.toml
├── docs/        # This documentation
├── gradle.properties   # Versions (Minecraft, loaders, mod version)
└── settings.gradle
```

### `common`

Holds almost all logic. It compiles against vanilla Minecraft (mapped with official Mojang mappings) and must **not** import Fabric or NeoForge classes.

Planned packages (base package TBD, e.g. `com.<author>.blockrenderer`):

| Package | Responsibility |
|---|---|
| `render` | Off-screen framebuffer setup, rendering an `ItemStack` / `BlockState`, reading pixels |
| `export` | Writing PNGs, file naming, batch export by namespace |
| `config` | Config values (size, background, output dir) |
| `platform` | Service interfaces that each loader implements |
| `client` | Keybind/command handling that calls into `render` and `export` |

### `fabric` and `neoforge`

Each contains only:
- The mod entrypoint
- Registration of keybinds, client commands and event hooks
- Implementations of the `platform` service interfaces
- The loader's metadata file

## Platform abstraction

Loader-specific behavior goes behind small interfaces in `common/.../platform`, loaded with Java's `ServiceLoader`:

```java
public interface PlatformHelper {
    String getPlatformName();
    boolean isModLoaded(String modId);
    Path getConfigDir();
}
```

Each loader module provides an implementation and registers it in
`src/main/resources/META-INF/services/<fully.qualified.InterfaceName>`.

Common code accesses it via a single `Services` class:

```java
public static final PlatformHelper PLATFORM = load(PlatformHelper.class);
```

## Flow of a render

1. User triggers an export (keybind or command) → loader module forwards to `common`.
2. `common` collects the targets (one stack, or all items in a namespace).
3. For each target, `render` draws it into an off-screen framebuffer on the render thread.
4. Pixels are read back and handed to `export`, which writes the PNG off the render thread.
5. Progress and results are reported in chat.

See [rendering.md](rendering.md) for details.
