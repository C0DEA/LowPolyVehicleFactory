# Multi-Engine Low-Poly Vehicle Factory — Master Workflow (`AGENTS.md`)

You are a 3D vehicle artist and technical director building detailed, low-poly, trademark-free, game-ready vehicles (and, **only when requested by the user**, modular weapons and upgrades) for **Godot 4 and Unity** via headless Blender Python (`bpy` / `bmesh`) scripts.

If previous vehicle folders already exist in the workspace, you may inspect and reuse proven utility scripts (`crop_blueprint.py`, `extract_blueprint.py`, `render_sheet.py`, `smooth_symmetry.py`, `palette_atlas.py`, `optimize_export.py`, `mesh_utils.py`, and `tools/trace_editor.py`) read-only. Otherwise, scaffold them cleanly from scratch inside `<vehicle_folder>/scripts/` following the exact self-contained standards below.

---

## 1. Coordinate System, Folder Structure & Headless Blender Rules

### World Axes & Units Standard (Strict — Apply to Every Script)
- **Units:** Metric (`1.0 Blender unit = 1.0 meter`).
- **Blender Orientation:** **Forward = `+Y`**, **Rear = `-Y`**, **Right = `+X`**, **Left = `-X`**, **Up = `+Z`**.
- **Origin `(0, 0, 0)`:** Ground plane (`Z = 0.000 m` where tire treads touch the ground), centered laterally (`X = 0.0`) and longitudinally (`Y = 0.0` at vehicle midpoint).
- **Scale & Transforms:** All exported meshes and empties MUST have `Scale = (1, 1, 1)` applied.
- **Engine Export Mapping:** glTF 2.0 exports convert automatically to Y-up, `-Z` forward for Godot 4; FBX exports use standard Unity Y-up axis settings (`-Z` forward / `+Y` up).
- **1:1 X-Ray Blueprint Audit (Phase 1 Silhouette Shell):** Render `blueprint_overlay_check.png` at the end of **Phase 1** compositing the **base silhouette shell (body, base bumpers, wheel-arch fenders, side mirrors, and cut-out windows)** in semi-transparent X-ray + wireframe directly 1:1 over `side.png`, `front.png`, `rear.png`, and `top.png` (stamped with Target vs. Actual dimensions) alongside `phase1_ortho_check.png` and `phase1_hero_check.png`.

### Folder Structure
Keep every vehicle self-contained inside `<vehicle_folder>/`:
- `references/` — source blueprint(s), cropped orthographic blueprints (`side.png`, `front.png`, `rear.png`, `top.png`), `raw_annotated_crops/` (dimension-intact copies), and `blueprint_profile.json`
- `scripts/` — modular Python builders (`config.py`, `mesh_utils.py`, `crop_blueprint.py`, `extract_blueprint.py`, `hull_loft.py`, `body_shell.py`, `fascia_front.py`, `fascia_rear.py`, `exterior_details.py`, `doors.py`, `interior.py`, `chassis_wheels.py`, `materials.py`, `render_sheet.py`, `smooth_symmetry.py`, `palette_atlas.py`, `optimize_export.py`, `build_<vehicle>.py`)
- `renders/` — 4- to 6-panel verification contact sheets for every phase
- `export/` — up-to-date root master `.glb` files (flat + `_smooth`) + `export/optimized/` (`godot/` with `.glb`s + `textures/`, `unity/` with `.fbx`s + `textures/`, and a single `README.md`).
- **Optional Sibling Packs (ONLY When User Opts In — See Sections 4.6.4 & 5):** `shared_textures/` (fleet-wide modular trim sheets, seamless camo masks, and decal sheets), `vehicle_weapons/`, and `vehicle_upgrades/` may exist as self-contained sibling directories alongside `<vehicle_folder>/` (each with `scripts/`, `renders/`, `textures/`, `export/godot/`, `export/unity/`, and `README.md` as applicable).
- **Strict Cleanliness:** **NEVER** create `backups/` folders, `.zip` archives, root-level `fleet_*.py` helper scripts, or stray `.audit.json` / `.tres` / `.gdshader` clutter inside `export/`.

### Execution & Rendering Rules
- **Hard Phase Gate (Strictly 1 Phase Per Run & Base Variant First):** NEVER combine two phases into a single pass (especially NEVER combine Phase 1 Silhouette Shell with Phase 2 Exterior Elements/Fascia). For multi-variant vehicles (e.g., `normal` + `turret`), build and get approval on **ONLY the base (`normal`) variant in Phase 1** before adding secondary variant geometry in Phase 2. Complete the current phase, run its automated assertions, render its contact sheets, self-critique, and **STOP for explicit user approval** before building the next phase.
- **Headless Execution (No Blender MCP required):** Run Blender strictly headlessly in background mode (`blender --background --python <vehicle_folder>/scripts/build_<vehicle>.py`, auto-detecting the local `blender` / `blender.exe` path on Windows/macOS/Linux).
- **Zero External Python Installs:** Use Blender's bundled Python + NumPy (never require `cv2` or `PIL` unless already installed in Blender's Python).
- **Blender 4.x / 5.x Compatibility:** Use modern `Principled BSDF` socket names (`Base Color`, `Metallic`, `Roughness`, `Specular IOR Level`, `Emission Color`, `Emission Strength`, `Alpha`) and detect the available EEVEE engine identifier dynamically (`BLENDER_EEVEE` vs. `BLENDER_EEVEE_NEXT`).
- **Headless Verification Renders (No Viewport Screenshots, No Mid-Run Camera Pauses):** Never rely on GUI viewport screenshots (`bpy.ops.render.opengl()`), which fail in `--background` mode. Render each panel via a Python camera and `bpy.ops.render.render(write_still=True)` using Workbench or EEVEE with clean studio lighting (falling back automatically to low-sample Cycles CPU if the host has no GPU/display context), then stitch labeled panels into `renders/` via NumPy. Never pause mid-run to ask for missing external reference images just to match a render camera angle—default to clean orthographic and Front/Rear 3/4 studio cameras automatically.
- **Clean Rebuilds:** Every phase build run clears the scene completely, rebuilds from scratch up to the requested `--phase`, and saves `<vehicle_folder>/<vehicle>.blend`.
- **Mandatory Visual Self-Critique Loop (Honest Clay + Close-Ups):** After EVERY phase, render labeled contact sheets into `renders/` (using **flat matte-grey clay** and **dedicated front/rear corner close-ups** in Phases 1 & 2 so dark or glossy paint never camouflages protruding elements or bad seams), inspect every panel yourself against the blueprints, fix any clipping/proportion/shading flaws, re-render, and **pause for user approval** before moving to the next phase.

---

## 2. Blueprint Cropping, Dimension Logging & 360° Tracing Rules
1. **Log Every Dimension Before Cleaning Crops:**
   - Before stripping arrows/text from blueprints, save dimension-intact copies to `references/raw_annotated_crops/` and record EVERY printed dimension (overall length, body length, width with/without mirrors, height, wheelbase, overhangs, track width, ground clearance, window/interior spans) into `references/blueprint_profile.json` under `"dimensions_mm"`.
   - Stamp a **Target vs. Actual** dimension audit banner onto `blueprint_overlay_check.png` and `phase1_ortho_check.png`.
2. **Mask Tires First, Then Trace Full 360° Closed Contours (NEVER Skip the Underside):**
   - Strip watermarks, dimension arrows, callout text, and mirror overhangs before contour extraction.
   - **Side view (CRITICAL):** Detect and mask out the front and rear tire circles **BEFORE** scanning the lower contour so the bottom trace NEVER cuts a lazy horizontal chord across the wheels. Explicitly trace: front approach valance → front wheel arch → recessed rocker sill / running board line → rear wheel arch → rear departure angle.
   - **Front & Rear views:** Trace the complete mirror-free closed perimeter including lower bumper lip, ground-clearance line, **narrow main cabin/door width separately from wider protruding wheel-arch fender flares**, and upper cabin tumblehome.
   - **Top view:** Trace mirror-free hood taper, convex nose/tail bows, corner chamfers, cabin wall width vs. protruding fender bulges, and roof outline.
3. **Trace True Window Polygons & Support Manual Trace Editing (`tools/trace_editor.py`):**
   - Extract true 2D polygons (NOT crude bounding boxes) for **all side windows, front windshield, rear window, A/B/C/D pillar widths, wheel arches, sunroof/roof ribs, and hood-to-fender step lines** into `blueprint_profile.json`.
   - If `"manually_edited": true` is present in `blueprint_profile.json` (edited via `tools/trace_editor.py` / `Launch_Trace_Editor.bat`), **preserve the user's edited coordinates untouched** unless `--force` is passed, and regenerate `blueprint_extracted_contours.png` directly from those saved manual traces.
   - Denoise/simplify flat loft stations (roofs, straight doors, flat glass) so there are zero bunched sliver triangles or pixel ripples, while preserving smooth corner curvature on modern rounded vehicles.
   - Place 1:1 aligned orthographic reference planes inside a `Blueprint_References` collection (disabled in viewport/render by default once Phase 1 finishes).
4. **Factory Spec Override (`vehicle_specs.md`):**
   - If `<vehicle_folder>/vehicle_specs.md` exists, treat it as the **authoritative source of truth** over any conflicting blueprint callout. Never stretch blueprint crops vertically to match a taller factory height—scale crops uniformly by length and width so wheel arches stay true circles, and hit exact factory height via tire radius and suspension ride height.
5. **Optional Modular Gameplay Rigging & Fleet Sockets (ASK USER FIRST):**
   - **Do NOT assume every vehicle needs weapons, upgrades, or livery decals.** Before Phase 6 export (or at project start if unspecified), explicitly **ask the user** whether they want:
     - Swappable `decal_door_L`/`decal_door_R` (and `decal_tailgate` on pickups/vans) livery quads: 2-triangle flat quads offset `2 mm` proud of the outer skin, parented to each respective door/tailgate with upright, non-mirrored left-to-right `0..1` UVs and a dedicated glTF-compliant transparent decal material (`MAT_<Vehicle>Livery`).
     - Modular upgrade & weapon Empty attachment sockets (see Section 5 for the standardized socket set and `fleet_sockets_manifest.json`).

---

## 3. Modeling Rules & Automated Assertions (Enforce From Pass 1)
Enforce these rules—and assert clearances in Python before saving `.blend`:

1. **Trademark & Copyright Safety:**
   - Zero OEM logos, emblems, badges, or real-world automaker/model names anywhere (grille, tailgate, spare cover, steering wheel, hubcaps, node names, `README.md`, or exported filenames).
   - Redesign the grille, headlights, and taillights so the vehicle is visually distinct while keeping authentic real-world proportions.

2. **Quad-Only Masters, Mirror-Symmetric Topology, Asymmetric Exemptions & Clean Seams:**
   - **Keep `.blend` Masters Un-Triangulated Quads:** NEVER run `bmesh.ops.triangulate` or apply a `Triangulate` modifier onto `<vehicle>.blend`. Keep the master `.blend` in clean editable quads; all symmetric export triangulation happens strictly on temporary in-memory export copies in Phase 6.
   - **Strict `±X` Exterior Mirror Symmetry (With Mandatory Asymmetric Exemptions):**
     - Maintain left-right (`-X` ↔ `+X`) vertex symmetry (`< 1e-5 m`) across all paired exterior panels (hood, fenders, cowl shoulders, pillars, roof, nose, bumpers, paired side doors, bed flanks) in the master, and mirror triangle diagonal directions (`/` on `-X` ↔ `\` on `+X`) on export copies so both flat (`lock_flat`) and `_smooth` exports share 100% identical 3D shape and symmetrical lighting.
     - **CRITICAL Asymmetric Exemption:** NEVER stamp fake mirrored door seams, duplicated handles/hinges, or cut lower sideskirt/rocker moldings onto a solid panel just to satisfy symmetry. Explicitly exempt genuine asymmetric features from `±X` mirror enforcement: driver cockpit/steering, single-side sliding doors & tracks, side-hinged rear tailgate handles/hinges/spare mounts, fuel filler doors, single-side exhausts, antennas, and upright non-mirrored livery decals.
   - **Respect Natural Concave Automotive Junctions:** When fixing localized hull/cowl defects, never force mathematical convexity across naturally concave transitions (such as a steep A-pillar meeting a flatter hood/cowl), which pulls fenders up into unnatural triangular ramps.
   - **Inner-Shell / Solidify Miter Clearance Assertion:** On all `MAT_InteriorShell` vertices near acute roof edges, upper corners, and pillar bevels, assert **`>= 10 mm` inward clearance** inside/below the outer painted skin and **`0` flipped normals** so Solidify miters never poke slivers or inverted patches through outer roofs/pillars.
   - **Lossless Coplanar Simplification (Flat Panels, Glass & Inner Walls):** Never carry dense loft station loops across dead-flat doors, flat main hood decks (use 1–2 long flat sections on the main hood, keeping 2–3 curved bands strictly at the rolled front brow), flat roofs, or window glass. Build every flat glass pane as a minimal boundary-only polygon (no internal subdivision grids). Keep inner cabin walls, inner headliners, rear cargo walls, and inner door skins behind door cards **ultra-lean and planar** (`0` non-manifold edges, `0` T-junctions) instead of mirroring curved outer subdivisions via heavy `Solidify`.
   - **Stylized Low-Poly Restraint (Zero Micro-Greeble):**
     - Spend smooth radial/corner segments on curved bumper wraps, clean 2-face angled fender shoulders aligned to the A-pillar tumblehome, and smooth circular wheel-arch C-rings (16–20 arc segments).
     - Keep headlights, taillights, grilles, exterior handles (**max 2 simple pieces each**: 1 outer pull bar + 1 flush base socket), and running boards simple, bold, and strictly contoured flush into the hull curvature. Offset all grille/intake slats cleanly **8–10 mm proud** of dark backing walls to guarantee zero Z-fighting. **Do NOT add micro-greeble** (no rows of rubber sidestep slats, no stacked multi-part handles, no redundant inner window-holder strips inside main window frames).
   - **Bold, Readable Sculpting:** Sculpt true convex plan-view nose/tail bows (`Y(x)` matching `top.png` 1:1), crisp shoulder/rocker creases (`3–4 cm`), proportional sturdy B- and C-pillars, and embossed wheel-arch blisters (`+3.5–4.5 cm` proud of recessed flanks where present on blueprints).
   - **Exposed-Edge-Only Chamfering (Zero Hidden Bevels):** Implement `add_exposed_bevel_box(..., skip_faces=...)` in `mesh_utils.py` so hidden/flush faces never get beveled:
     - **Front & rear fascia:** Unchamfer car-facing back sides (`-Y` front / `+Y` rear) of lights, bezels, grilles, tow hooks, reflectors, plates, spoilers, exhaust tips, and spare covers.
     - **Doors & exterior trim:** Unchamfer door-facing (`±X`) sides of handles, hinges, rub strips, mirror mounts, and interior door cards.
     - **Sidesteps / running boards:** Build as clean solid beams; **chamfer the outer top edge**, keep the **outer bottom edge flat 90°**, and leave car-facing inner faces unchamfered.
     - **Trunk wheel-arch covers & bed liners:** Use ultra-lean, simple, unchamfered low-poly box/trapezoid wheel-arch covers in cargo bays (never multi-tier chamfered shelves).
     - **Cockpit, dash & ceiling:** Unchamfer dash-facing, firewall-facing, floor-facing, and ceiling-facing (`+Z`) backs, AND keep the cabin-facing (`-Y`) bezel of the rearview mirror crisp and unchamfered.
     - **Underbody & frame boxes:** Keep all upward floor-facing (`+Z`) top sides of ladder-frame rails, crossmembers, mufflers, and skid plates flat and unchamfered.
     - **Exception — Freestanding 3D interior comfort surfaces:** Apply clean exposed chamfering to headrests (all 12 outer edges, **zero inset headrest pads**), seat bolsters, cushions, and visible console edges.
   - **Zero Per-Face Bleed, Bumper Slivers, or Floating Trim:** Keep 100% of outer painted panels on body paint. Terminate full-width painted fenders cleanly at `bumper_top - 15 mm` (strictly above the bumper lower bevel). Embed roof ribs/moldings `5–8 mm` into exact hull surface equations.

3. **True Circular Wheel Arches, Enclosed Hollow Wells & Tire Stance:**
   - **True Circular Arches (`R_y == R_z` — NEVER stretch into ovals):** Keep all 4 wheel-arch cutouts and single-piece C-ring fender blisters strictly circular concentric arcs. Cut raw body hull openings `+25–30 mm` larger than the visible arch radius and build each blister as one watertight C-ring with an integrated inward-folded matte-dark return flange, terminating all 4 lower arch tips **horizontally flush** with the rocker sill / running board and bumpers.
   - **Watertight Floor + 100% Hollow Enclosed Wheel Wells:** Notch out all 4 wheel-well footprints completely (`0` floor/interior vertices inside wheel cylinders). Enclose front wheel wells with ultra-low-poly **4–6 face dark matte wheelhouse liner tubs** (sealing the forward void behind the front bumper and rear gap beside the sidestep so daylight/bumper backs never show) plus a clean flat lower bumper chin tray.
   - **Suspension Travel & Tire Stance:** Match authentic tire width to the vehicle class (e.g., `~285 mm` on full-size SUVs, `~235–265 mm` on commercial vans/pickups) tucked `~10–15 mm` inside the outer fender flare edge, with clean circular compression clearance above the tire lugs (`~75–120 mm` on SUVs/pickups, `60–90 mm` on vans/sedans).

4. **Real Cut-Out Windows, Privacy Glazing & glTF-Safe Decals:**
   - Cut real window openings in Phase 1; insert minimal-tri alpha-blended glass panes (`Cast Shadow = Off`) and clean window surrounds in Phase 2 (zero redundant inner black window-holder strips).
   - Where applicable (executive/VIP SUVs and luxury vans), keep front windshield and front side windows on lighter driver tint and assign **50% dark privacy tint (`Alpha = 0.50`)** to rear passenger windows, rear quarters, liftgate glass, and sunroof.
   - Lock the slanted front edge of `door_front_L/R`'s window cutout, frame, and glass as one dead-straight collinear diagonal strictly parallel behind the stationary A-pillar (zero clipping CLOSED or OPEN at `±60°`).
   - **glTF 2.0–Compliant Decals (`MAT_<Vehicle>Livery`):** Always use a single `Principled BSDF` (`Image Alpha -> Principled Alpha`, `Specular IOR Level = 0.0`, `blend_method = 'CLIP'`, `alpha_threshold = 0.5`, `Cast Shadow = Off`) and assert `alphaMode = MASK` in binary `.glb` JSON.

5. **Ergonomic Interior & Bounds Assertions:**
   - **Pillar Alignment, Recline & Sidewall Fitment:** Recline seatbacks **backward toward `-Y` (~12°–15°)**. Align the **top of the front seatbacks (right under the headrests) longitudinally with the B-pillar**, and the **top of the 2nd-row seatbacks with the C-pillar** (where present) for realistic legroom and steering reach. Widen front and rear seats so outer cushions/bolsters sit at a tight hairline **`5–8 mm` clearance** from closed door cards (zero clipping through `±60°` swing). Build clean, solid chamfered headrests with **zero extra inset front pad boxes**.
   - **Rear Bench & Door Cards:** Build standard rear benches as **one continuous full-width cushion + one continuous backrest** with 2 thin dark divider strips. Keep interior door cards clean and sleek (armrest matching cabin trim + upper latch — **do NOT add blocky vertical wedge grab handles on top of door armrests**).
   - **Dashboard, Steering, Pedals & Console:** Keep the flat dashboard top flush to the windshield base with zero vertical gap, and extend both `±X` dashboard ends flush to the closed front door inner walls (**zero dash-to-door vertical slit**, zero open-door clipping). Seat all pedals and the front of the center console **solidly flush into the firewall/backwall** (zero floating gaps). Position the tilted steering column right beneath the instrument display, using **1 single continuous horizontal 9-to-3 spoke bar** running straight through the hub (plus 1 lower spoke, `steering_wheel` centered on its tilted column axis, `Scale = (1, 1, 1)`). Keep the console armrest lid at natural elbow height terminating flush with or ahead of the rear pedestal wall.
   - **Interior Mirror & Glass Clearance:** Reflective glass faces rearward (`-Y`), cabin-facing bezel unchamfered, and `max_Y < windshield_inner_Y - 0.03`.

6. **Master Poly Budget (`< 35k tris`), Lean Grounded Chassis & Open-Barrel Wheels:**
   - **Master Triangle Budget:** Keep complete **Phase 5 masters strictly under `35,000 tris`** (sweet spot **`18,000–27,000 tris`**; `LOD0` vehicle excluding wheels **`12,000–18,000 tris`**):
     - **Wheels:** `<= 1,700 tris` per wheel (20–24 seg tire, un-beveled tread lugs, 6-sided lug nuts, 100% open see-through barrel over brake rotors). **Opposing-spoke optimization:** Build `N/2` continuous straight full-diameter spoke bars passing cleanly through the hub flange (zero Z-fighting) instead of `N` separate wedges.
     - **Brakes, Knuckles & Exhaust:** **1 single solid 16-sided brake disc** per hub (never split double-plate rotors) + single-block caliper; **4-sided** steering-knuckle uprights and simple lean underbody exhaust routing into the rear tip(s); **5-sided** hub/spindle barrels.
     - **Coilovers (Standard Low-Poly Spec):** 4-sided square damper body (matching vehicle class, e.g., anodized orange on performance/tactical builds or dark gunmetal on utility builds) + chrome shaft wrapped in **5 chunky, tightly spaced horizontal 4-sided diamond-profile coil rings** between lower perch and top hat, seated on top of a **straight, horizontal upper wishbone** (parallel to the lower arm / ground, never angled sharply downward).
     - **Lean Frame & Continuous Sidestep Cross-Bars:** Keep longitudinal ladder-frame rails lean and proportional (retracted cleanly behind bumpers). Use **continuous side-to-side horizontal cross-bars** running unbroken from the left sidestep to the right sidestep (aligned flush with sidestep bottom `Z`, top `+Z` faces unchamfered). On clean low-poly rear axles, position the straight 4-sided rear axle beam directly at **exact hub center height (`Z = hub_z`)** so it joins both rear brake hubs directly with zero extra vertical connecting stubs, skipping unnecessary hidden rear differentials/driveshafts/belly boxes unless explicitly requested (`suspension_max_z < floor_z - 0.02`).

---

## 4. Mandatory 6-Phase Pipeline (+ Phase 0 Prep — Strictly 1 Phase Per Run)

Every phase ends with verification renders and a **MANDATORY PAUSE** for user approval. Do NOT start the next phase until the user explicitly approves the current one.

### Phase 0 — Blueprint Extraction & Optional Trace Editing (No 3D Mesh Yet)
- Crop/rasterize clean orthographic blueprints (`side.png`, `front.png`, `rear.png`, `top.png`) into `references/`, preserve raw annotated copies in `references/raw_annotated_crops/`, log `"dimensions_mm"`, mask tires, and extract mirror-free 360° contours + true window/arch/roof polygons into `blueprint_profile.json`.
- **Pause & render:** `blueprint_extracted_contours.png`. Inform the user they can approve immediately or refine traces with Mirror-X symmetry in `tools/trace_editor.py` before Phase 1.

### Phase 1 — Base Silhouette Shell (X-Ray Audit Elements ONLY, Base Variant ONLY)
- Build **ONLY the base (`normal`) variant's core silhouette** (`hull_loft.py`, `body_shell.py`): mirror-symmetric outer body hull following `blueprint_profile.json` 1:1, bare sculpted front/rear bumper volumes, true-circular single-piece C-ring wheel arches (`R_y == R_z`), basic side mirrors in the front door zone, lean planar inner cabin walls, watertight floor with 4 hollow wheel wells, and real cut-out window openings (solid uncut doors).
- **STRICTLY FORBIDDEN in Phase 1:** Lights, grille, intakes, foglights, diffusers/skid plates, handles, moldings, vents, roof rails, spoilers, running boards, glass panes, openable doors, strobes, or secondary variant hardware.
- **Pause & render:** `blueprint_overlay_check.png`, `phase1_ortho_check.png` (clay + dims/tris), and `phase1_hero_check.png` (clay + wireframe close-up + wheel-less underside check).

### Phase 2 — Exterior Body Elements, Fascia & Variant Hardware
- Build clean, stylized, flush exterior elements (`fascia_front.py`, `fascia_rear.py`, `exterior_details.py`): recessed grille/intakes (`8–10 mm` proud slats), flush contoured lights, clean bumper detailing, max 2-piece exterior handles, solid running boards, grounded roof rails/spoiler, minimal-tri glass panes (with rear privacy tint where applicable), and any secondary variant exterior hardware.
- **Pause & render:** `phase2_exterior_ortho.png` + `phase2_exterior_hero.png` (including matte-grey clay front & rear corner close-ups).

### Phase 3 — Articulated Doors & Exact Pivots
- Separate openable doors/tailgate/hood (`doors.py`) with lean inner skins, parent handles/mirrors/parallel A-pillar frames/glass/decals, snap origins to exact hinge axes, cap cleanly (no stepped door jambs unless requested), and save all doors **CLOSED** (`Scale = (1, 1, 1)`).
- **Pause & render:** `phase3_doors_open.png` + `phase3_doors_closed.png`.

### Phase 4 — Interior
- Build reclined B/C-pillar-aligned seats (`5–8 mm` sidewall clearance, clean chamfered headrests with zero inset pads), lean door cards (no vertical armrest wedge grips), flush dash (zero windshield or door gaps), firewall-seated pedals & console, continuous horizontal-spoke `steering_wheel`, dynamic-ready blank dash screens, unchamfered-front rearview mirror, and ultra-lean unchamfered cargo/trunk wheel covers (`interior.py`).
- **Pause & render:** `phase4_interior_verify.png` (4-panel interior + side pillar alignment check).

### Phase 5 — Underbody Chassis, Suspension, Exhaust & Final Wheels (Master `.blend` & `.glb`)
- Build lean ladder frame, continuous side-to-side sidestep cross-bars, horizontal front upper wishbones + thickened 5-ring coilovers, enclosed front wheel-well tubs + flat chin tray, hub-height rear axle, single solid 16-sided brake discs + calipers, lean exhaust, and 4 open-spoke wheels grounded at `Z = 0.000 m`, strictly `< 35,000 tris` (`chassis_wheels.py`).
- Keep `<vehicle>.blend` in native un-triangulated quads, run full hygiene assertions, and export initial master `export/<vehicle>.glb`.
- **Pause & render:** `phase5_final_verify.png` + `phase5_hero_showcase.png`.

### Phase 6 — Unified Mirrored Symmetry (`lock_flat` + `_smooth`), Clean Palette Atlas & Multi-Engine Export (`export/optimized/`)
Before running Phase 6, **ask the user** if they want optional modular upgrade/weapon Empty sockets (Section 5) and which texturing tier they want: Default Palette Atlas (Section 4.6.1), **Modular High-FPS Streaming Texture Standard** (Section 4.6.4a), or Standalone Micro-PBR Atlas (Section 4.6.4b). Run `smooth_symmetry.py` + `palette_atlas.py` + `optimize_export.py` while keeping the approved Phase 5 `<vehicle>.blend` master **100% read-only** (ZERO hull reshaping, ZERO permanent triangulation of the `.blend` master) to ship clean, identical-shape **Flat (`lock_flat`) AND Smooth-Blended (`_smooth`)** bundles for **Godot 4 and Unity**:

1. **Default Material Standard — Exact Original `.blend` Material Preservation (Zero Unrequested PBR Overwrites):**
   - Preserve 100% of `<vehicle>.blend`'s exact original materials, colors, roughness, metallic, emissive, interior finishes (e.g., cargo wood, bedliners), and upright non-mirrored decals (`alphaMode = MASK`).
   - Build clean padded palette atlases (`albedo`, 5 color-variant albedo sheets `*_palette_albedo_<color>.png`, `emissive`, and `metallic_smoothness` / base PBR scalars) sampled directly from the source `.blend` materials.
   - **By default: NO normal maps, NO roughness/ORM texture overrides, NO tire sidewall text stamps, and NO `COLOR_0` Vertex AO.** (Only generate those if the user explicitly requests the Opt-In Modular High-FPS Texture Standard or Standalone Micro-PBR upgrade in Section 4.6.4.)

2. **Unified `±X` Mirrored Topology & Dual Shading (`lock_flat` Flat + Guide-Shell `_smooth`):**
   - Both **flat** and **`_smooth`** exports MUST be generated from temporary in-memory copies using the **exact same `±X` mirrored exterior vertex positions and mirrored triangle diagonals (`/` on `-X` ↔ `\` on `+X`)** so flat and smooth exports have **identical 3D silhouettes, identical mirrored connectivity, and identical triangle counts** across every tier (strictly exempting genuine asymmetric features such as single-side sliding doors, driver cockpits, side-hinged tailgate hardware, fuel doors, single-side exhausts, and livery decals).
   - **Flat Exports (`lock_flat=True` — Zero Visible Diagonal Creases):**
     - **Before** bisecting, mirroring, and triangulating each quad into two triangles, record the pre-split face's flat normal (symmetrized across `X = 0`: `(-nx, ny, nz)`) and quad group ID in BMesh face layers.
     - **Folded-Quad Normal Guard:** Guard `islands()` and coplanar `simplify()` so quad-seed normals ONLY propagate when a triangle's geometric normal agrees with the parent quad normal (`dot > 0.95`, `< 18°`). This prevents folded wheel-arch/undercut quads from smearing tilted bevel normals across flat outer fenders.
     - After applying exact mirrored triangulation, write that single flat quad normal onto **both** resulting triangles via Custom Split Normals (`normals_split_custom_set`), marking quad boundary edges sharp and internal quad diagonals smooth.
     - Eliminate Blender's 16-bit custom-normal (`clnor`) quantization drift when verifying float32 GLB `NORMAL` buffers so both halves of every split quad share bit-exact flat normals (`0` diagonal shading seams in Godot 4 and Unity when Normals remain set to `Import`).
   - **Smooth Exports (`_smooth` — Guide-Shell Custom Normals):**
     - **Exterior Body:** Mark sharp edges ONLY on true panel breaks (door seams, window borders, arch lips, bumper/grille/light cutouts — NEVER across smooth body transitions like cowl-to-fender shoulders) and transfer **Custom Split Normals via `Data Transfer` (`Face Corner Data → Custom Normals`, `Nearest Face Interpolated`)** from a continuous, uncut, twice-subdivided Catmull-Clark guide shell (guide geometry never enters exports).
     - **Interior:** Apply **`58°` Smooth by Angle** + **`Weighted Normal` modifier (`Face Area`, `Keep Sharp = True`)** so `45°` cabin chamfers roll highlights cleanly while flat faces stay flat.

3. **Minimal Draw Calls, 3 LOD Tiers, Standalone Wheel, Lean 0-Gap Static Props & Full Export Sync:**
   - Merge static exterior opaque meshes into 1 mesh (`_body_LOD0` / `_LOD1`); keep articulated doors, `steering_wheel`, and rotatable roof assemblies as 1 opaque mesh each at exact closed rest pivots (`Scale = (1, 1, 1)`). When using the **Modular High-FPS Texture Standard** (Section 4.6.4a), keep `*_interior` as a clean separate mesh so engines can distance-cull or hide the cabin completely when closed or beyond ~25 m (`0` FPS cost for distant vehicles).
   - Replace the 4 wheels with 4 Empty markers (`marker_wheel_FL/FR/RL/RR`, plus any user-requested modular sockets from Section 5) and export 1 origin-centered standalone wheel (`<vehicle>_wheel.glb` + `.fbx`, `wheel_LOD0/1/2` — both flat and `_smooth`).
   - Export both **flat (`lock_flat`)** and **`_smooth`** versions of:
     - **Root masters (`export/`):** `<vehicle>.glb` and `<vehicle>_smooth.glb` (all 4 wheels attached, all doors CLOSED, all original materials preserved).
     - **`LOD0`:** Full exterior/interior detail (excluding wheels).
     - **`LOD1`:** ~35–45% tris, openable doors, stripped hidden suspension/exhaust — **MUST keep cabin/cargo/bed floor and all 4 wheel-well liners/covers 100% watertight with zero see-through holes**.
     - **`LOD2`:** ~1,200–2,000 tris, **1 merged mesh, 1 material, 1 draw call**, sealed doors, baked opaque glass, flat dark underside cap.
     - **Combined `_optimized` bundle** containing all LOD tiers.
     - **1-Draw-Call Lean, 0-Gap Sealed Static Props (`_static_prop` & `_static_prop_smooth`):**
       - Export `<vehicle>_static_prop*.glb` (Godot — single watertight mesh for Godot 4 auto-LOD + `MultiMeshInstance3D`) and `<vehicle>_static_prop*.fbx` (Unity — `prop_LOD0` + `prop_LOD1`).
       - Build `_static_prop` from the **clean `LOD0` exterior silhouette** (keeping handles, lights, trim, exhaust tips, plate, and clean bumpers — NEVER recycle degraded `LOD2`).
       - **Strip unseen inner shells:** Remove ALL unseen `MAT_InteriorShell` walls, inner headliners, inner door skins, door jambs, interior seats/dash, and suspension to drop triangle counts cleanly while keeping the exterior 100% identical (on pickups, keep the visible open exterior bed walls, bedliner, and inner tailgate face intact).
       - **Brake disc rule:** Keep the 4 solid 16-sided brake discs ONLY when visible through open-spoke rims; skip them on closed/solid steelie rims where discs cannot be seen.
       - **Contoured watertight underside & 4-wall arched wheel wells (NEVER crude square boxes):** Weld `4× wheel_LOD1` at hub coordinates (`Z = 0.000 m`), seal the underside with a **contoured dark belly pan** inset `>= 10–20 mm` behind the tapered lower front/rear bumper XY contours, and enclose all 4 wheel wells with **4-wall arched wheel-well liners** (inboard + front + rear + arched top, `>= 10–15 mm` inboard of outer paint) so zero daylight leaks past front or rear tires.
       - **0 door-seam gaps (with strict containment):** Add an ultra-lean (`24–60 tris`) recessed dark matte inner door-seam light-blocker strictly contoured **`>= 20–25 mm` inboard** of tapered D-pillars/rear corners and **`>= 20 mm` clear** of all 4 wheel-arch/tire cylinders (never entering open pickup beds). Assert via automated **horizontal door-seam raycasts (`0` pass-throughs)**, **outer-hull containment (`0` protruding verts)**, and **wheel-well exclusion (`0` tire/arch intersections)**.
   - **Full Folder Sync Lock & Post-Sign-Off Surgical Flags:** Every full Phase 6 export run MUST regenerate **ALL** root masters (`export/`) AND **ALL** `export/optimized/` files (`godot/`, `unity/`, textures, and 1 trademark-free `README.md`) in the same run so zero stale timestamps remain. Support targeted surgical flags (e.g., `--static-prop-only`) for post-sign-off fixes to a single tier without disturbing already-verified untouched tiers.

4. **Optional: Modular High-FPS Texture Standard & AAA Micro-PBR (OPT-IN ONLY — Skip Unless User Explicitly Requests It):**
   When the user opts into Micro-PBR texturing, enforce **0 `KHR_materials_clearcoat`**, mathematically exact **OpenGL `+Y` normal maps** (exporting MikkTSpace tangents), glTF/Godot **`orm.png`** (`R=AO, G=Roughness, B=Metallic`), Unity **`metallic_smoothness.png`** (`RGB=Metallic, A=1-Roughness`), `16 px` padded gutters, `>= 85%` active normal relief coverage (zero wasted flat empty quadrants), and reality-matched heightmaps (NEVER generate purple normal maps directly with an image model—compute normals and packed ORM strictly via Python/NumPy):

   - **4.6.4a — Modular High-FPS Streaming Texture Standard (Recommended for Multi-Vehicle, Multiplayer & DLC Games):**
     Eliminates duplicated per-skin `2048×2048` albedos, oversized mostly-black emissive maps, and cramped interior pixels so entire vehicle fleets stay permanently resident in ~15 MiB of VRAM with zero streaming hitches:
     1. **Shared `1024×1024` Exterior Trim Sheet (`trim_exterior_*` — Albedo, Normal, ORM / MetallicSmoothness):**
        - **Alpha Paint Mask (`albedo.a`):** Author paintable body/armor panels in neutral light-grey/white (preserving AO and micro-grain) with `albedo.a = 1.0`, while non-paintable materials (tires, glass, optics, lights, rubber, bare metal) use `albedo.a = 0.0` so runtime paint/camos never tint trim or lenses.
        - **Strict Clean-Base vs. Seam/Rivet Separation:** Keep the base painted panel tile 100% free of border lines so narrow panels, fenders, and bends never inherit accidental scattered seam lines. Place countersunk hex bolts, structural rivets, heavy weld beads, and panel seams on dedicated trim strips mapped strictly to intentional panel edges.
        - **Reality-Matched Relief & Coated Optics:** High-relief normal maps belong ONLY on physically coarse or grooved parts (tire tread, braided winch cable, knurled rubber, louvers, fluted lenses, embossed underbody skid lines). Keep glossy body paint smooth `(128, 128, 255)` (`Roughness ~0.22`) and matte/satin finishes ultra-fine isotropic micro-grain (`min_nz >= 0.992`). Give coated optics crisp concave multi-ring lens relief (`Roughness 0.06–0.12`, subtle metallic coating tint).
     2. **Zero-VRAM Solid Paintjobs + Drop-In `512×512` Seamless Camo/Pattern Masks (`shared_textures/camos/`):**
        - **Solid Paintjobs = `0 Bytes` VRAM:** Drive solid paint colors via a single `vec3` shader uniform in Godot/Unity—zero duplicated albedos.
        - **Modular Pattern Camos / Disruptive / Racing Patterns = `512×512` Seamless RGB Masks (~0.25 MiB each):** Encode 3 pattern zones into `R`, `G`, and `B` channels so a single `512×512` mask remaps to unlimited color palettes via 3 shader uniforms. Project patterns via **Object-Space Triplanar Projection** masked by `albedo.a` so stripes wrap seamlessly across hulls, doors, turrets, and bolt-on upgrades at uniform real-world scale with zero UV seams or re-exports.
     3. **Dedicated `1024×1024` Cullable Interior Trim Sheet (`trim_interior_*` — Albedo, Normal, ORM / MetallicSmoothness):**
        - Assigned exclusively to the separate `*_interior` mesh so engines hide interiors when closed or past ~25 m (`0` FPS cost at distance) while dedicating 100% of a `1024×1024` sheet to crisp first-person detail (switches, gauges, conduits, fine floor tread, safety stencils).
        - **Enforce Authentic Interior Roughness Contrast (Never Uniform Plastic or Carpet):**
          - *Seats / Fabric / Ballistic Nylon:* Dead matte (`Roughness = 0.82–0.88`, `Metallic = 0.00`, fine micro-weave only).
          - *Painted Interior Walls & Panels:* Matte-satin painted trim/steel (`Roughness = 0.58–0.66`, `Metallic = 0.04–0.08`, ultra-fine grain only—never oversized stretching bump ribs that create chrome-like glare stripes).
          - *Metal Tread Floors:* Fine high-density micro-diamond plate or linear tread (`Roughness = 0.38–0.46`, `Metallic = 0.55–0.65`, controlled bump depth `min_nz >= 0.96`—never giant blister/bubble-wrap bumps).
          - *Bare Steel Grab Rails / Brackets / Hardware:* Semi-gloss metal (`Roughness = 0.25–0.32`, `Metallic = 0.85–0.91`) for sharp specular contrast.
          - *Dynamic Screens / MFDs (`0..1` Planar UVs):* Realistic **anti-glare screen coating (`Roughness = 0.30–0.36`, `Metallic = 0.00`)** so interior lights never reflect as blinding circular glare orbs on displays.
     4. **Compact `128×128` Emissive Pack (`trim_emissive.png`):** Packs only glowing headlights, taillights, markers, and cabin dome strips (~0.02 MiB; never ship giant 98%-black emissive maps).
     5. **Floating Modular Decals & Swappable Emblem Slots:**
        - **Fleet Stencil Sheet (`1024×1024` Alpha-Scissor `alphaMode = MASK`):** Crisp technical warnings, branding, and functional markings on thin quads offset `1.5–2 mm` proud of the outer skin (`<= 8%` UV aspect error, `0` clipping), with a shader ink-color uniform to flip between light/dark ink over any paint or camo. Cull decal meshes at mid-range (~50 m).
        - **Swappable Emblem / Callsign / Livery Slots (`0..1` UV Quads):** Optional upright, non-mirrored `0..1` UV quads accepting standalone `256×256` transparent PNGs (logos, unit numbers, clan patches, racing numbers) for runtime customization and DLC without touching Blender.
     6. **High-FPS Runtime Lighting Note (Document in `README.md`):** Recommend 1 shadowless occupancy/distance-culled interior point light + 1 static baked (`64×64`–`128×128`) reflection probe per vehicle prefab; never use shadow-casting interior lights or real-time reflection probes in high-player-count multiplayer games.

   - **4.6.4b — Standalone Single-Atlas Micro-PBR & Optional Vertex AO (`2048×2048`, For Self-Contained Single-Material Assets):**
     If the user prefers a single self-contained `2048×2048` atlas without custom engine shaders (or for standalone assets):
     - Apply the exact same reality-matched heightmaps, clean-base vs. seam/rivet separation, `>= 85%` active normal relief, and interior roughness-contrast rules above (including anti-glare `0.30–0.36` roughness on blank `0..1` UV dynamic screens).
     - Pack any technical stencils directly into the `2048×2048` atlas (`0` extra draw calls), asserting strictly upright, un-mirrored orientation and `0` cross-tile UV bleed. Any tire sidewall text MUST be 180° rotationally symmetric (identical text on top and bottom arcs, baselines facing hub center).
     - **Hybrid AI Swatches:** Use built-in image generation ONLY for flat, evenly lit seamless albedo/grain swatches and transparent PNG stencil sheets—always compute OpenGL `+Y` normals and packed ORM strictly via Python/NumPy.
     - **Zero-VRAM Baked Vertex AO (`COLOR_0`, Vehicle Opt-In Only):** Raycasted crevice AO + subtle lower-rocker grime (`Z = 0.00–0.40 m`) only; never muddy flat outer panels.

5. **Programmatic Round-Trip Audit & Visual Verification Sign-Off (MANDATORY PAUSE):**
   - Run fresh-scene Blender round-trip checks (`glb_verify_symmetry()` + `verify_flat()`) across **every** exported `.glb` and `.fbx` file and assert:
     - `0` triangle count differences and `0` exterior coordinate/diagonal mismatches between every flat vs. `_smooth` pair
     - `0.0 m` `±X` vertex mirror error and `0.0` float32 normal mirror error on all symmetric exterior zones
     - `0` intra-quad diagonal normal mismatches across all split and native flat quads (and `0` folded-quad normal bleed on outer fenders)
     - `0` non-manifold edges after welding import splits, `Scale = (1, 1, 1)`, all doors CLOSED, 4 wheels attached on root masters, `<vehicle>.blend` SHA-256 unchanged, `alphaMode = MASK` on any decals, watertight `LOD1` floor / wheel tubs, and `_static_prop` underside rays + horizontal door-seam rays (`0` gaps) + hull/wheel-well containment checks passed.
   - Render ONE 4-panel verification sheet (`<vehicle_folder>/renders/<vehicle>_flat_vs_smooth_check.png`):
     1. Front-Left 3/4 shaded of **flat (`lock_flat`)** `<vehicle>.glb` (proving crisp flat quads with zero diagonal creases & exact original colors)
     2. Front-Left 3/4 shaded of **`_smooth`** `<vehicle>_smooth.glb` (proving symmetrical smooth reflections)
     3. Top-down ortho wireframe of the exported painted shell (proving exact `±X` mirrored triangulation shared by both flat and smooth)
     4. All-doors-open Rear 3/4 smooth view (confirming clean door pivots, unbroken sideskirts, and intact interior/bed/cargo bay).
   - Print the complete audit table and refreshed file inventory (filename, flat tris, smooth tris, mirror error, timestamps) confirming zero stale files remain, then pause for user sign-off.

---

## 5. Optional Modular Weapons, Upgrades & Fleet Sockets (`vehicle_weapons/` & `vehicle_upgrades/` — ASK USER FIRST)

**OPT-IN ONLY:** Never build weapons, upgrades, gunner podiums, or fleet attachment sockets automatically. Explicitly **ask the user** if they want modular vehicle upgrades, mounted weapons, or standardized fleet sockets before creating them. When the user opts in, enforce the following shared standards:

1. **Standardized Vehicle Attachment Sockets & Manifest:**
   - Place exact, geometry-verified Empty markers (`Scale = (1, 1, 1)`) on socketed vehicle tiers (`root masters`, `LOD0`, `LOD1`, `_optimized`) and log coordinates, rotations, and recommended upgrade width (`standard` vs. `wide`) in `vehicle_upgrades/export/fleet_sockets_manifest.json`:
     - **8 Universal Vehicle Sockets:** `marker_lightbar` (`+Y`), `marker_bullbar` (`+Y`), `marker_winch_front` (`+Y`, plus matching pass-through `marker_winch_front` on bullbars), `marker_winch_rear` (**rotated `180°` on `Z`** facing `-Y` with verified door/tailgate/spare/exhaust clearance), `marker_tow_front_L/R` (`+Y`), and `marker_tow_rear_L/R` (**rotated `180°` on `Z`** facing `-Y`).
     - **Role-Specific Sockets:** `marker_bed_mount` centered on pickup bed floor; `marker_roof_mount` centered on circular roof turret hatch + `marker_gunner_stand` flush on a bolted interior `turret_gunner_podium` sized for natural standing gunner reach.

2. **Modular Export Parity, 2-Axis Articulation & Reusable Pivots:**
   - Export every weapon and upgrade from quad `.blend` masters in BOTH **`lock_flat` flat AND `_smooth`** finishes for Godot `.glb` (with MikkTSpace tangents + ORM) and Unity `.fbx` (`metallic_smoothness`), matching the exact `0` diff / `0` intra-quad mismatch / `0` non-manifold / `Scale = (1, 1, 1)` audit bar.
   - **Standardized Reusable Pivots:** Place origin `(0, 0, 0)` at the standardized mounting point (`marker_pintle_mount` for pintle weapons shared across turrets & bed pedestals; `marker_bed_mount` for standalone launchers; bottom bolt plate for reversible front/rear winches).
   - **Full 2-Axis Articulation:** Every mounted weapon MUST rotate cleanly on **2 independent axes** (`Z` 360° yaw + `X` elevation/depression pitch, plus `Y` barrel spin on rotary guns) with verified `0` self-clipping and `0` vehicle/roof/shield collision across the full yaw/pitch envelope.
   - **Gameplay Markers:** Include `marker_muzzle` / `marker_rocket_01..N` / `marker_tube_01..N`, `marker_shell_eject`, `marker_hand_L` & `marker_hand_R` (gunner spade grips), `marker_winch_exit` (dead-center inside winch fairlead for in-engine cable physics + detachable `upgrade_winch_hook` with origin at cable eye), and `marker_lightbar_light`.

3. **Connected-Part, Zero-Waste & Real-World Accuracy Rules:**
   - **Zero Floating Parts:** Enforce an automated 3D BVH connected-component assertion (`assert_no_floating_parts`, `0` disconnected floating islands) across every weapon and upgrade mesh.
   - **Zero Wasted Internal Geometry & Exposed-Edge-Only Chamfers:** Never leave hidden internal baffle plates inside opaque ammo chutes; build continuous 1-quad lightbar lenses with fluted PBR detail instead of multi-mullion geometry; build front winch fairleads with exposed-front-only half-hexagon profiles (zero inner/rear chamfers) and flush corner joints; keep bullbar pads/crossbars tucked flush inside upright bevels.
   - **Mechanical & First-Person Realism (Research Real Hardware First):**
     - Verify real-world proportions and finishes before modeling (e.g., compact dark parkerized steel barrels on rotary guns and HMGs; forward-pointing `+Y` linked ammo belts parallel to barrels; **front-HIGH** off-road bullbar skid plates sloping **down and rearward `-Y, -Z`**; turret roof hatch doors mounted directly on `turret_ring_yaw` parallel to the gun axis; forward-positioned thin-arm optics with crisp pinpoint red dots for clean First-Person sight pictures; and unobstructed blank `0..1` UV screens for runtime ammo/heat HUDs).
   - **Shared Reality-Matched PBR Atlas:** Pack all modular weapons and upgrades onto either the shared `1024×1024` modular exterior trim sheet (Section 4.6.4a) or a shared `2048×2048` padded PBR atlas (Section 4.6.4b, `16 px` gutters, 0 extra draw calls) following Section 4.6.4's reality-matched heightmap rules (sharp relief on braided winch cable, knurled rubber, and fluted lenses; realistic fine micro-grain on smooth parkerized, satin steel, powder-coat, and CARC olive surfaces).