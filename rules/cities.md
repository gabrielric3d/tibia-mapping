# Cities: streets, blocks and railings

The numbers come from one stone city in the style of Venore, with about 2,800 street tiles raised one floor above the ground. Another
style of city can differ: measure your own reference if you have one.

## 1. Plan the streets first

A street is built, so it follows the opposite rule of a natural outline: **straight, with an even width**.

- About 3 tiles wide. In the measured city, 45% of the street is 3 wide, and 2 and 4 wide are 15% each.
- Long lines: 72% of the street tiles are on a straight run of 20 tiles or more.
- The streets close around **blocks**. The city has 9, all of different sizes, from 8x8 to 55x72. Blocks of equal size look like a grid.
- Wide open paving is a plaza, and a plaza is planned. When a house terrace grows into the street, it becomes a plaza by accident.
- A street that ends needs a reason: a door, a pier, stairs or a view.

## 2. Houses along the street

- About 40% of the street's edge is house wall. The rest is railing, water, garden or an opening.
- A house on a corner lines up with both streets.
- Do not let the walls of two houses tangle: they share a wall or keep a gap.
- Each door opens to the street, with nothing in front of it.

## 3. Railings on a raised street

**First count the pieces of the railing.** It decides which tile they go on.

| The railing has | Where it goes |
|---|---|
| one piece per **side** (north, south, west, east), like the wooden bridge railing | on the tile outside, on every side: see `mountains-and-water.md` |
| one piece per **direction** (horizontal, vertical, corner, post) | outside on north and west, **on the street tile** on south and east |

The second kind is drawn at the bottom right of its tile, like a wall. Outside on the south or east, it comes loose from the street.

![The same railing outside on every side, and then on the right tiles](../examples/15-street-railing.png)

What the measured city does with the second kind, on street edges that face a drop:

| Edge | Edges | Railing outside | Railing on the street |
|---|---:|---:|---:|
| north | 306 | 268 | 0 |
| west | 343 | 316 | 0 |
| south | 267 | 7 | 227 |
| east | 332 | 2 | 310 |

That is 90% of the edges. The rule does not explain the rest, so look at those by hand, above all where the railing meets a house.

- **Stone and planks differ.** On the main street level, 95% of the stone edges have a railing, but only 12% of the plank edges. A wooden walkway
  with a railing all around looks wrong there. Higher up it varies.
- Corners: the corner piece goes on the street tile at the south-east, and the post on the outside tile at the north-west.
- Draw the railing as one whole line around the street, after the street has its final shape. Patching it piece by piece leaves gaps.

## 4. Things on the street

| Object | How many | Where |
|---|---|---|
| street lamp | one per 50 street tiles, usually about 8 tiles apart | 56% against a wall, 20% at the edge, 24% out on the street |
| bench | one per 55 | about 80% at the edge |
| street sign | one per 90 | almost always at the edge |
| dustbin | one per 160 | 60% at the edge, 40% against a wall |

- Of these, only the lamps stand out on the street. Benches, signs and dustbins leave the middle clear.
- Two identical signs or dustbins are never within 4 tiles of each other.
- Indoor furniture does not belong on the street.

## 5. Check

1. From far away, can you see the blocks, and do they differ in size?
2. Does the street keep its width, without accidental plazas?
3. Follow the railing all the way around: any gap, loose piece or piece on the wrong tile?
4. Can you walk from every door to every other door?
