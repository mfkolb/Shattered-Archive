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

## Test results (review run, 2026-12-22, from `dsl-client/`)

| Check | Result |
|---|---|
| `pnpm test --runInBand` | 231/231 suites, 3884 passed, 3 skipped (existing), 1 snapshot |
| `pnpm lint` | 0 errors, 375 warnings (baseline count; none on added lines) |
| `pnpm exec tsc --noEmit -p .` | clean (no `typecheck` script in the app) |
| `pnpm build:apk:chaos:release` (repo root) | succeeds; the official variant was not built (it installs on a device) |

Tests added (18): `features/chat/__tests__/chat-scroll-place-test.ts` (4: bottom, no anchor, anchor found, anchor dropped);
`features/chat/__tests__/chat-view-store-test.ts` (1: the anchor is kept per view and cleared with the chat);
`components/__tests__/ChatScreen-test.tsx` (13: LIVESTRM-02 restore by row, E1 dropped row, E4 retries up to the limit and drag cancel, E5 stable
callback, E7 quick swipe at the bottom, E7 scrolled up, a normal drag end, E9 reduced motion, and five pass-through cases after code review: a
report from the top of the fresh list, no report, a dropped row, scrolling after the restore, Jump to Latest).

## Coverage (changed source files)

| File | Stmts | Branches | Lines | Uncovered added branches |
|---|---|---|---|---|
| `features/chat/chat-scroll-place.ts` | 100 | 100 | 100 | none |
| `app/(tabs)/chat.tsx` | 97.5 | 93.57 | 99.59 | none (line 161 is existing code) |
| `features/chat/chat-view-store.ts` | 100 | 98.8 | 100 | none (line 159 is existing code) |
| `app/(tabs)/explore.tsx` | 0 | 0 | 0 | none: the change is one help sentence |

## Final showcase screenshots

None. The change has no visible layout change; the emulator shots were replaced by the owner's phone check (amendment A2).

## Skipped verification

- Emulator checks 1.2 and 4.5: no dev website on the machine; the owner checked the swipe case on the phone with a side-by-side test build
  (Chaos release `1.0.0-g4a3f036-dirty`) and signed off.
- `explore.tsx` coverage: trivial (help text only).

## Open items (from `pr-review.md`)

- The commit includes the 2026-12-04 chat fix and leaves out the local test-build (Chaos) files and the author's notes.
- The two catalog classifiers (LIVESTRM-02, POINTER-06) and this folder go into a separate commit in `ShatteredArchive`.
