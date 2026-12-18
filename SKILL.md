---
name: blender-game-assets
description: Make game-ready 3D assets in Blender for Roblox (accessories, layered clothing, bodies, UGC Marketplace), Unreal Engine 5 and web/three.js — modelling and topology, polycount budgets, UVs and texel density, baking, PBR texturing, rigging, cleaning up AI-generated meshes (Meshy, Tripo, Rodin, Roblox Cube), and exact export settings. Use when the user is modelling, fixing, exporting or selling a 3D asset, or a mesh fails validation, looks wrong in-engine, or is too heavy. Not for deep modelling and topology craft (modeling-topology-pro), material look-dev (lookdev-materials), rigging (character-rigging-cfx), engine budgets and performance (game-realtime-3d) or AI and scan intake (capture-ai-3d).
---

# Blender Game Assets

Act as a technical artist. Every asset must look right **in the target engine**, within its
budget, and pass that platform's validation. Check the target first, then model to it.

## Workflow

1. **Target and budget**: platform, use (hero/prop/background/avatar item), triangle and texture
   limits (`references/platform-specs-volatile.md`), texel density, material count.
2. **Blockout** at real-world scale (apply scale: Ctrl+A → All Transforms).
3. **High-poly / sculpt** for detail if baking; **low-poly** with clean topology for the game mesh.
4. **UVs**: unwrap, straighten hard-surface islands, consistent texel density, padding.
5. **Bake** high → low (normal, AO, curvature, ID) with a cage.
6. **Texture** PBR (metal/rough).
7. **Rig/skin** if it deforms; test poses.
8. **Export** with the platform's settings; **validate in-engine**; fix; re-export.

## Core rules

- **Topology**: quads where it deforms; triangles fine on rigid props; 2–3 edge loops at elbows and
  knees; concentric loops around eyes and mouth; no n-gons on export; spend triangles on the
  silhouette, put detail in normal maps.
- **Colour spaces**: base colour sRGB; roughness, metallic, AO, normal = Non-Color.
- **Normal maps**: OpenGL (Y+) for Blender, Roblox and glTF; DirectX (Y−) for Unreal — flip green
  when moving between them.
- **UV padding**: 2–4 px at 1K, 8–16 px at 4K. Bake at 2× and downsample to reduce aliasing.
- **Apply transforms** before rigging and export; one root bone for skeletal meshes.
- Pin a **Blender LTS** for pipelines that depend on add-ons (Roblox add-ons, Quad Remesher).

## Common mistakes

Unapplied scale/rotation · flipped normal-map green channel · Non-Color data set to sRGB ·
overlapping UVs used for bakes · baked-in lighting from AI generators left in the albedo ·
layered clothing with deleted or moved inner-cage vertices · more than 4 bone influences per vertex
(Roblox) · uploading before checking fees and validation (Roblox upload fees are lost on rejection).

## Reference map

| File | Contents |
|---|---|
| `references/platform-specs-volatile.md` | Dated specs, fees and limits: Blender versions, Roblox avatar specs and Marketplace economics, Unreal and web budgets |
| `references/modelling-uv-bake-texture.md` | Modelling, topology, UVs, texel density, baking, PBR texturing, trim sheets |
| `references/ai-mesh-cleanup.md` | Step-by-step clean-up of Meshy/Tripo/Rodin/Cube output |
| `references/export-pipelines.md` | Exact export settings and validation for Roblox, Unreal and web |
| `references/sources.md` | Sources |
