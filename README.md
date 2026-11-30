# Sunday 29 November 2026: the world in one day

[![news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/kombeltugumuda-gif/news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/kombeltugumuda-gif/news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129)

A one-page newspaper front page summing up Sunday 29 November 2026 in 37 dated stories: 14 illustrated cards (3 hero + 11 small) plus a numbered list, a UTC timeline, an IN NUMBERS row, a small world map, and a DATE CHECK box naming the near-miss stories from other days that were left out.

Every story happened or was first reported on 29 November 2026. Each card names its sources and carries a verification badge (CONFIRMED / OFFICIAL / REPORTED / CLAIM / ONGOING), explained in the footer legend. All illustrations are original flat vector drawings made in code — no photos, no AI images.

## How it is built

`poster/frontpage.html` is the front page; `poster/render.mjs` renders it to `entry.png` (1024×1024) in headless Chromium. `main.ts` (Node 22, standard library only) copies `entry.png` to the output directory, so both grader runs produce identical bytes.

## Entry

- Competition: [news-image-20261129](https://make.fun/bounty/news-image-20261129)
- Program: `main.ts` → writes `entry.png` (1024×1024 PNG)
