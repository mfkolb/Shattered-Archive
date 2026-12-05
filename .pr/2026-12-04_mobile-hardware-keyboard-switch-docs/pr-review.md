# PR review: Mobile docs catch up with the Hardware keyboard features switch
Item: 2026-12-04_mobile-hardware-keyboard-switch-docs · Base: PR 15 branch `feature/responsive-channel-chat` (its own base `release/develop`) ·
Reviewed: 2026-12-04 @ 3a52657 plus 7 uncommitted text files · Verdict: READY (after fixes, see "Fixes after review")

The work is a commit on PR 15's branch (scope decision 1), so the diff reviewed is the 7 uncommitted Edit-map files against 3a52657, which is
also `origin/feature/responsive-channel-chat` (no remote drift). The other 19 uncommitted files in the checkout are local-only build files,
not part of this work.

## Check results

| Check | Command (in `dsl-client`) | Result |
|---|---|---|
| Lint | `node node_modules/eslint/bin/eslint.js "app/(tabs)/explore.tsx"` | 0 errors, 0 warnings |
| Lint (app) | `pnpm lint` (Phase 1 gate, same files) | 0 errors, 375 warnings (baseline count, none in the changed lines) |
| Format | no `format` script in `dsl-client/package.json` | not run: no formatter; the diff keeps the surrounding wrapping |
| Type-check | `node node_modules/typescript/bin/tsc --noEmit` | clean |
| Build | no `build` script; Help is JSX text | not run: nothing to build for text (type-check stands in) |
| Tests | `pnpm test --runInBand` | 230/230 suites, 3862 passed, 3 skipped (matches test-results.md) |
| Coverage | n/a | no logic added: one JSX text node and Markdown |

## Findings

Blocking
1. `dsl-client/app/(tabs)/explore.tsx:118-119` · accuracy of end-user docs (plan E3) · "while it is off these keys go to the game as you
   type them". On the Chat tab the message field has focus, so with the switch off Alt+Up/Down move the cursor in that field and Alt+L
   reaches the field, not the game (`chat-key-shortcuts.ts:40`: no listener, so the key travels on to the focused view; `docs/features/chat.md`
   now says "a text field and the game get them as typed"). · Fix: "while it is off the app leaves these keys alone."

Non-blocking
2. `docs/features/play-connection.md:73` · accuracy · "the on-screen keyboard is used even when the device reports a hardware one"
   overstates what the app controls: the switch only drops `showSoftInputOnFocus={false}` (`PlainTextInput.tsx:17`, `AnsiViewer.tsx:366`);
   whether Android then shows the on-screen keyboard with a physical one attached is the device's own setting. · Fix: "the app no longer
   holds the on-screen keyboard back (`showSoftInputOnFocus`)".
3. `dsl-client/app/(tabs)/explore.tsx:113-119` · completeness (pre-existing, nit) · Help names Ctrl+Tab but not Ctrl+Shift+Tab, Ctrl+1..5 or
   Ctrl+9, which the Settings row and `_layout.tsx:93` list. Out of this item's scope; mention only.

## Standards coverage

- TSX → `docs/standards/typescript.md` (Formatting and lint; Testing; shatteredarchive-mobile): followed. No apostrophe added unescaped.
- Markdown → `CLAUDE.md` index rule and data classification: followed; both index notes add only change-together context.
- Kotlin: not in the diff. `docs/standards/kotlin.md` is still missing and cited twice in the mobile repo; deferred by the owner.

## Edge-case coverage

- `persisted-settings-and-defaults.md` (SETTINGS-01..07): none triggered: no settings code in the diff.
- `message-composers.md` (COMPOSE-01..06): none triggered: only text about focus and keys.
- Plan rows: E1 proven (each sentence checked against the code, test-results.md Phase 2) · E2 proven (eslint 0) · E3 proven after the fix (Finding 1) ·
  E4 proven (status diff = 7 files) · E5 proven · E6 proven (no names in the changed lines).
- Classifiers added: none. Proposed: none.

Data classification: no Personal or Restricted values in the diff, the item folder or its documents; the item has no screenshots.

Work-item completeness: both phases `[x]`, a block per phase and a Final state in test-results.md, no UI shots (text only, stated).

## PR template readiness

As a commit on PR 15, these feed PR 15's existing body (`.pr/2026-11-29_chat-composer-lock-and-language/PR_BODY.md`) rather than a new PR.

| Section / box | Status |
|---|---|
| Summary | Answerable: Help and four developer docs say which keyboard features need the Settings switch |
| Type: Documentation update | Answerable |
| Motivation and Context | Answerable: item.md (players read keys in Help that do nothing with the default switch) |
| Unit tests | Answerable: none added (text only); full suite 230/230 passed |
| Manual testing | Gap: the new Help text has not been looked at in the app; viewing Help on the phone or emulator closes it |
| My code follows the project's coding standards | Answerable (Standards coverage) |
| I ran `pnpm lint` | Answerable: 0 errors |
| I ran `pnpm test` (including coverage) | Answerable: tests yes; coverage n/a, no logic |
| I ran `pnpm build` | Gap that review cannot close: no build script for text; the local APK built earlier today predates this change |
| I ran `pnpm typecheck` | Answerable: `tsc --noEmit` clean |
| I have added or updated tests | Answerable: none needed (text only) |
| I have updated documentation | Answerable: Help and four developer docs, Finding 1 fixed |
| Targets `release/dev` | Answerable with a note: PR 15 targets `release/develop`, the mobile repo's equivalent |
| Breaking changes: none | Answerable: no code, API, storage key or config change |

## Not run

- Format: no formatter script in the package.
- Build: no build step for text; no APK built with these files.
- Coverage: no logic changed.

## Fixes after review (2026-12-04, approved by the owner)
- Finding 1 fixed: `explore.tsx:118-119` now ends "while it is off the app leaves these keys alone."
- Finding 2 fixed: `play-connection.md:73` now says the app leaves the keys to the focused field and the game and no longer holds the on-screen
  keyboard back (`showSoftInputOnFocus`); whether Android shows it with a physical keyboard is the device's own setting.
- Finding 3 left as is (pre-existing, out of scope).
- Re-run: `tsc --noEmit` clean · eslint on `explore.tsx` 0 errors. Text only, no test change; the full suite (230/230) ran on the same code
  minus these two sentences. Working tree: still the 7 Edit-map files plus the 19 local-only build files.
- Template gaps that remain for the owner: Manual testing (view the Help in the app) and `pnpm build` (no build for text).
