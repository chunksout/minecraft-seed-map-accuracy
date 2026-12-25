# Minecraft seed map accuracy: map results checked against the real game

This dataset shows how often the seed map on [chunksout.com](https://chunksout.com/accuracy) matches what the real game generates: 79,380,046 structure positions and 4,031,381 biome points, for Java and Bedrock. Mod authors, wiki editors, seed hunters and data writers can use it to see where computed Minecraft positions are reliable and where they are not.

## What is in it

| File | Rows | What one row is |
|---|---|---|
| `data/structures.csv` | 297 | one structure type on one version range of one edition |
| `data/biomes.csv` | 502 | one biome on one version range (Java 1.18 to 26.4) |
| `data/caves.csv` | 30 | caves, ore veins or lava lakes on one version range (Java) |
| `data/accuracy.json` | 829 | the three tables above in one JSON file |

| Edition | Real game used | Coverage |
|---|---|---|
| Java | 15 releases, 1.14.4 to 26.4.1 | 21 structure types, 52 biomes, caves, ore veins and lava lakes |
| Bedrock | servers 1.26.45.1, 1.26.61.1 and 1.26.71.1 | 12 structure types, for map versions 26.30 to 26.71 |

All rows are totals. The files hold no seeds and no coordinates.

## Where the map and the game disagree

Most rows match closely. These are the largest gaps:

| Structure or biome | Versions | Shown on the map and real | Real ones the map shows |
|---|---|---|---|
| Woodland mansion | Bedrock 26.30 to 26.60 | 34.9 % to 37.9 % | 100 % |
| Shipwreck | Bedrock 26.30 to 26.71 | 57.5 % to 57.9 % | 100 % |
| Buried treasure | Java 1.15 | 73.9 % | 72.6 % |
| Desert pyramid | Java 1.18 to 26.4 | 76.2 % to 78.6 % | 94.9 % to 95.8 % |
| Jungle temple | Java 1.18 to 26.4 | 81.4 % to 84.0 % | 96.2 % to 96.8 % |
| Ocean monument | Bedrock 26.30 to 26.71 | 86.8 % to 91.7 % | 99.8 % to 99.9 % |
| Ocean monument | Java 1.14 to 1.17.1 | 100 % | 91.8 % to 92.1 % |
| Village, igloo, pillager outpost | Java 1.15 | 92.3 % to 94.9 % | 92.3 % to 94.5 % |

Smaller gaps, all on Java 1.18 to 26.4: rivers, beaches and stony shores score 89 % to 94 %. Mountain biomes, the windswept biomes, savanna plateau, pale garden, cherry grove and ice spikes score 91 % to 97 %. Cave rows score 95.8 % to 98.7 % on precision and 90 % to 93 % on recall, for the weakest cave shape. Every row below 95 % is labelled `approximate` or `hidden`, so you can filter on `label`.

## How the check works

1. We ran the real game on random seeds and recorded what it generated.
2. We computed the same worlds with the map's engine.
3. We compared the two lists, position by position.

- Structures are compared in a 2,400 by 2,400 block window centred on X 0, Z 0. Two exceptions: Nether fortresses on Bedrock use a 1,280 by 1,280 block window, and strongholds are compared over the whole world.
- Seeds per row: 1,000 to 37,000 for Java Overworld structures, 200 or 600 for strongholds, 600 to 1,000 for the Nether and the End, and 120 to 5,336 for Bedrock. The `seeds` column gives the exact number.
- Biomes are compared at single points in 90 or 270 seeds, inside a 4,096 by 4,096 block window. Caves, ore veins and lava lakes are compared in 5 or 6 seeds. The map draws several cave shapes, and a row in `caves.csv` gives the lowest precision and the lowest recall among them.

### Columns

| Column | Meaning |
|---|---|
| `edition` | `java` or `bedrock` |
| `map_version` | the version range you pick on the map |
| `tested_against` | the game release or server build that was run |
| `dimension` | `Overworld`, `Nether` or `End` (structures only) |
| `layer` | `caves`, `ore_veins` or `lava_lakes` (caves only) |
| `shown` | positions (or points) the map shows |
| `shown_and_real` | how many of those the real game also has |
| `precision` | `shown_and_real` / `shown` |
| `real` | positions (or points) the real game has |
| `real_and_shown` | how many of those the map also shows |
| `recall` | `real_and_shown` / `real` |
| `label` | what the site prints: `checked`, `approximate` or `hidden` |
| `columns` | how many vertical columns of blocks were compared (caves only) |
| `seeds` | how many worlds were compared |
| `checked_on` | the day of the newest comparison in the row |

Ratios are rounded down to four decimals, so they never overstate a result.

- `checked`: precision and recall are both 95 % or higher.
- `approximate`: at least one of them is below 95 %, or the comparison is too small to call it checked. Ore vein rows are `approximate` for the second reason, even where their ratios are high.
- `hidden`: at least one of them is below 50 %. The site does not draw a structure with this label.

In `biomes.csv`, `shown_and_real` and `real_and_shown` differ because the two directions use different points. `real` counts evenly spread random points only. `shown` also counts extra points placed where the map shows a given biome, so that rare biomes get enough points.

## What it does not cover

- Ground height
- Java diamond and ancient debris ore blocks
- Large Biomes worlds
- Java before 1.14
- Bedrock biomes, caves, bastions, End cities, strongholds, desert pyramids, jungle temples, igloos, witch huts and trial chambers
- Modded worlds and data packs
- Structures far from X 0, Z 0 (strongholds excepted)

## Use it and credit it

The data is free to use, also commercially, under [Creative Commons Attribution 4.0](LICENSE). Please credit "chunksout" with a link to <https://chunksout.com/accuracy>. `CITATION.cff` holds a ready-made citation.

Found a position that does not match your world? Write to support@chunksout.com with the version and the coordinates.

---

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
