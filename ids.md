# Id table

Ids from the original Tibia 10.98, in the numbering that RME shows. **For another version or a modified client, check each one before you use
it.** The list is not complete: these are the cases where people go wrong most often.

## 1. On the wall, on the same tile

A horizontal wall runs from west to east. A vertical wall runs from north to south.

**Only the torches and the lamps in this table are marked `hangable`.** The others need the wall just the same. For a piece that is not here, see
"Objects that need a wall" in `rules/details.md`.

| Object | Horizontal wall | Vertical wall |
|---|---|---|
| skeleton with raised arms | 6524 | 6525 |
| spider victim | 7554 | 7555 |
| niche | 7569, 7570 | 7573, 7574 |
| skeleton in a niche | 7567, 7568 | 7571, 7572 |
| shield | 7235, 7239, 7241 | 7234, 7238, 7240 |
| small shield | 9515, 9517, 9519 | 9516, 9518, 9520 |
| shield and sword | 9513 | 9514 |
| skulls | 5018 | 5019 |
| spikes | 7232 | 7233 |
| chains | 5484 | 5483 |
| iron ring | 22579 | 22580 |
| feathers, leather and fur | 3861, 12822 | 3862, 12823 |
| wolf hide | 12810 | 12811 |
| nailed planks | 6475, 13163 | 6474, 13164 |
| crossed weapons | 5596 | 5597 |
| fangs | 6889 | 6890 |
| mammoth skull | 6970 | 6971 |
| antlers | 10940 | 10941 |
| orc trophy | 1886, 9503 | 1887, 9504 |
| demon, wolf, behemoth and deer trophy | 1882, 1884, 1888, 1890 | 1883, 1885, 1889, 1891 |
| wall torch | 2059, 3944 | 2061, 3946 |
| wall lamp | 2040 | 2038 |
| wall candle | 9512 | 9511 |
| mirror | 1816, 1843, 1846, 1849 | 1817, 1844, 1847, 1850 |
| blackboard | 1810 | 1815 |
| kitchen utensils | 12806 | 12807 |
| tapestry | 1812 | 1813 |
| plain tapestry: green, yellow, orange, red, blue | 1858, 1861, 1864, 1867, 1870 | 1859, 1862, 1865, 1868, 1871 |
| dragon banner | 10963 | 10964 |
| banner | 9495 | 9499 |
| carving of a battle | 13710, 13711, 13712 | 13715, 13716, 13717 |
| vines | 6220 | 6221 |
| moss | 9415 | 9416 |
| blood | 1900, 1901, 1902, 9731 | 7137, 7138, 7139, 9732 |

## 2. On the floor, against the wall

The wall is on the tile above or on the left. Never only on the right or below. None of these is marked `hangable`.

| Object | Wall above | Wall on the left |
|---|---|---|
| plank | 5298 | 5296 |
| planks | 5299 | 5297 |
| spear | 5854 | 5855 |
| sword | 5856 | 5857 |
| scimitar | 5858 | 5859 |
| weapon rack | 5852, 6109 | 5853, 6110 |
| armor rack: with armor, empty | 6111, 5860 | 6112, 5861 |
| skeleton hanging by one arm | 9522 | 9521 |
| iron maiden | 5474, 5475 | - |
| hanging root | 3506 | 3507 |
| heap of sand | 8324 | 8325 |
| pile of earth | 5747 | 5750 |
| oven: lit, unlit | 1786, 1787 | 1792, 1793 |
| drawers | 1716 | 1717 |
| locker | 1732, 2591 | 1734, 2590 |
| cabinet | 19633 | 19634 |
| shelf | 13797 | 13798 |
| bamboo shelf | 3826, 3828, 3830 | 3827, 3829, 3831 |

- The armor 5862 is not a rack. It goes on the same tile as the empty rack 5860, and 5863 goes on 5861.
- Spears, swords and scimitars can lean on the wall, but Tibia mostly puts them on the weapon rack, on the same tile.
- Cobwebs 1906 and 1908 and the large rubble 5709 and 5868 go in an inside corner, with a wall above and another on the left.

With no wall nearby, use a floor object: bone 2230, skull 2229, remains 2248.

## 3. Multi-part objects

`(+1, 0)` is the tile on the right, and `(0, +1)` is the one below.

| Object | First part | Other parts |
|---|---|---|
| bed | 1754 | 1755 at (0, +1) |
| cot | 1756 | 1757 at (+1, 0) |
| horizontal bench | 1662 | 1663 at (+1, 0) |
| vertical bench | 1664 | 1665 at (0, +1) |
| vertical coffin | 1742 | 1743 at (0, +1) |
| horizontal coffin | 1744 | 1745 at (+1, 0) |
| large vat | 1778 | 1779 at (+1, 0), 1780 at (0, +1), 1781 at (+1, +1) |
| gray rubble | 1307 | 1308 at (+1, +1) |
| gray rubble | 1310 | 1311 at (+1, 0) |
| gray rubble | 1312 | 1313 at (0, +1) |
| long wooden table | 12786, 12785, 12784 (back: left, middle, right) | 13007, 13008, 13009, one tile below |
| straw | 5486, 5487, 5488 on top | 5491, 5492, 5493 below |

The lower half of the rubble (1308, 1311, 1313) is not a loose pebble: it only exists attached to the pile. For loose pebbles, use 3610 to 3614
or 3653 to 3656.

One-tile tables: 1614, 1615, 1616, 1619.

**Chairs and thrones, by the side of the table where they stand.** They always face the table.

| Seat | Above the table (looks down) | Below (looks up) | On the left (looks right) | On the right (looks left) |
|---|---|---|---|---|
| wooden chair | 1652 | 1650 | 1651 | 1653 |
| timber chair | 12789 | 12787 | 12788 | 12790 |
| heavy wooden chair | 9436 | 9438 | 9435 | 9437 |
| throne | 1647, 1654 | 1649, 1655 | 1646, 1656 | 1648, 1657 |
| brass throne | 9445 | none | 9446 | none |

## 4. Wooden bridge

"Outside" is the first tile that is not a plank, on that side. The railing blocks its own tile, so it also closes the side of the bridge.

| Piece | North side | South side | West side | East side |
|---|---|---|---|---|
| wooden railing, on the tile outside | 1516 | 1517 | 1518 | 1519 |

| Bridge | Planks | North edge | South edge | West edge | East edge | Corners NW, NE, SW, SE |
|---|---|---|---|---|---|---|
| path runs north to south | 18764, 18765 | 18904 | 18908 | 18910 | 18914 | 18911, 18913, 18917, 18915 |

For a path that runs west to east, the planks are 18767 and 18768. The edge pieces also go on the tiles outside.

## 5. Gravel (carpet brush)

The name of the piece says on which side the patch continues.

| Gravel | Color | Pieces | Goes with |
|---|---|---|---|
| `loose gravel` | gray | 6374 to 6386 | stone and light mountain floor |
| `gravel` | dark, reddish | 6476 to 6488 | dirt and mud |
| `sand gravel` | sand | 8033 to 8045 | sand |

## 6. Two common borders

| Piece | Grass (set 2) | Dirt (set 13) |
|---|---:|---:|
| `n` | 4542 | 4667 |
| `e` | 4543 | 4668 |
| `s` | 4544 | 4669 |
| `w` | 4545 | 4670 |
| `cnw` | 4546 | 4671 |
| `cne` | 4547 | 4672 |
| `csw` | 4548 | 4673 |
| `cse` | 4549 | 4674 |
| `dnw` | 4550 | 4675 |
| `dne` | 4551 | 4676 |
| `dsw` | 4552 | 4677 |
| `dse` | 4553 | 4678 |

The other sets are in RME's `borders.xml`.
