# A company's story — Tarangini Packaging Private Limited

One page that turns one company's filings into a story a business owner understands in a minute: what happened year by year, how revenue and profit moved, and every problem hidden in the data with how it was handled.

**Live page:** https://prabhakar4039.github.io/tarangini-story/

## What is here

- `index.html` — the whole page: HTML, CSS and JavaScript in one file, no frameworks, no CDN, no build step, no network requests. It runs from a USB stick as well as from GitHub Pages.
- `ai-chats/01-company-story-build.md` — the full AI chat that produced this page, unedited.

## How it works

The page is a pipeline, and the renderer never touches the raw filings:

1. **Parse** — read the embedded filings JSON, validate its shape.
2. **De-duplicate** — one filing ID counted once, the repeat kept as an audit record.
3. **Select** — one accounts entry per financial year; a filing marked Revised wins over the earlier one.
4. **Normalise** — every money figure converted to ₹ lakh, whatever unit it was filed in.
5. **Check continuity** — a unit label that is wrong by a factor of 100 leaves a profit margin untouched but breaks the revenue line. So the label is tested against the years either side, not against the margin.
6. **Validate** — gaps, revisions, duplicate IDs, impossible chronology and late filings become issue cards.
7. **Derive** — growth, margins and the five narrative beats.
8. **Render** — chart, table, issues and narrative, from the checked model only.

## The eight things wrong with the data

1. Units change three times (rupees, lakhs, crores, lakhs).
2. FY2023-24 is labelled lakhs but the figures are crores — 8.91 would be a 98.6% collapse followed by a 12,500% rebound.
3. Filing S1081 appears twice, once dated 29/10/2019, the only day-first date in the file.
4. FY2021-22 has two accounts filings; the later one is marked Revised.
5. FY2020-21 has no accounts filing at all.
6. A ₹1.2 crore loan is filed as repaid seven months before it is registered.
7. FY2019-20 accounts arrived about nine and a half months after the year ended, roughly two and a half months later than every other year.
8. Annual returns are on file for only 3 of the 9 years.

Every company and every figure in this project is made up.
