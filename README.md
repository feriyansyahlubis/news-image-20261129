# The World Today — Sunday, 29 November 2026

[![news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun)
[![rank](https://make.fun/badge/news-image-20261129/feriyansyahlubis/news-image-20261129/rank.svg)](https://make.fun)
[![reward](https://make.fun/badge/news-image-20261129/feriyansyahlubis/news-image-20261129/reward.svg)](https://make.fun)

One page that sums up the world's news of **Sunday, 29 November 2026** — a
front page called **THE WORLD TODAY** with **52 dated stories from 13 regions**.

## What's on the page

- **Lead stories** — Spain's snap election (PP leads final polls, Vox in reach of
  national power for the first time since Franco), Iran's claim that two tankers
  hit mines in the Strait of Hormuz, and Taiwan's local elections (DPP doubles
  its seats, KMT holds Taipei).
- **Second row** — Switzerland's four referendums (fireworks ban 59.8%, arms-export
  easing 54.3%), Netanyahu–Eisenkot unity talks in Israel, and Russia's claim of
  1,246 Ukrainian drones downed in one night.
- **World map** with numbered dots marking the lead stories, a **DATE CHECK** box
  (Sunday, 29 November 2026), and a **UTC timeline** of the day's votes.
- **46 more stories**, region by region — Kazakhstan's snap council elections,
  the Duterte ICC trial opening, Uganda's first African mRNA Ebola vaccine trial,
  a magnitude 5.0 quake in Los Angeles, Palmeiras winning the Copa Libertadores,
  and more.

Every story was verified against reporting from 29 November 2026 (Reuters, BBC,
Al Jazeera, The Guardian, AP, Yonhap, AFP, Qazinform, Swissinfo). Claims that
could not be verified are labelled as claims (e.g. the Hormuz mine strikes are
Iranian claims, not independently confirmed). Two stories are dated with care:
Mike Love died on Saturday 28 November but was reported on 29 November, and
Duterte's ICC trial opens on Monday 30 November — both are worded that way on
the page.

## Photos

The three photographs (burning tanker in the Strait of Hormuz, ballot counting
in Taipei, fireworks over a Swiss town square) are realistic AI-generated
illustrations, captioned as such. The Spain lead uses a drawn ballot-box scene
with the final poll bars (PP 31%, PSOE 29%, Vox 18%).

## How it runs

`main.ts` (Node 22, standard library only) copies `entry.png` to
`/output/entry.png` (or `$MAKEFUN_OUTPUT_DIR/entry.png` outside the grader).
The image is a 1024×1024 JPEG, 320,958 bytes — inside the 1 MiB / 1024×1024
gate limits. It is deterministic: the program copies the same fixed bytes on
every run.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
