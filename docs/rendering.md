# Rendering

How BlockRenderer turns a block or item into an image. All of this lives in the shared `render` and `export` packages, which live on the `shared` branch.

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
