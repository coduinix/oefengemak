# Tasks

## 1. Fresh form starts empty

- [x] 1.1 Make the tafels codec fall back to no tables when `s` is absent, keeping 1–10 when it is
      present; verify with tests for both cases and `tab=7`, and that golden snapshots do not change
- [x] 1.2 Update `specs/exercises/tafels.md` (default, `tab` row, edge cases) and
      `specs/url-state.md` (fallback depends on `s`); verify both match the delta spec

## 2. Bulk selection and hint

- [x] 2.1 Add `Alles` and `Niets` to the tafels selector, with labels in `nl.ts`; verify in
      `worksheet-page.test.tsx` that `Alles` ticks 1–10 only, `Niets` clears, and neither navigates
- [x] 2.2 Show the empty-selection message in neutral styling on the tafels selector; verify the
      existing disabled-button test passes and add a test for ticking `Tafel 7` on a bare page
- [x] 2.3 Update `specs/ui-pages.md` (buttons, hint as an exception to the red inline error) and
      `specs/testing.md` (new assertions); verify both match the behaviour

## 3. Integration check

- [x] 3.1 Run `npm run test`, `npm run lint` and `npm run build`; all pass
- [x] 3.2 In the dev server, check `/sommen/tafels` at desktop and mobile width: pick one table,
      generate, reload the link, and confirm Delen and Splitsen look unchanged

## 4. Same behaviour for delen and splitsen

- [x] 4.1 Move the seed-dependent fallback into `ParamReader` and use it in the tafels, delen and
      splitsen codecs; verify with tests for all three and that golden snapshots do not change
- [x] 4.2 Make `Alles`/`Niets` and the neutral hint part of every `NumberSetField`; verify with page
      tests for all three types
- [x] 4.3 Update `specs/exercises/{delen,splitsen}.md`, `specs/url-state.md`, `specs/ui-pages.md`
      and `specs/testing.md`; verify they match the delta spec
- [x] 4.4 Run `npm run test`, `npm run lint` and `npm run build`; all pass
- [x] 4.5 In the dev server, check all three pages at desktop and mobile width
