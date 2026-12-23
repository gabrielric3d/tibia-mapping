# Patterns: why borders look square, and how to fix it

This file is for people who can edit their client (`Tibia.dat` and `Tibia.spr`). If you cannot, skip to section 6.

## 1. The problem

Each item in `Tibia.dat` has a **pattern X** and a **pattern Y**: how many different drawings it has across and down. The client picks the
drawing from the tile's position on the map:

```
column = x mod patternX
row    = y mod patternY
```

The original borders have almost none. Of the 1,561 border pieces that we measured in the 10.98 client, 83% have a single drawing and 93%
have 1 or 2. The rest, mostly mountains and a few newer floors, have 3 or 4.

| Piece | Original pattern (10.98) | Drawings |
|---|---|---:|
| grass `n` (4542), corner `cnw` (4546) | 2x1 | 2 |
| grass `e` (4543) | 1x2 | 2 |
| grass `dnw` (4550) | 1x1 | 1 |
| dirt `n`, `e`, `cnw`, `dnw` (4667, 4668, 4671, 4675) | 1x1 | 1 |
| foot of the mountain (4456, 4457) | 1x1 | 1 |

With one drawing, every `n` tile in the world has the same edge. The original grass and dirt edges are also almost flat: they move only a few pixels. The result
is a ruler line, and the map looks square.

![Same map, same ids: square or uneven shape, original or patterned borders](../examples/09-shape-and-pattern.png)

The four pictures above use **the same item ids**. Only the client art changes from left to right. Shape and pattern help separately, and
together they give the best result.

## 2. What a larger pattern gives you

- The edge stops repeating, even on a straight run.
- **The map file does not change.** The ids are the same, so old maps improve too, and the RME brushes keep working.
- RME reads the same files, so you see the result while you map.

![How many drawings each piece has](../examples/10-drawings-per-piece.png)

## 3. How many drawings

![Pattern X of 1, 2, 4 and 8 on the same straight edge](../examples/11-pattern-1-2-4-8.png)

Two drawings barely help, because the eye finds the repeat. Four is a good start. Eight hides it.

| Piece | The neighbor is | What matters | Good start | Best |
|---|---|---|---|---|
| `n`, `s` | to the side | pattern X | 4x1 | 8x8 |
| `e`, `w` | above and below | pattern Y | 1x4 | 8x8 |
| diagonals and corners | another kind of piece | both | 2x2 | 8x8 |
| ground (grass, dirt, stone) | on all sides | both | 4x4 | 8x8 |

The good start costs 48 sprites for a set of 12 pieces, instead of 12 to 20. The 8x8 version costs 768. Begin with the borders that players
see most: grass, dirt, sand, and the foot of the mountain.

## 4. How to draw them

**Give the edge a shape.** Let it move 8 to 16 pixels inside the tile, with tongues, bays and a few loose blades or stones. Four drawings with
the same flat edge change nothing.

**The seams must match.** This is where most attempts fail. Drawing 1 sits next to drawing 2, 2 next to 3, and the last one next to the first.
The edge must leave one tile and enter the next at the same height.

![Seams that break and seams that match](../examples/12-seams.png)

- The easy way: draw the whole strip as one image (4 tiles = 128x32 pixels), make its right end meet its left end, and only then cut it.
- The other pieces of the set follow the same heights. A diagonal or corner in column 3 sits next to the straight of column 2 or 4, so it has
  to leave the tile at the same height as they do.
- Shadow, outline and palette stay the same in every drawing. If one drawing is brighter, it shows up as a dot that repeats across the map.
- Avoid one very striking detail (a big flower, a white stone) in a single drawing. The eye catches it every 4 tiles.

## 5. How to install them

1. Make a backup of `Tibia.dat` and `Tibia.spr`.
2. Open them in Object Builder, or another .dat editor, and select the border item.
3. Raise **Pattern X** and **Pattern Y**. New empty slots appear next to the original drawings.
4. Fill the slots in order: across first, then down.
5. Do the same for all 12 pieces of the set, then compile.
6. Test on a map with a long straight edge, a staircase and a small island, in RME and in the game.
7. Send the new files to your players. An old client keeps showing the old art.

**Watch out**

- **Do not change the pattern of stackable items, splashes, fluid containers or items that hang on walls.** The client uses their pattern for the
  amount, the liquid color or the side of the wall, not for the position.
- Some clients limit the sprites per item (4,096 in OTClient). An 8x8 border uses 64.
- Clients with assets (Tibia 12 and later) have the same idea in `appearances.dat`, as `pattern_width` and `pattern_height`.
- Only edit the client of a server that is yours, or with the owner's permission.

## 6. If you cannot change the sprites

The shape of the floor has to do all the work, so be stricter:

- aim for straight pieces on their own, and never 2 in a row where the player stops;
- use more tongues and notches, and mix the two owners (see `borders.md`);
- cover the seams: a tuft, a pebble or gravel at the edge hides the repeat;
- keep the large objects near the edges, and let the middle be plain.
