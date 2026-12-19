# Velvet Lobby: Vanilla-Coffee Room Scent

[![Makefun competition](https://make.fun/badge/u-kiencx-luxury-vanilla-coffee-room-scent-recipe-b1050557.svg)](https://make.fun/bounty/u-kiencx-luxury-vanilla-coffee-room-scent-recipe-b1050557)
[![Makefun rank](https://make.fun/badge/u-kiencx-luxury-vanilla-coffee-room-scent-recipe-b1050557/nimonandang15/velvet-lobby-vanilla-coffee/rank.svg)](https://make.fun/bounty/u-kiencx-luxury-vanilla-coffee-room-scent-recipe-b1050557)
[![Makefun reward](https://make.fun/badge/u-kiencx-luxury-vanilla-coffee-room-scent-recipe-b1050557/nimonandang15/velvet-lobby-vanilla-coffee/reward.svg)](https://make.fun/bounty/u-kiencx-luxury-vanilla-coffee-room-scent-recipe-b1050557)

A short English recipe for a luxury vanilla-coffee room scent made only from ordinary kitchen ingredients. The entry program (`main.ts`) writes the recipe to `/output/entry.txt` (758 characters, within the 1-800 character gate).

## The recipe

Velvet Lobby: Vanilla-Coffee Room Scent
Use 28g whole medium-roast coffee beans, lightly cracked; 1 split vanilla pod, seeds scraped; 5g cocoa nibs; 4 bruised cardamom pods; 6g orange peel, pith trimmed; 8g muscovado sugar; 0.5g salt; 600ml water.
1. Dry-warm beans, nibs, cardamom and peel in a dry pan on low 90 seconds, shaking, until glossy.
2. Add water, vanilla (pod and seeds), sugar and salt; hold at a bare simmer, uncovered, 12 minutes.
3. Rest off heat 10 minutes, strain into a wide ceramic bowl; rewarm gently once to refresh.
Room scent only: never on skin, no solvents, never leave simmering unattended.
Scent: orange lifts first, creamy vanilla folds through soft coffee, cardamom-cocoa warms the finish - a quiet hotel lobby after espresso.

## Run

Requires Node 22.18 or later (TypeScript runs as-is):

```sh
node main.ts
cat /output/entry.txt
```

The program throws before writing if the entry would fall outside the 1-800 character limit, and its output is deterministic.

## License

MIT - see [LICENSE](LICENSE).
