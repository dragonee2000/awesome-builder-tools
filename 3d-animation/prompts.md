# 3D and animation prompts and skills

Repos and one-line descriptions come from [@everyonebpup](https://x.com/everyonebpup)'s X Article "How to Build Almost Anything with AI: 228 GitHub Repos, Skills & Prompts" (https://x.com/everyonebpup/status/2137120456121409974). Descriptions are kept as the article wrote them.

The 31 prompts and skills below are quoted verbatim from the 3D extraction of that article. They are listed in article order.

## P1. Reference direction: decide which reference controls what (section 01, "the prompt I keep coming back to")

```text
Use reference A for proportions and silhouette. Use B for surface finish.
Borrow only the camera height and light direction from C. The setting,
markings and color palette should come from my brief.


I'm making [deliverable] for [audience]. The moment that matters is [action].
Keep [specific detail] unchanged even if you have to simplify something else.
You can invent [details]. Flag anything you need to measure or confirm.


Give me the editable source and a preview in the medium people will actually
see. If you can't run or inspect the result here, tell me what's unverified.
```

## P2. Getting a useful second version without saying "better" (section 01)

```text
Keep the current version as A. My problem is [visible symptom] at [angle,
screen size or timecode]. Give me B with only [suspected cause] changed.
Match the framing, pose and exposure so I can compare them. If B introduces
a new problem, show me where. Keep both versions editable.
```

## P3. Instruction to pair with any linked skill collection (section 01)

```text
Read the linked project and identify the smallest skill relevant to my brief.
Tell me its actual name, what inputs it expects and whether it's available
in this workspace. Use it if already installed and suitable. Otherwise give
me the useful approach in plain language and flag any missing dependency.
Ask before installing software, uploading files or using paid services.
```

## P4. Prompt for a curious inspection robot, Scout (section 02)

```text
Create an original knee-high inspection robot in Blender. Give it a wide
painted housing, a deeply recessed glass lens, 2 jointed legs and a small
amber light on its own left side. Make it recognizable in silhouette.
Keep the housing, lens, links and feet individually editable.


Animate a 6-second shot. The robot notices a loose screw, leans in too far,
catches itself with a short step and looks around as if nobody saw it.
Let the lens lead the movement. Keep the metal rigid and the feet planted
during contact. Use a low, steady camera with enough floor visible to read
the recovery step. Deliver the Blender scene, a clean loop and a rig view.
```

## P5. Foot-contact skill (section 02)

```text
Read the clip rate, root-motion convention and contact intervals. Sample a
named sole marker in world space after applying intended travel. Report drift
per planted interval, show the worst frame and preserve the original clip.
```

## P6. Prompt for a walk that feels too light (section 02)

```text
Keep the stride length and camera fixed. Let the body accept the weight
slightly later than the foot touches down. Compress the supporting leg,
give the free foot enough clearance and let the housing settle after the
step. Keep the eye on its target. Show the old and new walks side by side
at normal speed, then show the planted foot against a floor grid.
```

## P7. Industrial arm: rigid links and pivots (section 02)

```text
Design a compact articulated arm for a tabletop sorting cell. Give every
rigid link its own object and put each rotation axis through the visible
joint center. Use a fixed pedestal, a shoulder, an elbow and a wrist with
a small gripper. Expose the pivot locations for inspection.

Show it picking up a foam block, clearing a low divider and setting it down.
Let the fingers close before the block moves. Keep the grasp stable until
release. Show a fixed wide shot and a close-up of the wrist. Call out any
assumed joint limits. Treat this as a visual study of the mechanism.
```

## P8. A human who looks like the same person from every angle (section 03)

```text
Create an original adult field photographer for a third-person game.
She has a strong brow, a slightly uneven fringe, a cropped canvas jacket,
a cross-body camera strap and worn leather boots. Keep the face, hair,
jacket, camera and strap separately editable. Use my reference sheet for
proportions. Preserve small asymmetries when the view changes.

Give me a neutral studio turntable, a portrait under soft side light and
a full-body pose reaching for the camera. Include a plain shaded view of
the shoulders, hands and knees. If the back is missing from the references,
identify the design choices you made there. Keep a clean rigged source.
```

## P9. A movement test where the character holds an object (section 03)

```text
Create a movement test for an original adult depot technician. Use the
approved neutral model. Give her a short jacket, tied hair and a handheld
scanner. Block the action with the body first. She spots a label, shifts
weight, steps forward, bends slightly at hips and knees, raises the scanner,
holds it still long enough to read, then settles back.

Show contact poses from front and side. Check foot placement, wrist alignment,
elbow clearance and the grip. Keep fingers attached to the scanner through the
hold. Render the body pass before adding hair, fabric or camera movement.
```

## P10. Hand-contact skill (section 03)

```text
Track the palm, thumb and 2 fingertips relative to the object during the
hold. Flag sliding, fingers passing through the surface and changes in grip
that have no visible cause. Show the first contact, tightest grip and release
from a second angle. Preserve the performance outside those intervals.
```

## P11. Hair and clothing secondary motion (section 03)

```text
Use my scanner animation. Compare the plain body pass against a pass with secondary motion. Lock the
scanner grip and planted foot. Let the hair follow the head turn with a small
delay and settle after it. Prevent the jacket hem from passing through the leg.
If simulation is unavailable, use articulated controls and identify the keyed
parts. Show the worst frame of penetration, the fix and the adjacent frames.
```

## P12. Checking and repairing a generated asset against a withheld side view (section 04)

```text
Import the generated asset into a separate collection. Preserve the raw import.
Match the reference camera first. Compare the outline, openings and contact
surface against the attached side view. Mark areas hidden in the input photo.
Make a working copy. Repair the handle opening and separate the straps only
if needed for motion. Show a clay render, a wireframe and a textured turntable.
Report scale, triangle count and texture sizes before and after the edit.
```

## P13. Product shot that makes the material readable (section 04)

```text
Create a product film of the supplied 3D pod. Use a charcoal background,
a broad soft reflection across the curved shell and a narrow rim along the
rear panel. Keep the camera close enough to read the seams. Let a slow
orbit reveal the recessed controls without changing the product design.

Make 2 looks with identical framing. A uses satin painted metal. B uses
slightly textured molded plastic. Include a still where the reflection
crosses the same corner in both looks. Keep any wear near actual hand contact.
```

## P14. Environment: a street you could walk down (section 04)

```text
Build a walkable hillside street at blue hour just after rain. A bakery
is closing at the top of the hill. Make the warm window visible through
gaps between parked bikes, signs and low walls. Use the slope to reveal
the shop gradually. Keep a clear route from the bus stop to the entrance.

Let shallow puddles reflect the window. Keep the raised pavement drier.
Repeat a small family of doors, pipes and awnings with local variations.
Show a continuous walk at eye height and a high view of the street layout.
Leave enough room for the camera to turn without clipping a wall.
```

## P15. Three.js viewer for a GLB people can rotate (section 04)

```text
Build a responsive Three.js viewer for the supplied GLB. Let visitors orbit
the model, select an individual component, pause a clip and return to the
original view. Keep the feet visible in portrait orientation. Use a neutral
floor and restrained lighting. Show a useful poster if the asset fails.

Read the actual clip and part names from the file. Compare the dimensions
against the source. Save desktop and phone previews, including the rear view.
Keep a direct link between the selected component and its label as I rotate.
```

## P16. Interactive 3D exploded view of a motorcycle engine in Three.js (section 06)

```text
Build an interactive 3D viewer for a detailed motorcycle engine using Three.js.Use the supplied 3D assembly and preserve its original geometry, materialsand component hierarchy.

Create a reversible exploded-view animation that separates every individualcomponent, including the cylinder head, piston, crankshaft, gears, bearings,housing, screws and bolts.

Animate each component along its appropriate disassembly axis. Introducestaggered timing between mechanical groups, smooth acceleration anddeceleration. Prevent components from passing through each other.

Allow users to freely rotate, zoom and inspect the engine at any pointduring the animation. Include playback controls, a timeline slider anda reset camera button.

Use realistic metallic materials, subtle surface imperfections, physicallybased lighting, ambient occlusion and soft contact shadows.

Keep the interface minimal. Make the mechanical details the visual focus.Verify that reversing the animation returns every component to its exactoriginal position without visible drift.

Deliver an interactive viewer with editable source code and a completeassembly and disassembly animation
```

## P17. Product demo built from supplied robot clips (section 07)

```text
Build a clean motion demo around my supplied robot clips. Keep the original
framing and playback speed. Let the active motion label, timeline and status
text follow the clip. Switch the controls automatically without drawing a
cursor. Use a small monochrome monitor for the alternate view.

Match the outgoing and incoming poses where possible. If the angles are too
different, cut on a clear action instead of blending 2 bodies together.
Preload the next clip. Check for a frozen first frame, a flash at the cut,
a second copy playing out of sync and any distortion of the original motion.
Keep technical readouts limited to data present in the source.
```

## P18. Launch film in 12 seconds (section 07)

```text
Make a 12-second launch film at 24 fps from my game footage. Start low
beside the robot. Let the headlight find the battery. On frame 132 the
battery seats and the headlight goes dark. Hold long enough for the viewer
to notice the strip of light under the door. Follow the return, let the
door open and end on Last Shift with a quiet invitation to play.

Keep the blackout easy to understand on mute. Build an editable timeline
and give me a widescreen version and a vertical edit with its own framing.
Preserve the clean gameplay footage. Show me the frames around the blackout
and the final title at phone size.
```

## P19. Seamless turntable loop (section 07)

```text
Create a 5-second turntable at 24 fps. Render frames 0 through 119.
Keep exposure, focal length and the subject center fixed. Show the sequence
116, 117, 118, 119, 0, 1, 2, 3 as a strip. Check reflections, shadows,
background motion and any particles across the join. Play it 3 times.
If the camera jumps, fix the path before adding a dissolve.
```

## P20. Cut-review skill, for cuts and loop joins (section 07)

```text
Compare the last 4 frames before each cut with the first 4 after it.
Track screen direction, exposure, shadow position, pose and moving text.
Report the exact frame where continuity breaks. Check the encoded file too.
For loops, treat the join as another cut. Keep the clean master unchanged.
```

## P21. drawing-diff skill: compare revisions (section 08)

```text
Read the revision inputs and coordinate convention. Reopen both exports.
Compare the bounding box, centers, diameters and volume against independent
calculations. Label missing checks. Never infer approval from a matching render.
```

## P22. Read a drawing as a reviewer before modeling (section 08)

```text
Read the attached drawing as a reviewer. Make a table with feature ID,
sheet and zone, visible callout, units, value, tolerance if printed, and status.
Use explicit, derived, unclear or missing. Preserve diameter and radius symbols.
List conflicting revisions and duplicate dimensions. Do not scale the screenshot
to fill gaps. Write each derived value as a formula using named inputs.
Return a marked-up copy and the shortest list of questions blocking the model.
Do not start geometry until the critical dimensions agree.
```

## P23. Parametric camera mounting plate in CadQuery (section 08)

```text
Create a parametric plate using CadQuery. Inputs in mm are width 120,
height 80, thickness 6, edge offset 12, 4 corner through holes of diameter 6 and central
through diameter 28. Measure each corner center 12 mm from both adjacent edges. Center the large bore. Use lower-left XY coordinates and extrude in positive Z.
Derive hole positions from width, height and offset. Reject nonpositive sizes,
holes breaking through an edge and overlapping holes. Keep square corners.

Save the script, a STEP export and a dimension report. Reopen STEP in a fresh
process and measure the solid count, bounding box, through holes and volume.
Report unavailable checks honestly. Make a front preview with labeled centers.
Use a separate folder for every revision. Never send output to a machine.
```

## P24. Revision B of the plate: change only the named width (section 08)

```text
Use the attached 120 mm plate. Create revision B with width 140 mm. Change only the named width input.
Regenerate the model, STEP, front view and hole table. Overlay A and B using
the same lower-left origin. Highlight changed dimensions. Verify the left
holes are fixed, the right pair moved 20 mm and the bore moved 10 mm.
List anything that required manual repair and keep A available for comparison.
```

## P25. AutoCAD handoff: DXF plus PDF review drawing (section 08)

```text
Prepare a review drawing for the supplied plate. Deliver a 1:1 model-space DXF in mm
and a PDF sheet with stated scale, projection convention, revision and units.
Use separate outline, centerline, dimension and note layers. Include a front
view, an aligned edge view, overall sizes, thickness, hole diameters, through
notes and enough location dimensions to define the pattern without duplication.
Flag missing material, tolerances, finish and approval as unresolved.
Reopen the DXF. Measure overall width and both pitches. Inspect the PDF at
print size for clipped arrows, overlaps and unreadable text. Mark FOR REVIEW.
```

## P26. Exploded motor view (section 08)

```text
Use the supplied motor assembly to create an editable exploded view. Match
the actual component names and keep the shaft axis fixed. Separate the end
covers, rotor and housing only where the source geometry supports it.
Keep fasteners grouped with their parent assemblies. Avoid parts crossing
through each other as they move. Flag any uncertain disassembly sequence.

Deliver a clean product animation, a labeled still and a part list linked
to visible components. Leave missing specifications blank. Treat the
animation as an explanation of the assembly, not maintenance instructions.
```

## P27. Planetary gearbox with helical gears (section 08)

```text
Create a conceptual parametric planetary gearbox with 3 equally spaced
planets, a fixed internal ring, a driven sun and a carrier output. Start
with 24 sun teeth, 18 teeth per planet, a normal module of 2 mm, a normal
pressure angle of 20 degrees and a 15 degree helix magnitude. Assume zero
profile shift. Expose those inputs and derive the ring tooth count,
transverse module, reference diameters and carrier pin locations.

Check planet spacing, tooth phasing, helix hands, clearance and interference.
List any checks you cannot perform. Keep gears, carrier and shafts separately
editable. Keep spline details schematic until a standard and fit are supplied.
Show a section, a slow animation with reference dots and an exploded view.
Save the native source, STEP geometry and a tessellated GLB for Three.js.
Identify missing load and bearing data before making engineering claims.
```

## P28. contact-sheet-review skill, SKILL.md (section 09)

```text
---
name: contact-sheet-review
description: Compare a candidate 3D asset with an approved reference before export.
---

Read the project brief and locate the approved and candidate revisions.
If either is missing, identify the missing path and stop the comparison.
Render front, side, rear and hero views with matching cameras, lighting and scale.
Keep the floor and framing identical. Label revisions outside the image area.
Inspect the silhouette, ground contact, left/right details and missing parts.
Write previews/review.md with a view, location and visible symptom for each issue.
Distinguish observations from possible causes. Include the contact sheet path.
Do not modify source during review. If rendering fails, report the failure.
```

## P29. Independent reviewer (section 09)

```text
Review the attached brief and the delivered work. Inspect the result before
reading the builder's notes. For each issue give me the exact angle, frame,
input sequence or dimension that would let me see it myself. Distinguish a
broken requirement from a taste preference. Rank the 3 most useful changes.
If something couldn't be checked, say what evidence is missing. Leave the
source untouched. Tell me which good details the next edit should preserve.
```

## P30. When a new version goes backwards (section 09)

```text
The last version I liked is attached as A. The current version is B.
I like the new [detail], but we lost [specific quality]. Find the smallest
change that explains the regression. Keep the new detail and restore the
old behavior in a separate candidate. Show the comparison under the same
conditions. If the goals conflict, show me the tradeoff before committing.
```

## P31. Bringing in a repository without bringing in a mess (section 09)

```text
Inspect this repository without executing it. Find the skill entry points,
scripts, dependencies, required credentials, network calls and files it can
change. Summarize license terms for code, weights and sample assets separately.
Identify a minimal local test and a way to undo the installation. Flag missing
information. Do not run installers, transmit the project or spend credits.
```
