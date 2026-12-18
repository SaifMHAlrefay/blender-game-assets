# Modelling, UVs, baking, texturing

## Modelling

- **Hard surface**: start from primitives; bevel edges (or weighted normals + bevel modifier) so
  edges catch light; support loops or mid-poly with weighted normals for game meshes; mirror
  modifier for symmetric parts; apply modifiers before export.
- **Organic**: sculpt (dyntopo or multires) for the high-poly; retopologise to a clean low-poly
  with edge flow following muscles and deformation.
- **Stylised vs realistic**: stylised (hand-painted or flat colour) is cheaper, reads at small
  sizes, ages well and passes moderation more easily on youth platforms.

## UVs

- Mark seams on hidden or natural edges; unwrap; average island scale; pack with padding.
- **Texel density**: keep it consistent across an asset set (10.24 px/cm is a common first-person
  Unreal convention, not a standard); use the Texel Density Checker add-on.
- Straighten hard-surface islands (Follow Active Quads) for clean texture lines.
- Overlap/mirror UVs only for parts that don't need unique baked detail — never for bake sources.
- Roblox: one UV set; Unreal: UV channel 1 for lightmaps if not using Lumen-only lighting.

## Baking (Cycles or Marmoset/Substance)

1. Name pairs `part_high` / `part_low`; align them.
2. Use a **cage** (or extrusion + max ray distance) to avoid ray misses and skewing.
3. Bake normal (correct Y orientation for the target), AO, curvature, material ID, thickness if needed.
4. Bake at 2× target resolution; downsample.
5. Check for artefacts at UV seams and hard edges (split UVs at hard edges).

## PBR texturing (metal/rough)

- Base colour: no lighting or shadows baked in; realistic albedo ranges (no pure black/white).
- Metallic is ~0 or 1 (mostly binary); roughness carries most of the realism.
- Tools: Substance Painter (subscription), ArmorPaint (low cost), Blender texture painting,
  Quixel/Fab materials.
- **Trim sheets** for modular environments (one texture serving many meshes) — huge savings for
  city-scale game scenes.
- Texture sizes: hero 2K (4K only for close-up heroes on desktop), props 512–1K, web/mobile smaller.

## Rigging basics

Rigify for humanoids targeting Unreal; Roblox R15 rigs from Roblox templates/add-ons; apply scale
before parenting; automatic weights then paint fixes; test extreme poses; shape keys export via
FBX and glTF; keep influences ≤4 per vertex for Roblox and mobile.
