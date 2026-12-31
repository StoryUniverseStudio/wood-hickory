# Hickory wood

Pale, straight-grained hickory and matching end grain, for Blender and Cycles. Use it for tool handles, ladder rungs, wheel spokes, chairs or anything else that has to take a knock.

This repository has materials only, with no models.

![Hickory on an axe handle](images/preview.jpg)

## Files

| File | Textures |
|---|---|
| `Hickory wood.blend` | 8K, with 4K end grain, for close-ups |
| `Hickory wood - 4K.blend` | 4K |
| `Hickory wood - 1K.blend` | 1K, for backgrounds |

Each has the same two materials, **Hickory** and **Hickory end grain**. Keep the `maps` folder beside the files.

## How to use it

1. Link or append **Hickory** and **Hickory end grain** from one of the files.
2. Give your model a UV map called `UVMap`, scaled so that 1 UV unit is 1 metre, with the grain along U.
3. Put **Hickory** on the long faces and **Hickory end grain** on the cut ends.

[Tool handle](https://github.com/StoryUniverseStudio/tool-handle) is an adjustable handle that already has everything set up.

**Scale:** the long grain repeats every 90 cm along U and 45 cm across, a size chosen by eye. One band across the grain has small knots. Slide the UVs along V to choose which part shows. [Tool handle](https://github.com/StoryUniverseStudio/tool-handle) does that with **Grain position**.

**End grain** is a picture of a whole log end that repeats every 45 cm. The middle of the log is at 0.225, 0.225 in the UV map. Keep each cut end within about 15 cm of it to avoid the bark.

### Optional: wear and dirt

If your model has these point attributes, from 0 to 1, the material responds to them. Without them, it looks clean.

| Attribute | Shows |
|---|---|
| `wear` | A darker, polished look, from hands |
| `cavity` | Dark cracks and dents |
| `grime` | Dirt |
| `stain` | Dark staining where iron touches the wood |
| `rustrun` | Rust marks |

The wood texture isn't labelled as hickory by its maker. Its colour is adjusted here.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and texture sources are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

The 8K wood and 4K end-grain images are unchanged apart from their file names. The smaller sizes were made from them. Colours are adjusted in the materials.

All textures were made by [ambientCG](https://ambientcg.com/) and released under CC0. No credit is required, but they deserve it.

| Used for | Texture | Original | Also listed at | Download used |
|---|---|---|---|---|
| Long grain | Wood 095 | [ambientCG](https://ambientcg.com/a/Wood095) | [CC0 Textures](https://cc0-textures.com/t/cc0t-wood-095) | [8K JPG](https://ambientcg.com/get?file=Wood095_8K-JPG.zip) |
| Cut ends | Tree End 003 | [ambientCG](https://ambientcg.com/a/TreeEnd003) | [CC0 Textures](https://cc0-textures.com/t/cc0t-tree-end-003) | [4K JPG](https://ambientcg.com/get?file=TreeEnd003_4K-JPG.zip) |

See [ambientCG's licence page](https://docs.ambientcg.com/license/) for their terms.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, chose the textures, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.
- **What isn't from this process:** the texture images, which are ambientCG's work, as credited above.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.2:** `asset.json` now lists every material and its settings. The materials are the same
- **1.0.1:** adds tags and a thumbnail to asset.json. The Blender files are the same
- **1.0.0:** first version
