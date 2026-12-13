# Platform Differences

Things that differ between Fabric and NeoForge and where each lives.

| Concern | Fabric | NeoForge |
|---|---|---|
| Entrypoint | `ClientModInitializer` in `fabric.mod.json` | `@Mod(value = MOD_ID, dist = Dist.CLIENT)` class |
| Metadata file | `fabric.mod.json` | `META-INF/neoforge.mods.toml` |
| Keybinds | `KeyBindingHelper.registerKeyBinding` | `RegisterKeyMappingsEvent` |
| Client commands | `ClientCommandRegistrationCallback` (Fabric API) | `RegisterClientCommandsEvent` |
| Per-tick hook | `ClientTickEvents.END_CLIENT_TICK` | `ClientTickEvent.Post` |
| Config dir | `FabricLoader.getInstance().getConfigDir()` | `FMLPaths.CONFIGDIR.get()` |
| Mod list | `FabricLoader.getInstance().isModLoaded` | `ModList.get().isLoaded` |
| Mixins | Declared in `fabric.mod.json` | Declared in `neoforge.mods.toml` |

## Rule of thumb

Everything in the table above belongs in the `platform/` package on the `fabric` or `neoforge` branch. Code on `shared` reaches it through the `Platform` interface (see [architecture.md](architecture.md#shared-code-vs-platform-code)).

Mixins go in `src/main/resources/blockrenderer.mixins.json`. Mixins that only target vanilla classes live on `shared`; each loader branch registers the file in `fabric.mod.json` or `neoforge.mods.toml`. Loader-specific mixins go in a separate mixin config on that loader branch.
