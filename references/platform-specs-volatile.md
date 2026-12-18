# Platform specs and fees — VOLATILE (last verified December 2026)

## Blender

- **5.3** stable (10 Nov 2026, not LTS): native 3D Gaussian splats, NVIDIA DLSS viewport
  denoiser, Vulkan default on Windows/Linux, EEVEE Material Lighting nodes (toon shading), optional
  Projects system, Quad-Sphere primitive, LoopTools built in, rebuilt Video Sequencer.
- **5.2 LTS** (14 Jul 2026, supported to Jul 2028) — recommended for add-on-dependent pipelines;
  4.5 LTS supported to Jul 2027. 5.0 (Nov 2025) brought ACES/HDR colour management and SDF/volume
  Geometry Nodes.

## Roblox avatar items (Creator Hub)

- Rigid and layered accessories: **max 4,000 triangles**; Marketplace textures **max 2048×2048**
  (some third-party guides still say 1024 — the official page says 2048); single mesh, single
  material, watertight.
- Layered clothing: meshes named `<Name>_InnerCage` and `<Name>_OuterCage` from Roblox templates
  (edit only the outer cage); skinned to R15 with **≤4 influences per vertex**.
- Bodies need an outer cage to support layered clothing; dynamic heads use FACS poses.

## Roblox Marketplace economics (official docs + DevForum, 2026)

- Upload fee **80 Robux** per submission (500 for emissive items); not refunded if moderation rejects.
- Publishing advance (refunded through rebates): **10–2,500 Robux** by category (10 classic 2D;
  600 layered clothing; 1,500 hats, faces, heads, emotes); emissive ×5.
- Since **14 July 2026**, 2D and 3D items share one economic model (some sites wrongly say a
  200 Robux upload fee — DevForum says 80).
- In-experience sales: creator 30%, platform 30%, **experience owner 40%**.
- Direct Marketplace sales: progressive share — ~33% at 1.15× the price floor; third-party
  reproductions show ~50% at 2× and a 70% cap at ≥6×.
- Eligibility: ID verification to upload; Roblox Plus/Premium to publish (lapsing can remove
  items from sale).
- "What sells": no rigorous public data — test, don't assume.

## Budgets (heuristics unless marked)

- Roblox accessory: 4,000 triangles (hard limit); in-experience MeshPart ~20K (verify).
- Unreal 5: Nanite for dense opaque static geometry; traditional LODs for skeletal meshes,
  translucent/masked materials and mobile.
- Web/three.js: draw calls in the low hundreds per scene; hero assets in the tens of thousands of
  triangles; GLB under a few MB with compression.

## AI-asset licensing

Steam requires AI-content disclosure (Content Survey, since Jan 2024; reportedly narrowed in Jan
2026 to content players directly experience). Fab, Roblox and Meshy (tier-dependent ownership)
have their own terms — read the current ToS before selling. Copyright for purely AI-generated
output is uncertain in several jurisdictions.
