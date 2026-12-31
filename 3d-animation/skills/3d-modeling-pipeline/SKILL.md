---
name: 3d-modeling-pipeline
description: Professional 3D modeling pipeline for hard-surface machinery and sculpted assets. Use when generating, reviewing, or advising on 3D models, meshes, UVs, baking, rigging, pivots, animation, or industrial equipment and hard-surface machinery from reference photos. Covers retopo, baking, rigging, and animation pose tests.
---

# 3D modeling pipeline

Follow a real production pipeline: choose hard-surface or sculpt, match reference, respect poly budget, retopo and bake when detail was sculpted, separate and pivot moving parts, then run the stage QA checklist before handing work back.

If the workspace has no mesh generator, no glTF loader, and no geometry checker, self-check with the checklist below. When a mesh pipeline is available, run the same checks against the mesh data.

Industrial machinery from reference photos is the default hard-surface path.

## When to use this skill

Load this skill in full before you:

- generate, block out, retopo, UV, bake, rig, animate, or export a 3D model
- review a mesh, turntable, or 3D screenshot
- write a prompt, spec, or brief for a 3D asset
- advise on poly count, UVs, normals, pivots, or part separation

Skip it for work that does not involve a 3D model.

## Choose the path

Pick one primary path from the subject, not from the tool you happen to have.

| Path | Use for | Do not use for |
| --- | --- | --- |
| **Hard-surface** | Machinery, mechanical parts, housings, fasteners, panels, tools, engines, pumps, guards | Skin, cloth folds, terrain, creatures |
| **Sculpt** | Organic or highly complex shapes: cast organic forms, damaged rubber, sculpted grips with irregular wear, characters | Flat panels, cylinders, bolt circles, sheet metal |

A machine can still have a sculpted sub-part (a worn rubber boot, a cast organic handle). Model the machine hard-surface, sculpt only that sub-part, then retopo and bake the sculpt onto its own low-poly mesh.

If the brief is industrial equipment photographed from reference photos, start on the hard-surface path.

Decision points:

- If orthographic or side views exist, do not start from a single beauty shot.
- If the use, camera distance, or platform is unknown, ask before modeling past blockout.
- If a generated mesh is the starting point, keep the raw import, match the reference camera, and compare against a withheld view before repairing.
- If parts must move independently, separate them before detailing.

## Hard-surface path: industrial machinery from reference photos

Use this path when the source is reference photos of a real machine.

### 1. Gather and read the references

- Collect front, back, left, right, top, and a three-quarter view when they exist. Note which views are missing.
- Record real-world scale: overall length, width, height, and any dimension printed on the machine or in the brief.
- List moving parts: levers, wheels, chucks, guards, doors, slides, triggers, belts.
- List repeated hardware: bolts, vents, ribs, feet. Count them. Do not invent extra fasteners.
- Write down materials you can see: painted metal, bare steel, rubber, plastic, glass, warning labels.

Do not start modeling from a single beauty shot if orthographic or side views exist.

### 2. Match scale and primary masses

- Work in real-world units. Millimetres for handheld tools and small machines; metres only if the scene is already in metres. State the unit.
- Block the silhouette and the large masses first: body, motor housing, base, handle, tank, guard.
- Check proportions against the references before adding bevels, bolts, or labels. A wrong silhouette cannot be saved by detail.
- Keep the origin and ground plane consistent. The machine sits on its feet or base, not floating.

### 3. Build manufactured form

- Construct from planes, cylinders, and controlled booleans or equivalent hard-surface operations. Prefer clean manufactured edges over sculpted lumps.
- Hold hard edges with support loops or weighted normals / custom split normals, matching the shading the delivery format needs.
- Keep panel gaps, shut lines, and chamfers consistent with the photos.
- Instance repeated bolts and identical feet instead of unique meshes, unless a part must move or be replaced on its own.
- Model thickness where the camera can see an edge, a hole, or an open guard. Do not leave paper-thin shells on hero assets.

### 4. Separate moving parts and set pivots

- Each part that rotates, slides, or detaches is its own object.
- Place the pivot on the real axis: hinge pin, shaft centre, slide rail. Apply rotation so the pivot orientation matches that axis.
- Name parts for the mechanism (`guard_hinge`, `chuck`, `wheel_front_left`), not `Cube.014`.
- Leave clearance so a posed part does not intersect its housing.

### 5. Detail, UV, and shade for the delivery use

- Add only the detail the camera and use case will see. Micro-scratches belong in textures, not in extra loops, unless the brief is a close-up hero.
- UV with consistent texel density. Put seams on hidden edges, panel gaps, or the back of the machine.
- Bake or author normals for small hardware that was modeled high and reduced, or for detail that will never be geometry.
- Keep material slots aligned with real parts: housing paint, rubber grip, metal shaft, warning label.

### 6. Pose-test mechanisms

- Rotate or slide every moving part through its real range.
- Check intersections, flipped normals on the inside of a swung guard, and pivots that orbit instead of hinge.
- Return parts to the rest pose used by the references before export.

## Sculpt path: organic or complex shapes

Use this path when the shape is organic or too complex to build cleanly as hard-surface.

1. **Sculpt a high-poly mesh first from reference images.** Match the silhouette and major forms before pores, wear, or style.
2. **Iterate on style and shape** against the references. Lock proportion before surface detail.
3. **Retopologize to a low-poly mesh.** The low-poly is the asset that ships or deforms.
4. **Bake the high-poly detail** into normal maps, and into displacement or height maps when the silhouette or close-up needs it.
5. Continue with UVs, materials, and, if the asset moves, skinning and rig tests.

Do not ship the sculpt mesh as the real-time or rigged asset.

## Shared downstream rules

### Poly budget

Set the budget from camera distance and use, then stay inside it.

| Use | Budget rule |
| --- | --- |
| Distant catalogue or background | Lowest count that holds the silhouette |
| Product page, orbit, or three-quarter hero | Enough loops for silhouette, panel gaps, and visible holes |
| Close-up of a control, chuck, or label | Local density only where the camera goes |
| Mobile or real-time web | Lower than desktop hero; bake detail instead of adding loops |
| Rigged or deforming mesh | Extra loops at joints and bends, still inside the use budget |

State the target triangle or quad count, the camera distance, and the platform before modeling past blockout. If the use is unknown, ask. Do not default to "as dense as possible".

### Retopology, edge loops, and quads

- Retopo to a low-poly mesh after a sculpt, and after a hard-surface high-poly if the high-poly is too dense to ship.
- Prefer quads. Keep faces even. Avoid long thin triangles on deforming or hero surfaces.
- Plan edge loops before drawing them: around holes, along panel edges, and in rings at joints that will bend.
- On a mesh that will be rigged, loops must follow the deformation: circular loops around a wrist, elbow, or rubber boot; support loops beside a hard mechanical edge that must stay sharp.
- Do not leave n-gons on deforming surfaces. A hidden n-gon on a static hard-surface cap is acceptable only if the delivery tool triangulates it cleanly and shading stays correct. Prefer quads anyway.

### Bake

- Explode or cage so rays hit the intended high-poly surface.
- Bake normals for surface detail. Bake displacement or height when the low-poly silhouette would otherwise lose form.
- Check the bake on the low-poly under a grazing light. Fix skew, seams, and missed cavities before texturing over them.

### Skin, rig, and pose tests

When the asset deforms or has a skeleton:

1. Skin the low-poly mesh, not the sculpt.
2. Keep influences limited and weights smooth across loops.
3. Test extreme poses, not only the rest pose: bend, twist, open, close.
4. Look for seam splits, collapsing joints, candy-wrapper twists, and weights that drag a neighbouring part.
5. Fix loops and weights, then retest. Do not hide a deformation fault with a corrective shape unless the brief asks for one.

Hard-surface machines usually need object pivots and part separation, not skin weights. Skin only the flexible bits (hose, boot, cable) or a character.

### Animation

When the brief asks for motion:

- Block the action with the body or the mechanism first. Keep rigid metal rigid. Keep feet or contact points planted during contact.
- For a walk or step, measure planted-foot drift in world space after applying intended travel. A planted foot in an in-place clip travels backward relative to the body.
- For a machine, animate the separated parts around the pivots set in the hard-surface path. Do not skin a rigid housing to fake a hinge.
- Test the rest pose, the extreme of each moving part, and a contact pose from a second angle.
- A spinning preview can explain a mechanism. It is not an engineering acceptance test.

## Stage QA checklist

Run this list yourself at the end of each stage. Report pass, fail, or blocked, with the evidence you used (reference view, measurement, screenshot, or mesh stat). Do not mark a stage done with an unchecked fail.

If a mesh file is available, read its stats. If only images or a brief are available, check what those can prove and mark the rest blocked.

### A. References and brief

- [ ] Subject classified as hard-surface, sculpt, or mixed, with the reason
- [ ] Reference views listed; missing views named
- [ ] Real-world scale and unit recorded, or marked unknown
- [ ] Moving parts and repeated hardware listed
- [ ] Delivery use and camera distance recorded, or asked

### B. Scale, proportion, and blockout

- [ ] Overall length, width, and height match the references or the stated dimensions
- [ ] Silhouette matches each available reference view
- [ ] Primary masses are in the right place before detail
- [ ] Model sits on its contact points; origin and ground are consistent
- [ ] Unit is stated and consistent across parts

### C. Geometry

- [ ] Mesh is manifold where the delivery needs a solid: no holes, no internal faces, no stray verts
- [ ] Watertight if the brief needs a closed volume (print, collision, boolean)
- [ ] Normals face outward; no inverted shells on visible surfaces
- [ ] No unintentional non-manifold edges, zero-area faces, or duplicate faces
- [ ] Hard-surface edges shade cleanly; sculpted forms have no accidental lumps
- [ ] Poly count is inside the stated budget for the use and camera distance
- [ ] Visible intersections are intentional (a seated bolt) or fixed

### D. Retopo, UVs, and bake

- [ ] Shipping mesh is the low-poly, not the sculpt or the dense high-poly
- [ ] Quads dominate; deforming areas have planned edge loops
- [ ] UV islands have consistent texel density for the delivery resolution
- [ ] Seams sit on hidden edges or natural breaks
- [ ] No overlapping UVs unless the brief asks for mirrored or stacked shells
- [ ] Normal bake matches the high-poly; no skew, seams, or empty cavities
- [ ] Displacement or height is present when the silhouette needs it

### E. Parts, pivots, rig, and pose

- [ ] Each moving part is a separate object
- [ ] Pivot sits on the real hinge, shaft, or slide axis
- [ ] Rest pose matches the references
- [ ] Every moving part was posed through its range without bad intersections
- [ ] Rigged meshes were tested in extreme poses for seams and deformation
- [ ] Names identify parts; nothing ships as a default primitive name

### F. Handoff

- [ ] Failed checks are listed with the fix, or marked blocked with what is missing
- [ ] Export format, unit, and up-axis match the brief
- [ ] Textures, maps, and mesh names travel together

## How agents should report

When you generate or review a model, end with:

1. Path chosen (hard-surface, sculpt, or mixed)
2. Scale, unit, poly budget, and delivery use
3. Checklist result by stage (A–F)
4. Failures and the next fix
5. Anything blocked on missing references or missing mesh access

Do not claim a check passed unless you actually compared the model or the references.

## Defaults when the brief is silent

- Target delivery format is often unstated (glTF, FBX, USD, or renderer-native). Ask, or state the format you exported.
- Default real-time budget for a product hero is often unstated. Ask per brief until a number is confirmed.
- Machinery models default to exterior only, unless the brief asks for a cutaway or for internal parts the photos do not show.

## References in this list

When you need a tool, prompt, or review skill, use the lists in this category. Do not invent repos or links.

- Tools by pipeline stage: [../../README.md](../../README.md)
- Prompts and review skills, quoted from the source article: [../../prompts.md](../../prompts.md)
- Useful review prompts for this pipeline: reference direction, generated-asset review against a withheld side view, contact-sheet review, and independent review. Those texts are in `prompts.md`.

## Install

Copy this folder so the agent can find `SKILL.md`.

**Claude Code.** Copy the folder to `.claude/skills/3d-modeling-pipeline/` in the project, or to `~/.claude/skills/3d-modeling-pipeline/` for a user-wide install. Claude Code loads skills from those directories.

**Cursor.** Copy the folder to `.cursor/skills/3d-modeling-pipeline/` in the project. You can also add a short pointer in `AGENTS.md`: when a task asks you to generate, review, or advise on a 3D model, read this skill in full, follow the pipeline, run the stage QA checklist, and report the checklist result.

**Kiro.** Copy the folder to `.kiro/skills/3d-modeling-pipeline/`. For auto-inclusion on 3D tasks, add a steering file that tells the agent to read this `SKILL.md` in full before generating, reviewing, or advising on a 3D model.

**Other agents.** Any agent that reads `SKILL.md` can use the folder as-is. Agents that only read `AGENTS.md` should get a pointer in `AGENTS.md` to this file, with the same instruction: load it in full before 3D generate, review, or advice, including industrial machinery modeled from reference photos.

Keep the pipeline text in `SKILL.md`. Pointers in `AGENTS.md` or steering files should send the agent here, not keep a second copy of the rules.
