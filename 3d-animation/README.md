# 3D and animation

Tools for generating, modeling, rigging, animating, rendering, and reviewing 3D assets.

Repos and one-line descriptions come from [@everyonebpup](https://x.com/everyonebpup)'s X Article "How to Build Almost Anything with AI: 228 GitHub Repos, Skills & Prompts" (https://x.com/everyonebpup/status/2137120456121409974). Descriptions are kept as the article wrote them.

The reusable modeling skill is [skills/3d-modeling-pipeline/SKILL.md](skills/3d-modeling-pipeline/SKILL.md). Prompts and review skills are in [prompts.md](prompts.md).

## Contents

- [Skill](#skill)
- [Start here for industrial machinery from reference photos](#start-here-for-industrial-machinery-from-reference-photos)
- [Image/text-to-3D generation](#image-text-to-3d)
- [CAD/hard-surface](#cad-hard-surface)
- [Blender and agent bridges](#blender-agent-bridges)
- [Retopo/texturing](#retopo-texturing)
- [Rigging and articulation](#rigging-articulation)
- [Animation and motion](#animation-motion)
- [Rendering and video](#rendering-video)
- [Engines/viewers](#engines-viewers)
- [QA/review](#qa-review)
- [Prompts](prompts.md)
- [Technical reading from the article](#technical-reading-from-the-article)

## Skill

- [3d-modeling-pipeline](skills/3d-modeling-pipeline/SKILL.md) - Agent skill for generating, reviewing, or advising on 3D models, including hard-surface machinery from reference photos, retopo, baking, rigging, and animation.

## Start here for industrial machinery from reference photos

These are the repos the 3D extraction highlighted for generating industrial machinery models from reference photos and animating them. The same repos also appear under their pipeline stage below.

A spinning preview can explain a mechanism. It is not an engineering acceptance test. Stress, CAM, or manufacturing use needs real dimensions and review by an engineer.

- [microsoft/TRELLIS.2](https://github.com/microsoft/TRELLIS.2) - Test a hard surface object and inspect thin components from the rear.
- [Tencent-Hunyuan/Hunyuan3D-2.1](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) - Compare the generated geometry and painted appearance of the same prop.
- [facebookresearch/sam-3d-objects](https://github.com/facebookresearch/sam-3d-objects) - Study object reconstruction from a photograph containing surrounding clutter.
- [wgsxm/PartCrafter](https://github.com/wgsxm/PartCrafter) - Explore part separation when the handle needs to move independently of the body.
- [gokayfem/image-to-sculpt](https://github.com/gokayfem/image-to-sculpt) - Match a sculpt to the camera in a reference and inspect the residual differences.
- [img2threejs/img2threejs](https://github.com/img2threejs/img2threejs) - Rebuild a reference with procedural Three.js shapes you can edit individually.
- [VAST-AI-Research/TripoSR](https://github.com/VAST-AI-Research/TripoSR) - Establish a quick single-image baseline for your asset comparison.
- [VAST-AI-Research/TripoSG](https://github.com/VAST-AI-Research/TripoSG) - Try a second reconstruction method on a prop with a difficult silhouette.
- [Stability-AI/stable-fast-3d](https://github.com/Stability-AI/stable-fast-3d) - Generate a lightweight candidate and inspect the texture seams before accepting it.
- [stepfun-ai/Step1X-3D](https://github.com/stepfun-ai/Step1X-3D) - Test the same object with the input formats supported by this project.
- [TencentARC/Pixal3D](https://github.com/TencentARC/Pixal3D) - Compare small geometric details using a matching clay render and camera.
- [FreeCAD/FreeCAD](https://github.com/FreeCAD/FreeCAD) - Sketch the plate, constrain its dimensions and prepare a review sheet.
- [CadQuery/cadquery](https://github.com/CadQuery/cadquery) - Turn named parameters into solids and regenerate STEP files for each revision.
- [build123d/build123d](https://github.com/build123d/build123d) - Compare a Python modeling approach using the same hole table.
- [neka-nat/freecad-mcp](https://github.com/neka-nat/freecad-mcp) - Connect an agent to FreeCAD and inspect a copy of the plate model.
- [sandraschi/freecad-mcp](https://github.com/sandraschi/freecad-mcp) - Compare headless FreeCAD document generation and export operations.
- [meadiode/cq_gears](https://github.com/meadiode/cq_gears) - Generate gears within a CadQuery workflow after checking the pitch geometry.
- [looooo/freecad.gears](https://github.com/looooo/freecad.gears) - Investigate editable gear features inside FreeCAD and inspect the resulting section.
- [GarryBGoode/py_gearworks](https://github.com/GarryBGoode/py_gearworks) - Compare Python gear geometry against independently calculated reference circles.
- [Pan-Chera/Multi-Agent-CAD](https://github.com/Pan-Chera/Multi-Agent-CAD) - Study constrained text-to-CAD research using a part with known dimensions.
- [blender/blender](https://github.com/blender/blender) - Start here for the scene editor, Python API source and rendering ecosystem.
- [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) - Connect an agent to a live Blender scene. Test by listing objects first.
- [HoldMyBeer-gg/blenderwright](https://github.com/HoldMyBeer-gg/blenderwright) - Explore local Blender operations for modeling, material edits and render captures.
- [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) - Pick a single Blender skill for the blockout and inspect its output.
- [arjun988/blender-skills](https://github.com/arjun988/blender-skills) - Search for a specialist skill when you know exactly which modeling step hurts.
- [digitalkeed/blender-agent-skills](https://github.com/digitalkeed/blender-agent-skills) - Compare separate instructions for modeling, lighting and composition on the same asset.
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) - Try scripted mechanical forms in a compact modeling environment.
- [dimforge/rapier](https://github.com/dimforge/rapier) - Add rigid bodies and joints after the basic controller feels right.
- [remi-kailli/blender-procedural-animation-skill](https://github.com/remi-kailli/blender-procedural-animation-skill) - Describe a procedural Blender sequence with explicit camera and review passes.
- [RodZill4/material-maker](https://github.com/RodZill4/material-maker) - Build reusable procedural surfaces for painted steel, rubber and concrete.
- [gregzaal/Gaffer](https://github.com/gregzaal/Gaffer) - Organize lighting alternatives so you can switch between setups without rebuilding them.
- [Seed3D/MagicArticulate](https://github.com/Seed3D/MagicArticulate) - Investigate articulation when a static mesh needs a movable skeleton.
- [VAST-AI-Research/UniRig](https://github.com/VAST-AI-Research/UniRig) - Test automatic skeletal rigging on a clean mesh with clearly separated limbs.
- [amirmushichge/blender-cinematic-loops](https://github.com/amirmushichge/blender-cinematic-loops) - Study a seamless camera loop and the transition into a wireframe view.
- [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) - Encode numbered images, inspect frame metadata and compare delivery formats.
- [mrdoob/three.js](https://github.com/mrdoob/three.js) - Build the inspection viewer and learn where cameras, lights and loaders belong.
- [google/model-viewer](https://github.com/google/model-viewer) - Embed a rotatable product with minimal interface code for the first review.
- [KhronosGroup/glTF-Sample-Assets](https://github.com/KhronosGroup/glTF-Sample-Assets) - Keep a known-good glTF asset beside the project to isolate loading errors.

Prompts that fit this path: reference direction, generated-asset review against a withheld side view, industrial arm, drawing review, exploded motor, planetary gearbox, contact-sheet review, and independent reviewer. See [prompts.md](prompts.md).

## Image/text-to-3D generation

- [microsoft/TRELLIS.2](https://github.com/microsoft/TRELLIS.2) - Test a hard surface object and inspect thin components from the rear.
- [Tencent-Hunyuan/Hunyuan3D-2.1](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) - Compare the generated geometry and painted appearance of the same prop.
- [facebookresearch/sam-3d-objects](https://github.com/facebookresearch/sam-3d-objects) - Study object reconstruction from a photograph containing surrounding clutter.
- [microsoft/MoGe](https://github.com/microsoft/MoGe) - Estimate visible scene geometry from an image and check against measured scale.
- [VAST-AI-Research/TripoSG](https://github.com/VAST-AI-Research/TripoSG) - Try a second reconstruction method on a prop with a difficult silhouette.
- [Stability-AI/stable-fast-3d](https://github.com/Stability-AI/stable-fast-3d) - Generate a lightweight candidate and inspect the texture seams before accepting it.
- [VAST-AI-Research/TripoSR](https://github.com/VAST-AI-Research/TripoSR) - Establish a quick single-image baseline for your asset comparison.
- [stepfun-ai/Step1X-3D](https://github.com/stepfun-ai/Step1X-3D) - Test the same object with the input formats supported by this project.
- [TencentARC/Pixal3D](https://github.com/TencentARC/Pixal3D) - Compare small geometric details using a matching clay render and camera.
- [wgsxm/PartCrafter](https://github.com/wgsxm/PartCrafter) - Explore part separation when the handle needs to move independently of the body.
- [MrForExample/ComfyUI-3D-Pack](https://github.com/MrForExample/ComfyUI-3D-Pack) - Experiment with 3D operations in a node graph. Save versions of each dependency.
- [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) - Make image preparation repeatable by saving the graph and its input settings.
- [lllyasviel/ControlNet](https://github.com/lllyasviel/ControlNet) - Guide an image study with edges or pose information from an approved sketch.
- [gokayfem/image-to-sculpt](https://github.com/gokayfem/image-to-sculpt) - Match a sculpt to the camera in a reference and inspect the residual differences.
- [lightningpixel/modly](https://github.com/lightningpixel/modly) - Explore local generation after comparing GPU memory requirements with your machine.
- [img2threejs/img2threejs](https://github.com/img2threejs/img2threejs) - Rebuild a reference with procedural Three.js shapes you can edit individually.

## CAD/hard-surface

- [FreeCAD/FreeCAD](https://github.com/FreeCAD/FreeCAD) - Sketch the plate, constrain its dimensions and prepare a review sheet.
- [CadQuery/cadquery](https://github.com/CadQuery/cadquery) - Turn named parameters into solids and regenerate STEP files for each revision.
- [build123d/build123d](https://github.com/build123d/build123d) - Compare a Python modeling approach using the same hole table.
- [openscad/openscad](https://github.com/openscad/openscad) - Try a compact constructive solid geometry description of the mounting plate.
- [tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft) - Explore a Rust parametric CAD workflow and check its interchange options.
- [meadiode/cq_gears](https://github.com/meadiode/cq_gears) - Generate gears within a CadQuery workflow after checking the pitch geometry.
- [GarryBGoode/py_gearworks](https://github.com/GarryBGoode/py_gearworks) - Compare Python gear geometry against independently calculated reference circles.
- [looooo/freecad.gears](https://github.com/looooo/freecad.gears) - Investigate editable gear features inside FreeCAD and inspect the resulting section.
- [gchen19/AnkusDrive](https://github.com/gchen19/AnkusDrive) - Explore a mechanical workbench integrating FreeCAD operations and analysis tasks.
- [sandraschi/freecad-mcp](https://github.com/sandraschi/freecad-mcp) - Compare headless FreeCAD document generation and export operations.
- [neka-nat/freecad-mcp](https://github.com/neka-nat/freecad-mcp) - Connect an agent to FreeCAD and inspect a copy of the plate model.
- [Pan-Chera/Multi-Agent-CAD](https://github.com/Pan-Chera/Multi-Agent-CAD) - Study constrained text-to-CAD research using a part with known dimensions.
- [Dhondtguido/CalculiX](https://github.com/Dhondtguido/CalculiX) - Explore finite element analysis on a documented reference problem before modeling your assembly.
- [ElmerCSC/elmerfem](https://github.com/ElmerCSC/elmerfem) - Compare multiphysics approaches when a competent reviewer has defined the physics.
- [pyvista/pyvista](https://github.com/pyvista/pyvista) - Inspect meshes and plot field data with a fixed scale across revisions.
- [charlatanshost/OpenMill](https://github.com/charlatanshost/OpenMill) - Explore multiaxis CAM concepts using an offline demonstration project.
- [aewallin/opencamlib](https://github.com/aewallin/opencamlib) - Study how tool geometry affects a calculated path on a sample surface.
- [GridSpace/grid-apps](https://github.com/GridSpace/grid-apps) - Explore Kiri:Moto in the GridSpace project and inspect a simulated operation.
- [LinuxCNC/linuxcnc](https://github.com/LinuxCNC/linuxcnc) - Read about CNC control architecture and keep experiments in simulation.
- [winder/Universal-G-Code-Sender](https://github.com/winder/Universal-G-Code-Sender) - Study a sender interface and its job controls without connecting equipment.
- [NAnand-TUD/parablade](https://github.com/NAnand-TUD/parablade) - Explore parametric turbomachinery blade geometry with a documented example.
- [GTSL-UC/T-Blade3](https://github.com/GTSL-UC/T-Blade3) - Compare how a blade section becomes a complete 3D geometry.
- [msaisiddhartha/CIMdes](https://github.com/msaisiddhartha/CIMdes) - Study a centrifugal compressor design workflow and list its required assumptions.
- [OpenOrion/turbodesigner](https://github.com/OpenOrion/turbodesigner) - Follow a turbomachinery design example from inputs toward an editable geometry.
- [su2code/SU2](https://github.com/su2code/SU2) - Explore a documented CFD case and compare residuals with physical quantities.
- [OpenFOAM/OpenFOAM-dev](https://github.com/OpenFOAM/OpenFOAM-dev) - Study mesh preparation and boundary conditions in an existing flow tutorial.
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) - Try scripted mechanical forms in a compact modeling environment.

## Blender and agent bridges

- [blender/blender](https://github.com/blender/blender) - Start here for the scene editor, Python API source and rendering ecosystem.
- [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) - Connect an agent to a live Blender scene. Test by listing objects first.
- [HoldMyBeer-gg/blenderwright](https://github.com/HoldMyBeer-gg/blenderwright) - Explore local Blender operations for modeling, material edits and render captures.
- [PoBruno/mcp-blender-agent](https://github.com/PoBruno/mcp-blender-agent) - Compare how another Blender agent bridge exposes scene operations and handles errors.
- [dcc-mcp/dcc-mcp-blender](https://github.com/dcc-mcp/dcc-mcp-blender) - Explore Blender in a broader digital content creation workflow using MCP.
- [ra100/blender-claude-plugin](https://github.com/ra100/blender-claude-plugin) - Inspect the Claude plugin route if Blender is already part of your setup.
- [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) - Pick a single Blender skill for the blockout and inspect its output.
- [arjun988/blender-skills](https://github.com/arjun988/blender-skills) - Search for a specialist skill when you know exactly which modeling step hurts.
- [digitalkeed/blender-agent-skills](https://github.com/digitalkeed/blender-agent-skills) - Compare separate instructions for modeling, lighting and composition on the same asset.
- [ifBars/blender-agent-studio](https://github.com/ifBars/blender-agent-studio) - Study a Blender studio workflow and adapt its review stages to your own brief.
- [grapeot/gpt_3d_skill](https://github.com/grapeot/gpt_3d_skill) - Try planning a mobile walkthrough after the scene works on desktop.
- [majidmanzarpour/blender-game-skills](https://github.com/majidmanzarpour/blender-game-skills) - Follow the path from concept art toward a rigged game asset.
- [zhuyansen/awesome-3d-skills](https://github.com/zhuyansen/awesome-3d-skills) - Browse 3D skill collections by host application before choosing a bridge.
- [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) - Try reconstructing a familiar room from video. Verify scale against a known distance.
- [princeton-vl/infinigen](https://github.com/princeton-vl/infinigen) - Generate variations in background environments while keeping the playable route fixed.
- [domlysz/BlenderGIS](https://github.com/domlysz/BlenderGIS) - Bring geographical context into Blender for a location study. Check data usage rights.
- [PixarAnimationStudios/OpenUSD](https://github.com/PixarAnimationStudios/OpenUSD) - Explore scene composition and asset interchange when several departments share a world.

## Retopo/texturing

- [RodZill4/material-maker](https://github.com/RodZill4/material-maker) - Build reusable procedural surfaces for painted steel, rubber and concrete.

## Rigging and articulation

- [makehumancommunity/mpfb2](https://github.com/makehumancommunity/mpfb2) - Start a human base in Blender and check proportions before adding a uniform.
- [azakhary/humanoit](https://github.com/azakhary/humanoit) - Explore body shape, facial proportions, garments and hair in a character editor.
- [directed-games/charbaby](https://github.com/directed-games/charbaby) - Try an image-led character workflow and test the resulting model in motion.
- [vibegameengine/mesh-2-hair](https://github.com/vibegameengine/mesh-2-hair) - Explore mesh-derived hair and check how the outline behaves against the collar.
- [kevintngo/handcraft](https://github.com/kevintngo/handcraft) - Study hand poses for picking up the scanner. Inspect thumb contact closely.
- [VAST-AI-Research/UniRig](https://github.com/VAST-AI-Research/UniRig) - Test automatic skeletal rigging on a clean mesh with clearly separated limbs.
- [Arminando/GameRig](https://github.com/Arminando/GameRig) - Build a Blender game rig and inspect the exported deforming bones.
- [Seed3D/Puppeteer](https://github.com/Seed3D/Puppeteer) - Explore an integrated rigging and animation research workflow on a spare asset.
- [Seed3D/MagicArticulate](https://github.com/Seed3D/MagicArticulate) - Investigate articulation when a static mesh needs a movable skeleton.
- [pixiv/three-vrm](https://github.com/pixiv/three-vrm) - Load a compatible VRM avatar into Three.js and verify orientation and expressions.

## Animation and motion

- [freemocap/freemocap](https://github.com/freemocap/freemocap) - Capture your own movement reference and compare its timing with the blocking pass.
- [open-mmlab/mmpose](https://github.com/open-mmlab/mmpose) - Explore pose estimation on a consenting performer's movement study.
- [google-ai-edge/mediapipe](https://github.com/google-ai-edge/mediapipe) - Track landmarks in a test recording and check where occlusion breaks the result.
- [yohanshin/WHAM](https://github.com/yohanshin/WHAM) - Study body motion relative to the world when the recording camera also moves.
- [Tencent-Hunyuan/HY-Motion-1.0](https://github.com/Tencent-Hunyuan/HY-Motion-1.0) - Generate a motion candidate from a short action description and inspect contacts.
- [nv-tlabs/kimodo](https://github.com/nv-tlabs/kimodo) - Explore constrained humanoid movement when a hand must reach a specific place.
- [localai-org/kimodo.cpp](https://github.com/localai-org/kimodo.cpp) - Compare a C++ implementation with the original project for local experiments.
- [GuyTevet/motion-diffusion-model](https://github.com/GuyTevet/motion-diffusion-model) - Study motion diffusion on a small example before adapting a training workflow.
- [EricGuo5513/HumanML3D](https://github.com/EricGuo5513/HumanML3D) - Examine paired motion descriptions and movement data. Check dataset access terms separately.
- [remi-kailli/blender-procedural-animation-skill](https://github.com/remi-kailli/blender-procedural-animation-skill) - Describe a procedural Blender sequence with explicit camera and review passes.
- [EatTheFuture/camera_shakify](https://github.com/EatTheFuture/camera_shakify) - Add handheld movement to a finished shot and compare against a locked camera.
- [dimforge/rapier](https://github.com/dimforge/rapier) - Add rigid bodies and joints after the basic controller feels right.

## Rendering and video

- [gregzaal/Gaffer](https://github.com/gregzaal/Gaffer) - Organize lighting alternatives so you can switch between setups without rebuilding them.
- [Bndrwe/bob](https://github.com/Bndrwe/bob) - Explore a small rendering engine for an isolated product or lighting study.
- [StarKnightt/world-taste](https://github.com/StarKnightt/world-taste) - Collect a consistent set of cues for the mood and architecture of the depot.
- [gkjohnson/three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer) - Compare a path-traced product still with the real-time version of the same camera.
- [pmndrs/postprocessing](https://github.com/pmndrs/postprocessing) - Try a restrained finishing pass and measure the extra frame cost.
- [FarazzShaikh/THREE-CustomShaderMaterial](https://github.com/FarazzShaikh/THREE-CustomShaderMaterial) - Extend an existing material with shader code for a localized surface effect.
- [Alchemist0823/three.quarks](https://github.com/Alchemist0823/three.quarks) - Add a few dust particles in the door beam and check them at phone size.
- [patriciogonzalezvivo/lygia](https://github.com/patriciogonzalezvivo/lygia) - Explore reusable shader functions for gradients, noise and surface studies.
- [amirmushichge/blender-cinematic-loops](https://github.com/amirmushichge/blender-cinematic-loops) - Study a seamless camera loop and the transition into a wireframe view.
- [petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles) - Explore code-driven 3D styles for a short C++ rendering study.
- [theatre-js/theatre](https://github.com/theatre-js/theatre) - Art-direct camera and interface properties on an editable timeline.
- [motion-canvas/motion-canvas](https://github.com/motion-canvas/motion-canvas) - Animate a diagram explaining why the gears turn at different speeds.
- [3b1b/manim](https://github.com/3b1b/manim) - Explain the gear ratio with labeled circles and a moving reference dot.
- [remotion-dev/remotion](https://github.com/remotion-dev/remotion) - Use React compositions for repeatable edits, language variants and aspect ratios.
- [remotion-dev/skills](https://github.com/remotion-dev/skills) - Give the agent Remotion-specific guidance before it creates a composition.
- [wonderunit/storyboarder](https://github.com/wonderunit/storyboarder) - Arrange the 6 trailer shots and test the rhythm before rendering.
- [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) - Encode numbered images, inspect frame metadata and compare delivery formats.
- [Zulko/moviepy](https://github.com/Zulko/moviepy) - Automate short comparison edits and contact sequences in Python.

## Engines/viewers

- [mrdoob/three.js](https://github.com/mrdoob/three.js) - Build the inspection viewer and learn where cameras, lights and loaders belong.
- [google/model-viewer](https://github.com/google/model-viewer) - Embed a rotatable product with minimal interface code for the first review.
- [KhronosGroup/glTF-Sample-Assets](https://github.com/KhronosGroup/glTF-Sample-Assets) - Keep a known-good glTF asset beside the project to isolate loading errors.
- [pmndrs/react-three-fiber](https://github.com/pmndrs/react-three-fiber) - Use React components for scene structure when the surrounding application already uses React.
- [pmndrs/drei](https://github.com/pmndrs/drei) - Pick reusable helpers for controls, staging and other common React Three Fiber tasks.
- [threlte/threlte](https://github.com/threlte/threlte) - Bring the same scene ideas into a Svelte project.
- [Tresjs/tres](https://github.com/Tresjs/tres) - Use Vue components to manage a Three.js scene and its lifecycle.
- [gkjohnson/three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) - Accelerate spatial queries against complex geometry when profiling identifies a bottleneck.
- [Moh4696/open-3d-skills](https://github.com/Moh4696/open-3d-skills) - Look for skills that connect 3D scenes to scrolling, pointer movement and web layouts.
- [godotengine/godot](https://github.com/godotengine/godot) - Build the depot as reusable scenes with a dedicated player controller.
- [BabylonJS/Babylon.js](https://github.com/BabylonJS/Babylon.js) - Explore a browser engine with scene tools for a larger interactive environment.
- [playcanvas/engine](https://github.com/playcanvas/engine) - Try a web game built around entities and reusable components.
- [bevyengine/bevy](https://github.com/bevyengine/bevy) - Explore Rust and an entity component system when game architecture is the lesson.
- [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp) - Connect to an existing Unity project and inspect a disposable scene.
- [ChiR24/Unreal_mcp](https://github.com/ChiR24/Unreal_mcp) - Check which Unreal editor actions the bridge exposes before planning automated changes.
- [satelliteoflove/godot-mcp](https://github.com/satelliteoflove/godot-mcp) - Compare Godot editor operations with runtime inputs and state inspection.
- [Erodenn/godot-mcp-runtime](https://github.com/Erodenn/godot-mcp-runtime) - Explore runtime interaction in Godot and capture a reproducible play sequence.
- [tugcantopaloglu/godot-mcp](https://github.com/tugcantopaloglu/godot-mcp) - Inspect the available Godot tools against your installed editor version.
- [IvanMurzak/GameDev-MCP-Server](https://github.com/IvanMurzak/GameDev-MCP-Server) - Study shared MCP infrastructure across game engines before writing a custom bridge.
- [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) - Find a focused agent skill for your chosen engine or production task.
- [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) - Study role definitions for planning, building and reviewing a small game.

## QA/review

- [achimala/dream-loop](https://github.com/achimala/dream-loop) - Compare a visual critic's notes with your own read of a render.
- [anthropics/skills](https://github.com/anthropics/skills) - Read a few example skills before writing your first review procedure.
- [openai/skills](https://github.com/openai/skills) - Study how Codex skills package a repeatable job with its supporting files.
- [agentsmd/agents.md](https://github.com/agentsmd/agents.md) - Give coding agents a map of the project and its test commands.
- [0xCodez/astra-3d-studio](https://github.com/0xCodez/astra-3d-studio) - Explore a prepared 3D workspace if you'd like to compare folder structures.
- [scenario-labs/skills](https://github.com/scenario-labs/skills) - Explore creative tool integrations and check provider costs before generating media.
- [MengTo/Skills](https://github.com/MengTo/Skills) - Explore design and character workflows and keep the useful stages separate.
- [microsoft/playwright](https://github.com/microsoft/playwright) - Automate browser checks and capture the same game state at several sizes.

## Technical reading from the article

- CadQuery import and export: https://cadquery.readthedocs.io/en/latest/importexport.html
- DXF units: https://ezdxf.readthedocs.io/en/stable/concepts/units.html
- Planetary gear calculations: https://woodgears.ca/gear/planetary.html
- Helical gear geometry: https://drivetrainhub.com/notebooks/gears/geometry/Chapter%203%20-%20Helical%20Gears.html
- Skill packaging: https://developers.openai.com/codex/skills/ and https://code.claude.com/docs/en/skills
