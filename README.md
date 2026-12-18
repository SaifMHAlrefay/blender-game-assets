# Blender Game Assets

**Game-ready 3D assets in Blender for Roblox, Unreal Engine 5 and the web: topology, UVs, baking, PBR, rigging, AI-mesh clean-up and exact export settings.**

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
(3D art). Built from current primary sources — standards bodies, official documentation,
peer-reviewed research and recognised practitioners — and checked in December 2026.
Time-sensitive facts are dated inside the files; re-verify anything you rely on.

Platform limits and Marketplace fees are dated (December 2026) — re-check the official docs.

## What's inside

```
blender-game-assets/
├── SKILL.md        # when to use it, method, rules (loaded first)
└── references/     # detailed reference files, loaded only when needed
```

| File | Contents |
|---|---|
| `references/ai-mesh-cleanup.md` | Cleaning up AI-generated meshes (Meshy, Tripo, Rodin, Roblox Cube, Hunyuan3D) |
| `references/export-pipelines.md` | Export pipelines |
| `references/modelling-uv-bake-texture.md` | Modelling, UVs, baking, texturing |
| `references/platform-specs-volatile.md` | Platform specs and fees — VOLATILE (last verified December 2026) |
| `references/sources.md` | Sources |

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/SaifMHAlrefay/blender-game-assets ~/.claude/skills/blender-game-assets
```

**Claude Code (one project)**
```bash
git clone https://github.com/SaifMHAlrefay/blender-game-assets .claude/skills/blender-game-assets
```

**Claude.ai / Claude desktop app**: download [`dist/blender-game-assets.skill`](dist/blender-game-assets.skill) (a ready-made
skill package) and upload it under Settings → Capabilities → Skills (the exact menu may change).

## Example prompts

> My Roblox accessory fails validation — what's wrong?

> Clean up this Meshy character so it can be rigged.

> What export settings do I need for Unreal skeletal meshes?

> How do I bake a high-poly sculpt onto a low-poly game mesh?

> Compress this GLB for a three.js site.

## Sources

Every claim traces to `references/sources.md`. Corrections and updates are welcome via issues
or pull requests.

## License

MIT © 2026 SaifMHAlrefay
