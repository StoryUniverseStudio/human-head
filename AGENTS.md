# Human head: notes for AI agents

An adjustable adult head on a full body for Blender. Its age, proportions, expression and every part can be changed. `README.md` explains it to people.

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
- **Left and right** are the person's own.
- **Several people** can share one file. Link the collection more than once and make each a library override. Each keeps its own settings.

## Known traps

- **Detail numbers:** the empty uses 1, 2 and 3, but the parts' own menus count from 2. So the recipe has `=detail+1`.
- **Hero is slow,** at about a second for each change. Work in Standard.
- **Eye positions** are read from properties on the Human body object. If that mesh changes, compile again.
- **On a Mac,** turn off MetalRT in the Cycles settings for close-ups. It can draw dots at the tips of hairs.

## Change it

Edit `Human head.json`, then follow the shared guide. Check a blink, a smile, a frown, raised brows, an open jaw and the sounds in the readme, at ages 25 and 90, for both sexes.
