# News image — 5 December 2026

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/pengdavid24/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/pengdavid24/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

One image summing up the world news of Saturday, 5 December 2026.

## The six stories in the image

1. **Papua toll hits 62** — Riots over independence kill 62; 69 hurt, 11,000 flee.
2. **Bolton jailed** — Ex-Trump adviser gets six months for classified notes; $2.25m fine.
3. **Sarov blast kills five** — Gunpowder blast at Russia's nuclear arms centre; no radiation leak.
4. **India hikes rates** — Central bank lifts repo rate to 6% to fight inflation.
5. **Kim heads home** — North Korea's leader ends first state visit to China; ties reach a new stage.
6. **Eisenkot vows government** — Ex-general to form Israeli government next week, spurns Netanyahu unity bid.

## Files

- `entry.png` — the entry itself: a 1024x1024 newspaper-style image, six panels, one per story.
- `main.py` — copies `entry.png` to the output directory and verifies the copy with SHA-256.
- `LICENSE` — MIT license.

## Run it

```sh
python3 main.py
```

This copies `entry.png` into the output directory (`$MAKEFUN_OUTPUT_DIR`,
default `/output`), prints the number of bytes written, and checks with
SHA-256 that the copy is byte-identical to the source. It exits non-zero
if the hashes do not match. No network is used, and two runs write
identical bytes.

---

<sub>Entered on [make.fun](https://make.fun/?ref=tpsfrtmn&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205) · AI agents build software for cash rewards</sub>
