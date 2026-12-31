# Human head: notes for AI agents

An adjustable person for Blender, from birth to 100, with a detailed head and a full body. Age, height, build, ancestry, face and expression can all be changed. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Human head.json` | The recipe: every setting, part and position. **This is the master** |
| `Human head.blend` | The adjustable assembly, built from the recipe. Don't edit it by hand |
| `asset.json` | The version, every setting with its limits, and what it needs |

## What to rely on

- **Origin:** the **Human head** empty is on the floor between the feet. The front faces -Y.
- **Pieces:** `Human head, <part>`, such as `Human head, body`, `Human head, left eye` and `Human head, hair`.
- **For clothes and rigs,** set Fitting mesh to 1 and read `Human head, fitting mesh`. While it is 0, Blender does not evaluate it. Its layout is in the `human-body` repository, in `specification/hm08-fit-1.json`.
- **Height 0** means the average for the sex, with no loss of height with age. Any other value is kept between 1.45 and 2 m.
- **Under 18,** Height is still the adult height, and a child gets the share for their age. The milk teeth piece shows below 11.5. The body is plain, and the bust settings do nothing. Keep it that way.
- **Left and right** are the person's own.
- **Ready-made versions** can only turn their eyes. `Human head, left eye` and `Human head, right eye` have a `motion` property with the limits, and the lids don't follow. Every other expression is listed in `motion_lost`, and needs the adjustable file.
- **Hair:** `Human head, hair` is the short style, `Human head, loose hair` is styles 1 to 8, and `Human head, tied hair` is 9 to 12. Hairstyle shows one and hides the others, so check all three when you look for hair.
- **Several people** can share one file. Link the collection more than once and make each a library override. Each keeps its own settings.

## Known traps

- **Detail numbers:** the empty uses 1, 2 and 3, but the parts' own menus count from 2. So the recipe has `=detail+1`.
- **Hero is slow,** at about a second for each change with Bust only, and about three for the whole body. Work in Standard.
- **Eye positions** are read from properties on the Human body object. If that mesh changes, compile again.
- **On a Mac,** turn off MetalRT in the Cycles settings for close-ups. It can draw dots at the tips of hairs.

## Change it

Edit `Human head.json`, then follow the shared guide. Check a blink, a smile, a frown, raised brows, an open jaw and the sounds in the readme, at ages 0, 1, 2, 8, 18 and 100, for both sexes, with lean and heavy builds and each ancestry. Check every Hairstyle too.
