[![News Image Dec 5 on make.fun](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205)
[![Rank](https://make.fun/badge/news-image-20261205/yxy-hxb/news-image-dec5/rank.svg)](https://make.fun/bounty/news-image-20261205)
[![Reward](https://make.fun/badge/news-image-20261205/yxy-hxb/news-image-dec5/reward.svg)](https://make.fun/bounty/news-image-20261205)

# news-image-dec5 — The World in One Image

A program that draws one newspaper-style poster summing up the world news of
**Saturday, December 5, 2026**: eight stories from eight corners of the day —
the Americas, Russia, India, Ukraine, Asia, world chess, the climate, and the
Middle East — each with a short headline, a one-sentence summary, and a small
pictogram drawn in code.

`main.py` (Python 3.13, standard library only) draws the 1024×1024 poster
with raw pixels — a hand-defined 5×7 bitmap font, scaled up — and encodes the
PNG with `zlib` + `struct`. No image libraries, no network, no randomness:
two runs write byte-identical files.

## The eight stories

| # | Story | Source |
|---|-------|--------|
| 1 | A small plane drops pro-democracy leaflets over Havana; Cuba denounces the airspace violation | Reuters, "Low-flying jet over Havana amid Cuba tensions"; Al Jazeera, "Jet drops leaflets over Havana that call for free elections in Cuba"; CNN, "Cuba scrambles fighter jet after mystery plane drops leaflets demanding freedom over Havana" |
| 2 | A blast at Russia's Sarov nuclear arms centre kills five; no radiation is released | Reuters, "What is Russia's Sarov nuclear arms research centre, where five staff were killed?"; CNN, "Five killed in incident at secretive Russian nuclear research facility, authorities say"; Al Jazeera, "Fire at Russian nuclear research centre kills five, no wider risk reported" |
| 3 | India's central bank raises its repo rate by 50 basis points to 6% to tame inflation | Deccan Herald, "RBI hikes repo rate by 50 basis points; home loan EMIs may rise"; The Times of India, "RBI bites the bullet; raises repo rate by 50 bps"; Business Standard, "RBI's 50 bps repo rate hike to make borrowing costlier" |
| 4 | Russian strikes kill 25 in Ukraine and damage Germany's embassy in Kyiv; Berlin summons Moscow's envoy | Jagran Josh, "School Assembly News Top Headlines December 5, 2026" (international roundup); Studmentor, "News Headlines for School Assembly – 05 December 2026" |
| 5 | Kim Jong Un ends his first state visit to China in 44 years | Times Now, "School Assembly News Headlines Today (Dec 4)" (Kim concludes first state visit to China); Studmentor, "News Headlines for School Assembly – 05 December 2026" |
| 6 | Gukesh draws a wild Game 9; Sindarov still leads the World Chess Championship 5.5–3.5 | Chess.com, "Sindarov Misses Chance To Almost Clinch Match After Gukesh Goes All-Out In Game 9"; Sportstar/The Hindu, "World Chess Championship 2026 Highlights, Game 9" |
| 7 | The WMO warns a supersized El Niño will persist into 2027, prolonging extreme weather risk | The Hindu, "Supersized El Niño to persist into 2027, prolonging extreme weather risk: WMO" |
| 8 | Torrential winter rain floods displacement camps in Gaza | Jagran Josh, "School Assembly News Top Headlines December 5, 2026" (international roundup); Studmentor, "News Headlines for School Assembly – 05 December 2026" |

Stories are the day's news as reported on 5 December 2026, checked against
multiple outlets on the morning of the build.

## Run it locally

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
# writes out/entry.png — 1024×1024 PNG, well under the 1 MiB cap
```

Run it twice into two directories and compare: the two `entry.png` files are
byte-identical (same SHA-256).

## License

MIT — see [LICENSE](LICENSE).
