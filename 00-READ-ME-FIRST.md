# Slide library - READ ME FIRST

meshpool writes this index on every import. Read it before you build. Nothing here is client data.

## What is here

| Kind | How many | Use it for |
|---|---|---|
| Slide layouts | 592 | text layouts 384, other 86, tables 25, charts 24, processes 21, timelines 20, cycles 14, funnels and pyramids 8, plans 4, matrices 4 |
| Templates | 0 | split into the layouts above (and 0 other presentations) |
| Chart styles | 37 | column 10, line 9, bar 7, stacked column 2, bubble 2, pie 2, scatter 2, area 1 |
| Icons | 0 (0 drawn as shapes) | none yet |

## Layouts by category

- text layouts: 384
- other: 86
- tables: 25
- charts: 24
- processes: 21
- timelines: 20
- cycles: 14
- funnels and pyramids: 8
- plans: 4
- matrices: 4
- agendas: 2

## Layouts by picker kind

A slide is drawn from a layout of its kind with the same number of items, or one the registry can re-count.

- funnel: 8
- pyramid: 8
- cycle: 35
- process: 41
- timeline: 20
- matrix: 4
- venn: 0
- agenda: 386
- text: 384
- summary: 386
- next_steps: 425
- figures: 495

## Read these first, in this order

1. This file.
2. `slide_layouts` with the slide's action title: the layouts that prove it, library ones included.
3. The chat's own style rules and the brief.

## How to use each kind

- Layouts: call `make_deck` (or `add_slides`) as usual. A slide whose structure a library layout shows is drawn
  from it natively in the deck's theme, with the slide's own words; the slide as written is the fallback.
- Charts: give real numbers. A library style of the same kind sets colours as theme slots and the gap; values,
  labels and number format are the deck's own.
- Icons: one set per deck. A library icon whose name matches is drawn as a shape in a theme colour; otherwise a
  built-in icon (`find_icon` searches those). Library icons: none.
- Pictures: a picture slot is filled by the picture cascade, cheapest source first, at most 1 USD per deck.
- Checks: `check_deck(path)` runs meshpool's deck rules on any .pptx.

## Registry

One index over every layout, part, chart style and icon finds each slide's best match. It lives in the cache
folder, never here. Rebuild it after a big import: `cd app && python -m engines.forge.assets.registry build --force`.
The `deck-library` skill says how to look up, adapt and fill.

## When you write the slide request

- Say the structure and the item count, for example "a 5-step process".
- Give real numbers from the user's files, never a library sample.

## Review before you hand it over

- Look at the rendered slide. A slide you have not looked at is not finished.
- The title is the takeaway: one sentence with a verb.
- Nothing clipped, cut off or overlapping; no empty block of a third of the page.
- Every number traces to a source fact; the source line names it.
- Charts and icons carry alt text that says what they show.
- The chat's style rules win over any layout's look.

## Limits

- Numbers and text in library charts and layouts are samples. They are never client data and never go on a slide.
- Licensed templates and icons stay on this computer. Never copy them into a deliverable as files.
- Only SVG icons are drawn; PNG and EMF icons are kept and counted.
- Not imported: none.
