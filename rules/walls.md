# Walls, roofs and rooms

## 1. Which piece goes on each tile

The piece depends only on the neighbors above and to the left that are also walls:

| There is a wall at | Piece |
|---|---|
| above and left | corner (`corner`) |
| left only | horizontal (`horizontal`) |
| above only | vertical (`vertical`) |
| neither | pillar (`pole`) |

In this guide, a **horizontal** wall runs from west to east, and a **vertical** wall runs from north to south.

## 2. The shape

**A room is not a box.** Cut a corner, open 1 to 3 alcoves (3 to 5 wide, 2 to 3 deep), add a pillar or a short partition.

![Wrong and right walls](../examples/04-walls.png)

| Place | Straight runs |
|---|---|
| dungeon, house, castle, ruin | the wall changes direction every 1 to 4 tiles |
| temple, monument, palace | long runs are normal, with a rhythm: a column, torch or statue every 4 to 6 tiles |

- Symmetry suits formal architecture: pairs of statues, torches or columns at the entrance. The nature and dirt around it do not follow the mirror.
- Two rooms share the same wall or stay 3 tiles or more apart. At 2 tiles, the walls get tangled.

## 3. The floor under the wall

The wall covers almost all of its tile, except for two triangles. The wrong floor there leaks to the wrong side:

| Triangle that shows | When | Floor that goes under it |
|---|---|---|
| top right corner | there is no wall above or to the right | the one from the neighbor **above** |
| bottom left corner | there is no wall below or to the left | the one from the neighbor on the **left** |
| none | the tile is fully covered | any; use the one from the neighbor above |

The common mistake is painting the room's floor under every wall: a triangle of planks is left on the outside.

## 4. Doors, windows and decoration

- In a building, 2 to 8 doors or windows per 100 wall tiles. In caves and temples, almost none.
- Keep the 2 tiles around each door clear, on both sides. Line the door up with the path that leads to it.
- **Every wall decoration has two ids**, one for the horizontal wall and one for the vertical wall. With the wrong one, it floats.
- Decoration only shows on the faces that the player sees: the **top** wall and the **left** wall of the room.
- 8 to 16 decorations per 100 wall tiles is normal. A richly decorated room reaches 20 or 35.
- Before you hang something, look at what is right behind or in front of it. A flag over a bookcase looks bad.

## 5. What the wall hides

Pieces are drawn upward and to the left. An object right to the **north** or **west** of a wall ends up behind it. Leave 1 tile free there, or
put the object on the other side.

## 6. Walls with rock, ruins and mixes

- **Wall against rock:** they touch directly, with no border between them. That is how you make a carved room.
- **Ruin:** broken walls, fallen columns, rubble at the foot, moss or vines. The floor falls apart near the rock.
- **Worn pieces** come together, preferably at the end of a run, not dotted around. About 1 in 4 on an old wall.
- **Patching with another wall:** short runs, 1 to 7 tiles, in the **same tone** as the main one. Compare them side by side. A dark wall in
  the middle of a light one looks like a mistake.
- Where rock breaks through a wall, the wall stays in place and the rock shows below and around it.
- Hide the base of a large rampart with stones, bushes or dust.

## 7. Roofs

- The roof covers the whole house, **walls included**, and reaches 1 tile past it along part of the edge. It goes on the floor right above.
- Every ridge ends with an end piece (in RME, its name ends in `end`). Without it, the roof looks cut off.
- There are two kinds: roofs made of pieces, and roofs painted like a floor, with the brush's own border. Do not mix them on one house.
- Ruin: a roof with holes, using the broken pieces.
- One chimney per house at most.
- Neighboring houses vary in plan (L, T, U), height and roof direction.
- The roof must not cover a street or an important path that runs to the north or west of the house.

## 8. Every room has a purpose

Whoever walks in understands at a glance what the room is for. Choose 4 to 6 kinds of furniture per room and repeat them.

| Room | What it holds |
|---|---|
| dining hall | a rug along the long axis, rows of tables with benches on both sides, plates and mugs on a third of the tables |
| forge | a furnace on the top wall, with bellows on one side and coal on the other; in front, an anvil and water |
| storage | stacks of 2 to 4 (crate, barrel, sack) along the walls, with gaps between them; small islands in the middle |
| dormitory | beds on the top wall, with a chest or drawers between them; a small table with two chairs |
| library | bookcases on the wall, a table with a book and a candle, a rug |
| chapel | benches in rows facing the altar, candelabra in pairs |

- Furniture goes against the wall and the middle stays clear. The exceptions are rows of tables, beds or benches.
- **Every chair and throne faces the table.** The ones above it look down, the ones below look up, and the ones on the sides look in. Each side
  has its own id (`../ids.md`, section 3).
- One throne, in the middle of the head of the table, facing it. Never two thrones side by side. With no table, the throne faces the room.
- A corridor between rooms gets a light about every 8 tiles.
- After you furnish, check that all the free floor still connects to the doors.

![Two thrones and chairs with their backs to the table, and then one throne with every chair facing the table](../examples/13-chairs-face-the-table.png)

## 9. Check

1. Any straight wall longer than 4 tiles without a reason?
2. Any triangle of floor on the wrong side?
3. Are torches, paintings and flags on a wall, with the id for that side?
4. Does the roof cover the walls, with its ends closed?
5. From what is inside, can you name each room?
