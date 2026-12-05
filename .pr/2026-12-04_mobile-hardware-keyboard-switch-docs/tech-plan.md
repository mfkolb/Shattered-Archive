# Tech plan: Mobile docs catch up with the Hardware keyboard features switch

Item: item.md · Scope: scope.md · Planned against: mobile `feature/responsive-channel-chat` @ 3a52657 (records: `feature/responsive-channel-chat` @ 54df326) · Date: 2026-12-04
Standards: docs/standards/typescript.md (Formatting and lint; Testing; shatteredarchive-mobile) · Data classification: internal
Edge-case catalog: docs/standards/edge-cases/persisted-settings-and-defaults.md, docs/standards/edge-cases/message-composers.md · Classifiers added (user-approved): none

## Goal

Every place in the mobile Help and developer docs that describes the hardware-keyboard behaviour says it needs Settings → Screen →
**Hardware keyboard features** (off by default), matching the code at 3a52657. The change lands as a commit on PR 15's branch (scope
decision 1). `docs/standards/kotlin.md` is deferred by the owner (scope decision 2): the two references to it are left as they are.

## Out of scope

- Any code change to the switch or what it gates; screenshots (the README already lists the switch shots).
- `docs/standards/kotlin.md` and the two references to it (`dsl-client/modules/system-ui/.annotated:7`, `ChatShortcutDecisionTest.kt:9`).
- The GMCP-off hint item, which also edits the Help Chat section.

## Workflows (before and after)

No workflow changes: documentation and Help text only; the behaviour was already built in 3a52657.

What the docs must describe (read this session at 3a52657, the facts every edit is checked against):

| Behaviour | Needs the switch | Also needs a connected keyboard | Where in code |
|---|---|---|---|
| Ctrl+Tab / Ctrl+Shift+Tab / Ctrl+1..5 / Ctrl+9 switch tabs | yes | keys only come from one | `app/(tabs)/_layout.tsx:93` (`useTabShortcuts`, `followHardwareKeyboardFeatures`) |
| Chat Alt+Up/Down, Alt+Shift+Up/Down, Alt+L | yes, and the Chat tab in front | keys only come from one | `features/chat/chat-key-shortcuts.ts:36-58` (line 40) (`followChatKeyShortcuts`, `wanted = featuresOn && isChatTabFocused()`) |
| Text fields hide the suggestion strip | yes | yes | `components/ui/PlainTextInput.tsx:30` via `hooks/useHardwareKeyboardFeatures.ts:9-14` |
| Play and Chat put the cursor in their input | yes | yes | `components/AnsiViewer.tsx:78`, `hooks/useHardwareKeyboardFocus.ts:24` |

With the switch off the native module has no listener, so the keys reach the game and the focused field untouched (`_layout.tsx:99`
comment; `docs/screenshots/README.md:106`), and the on-screen keyboard rises even when the device reports a hardware keyboard
(`docs/screenshots/README.md:93`). The Settings row's own text: `app/(tabs)/settings.tsx:410-415`.

## Standards applied

- TSX (`explore.tsx`): Formatting and lint = the app's `lint` script and ESLint config (`typescript.md`, shatteredarchive-mobile). JSX text
  escapes apostrophes as `&apos;` (as `explore.tsx:108` already does).
- Testing: a Help sentence is text-only; the precedent is the chat item's second review (`.pr/2026-11-29_chat-composer-lock-and-language/test-results.md`,
  "Skipped verification: no test for a Help sentence (trivial: text only)"). No new test; the full suite still runs.
- Markdown follows the data-classification rules: placeholders, no character names.

## Edit map

Mobile repo, paths from its root, lines at 3a52657.

| File | Line(s) | Anchor | Change | Phase |
|---|---|---|---|---|
| `dsl-client/app/(tabs)/explore.tsx` | 112-117 | `With a keyboard attached, the message box is ready` | Say the box takes focus and the keys work with Settings → Screen → Hardware keyboard features on; with it off the keys go to the game; Ctrl+Tab also needs it | 1 |
| `dsl-client/app/(tabs)/.annotated` | 12-13 | `/explore.tsx` | Add the change-together pair: the keyboard paragraph follows the Settings row `hardware-keyboard-row` (`settings.tsx:410`) | 1 |
| `docs/features/chat.md` | 157-160 | `With a hardware keyboard the message` | Focus needs the switch on as well as a keyboard (`useHardwareKeyboardFeatures`) | 2 |
| `docs/features/chat.md` | 222-228 | `**Channel keys**` / `followChatKeyShortcuts` (started by the Chat screen) listens only while the Chat tab is in front` | Listens only while the Chat tab is in front AND the switch is on (`followHardwareKeyboardFeatures`) | 2 |
| `docs/features/play-connection.md` | 73 | `only while \`useHardwareKeyboard()\` (same native module) reports a physical keyboard` | Now `useHardwareKeyboardFeatures()`: a keyboard connected AND the switch on; add one sentence naming the switch, its place (Settings → Screen, Android) and the four things it gates | 2 |
| `docs/features/play-layout.md` | 89-90 | `A hardware keyboard (an emulator's default) means` | Only with the switch on; off (the default) the on-screen keyboard rises | 2 |
| `docs/reference/mobile.md` | 59 | `with a hardware keyboard it takes focus like the Play input` | Add "and Hardware keyboard features on" | 2 |
| `dsl-client/components/chat/.annotated` | 10 | `Focus with a hardware keyboard comes from hooks/useHardwareKeyboardFocus (F24)` | Add: only while Settings → Hardware keyboard features is on (`useHardwareKeyboardFeatures`) | 2 |
| `CLAUDE.md` (mobile) | 51 | `explore.tsx ← Help/explore screen` | Checked, still accurate (a tree label); record in test-results.md | 2 |
| `dsl-client/hooks/.annotated` | 28 | `Connected AND switched on in Settings` | Checked, already describes the switch; no change | 2 |
| `docs/screenshots/README.md` | 34, 93, 106 | `Hardware keyboard features` | Checked, already correct; no change | 2 |

Documentation impact, run on this Edit map (`check-doc-impact.mjs ... --files <the six changed files>`): `DOC CLAUDE.md <- explore.tsx`
(row above: still accurate) and `INDEX dsl-client/app/(tabs)/` (row above: Phase 1). No other hits.

Developer docs touched: `docs/features/chat.md`, `play-connection.md`, `play-layout.md`, `docs/reference/mobile.md`. End-user doc: the in-app
Help (`explore.tsx`). The Settings row text (`settings.tsx:410-415`) already explains the switch and is not changed.

## Edge cases

| Id | Classifier | Condition | Required behaviour | Covered by |
|---|---|---|---|---|
| E1 | - | A doc sentence that names one of the four gated behaviours | States the switch, and the connected keyboard only for the two that need it (table under Workflows) | Phases 1 and 2: each changed sentence checked against that table, listed in test-results.md |
| E2 | - | Help text in JSX with an apostrophe or `→` | Apostrophes as `&apos;`; the arrow renders as text; `expo lint` and eslint on the file report 0 errors (react/no-unescaped-entities) | Phase 1 exit gate |
| E3 | - | Help describes what happens with the switch off | Says the keys go to the game, matching `_layout.tsx:99` and the README; does not claim they "do nothing" | Phase 1, checked against `chat-key-shortcuts.ts:40` and `_layout.tsx:99` |
| E4 | - | The mobile working tree holds uncommitted local-only build files on this branch | Edits touch only Edit-map files; `git status` before and after differs only by them; the later commit stages only them | Phases 1 and 2 (status diff in test-results.md) |
| E5 | - | The GMCP-off hint item also edits the Help Chat section | Whichever lands second re-reads `explore.tsx:104-117` | Phase 1 step 1.1 re-reads the anchor |
| E6 | - | Examples in docs | Placeholders only, no character names | Phase 2 final scan (grep of the changed lines) |

Classifiers not applicable:
- SETTINGS-01 to SETTINGS-07: about code that saves, merges, migrates or rebuilds settings; this work changes no settings code.
- COMPOSE-01 to COMPOSE-06: about composer behaviour (destination, inputs, send reasons, placeholders, landscape editor, leading words); only
  the docs about focus and keys change, and no composer code.

No new classifiers proposed: the cases above are specific to this text change (E4 is already a rule in the memory and CLAUDE.md practice).

## Verification toolbox

From `<mobile repo>/dsl-client`:
- Type-check: `node node_modules/typescript/bin/tsc --noEmit`
- Lint: `pnpm lint` (expo lint, 0 errors) and `node node_modules/eslint/bin/eslint.js --quiet "app/(tabs)/explore.tsx"`
- Tests: `pnpm test --runInBand 2>&1 | grep -E "^Tests:|^Test Suites:|FAIL"` (baseline 3a52657: the 8 failures in `withFmtConstevalFix-test.js`
  come from `core.autocrlf` line endings on this checkout, a file from PR #5; record them as the known baseline, see Risks)
- Build: no build step for text; type-check and lint stand in. No API. No UI check (text-only, see Standards applied).
- Doc impact: from the records repo, `node scripts/check-doc-impact.mjs .ai-plans/active/2026-12-04_mobile-hardware-keyboard-switch-docs <mobile repo>`
- Working tree check: `git -C <mobile repo> status --short` before and after.

## Phases

### [x] Phase 1 — Help says what the switch gates
Goal: The in-app Help's keyboard paragraph tells a player that the focus and the keys need Settings → Screen → Hardware keyboard features.
Depends on: nothing
Workflow: none

Work
- [x] 1.1 `dsl-client/app/(tabs)/explore.tsx:112-117` (`With a keyboard attached, the message box is ready`): re-read 104-117 first (E5).
  Rewrite the paragraph to: with a keyboard attached and **Settings → Screen → Hardware keyboard features** on, the message box is ready to
  type into when you open the Chat tab; the Alt keys as now; "These keys work on the Chat tab only, and Ctrl+Tab switches tabs, while
  Hardware keyboard features is on. It is off at first; then these keys go to the game as you type them." (E1, E2, E3)
- [x] 1.2 Tests: None - text only, within an existing `ThemedText` (precedent in Standards applied). The full suite runs in the gate.
- [x] 1.5 Docs and indexes: `dsl-client/app/(tabs)/.annotated` `/explore.tsx` entry: add that the keyboard paragraph changes together with the
  Settings `hardware-keyboard-row` (`settings.tsx`) and what the switch gates. End-user doc: this phase is the end-user doc.

Sign-off
- [x] 1.S Exit gate verified and recorded in test-results.md (2026-12-04): build (n/a, text) · typecheck · lint · all tests of `dsl-client` (only the
  known 8 baseline failures) · coverage (n/a, no logic) · no API or UI check (text-only) · doc-impact check: the INDEX hit resolved · no W-ids

State on exit: Help is correct; the developer docs still describe the keys without the switch.

### [x] Phase 2 — Developer docs and indexes match the switch
Goal: `chat.md`, `play-connection.md`, `play-layout.md`, `mobile.md` and the chat component index describe the switch where they describe
the behaviour it gates, and the doc-impact check reports 0 unresolved.
Depends on: Phase 1
Workflow: none

Work
- [x] 2.1 `docs/features/chat.md:157-160` (`With a hardware keyboard the message`): focus needs the switch on as well (`useHardwareKeyboardFeatures`).
- [x] 2.2 `docs/features/chat.md:222-228` (`**Channel keys**`): the listener exists only while the Chat tab is in front and the switch is on
  (`followHardwareKeyboardFeatures` in `followChatKeyShortcuts`); with it off Alt+Up/Down/L reach the field and the game.
- [x] 2.3 `docs/features/play-connection.md:73` (`only while \`useHardwareKeyboard()\``): now `useHardwareKeyboardFeatures()` (connected AND
  switched on), plus one sentence on the switch: Settings → Screen (Android), off by default, gates the tab keys, the Chat keys, the hidden
  suggestion strip and the Play / Chat focus; the last two also need a connected keyboard.
- [x] 2.4 `docs/features/play-layout.md:89-90` (`A hardware keyboard (an emulator's default) means`): only with the switch on; off, the on-screen
  keyboard rises (matches `docs/screenshots/README.md:93`).
- [x] 2.5 `docs/reference/mobile.md:59` (`with a hardware keyboard it takes focus like the Play input`): add "and Hardware keyboard features on".
- [x] 2.6 `dsl-client/components/chat/.annotated:10` (`Focus with a hardware keyboard comes from hooks/useHardwareKeyboardFocus (F24)`): add
  that it applies only while the switch is on.
- [x] 2.7 Tests: None - doc-only.
- [x] 2.8 Docs and indexes: record in test-results.md `CLAUDE.md` (mobile, line 51) "checked, still accurate: a tree label",
  `dsl-client/hooks/.annotated:28` and `docs/screenshots/README.md` "checked, still accurate: already describe the switch"; scan the changed
  lines for names (E6) and the `git status` difference (E4).

Sign-off
- [x] 2.S Exit gate verified and recorded in test-results.md (2026-12-04): typecheck · lint · all tests of `dsl-client` (known baseline only) · the
  doc-impact check reports 0 unresolved · each changed sentence checked against the Workflows table (E1) · no W-ids

State on exit: Help and developer docs match 3a52657. Nothing is committed: the commit on PR 15's branch is the owner's call, staging only
the Edit-map files (E4).

## Risks and rollback

- The PR branch's working tree holds the uncommitted local-only build files; a careless `git add -A` would commit them (E4). Rollback: the edits
  are text; `git checkout -- <file>` per Edit-map file.
- The maintainer may change the switch again in PR 15; re-read the four code anchors in the Workflows table before Phase 2.
- The 8 baseline test failures (`withFmtConstevalFix-test.js`, line endings) are not caused by this work. The untracked `.gitattributes` in the
  mobile root (`dsl-client/plugins/__tests__/fixtures/** text eol=lf`) fixes them on re-checkout; it is not part of this item. If the
  implement-plan rule "a failing test is fixed now" is applied, that needs the owner's decision (AskUserQuestion) before Phase 1.
- `docs/standards/kotlin.md` stays missing; the two references to it stay stale until the deferred standard is written.

## Plan amendments

(none)

## Progress log

- 2026-12-04: plan written against mobile 3a52657. Kotlin standard deferred by the owner during planning; scope.md updated.
- 2026-12-04: activated by /implement-plan, moved to .ai-plans/active/.
- 2026-12-04: Phases 1 and 2 done (Help, chat.md, play-connection.md, play-layout.md, mobile.md, two indexes). Gate green: typecheck, lint 0 errors, 230/230 suites; doc impact 0 unresolved. No deviation from the Edit map. Nothing committed.
- 2026-12-04: Signed off by the user on 2026-12-04.
- 2026-12-04: reviewed (READY after two text fixes) and packaged for PR on 2026-12-04 (`.pr/2026-12-04_mobile-hardware-keyboard-switch-docs/`).

## Plan sign-off
- [x] Every phase above is ticked (work, sign-off and heading boxes)
- [x] `node scripts/check-doc-impact.mjs <item folder>` reports 0 unresolved
- [x] The After diagrams are in the developer doc(s) (docs/{service}/...) and match the built behaviour (n/a: no workflow changes)
- [x] Owner sign-off recorded: Signed off by the user on 2026-12-04
