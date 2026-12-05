# Test results: Mobile docs catch up with the Hardware keyboard features switch

## Baseline (2026-12-04)
Mobile `feature/responsive-channel-chat` @ 3a52657, in the owner's checkout (19 uncommitted local-only build files present, none in the Edit map).
Commands (in `dsl-client`): `node node_modules/typescript/bin/tsc --noEmit` · `pnpm lint` · `pnpm test --runInBand`
Results: typecheck OK · lint 0 errors (375 warnings) · tests 230/230 suites, 3862 passed, 3 skipped.
The 8 `withFmtConstevalFix-test.js` failures named in the plan's Risks do not occur in this checkout (its fixtures are already LF), so no
Phase 0 is needed.

## Phase 1 — Help says what the switch gates (2026-12-04)
Commands (in `dsl-client`): `node node_modules/typescript/bin/tsc --noEmit` · `node node_modules/eslint/bin/eslint.js --quiet "app/(tabs)/explore.tsx"` ·
`pnpm lint` · `pnpm test --runInBand`
Results: build n/a (text) · typecheck OK · lint OK (eslint on the file 0 errors; `expo lint` 0 errors, 375 warnings as at baseline) · tests 230/230
suites, 3862 passed, 3 skipped · coverage n/a (no logic).
Tests added/updated: none (text only, within an existing `ThemedText`; precedent: the chat item's second review).
Edge cases covered: E1 (the paragraph names the switch for the focus, the Alt keys and Ctrl+Tab, and the connected keyboard for the focus;
checked against `chat-key-shortcuts.ts:40` and `_layout.tsx:93-101`) · E2 (no apostrophe added; `→` renders as text; eslint 0 errors) · E3 (off:
"these keys go to the game as you type them", matching `_layout.tsx:99` and `docs/screenshots/README.md:106`) · E5 (re-read 104-117 before editing;
no GMCP-hint text there yet).
Classifiers proposed / approved / declined: none.
API: none in this phase. Incremental screenshots: none (text-only).
Docs: end-user doc = in-app Help (`dsl-client/app/(tabs)/explore.tsx`) · index `dsl-client/app/(tabs)/.annotated` (`/explore.tsx`: the keyboard
paragraph changes together with the Settings `hardware-keyboard-row`).
Skipped verification: UI check and test, trivial: Help text only.

## Phase 2 — Developer docs and indexes match the switch (2026-12-04)
Changed: `docs/features/chat.md` (focus F24; Channel keys), `docs/features/play-connection.md` (suggestion strip now `useHardwareKeyboardFeatures()`;
the switch and the four things it gates), `docs/features/play-layout.md` (gotcha: only with the switch on), `docs/reference/mobile.md`
(`ChatComposer` row), `dsl-client/components/chat/.annotated` (F24 focus needs the switch).
Results: Markdown and index text only; the Phase 1 run above (typecheck, lint, 230/230 suites) was taken with these files already edited, and no
`.ts`/`.tsx` file changed after it.
Tests added/updated: none - doc-only.
Edge cases covered: E1 (each changed sentence checked against the plan's Workflows table; `hud-types.ts:98,118` `hardwareKeyboardFeatures`
default false; `PlainTextInput` is used by 13 component/screen files, so the doc says "every text field built on" it, not "all text fields") ·
E4 (`git status --short` before/after differs only by the 7 Edit-map files) · E6 (changed lines scanned: no names, emails or private values).
Docs checked, still accurate:
- `CLAUDE.md` (mobile, line 51): checked, still accurate: a tree label for `explore.tsx`.
- `dsl-client/hooks/.annotated` (line 28): checked, still accurate: already describes "connected AND switched on in Settings".
- `docs/screenshots/README.md` (34, 93, 106): checked, still accurate: already describes the switch.
Unrelated changes in the same working tree (local-only build files, not part of this item and never committed with it):
- `CLAUDE.md`: unrelated change: local-only build files (`build-android.js`, `build-apk.js`, `deploy-apk.js` are named there; this item does not touch them)
- `docs/development.md`: unrelated change: local-only build files
- `docs/native-customizations.md`: unrelated change: local-only build files
- `docs/playstore/release-prep.md`: unrelated change: local-only build files
- `docs/store-submission.md`: unrelated change: local-only build files
- repo root (`./`): unrelated change: local-only build files
- `dsl-client/android/app/`: unrelated change: local-only build files
- `dsl-client/features/auth/`: unrelated change: local-only build files
- `dsl-client/plugins/`: unrelated change: local-only build files
- `scripts/`: unrelated change: local-only build files

## Final state (2026-12-04)
Mobile `feature/responsive-channel-chat` @ 3a52657 plus 7 uncommitted text changes: `dsl-client/app/(tabs)/explore.tsx`, `dsl-client/app/(tabs)/.annotated`,
`docs/features/chat.md`, `docs/features/play-connection.md`, `docs/features/play-layout.md`, `docs/reference/mobile.md`, `dsl-client/components/chat/.annotated`.
`dsl-client`: typecheck OK · eslint on `explore.tsx` 0 errors · `expo lint` 0 errors · `pnpm test --runInBand` 230/230 suites, 3862 passed, 3 skipped ·
coverage n/a (no logic changed).
Doc impact: `doc impact: 0 doc(s) naming a changed file and 0 folder index(es) unresolved (11 already recorded)`.
Screenshots: none (Help text only; no incremental or showcase shots).
Not done here: the commit on PR 15's branch (owner's call; stage only the 7 files above), `docs/standards/kotlin.md` (deferred by the owner).

## Review fixes (2026-12-04)
`/pr-review` Findings 1 and 2: two sentences reworded (`explore.tsx` Help, `docs/features/play-connection.md:73`). `tsc --noEmit` clean, eslint on
`explore.tsx` 0 errors. Skipped verification: trivial, text only.
