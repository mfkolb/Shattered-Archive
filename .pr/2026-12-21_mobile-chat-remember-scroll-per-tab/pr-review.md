# PR review: Remember the mobile Chat history scroll position per channel tab
Item: 2026-12-21_mobile-chat-remember-scroll-per-tab · Repo: `ShatteredArchive-Mobile-Apps` · Base: `origin/release/develop` (this repo's
equivalent of `release/dev`) · Branch: `feature/responsive-channel-chat` @ 4a3f036 (work uncommitted) · Reviewed: 2026-12-22 · Verdict: READY

**Superseded in part (2026-12-22, A7).** This review covers the version before the owner's recording of All still jumping. Restoring by
`scrollToIndex` with retries, which it calls proven, did not work: its tests only checked that the scroll was requested. The scroll code has been
replaced (`tech-plan.md` A7, `summary.md`); the owner confirmed the new version on the phone on 2026-12-23. The checks below were not repeated as
a review for A7: its own results are in `test-results.md`.

The code, tests and documentation pass every check. What is left is packaging: which uncommitted files go into the commit (F1 to F3), decided by
the owner in `/pr-package`.

## Check results

| Check | Command (from `dsl-client/`) | Result |
|---|---|---|
| Lint, changed files | `pnpm exec eslint <the 7 changed ts/tsx files>` | 0 errors, 22 warnings, all on existing mock `require`/`import` lines of the two test files (lines 33-65 of `ChatScreen-test.tsx`, 2-28 of `chat-view-store-test.ts`); none on added lines |
| Lint, whole app | `pnpm lint` (`expo lint`) | 0 errors, 375 warnings, the same count as the baseline in `test-results.md` |
| Format | no `format` script in the package; the ESLint config is the rule (`docs/standards/typescript.md`, mobile section) | no formatting-only hunks in the diff |
| Type-check | `pnpm exec tsc --noEmit -p .` | clean (the package has no `typecheck` script) |
| Build | `pnpm build:apk:chaos:release` (repo root, 2026-12-22 10:58) | succeeds: the release APK of the same source with the Chaos switch on. The official variant (`pnpm build`) was not run: see Not run |
| Tests | `pnpm test --runInBand` | 231 of 231 suites, 3884 passed (rerun after the A6 code-review fixes), 3 skipped (existing), 1 snapshot; matches `test-results.md` Final state |
| Coverage | `--coverage --collectCoverageFrom` the four changed source files | `chat-scroll-place.ts` 100/100/100/100; `chat.tsx` 97.5 stmts, 93.57 branches, 94.11 funcs, 99.59 lines (uncovered: line 161, unrelated existing code); `chat-view-store.ts` 100/98.8/100/100 (159, existing); `explore.tsx` 0: the change there is one help sentence (trivial, no logic) |

Every added branch is run by a test: LIVESTRM-02 restore by row, E1 dropped row, E4 the index retry and its drag cancel, E5 the stable callback,
E7 both quick-swipe cases and the normal drag end, E9 reduced motion. Three of the E7/E9 tests were shown to fail without the fix (Phase 3).

## Findings

No blocking findings.

1. **F1 (packaging, decision): the working tree holds more than this item.** `chat.tsx` and `ChatScreen-test.tsx` also carry the earlier
   uncommitted 2026-12-04 fix (a keyed list per view, no restore give-up timer, height and gesture reset on a view change, an emptied view drops
   its pending place), with its own five tests (`describe('the Chat screen switching views (owner recording, 2026-12-04)')`). This item builds on
   it (the plan was written against it) and the owner's phone check covered both, so the two go into one commit, described together.
2. **F2 (packaging, must stay out): Chaos files are in the same tree.** `plugins/withChaosEdition.js` and its test, `features/auth/app-scheme.ts`
   and its test, `game-sso.ts`, `app.json`, `AndroidManifest.xml`, `withAndroidGradleCustomizations.js`, `.gitignore`, the root `package.json`,
   the three `scripts/*.js`, `scripts/make-chaos-keystore.js`, `docs/chaos-build.md`, and the root notes `PR-*.md` and `.gitattributes`. They are
   not part of this work and stay unstaged (owner's standing rule).
3. **F3 (packaging, second repo): the two catalog classifiers are in this repo, uncommitted.** `docs/standards/edge-cases/live-stream-views.md`
   (LIVESTRM-02), `pointer-interaction.md` (POINTER-06) and the README index rows go into a `ShatteredArchive` commit with this item's folder.
4. **F4 (note): no screenshots.** The change has no visible layout change (the list lands on the right row); the emulator shots of 1.2 and 4.5
   were replaced by the owner's phone check (A2). `screenshots/` is empty; nothing is named wrongly.
5. **F5 (note): the base.** The branch is 0 ahead and 0 behind `origin/feature/responsive-channel-chat`; whether this goes onto that branch's
   pull request or a new branch is the owner's call in `/pr-package`.

## Standards coverage

| Language | Standards file | Result |
|---|---|---|
| TypeScript / TSX | `docs/standards/typescript.md`, `shatteredarchive-mobile` section | followed: kebab-case pure logic in `features/chat/chat-scroll-place.ts`, tests in `__tests__/*-test.ts(x)`, explicit types (no `any`; `ListViewToken` from React Native), the screen stays in `app/`; no timers or run state left on unmount (`cancelIndexRetry` on unmount and on view change) |
| Markdown | repo-wide rules | `docs/features/chat.md` and the indexes follow the existing style |

Repo-wide: no new dependency, no network call or telemetry, no logging added, small diff around the existing scroll code. Indexes updated:
`app/(tabs)/.annotated`, `features/chat/.annotated`.

## Edge-case coverage

| Catalog file | Triggered | Proof |
|---|---|---|
| `live-stream-views.md` | LIVESTRM-02 (added by this work) | `ChatScreen-test.tsx` "saves the first visible row and restores to it after the cap dropped older rows" and E1 |
| `pointer-interaction.md` | POINTER-06 (added by this work) | the two E7 tests, the normal drag end, E9 |
| `test-environments.md` | the device check | done on the owner's phone with a side-by-side Chaos build; no emulator and no production sign-in by the tool |
| `unread-indicators.md` | not triggered by the diff | the diff does not touch unread state (as the plan said) |

Added classifiers: LIVESTRM-02 and POINTER-06 follow the README format (Applies when, Edge case, Required behaviour, Verify, Origin), use the
files' existing prefixes with the next free ids, update the index rows, and hold no Personal or Restricted values.

Data classification (`internal`): the diff, the item folder and its documents hold no emails, addresses, tokens, account or character names.

Documentation: `docs/features/chat.md` (mobile repo) extends "Scroll place per view" and adds the workflow "Leaving a view and coming back" with
its diagram; its file and identifier names exist in the code. End-user: the Help screen (`app/(tabs)/explore.tsx`) gains one sentence in user
terms. Work item: every phase ticked, a block per phase, Final state and Owner sign-off blocks present.

## PR template readiness

| Section / box | Status |
|---|---|
| Summary | Answerable: item.md and the plan's Goal |
| Type of change: Bug fix | Answerable: item `type: bug`, the jump the owner saw on the phone |
| Type of change: Documentation update | Answerable: `docs/features/chat.md`, the Help sentence |
| Motivation and context | Answerable: scope.md (the restore by offset was wrong once the cap dropped rows; a quick swipe left the list "scrolled up") |
| Tested: Unit tests | Answerable: 18 new tests (13 screen, 4 pure, 1 store) plus the 2026-12-04 five |
| Tested: Manual testing | Answerable: the owner's phone check, Chaos release `1.0.0-g4a3f036-dirty`, signed off 2026-12-22 |
| Tested: Integration tests | Not applicable: no service or API changed |
| Coding standards | Answerable: Standards coverage above |
| `pnpm lint` | Answerable: 0 errors (the app's `lint` script) |
| `pnpm test` (including coverage) | Answerable: this review's run |
| `pnpm build` | Gap: only the Chaos release variant was built; ticking it needs the official build, or the PR text says which variant was built |
| `pnpm typecheck` | Answerable with a note: the app has no `typecheck` script; `tsc --noEmit` is clean |
| Tests added | Answerable |
| Documentation updated | Answerable |
| Targets `release/dev` | Answerable with a note: this repo's base is `release/develop` |
| Breaking changes: none | Answerable: `ScrollPlace` gains an optional field, kept in memory only (no storage key, schema, route, config or exported API changed) |
| Additional notes | Answerable: F1 (the 2026-12-04 fix comes with it), no screenshots (F4) |

## Not run

- The official Android build (`pnpm build`, `expo run:android`): it installs on a connected device, and the only device is the owner's phone,
  which this review does not touch. The Chaos release build compiles the same source with one Gradle switch.
- Emulator checks: no dev website on this machine (A2); replaced by the owner's phone check.
