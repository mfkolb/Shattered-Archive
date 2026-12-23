# Tech plan: Remember the mobile Chat history scroll position per channel tab

Item: item.md · Scope: scope.md · Planned against: `ShatteredArchive-Mobile-Apps` `feature/responsive-channel-chat` @ 4a3f036 (plus the
uncommitted change to `dsl-client/app/(tabs)/chat.tsx` in the working tree; line numbers below are as read on 2026-12-22 with that change) ·
this repo @ 94c7909 · Date: 2026-12-22
Standards: `docs/standards/typescript.md` (the `shatteredarchive-mobile` section: naming and layout, async and state, testing) · Data
classification: internal
Edge-case catalog: `docs/standards/edge-cases/pointer-interaction.md`, `live-stream-views.md`, `test-environments.md`, `unread-indicators.md` ·
Classifiers added (user-approved): LIVESTRM-02, POINTER-06 (during Phase 3)

All paths are in the mobile repo (`C:/Users/mfkol/Projects/ShatteredArchive-Mobile-Apps/`) unless they start with `.ai-plans/` or `docs/standards/`.

## Goal

Swiping (or tapping) away from a channel and back returns the history to the row the player was reading, also when messages arrived or the
500-message cap dropped old rows in the meantime; a player who was at the bottom still follows the bottom. Proven by unit tests and by the
swipe case on the emulator.

## Out of scope

- Persisting places across an app restart (scope decision 2, 2026-12-22: memory only).
- Keeping every tab's list mounted (the memory-heavy approach); the list stays keyed by the view.
- Tab order, the tab strip's own scroll, the web client.

## Workflows (before and after)

### W1 — Leaving a view and coming back        changed by: Phases 2, 3

Before (`dsl-client/app/(tabs)/chat.tsx:239-291`; the store at `dsl-client/features/chat/chat-view-store.ts:225-231`)

```mermaid
flowchart TD
  A["Player taps a tab or swipes (useChannelSwipe onEnd calls selectView)"] --> B["view effect chat.tsx:252"]
  B --> C["saveScroll(previous, offset = last onScroll y, atBottom)"]
  C --> D["new FlatList mounts (key = view)"]
  D --> E{"saved place for the new view?"}
  E -- "none or atBottom" --> F["follow the bottom"]
  E -- "offset" --> G["first onContentSizeChange: scrollToOffset(min(offset, content - list))"]
  H["while away: new lines and the 500 cap drop the oldest rows"] -.-> G
  I["a list drag that began before the swipe claimed the touch"] -.-> C
```

After

```mermaid
flowchart TD
  A["Player taps a tab or swipes"] --> B["view effect"]
  B --> P{"CHANGED: did a list drag begin in the touch that the swipe took?"}
  P -- "yes" --> Q["NEW: save the place from before that touch"]
  P -- "no" --> C["CHANGED: saveScroll(previous, anchorId = first visible row id, atBottom, offset as fallback)"]
  Q --> D["new FlatList mounts (key = view)"]
  C --> D
  D --> R["NEW: scrollRestoreTarget(place, shown ids)"]
  R -- "bottom" --> F["follow the bottom"]
  R -- "index of anchor row, or 0 if the cap dropped it" --> S["NEW: scrollToIndex(index, viewPosition 0)"]
  S -- "row not measured yet" --> T["NEW: scrollToOffset(average row x index), retry scrollToIndex next frame once"]
  R -- "no anchor saved" --> G["scrollToOffset(clamped offset), as before"]
```

Phase 3's branch (P, Q) is built only if Phase 1 confirms the swipe-drag cause (see Phase 3).

## Standards applied

- TypeScript, mobile section: pure logic as a kebab-case module in `dsl-client/features/chat/` (new `chat-scroll-place.ts`), hooks and
  components unchanged in layout; tests in `__tests__/*-test.ts(x)`; tests assert concrete behaviour and every added branch.
- Async and state: the places stay in the view store (app lifetime), not in the screen; nothing new subscribes or sets timers beyond one
  `requestAnimationFrame` retry, which is cancelled on unmount like the existing `settleFrameRef`.
- Formatting and lint: `pnpm -C dsl-client lint` (expo lint) is the rule.

## Edit map

| File | Line(s) | Anchor | Change | Phase |
|---|---|---|---|---|
| `dsl-client/features/chat/chat-view-store.ts` | 16-19 | `export interface ScrollPlace` | add optional `anchorId?: string` (the id of the first visible row); `offset` kept as fallback | 2 |
| `dsl-client/features/chat/chat-scroll-place.ts` | new | - | pure `scrollRestoreTarget(place, ids): { kind: 'bottom' } \| { kind: 'index'; index } \| { kind: 'offset'; offset }` | 2 |
| `dsl-client/features/chat/__tests__/chat-scroll-place-test.ts` | new | - | unit tests for the helper | 2 |
| `dsl-client/app/(tabs)/chat.tsx` | 54-55 | `const MAINTAIN_POSITION` | add a hoisted `VIEWABILITY = { itemVisiblePercentThreshold: 1 }` beside it | 2 |
| `dsl-client/app/(tabs)/chat.tsx` | 239-291 | `── Scroll place per view` / `const restoreScroll` / `saveScroll(previous` | track the first viewable row id in a ref (stable `onViewableItemsChanged` held in `useRef`); save `anchorId`; restore through `scrollRestoreTarget` with `scrollToIndex`, falling back as in W1 | 2 |
| `dsl-client/app/(tabs)/chat.tsx` | 283 | `const onContentSizeChange` | the pending restore calls the new restore path | 2 |
| `dsl-client/app/(tabs)/chat.tsx` | 474-500 | `key={chatView.view}` | pass `onViewableItemsChanged`, `viewabilityConfig` and `onScrollToIndexFailed` | 2 |
| `dsl-client/app/(tabs)/chat.tsx` | 293, 324 | `const onScrollBeginDrag`, `const onScrollEndDrag` | keep the place from before the drag; the view effect saves it when the swipe took the touch mid-drag | 3 (conditional) |
| `dsl-client/app/(tabs)/chat.tsx` | 113-114 | `useChannelSwipe(swipeViews, chatView.view, selectView)` | pass a wrapper that marks the switch as coming from a swipe | 3 (conditional) |
| `dsl-client/components/__tests__/ChatScreen-test.tsx` | 566-625 | `restores each view's scroll place` | extend: anchor restore, anchor dropped by the cap, at-bottom unchanged; Phase 3 adds the swipe-during-drag case near 535 | 2, 3 |
| `dsl-client/features/chat/__tests__/chat-view-store-test.ts` | 66-75, 214-218 | `saveScroll('ooc'` | a place with `anchorId` round-trips and is cleared with the chat | 2 |
| `dsl-client/app/(tabs)/.annotated` | 7 | `Each view keeps its scroll place` | replace the offset description with the anchor restore and its fallback; add the swipe rule if Phase 3 runs | 2, 3 |
| `dsl-client/features/chat/.annotated` | - | (new entry) | `chat-scroll-place.ts`: why an anchor and not an offset (LIVESTRM-02) | 2 |
| `docs/features/chat.md` | 88, 207-208 | `and scroll places`, `**Following the bottom**` | a **Scroll places** bullet: anchor, fallback, cap, swipe; the After diagram of W1 | 4 |
| `dsl-client/app/(tabs)/explore.tsx` | 51 | `swipe left and` | one end-user sentence: each channel keeps your place when you switch away and back | 4 |
| `docs/game/chat-panes.md` (this repo) | 124 | `per-channel tab markers in chat-view-store.ts` | checked, no change: it names the store only for unread markers | 4 |

## Edge cases

| Id | Classifier | Condition | Required behaviour | Covered by |
|---|---|---|---|---|
| L2 | LIVESTRM-02 | The player leaves a view scrolled up; while away the 500 cap drops oldest rows and new rows arrive | coming back targets the saved anchor row, not the old pixel offset | Phase 2: `chat-scroll-place-test` (anchor found → its current index), `ChatScreen-test` (scrollToIndex called with the anchor's new index after >500 appends) |
| E1 | - | The anchor row was dropped by the cap | open at the oldest remaining row (index 0) | Phase 2: both test files |
| E2 | - | The player was at the bottom | follow the bottom; no index scroll | Phase 2: helper test; existing `ChatScreen-test` E12 assertion stays green |
| E3 | - | No anchor was recorded (viewability had not reported yet, or a place saved before this change) | clamped offset restore, as today | Phase 2: helper test (`kind: 'offset'`), existing clamp assertion |
| E4 | - | `scrollToIndex` targets a row not yet measured | `onScrollToIndexFailed` scrolls to average height × index and retries once on the next frame; a drag in between drops the retry; the frame is cancelled on unmount | Phase 2: `ChatScreen-test` calls `onScrollToIndexFailed` and asserts the offset and one retry; a drag before the frame asserts no retry |
| E5 | - | `onViewableItemsChanged` must not change identity between renders (React Native throws "Changing onViewableItemsChanged on the fly is not supported") | the callback and config are created once (`useRef` / hoisted) | Phase 2: `ChatScreen-test` asserts the prop is the same function across a re-render |
| E6 | - | The view is emptied (Clear) | places are forgotten (existing `resetChatFeedState`), the new place type included | Phase 2: `chat-view-store-test` |
| E7 | POINTER-06 | A list drag began (native touch slop) in the touch the swipe then claimed | the place from before that touch is saved, not the half-dragged one | Phase 3 (only if Phase 1 confirms): `ChatScreen-test` |
| E8 | - | Window size or layout changes mid-view | places kept (existing E10 test) | Phases 2-4: existing test stays green |
| E9 | - | Reduce motion: the swipe switches in place | same save and restore | Phase 3 or 4: a `ChatScreen-test` case with reduce motion on |
| E10 | - | Memory: the user's question | one small record per visited view (id string, number, flag); no extra list mounted; no message objects held | Phase 2: `chat-view-store-test` asserts the saved place holds only those fields; Phase 4 records the reasoning in the developer doc |
| P4 | POINTER-04 | The swipe over the vertically scrolling history | thresholds and claim rules unchanged | Phases 3-4: `hooks/__tests__/useChannelSwipe-test.ts` stays green, unchanged |
| L1 | LIVESTRM-01 | The capped chat store | cap and listener unchanged; the anchor is an id, never a message | Phase 2: review + E10 test |
| T1 | TESTENV-01 | Emulator runs in Phases 1 and 4 | `session.mjs` preflight prints the dev origins before sign-in; refuse otherwise | Phases 1, 4: preflight output recorded in `test-results.md` |

Classifiers not applicable:
- POINTER-01: no pointer capture; React Native gesture handler, not DOM pointer events.
- POINTER-02: the swipe reads the end event's translation already; this plan does not change it.
- POINTER-03: no mouse wheel handling.
- POINTER-05: the tab strip's own scrolling is not changed.
- TESTENV-02: no fixture from the dev stack is committed.
- UNREAD-01, UNREAD-02: the restore does not change seen markers or the unread store.

## Verification toolbox

Run from `C:/Users/mfkol/Projects/ShatteredArchive-Mobile-Apps`:

- Tests (one package, serial): `pnpm -C dsl-client test -- --runInBand 2>&1 | grep -E "Tests:|Test Suites:|FAIL|✕"`
- Focused: `pnpm -C dsl-client test -- --runInBand chat-scroll-place ChatScreen chat-view-store useChannelSwipe`
- Coverage of new code: `pnpm -C dsl-client test -- --runInBand --coverage --collectCoverageFrom="features/chat/chat-scroll-place.ts" --collectCoverageFrom="app/(tabs)/chat.tsx" chat-scroll-place ChatScreen`
- Typecheck (no script exists): `pnpm -C dsl-client exec tsc --noEmit`
- Lint: `pnpm -C dsl-client lint`
- No build script for a unit phase; the app build is the emulator run below.
- Emulator (per `docs/claude/emulator-testing.md`, this repo): `node C:/Users/mfkol/Projects/Shattered-AI/tools/mobile-test/session.mjs up --planned-phase`,
  then `signin`, then `down --reset`. Screenshots via the tool; names `phase-01_swipe-jump-before.png`, `phase-04_swipe-place-kept.png`,
  final `showcase_01_swipe-place-kept.png`.
- Doc impact (this repo): `node scripts/check-doc-impact.mjs .ai-plans/proposed/2026-12-21_mobile-chat-remember-scroll-per-tab`
- No API changes: no API check in any phase.

## Phases

### [x] Phase 1 — Reproduce and name the cause
Goal:        the owner's swipe jump is reproduced (or shown absent) on a build of the current branch, and each hypothesis is marked confirmed or ruled out
Depends on:  nothing
Workflow:    none (no code change)

Work
- [x] 1.1 (2026-12-22: owner says installed after 2026-12-04) Record the installed phone build's version/commit if the owner can read it (Settings or the store listing); note whether it predates `3a52657` (2026-12-04, the restore rewrite) (scope U1).
- [x] 1.2 (2026-12-22, by the owner's phone check per A2) Emulator: `session.mjs up --planned-phase`, `signin` (T1). Fill a channel and All past a screen of history (local Simulacrum or dev game server). deferred: no dev stack or working test tool on this machine (A2); the owner checks on the phone at sign-off.
- [x] 1.3 (2026-12-22, amended: see A2, reproduced in a temporary jest test, no screenshots) Reproduce four cases and record each in `test-results.md` with a screenshot: (a) tab tap away and back while scrolled up, no new lines; (b) the same by swipe; (c) swipe with new lines arriving while away; (d) swipe while at the bottom with a slight vertical drift at the start of the swipe.
- [x] 1.4 (2026-12-22, amended: see A2, shown from ReactScrollView.kt:593 and the temporary test) For case (d), log (temporary, not committed) whether `onScrollBeginDrag` and `onScrollEndDrag` fire on the history when the swipe claims the touch, and the saved place; remove the log before the exit gate.
- [x] 1.5 (2026-12-22: H5 and H2 confirmed, U1 ruled out) Write the verdict: H5/LIVESTRM-02 (new lines or cap while away) confirmed or not; H2/E7 (drag begun in the swipe's touch) confirmed or not; build age (U1). If neither explains the owner's case, stop and add a plan amendment before Phase 2.
- [x] 1.6 Tests: None - investigation only, no code change.
- [x] 1.7 Docs and indexes: None - findings go to `test-results.md`.

Sign-off
- [x] 1.S Exit gate verified and recorded in test-results.md (2026-12-22; `session.mjs` not run, A2): no code changed (`git status` of the mobile repo shows no new change from this phase) · existing tests green · `session.mjs down --reset` ran · verdict recorded

State on exit: the cause is known; Phase 3 is either required or closed by amendment.

### [x] Phase 2 — Restore to the row, not the pixel offset (LIVESTRM-02)
Goal:        a saved place restores to the same message row after new lines and cap trimming, with the old offset as fallback
Depends on:  Phase 1
Workflow:    W1

Work
- [x] 2.1 (2026-12-22) `dsl-client/features/chat/chat-view-store.ts:16` (`export interface ScrollPlace`): add `anchorId?: string`.
- [x] 2.2 (2026-12-22) New `dsl-client/features/chat/chat-scroll-place.ts`: `scrollRestoreTarget(place, ids)` returns bottom when `atBottom`, the anchor's index when found, 0 when an anchor was saved but is gone (E1), the offset otherwise (E3).
- [x] 2.3 (2026-12-22, amended: see A3) `dsl-client/app/(tabs)/chat.tsx:54-55` (`MAINTAIN_POSITION`): hoist `VIEWABILITY`. At 239-291: a `firstVisibleIdRef` fed by a once-created `onViewableItemsChanged` (E5); `saveScroll(previous, { offset, atBottom, anchorId })`; `restoreScroll` uses `scrollRestoreTarget` over `shown` ids and calls `scrollToIndex({ index, viewPosition: 0, animated: false })` for an index target, the clamped `scrollToOffset` for an offset target.
- [x] 2.4 (2026-12-22) `chat.tsx:474-500` (keyed FlatList): pass `onViewableItemsChanged`, `viewabilityConfig`, `onScrollToIndexFailed` (scroll to `averageItemLength * index`, retry once on the next frame unless a drag began; cancel the frame on unmount) (E4).
- [x] 2.5 (2026-12-22) Tests: new `features/chat/__tests__/chat-scroll-place-test.ts` (bottom; anchor found at a new index after rows were dropped and added; anchor gone → 0; no anchor → offset; empty ids). `ChatScreen-test.tsx` (extend the case at 566): leave OOC scrolled up with a reported first visible row, append past 500 while on gossip, come back, assert `scrollToIndex` with the row's new index (L2); anchor dropped → index 0 (E1); at-bottom still follows (E2); `onScrollToIndexFailed` → offset then one retry, a drag cancels the retry (E4); `onViewableItemsChanged` identity stable across a re-render (E5). `chat-view-store-test.ts`: a place with `anchorId` round-trips, holds only `offset`, `atBottom`, `anchorId` (E10), and is cleared with the chat (E6).
- [x] 2.6 (2026-12-22) Docs and indexes: `dsl-client/app/(tabs)/.annotated` (the "Each view keeps its scroll place" sentence), `dsl-client/features/chat/.annotated` (new module entry: anchor, not offset, LIVESTRM-02). Developer and end-user docs land in Phase 4 together with Phase 3's outcome.

Sign-off
- [x] 2.S Exit gate verified and recorded in test-results.md (2026-12-22): typecheck · lint · all `dsl-client` tests (a failing test is fixed now, even if this phase did not write it) · coverage of `chat-scroll-place.ts` 100% branches and every new branch in `chat.tsx` executed · the After diagram's index, fallback and bottom paths match the behaviour as built

State on exit: tab taps and swipes restore to the row; the swipe-drag case (if real) is not yet handled; docs not yet updated.

### [x] Phase 3 — Keep the pre-touch place when the swipe takes a list drag (conditional on Phase 1)
Goal:        a swipe that starts with a slight vertical drift does not save a half-dragged place or drop the at-bottom state
Depends on:  Phase 2; runs only if Phase 1.5 confirmed H2. Otherwise each box below is marked `deferred: not needed, Phase 1 ruled out H2` and an amendment closes the phase.
Workflow:    W1 (branch P, Q)

Work
- [x] 3.1 (2026-12-22, amended: see A4) `chat.tsx:293` (`const onScrollBeginDrag`): before changing state, keep `{ offset: lastOffsetRef, atBottom: isAtBottomRef, anchorId: firstVisibleIdRef }` in a `preTouchPlaceRef`; `chat.tsx:324` (`const onScrollEndDrag`) and the momentum end clear it only when the drag ended normally.
- [x] 3.2 (2026-12-22, amended: see A4, no wrapper: any view change with the drag still open uses the pre-drag place) `chat.tsx:113-114`: wrap `selectView` for the swipe so the switch is marked as from a swipe; the view effect (`saveScroll(previous`) saves `preTouchPlaceRef` instead of the live values when the switch came from a swipe during a drag that began in the same touch, then clears both.
- [x] 3.3 (2026-12-22) Tests: `ChatScreen-test.tsx` near 535: at the bottom, `onScrollBeginDrag`, `onScroll` up by a few px, swipe end selects the next view, back → follows the bottom (E7); scrolled up: the saved anchor is the pre-touch one; reduce motion on: same result (E9); a normal tab tap after a finished drag saves the live place (no regression). `useChannelSwipe-test.ts` unchanged and green (P4).
- [x] 3.4 (2026-12-22) Docs and indexes: `dsl-client/app/(tabs)/.annotated` (the swipe rule and why).

Sign-off
- [x] 3.S Exit gate verified and recorded in test-results.md (2026-12-22): typecheck · lint · all `dsl-client` tests · every new branch executed · the After diagram's P/Q branch matches the behaviour as built

State on exit: both causes handled; docs not yet updated.

### [x] Phase 4 — Docs, full checks and the emulator proof
Goal:        the fix is documented for developers and players and proven on the emulator by the owner's swipe case
Depends on:  Phases 2-3
Workflow:    W1

Work
- [x] 4.1 (2026-12-22, amended: see A5) `docs/features/chat.md:88` and `:207` (`**Following the bottom**`): add a **Scroll places** bullet (anchor row, fallback, cap, the swipe rule if Phase 3 ran, the memory note E10) and the W1 After diagram.
- [x] 4.2 (2026-12-22) `dsl-client/app/(tabs)/explore.tsx:51` (`swipe left and`): one end-user sentence: each channel keeps your place when you switch away and back.
- [x] 4.3 (2026-12-22) `docs/game/chat-panes.md:124` (this repo): checked, no change; recorded in `test-results.md`.
- [x] 4.4 (2026-12-22) Tests: full `dsl-client` suite with coverage of the touched files; no new test unless a gap shows (E8, E9 confirmed green).
- [x] 4.5 (2026-12-22, by the owner's phone check per A2; no emulator shots) UI check on the emulator (T1): repeat Phase 1's cases (a)-(d); each returns to the same row (or follows the bottom). Shots `phase-04_swipe-place-kept.png` and the showcase `showcase_01_swipe-place-kept.png`; `session.mjs down --reset`. deferred: no emulator or dev stack on this machine (A2); the owner checks the swipe case on the phone at sign-off.
- [x] 4.6 (2026-12-22) Docs and indexes: refresh `dsl-client/features/chat/.ai-context` only if the store contract wording there changed; run the doc-impact check and resolve every line.

Sign-off
- [x] 4.S Exit gate verified and recorded in test-results.md (2026-12-22; the UI check part is deferred with 4.5, A2): typecheck · lint · all `dsl-client` tests · coverage of new code · UI check done · the doc-impact check reports 0 unresolved · the After diagram in `docs/features/chat.md` matches the behaviour as built

State on exit: done, ready for the owner's sign-off on a phone build.

## Risks and rollback

- `scrollToIndex` with variable-height wrapped rows can land a row or so off until rows are measured; E4's fallback and retry bound it, and the
  offset path remains. If it proves worse on a device, rollback is to restore the offset path only (revert Phase 2's `chat.tsx` edits; the
  store field is optional and harmless).
- Changes to the follow-the-bottom code can bring back F19/F20 or the 2026-12-04 blank-view issue; the existing `ChatScreen-test` cases for
  them must stay green, and the emulator run checks a full All list.
- The installed phone build may simply predate the current code (U1); Phase 1 settles it before code changes.
- Rollback for the whole item: revert the phase commits in the mobile repo; no stored data or migration is involved.

## Plan amendments

- **A1 (2026-12-22, minor, toolbox).** Original: `pnpm -C dsl-client test -- --runInBand ...`. Changed: run from `dsl-client` as
  `pnpm test --runInBand [pattern]` (the original printed no jest summary in this shell). Same for focused runs and coverage
  (`pnpm test --runInBand --coverage --collectCoverageFrom=...`). No wider impact.
- **A2 (2026-12-22, significant, approved by user 2026-12-22).** Original: Phase 1 reproduces on emulator-5554 through `session.mjs`, and
  Phase 4.5 proves the fix there with screenshots. Changed: the tool reads `C:\Projects\ShatteredArchive\...` (not present on this machine) and
  Docker is not installed, so there is no dev stack, sign-in or chat lines. The owner chose to reproduce in unit tests on the real Chat
  screen code; the emulator steps (1.2, 4.5) stay unticked with a `deferred:` note and the owner checks the swipe case on the phone at
  sign-off. Wider impact: no showcase screenshot unless the stack becomes available; T1 (TESTENV-01) is not exercised in this item.
- **A3 (2026-12-22, minor, Phase 2.3).** Original: a once-created `onViewableItemsChanged` held in `useRef`. Changed: `useCallback` with no
  dependencies (same stable identity, E5; avoids reading a ref during render). This React Native version exports the token type as
  `ListViewToken` (`item: any`, `index: number | undefined`); the row id is taken from the token's `key` (the keyExtractor value). The rows'
  ids reach the restore through a ref synced in `useLayoutEffect`, and `restoreScroll` takes the pending place as a parameter. One defensive
  arm stays unexecuted: `chat.tsx:294` (`target.kind === 'bottom'`, only for an empty list, which is never drawn). No wider impact.
- **A4 (2026-12-22, minor, Phase 3.1-3.2).** Original: wrap `selectView` for the swipe to mark a swipe switch, and save the pre-touch place
  only for a switch from a swipe. Changed: no wrapper; the view effect saves the place kept at `onScrollBeginDrag` whenever the view changes
  while a list drag is still open (`draggingRef`). A drag that ended normally is closed before any switch, and the only way a drag stays open
  across a switch is a gesture that claimed its touch (Android sends no drag end on cancel, `ReactScrollView.kt:593`). Same behaviour, one
  call path fewer; `useChannelSwipe.ts` and its tests are untouched (P4). No wider impact.
- **A5 (2026-12-22, minor, Phase 4.1).** Original: a new **Scroll places** bullet at `docs/features/chat.md:88` / `:207`. Changed: the doc
  already had a "Scroll place per view" bullet (`chat.md:231`); it was extended there (row anchor, fallback, cap, the swipe that cuts a drag
  short, memory), and the W1 After diagram went into the doc's own Workflows section as "Leaving a view and coming back", drawn as built
  (A4: no swipe marker). No wider impact.
- **A6 (2026-12-22, after code review, owner asked for the fix).** Original: an unrendered row was retried once on the next frame (E4), and the
  saved place of a restored view was the list's own first visible row. Changed: the row is retried on the following frames up to
  `INDEX_RESTORE_TRIES` (8), and until the player scrolls (or jumps to the newest lines) the place is the row the restore went to
  (`restoredAnchorRef`), because a report before the restore landed named the oldest rows and a quick pass saved the wrong row. Five tests added
  in `ChatScreen-test.tsx`, the E4 test updated; `docs/features/chat.md` and `app/(tabs)/.annotated` updated. No contract changed.
- **A7 (2026-12-22, after the owner's recording of All still jumping; approved by the owner the same day).** Original: restore with `scrollToIndex`
  and an estimate for rows not rendered yet (E3, E4, A6). Found: a new list draws its oldest rows first and climbs to the bottom in view of the
  player, and the A6 retries stop rows away. Changed: every row's height is set by `chatRowHeight` (`components/chat/ChatRow.tsx`, outside the
  Edit map) and given to the list as `getItemLayout`; the list opens at the saved row with `initialScrollIndex` and is placed exactly on its first
  content-size event. `ScrollPlace` is now `{ atBottom, anchorId?, within? }`; `scrollRestoreTarget`, the viewability callback (E5) and the retries
  are gone, so E3, E4 and E5 no longer apply. New edge cases, each with a test: rotation, both font sizes and the timestamps setting keep the row;
  a list that fits the screen; a place too close to the end for a taller screen. The After diagram in `docs/features/chat.md` shows this version.
  Wider impact: `ChatRow` is also used by the settings preview, which gets the same fixed heights.

## Progress log

- 2026-12-22 plan written; LIVESTRM-02 added to the catalog with the owner's approval.
- 2026-12-22 implementation started: item moved to active/
- 2026-12-22 Phase 1: baseline green (3866 tests); H5 and H2 confirmed in a temporary jest test and from ReactScrollView.kt:593 (A2: no emulator); U1 ruled out by the owner; 1.2 deferred to the owner's phone check.
- 2026-12-22 Phase 2: places saved with the first visible row id and restored with scrollToIndex (new chat-scroll-place.ts); 9 tests added; full suite 3875 passed; A3 recorded.
- 2026-12-22 Phase 3: the place from the start of a still-open drag is saved on a view change (E7); 4 tests added, 3 shown to fail without the fix; full suite 3879 passed; A4 recorded.
- 2026-12-22 Phase 4: developer doc and Help text updated; full suite 3879 passed; doc-impact check 0 unresolved; emulator UI check deferred to the owner (A2); POINTER-06 approved and added to the catalog. A5 recorded.
- 2026-12-22 Owner checked the swipe case on the phone (Chaos release build 1.0.0-g4a3f036-dirty, the working tree with this fix): each tab keeps its place. Signed off by the user on 2026-12-22.
- 2026-12-22 Code review: two restore bugs fixed (A6), 5 tests added, full suite 3884 passed.
- 2026-12-22 packaged for PR on 2026-12-22 (`.pr/2026-12-21_mobile-chat-remember-scroll-per-tab/`).
- 2026-12-22 Owner's recording showed All still jumping; A7 built on `fix/chat-tab-place-and-followups` with exact row heights; 4430 tests pass; not yet checked on the phone.
- 2026-12-23 Owner checked A7 on the phone (Chaos release `1.0.0-gb9b2781-dirty`): the tabs keep their place.

## Plan sign-off
- [x] (2026-12-22) Every phase above is ticked (work, sign-off and heading boxes)
- [x] (2026-12-22) `node scripts/check-doc-impact.mjs <item folder>` reports 0 unresolved
- [x] (2026-12-22) The After diagrams are in the developer doc(s) (`docs/features/chat.md`) and match the built behaviour
- [x] Owner sign-off recorded: Signed off by the user on 2026-12-22
- [x] (2026-12-23) Owner's phone check of A7: the tabs keep their place
