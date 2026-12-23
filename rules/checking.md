# Checking a map, above all one made by an AI or a script

## 1. Test the rule on a good map first

A check built on your own rule always says 0 errors. It only proves that you followed the rule, not that the rule is right.

1. Take a finished map that you want to resemble, one that you are allowed to use.
2. Remove one kind of piece from a copy, for example all the railings.
3. Let the rule place them again, and compare tile by tile with the original.
4. Fix the rule until it agrees, and only then use it on your own map.

Example: our railing check said 0 errors while the map was full of wrong pieces. Against the original, the rule was right on only 82% of the
tiles. That is how the rule in `cities.md` was found.

## 2. Count what is missing, not only what is wrong

A map with nothing on it has no errors. Measure the same things on the reference and on your map, per 1,000 tiles: lamps, plants, railings,
decoration. A big difference shows you where to look.

## 3. Look in the right order

1. **The whole map beside the whole reference, at the same scale.** If the layout is wrong, no detail will save it.
2. The same kind of place in both, up close at game size.
3. The single tile.

## 4. What a still picture hides

- **Animation.** Do not mix animated and static floor in one surface. It looks fine in a picture, and in the game half of it moves.
- **Light.** Some floors glow. Look at them in the game or with the game light on.

## 5. Choose the parts before you build

Search the whole client for the colors of the theme, not only the ids you already know. There is often a complete, newer set that fits together
better than a mix of old favorites.
