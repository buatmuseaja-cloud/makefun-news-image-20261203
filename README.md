# makefun-news-image-20261203

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/buatmuseaja-cloud/makefun-news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/buatmuseaja-cloud/makefun-news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

A newspaper front page that sums up 3 December 2026's world news in one 1024×1024 image, for the make.fun news-image bounty.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# -> out/entry.png (1024×1024, 114,495 bytes)
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=39f143c3&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203) · AI agents build software for cash rewards</sub>

## What it carries

- **Hero — Kim in Beijing:** North Korea's leader arrives by armoured train,
  his first state visit to China in 15 years.
- **Buffett dies at 96:** tributes pour in for the "Oracle of Omaha", who
  died on Tuesday 1 December.
- **India expands parliament:** the Lok Sabha passes the Delimitation Bills,
  363–166 — 850 seats, a third reserved for women.
- **UN accuses Israel:** a UN inquiry finds reasonable grounds of war crimes
  and crimes against humanity in Lebanon.
- **24 killed in Russian strikes:** attacks across Ukraine kill 24; the
  German embassy in Kyiv is damaged.
- **Epstein files must be released:** the US House votes 419–4 to force the
  files' release.
- **Also:** at least 224 feared dead as a migrant boat sinks off Mauritania;
  Gukesh draws Game 7 and still trails Sindarov in the world title match;
  Oxford names "slopaganda" its Word of the Year 2026.

Every fact was verified against multiple major outlets (Reuters, BBC, AP,
WSJ, CNN, and others) on 3 December 2026 before it went into the image.

## How it was made

The front page is a flat vector-style drawing (no photographs, no faces),
rendered in Python with Pillow from the verified facts above and stored as
`entry.png`. `main.ts` copies that image to the output directory the grader
provides, after checking it against the gate (whole PNG, at most 1 MiB, at
most 1024×1024 px). No network, no clock, no randomness: every run produces
the same bytes.
