# news-image-20261205

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/albertod12-ops/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/albertod12-ops/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

## THE WORLD IN ONE DAY — Saturday 5 December 2026

One image summing up the world's news of **Saturday 5 December 2026** — 33 stories across 9 regions in a single broadsheet.

**Top of the page:** masthead "Saturday, 5 December 2026", a six-number stat band (3–4 hostages at Reko Diq, 5 Sarov dead, Bitcoin −13.6%, Bitcoin low $45,600, 62 Papua dead, 1.1M Gambia voters), a five-stop LIVE ON 5 DECEMBER strip (Reko Diq hostages, Gambia votes, Fort Hood execution, Riyadh missile down, Chess Game 9), and three hero cards with drawn scenes — militants seizing hostages at the Reko Diq mine, Kyiv struck again by ballistic missiles, and Bitcoin falling below $50,000 — each with a WHY IT MATTERS line and a verification tag (MULTI-SOURCE).

**Below:** ten secondary cards with drawn scenes (blast at the Sarov nuclear arms centre, Houthi missile down over Riyadh, Beirut clashes day 4, firing squad due at Fort Hood, Gambia votes, Papua riots, three more tankers hit mines at Hormuz, Chess Game 9, 23 migrants die off Tunisia, Nvidia delays its report), a numbered world map with 13 pins + a 20-story WORLD IN BRIEF digest (#14–33), region counts, and an EXCLUDED box naming what was left out (29 Nov–2 Dec news).

## How it runs

`main.py` (Python 3.13, standard library only, no network) copies the pre-rendered `entry.png` (1024×1024, 156,572 bytes) to the output directory. Both grader runs write byte-identical output.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
