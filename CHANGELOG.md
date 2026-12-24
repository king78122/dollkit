# Changelog

## 1.0.0

First public version.

- Skill for Claude Code: from a character sheet with three to eight views to a modular 3D character in Blender
- Modelling library: head and eye sockets, hair sheets, simulated cloth, sleeves and legs grown out of the surface they are sewn to, props, painting, UV packing, rigging
- Output: `.blend`, one GLB per wearable, dressed GLB with motions, FBX, textures split into base colour and shading, `manifest.json`
- `compare.py`, `refcheck.py`, `turntable.py`: compare with the drawing, check the drawing itself, look from every side
- `check.py`: complete files, nothing pokes through in any pose
- `motions.py`, `wrists.py`, `flips.py`: motions that join, wrists that keep their shape, arms that do not turn over; the last two also repair
- `lod.py`, `darkfaces.py`, `gaps.py`: lighter levels, black faces, holes that only show in motion
- Setup and start scripts for Windows, macOS and Linux; works with an installed Blender or the `bpy` package
- Two examples: a snow sprite and a little person with two outfits
- Notes on every step (Traditional Chinese)
