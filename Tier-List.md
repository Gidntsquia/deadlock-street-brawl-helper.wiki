# Tier List

The app's second tab grades every hero and every draftable item S, A, B or C from the Street Brawl matches since the
City Never Sleeps update (2026-09-29). The code is `src/brawl/tierlist.ts`, reading `public/data/analytics/brawl/tier-list.json`.

## How a grade is worked out

Each subject has two numbers, both shown under its entry in the app:

* **Win rate**: wins over matches, pulled toward the population win rate by a 500-match prior. Every row in
  the snapshot has thousands of games, so the prior changes nothing today; it keeps a thin sample from
  grading S off a lucky streak.
* **Usage**: the share of hero-games the subject appeared in. Usage spans an order of magnitude between the
  most and least drafted, so the log of it is what gets standardised.

Both are turned into standard scores across the population and mixed, win rate at 70 % and usage at 30 %.
Win rate is the outcome and carries most of the weight. Usage is what the population thinks, which catches
subjects whose win rate is flattered or punished by who plays them.

The mix is standardised once more and cut into grades at 1.15 (S), 0.35 (A) and -0.6 (B); everything below
that is C. Over a roughly normal population those cuts land about 13 % S, 25 % A and 35 % B.

Heroes are graded against the rest of the roster. Items are graded against the other items of their own
draft tier, since the tier decides which round a card can be offered in.

## Rebuilding the snapshot

`npm run fetch-data -- --brawl-tierlist` rebuilds `analytics/brawl/tier-list.json` on its own: one hero-stats
request plus a sum over the per-hero files already on disk, instead of the ~1400 requests a full `--brawl`
run costs.

The rebuild reuses the window those per-hero files were fetched with, so usage stays the share of the same
games the item counts came from. To move the window forward, run the full `npm run fetch-data`. See
[Data Pipeline](Data-Pipeline) for why both ends of the window are pinned.

## The popularity weight in the mod

The grades above are the same in the app and in the mod. From mod 0.5.12 the letter on the mod's plate is no longer this grade but the item's letter on your hero (see [Mod How It Works](Mod-How-It-Works), Hero letter); the grades here still feed the draft score. What changed in mod 0.5.0 is how much an item's pick rate counts in the
draft score: the popularity term weighs 0.5 in the mod instead of the app's 1.0. Popular items still rank high, but a less picked item
that wins more can now pass them. `npm run report` prints Infernus's tier-4 items ranked at both weights side by side, and a list of
items whose advised rank is 5 or more places from the rank winners pick them at. A `Build fit` row adds up to 0.5 more, split across
the three cards by how well each one follows the picks made so far this match.

From mod 0.5.1, three quarters of an item's popularity points also have to be backed: by a win rate a point or more above the hero's
average, or by a full fit with the hero's kit. What is not backed comes off as a `Popularity not backed by wins or kit` row. Ricochet
on Infernus is the case it was built for: nearly everyone picks it, it wins at the hero's average and fits the kit poorly, so it goes
from 7th to 11th of the tier-4 items.

## Wins below the hero's average in the mod

From mod 0.5.7 an item that wins less than the hero's average item loses 10 score points per point of win rate under it (the hover row
`Wins below <hero> average`). The rate is pulled toward the hero's average, moved by how the item does over all heroes, with a weight
of 500 matches, so a rate from a few hundred matches counts for little. Items at or above the average score as before. Two cards
within 0.10 of each other are both marked as a close call. See [Mod How It Works](Mod-How-It-Works).
