# Foglamp Press — a Comic Studio example house

A small, complete publishing house for **Comic Studio**: one publisher, one series
(*The Lighthouse Post* — a lighthouse keeper's one-sheet newspaper, told as a small
comic), and one issue (*The Fog Edition*) that arrives with a full script and no
scenes, panels, or art yet — deliberately. It is the raw material for your first
session: break the script into scenes, panel them, and draw on the light table.

## Use it

In Comic Studio's lobby, click **Adopt the demo house** — the studio clones this
repository and hangs it on the wall. Or paste this repo's URL into
**Found your publishing house → Or clone a house — repository URL** and click
**Clone & adopt**.

## What's inside

- `publishers/` — the Foglamp Press record. Prose lives in markdown sidecars
  (`description.md`, `logo.md`) referenced by name from the JSON — open them in any
  editor; git diffs read as manuscripts, not escaped strings.
- `series/the-lighthouse-post/` — the series and its one issue; the script lives in
  `story.md` beside `issue.json`.
- `styles/` — the studio's default art styles, each with example renders that define
  its look.
- `prompts/` — the imaging prompt templates the studio renders with.

Everything here is original work; the style example images are AI renders made in
the studio.
