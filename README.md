# Awesome Builder Tools

A hand-picked list of open-source tools, repos, skills and prompts for building with AI, from 3D and animation to agents and dev tools. Curated by @TsienEe.

The main category lists keep a repository only when its license is OSI-approved. Each kept repo shows that license. Tools with a published license that is not OSI-approved are listed separately, with their terms, in [Open weights / source-available](source-available/).

## Contents

- [3D and animation](3d-animation/) - generation, CAD, Blender, rigging, animation, viewers, and review (113)
- [Coding agents and skills](coding-agents/) - coding workstations, plugins, and skill examples (7)
- [Games](games/) - engines, playtests, and 2D game tools (11)
- [Illustration and 2D animation](illustration-2d/) - storyboards, drawing, and 2D animation (11)
- [Design and UI](design-ui/) - product design, components, and browser review (5)
- [Motion graphics](motion-graphics/) - compositing, motion design, and delivery (11)
- [Sound and voice](sound-voice/) - sound effects, audio, and voice (6)
- [Electronics](electronics/) - circuits, simulation, and hardware layout (12)
- [Agents and long-running projects](agents/) - agent SDKs, orchestration, and review (18)
- [Open weights / source-available](source-available/) - published licenses that are not OSI-approved, listed with their terms (16)

194 repositories in the OSI open-source lists, and 16 in the source-available list.

Each category is a folder with its own `README.md`. Some folders also have `prompts.md`. The 3D modeling skill lives at [3d-animation/skills/3d-modeling-pipeline/SKILL.md](3d-animation/skills/3d-modeling-pipeline/SKILL.md).

## Sources

Most repos, one-line descriptions, and quoted prompts come from [@everyonebpup](https://x.com/everyonebpup)'s X Article [How to Build Almost Anything with AI: 228 GitHub Repos, Skills & Prompts](https://x.com/everyonebpup/status/2137120456121409974). Descriptions are kept as the article wrote them. Repositories with no license, or with a proprietary license, are not listed. The 3D modeling skill is general pipeline guidance for generating, reviewing, and advising on 3D models.

## Adding a category

1. Create a folder named in lowercase with hyphens, for example `robotics/`.
2. Add `robotics/README.md` with a short title, a one-line description, and the list of tools.
3. Add a matching line to the Contents list above.
4. If the category has reusable prompts or skills, put them in `prompts.md` or `skills/<skill-name>/SKILL.md`.

Keep one folder per category. Do not invent repos, links, or descriptions. Add a repository to a main category list only if its license is OSI-approved. If it has a published license that is not OSI-approved, add it to `source-available/` with the license name and the main restriction.

## Contributing

- Add a tool only if you have used it or checked that the repo exists.
- Keep a repository in a main category list only if its license is OSI-approved, such as MIT, Apache-2.0, BSD, GPL, LGPL, AGPL, MPL-2.0, ISC, Zlib, Unlicense, or EPL.
- If a strong tool has a published license that is not OSI-approved, list it in `source-available/` with the license name and the main restriction from the license text.
- Keep the one-line description factual. Say what the tool is for.
- Put 3D and animation tools in `3d-animation/`, grouped by pipeline stage when that helps.
- Open a pull request with the folder, the new entry, and the source of the description.
