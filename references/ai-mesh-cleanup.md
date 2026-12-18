# Cleaning up AI-generated meshes (Meshy, Tripo, Rodin, Roblox Cube, Hunyuan3D)

Typical problems: messy triangulated topology, floaters, non-manifold geometry, baked-in lighting
and shadows in the texture, poor UVs, no rig, wrong scale/orientation, asymmetry, style drift
across a set.

## Procedure

1. **Import and orient**: check scale (real-world units), forward axis, apply transforms.
2. **Clean geometry**: delete loose parts/floaters; Select → Select All by Trait → Non Manifold;
   merge by distance; recalculate normals (Shift+N).
3. **Decide: decimate or retopologise**
   - *Decimate* (Decimate modifier, collapse) — fast, triangle soup; fine for **rigid** accessories,
     props, background assets.
   - *Retopologise* (Quad Remesher, Instant Meshes, Blender Voxel/QuadriFlow remesh + manual cleanup)
     — required for anything that **deforms** (characters, bodies, cloth).
4. **Re-unwrap UVs** on the clean low-poly.
5. **Re-bake** detail from the original dense AI mesh onto the clean low-poly (normal, AO, colour).
6. **Fix the albedo**: paint out baked lighting, shadows and highlights (AI generators often bake
   them in); unify colour palette across a set.
7. **Rig** if needed (Roblox templates / Rigify), weight paint, test poses.
8. **Re-check budgets**: triangles (Roblox accessories ≤4,000), texture size, material count.
9. **Validate in the engine** (Roblox Accessory Fitting Tool / Avatar Setup validation; Unreal
   import log; glTF viewer).
10. **Record provenance** (tool, date, licence tier) for marketplace terms and disclosure.

## Prompting AI generators for cleaner output

Ask for a neutral A-pose/T-pose for characters, even flat lighting ("unlit, albedo only"), a
single object on a plain background, symmetric design, and a stylised look when the platform
favours it. Generate the concept as an image first, then image-to-3D for more control.
