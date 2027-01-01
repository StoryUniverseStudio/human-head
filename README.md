# Human head

An adjustable person for Blender, from birth to 100, with a detailed head and a full body. Age, height, build, ancestry, face and expression can all be changed.

![Three invented people with different faces, skin and hair](images/preview.jpg)

- **164 settings:** age from birth to 100, height, build, ancestry, face shape, skin, eyes, hair, expressions and speech
- **Everything is a separate part** that can be changed or replaced: body, eyes, brows, lashes, teeth, tongue and hair
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

The parts and materials come from other repositories, so those folders have to sit beside this one. This gets everything, at the right versions:

```
git clone https://github.com/StoryUniverseStudio/asset-format
git clone https://github.com/StoryUniverseStudio/human-head
python3 asset-format/asset_tool.py fetch human-head
```

Then link or append the **Human head** collection from `Human head.blend`. It has no scripts inside. Select the **Human head** empty and change its custom properties. It's at floor level, under the body.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested.

## Expressions

![Blinking, looking aside, and smiling with the lips closed and open](images/expressions.jpg)

![Raised brows, a frown, worry and an open jaw](images/brows.jpg)

They can be mixed, and each side of the face has its own smile and brow.

## Age

![Two people at 2, 4, 7, 12, 16 and 30](images/growing-up.jpg)

![The same two faces at 2, 4, 7, 12, 16 and 30](images/growing-faces.jpg)

![Two people at birth, 3 months, 6 months, 1 year and 2 years](images/first-years.jpg)

![The same two faces at birth, 3 months, 6 months, 1 year and 2 years](images/first-faces.jpg)

Age is in years, so 0.5 is six months. One person keeps their own face, build and ancestry as they grow. A newborn has fine, thin hair and bare gums, and the first milk teeth come in from about seven months. Later, milk teeth fall out and adult teeth come in. Under 18 the body is plain, with no anatomical detail.

![The same face at 30 and at 75](images/age.jpg)

![The same woman at 18, 40, 65 and 95](images/ageing.jpg)

If you set a Height, people also get shorter with age.

## Hairstyles

![Short, afro, tight coils, ringlets, waves, a bob, long and straight, and shorter grey waves](images/hairstyles.jpg)

![Locs, box braids, a ponytail, a bun, one braid, two braids, a bun on top, and a low ponytail](images/hairstyles-2.jpg)

Hairstyle is 0 for Short, 1 for Afro, 2 for Tight coils, 3 for Ringlets, 4 for Waves, 5 for Bob, 6 for Long and straight, 7 for Locs, 8 for Box braids, 9 for Ponytail, 10 for Bun, 11 for Braid, and 12 for Two braids. Every style works at every age, and with any hair colour.

- **Short** uses Length on top, Length at the sides, Comb direction, Hair clumping and Messy hair.
- **Untied styles** use Loose hair length, Parting, Swept back, Curl size and Frizz. Tucked left, Tucked right and Behind the shoulders keep long hair off the face.
- **Tied styles** use Tie height, Loose hair length for what comes after the tie, and Frizz for how messy it is. Parting moves the line between two braids.

Loose hair rests on the shoulders. To rest it on clothes too, choose them under Clothes in the modifier of the loose hair or tied hair piece.

## Build and height

The grey bodysuit is only for the pictures. It isn't included.

![A woman and a man, each with four builds](images/builds.jpg)

![One woman at 1.45, 1.70 and 2 metres](images/height.jpg)

Height is the adult height in metres, from 1.45 to 2. Children get the right share of it for their age. At 0 it's the average for the sex. Body fat also fills out the face, unless you turn down Build in the face.

## Ancestry

![A woman and a man with an even mix, then African, Asian and European shapes](images/ancestry.jpg)

The three settings are shares, so they can be mixed. They change shape only. Skin, hair and eye colours are separate.

## Detail levels

![Hero, Standard and Background versions](images/detail-levels.jpg)

Detail is 1 for Hero, 2 for Standard and 3 for Background. Start with Standard, which is much faster to work with. Background is for distant figures.

![Close-up of the hair, brows and eyes](images/close-up.jpg)

## Speech

![The mouth saying m, f, th, l, sh, oo, ee and ah](images/speech.jpg)

From the top left: m, f, th, l, sh, oo, ee, ah. These values are good starting points. Everything not listed is 0. Real speech runs together, so use less of each shape in fast speech and start each one a little before its sound.

| Sound | Settings |
|---|---|
| m, b, p | Press lips 1 |
| f, v | Lower lip in 1 |
| th | Jaw open 0.15, Lips apart 0.3, Tongue out 1 |
| t, d, n | Jaw open 0.08, Lips apart 0.4, Tongue up 1 |
| l | Jaw open 0.2, Lips apart 0.3, Tongue up 1 |
| s, z | Lips apart 0.5, Wide lips 0.4 |
| sh, ch, j | Funnel 0.9 |
| k, g, ng, h | Jaw open 0.15, Lips apart 0.3 |
| r | Pucker 0.35, Funnel 0.35, Jaw open 0.08 |
| oo, w | Pucker 1 |
| oh | Pucker 0.55, Jaw open 0.3 |
| ah | Jaw open 0.5, Lips apart 0.2 |
| eh | Jaw open 0.25, Wide lips 0.4, Lips apart 0.3 |
| ee, y | Wide lips 0.9, Lips apart 0.5, Jaw open 0.05 |

They mix with smiles, frowns and raised brows.

## Settings

| Group | Settings |
|---|---|
| General | Detail, Bust only, Fitting mesh |
| Person | Sex, Age, Height |
| Build | Body fat, Muscle, Build in the face, Proportions |
| Ancestry | African, Asian, European, Ancestry in the face |
| Torso | Shoulder width, Chest, Underbust, Waist, Belly, Hips, Bottom, Torso length |
| Bust | Bust size, Bust firmness, Bust height |
| Limbs | Arm length, Leg length, Upper arm, Forearm, Thigh, Calf, Hand size, Foot size |
| Expression | Blink left, Blink right, Look left, Look up, Eyes together, Smile left, Smile right, Lips apart, Jaw open, Brow up left, Brow up right, Frown, Worry |
| Speech | Pucker, Funnel, Wide lips, Press lips, Lower lip in, Tongue up, Tongue out |
| Skin | Tone, Warmth, Redness, Shine, Pores, Blemishes, Skin pattern, Wrinkles, Lip creases |
| Eyes | Eye spacing, Eye diameter, Pupil, Eye tone, Eye green, Veins, Eye width, Eye opening, Outer corner, Inner corner, Lid fold height, Lid fold depth, Lid fold angle, Inner fold, Eye bags |
| Hair | Hair tone, Hair redness, Grey hair, Hairstyle, Hair amount, Length on top, Length at the sides, Hair volume, Comb direction, Hairline, Temples hair, Hair clumping, Messy hair, Loose hair length, Parting, Swept back, Tucked left, Tucked right, Behind the shoulders, Curl size, Frizz, Tie height |
| Brows and lashes | Brow hairs, Brow thickness, Brow arch, Lash length |
| Teeth | Whiteness, Crooked teeth |
| Head | Head width, Head height, Head depth, Fullness, Oval, Round, Square, Rectangular, Triangular, Inverted triangular, Diamond |
| Forehead and brows | Forehead height, Forehead slope, Temples, Brow height, Brow angle, Brow ridge |
| Nose | Nose length, Nose width, Nose depth, Bridge width, Middle width, Bridge height, Nose hump, Nose curve, Tip width, Tip height, Nose base, Nostril width, Nostril flare, Nostril angle |
| Cheeks | Cheekbones, Cheek fullness, Inner cheeks, Cheek height, Laugh lines |
| Mouth | Mouth width, Mouth height, Mouth forward, Mouth corners, Upper lip fullness, Lower lip fullness, Upper lip height, Lower lip height, Cupid's bow, Philtrum |
| Chin and jaw | Chin height, Chin width, Chin forward, Chin cleft, Jaw width, Jaw length, Underbite |
| Ears and neck | Ear size, Ears out, Ear lobes, Neck width, Neck depth |
| Unevenness | Uneven brows, Uneven cheeks, Uneven jaw, Uneven mouth, Uneven nose |

Most face and body settings run from -1 to 1, and 0 is average. Left and right are the person's own. The limits and starting values are in [asset.json](asset.json).

## What it's made from

- [Eye materials](https://github.com/StoryUniverseStudio/eye-materials)
- [Eyebrow](https://github.com/StoryUniverseStudio/eyebrow)
- [Eyelash](https://github.com/StoryUniverseStudio/eyelash)
- [Face detail](https://github.com/StoryUniverseStudio/face-detail)
- [Hair](https://github.com/StoryUniverseStudio/hair)
- [Human body](https://github.com/StoryUniverseStudio/human-body)
- [Human eye](https://github.com/StoryUniverseStudio/human-eye)
- [Loose hair](https://github.com/StoryUniverseStudio/loose-hair)
- [Mouth tissue](https://github.com/StoryUniverseStudio/mouth-tissue)
- [Short hair](https://github.com/StoryUniverseStudio/short-hair)
- [Skin](https://github.com/StoryUniverseStudio/skin)
- [Teeth](https://github.com/StoryUniverseStudio/teeth)
- [Tied hair](https://github.com/StoryUniverseStudio/tied-hair)
- [Tongue](https://github.com/StoryUniverseStudio/tongue)

## Limits

- The average build is slim compared with many real people.
- It can't be posed, so a baby stands like everyone else. [Human figure](https://github.com/StoryUniverseStudio/human-figure) can.
- At about 1 year, and again at about 7, the upper front teeth are missing or only just coming through, so the lower lip can't meet them on an "f".
- The chest changes from a smooth shape to the adult one in one step at 18.
- Children's height follows the WHO's medians, [from birth to 5](https://www.who.int/tools/child-growth-standards/standards/length-height-for-age) and [from 5 to 19](https://www.who.int/tools/growth-reference-data-for-5to19-years/indicators/height-for-age). Their head size, limb lengths, faces and tooth ages are our own estimates.
- With mostly African shapes at about 20, an "f" can press the lower lip slightly into the teeth.
- It doesn't lip-sync by itself. You set or animate the sounds.
- Hair doesn't move with wind or motion. There are no cornrows or French braids yet.
- It has a full body, but only the head has fine detail. There is no skeleton, which [Human figure](https://github.com/StoryUniverseStudio/human-figure) has, and there are no clothes. Fitting mesh gives a [plain surface](https://github.com/StoryUniverseStudio/human-body#fitting-mesh) for making them, but none have been tried on it yet.

## Where it comes from

The body, teeth and tongue started from MakeHuman's CC0 files. The rest was made for this. The faces in the pictures are invented and aren't based on real people.

The credits are in the parts: [Human body](https://github.com/StoryUniverseStudio/human-body), [Teeth](https://github.com/StoryUniverseStudio/teeth) and [Tongue](https://github.com/StoryUniverseStudio/tongue). This isn't made or endorsed by the MakeHuman project.

## Rebuilding it

You only need this if you change the design. The head is described in one file, `Human head.json`. The shared compiler in [asset-format](https://github.com/StoryUniverseStudio/asset-format) builds the Blender file from it:

```
python3 asset-format/asset_tool.py fetch human-head --build
blender -b --factory-startup --python-exit-code 1 -P asset-format/compile.py -- "human-head/Human head.json" --make adjustable
```

Ready-made heads that can't be adjusted aren't stored here. Build one with `--make "Human head:Standard"`.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the recipe and the parts, rendered the pictures and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.11.0:** loose hair can be tucked behind either ear and behind the shoulders. Uses Loose hair 1.4.0. Nobody looks different until it's turned on
- **1.10.0:** long loose hair can rest on a desk, when a recipe puts one there. Uses Loose hair 1.3.0. Nobody looks different
- **1.9.0:** adds Eyes together, which turns both eyes in for something near. It starts at 0, so people made with 1.8.2 stay the same
- **1.8.2:** uses Skin 1.1.0, Loose hair 1.2.0 and Tied hair 1.1.0. Nobody looks different. The readme points to [Human figure](https://github.com/StoryUniverseStudio/human-figure)
- **1.8.1:** when a child says "f" or "v", the lower lip now meets the upper teeth. Nothing else changes. Also removes a wrong note about "m" at 1 to 2 years: the lips do close. Uses Human body 1.6.1
- **1.8.0:** six more hairstyles: locs, box braids, a ponytail, a bun, a braid and two braids. Adds Tie height. People made with 1.7.0 stay the same. Uses Tied hair 1.0.0 and Loose hair 1.1.0
- **1.7.0:** adds Hairstyle, with an afro, tight coils, ringlets, waves, a bob, and long straight hair. Short is still the starting style, and people made with 1.6.0 stay the same. Uses Loose hair 1.0.0
- **1.6.0:** ready-made versions now say how the eyes can turn, and which expressions and lip shapes only the adjustable file has. Made with the newest parts. Nobody looks different
- **1.5.0:** Age now starts at birth. Also fixes the lining of the mouth, which could show through the skin with the jaw wide open or with strong expressions. People made with 1.4.0 otherwise stay the same. Uses Human body 1.5.0, Face detail 1.4.0, Teeth 1.2.0 and Tongue 1.3.0
- **1.4.0:** Age now starts at 2, with children's proportions and milk teeth. People made with 1.3.0 stay the same. Uses Human body 1.4.0, Face detail 1.3.0, Human eye 1.1.0, Teeth 1.1.0 and Tongue 1.2.0
- **1.3.0:** adds height, build, ancestry, torso and limb settings, and the fitting mesh. Age now runs from 18 to 100. People made with 1.2.0 stay the same. Uses Human body 1.3.0 and Face detail 1.2.0
- **1.2.0:** the mouth can speak. Adds Pucker, Funnel, Wide lips, Press lips, Lower lip in, Tongue up and Tongue out. Uses Human body 1.2.0 and Tongue 1.1.0
- **1.1.0:** brows that move: Brow up left, Brow up right, Frown and Worry. The smile is wider and more natural, so the same Smile value looks different. Uses Human body 1.1.0 and Face detail 1.1.0
- **1.0.0:** first version
