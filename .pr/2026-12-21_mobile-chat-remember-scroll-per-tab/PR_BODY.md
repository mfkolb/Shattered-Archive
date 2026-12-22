# Pull Request

## Summary

Chat tabs on the mobile app now keep their place. Leaving a channel tab (or All) and coming back opens it on the message you were reading, or
following the newest lines if you were at the bottom. That holds when new lines arrived while it was away, when the 500-line cap dropped old
ones, and when you left with a quick swipe. The saved place is now the first visible message instead of a pixel offset, and a swipe that cuts a
list drag short no longer saves the tab as "scrolled up".

---

## Type of Change

Please check all that apply:

- [x] Bug fix
- [ ] New feature
- [x] Documentation update
- [ ] Refactor / cleanup
- [ ] Performance improvement
- [ ] Other (please describe)

---

## Motivation and Context

Switching between channel tabs on a phone jumped: a tab came back at a different message, or stopped following new lines. Two causes, both
reproduced in tests before the fix:

1. **The place was a pixel offset.** While a tab is away, new lines arrive and the 500-line cap drops the oldest, so the same offset points at
   other messages. The place now records the first visible message's id and reopens with `scrollToIndex`; if the cap dropped that message, the
   tab opens at the oldest one left. A row that is not rendered yet is tried again over several frames while the list renders around the
   estimated place, and until the player scrolls a restored tab its place stays the row it was restored to, so passing straight through a tab
   never saves the wrong row. From the index entry for the new module: "A place is the first visible row's id, not a pixel offset:
   while a view is away the 500-line cap in chat-store.ts drops the oldest rows and new ones arrive, so an offset lands on other rows."
2. **A quick swipe left the list's drag open.** On Android a scroll view reports a drag's end only when the finger lifts
   (`ReactScrollView`, `ACTION_UP`). When the channel swipe takes the touch mid-drag, the list never hears the drag end, so the tab was saved
   as "not at the bottom" and stopped following new lines. The place from the start of an open drag is now the one saved.

This builds on the earlier fix in the same files (a list per view, so a switched-to tab is never blank, and no time limit on restoring), which
ships here with its own tests. The place stays in memory only; it costs a message id per tab.

---

## How Has This Been Tested?

Describe the tests you ran to verify your changes.

- [x] Unit tests
- [ ] Integration tests
- [x] Manual testing
- [ ] Not tested (please explain)

Provide details if applicable:

- `dsl-client`: `pnpm test --runInBand`: 231/231 suites, 3884 passed, 3 skipped (existing), 1 snapshot.
- 18 tests added:
  - `features/chat/__tests__/chat-scroll-place-test.ts` (4)
  - `features/chat/__tests__/chat-view-store-test.ts` (1)
  - `components/__tests__/ChatScreen-test.tsx` (13): restore by message after the cap dropped rows, a dropped message, an unrendered row
    retried on later frames up to a limit and cancelled by a drag, a stable viewability callback, a quick swipe at the bottom, a quick swipe
    while scrolled up, a normal drag end, reduced motion, and five for a restored view the player passes straight through (a report from the
    top of the fresh list, no report at all, a dropped row, scrolling after the restore, Jump to Latest).
- Three of the quick-swipe tests were shown to fail with the fix switched off; so were three of the pass-through tests and the retry test
  for the two fixes made after code review.
- Coverage of the changed files: `chat-scroll-place.ts` 100%; `chat.tsx` 97.5% statements, 93.6% branches, 99.6% lines. Every added branch is
  run; the uncovered line is existing code.
- Manual: the owner checked tab swiping on a phone with a side-by-side test build of this tree and signed off on 2026-12-22.

---

## Checklist

Please confirm the following before requesting review:

- [x] My code follows the project’s coding standards
- [x] I ran `pnpm lint`
- [x] I ran `pnpm test` (including coverage)
- [ ] I ran `pnpm build`
- [ ] I ran `pnpm typecheck`
- [x] I have added or updated tests where appropriate
- [x] I have updated documentation where necessary
- [ ] This change targets `release/dev` (unless otherwise discussed)

---

## Breaking Changes

- [ ] This change introduces breaking changes
- [x] This change does not introduce breaking changes

If yes, please describe the impact and any required migration steps:

---

## Additional Notes

- `pnpm lint` (`expo lint`): 0 errors; the 375 warnings are the existing count, none on added lines.
- `pnpm build` was not run: it installs on a connected device. A release build of the same source (the side-by-side test variant) succeeds.
- `pnpm typecheck`: the app has no such script; `tsc --noEmit -p .` is clean.
- The base is `release/develop`, this repository's equivalent of `release/dev`.
- No breaking change: `ScrollPlace` gains an optional field, held in memory only; no storage key, schema, route, config or exported API changed.
- Docs: `docs/features/chat.md` ("Scroll place per view" and the new workflow "Leaving a view and coming back"); the Help screen gains one
  sentence.
- No screenshots: nothing changes visually; the list lands on the right message.
- New edge-case rules recorded in the ShatteredArchive catalog: LIVESTRM-02 (restore a live list by row, not offset) and POINTER-06 (a gesture
  that claims a list's touch leaves its drag open).

🤖 Generated with [Claude Code](https://claude.com/claude-code)
