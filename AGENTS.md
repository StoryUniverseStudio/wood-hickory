# Hickory wood: notes for AI agents

Pale, straight-grained hickory and matching end grain, for Blender and Cycles. There are no models here. `README.md` explains it to people. This file covers what you need to use or change it.

## Files

| File | Textures |
|---|---|
| `Hickory wood.blend` | 8K |
| `Hickory wood - 4K.blend` | 4K |
| `Hickory wood - 1K.blend` | 1K |
| `maps/` | The images. Every `.blend` finds them by relative path, so keep the folder beside the files |
| `asset.json` | The version, and where the textures came from. It needs no other repositories. [Format](https://github.com/StoryUniverseStudio/asset-format) |

Material names are the same in all three files, so one can be swapped for another.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Hickory wood.blend", link=True, relative=False) as (src, dst):
    dst.materials = ['Hickory', 'Hickory end grain']
material = dst.materials[0]
```

Link rather than append where you can. The 8K images are large, and linking avoids copies.

## What to rely on

- **UVs:** the material reads a UV map called `UVMap`, where 1 unit is 1 metre. Grain runs along U.
- **The long-grain images are twice as wide as they are tall,** so they cover 0.90 m along U and 0.45 m along V. Keep that ratio if you resize them.
- **Optional point attributes, 0 to 1:** `wear`, `cavity`, `grime`, `stain` and `rustrun`. A model without them looks clean, not broken.
- **`wear` darkens and polishes,** unlike in the other woods, because it stands for hands and not for rubbed corners.
- **End grain** is a picture of a whole log end, with its middle at UV 0.225, 0.225. Keep each cut end within about 0.15 of that point to avoid the bark.
- **It isn't labelled as hickory by its maker.** The colour is adjusted in the material.
- **Small knots sit in one band** of the texture. Shift the UVs along V to avoid it.

## Change it

- There's no build script. Edit the material in Blender, and make the same change in all three files.
- Test on a model with real-world UVs, such as [Tool handle](https://github.com/StoryUniverseStudio/tool-handle), close up and from a few metres away.
- Keep the material names the same, because other scenes link to them by name.
- The 8K images are the maker's originals. Adjust colours in the material, not in the images.

## Rules for changes

- Keep everything CC0. Only add textures or models that are CC0 themselves, and link each one in the readme.
- Say in the readme that AI was used, and name the model.
- Don't put personal details, private project names or folder paths in any file. Blender writes your folder path into every `.blend` it saves, so search the uncompressed file for it before committing.
- Keep each file under 100 MB, which is GitHub's limit.
- Add a line to **Versions** in the readme, change `version` in `asset.json`, and tag the release to match.
- Keep the rest of `asset.json` true. After a rebuild, set each dependency to the version you built with. If you add or remove a texture, change `sources`.
