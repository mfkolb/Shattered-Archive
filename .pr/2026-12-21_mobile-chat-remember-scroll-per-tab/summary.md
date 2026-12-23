# Summary: Remember the mobile Chat history scroll position per channel tab

Repo: `ShatteredArchive-Mobile-Apps` (`dsl-client`) · Base: `release/develop` · Data classification: internal · Signed off by the owner on 2026-12-22.

## What was built

Goal (from `tech-plan.md`): leaving a Chat view (a channel tab or All) and coming back opens it on the message the player was reading, or
following the newest lines if they were at the bottom, even when new lines arrived meanwhile and the 500-line cap dropped old ones, and when the
view was left with a quick swipe.

| Phase | What | Exit gate |
|---|---|---|
| 1. Reproduce and name the cause | Two causes confirmed in a temporary test: the place was saved as a pixel offset, which lands on other rows once the cap drops lines (H5); and a quick swipe takes the list's touch mid-drag, Android never reports the drag's end (`ReactScrollView` `ACTION_UP`), so the view was saved as "scrolled up" and stopped following new lines (H2) | baseline green, 3866 tests |
| 2. Restore to the row | The place now carries the first visible row's id (`anchorId`); `chat-scroll-place.ts` turns it into a `scrollToIndex` target; an unmeasured row is scrolled to its estimate and retried once | 3875 passed |
| 3. Keep the pre-touch place | The place from the start of a still-open drag is saved on a view change | 3879 passed; 3 tests shown to fail without the fix |
| 4. Docs and full checks | `docs/features/chat.md`, one Help sentence; the emulator check replaced by the owner's phone check (A2) | 3879 passed, doc-impact 0 unresolved |

It builds on the earlier uncommitted 2026-12-04 fix in the same files (a list per view, no restore give-up timer), which ships in the same commit
with its own five tests.

## Code review fixes (2026-12-22, A6)

A code review found two restore bugs, fixed before packaging: a row not rendered yet was retried only once, one frame later, which often left
the list at the estimate (now up to 8 tries over the next frames); and a view the player passed straight through could save the oldest row,
or no row, as its place (now the restored row holds until the player scrolls). 5 tests added; each fix switched off fails its tests.

Correction: the first of those fixes did not work. See the next section.

## Exact row heights (2026-12-22, A7)

A recording from the owner's phone showed All still jumping on every return, although it had been at the bottom. Two faults, both measured in a
simulation of the real screen:

- A new list drew its 30 oldest rows first and followed its own growth to the bottom: 8 visible stops with 150 lines, 24 with 470.
- The retries from A6 ran out long before the saved row was rendered: rows 60, 100, 200 and 440 all reopened around row 37.

Every row's height is now set by one function (`chatRowHeight`), which the list also uses as `getItemLayout`. The list starts at the right row,
and its first content-size event sets the exact offset. The retries, the viewability callback and the estimate are gone. A place is the row at
the top edge and how far into it; it also survives rotation, both font sizes and the chat settings.

## Test results (2026-12-22, from `dsl-client/`, branch `fix/chat-tab-place-and-followups`)

| Check | Result |
|---|---|
| `pnpm test --runInBand` (four shards in parallel) | 267 suites, 4430 passed, 3 skipped (existing). One `WorldMapScreen-test.tsx` test hit its 5-second limit in the parallel run; its file passes alone, 80/80 |
| `pnpm lint` | 0 errors, 403 warnings, none in the changed source files |
| `pnpm exec tsc --noEmit -p .` | clean (no `typecheck` script in the app) |
| Build | Chaos release, arm64 only: succeeds (`1.0.0-gb9b2781-dirty`), installed on the owner's phone; the official variant was not built |
| Phone | the owner confirmed on 2026-12-23 that the tabs keep their place, with the build above |

Tests: `components/__tests__/ChatScreenPlaces-test.tsx` (new, 37: which rows are on screen, frame by frame; 26 fail on the version before A7);
`ChatRow-test.tsx` (the height fits every part, at every font scale and arrangement); `chat-scroll-place-test.ts` (rewritten);
`chat-view-store-test.ts` (the new shape). They replace the scroll-place tests of `ChatScreen-test.tsx`, which only checked the requested scroll.

## Coverage (changed source files)

| File | Statements | Branches | Not run |
|---|---|---|---|
| `features/chat/chat-scroll-place.ts` | 31/31 | 20/20 | none |
| `components/chat/ChatRow.tsx` | 108/108 | 75/76 | the production side of the development-only height warning |
| `app/(tabs)/chat.tsx` | 279/280 | 128/130 | existing code (Undo after hiding a channel, a release without a velocity, keyboard padding) |
| `features/chat/chat-view-store.ts` | 118/118 | 83/84 | existing code |

## Final showcase screenshots

None. The emulator shots were replaced by the owner's phone check (amendment A2), repeated for A7 on 2026-12-23.

## Skipped verification

- Emulator checks 1.2 and 4.5: no dev website on the machine; the owner checked the swipe case on the phone with a side-by-side test build
  (Chaos release `1.0.0-g4a3f036-dirty`) and signed off. That was before A7; repeated with
  `1.0.0-gb9b2781-dirty` on 2026-12-23.
- `explore.tsx` coverage: trivial (help text only).

## Open items (from `pr-review.md`)

- The owner's phone check of A7 did not report the largest system font size, language tags or landscape separately; tests cover them.
- The commit includes the 2026-12-04 chat fix and leaves out the local test-build (Chaos) files and the author's notes.
- The two catalog classifiers (LIVESTRM-02, POINTER-06) and this folder go into a separate commit in `ShatteredArchive`.
