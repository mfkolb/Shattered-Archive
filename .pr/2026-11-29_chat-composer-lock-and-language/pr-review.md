# PR review: Chat composer destination lock and spoken-language support

Item: 2026-11-29_chat-composer-lock-and-language · Base: d332842 (mobile, the item's start; its PR base is `release/develop`) · Reviewed: 2026-11-30 @ 7bb31da plus the two test files below, not committed (mobile `feature/responsive-channel-chat`) · Verdict: READY

The code is in ShatteredArchive-Mobile-Apps. This repository holds the item, docs/standards changes and proposals only.

## Check results

| Check | Command | Result |
|---|---|---|
| Lint | eslint on the 48 changed `.ts`/`.tsx` files | 0 errors. 120 warnings, mostly `import/first` (93) and `no-require-imports` (21) in jest.mock test files; not separated into old and new lines |
| Format | the package has no `format` script | not run: none |
| Type-check | `tsc --noEmit` | clean |
| Build | Chaos release APK, built 2026-11-30 from the same source files | BUILD SUCCESSFUL (a local edition, not the store build) |
| Tests | `pnpm --dir dsl-client test --runInBand` | 198/198 suites, 3386 passed, 3 skipped (re-run after the fixes). Includes 12 tests that exist only in the local working tree. A clean checkout of 8ad1278 (the commit before the last) passed 195/195 with LF fixtures; on a Windows checkout 8 tests of `withFmtConstevalFix-test.js` fail on line endings, a file this work does not touch |
| Coverage of added lines | jest coverage against `git diff -U0 d332842..HEAD` | all added code covered (after the fixes) |

## Findings

Blocking (all fixed on 2026-11-30)
1. FIXED (`modules/system-ui/__tests__/chat-shortcut-test.ts`). `modules/system-ui/index.ts:69-73` (coverage): `addChatShortcutListener`, the conversion of the native event (Alt+L, direction, unread) has no test; its callers mock the module. Fix: a test with `requireOptionalNativeModule` mocked, asserting each conversion and the no-module case.
2. FIXED. `test-results.md` (work-item completeness): the Phase 11 block says "in progress" and there is no Final state block. Fix: finish the block and add Final state from this review's results.
3. FIXED (seven shots from the owner's mobile PR, one cropped to remove a player's name). `screenshots/showcase/` was empty (UI work needs showcase shots). The owner has phone screenshots; any used must not show character names (data classification).

Non-blocking
4. FIXED (`speaking-language-store-test.ts`). `features/chat/speaking-language-store.ts:162`: one uncovered added statement.
5. The plan's edge-case files do not include `unread-indicators.md` (the own-line change affects unread) or `pointer-interaction.md` (the swipe hook refactor of 7bb31da), and 7bb31da itself is not in the plan. See Edge-case coverage.
6. The web copies of `chat-classifier.ts` and `chat-display-text.ts` are now behind; their comments say the copies change together. Owner decision A13, captured in `2026-11-30_web-session-gate-quit-to-menu`.
7. `docs/features/chat.md` workflow diagrams do not show that a partial channel word alone switches on Send (F15).
8. Not verified on a device: Conclave (no member). The swipe and focus refactor of 7bb31da was checked by the owner on 2026-11-30.

## Standards coverage

TypeScript/TSX: `docs/standards/typescript.md` (mobile section). No `any` added outside tests; new modules are kebab-case in `features/<area>/`, components PascalCase; storage failures log one fixed-message `console.warn` with no user text; no network calls or new dependencies. Kotlin has no standards file (one native file changed): MISSING, the owner's to define.

## Edge-case coverage

| Catalog file | Triggered | Proof |
|---|---|---|
| message-composers | COMPOSE-01 to 06 | `ChatComposer-test.tsx`, `ChatComposer-language-test.tsx` |
| connection-lifecycle | CONNLIFE-04 | `session-gate-test.ts`, `ChatComposer-test.tsx`; owner's device check |
| command-templates | CMDTPL-02, 03 | `speak-command-test.ts` |
| mobile-screen-insets | INSET-03 | `ChatRow-test.tsx`, `ChatComposer-test.tsx` |
| game-data-privacy | PRIVNAME-01 | placeholders in tests; hashed storage key test in `speaking-language-store-test.ts` |
| unread-indicators | UNREAD-01, 02 (own lines) | own-line rule: `chat-display-text-test.ts`. Not listed in the plan |
| pointer-interaction | POINTER-04 (swipe) | existing `useChannelSwipe-test.ts` passes unchanged; owner's device check of 7bb31da, 2026-11-30 |

Classifiers added by the work: CONNLIFE-04, COMPOSE-06, CMDTPL-03, INSET-03 (owner-approved). The README index row of the last was updated. Other classifiers were not re-derived here.

## PR template readiness (`.github/PULL_REQUEST_TEMPLATE.md`)

| Section | State |
|---|---|
| Summary, Motivation and Context, Additional Notes | Answerable (item.md, tech-plan.md) |
| Type of Change | Answerable: feature, docs |
| How Has This Been Tested | Unit tests: Answerable. Manual: Answerable, the owner's device findings F1-F17 and the 7bb31da check. Integration: none |
| I ran `pnpm lint` | Answerable: 0 errors; it covers part of the app, so the changed files were also linted directly (0 errors) |
| I ran `pnpm test` (including coverage) | Answerable |
| I ran `pnpm build` | Gap this review does not close: only the local Chaos edition was built, not the store build |
| I ran `pnpm typecheck` | Answerable: `tsc --noEmit`; the package has no such script |
| Tests added, documentation updated | Answerable |
| Targets `release/dev` | Not for the mobile code (`release/develop`). True of PR 195 here, which holds documents only |
| Breaking Changes | Answerable: storage keys are additive (`chat:settings`, `chat:languages:*`); no route or dependency change |

## Not run

Format (no script); integration tests (none); iOS; a store (non-Chaos) build; `/code-review`.
