# The World Daily — Friday 27 November 2026

[![news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/bee6en9/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/bee6en9/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127)

[The World Daily — Friday 27 November 2026](https://make.fun/bounty/news-image-20261127)

One page. One day. Every story dated **Friday 27 November 2026**.

A classic newspaper front page summing up the world's news of 27 November 2026:
38 stories from 9 regions, drawn entirely in code. Three lead stories — Russia's
155-drone overnight attack on Ukraine (110 downed), the IRGC Navy's claim that
a tanker hit a mine in the Strait of Hormuz, and the collapse of the EU's
€1.58tn budget talks after 12 hours — plus ten illustrated briefs (19 killed in
Gaza in 48 hours, the Taiz airstrike that killed 11, most of them children,
Erdogan completing Turkey's ratification of the Mecca defence pact, New
Zealand's election ending in a 65–65 deadlock, Estonia and Latvia scrambling
NATO jets after drone alerts, the Karachi building-collapse toll rising to
eight, Wall Street reopening for Black Friday with futures jumping, Bitcoin
reclaiming $61,000, the UN warning hunger will worsen in 16 hotspots, and
South Africa's top court upholding the NHI health plan), a numbered world map,
25 more stories, and a DATE CHECK box naming the near-miss stories we
deliberately left out (the Kuwait drone strike, the Gaza Shati/Tuffah strikes,
the Ibiza tanker sinking, Trump's "FAKE" GDP probe demand, the US F-16 support
package, the Chess Game 3 draw, Musk's SpaceX shares for every US child, the
Jazan refinery strike, and the tariff protests — all 25–26 November) because
they did not happen on 27 November.

## How it is made

`main.ts` (Node 22, standard library only, no network) validates `entry.png`
(1024×1024, 204,935 bytes) — signature, size, IHDR, dimensions, and the
IEND trailer that proves the file was not cut off — then copies it to the
output directory. The image itself was drawn
once, deterministically, with a Python/PIL script (`draw_news.py` in the build
notes): flat illustrated scenes per story, a serif masthead and serif
headlines, clean sans decks, a six-number KPI strip of hard news figures
(155 drones fired at Ukraine, 110 downed, $97.71 Brent, $61,637 Bitcoin,
19 killed in Gaza in 48 hours, New Zealand's parliament deadlocked 65–65),
a nine-region bar, and a bright numbered map with leader lines. Every card
carries a deck, a source, and a CONFIRMED/REPORTED label. The program is
deterministic: two runs write byte-identical PNGs (sha256
`e6b4e2bfb029033de7a25f435a9b99c88b2dc3b36e997ace63793f9a96e15386`).

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
