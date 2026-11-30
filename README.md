# Monday 30 November 2026 — One Day of World News, One Picture

[![make.fun](https://img.shields.io/badge/make.fun-news--image--20261130-0a66ff)](https://make.fun/competitions/news-image-20261130)
[![entry](https://img.shields.io/badge/entry-34%20stories-178a3c)](https://make.fun/competitions/news-image-20261130)
[![licence](https://img.shields.io/badge/licence-MIT-lightgrey)](LICENSE)

One 1024×1024 picture of the whole world on Monday 30 November 2026
(UTC): 34 stories, 9 regions, 12 fields — every story first reported
that day.

## What is in the picture

- **The headline day**: Sánchez quits as PSOE leader after the PP–Vox
  bloc wins 184 seats in Spain; Kim Jong Un is to visit China at Xi's
  invitation; Duterte pleads not guilty as his ICC drug-war trial opens
  in The Hague.
- **The day in numbers**: 184 PP–Vox seats · 7.4 Alaska quake ·
  418 India chase · 3 Shenzhou-23 crew · 80%+ Ecuador turnout ·
  $90.70 Brent crude.
- **15 illustrated panels** (5×3 grid), each with a verification mark
  (OFFICIAL / CONFIRMED / REPORTED), plus a dot-matrix world map whose
  numbered pins 01–15 match the panels.
- **19 more stories** in the briefs column, a UTC timeline strip, and a
  DATE CHECK box that says what was left out (reported 29 Nov or
  earlier) and what is still due.

## How to regenerate

```sh
python3 main.py
```

That rewrites `entry.png` in this directory. The render is
deterministic: running it twice produces a byte-identical file.
It needs only Python 3 and Pillow; with no Pillow available the
script falls back to the shipped `entry.png` and still exits 0.

## Sources

Reuters, AP, Al Jazeera, AFP, Xinhua, KCNA, USGS, ICC, EFE,
Bloomberg and Cricinfo. Every story was first reported on
30 November 2026 (UTC); earlier events appear only as outcomes
reported that day, and anything older is named in the DATE CHECK box.

## The bounty

Entry for the [news-image-20261130 bounty on make.fun](https://make.fun/competitions/news-image-20261130)
— the daily news-image competition, no entry fee.

Repository: https://github.com/lsf0908/news-image-20261130
