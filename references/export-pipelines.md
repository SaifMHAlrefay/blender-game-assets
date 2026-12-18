# Export pipelines

## Roblox

- Format: FBX or glTF via Studio's 3D Importer.
- Before export: apply transforms; scale that matches Roblox's templates (studs workflow); one
  mesh and one material for accessories; textures as PNG.
- Avatar items: start from Roblox's official Blender templates/add-on; keep cage vertex order;
  `<Name>_InnerCage` / `<Name>_OuterCage`; R15 skinning ≤4 influences; attachment points correct.
- In Studio: Accessory Fitting Tool / Avatar Setup → test on several body types and animations →
  run validation → only then upload (fees aren't refunded on rejection).
- In-experience meshes: check triangle count, collision fidelity (Box/Hull for performance),
  `RenderFidelity`, and streaming.

## Unreal Engine 5

- Format: FBX, USD or glTF via Interchange.
- Units: Unreal uses centimetres and Z-up. In Blender set Unit Scale 0.01 (metric) or export with
  scale applied so 1 m = 100 uu; forward axis per Epic docs; apply transforms.
- Static meshes: collision meshes named `UCX_<MeshName>_##` (convex pieces); sockets `SOCKET_`;
  enable Nanite for dense opaque statics; LODs otherwise.
- Skeletal meshes: single root bone; turn off "Add Leaf Bones"; don't let the Armature object
  become an extra bone; export animations separately or as actions; retarget with IK Rig.
- Normal maps: DirectX (flip green from Blender's OpenGL bakes) or tick "Flip Green Channel" on import.
- Materials: rebuild in Unreal (or Substrate); use packed ORM textures (AO/Roughness/Metallic).

## Web (three.js / glTF)

- Export GLB from Blender (apply modifiers, +Y up handled by exporter, include tangents if
  normal-mapped).
- Optimise: `gltf-transform optimize in.glb out.glb --texture-compress ktx2` (Draco or Meshopt for
  geometry, KTX2/Basis for textures); check flags against current docs.
- Load in three.js with `GLTFLoader` + `DRACOLoader`/`MeshoptDecoder` + `KTX2Loader`.
- Verify in a glTF viewer (e.g. gltf.report, Babylon/three viewers): materials, scale, animations,
  file size.
