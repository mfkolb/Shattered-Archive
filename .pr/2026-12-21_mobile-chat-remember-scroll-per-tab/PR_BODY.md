# Pull Request

## Summary

Chat tabs on the mobile app now keep their place. Leaving a channel tab (or All) and coming back opens it at once on the message you were
reading, or at the newest lines if you were at the bottom, without running through older messages first. That holds when new lines arrived
while it was away, when the 500-line cap dropped old ones, and when you left with a quick swipe. Every chat row now has a height that is known
before it is drawn, the saved place is a message instead of a pixel offset, and a swipe that cuts a list drag short no longer saves the tab as
"scrolled up".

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

Switching between channel tabs on a phone jumped: a tab came back at a different message, ran through old messages on the way, or stopped
following new lines. Three causes, all reproduced in tests before the fix:

1. **The place was a pixel offset.** While a tab is away, new lines arrive and the 500-line cap drops the oldest, so the same offset points at
   other messages. The place is now the message at the top edge and how far into it; if the cap dropped that message, the tab opens at the
   oldest one left. Passing straight through a tab keeps its place.
2. **A new list drew its oldest rows first.** Each tab gets its own list, and a `FlatList` that does not know its rows' heights starts at the
   top: it drew the 30 oldest messages, then followed its own growth down to the bottom, a batch at a time. On a phone All visibly climbed
   through the history on every return, and a place far down was never reached. Row heights are now set, not measured: `chatRowHeight` gives
   the row its height style and the list its `getItemLayout`, so the list starts at the right row (`initialScrollIndex`) and the sums over 500
   rows are exact. The Play terminal pins its line heights for the same reason. The badge, time and tag got line heights of 12, because
   Android scales sizes up to 12 by exactly the system font scale and larger ones by a curve.
3. **A quick swipe left the list's drag open.** On Android a scroll view reports a drag's end only when the finger lifts
   (`ReactScrollView`, `ACTION_UP`). When the channel swipe takes the touch mid-drag, the list never hears the drag end, so the tab was saved
   as "not at the bottom" and stopped following new lines. The place from the start of an open drag is now the one saved.

This builds on the earlier fix in the same files (a list per view, so a switched-to tab is never blank, and no time limit on restoring), which
ships here. The place stays in memory only; it costs a message id and a number per tab.

---

## How Has This Been Tested?

Describe the tests you ran to verify your changes.

- [x] Unit tests
- [ ] Integration tests
- [x] Manual testing
- [ ] Not tested (please explain)

Provide details if applicable:

- `dsl-client`: `pnpm test --runInBand`, run as four shards in parallel: 267 suites, 4430 passed, 3 skipped (existing). One test in
  `WorldMapScreen-test.tsx` passed its 5-second limit in that parallel run and passes when its file runs alone (80/80).
- `components/__tests__/ChatScreenPlaces-test.tsx` (new, 37 tests) runs the real screen and list against a stand-in for the phone's layout and
  scrolling and checks which messages are on screen, frame by frame: coming back at the bottom and at messages 20, 60, 200 and 440 of 480,
  scrolling both ways afterwards, the cap, quick passes and swipes, rotation, both font sizes and the timestamps setting. Against the version
  before this fix 26 of them fail, showing the same climb as the recording (messages 0-13, 14-28, 34-49 and so on).
- `ChatRow-test.tsx`: the row's height is the one the list counts with and has room for every part, for short, long, empty and tagged lines at
  font scales 0.85 to 2, upright and wide, with and without timestamps. `chat-scroll-place-test.ts`: the place and first-row sums.
- These replace the tests that only checked which scroll was requested; those passed while the phone still jumped.
- Coverage of the changed files: `chat-scroll-place.ts` 100%; `ChatRow.tsx` 100% statements, 75 of 76 branches; `chat.tsx` 279 of 280 statements,
  128 of 130 branches; `chat-view-store.ts` 100% statements. No branch added by this change is left out, except the production side of the
  development-only height warning.
- Manual: on 2026-12-23 the owner confirmed on a phone, with a side-by-side test build of this version, that the chat tabs keep their place.
  The first phone check (2026-12-22) covered an earlier version, which a recording then showed still jumping. Not reported separately: the
  largest system font size, language tags and landscape, which the tests cover.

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

- `pnpm lint` (`expo lint`): 0 errors; 403 warnings, none in the changed source files (the new test file adds the usual mock `require` ones).
- `pnpm build` was not run: it installs on a connected device. A release build of this version (the side-by-side test variant, arm64 only)
  succeeds and is installed on the owner's phone.
- `pnpm typecheck`: the app has no such script; `tsc --noEmit -p .` is clean.
- The base is `release/develop`, this repository's equivalent of `release/dev`.
- No breaking change: the shape of `ScrollPlace` changed, but it is held in memory only; no storage key, schema, route, config or exported API changed.
- Docs: `docs/features/chat.md` ("Scroll place per view" and the new workflow "Leaving a view and coming back"); the Help screen gains one
  sentence.
- No screenshots yet. Visible changes are small: the language tag is 1 px less tall per line and wraps to at most two lines, and the time and
  badge have a fixed line height.
- New edge-case rules recorded in the ShatteredArchive catalog: LIVESTRM-02 (restore a live list by row, not offset) and POINTER-06 (a gesture
  that claims a list's touch leaves its drag open).

🤖 Generated with [Claude Code](https://claude.com/claude-code)
