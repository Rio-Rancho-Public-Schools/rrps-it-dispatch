# THE/DISPATCH — RRPS IT Newsletter

Publishing target for the Rio Rancho Public Schools IT department's monthly staff
newsletter, served via GitHub Pages.

## Layout

| Path | What |
|---|---|
| `index.html` | The latest issue |
| `newsletters/YYYY-MM.html` | Permanent archive, one file per issue |

## How publishing works

Issues are drafted, reviewed, and built elsewhere (internal process). Once an issue is
approved, the built HTML is committed here as `index.html` (replacing the previous
latest) **and** as `newsletters/YYYY-MM.html` (never overwritten after publish).
GitHub Pages picks up the commit within a couple of minutes.

This repo is public — only approved, public-tier content belongs here.

Process owner: Tyler Brandt (RRPS IT).
