# 3D and animation

Tools for generating, modeling, rigging, animating, rendering, and reviewing 3D assets.

Repos and one-line descriptions come from [@everyonebpup](https://x.com/everyonebpup)'s X Article "How to Build Almost Anything with AI: 228 GitHub Repos, Skills & Prompts" (https://x.com/everyonebpup/status/2137120456121409974). Descriptions are kept as the article wrote them.

113 repositories with an OSI-approved license.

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

- [microsoft/TRELLIS.2](https://github.com/microsoft/TRELLIS.2) - Test a hard surface object and inspect thin components from the rear. (MIT)
- [wgsxm/PartCrafter](https://github.com/wgsxm/PartCrafter) - Explore part separation when the handle needs to move independently of the body. (MIT)
- [gokayfem/image-to-sculpt](https://github.com/gokayfem/image-to-sculpt) - Match a sculpt to the camera in a reference and inspect the residual differences. (MIT)
- [img2threejs/img2threejs](https://github.com/img2threejs/img2threejs) - Rebuild a reference with procedural Three.js shapes you can edit individually. (Apache-2.0)
- [VAST-AI-Research/TripoSR](https://github.com/VAST-AI-Research/TripoSR) - Establish a quick single-image baseline for your asset comparison. (MIT)
- [VAST-AI-Research/TripoSG](https://github.com/VAST-AI-Research/TripoSG) - Try a second reconstruction method on a prop with a difficult silhouette. (MIT)
- [stepfun-ai/Step1X-3D](https://github.com/stepfun-ai/Step1X-3D) - Test the same object with the input formats supported by this project. (Apache-2.0)
- [TencentARC/Pixal3D](https://github.com/TencentARC/Pixal3D) - Compare small geometric details using a matching clay render and camera. (MIT)
- [FreeCAD/FreeCAD](https://github.com/FreeCAD/FreeCAD) - Sketch the plate, constrain its dimensions and prepare a review sheet. (LGPL-2.1)
- [CadQuery/cadquery](https://github.com/CadQuery/cadquery) - Turn named parameters into solids and regenerate STEP files for each revision. (Apache-2.0)
- [build123d/build123d](https://github.com/build123d/build123d) - Compare a Python modeling approach using the same hole table. (Apache-2.0)
- [neka-nat/freecad-mcp](https://github.com/neka-nat/freecad-mcp) - Connect an agent to FreeCAD and inspect a copy of the plate model. (MIT)
- [sandraschi/freecad-mcp](https://github.com/sandraschi/freecad-mcp) - Compare headless FreeCAD document generation and export operations. (MIT)
- [meadiode/cq_gears](https://github.com/meadiode/cq_gears) - Generate gears within a CadQuery workflow after checking the pitch geometry. (Apache-2.0)
- [looooo/freecad.gears](https://github.com/looooo/freecad.gears) - Investigate editable gear features inside FreeCAD and inspect the resulting section. (GPL-3.0)
- [GarryBGoode/py_gearworks](https://github.com/GarryBGoode/py_gearworks) - Compare Python gear geometry against independently calculated reference circles. (Apache-2.0)
- [Pan-Chera/Multi-Agent-CAD](https://github.com/Pan-Chera/Multi-Agent-CAD) - Study constrained text-to-CAD research using a part with known dimensions. (MIT)
- [blender/blender](https://github.com/blender/blender) - Start here for the scene editor, Python API source and rendering ecosystem. (GPL)
- [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) - Connect an agent to a live Blender scene. Test by listing objects first. (GPL-3.0)
- [HoldMyBeer-gg/blenderwright](https://github.com/HoldMyBeer-gg/blenderwright) - Explore local Blender operations for modeling, material edits and render captures. (MIT)
- [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) - Pick a single Blender skill for the blockout and inspect its output. (MIT)
- [arjun988/blender-skills](https://github.com/arjun988/blender-skills) - Search for a specialist skill when you know exactly which modeling step hurts. (MIT)
- [digitalkeed/blender-agent-skills](https://github.com/digitalkeed/blender-agent-skills) - Compare separate instructions for modeling, lighting and composition on the same asset. (MIT)
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) - Try scripted mechanical forms in a compact modeling environment. (MIT)
- [dimforge/rapier](https://github.com/dimforge/rapier) - Add rigid bodies and joints after the basic controller feels right. (Apache-2.0)
- [remi-kailli/blender-procedural-animation-skill](https://github.com/remi-kailli/blender-procedural-animation-skill) - Describe a procedural Blender sequence with explicit camera and review passes. (MIT)
- [RodZill4/material-maker](https://github.com/RodZill4/material-maker) - Build reusable procedural surfaces for painted steel, rubber and concrete. (MIT)
- [Seed3D/MagicArticulate](https://github.com/Seed3D/MagicArticulate) - Investigate articulation when a static mesh needs a movable skeleton. (Apache-2.0)
- [VAST-AI-Research/UniRig](https://github.com/VAST-AI-Research/UniRig) - Test automatic skeletal rigging on a clean mesh with clearly separated limbs. (MIT)
- [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) - Encode numbered images, inspect frame metadata and compare delivery formats. (LGPL-2.1-or-later)
- [mrdoob/three.js](https://github.com/mrdoob/three.js) - Build the inspection viewer and learn where cameras, lights and loaders belong. (MIT)
- [google/model-viewer](https://github.com/google/model-viewer) - Embed a rotatable product with minimal interface code for the first review. (Apache-2.0)

Prompts that fit this path: reference direction, generated-asset review against a withheld side view, industrial arm, drawing review, exploded motor, planetary gearbox, contact-sheet review, and independent reviewer. See [prompts.md](prompts.md).

## Image/text-to-3D generation

- [microsoft/TRELLIS.2](https://github.com/microsoft/TRELLIS.2) - Test a hard surface object and inspect thin components from the rear. (MIT)
- [microsoft/MoGe](https://github.com/microsoft/MoGe) - Estimate visible scene geometry from an image and check against measured scale. (MIT)
- [VAST-AI-Research/TripoSG](https://github.com/VAST-AI-Research/TripoSG) - Try a second reconstruction method on a prop with a difficult silhouette. (MIT)
- [VAST-AI-Research/TripoSR](https://github.com/VAST-AI-Research/TripoSR) - Establish a quick single-image baseline for your asset comparison. (MIT)
- [stepfun-ai/Step1X-3D](https://github.com/stepfun-ai/Step1X-3D) - Test the same object with the input formats supported by this project. (Apache-2.0)
- [TencentARC/Pixal3D](https://github.com/TencentARC/Pixal3D) - Compare small geometric details using a matching clay render and camera. (MIT)
- [wgsxm/PartCrafter](https://github.com/wgsxm/PartCrafter) - Explore part separation when the handle needs to move independently of the body. (MIT)
- [MrForExample/ComfyUI-3D-Pack](https://github.com/MrForExample/ComfyUI-3D-Pack) - Experiment with 3D operations in a node graph. Save versions of each dependency. (MIT)
- [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) - Make image preparation repeatable by saving the graph and its input settings. (GPL-3.0)
- [lllyasviel/ControlNet](https://github.com/lllyasviel/ControlNet) - Guide an image study with edges or pose information from an approved sketch. (Apache-2.0)
- [gokayfem/image-to-sculpt](https://github.com/gokayfem/image-to-sculpt) - Match a sculpt to the camera in a reference and inspect the residual differences. (MIT)
- [lightningpixel/modly](https://github.com/lightningpixel/modly) - Explore local generation after comparing GPU memory requirements with your machine. (MIT)
- [img2threejs/img2threejs](https://github.com/img2threejs/img2threejs) - Rebuild a reference with procedural Three.js shapes you can edit individually. (Apache-2.0)

## CAD/hard-surface

- [FreeCAD/FreeCAD](https://github.com/FreeCAD/FreeCAD) - Sketch the plate, constrain its dimensions and prepare a review sheet. (LGPL-2.1)
- [CadQuery/cadquery](https://github.com/CadQuery/cadquery) - Turn named parameters into solids and regenerate STEP files for each revision. (Apache-2.0)
- [build123d/build123d](https://github.com/build123d/build123d) - Compare a Python modeling approach using the same hole table. (Apache-2.0)
- [openscad/openscad](https://github.com/openscad/openscad) - Try a compact constructive solid geometry description of the mounting plate. (GPL-2.0)
- [tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft) - Explore a Rust parametric CAD workflow and check its interchange options. (Apache-2.0)
- [meadiode/cq_gears](https://github.com/meadiode/cq_gears) - Generate gears within a CadQuery workflow after checking the pitch geometry. (Apache-2.0)
- [GarryBGoode/py_gearworks](https://github.com/GarryBGoode/py_gearworks) - Compare Python gear geometry against independently calculated reference circles. (Apache-2.0)
- [looooo/freecad.gears](https://github.com/looooo/freecad.gears) - Investigate editable gear features inside FreeCAD and inspect the resulting section. (GPL-3.0)
- [gchen19/AnkusDrive](https://github.com/gchen19/AnkusDrive) - Explore a mechanical workbench integrating FreeCAD operations and analysis tasks. (Apache-2.0)
- [sandraschi/freecad-mcp](https://github.com/sandraschi/freecad-mcp) - Compare headless FreeCAD document generation and export operations. (MIT)
- [neka-nat/freecad-mcp](https://github.com/neka-nat/freecad-mcp) - Connect an agent to FreeCAD and inspect a copy of the plate model. (MIT)
- [Pan-Chera/Multi-Agent-CAD](https://github.com/Pan-Chera/Multi-Agent-CAD) - Study constrained text-to-CAD research using a part with known dimensions. (MIT)
- [Dhondtguido/CalculiX](https://github.com/Dhondtguido/CalculiX) - Explore finite element analysis on a documented reference problem before modeling your assembly. (GPL-2.0)
- [ElmerCSC/elmerfem](https://github.com/ElmerCSC/elmerfem) - Compare multiphysics approaches when a competent reviewer has defined the physics. (GPL-2.0)
- [pyvista/pyvista](https://github.com/pyvista/pyvista) - Inspect meshes and plot field data with a fixed scale across revisions. (MIT)
- [charlatanshost/OpenMill](https://github.com/charlatanshost/OpenMill) - Explore multiaxis CAM concepts using an offline demonstration project. (MIT OR Apache-2.0)
- [aewallin/opencamlib](https://github.com/aewallin/opencamlib) - Study how tool geometry affects a calculated path on a sample surface. (LGPL-2.1)
- [GridSpace/grid-apps](https://github.com/GridSpace/grid-apps) - Explore Kiri:Moto in the GridSpace project and inspect a simulated operation. (MIT)
- [LinuxCNC/linuxcnc](https://github.com/LinuxCNC/linuxcnc) - Read about CNC control architecture and keep experiments in simulation. (GPL-2.0)
- [winder/Universal-G-Code-Sender](https://github.com/winder/Universal-G-Code-Sender) - Study a sender interface and its job controls without connecting equipment. (GPL-3.0)
- [NAnand-TUD/parablade](https://github.com/NAnand-TUD/parablade) - Explore parametric turbomachinery blade geometry with a documented example. (GPL-3.0)
- [GTSL-UC/T-Blade3](https://github.com/GTSL-UC/T-Blade3) - Compare how a blade section becomes a complete 3D geometry. (GPL-2.0-or-later)
- [msaisiddhartha/CIMdes](https://github.com/msaisiddhartha/CIMdes) - Study a centrifugal compressor design workflow and list its required assumptions. (GPL-2.0-or-later)
- [OpenOrion/turbodesigner](https://github.com/OpenOrion/turbodesigner) - Follow a turbomachinery design example from inputs toward an editable geometry. (MIT)
- [su2code/SU2](https://github.com/su2code/SU2) - Explore a documented CFD case and compare residuals with physical quantities. (LGPL-2.1)
- [OpenFOAM/OpenFOAM-dev](https://github.com/OpenFOAM/OpenFOAM-dev) - Study mesh preparation and boundary conditions in an existing flow tutorial. (GPL-3.0-or-later)
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) - Try scripted mechanical forms in a compact modeling environment. (MIT)

## Blender and agent bridges

- [blender/blender](https://github.com/blender/blender) - Start here for the scene editor, Python API source and rendering ecosystem. (GPL)
- [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) - Connect an agent to a live Blender scene. Test by listing objects first. (GPL-3.0)
- [HoldMyBeer-gg/blenderwright](https://github.com/HoldMyBeer-gg/blenderwright) - Explore local Blender operations for modeling, material edits and render captures. (MIT)
- [PoBruno/mcp-blender-agent](https://github.com/PoBruno/mcp-blender-agent) - Compare how another Blender agent bridge exposes scene operations and handles errors. (MIT)
- [dcc-mcp/dcc-mcp-blender](https://github.com/dcc-mcp/dcc-mcp-blender) - Explore Blender in a broader digital content creation workflow using MCP. (MIT)
- [ra100/blender-claude-plugin](https://github.com/ra100/blender-claude-plugin) - Inspect the Claude plugin route if Blender is already part of your setup. (MIT)
- [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) - Pick a single Blender skill for the blockout and inspect its output. (MIT)
- [arjun988/blender-skills](https://github.com/arjun988/blender-skills) - Search for a specialist skill when you know exactly which modeling step hurts. (MIT)
- [digitalkeed/blender-agent-skills](https://github.com/digitalkeed/blender-agent-skills) - Compare separate instructions for modeling, lighting and composition on the same asset. (MIT)
- [ifBars/blender-agent-studio](https://github.com/ifBars/blender-agent-studio) - Study a Blender studio workflow and adapt its review stages to your own brief. (MIT)
- [majidmanzarpour/blender-game-skills](https://github.com/majidmanzarpour/blender-game-skills) - Follow the path from concept art toward a rigged game asset. (MIT)
- [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) - Try reconstructing a familiar room from video. Verify scale against a known distance. (MIT)
- [princeton-vl/infinigen](https://github.com/princeton-vl/infinigen) - Generate variations in background environments while keeping the playable route fixed. (BSD-3-Clause)
- [domlysz/BlenderGIS](https://github.com/domlysz/BlenderGIS) - Bring geographical context into Blender for a location study. Check data usage rights. (GPL-3.0)

## Retopo/texturing

- [RodZill4/material-maker](https://github.com/RodZill4/material-maker) - Build reusable procedural surfaces for painted steel, rubber and concrete. (MIT)

## Rigging and articulation

- [makehumancommunity/mpfb2](https://github.com/makehumancommunity/mpfb2) - Start a human base in Blender and check proportions before adding a uniform. (GPL-3.0-or-later)
- [azakhary/humanoit](https://github.com/azakhary/humanoit) - Explore body shape, facial proportions, garments and hair in a character editor. (MIT)
- [directed-games/charbaby](https://github.com/directed-games/charbaby) - Try an image-led character workflow and test the resulting model in motion. (MIT)
- [vibegameengine/mesh-2-hair](https://github.com/vibegameengine/mesh-2-hair) - Explore mesh-derived hair and check how the outline behaves against the collar. (MIT)
- [kevintngo/handcraft](https://github.com/kevintngo/handcraft) - Study hand poses for picking up the scanner. Inspect thumb contact closely. (MIT)
- [VAST-AI-Research/UniRig](https://github.com/VAST-AI-Research/UniRig) - Test automatic skeletal rigging on a clean mesh with clearly separated limbs. (MIT)
- [Arminando/GameRig](https://github.com/Arminando/GameRig) - Build a Blender game rig and inspect the exported deforming bones. (GPL-2.0)
- [Seed3D/Puppeteer](https://github.com/Seed3D/Puppeteer) - Explore an integrated rigging and animation research workflow on a spare asset. (Apache-2.0)
- [Seed3D/MagicArticulate](https://github.com/Seed3D/MagicArticulate) - Investigate articulation when a static mesh needs a movable skeleton. (Apache-2.0)
- [pixiv/three-vrm](https://github.com/pixiv/three-vrm) - Load a compatible VRM avatar into Three.js and verify orientation and expressions. (MIT)

## Animation and motion

- [freemocap/freemocap](https://github.com/freemocap/freemocap) - Capture your own movement reference and compare its timing with the blocking pass. (AGPL-3.0)
- [open-mmlab/mmpose](https://github.com/open-mmlab/mmpose) - Explore pose estimation on a consenting performer's movement study. (Apache-2.0)
- [google-ai-edge/mediapipe](https://github.com/google-ai-edge/mediapipe) - Track landmarks in a test recording and check where occlusion breaks the result. (Apache-2.0)
- [yohanshin/WHAM](https://github.com/yohanshin/WHAM) - Study body motion relative to the world when the recording camera also moves. (MIT)
- [nv-tlabs/kimodo](https://github.com/nv-tlabs/kimodo) - Explore constrained humanoid movement when a hand must reach a specific place. (Apache-2.0)
- [localai-org/kimodo.cpp](https://github.com/localai-org/kimodo.cpp) - Compare a C++ implementation with the original project for local experiments. (Apache-2.0)
- [GuyTevet/motion-diffusion-model](https://github.com/GuyTevet/motion-diffusion-model) - Study motion diffusion on a small example before adapting a training workflow. (MIT)
- [EricGuo5513/HumanML3D](https://github.com/EricGuo5513/HumanML3D) - Examine paired motion descriptions and movement data. Check dataset access terms separately. (MIT)
- [remi-kailli/blender-procedural-animation-skill](https://github.com/remi-kailli/blender-procedural-animation-skill) - Describe a procedural Blender sequence with explicit camera and review passes. (MIT)
- [EatTheFuture/camera_shakify](https://github.com/EatTheFuture/camera_shakify) - Add handheld movement to a finished shot and compare against a locked camera. (GPL-3.0-or-later)
- [dimforge/rapier](https://github.com/dimforge/rapier) - Add rigid bodies and joints after the basic controller feels right. (Apache-2.0)

## Rendering and video

- [Bndrwe/bob](https://github.com/Bndrwe/bob) - Explore a small rendering engine for an isolated product or lighting study. (MIT)
- [StarKnightt/world-taste](https://github.com/StarKnightt/world-taste) - Collect a consistent set of cues for the mood and architecture of the depot. (MIT)
- [gkjohnson/three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer) - Compare a path-traced product still with the real-time version of the same camera. (MIT)
- [pmndrs/postprocessing](https://github.com/pmndrs/postprocessing) - Try a restrained finishing pass and measure the extra frame cost. (Zlib)
- [FarazzShaikh/THREE-CustomShaderMaterial](https://github.com/FarazzShaikh/THREE-CustomShaderMaterial) - Extend an existing material with shader code for a localized surface effect. (MIT)
- [Alchemist0823/three.quarks](https://github.com/Alchemist0823/three.quarks) - Add a few dust particles in the door beam and check them at phone size. (MIT)
- [petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles) - Explore code-driven 3D styles for a short C++ rendering study. (MIT)
- [theatre-js/theatre](https://github.com/theatre-js/theatre) - Art-direct camera and interface properties on an editable timeline. (Apache-2.0)
- [motion-canvas/motion-canvas](https://github.com/motion-canvas/motion-canvas) - Animate a diagram explaining why the gears turn at different speeds. (MIT)
- [3b1b/manim](https://github.com/3b1b/manim) - Explain the gear ratio with labeled circles and a moving reference dot. (MIT)
- [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) - Encode numbered images, inspect frame metadata and compare delivery formats. (LGPL-2.1-or-later)
- [Zulko/moviepy](https://github.com/Zulko/moviepy) - Automate short comparison edits and contact sequences in Python. (MIT)

## Engines/viewers

- [mrdoob/three.js](https://github.com/mrdoob/three.js) - Build the inspection viewer and learn where cameras, lights and loaders belong. (MIT)
- [google/model-viewer](https://github.com/google/model-viewer) - Embed a rotatable product with minimal interface code for the first review. (Apache-2.0)
- [pmndrs/react-three-fiber](https://github.com/pmndrs/react-three-fiber) - Use React components for scene structure when the surrounding application already uses React. (MIT)
- [pmndrs/drei](https://github.com/pmndrs/drei) - Pick reusable helpers for controls, staging and other common React Three Fiber tasks. (MIT)
- [threlte/threlte](https://github.com/threlte/threlte) - Bring the same scene ideas into a Svelte project. (MIT)
- [Tresjs/tres](https://github.com/Tresjs/tres) - Use Vue components to manage a Three.js scene and its lifecycle. (MIT)
- [gkjohnson/three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) - Accelerate spatial queries against complex geometry when profiling identifies a bottleneck. (MIT)
- [Moh4696/open-3d-skills](https://github.com/Moh4696/open-3d-skills) - Look for skills that connect 3D scenes to scrolling, pointer movement and web layouts. (MIT)
- [godotengine/godot](https://github.com/godotengine/godot) - Build the depot as reusable scenes with a dedicated player controller. (MIT)
- [BabylonJS/Babylon.js](https://github.com/BabylonJS/Babylon.js) - Explore a browser engine with scene tools for a larger interactive environment. (Apache-2.0)
- [playcanvas/engine](https://github.com/playcanvas/engine) - Try a web game built around entities and reusable components. (MIT)
- [bevyengine/bevy](https://github.com/bevyengine/bevy) - Explore Rust and an entity component system when game architecture is the lesson. (Apache-2.0)
- [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp) - Connect to an existing Unity project and inspect a disposable scene. (MIT)
- [ChiR24/Unreal_mcp](https://github.com/ChiR24/Unreal_mcp) - Check which Unreal editor actions the bridge exposes before planning automated changes. (MIT)
- [satelliteoflove/godot-mcp](https://github.com/satelliteoflove/godot-mcp) - Compare Godot editor operations with runtime inputs and state inspection. (MIT)
- [Erodenn/godot-mcp-runtime](https://github.com/Erodenn/godot-mcp-runtime) - Explore runtime interaction in Godot and capture a reproducible play sequence. (MIT)
- [tugcantopaloglu/godot-mcp](https://github.com/tugcantopaloglu/godot-mcp) - Inspect the available Godot tools against your installed editor version. (MIT)
- [IvanMurzak/GameDev-MCP-Server](https://github.com/IvanMurzak/GameDev-MCP-Server) - Study shared MCP infrastructure across game engines before writing a custom bridge. (Apache-2.0)
- [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) - Find a focused agent skill for your chosen engine or production task. (Apache-2.0)
- [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) - Study role definitions for planning, building and reviewing a small game. (MIT)

## QA/review

- [achimala/dream-loop](https://github.com/achimala/dream-loop) - Compare a visual critic's notes with your own read of a render. (MIT)
- [agentsmd/agents.md](https://github.com/agentsmd/agents.md) - Give coding agents a map of the project and its test commands. (MIT)
- [scenario-labs/skills](https://github.com/scenario-labs/skills) - Explore creative tool integrations and check provider costs before generating media. (MIT)
- [MengTo/Skills](https://github.com/MengTo/Skills) - Explore design and character workflows and keep the useful stages separate. (MIT)
- [microsoft/playwright](https://github.com/microsoft/playwright) - Automate browser checks and capture the same game state at several sizes. (Apache-2.0)

## Technical reading from the article

- CadQuery import and export: https://cadquery.readthedocs.io/en/latest/importexport.html
- DXF units: https://ezdxf.readthedocs.io/en/stable/concepts/units.html
- Planetary gear calculations: https://woodgears.ca/gear/planetary.html
- Helical gear geometry: https://drivetrainhub.com/notebooks/gears/geometry/Chapter%203%20-%20Helical%20Gears.html
- Skill packaging: https://developers.openai.com/codex/skills/ and https://code.claude.com/docs/en/skills
