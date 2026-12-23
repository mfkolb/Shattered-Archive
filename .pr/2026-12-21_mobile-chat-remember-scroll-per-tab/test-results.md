# Test results: Remember the mobile Chat history scroll position per channel tab

All commands are run in `C:/Users/mfkol/Projects/ShatteredArchive-Mobile-Apps/dsl-client` unless stated otherwise.

## Baseline (2026-12-22)

Mobile repo `feature/responsive-channel-chat` @ 4a3f036 with the owner's uncommitted changes (`git status --short` at start: chat.tsx,
ChatScreen-test.tsx, `app/(tabs)/.annotated`, docs/features/chat.md and Android/build files modified; untracked app-scheme files and PR notes).

Commands: `pnpm test --runInBand` · `pnpm exec tsc --noEmit` · `pnpm lint`
Results: tests 3866 passed, 3 skipped, 230/230 suites · typecheck OK (no output) · lint 0 errors, 375 warnings (existing, mostly
`no-require-imports` in tests) · no build script for unit work.

Note: the plan's `pnpm -C dsl-client test -- --runInBand` printed no jest summary in this shell; `pnpm test --runInBand` from `dsl-client` is
used instead (A1).

## Phase 1 — Reproduce and name the cause (2026-12-22)

Emulator reproduction not possible on this machine (A2): the mobile test tool reads `C:\Projects\ShatteredArchive\deploy\nginx\certs\...`
(that path does not exist here) and Docker is not installed, so there is no local dev stack, sign-in or chat lines. With the owner's
decision, the cases were reproduced on the real Chat screen code in a temporary jest test (appended to `ChatScreen-test.tsx`, run, then the
file restored byte for byte from a copy taken before; `grep -c PHASE1-TEMP` = 0 afterwards).

Command: `pnpm test --runInBand ChatScreen-test -t PHASE1-TEMP`

- 1.1 Installed phone build: the owner says it was installed after 2026-12-04, so it includes the current restore code (U1 ruled out).
- Case (c) H5 / LIVESTRM-02 — **confirmed.** OOC left at offset 300 with 30 rows; while on gossip, 491 gossip and 5 OOC lines arrived, the
  500 cap left OOC with 9 rows of which 4 were among the original 30. Coming back, the screen called `scrollToOffset({ offset: 300 })`
  unchanged: the place points at different rows.
- Case (d) H2 / E7 — **confirmed for a quick swipe.** React Native's Android scroll view reports the end of a drag only on `ACTION_UP`
  (`node_modules/react-native/ReactAndroid/src/main/java/com/facebook/react/views/scroll/ReactScrollView.kt:593`); when the gesture-handler
  pan claims the touch the list receives a cancel, so `onScrollEndDrag` never fires. In the test: at the bottom, `onScrollBeginDrag` (which
  sets at-bottom false), no `onScroll` before the claim, swipe → the saved OOC place was `{ atBottom: false }`, so coming back it does not
  follow the bottom. With one `onScroll` inside the slop before the claim the place stayed `atBottom: true` (a slow swipe is fine).
- Cases (a)/(b) without new lines: restore by offset works (existing test `restores each view's scroll place ...`, green in the baseline).

Verdict: both H5 and H2 are real; Phase 2 and Phase 3 both run.

Results: no code changed by this phase (the temporary test was removed; `git diff --stat` of `ChatScreen-test.tsx` shows only the owner's
pre-existing change) · baseline tests green.
Tests added/updated: none (investigation; trivial: no behaviour change).
Edge cases covered: L2 and E7 reproduced (not yet fixed).
Classifiers proposed / approved / declined: none.
API: none in this phase. Incremental screenshots: none (no emulator, A2).
Docs: none (findings only). Skipped verification: emulator run, deferred (A2).

## Phase 2 — Restore to the row, not the pixel offset (2026-12-22)

Commands: `pnpm exec tsc --noEmit` · `pnpm exec eslint "app/(tabs)/chat.tsx" features/chat/chat-scroll-place.ts features/chat/chat-view-store.ts <test files>` ·
`pnpm test --runInBand` · `pnpm test --runInBand --coverage --collectCoverageFrom="app/**/chat.tsx" ChatScreen-test` and
`--collectCoverageFrom="features/chat/chat-scroll-place.ts" chat-scroll-place`
Results: no build script (unit work) · typecheck OK · lint 0 errors (source files no warnings; the test files keep their existing
`import/first` and `no-require-imports` warnings from the mock setup) · tests 3875 passed, 3 skipped, 231/231 suites · coverage:
`chat-scroll-place.ts` 100/100/100/100; `chat.tsx` 97.37 stmts / 92.92 branches / 99.57 lines. Every new branch in `chat.tsx` executed except
the defensive `target.kind === 'bottom'` return at `chat.tsx:294` (only for an empty list, which is never drawn: A3). The remaining
unexecuted branches (lines 157, 360, 362, 501) were there before this change.

Tests added/updated:
- `features/chat/__tests__/chat-scroll-place-test.ts` (new, 4): bottom cases; anchor at its new index after rows were dropped and added;
  anchor dropped → 0; no anchor → offset.
- `features/chat/__tests__/chat-view-store-test.ts` (+1): a place keeps exactly `offset`, `atBottom`, `anchorId`, and is cleared with the chat.
- `components/__tests__/ChatScreen-test.tsx` (+4): restore to the saved row after the cap dropped older rows, not the old offset; the oldest
  row when the saved row was dropped; `onScrollToIndexFailed` → the estimate, one retry, no second retry, and a fling or a drag before the
  frame drops the retry (the first version of this test passed without testing anything, because the second restore had no saved row; fixed
  so each restore is by row and asserted); `onViewableItemsChanged` keeps its identity across renders.

Edge cases covered: L2/LIVESTRM-02 (ChatScreen restore-by-row test and the helper test) · E1 (both) · E2 (helper bottom case; the
existing E12 ChatScreen test still green) · E3 (helper offset case; the existing clamp assertion still green) · E4 (ChatScreen retry test) ·
E5 (identity test) · E6 and E10 (store test) · E8 (existing E10 window-change test green) · L1 (the anchor is an id; the store test asserts
the fields).
Classifiers proposed / approved / declined: none.
API: none in this phase. Incremental screenshots: none (no emulator, A2).
Docs: indexes `dsl-client/app/(tabs)/.annotated` (scroll place sentence), `dsl-client/features/chat/.annotated` (new `chat-scroll-place.ts`
entry, `chat-view-store.ts` entry); the developer doc and end-user text are in Phase 4 as planned.
Skipped verification: none (beyond A2).

## Phase 3 — Keep the pre-touch place when the swipe takes a list drag (2026-12-22)

Commands: `pnpm exec tsc --noEmit` · `pnpm exec eslint "app/(tabs)/chat.tsx"` ·
`pnpm test --runInBand --coverage --collectCoverageFrom="app/**/chat.tsx"` (full suite with coverage)
Results: typecheck OK · lint OK (no warnings in `chat.tsx`) · tests 3879 passed, 3 skipped, 231/231 suites · coverage `chat.tsx` 97.43 stmts /
93.2 branches / 99.58 lines; both arms of the new `preDrag ?? placeNow()` executed; unexecuted branches are the Phase 2 defensive arm
(line 294) and the branches there before this change (157, 367, 369, 508; shifted line numbers of 360, 362, 501).

Tests added (`components/__tests__/ChatScreen-test.tsx`, +4): a quick swipe that cut a list drag short at the bottom saves at-bottom and the
channel follows the bottom on return (E7); scrolled up, the row and offset from before the cut-short drag are saved, not the drifted ones
(E7); a drag that ended normally before a tab tap saves the live place (no regression); the same with reduced motion, where the swipe
switches at once (E9). Shown to fail without the fix: with the save switched to the live place only, 3 of these failed (the two E7 cases and
E9); restored, all pass.

Edge cases covered: E7, E9 (tests above) · P4/POINTER-04 (`hooks/__tests__/useChannelSwipe-test.ts` unchanged and green in the full suite).
Classifiers proposed / approved / declined: POINTER-06 proposed and approved by the owner (2026-12-22), written to pointer-interaction.md.
API: none in this phase. Incremental screenshots: none (no emulator, A2).
Docs: `dsl-client/app/(tabs)/.annotated` (the open-drag rule and why). Developer and end-user docs in Phase 4.
Skipped verification: none (beyond A2).

## Phase 4 — Docs, full checks and the emulator proof (2026-12-22)

Commands: `pnpm exec tsc --noEmit` · `pnpm exec eslint "app/(tabs)/explore.tsx" "app/(tabs)/chat.tsx" features/chat/chat-scroll-place.ts` ·
`pnpm test --runInBand --coverage --collectCoverageFrom="app/**/chat.tsx" --collectCoverageFrom="features/chat/chat-scroll-place.ts" --collectCoverageFrom="features/chat/chat-view-store.ts"` ·
this repo: `node scripts/check-doc-impact.mjs <item folder>` and `node scripts/check-doc-impact.mjs --files <the four mobile files>`
Results: typecheck OK · lint OK · tests 3879 passed, 3 skipped, 231/231 suites, 1 snapshot passed · coverage `chat.tsx` 97.43/93.2/94.11/99.58,
`chat-scroll-place.ts` 100/100/100/100, `chat-view-store.ts` 100/98.8/100/100 (its one unexecuted branch, line 159, was there before).
Tests added/updated: none in this phase (E8 and E9 green in the full suite).
Edge cases covered: all rows covered in Phases 2-3; T1 not exercised (A2).
Classifiers proposed / approved / declined: none in this phase.
API: none. UI check: deferred (A2): no emulator or dev stack on this machine; the owner checks the swipe case on the phone at sign-off.
Docs:
- Developer: `docs/features/chat.md` (mobile repo): the "Scroll place per view" bullet now covers the row anchor, the fallback, the cap, the
  swipe that cuts a drag short and the memory note; a new workflow "Leaving a view and coming back" holds the W1 After diagram as built (no
  swipe marker, per A4); the Tests list names `chat-scroll-place-test.ts`. Amended: see A5.
- End-user: `dsl-client/app/(tabs)/explore.tsx` Help → Chat → Channels: "Each channel keeps your place when you switch away and back, even as
  new messages come in."
- Indexes: `dsl-client/app/(tabs)/.annotated` and `dsl-client/features/chat/.annotated` (Phases 2-3); the `explore.tsx` entry already says
  its Chat section changes with the chat behaviour: checked, still accurate.
Doc impact (each finding by path):
- repo root (`./`, this repo's root index): unrelated change: the owner's untracked notes `chat-tab-proposal.md`, `shalonesti-tree-submission.txt`,
  `tell-reply-proposal.md`, not part of this item.
- `docs/game/chat-panes.md`: checked, still accurate: it names `chat-view-store.ts` only for unread markers (line 124) and `explore.tsx` as the
  player help location (line 145); neither changed in that respect.
- `docs/shattered-maps/map-backup.md`, `docs/shattered-maps/surfaces.md`, `docs/shattered-maps/user-guide.md`,
  `docs/superpowers/specs/2026-09-14-custom-hud-layout-design.md`, `README.md`: checked, still accurate: matched on the word "explore", none
  names the mobile `app/(tabs)/explore.tsx` (grep for `explore.tsx` finds nothing in them).
Skipped verification: emulator UI check and showcase screenshot (A2).

## Final state (2026-12-22)

Incremental screenshots (progress, git-ignored): none (A2).
Final showcase screenshots (shipped with the PR): none (A2). `screenshots/incremental/` and `screenshots/showcase/` are empty.

Full checks, `dsl-client` (the only touched package): typecheck OK · lint 0 errors · tests 3879 passed, 3 skipped, 231/231 suites · coverage
of new code as above. No build script for unit work; no app build was made (A2).

Files changed by this item:
- Mobile repo (`ShatteredArchive-Mobile-Apps`): `dsl-client/app/(tabs)/chat.tsx`, `dsl-client/app/(tabs)/explore.tsx`,
  `dsl-client/features/chat/chat-view-store.ts`, `dsl-client/features/chat/chat-scroll-place.ts` (new),
  `dsl-client/features/chat/__tests__/chat-scroll-place-test.ts` (new), `dsl-client/features/chat/__tests__/chat-view-store-test.ts`,
  `dsl-client/components/__tests__/ChatScreen-test.tsx`, `dsl-client/app/(tabs)/.annotated`, `dsl-client/features/chat/.annotated`,
  `docs/features/chat.md`. Note: `chat.tsx`, `ChatScreen-test.tsx`, `app/(tabs)/.annotated` and `docs/features/chat.md` also hold the owner's
  earlier uncommitted changes from before this item.
- This repo: `docs/standards/edge-cases/live-stream-views.md` (LIVESTRM-02), `docs/standards/edge-cases/pointer-interaction.md` (POINTER-06),
  `docs/standards/edge-cases/README.md` (index rows), and this item folder.

## Owner sign-off (2026-12-22)
Device check by the owner, replacing the emulator checks 1.2 and 4.5 (A2): the release Chaos APK (`dev.shatteredarchive.shattered_client.chaos`,
version `1.0.0-g4a3f036-dirty`, built from the working tree carrying this fix) installed on the owner's phone; swiping between channel tabs keeps
each tab's place. No emulator or showcase screenshots were taken (no dev website on this machine). Signed off by the user on 2026-12-22.

## Code review fixes, A6 (2026-12-22)
Commands (from `dsl-client/`): `pnpm exec tsc --noEmit -p .` · `pnpm exec eslint "app/(tabs)/chat.tsx" components/__tests__/ChatScreen-test.tsx` · `pnpm test --runInBand --coverage`
Results: typecheck OK · lint 0 errors (18 warnings, all existing mock-import lines) · tests 3884 passed, 3 skipped, 231/231 suites · coverage `chat.tsx` 97.5/93.57/94.11/99.59 (161 existing), `chat-scroll-place.ts` 100
Tests added/updated: `ChatScreen-test.tsx`: E4 now asserts 8 tries then only the estimate; new: a pass straight through after a report from the top of the fresh list, a pass before any restore or report, a dropped row on a pass (E1), scrolling after a restore lets the list name the row, Jump to Latest drops the restored row.
Proven by switching off: the held anchor off fails 3 tests; one retry instead of 8 fails the E4 test.
Docs: `docs/features/chat.md` (restore paragraph and workflow diagram), `app/(tabs)/.annotated`.

## Exact row heights, A7 (2026-12-22)
Branch `fix/chat-tab-place-and-followups`, from `dsl-client/`.
Commands: `pnpm exec tsc --noEmit -p .` · `pnpm lint` · `pnpm test --runInBand --shard=n/4 --coverage` (n = 1 to 4, in parallel)
Results: typecheck OK · lint 0 errors, 403 warnings (none in the changed source files) · tests 4430 passed (one added after the full run), 3 skipped, 267 suites. `WorldMapScreen-test.tsx`
"shows a spinner, then the areas" hit its 5-second limit in the parallel run; the file alone passes 80/80.
Coverage: `chat-scroll-place.ts` 31/31 statements, 20/20 branches · `ChatRow.tsx` 108/108, 75/76 · `chat.tsx` 279/280, 128/130 · `chat-view-store.ts` 118/118, 83/84.
Tests added/updated: `ChatScreenPlaces-test.tsx` (new, 37), `ChatRow-test.tsx` (row height), `chat-scroll-place-test.ts` (rewritten), `chat-view-store-test.ts`;
the scroll-place tests of `ChatScreen-test.tsx` are replaced by the new file.
Proven against the old code: with the four source files of b9b2781 put back, 26 of the first 36 fail; All shows rows 0-13, 14-28, 34-49 and so on.
Correction to the A6 block above: the retries did not bring the list to the saved row; the test only counted the requests.
Docs: `docs/features/chat.md` (scroll place, workflow diagram, tests), `.annotated` in `app/(tabs)`, `components/chat`, `features/chat`, `components/__tests__`.
Build: Chaos release, arm64 only, succeeds (`1.0.0-gb9b2781-dirty`) and is installed on the owner's phone.
Phone: the owner confirmed on 2026-12-23, with that build, that the chat tabs keep their place.
Skipped verification: no emulator check (A2).
