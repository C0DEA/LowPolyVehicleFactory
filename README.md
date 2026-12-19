# LowPolyVehicleFactory

A structured, headless Blender Python (`bpy` / `bmesh`) AI-agent workflow for generating optimized, trademark-free, game-ready low-to-mid-poly vehicles for **Godot 4** and **Unity**.

![Tactical Fleet Hero Lineup](images/tactical_fleet_hero_lineup.png)
![Tactical Fleet Hero Lineup](images/01_fleet_hero_front_banner.png)
![Tactical Fleet Hero Lineup](images/02_fleet_hero_rear_banner.png)
![Tactical Fleet Hero Lineup](images/03_fleet_features_showcase.png)

> *All meshes, UVs, PBR atlases, LODs, and multi-engine exports shown above were generated headlessly via Blender Python using `AGENTS.md`.*

## Camo Variants & Multi-Engine LOD Lineup
![Camo Variants and Multi-Engine LOD Lineup](images/phase6_camo_variants_and_lods.png)

---

## What It Produces
- **Strict 6-Phase Build Pipeline** (Blueprint Tracing → Silhouette Shell → Exterior & Fascia → Articulated Doors/Openings → Playable Interior → Chassis & Wheels → Multi-Engine Export) with mandatory visual verification gates after every phase.
- **Native Quad `.blend` Masters** kept cleanly under `35,000 tris` with automated hygiene assertions (`0` non-manifold edges, `0` floating parts, `0` interior poke-throughs, exact `±X` mirror symmetry, `Scale = (1, 1, 1)`).
- **Dual Shading & Full LOD Exports** in both **Godot 4 (`.glb`)** and **Unity (`.fbx`)**:
  - Identical-silhouette **Flat (`lock_flat`)** and **Smooth (`_smooth`)** exports
  - `LOD0`, `LOD1`, 1-draw-call `LOD2`, 1-draw-call sealed `_static_prop`, and a standalone origin-centered wheel
- **Flexible Texturing Options:** Preserved palette atlases, standalone `2048×2048` Micro-PBR, or a **Modular High-FPS Streaming Texture Standard** (shared `1024×1024` exterior trim + `0`-VRAM solid paint uniforms + `512×512` triplanar RGB camo masks + cullable `1024×1024` interior trim + alpha-scissor decals).
- **Optional Modular Sockets:** Opt-in standardized Empty hardpoints for swappable utility gear, racks, and mounted attachments.

## Requirements
- **Blender 4.x or 5.x** (runs headlessly via CLI—no Blender MCP or external Python packages required)
- Any AI coding agent that reads `AGENTS.md` (Cursor, Claude Code, Antigravity, Codex, etc.)

## Quick Start
1. Clone or download this repository and place **`AGENTS.md`** in the root of your vehicle workspace.
2. Create a folder for your vehicle (e.g. `my_vehicle/references/`) and drop in your orthographic blueprints (and optional `vehicle_specs.md` or reference photos).
3. Tell your AI coding agent:
   > *"Read `AGENTS.md` strictly and run **Phase 0** for `my_vehicle/`."*
4. Review the verification renders in `my_vehicle/renders/` at each phase gate before approving the next phase (`Phase 1` → `Phase 6`).

## Updates & License
- **Always pull the latest official version directly from this repository.**
- See [`LICENSE`](LICENSE) for usage terms (free to use and privately edit for personal or commercial projects; no selling, re-hosting, or public redistribution without permission).
