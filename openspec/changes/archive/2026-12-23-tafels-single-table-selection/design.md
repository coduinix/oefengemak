# Design

## Context

The route decodes the URL on every visit and pushes the decoded config into the form store, so a
codec's fallback for a missing number set is what a bare page shows. That same fallback defines what
a worksheet link without the set means. Tafels, delen and splitsen are the three types with
checkboxes, all through `NumberSetField`. See proposal.md for motivation.

## Goals / Non-Goals

**Goals:** separate "fresh form" from "worksheet link without a selection" without changing URL
encoding.

**Non-Goals:** changing plus, min, breuken or the generators' `defaults`.

## Decisions

**The number-set fallback depends on the seed, once, in `ParamReader`.** Without `s` it is empty;
with `s` it is the type's default. The three codecs share one reader method, so they cannot drift.

- Changing the generator defaults to `[]`: rejected, it silently empties worksheet links without a
  selection.
- A separate "initial form config" applied by the route when the query string is empty: rejected,
  it adds a second set of defaults, and a tracking parameter would bring back the old selection.

**`NumberSetField` always has the buttons.** The set `Alles` selects is a required prop, so a new
checkbox set cannot be added without them. Its `error` prop becomes `hint`: an empty selection is
the only issue these fields raise, and it is shown in neutral styling.

**`Alles` uses the practice set, not every allowed value.** Only tafels differs: table 0 only yields
zeros, so it stays a manual tick.

**The hint is always neutral.** Showing red only after the teacher has touched the field was
rejected: extra state for little gain.

No new ADR: the change is local and the alternatives are recorded here.

## Risks / Trade-offs

- [Teachers who want the old selection need extra clicks, most on splitsen: 5–10 is six ticks] →
  accepted for consistency; `Alles` covers the full set.
- [A bookmarked page URL without `s` or a selection now opens empty] → accepted; it holds no
  worksheet.
- [The reader now reads `s`, a shared param; a prefixed multi-sheet reader would not find it] →
  revisit when multi-sheet is built.
