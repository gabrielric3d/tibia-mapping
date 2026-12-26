# Detail: nature, dirt, objects and light

## 1. Where detail lives

The middle stays clear and the detail goes to the edges. Share of floor tiles with a plant or a stone, by distance to the wall or rock:

| Touching | 2 tiles | 3 tiles | 4 or more |
|---:|---:|---:|---:|
| 6% | **20%** | 17% | about 15% |

- The tile that touches the wall stays almost clean, because the border is already there. At the foot of a natural mountain there can be more
  (`mountains-and-water.md`).
- Between a group and the wall, either touch it or leave 3 tiles. A gap of 1 or 2 tiles behind an object looks like a mistake.
- Doors, stairs, bridges and the middle of paths always stay clear.
- **One subject per corner, and few families.** A corner with a barrel, bones, a crystal, a book and a plant tells no story.
- Detail tells the story of the place: neglect is nails, planks, barrels and webs; a cult is candles, blood and an altar.

## 2. Groups of nature

Never pick trees, bushes or stones tile by tile, not even with a minimum distance between them: it turns into wallpaper. Build the whole
group first, and only then choose where it goes.

![Scattered and grouped nature](../examples/06-nature-in-groups.png)

| Group | What it holds |
|---|---|
| woods | 7 to 10 trees, 2 bushes, 1 stone, mushrooms |
| grove | 4 to 6 trees, 1 or 2 bushes, 1 stone |
| trio or pair | 2 or 3 trees, 1 bush, a flower or a stone |
| stone and bush | 1 large stone, 1 bush, 1 or 2 pebbles |
| bushes | 2 or 3 different bushes, 1 flower |
| dead tree or fallen log | the piece itself, 1 bush, 2 mushrooms. Rare, only as an accent |

**Inside the group**

- Treetops almost touch: trees 1.5 or 2 tiles apart.
- Bushes and stones go in front (south or east). Behind a treetop they disappear.
- At most 2 identical pieces, never side by side. Never 3 in a line, straight or diagonal.
- One species per area: pines on one side, leafy trees on the other, with at most one intruder per group.

**Between groups**

- At least 3 free tiles, and the distance varies. If every gap is equal, it looks like a grid again.
- Do not repeat the same group within about 11 tiles.
- Place the large ones first; the small ones fill the gaps.
- Vary the density: dense woods in one stretch, a clearing in another.

**Tufts and pebbles follow the group:** about 60% of the tiles touching it, 35% at 2 tiles, and only 3% on open grass. Discreet tufts are the most
common, and dark bushes are rare.

**Exception:** what people planted or built can have rows (crops, fences, gravestones, columns). Break the row here and there with a fallen
or missing piece.

## 3. Dirt on the floor

![A plain floor, loose gravel, and gravel in patches](../examples/07-dirt-on-the-floor.png)

- **Gravel is a patch, not a loose item.** In RME it is a `carpet` brush, with a center, edges and corners. A corner piece on its own looks like
  a scratch. Make long patches, on the diagonal, with arms and a ragged edge. Nothing square.
- Gravel has the color of the floor.
- **Pebbles and small rubble:** 3 out of 4 on their own, the rest in pairs or threes.
- **Large rubble:** just one, among the small bits.
- **Blood and bones are punctuation:** one every 150 to 300 tiles in an ordinary place, one every 25 in a place of slaughter. On their own,
  near a wall, broken furniture or rubble.
- Webs and fungus go in inside corners, between the wall and the floor.
- After you spread things, run a filter: the same piece never touches itself, not even diagonally, and there are never 3 loose items in a line.

Patches first, items after.

## 4. Multi-part objects

Beds, benches, coffins, long tables, vats, bookcases, straw, rubble piles: each takes more than one tile, with **one id per tile**. Put every
part in the right place, or none.

![Cut and whole objects](../examples/05-whole-objects.png)

- In RME, use the doodad, table or carpet brush. In RAW or in a script, look up the missing parts in `doodads.xml`.
- A long table has a back row **and** a front row, with the legs. If it does not fit, use a one-tile table.
- Books, plates and candles go on the tabletop. Look closely, because they easily end up floating behind the table.
- One part may block the way while the next one does not. Check each tile.

The most common ids are in `../ids.md`.

## 5. Objects that need a wall

Skeletons with raised arms, planks, spears, shields, chains, trophies and weapon racks were drawn at an angle, expecting a wall behind them.
**Loose on the floor, they seem to float.**

**Do not trust the `hangable` property.** Only 1 in 20 of the objects that stand next to a wall in Tibia has it (102 of 2,169, measured on the
whole world map). The skeleton, the shield, the chains, the mirror and the tapestry do not. The drawing and the original map tell you
where a piece goes, not its properties.

![Leaning objects loose on the floor, and then against the wall](../examples/08-leaning-objects.png)

- Some go **on the same tile as the wall** (skeleton, shield, chains, torch). Others go **on the floor, with the wall above or to the left**
  (plank, spear, rack).
- Each side has its own id: see the table.
- With no wall nearby, use a floor object instead: a bone, a skull, remains.

**When a piece is not in the table**, find out before you place it:

1. **Look at the drawing against its own tile.** A piece that needs a wall leaves the tile, and usually leaves the bottom right corner empty.

   | The drawing | Where it goes |
   |---|---|
   | hangs, and leaves the tile to the **left** | on the tile of a horizontal wall |
   | hangs, and leaves the tile **upward** | on the tile of a vertical wall |
   | has a foot on the floor, and the top leans up | on the floor, with the wall above |
   | has a foot on the floor, and the top leans left | on the floor, with the wall on the left |
   | stays inside its tile | probably anywhere: step 3 decides |

2. **Look for its twin.** The same object usually has a second id, mirrored along the diagonal, for the other wall. Use the one for your side.
3. **Check the original map.** Search for the id in RME and look at about ten places. If there is a wall in 7 or more, the piece needs a wall,
   on the same tile or on the same side as there. Do not skip this step: 3 in 10 pieces that look like wall pieces stand in the open in Tibia.
4. **Still in doubt?** Treat it as a wall piece.

![The drawing leaves its tile toward the wall it needs](../examples/18-which-wall.png)

## 6. Size and visibility

- Use three sizes: a **landmark** that you see from far away, some medium groups, and small bits near them. A map with only small bits is full
  and dull.
- A 2x2 object grows upward and to the left of its tile. A large tree right below or to the right of a path hides whoever walks by.
- A beautiful piece behind a rock or a wall is wasted. Check that players can see it.
- What looks solid should block, and what looks like floor should let you through.

## 7. Light

- Work with the game light on from the start. A map that looks good in the bright editor can vanish in the dark.
- Spread light sources along the whole path: torches, braziers, crystals, lava, glowing mushrooms. One every 8 or 10 tiles is usually enough.
- The color fits the theme: warm in houses and forges, blue for ice and crystal, green for moss and acid.
- Light is attached to something: a wall, a column, a pair at the entrance, the edge of the lava. A loose fire on dry ground needs a campfire.

## 8. Check

1. From far away, can you point at each group? If it looks like a texture, it is wrong.
2. Up close, does each group read as one thing?
3. Any object that is cut, away from its wall (hangable or not), or hidden?
4. Is any piece of floor trapped behind an object?
5. Remove a third of the small bits in your mind. If the map gets better, remove them for real.
