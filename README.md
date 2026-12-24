# dollkit

**Turn a character sheet into a 3D model you can dress up.**
A skill for [Claude Code](https://code.claude.com/docs/en/overview) plus a set of Blender scripts. [繁體中文說明](README.zh-TW.md)

![Three-view drawing, the model from the same angles, and the drawing with the model's outline](docs/images/person_compare.jpg)

*Top: the drawing. Middle: the model, same camera. Bottom: the drawing with the model's outline in red. Both come from [`example_person.py`](skills/dollkit/scripts/example_person.py), which draws its own sheet.*

You give Claude a turnaround (three, four or eight views). It reads the outlines and lines off the picture in pixels, builds the surfaces in code, puts model and drawing side by side through the same camera, and keeps correcting what does not match.

## How this differs from generative image-to-3D

| | Generative model | dollkit |
|---|---|---|
| What you get | usually one fused mesh | body, head, hair, every garment and prop as separate objects on one skeleton |
| Swap clothes | needs cutting and filling holes | switch parts on and off; the body underneath is complete and clothed |
| Recolour | edit the baked texture | change one colour value per part |
| Fix a detail | generate again, or sculpt | change a number, run again |
| Time | minutes | hours for a full character |
| Quality depends on | the model and luck | your drawing, and how patiently you compare |

If you need a hundred background props by tonight, use a generator. This is for characters you will keep working on.

![The same body in two outfits, waving and holding a brush](docs/images/person_outfits.jpg)
![The same character taken apart: body, hair, tunic, coat, boots, brush](docs/images/person_parts.jpg)
![Once round the example character](docs/images/person_turntable.jpg)

The second example is a small snow sprite. It shows the measuring step, hair sheets and a simulated cape in about a hundred lines:

<img src="docs/images/mascot_compare.jpg" width="420" alt="Snow sprite: drawing, model, overlay">
![Snow sprite, once round](docs/images/mascot_turntable.jpg)
![Snow sprite, taken apart](docs/images/mascot_parts.jpg)

## Install

You need [Claude Code](https://code.claude.com/docs/en/overview) and [Blender](https://www.blender.org/download/) 4.2 or newer.

**As a plugin** (updates with `claude plugin update dollkit@king78122`):

```
claude plugin marketplace add king78122/dollkit
claude plugin install dollkit@king78122
```

**Or copy the folder by hand:** put `skills/dollkit` into `~/.claude/skills/` so that `~/.claude/skills/dollkit/SKILL.md` exists (on Windows: `%USERPROFILE%\.claude\skills\dollkit\SKILL.md`).

Then run the setup once. Claude does this for you when you first use the skill, or do it yourself from `skills/dollkit/scripts`:

```bash
bash setup.sh                                   # macOS, Linux, Git Bash
bash setup.sh --blender /path/to/blender        # if Blender is not found
```
```powershell
powershell -ExecutionPolicy Bypass -File setup.ps1
powershell -ExecutionPolicy Bypass -File setup.ps1 -Blender "path\to\blender.exe"
```

It downloads numpy, scipy, OpenCV, trimesh and embreex from PyPI (about 100 MB, 350 MB unpacked), plus the Zig compiler (another 100 MB, 360 MB unpacked) if your computer has no gcc, clang or cl. Everything goes to `~/.cache/dollkit`; set `DOLLKIT_HOME` to use another place, delete that folder to uninstall. Your Blender and your system Python are left alone.

No Blender? `--use-bpy` (`-UseBpy`) fetches Blender as a Python package instead. That needs exactly the Python version the package was built for (3.13 at the time of writing).

## First run

```bash
bash run.sh example_person.py out/person        # Windows: .\run.ps1 example_person.py out\person
bash run.sh compare.py out/person/Person.blend out/person/work/views.json out/compare.jpg
bash run.sh check.py out/person --layers "Tunic>Body,Coat>Body,Boots>Body,Hair>Head" --poses out/person/work/poses.json
bash run.sh turntable.py out/person/Person.blend out/turn.jpg --preset sweep --style colour,holes
```

`out/person` now holds `Person.blend`, `Person_dressed.glb` (with three motions), `Person_all_parts.fbx`, one GLB per wearable in `parts/`, the textures, and `manifest.json`, which tells your game what goes into which slot and what to hide.

(If PowerShell refuses to run scripts, use `powershell -ExecutionPolicy Bypass -File run.ps1 …`.)

With your own character, attach the sheet and say something like:

> Turn this character sheet into a 3D model. The hat, coat and bag should come off separately. It is for Unity, about 50,000 triangles.

## What is in the box

| Script | What it does |
|---|---|
| `compare.py` | drawing / model / overlay through the same camera |
| `refcheck.py` | do the views of your drawing agree with each other, and what overlap is possible at all |
| `turntable.py` | all round, from above and below, head only, clay, **holes** (inside faces in magenta), linings, one picture per part |
| `check.py` | files, weights and textures are complete; nothing pokes through in any pose |
| `motions.py` | motions join without a hop, nothing flips within one frame, feet do not slide |
| `wrists.py` | how flat a wrist is wrung when only the hand turns, and the repair |
| `flips.py` | arms and legs that turn over within one frame, and the repair |
| `lod.py`, `darkfaces.py` | lighter levels; repair of faces that turn black in an engine |
| `gaps.py` | compares a lighter or trimmed file with the complete one through whole motions: holes, linings that stick out |
| `dollkit/` | the modelling library: curves, sheets, hair, cloth, eyes, sleeves grown out of armholes, painting, rigging, export |

![A wrist before and after wrists.py --fix](docs/images/wrist_repair.jpg)

![Checking the chin from seven sides, painted and as clay](docs/images/person_chin.jpg)

[`references/`](skills/dollkit/references) holds the know-how: symptom, cause, cure. **These notes and the body of `SKILL.md` are in Traditional Chinese**; Claude reads them in any conversation language. Scripts, comments and messages are in English.

## Limits

- **It takes time.** The examples run in a minute because the work is already done. A detailed character of your own takes hours of Claude's work and a corresponding amount of usage.
- **Somebody has to look.** The method is comparing pictures. Claude must be able to view images, and you should look too; the printed numbers only say where.
- **It cannot be better than the sheet.** Views that contradict each other, heavy outlines, tiny faces or a missing side view all show in the result. `refcheck.py` tells you in advance.
- Made for stylised characters. Realistic humans, loose fur and very complicated lace are not what it is good at.
- Two-tone cartoon shading is up to your engine; the model brings textures and an outline.
- Hands in the example are mittens. Fingers can be modelled with the same tools, but there is no ready-made hand.
- The chain bones for hair and cloth need spring bones in your engine, or motions you bake yourself.

**Tested:** Windows 11 with Blender 5.2.2, both PowerShell and Git Bash, including folders with spaces and Chinese names, and the `bpy` 5.3.1 package. **Not tested:** macOS, Linux, older Blender versions, and compiling with gcc, clang or cl (the test computer used Zig). The GLB and FBX files were re-opened in Blender; they were not tried in Unity, Unreal or Godot. Reports are welcome.

## Questions

**Can I use it without Claude Code?** Yes. The scripts are ordinary Python; read the two examples and write your own character file.

**Can I sell what I make?** The models are yours. Make sure you may use the drawing.

**Does it need a graphics card?** No. The test pictures are rendered on the processor.

**The setup says "no working C compiler".** Run it again with an internet connection so that it can fetch `ziglang`, or install gcc or clang.

**The model is black in my engine, or has black splinters.** Run `darkfaces.py`. If whole areas are black, look at `turntable.py --style holes` for faces that point the wrong way.

**A command stops half way on Windows.** Do not pipe it into `Select-Object -First`; that ends the program.

## Changes

See [CHANGELOG.md](CHANGELOG.md).

## Licence

[MIT](LICENSE). Blender and the Python packages are downloaded separately and keep their own licences, see [NOTICE.md](NOTICE.md).
