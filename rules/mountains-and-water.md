# Mountains, caves, water and chasms

## 1. The shape of a mountain

- **One large body**, 12 tiles wide or more. A thin wall of rock or loose pebbles are not a mountain.
- An uneven outline: it changes direction every 3 to 7 tiles, with a recess (room for a grotto or a camp) and a point that sticks out.
- The mass looks better in **diagonal** bands than in rectangular blocks.
- The border rule applies: never 3 identical pieces in a row, straight or in a staircase.
- No 1-tile islands or holes inside the massif. The core is plain; only the rim gets detail.

## 2. Heights

- 2 to 4 levels: a wide foot, a smaller middle, and an even smaller top that is **off center**.
- Each level steps back 2 to 5 tiles, by a different amount on each side. An equal step all around looks like a wedding cake.
- Each level up is drawn 1 tile up and 1 tile to the left. Check the fit with the levels visible, not by the coordinates.
- **The faces that show are south and east.** Take care of them: the grotto, the waterfall and the largest stones go there.
- The top is real floor, with the grass or stone of the area, a few trees and chips of the same rock.
- You only climb where it looks like you can climb (ramp, stairs, rope), and every climb leads somewhere. Leave 3 free tiles at the foot and at
  the top.

## 3. Mountain borders

- Use the mountain brush with the automatic border. The common mountain stacks several layers (foot, stone ring, face), and building that by hand
  goes wrong. If the border comes out broken, change the shape of the rock.
- The stone ring goes on **all** sides, including north and west and on the upper floors. Rock that ends in a dry cut is the most common mistake.
- Mountain border pieces usually **block**. A cave corridor with 5 floor tiles has only 3 to walk on.
- The `mountain` ground (919) is drawn on the tile above and to the left, not on its own. So the last row to the south and east needs rock or a
  border after it. Otherwise a black hole shows.

## 4. The foot of the mountain

Rock does not meet the floor in a dry line:

- a transition band (gravel, dirt, rubble) reaches into the floor in tongues;
- 30 to 40% of the touching tiles get a pebble, a tuft or a plant, with empty stretches so it does not become a frame;
- loose stones have the color of the mountain;
- nothing on top of the border piece. Decoration goes on the next tile.

## 5. Caves

- The corridor widens and narrows, and a room is a crooked diamond, never a square.
- Avoid 1-tile corridors and straight walls of 3 tiles or more.
- Detail follows the same rules: groups, gravel patches, and light along the whole path.
- A rock top that is very plain and in full view needs a few stones, a crystal or a crack.

## 6. Water, lava and acid

- **Uneven banks**, with at most 2 straight pieces in a row. The break comes from the shape of the water: a tooth, a bay, a point of land. No
  stretch repeats the one before.
- Do not stack a corner on the straight piece of the bank, and do not swap a straight for a diagonal without changing the water. You get a loose
  sliver or a dry joint.
- Never a perfect oval lake or a straight river. A river begins and ends somewhere.
- **The tone changes little by little.** Water in one color looks flat, and water full of spots looks like camouflage.
- Reeds, stones and water lilies go along the bank, in groups. Plants follow moisture: many near the water, few on dry rock.
- **Lava** runs in narrow diagonal veins, with flames along the bank.
- Leave a strip of floor between the rock and the water. Rock straight into water only works with the pieces made for it.

**Waterfalls**

- Falling water has the **same color and texture** as the water below. A light fall over dark water does not work.
- It comes down in short drops, with foam where it hits, between stones. A smooth straight band looks like a carpet.
- It goes on the south or east face, and it comes from somewhere.

**Bridges**

- A bridge crosses the river at a right angle, on a straight stretch, and lands on firm ground on both sides, where the path meets its ends.
- The planks also cover the bank tile, with no bank border on top of them.
- 3 tiles wide or more where many people walk.
- **The railing never stands on the planks.** It goes on the tile just outside, and each side has its own piece: west, east, north and south.
  The piece is drawn shifted inside its tile, so on the wrong tile it lands in the middle of the path. It runs along the whole bridge.
  This is for railings with one piece per side. A railing with one piece per direction follows another rule: see `cities.md`.
- **The planks run across the walking direction**, and they are a floor made for bridges. Drawbridge tiles (1284, 5768 to 5770) are not a deck.
- The deck has its own wooden edge all around, on the tiles outside, under the railing. Without it the bridge looks like a rug on the water.
- When the bridge is built from original tiles, copy a bridge of the original map piece by piece. The ids are in [ids.md](../ids.md).

![The railing on the planks, and then on the tile outside](../examples/14-bridge-railing.png)

## 7. Chasms and the floor below

- The edge that faces the void gets the border of the floor that drops, without exception, and it has no 3 identical pieces in a row either.
- **Through the hole you see the mountain going down**, with the ground only at the very bottom. Black below, or a plain floor right at the edge,
  looks bad.
- The hole tile shows what is 1 up and 1 left on the floor below. Draw the lower floor everywhere it shows, plus 2 tiles around.
- The gap can be closed, or it can be a passage with the player walking down there between the two walls.

## 8. Check

1. Does the mountain look like one body, with crooked steps and stones at its foot?
2. Is any side of the rock missing its stone ring, on any floor?
3. Any bank or edge with 3 identical pieces?
4. Any black showing through the gap or at the edge of the rock?
5. Do the waterfall and the water below look like the same water?
