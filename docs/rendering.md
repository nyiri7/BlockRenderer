# Rendering

How BlockRenderer turns a block or item into an image. All of this lives in the shared `render` and `export` packages, which live on the `shared` branch.

## Current target: in-world rendering filter

In game, the world renders **only iron ore**. Every other block is fully transparent (not drawn at all).

- **Shown:** `minecraft:iron_ore` blocks, with their normal model and texture, wherever they are in the loaded world.
- **Hidden:** every other block state. It produces no faces, so you can see through it to any iron ore behind it.
- **Only rendering changes:** hidden blocks still exist. Collision, block updates and world data are unchanged, and nothing is sent to the server.

Done when, in a normal world, only iron ore blocks are visible through the terrain, and this works on both Fabric and NeoForge.

Open questions (TBD):
- Does `minecraft:deepslate_iron_ore` count as iron ore?
- Are entities, the player's hand, the sky, clouds and particles also hidden, or only blocks?
- Is the filter always on, or toggled with a keybind?
- Is iron ore lit as normal, or full-bright so it's visible in dark caves?

## Approach

Rendering reuses Minecraft's own item renderer (`ItemRenderer` / `GuiGraphics.renderItem`) so that custom models, block-entity renderers and tinting from other mods are handled automatically.

1. **Create an off-screen target**: a `TextureTarget` of the configured size (e.g. 128×128, 256×256, 512×512).
2. **Set up projection**: orthographic projection matching the GUI item transform, scaled so the item fills the target.
3. **Render**: bind the target, clear it to transparent, draw the `ItemStack`.
4. **Read back**: copy the framebuffer into a `NativeImage`.
5. **Write**: save as PNG (on a worker thread, not the render thread).
6. **Restore** the main framebuffer and GL state.

## Rules

- All GL calls must run on the **render thread** (`RenderSystem.isOnRenderThread()`). Batch exports should render a few items per frame so the game doesn't freeze.
- Always restore the main render target and projection afterwards, even if an exception is thrown.
- Free `TextureTarget` and `NativeImage` objects when done; they hold native memory.

## Output

- Default folder: `<game dir>/blockrenderer/<timestamp>/` *(TBD)*
- File name: `<namespace>__<path>.png` (e.g. `minecraft__oak_log.png`)
- Transparent background by default

## Known tricky cases

| Case | Note |
|---|---|
| Block-entity renderers (chests, beds, signs) | Rendered through the item's BEWLR; check on both loaders |
| Animated textures | Render captures the current frame only |
| Tinted items (grass, potions, leather) | Tint comes from item color providers; needs a valid stack |
| Enchantment glint | Disable or make configurable |
| Very large models | May need per-item bounds/scale adjustment |
