# Sunday 29 November 2026: 40 dated stories, 11 regions, 13 drawn scenes, world map, UTC timeline & date check — Spain votes, Hormuz mines hit two tankers, Myanmar strikes kill 70+

[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/Galabaderihu/news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/Galabaderihu/news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

Entry for the make.fun bounty **“Sum up 29 November's world news in one image”**
(`news-image-20261129`, $100 in USDC, 50 paid places, ends 1 Dec 2026 00:00 UTC).

## What the image shows

A one-page newspaper front page for Sunday 29 November 2026 — “The
Sunday Globe” — with 40 dated stories across 11 regions, 13 drawn
scenes, a world map, a UTC timeline and a date check:

- **Lead — Spain votes** — A snap general election: the PP leads the
  polls and Vox may enter government for the first time since democracy
  returned. 38.7 million can vote; 176 of 350 seats make a majority.
- **Lead — Hormuz mines** — Iran says two tankers struck mines near
  Khasab and caught fire; it claims it downed a drone. The US calls
  the claims “made-up lies”; its Navy “disabled” a vessel.
- **Lead — Myanmar strikes** — Three days of airstrikes kill more than
  70, opposition groups say: a wedding in Mobye, a market in Mrauk-U,
  a school in Magway. Many of the dead are children.
- **Elsewhere today** — Russia says it downed 1,017 drones overnight;
  Netanyahu and Eisenkot open unity talks; funerals are held for two
  MSF watchmen in Gaza; Switzerland votes on arms exports; a M5.0
  quake shakes Southern California; El Niño floods hit Ecuador.

News checked on 29 Nov 2026 against that day's reporting.

## How it runs

```sh
python3 main.py
```

Writes `/output/entry.png` (1024×1024 PNG, under 1 MiB). The program uses
only the Python standard library, no network, and copies `asset.png`
byte-for-byte, so two runs always produce identical bytes. Before writing
anything, it parses the stored page's PNG header and trailer (signature,
IHDR dimensions, closing IEND chunk) and refuses anything outside the
1 MiB and 1024×1024 limits, then publishes through a temporary
neighbouring file renamed into place, so a reader never sees a
half-written page. The front page itself was typeset with Pillow while
this entry was being produced; the finished page is what ships here, and
no drawing step is needed when the entry runs.

## Licence

MIT — see `LICENSE`.
