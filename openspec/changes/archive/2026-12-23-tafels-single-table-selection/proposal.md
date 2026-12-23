# Proposal

## Why

Teachers often want a worksheet for a single table, divisor or number. The tafels, delen and
splitsen pages open with numbers pre-ticked, so getting there means unticking the rest one by one.
The rule for the site: wherever there are checkboxes to select, there are `Alles` and `Niets`.

## What Changes

- Opening `/sommen/tafels`, `/sommen/delen` or `/sommen/splitsen` from the menu or footer shows the
  form with nothing ticked.
- Every checkbox set gets `Alles` and `Niets`. `Alles` selects tables 1–10, divisors 1–10, or
  splitsen numbers 1–20.
- While nothing is ticked, the existing "Kies minstens één …" message is a neutral hint instead of
  a red error. `Maak oefenblad` stays disabled, as it is today.
- Worksheet links keep their meaning. A link with a seed (`s`) or a selection (`tab`, `div`, `n`)
  is read as before, including the old default for a worksheet link without a selection. Only a URL
  with neither now means "nothing selected".

Out of scope: tafel 0 behaviour, the other three types, per-number deep links, and the order of
exercises on the sheet.

## Capabilities

### New Capabilities

- `number-set-selection`: how a teacher chooses numbers from a set of checkboxes, including the
  initial selection, bulk selection, the empty state and what a link restores.

### Modified Capabilities

None. `openspec/specs/` is empty.

## Impact

- Form: `NumberSetField`, `TafelsOptions`, `DelenOptions`, `SplitsenOptions`, `nl.ts`.
- Domain: the number-set fallback in the tafels, delen and splitsen codecs.
- Tests: `domain/url/url.test.ts`, `app/routes/__tests__/worksheet-page.test.tsx`.
- Project contracts updated in the same commit: `specs/exercises/{tafels,delen,splitsen}.md`,
  `specs/url-state.md`, `specs/ui-pages.md`, `specs/testing.md`.
- URL encoding, generated sums and golden snapshots are unchanged. No new dependencies.
