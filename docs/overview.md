# Overview

## Purpose

BlockRenderer renders Minecraft blocks and items (vanilla and modded) to image files. *(Assumed from the name; confirm and adjust.)*

Typical uses:
- Generating icons for wikis, documentation and mod pages
- Exporting every item from a mod or namespace in one batch
- Producing consistent, transparent-background PNGs at a chosen resolution

## Goals

- Works on **Fabric** and **NeoForge** with the same features and behavior
- Client-side only: no server install needed
- Uses the game's own renderers, so modded blocks with custom models or block-entity renderers look correct
- Configurable output size, background and output folder

## Non-goals

- Not a world/structure exporter (single blocks and items only, at least initially)
- No server-side component

## Open questions (TBD)

- Target Minecraft version(s)
- How rendering is triggered: keybind on hovered item, client command (e.g. `/blockrender <namespace>`), GUI, or all three
- Output formats beyond PNG (e.g. animated GIF for animated textures)
- Mod ID (assumed `blockrenderer`)
