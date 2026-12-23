# Borders

## 1. The names of the pieces

A border set has 12 pieces. One of the two floors is the **owner** of the border. The piece sits on the **neighbor's** tile, and its name
says **on which side the owner is**.

| Type | Pieces | When |
|---|---|---|
| straight | `n` `e` `s` `w` | the owner is on one side |
| diagonal | `dnw` `dne` `dsw` `dse` | the owner is on two adjacent sides |
| corner | `cnw` `cne` `csw` `cse` | the owner only touches the tip |

![Piece names, with grass as the owner](../examples/01-border-piece-names.png)

## 2. The outline

**Never 3 identical pieces in a row**, on natural floors or on mountains:

- in a straight line: `n n n` horizontally, `e e e` vertically;
- in a staircase: the same diagonal or the same corner going down 1 by 1.

Two in a row are still fine. A straight piece on its own is best: in the maps we measured, 77% of the straight pieces have no equal beside
them, and on soft floors it is more than 90%.

![Wrong and right outlines](../examples/02-uneven-outline.png)

This is a target for a handmade look, and it is stricter than the original game. Straight pieces, counted on three other maps:

| Map | On their own | In a run of 3 or more |
|---|---:|---:|
| custom cave map, floors 8 to 12 | 64% | 17% |
| custom stone city, floor 7 | 49% | 31% |
| original Tibia, a 500x600 area of floor 7 | 43% | 42% |

So fix the long runs where players walk first. A few runs of 3 on a large map are not an error, and edges along something built can be straight.

**What the outline is made of:**

| Floor | Straights | Corners | Diagonals |
|---|---:|---:|---:|
| soft (grass, dirt, sand, moss, snow) | up to 20% | 45 to 50% | about 35% |
| mountain | 50 to 60%, in runs of 1 or 2 | 10 to 20% | the rest |

**How to fix a long straight line:** change the shape of the floor.

- Straight line: cut a notch or push out a tongue **2 tiles** wide in the middle. A 1-tile tongue usually looks too thin.
- Staircase: add or remove **1 tile** in the middle of it.
- Vary it: a step of 1, a short run, a step of 1 the other way and, now and then, a larger jump. Those jumps (a tongue, a notch) give the
  patch its character. The same step over and over becomes a saw blade.
- Avoid tongues or necks 1 tile wide, and floor closed in on 3 sides by the other floor.

Do not swap a straight piece for a corner just to break the run. The corner does not cover that side, and the edge stays open.

## 3. Close every edge

- **Coverage.** Every side where the tile touches the owner needs a piece that covers that side:

| Owner at | Pieces that work |
|---|---|
| `n` | `n`, `dnw` or `dne` |
| `s` | `s`, `dsw` or `dse` |
| `e` | `e`, `dne` or `dse` |
| `w` | `w`, `dnw` or `dsw` |
| two adjacent sides | only the diagonal of those two sides |
| only the tip | the corner of that tip |

  The automatic border always picks the first one. On a straight edge, a pair of diagonals that face each other (`dne` + `dnw`) in place
  of two straights makes a V-shaped tip and breaks the line without changing the floor.

- **The line continues on the next tile.** If a piece brings the line to the tile's edge, the next piece carries on from there. A line that
  stops in the middle of nowhere is a missing piece.
- **Corners close the ends.** Where a line ends or turns, the corners go on the other side. For a V pointing down: `dne` + `dnw` and, on the
  two tiles below, `cne` + `cnw`.
- **A thin tip, closed in on 3 sides:** two diagonals. Never the three straights, which leave the tip square.

## 4. Handmade finish

People who place borders by hand also avoid these shapes. The automatic border makes them all the time, and that is what looks automatic:

| Shape | Example |
|---|---|
| square: a corner between two straights at a right angle | `cse` with `s` on its right and `e` below |
| hexagon tip: a straight between two mirrored diagonals | `dse`, `s`, `dsw` going up and down |
| two equal diagonals with the corner between them | `dse`, `cse`, `dse` |
| small stairs: the same straight 3 times with the same step | `w` every 2 tiles down and 1 across |
| four corners in a 2x2 square | `cse` `csw` on top, `cne` `cnw` below |

You do not need to remove all of them on a large map. Take care where players walk.

## 5. Who owns the border

- The border of the **higher** floor goes on top: mountain over everything, grass over dirt, snow over dirt.
- **Look at the drawing of the piece before you choose.** A border with a thin edge works with any neighbor. A border that fills the whole
  tile only looks good on a floor of a similar color. On another color, the floor looks chewed.
- Look at the horizontal and the vertical pieces separately. A set can have a nice `n` and `s` and an ugly `e` and `w`.
- A patch with borders on both sides needs to be 4 tiles wide or more. Any thinner and it disappears.

### Mixing the two owners

An outline with a single owner looks like a cutout. Swap the owner on part of it:

- the main one keeps 60 to 80%, and the other gets 20 to 40%;
- swap in stretches of **3 to 8 tiles**. Anything shorter than 3 reads as a stray piece;
- at the joint, the last piece of one set and the first piece of the other meet at the same tile edge, with nothing left over. A corner, a
  diagonal or a straight from the other set usually closes it;
- the rule about 3 in a row still applies.

![Grass and dirt borders, before and after mixing](../examples/03-mixing-two-borders.png)

## 6. Two borders on the same tile

This is normal, and better than a dry cut.

- The border of the lower floor (mud, dirt, grass) goes below. The mountain border always stays on top.
- Between two similar floors, the one that dominates the surrounding area goes on top.
- If one of the borders continues an outline that comes from the next tile, it goes on top. Continuity beats the previous rule.

## 7. Where borders do not go

| Meeting | Border |
|---|---|
| natural floor and natural floor | always |
| floor and void or chasm | always, from the floor that drops |
| mountain and another kind of mountain | no |
| two built floors (slabs, planks) in a straight line | no |
| indoor floor and wall or rock | no |

## 8. Check

1. Follow the whole outline with your eyes and look for 3 identical pieces.
2. Look for lines that end in nothing and sides without a piece, including at the edge of the void and on the upper floors.
3. Zoom out: does the patch have its own shape, or does it look like a rectangle with a bitten edge?

Still too square, even with a good shape? The limit may be in the sprites: see `patterns.md`.
