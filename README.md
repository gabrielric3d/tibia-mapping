# Tibia mapping rules

Rules for borders, floors, walls, detail, mountains and water, for any Tibia map made in RME (Remere's Map Editor). Use them to map by hand or
with an AI. You are free to use them in your maps.

![Same map and same ids: square or uneven shape, original or patterned borders](examples/09-shape-and-pattern.png)

## What is here

| File | About |
|---|---|
| [guide.html](guide.html) | **For people:** a visual guide with pictures. Download the repository and open this file in your browser |
| [SKILL.md](SKILL.md) | **For AI:** the rules on one page and the checklist. Also a good summary for you |
| [rules/borders.md](rules/borders.md) | piece names, outlines, mixing two floors, layers |
| [rules/patterns.md](rules/patterns.md) | why the original borders look square, and how pattern X and Y fix it |
| [rules/floors.md](rules/floors.md) | color, variation, patches, mixing floors |
| [rules/walls.md](rules/walls.md) | room shapes, doors, decoration, ruins, roofs, the purpose of each room |
| [rules/details.md](rules/details.md) | nature in groups, dirt, multi-part objects, light |
| [rules/mountains-and-water.md](rules/mountains-and-water.md) | mountains, caves, rivers, lava, waterfalls, bridges, chasms |
| [rules/cities.md](rules/cities.md) | streets, blocks, railings, lamps and benches |
| [rules/checking.md](rules/checking.md) | how to test a rule and compare a map with a reference |
| [ids.md](ids.md) | Tibia 10.98 ids that people often get wrong |

## Use it with Claude Code

This repository is already a skill. Clone it into your skills folder:

```
git clone https://github.com/gabrielric3d/tibia-mapping.git ~/.claude/skills/tibia-mapping
```

Then just ask for the map: Claude reads the rules on its own. To get the latest version:

```
git -C ~/.claude/skills/tibia-mapping pull
```

## Use it with another AI

Download the folder (**Code**, then **Download ZIP**), give the AI access to it, and start like this. Replace what is in brackets:

> Read `SKILL.md` and all the files in the `rules` folder before you start.
> I want to make [what place it is], in RME, client version [version]. The reference is [image or description].
> First show me a short plan with the floors, the wall and the subject of each corner. Then make a 40x40 sample.
> Work on a copy of the map and never invent an id.

## Before you copy an id

The ids are from the original Tibia 10.98, in the numbering that RME shows. For another version or a modified client, check each one first.

Tibia and its graphics belong to CipSoft. The pictures here are only examples for learning.
