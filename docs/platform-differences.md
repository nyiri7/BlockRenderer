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

If code needs anything from the right-hand columns, it belongs in the loader module. Expose what common code needs through a `platform` interface (see [architecture.md](architecture.md)).

Shared mixins go in `common/src/main/resources/blockrenderer.mixins.json` and are registered by both loaders.
