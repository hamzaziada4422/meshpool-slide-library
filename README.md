# Meshpool slide library

592 labelled slide layouts for Meshpool's deck engine: processes, timelines, comparisons, icon lists, agendas, cycles,
matrices, tables, charts, KPI rows, org charts, funnels and pyramids, plus 37 chart styles.

Each layout is a skeleton: shapes, outlines, connectors and positions. Text is placeholder text, pictures are removed
and colours are theme slots, so the engine draws each layout in the deck's own theme with the deck's own words.

- `library/ingested/<category>/<id>.pptx`: the layouts.
- `library/library_labels.jsonl`: one structure label per layout (kind, unit count, the range it can be redrawn at,
  reading order, and the role of every shape).
- `library/labels.sqlite`, `library/components.db`: the catalogue the engine reads.
- `thumbs/`: a thumbnail per layout.

The Meshpool app fetches `dist/meshpool-slide-library.zip` (checked against `dist/meshpool-slide-library.zip.sha256`)
into its data folder in the background and checks for a newer one once a day. Nothing of it ships inside the
installer. To publish a new version, commit a new archive and its `.sha256` to `dist/`.
