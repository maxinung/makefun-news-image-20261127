# The World Today — 27 November 2026

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/maxinung/makefun-news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/maxinung/makefun-news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

A one-page broadsheet front page that sums up Friday 27 November 2026's
world news in 36 stories across 8 regions: North America (4), Europe (8),
the Middle East (2), Africa (3), South Asia (8), East Asia (4),
South-East Asia (3) and Oceania (2), plus one global markets line.

The lead story is New Zealand's official election result: a hung
parliament, with the governing coalition holding 65 of 130 seats — one
short of a majority — and the Opportunity Party holding the balance of
power. The rest of the page runs from Black Friday trading and the
Thanksgiving return to Wall Street, through the EU's €45 billion Ukraine
loan, a five-nation €7.5 billion combat-vehicle deal, Zelenskyy's BBC
interview and another night of Russian drone attacks, to the Mecca
defence talks in Islamabad, China's market surge, Tokyo's inflation
print, Taiwan's final campaign day, the CPTPP's new accession talks,
Duterte's ICC trial opening on Monday, and the first day of the
Christchurch Test.

## How the date was checked

Every story on the page was checked against the date of the event
itself — not the date of the article reporting it. A first draft built
from Friday's news digests turned out to be mostly Thursday's news
relabelled: the Kuwait drone strike, the EU summit, the ECB
appointments and the Bangladesh garment clashes all happened on
26 November, so they were replaced. What remains is dated 27 November
by event, first report, or a scheduled event taking place that day
(a vote, a signing, a court ruling, a match), worded so no outcome is
claimed before it happens.

## Run it

Node 22 or newer, standard library only, no network at runtime:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `entry.png` (1024×1024, under 1 MiB) to `out/entry.png`. Inside
the grader's container it writes to `/output/entry.png` instead. Running it
twice writes identical bytes.

## Files

- `main.ts` — copies `entry.png` to the output directory.
- `entry.png` — the finished front page.
- `LICENSE` — MIT.
