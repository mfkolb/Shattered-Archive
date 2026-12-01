# Tech plan: Tell a player whose GMCP is off how to turn it on, where mobile Chat says to log in

Item: item.md · Scope: scope.md · Planned against: mobile `feature/responsive-channel-chat` @ 1e8aff2 (Shattered-Archive `feature/responsive-channel-chat` @ fe6b5f4) · Date: 2026-11-30
Standards: `docs/standards/typescript.md` (with its shatteredarchive-mobile section) · Data classification: internal
Edge-case catalog: message-composers, connection-lifecycle, command-templates, web-to-app-port, live-stream-views, mobile-screen-insets, test-environments, game-data-privacy, ansi-color-handling, persisted-settings-and-defaults, unread-indicators, shared-event-bus · Classifiers added (user-approved): none (none proposed, see "Edge cases")

Paths are in `ShatteredArchive-Mobile-Apps/dsl-client/` unless marked `M:` (mobile repository root) or `SA:` (Shattered-Archive).

## Goal

While mobile Chat cannot send because no character is known to be in the game, the strip above the message box (once the player types) and the language sheet say how to
turn GMCP on. When the game itself has said GMCP is disabled in this connection, they say so exactly. The empty box keeps its short text.

## Out of scope

- Everything scope.md lists: the withdrawn fallback (A14), the web client, turning GMCP on for the player, storing the setting, Clan/Kingdom/language behaviour with GMCP off.
- Any change to when Chat can send. Send still needs the in-game flag; only words change.
- Any change to the terminal: both game lines are still shown.

## Workflows (before and after)

### W1 — Why Chat says it cannot send        changed by: Phase 2

Before  (`components/chat/ChatComposer.tsx:273` `reason`, `:288` `speakHint`, `:305` `boxReason`, `:310` `strip`; `components/chat/LanguageSelector.tsx:108`)

```mermaid
flowchart TD
  A{"Connected?"} -- "no" --> N["Box and strip: Not connected"]
  A -- "yes" --> G{"Character known to be in the game?"}
  G -- "yes" --> O["The other reasons, or Send works"]
  G -- "no" --> E{"Box empty?"}
  E -- "yes" --> B["Box: Log in to a character to chat"]
  E -- "no" --> S["Strip: Log in to a character to chat"]
  G -- "no, language sheet open" --> L["Sheet: Log in to a character to change it"]
```

After

```mermaid
flowchart TD
  A{"Connected?"} -- "no" --> N["Box and strip: Not connected"]
  A -- "yes" --> G{"Character known to be in the game?"}
  G -- "yes" --> O["The other reasons, or Send works"]
  G -- "no" --> E{"Box empty?"}
  E -- "yes" --> B["Box: Log in to a character to chat"]
  E -- "no" --> K{"NEW: the game said GMCP is disabled?"}
  K -- "no" --> S["CHANGED strip: Log in to a character to chat. Already logged in? Type gmcp on the Play tab."]
  K -- "yes" --> T["NEW strip: GMCP is off, so Chat cannot send. Type gmcp on the Play tab."]
  G -- "no, language sheet open" --> K2{"NEW: the game said GMCP is disabled?"}
  K2 -- "no" --> L["CHANGED sheet: Log in to a character to change it. Already logged in? Type gmcp on the Play tab."]
  K2 -- "yes" --> M["NEW sheet: GMCP is off, so the language cannot change. Type gmcp on the Play tab."]
```

### W2 — What the app knows about GMCP        changed by: Phase 1

Before: no such state. The two game lines go through `features/scripts/script-engine.ts:137` `processIncomingLine` like any other line.

```mermaid
stateDiagram-v2
  [*] --> nothing_known
  nothing_known --> nothing_known: any game line
```

After

```mermaid
stateDiagram-v2
  [*] --> not_known_off
  not_known_off --> known_off: NEW whole line Generic Mud Communication Protocol is disabled
  known_off --> not_known_off: NEW whole line Generic Mud Communication Protocol is enabled
  known_off --> not_known_off: NEW a character enters the game by GMCP data
  known_off --> not_known_off: NEW drop or disconnect
  known_off --> known_off: quit to the menu (decision D2)
```

"GMCP data" of D2 is read as the in-game flag turning on, not as each packet: a packet already on its way when the player turns GMCP off would otherwise erase what the game just said (E6).

## Standards applied

`SA:docs/standards/typescript.md`:
- Files kebab-case, named exports, 2 spaces, single quotes; modules of functions over classes.
- Types: no `any`; unions and `as const` over enums. Errors: nothing thrown on the line path; a listener that throws must not stop the others (as `session-gate.ts` does).
- Async and state: module store with `get` / `subscribe`, read by React through `useSyncExternalStore`; listeners have an unsubscribe; a `track…()` start that is idempotent.
- Testing: Jest, concrete observable behaviour, every branch; `reset…ForTests` helper; no snapshot-only tests.
- Only the new sentences are literals; they live once, in the new module.

## Edit map

| File | Line(s) | Anchor | Change | Phase |
|---|---|---|---|---|
| `features/chat/gmcp-state.ts` | new | - | `GMCP_ENABLED_LINE`, `GMCP_DISABLED_LINE`, `noteGmcpStateLine(rawLine)`, `isGmcpKnownOff`, `subscribeGmcpState`, `trackGmcpState`, `resetGmcpStateForTests` | 1 |
| `features/scripts/script-engine.ts` | 20-22, 140-164 | `isQuitToMenuLine` import; `noteSpeakingLanguageLine(rawLine, chatSubtype)` | import and call `noteGmcpStateLine(rawLine)` beside `noteSpeakingLanguageLine`, before any omit decision | 1 |
| `features/connection/connection-manager.ts` | 5-9, 104 | `trackSpeakingLanguage()` | import and call `trackGmcpState()` in `init` | 1 |
| `features/connection/__tests__/connection-manager-session-end-test.ts` | 43, 97 | `trackSpeakingLanguage: jest.fn()` | mock `gmcp-state`, assert it is tracked | 1 |
| `features/chat/__tests__/gmcp-state-test.ts` | new | - | tests of the module | 1 |
| `features/scripts/__tests__/script-engine-session-events-test.ts` | 173 | `the quit-to-menu line` | tests of the lines through the engine | 1 |
| `features/chat/.annotated`, `features/scripts/.annotated` | - | `/chat-session.ts`, `/script-engine.ts` | entry for `gmcp-state.ts`; change-together note | 1 |
| `features/chat/gmcp-state.ts` | - | - | `notInGameReason(knownOff, purpose: 'chat' \| 'language')`: the texts, one place | 2 |
| `components/chat/ChatComposer.tsx` | 165, 278, 295, 305, 406-411 | `const inGame`, `'Log in to a character to chat.'`, `boxReason`, `<LanguageSelector` | read the state; `reason` and `speakHint` use `notInGameReason`; `boxReason` and `SHORT_BOX_REASON` (:55) keep the short text | 2 |
| `components/chat/LanguageSelector.tsx` | 41-49, 86, 108 | `enabled: boolean`, `'Log in to a character to change it.'` | new prop `disabledReason: string`, used in both places | 2 |
| `components/__tests__/ChatComposer-test.tsx` | 648, 668, 768 | `hint(tree)).toBe('Log in to a character to chat.')` | new strip text; :1031-1032 stay (empty box) | 2 |
| `components/__tests__/ChatComposer-language-test.tsx` | 150, 289, 368 | `accessibilityHint`, `hint(tree)`, `reason(tree)` | new texts | 2 |
| `components/__tests__/ChatScreen-test.tsx` | 794 | `reasonText(tree)` | new strip text | 2 |
| `app/(tabs)/explore.tsx` | 64-65 | `the line under the box says why`, `Chat works only while you are logged in` | Help: where the reason is now (box, or the strip above it), and that Chat needs GMCP | 2 |
| `M:docs/features/chat.md` | 112-117, 303, 311 | `Log in to a character to chat`, `Whether a character is in the game` | strip texts, W1 and W2 After diagrams | 2 |
| `M:docs/features/scripts-plugins.md` | 389 | `Whether a character is in the game` | the gate's flag is read beside `gmcp-state.ts`, and what clears it | 1 |
| `components/chat/.annotated` | - | `/ChatComposer.tsx`, `/LanguageSelector.tsx` | box short, strip long on purpose; texts live in `gmcp-state.ts` | 2 |
| `SA:docs/game-client.md`, `SA:docs/game/chat-panes.md`, `SA:docs/mud-builder/commands.md` | - | `script-engine` | checked, no change: the first two name the web client's engine, the third the merc-mud self test | 3 |
| `M:` root index `./` | - | - | checked, no change: no root index entry describes these files | 3 |
| `features/connection/.annotated` | - | `/connection-manager.ts` | checked in Phase 1; an entry only if the start order turns out to matter | 1 |

Files outside this map are a deviation (amend first). No dependency, storage key, route, native file or Kotlin file changes.

## Edge cases

| Id | Classifier | Condition | Required behaviour | Covered by |
|---|---|---|---|---|
| E1 | CONNLIFE-04 | connected, no character known in the game | Send stays off and nothing is sent, whatever is known about GMCP; only the words differ | P2, `ChatComposer-test` (Send disabled, `sent` empty, both texts) |
| E2 | CONNLIFE-02 | "disabled" seen, then a drop, then a new connection without any GMCP line | the generic text again | P1, `gmcp-state-test` |
| E3 | CONNLIFE-01 | the connection is replaced (end then open) | the end clears the state; a late line of the old socket is not a case here, the manager drops it | P1, `gmcp-state-test` (end, open, not known off) |
| E4 | PORT-03 | "disabled" seen, quit to the menu, another character logs in | the state stays (D2) until that character's data sets the flag | P1, `gmcp-state-test` |
| E5 | - | "enabled" line | clears at once, also outside the game | P1, `gmcp-state-test` |
| E6 | - | "disabled" while in the game, then a packet already on its way | nothing is shown while the flag is on; the state survives that packet | P1, `gmcp-state-test` (`sessionInGame` when already in the game) |
| E7 | ANSI-01 | the sentence is coloured, indented or ends in CR/LF | recognised after stripping | P1, `gmcp-state-test` |
| E8 | - | a player quotes the sentence, or the line holds more text | not recognised (whole-line match) | P1, `gmcp-state-test`, engine test |
| E9 | - | a trigger or plugin omits the line | the state is read before the omit decision | P1, engine test |
| E10 | - | every other game line | one constant `includes` and nothing more | P1, `gmcp-state-test` (`stripAnsi` not called) |
| E11 | - | the same line twice, or "enabled" when nothing is known | no notification | P1, `gmcp-state-test` |
| E12 | - | a listener throws | the others are still told; the line path does not throw | P1, `gmcp-state-test` |
| E13 | COMPOSE-03 | empty box / text typed | empty: short box text and no strip; text: the strip with the hint, and Send's `accessibilityHint` holds the hint | P2, `ChatComposer-test` |
| E14 | COMPOSE-04, INSET-03 | narrow field or large system font | box uses its short form as today; the strip has no line limit and reports its height, so Jump to Latest clears it | P2, `ChatComposer-test` (no `numberOfLines`; short form at 200 dp); device check |
| E15 | - | the state changes while the strip is shown | the strip's text changes with it; the draft stays | P2, `ChatComposer-test` |
| E16 | - | disconnected | "Not connected." in the box and strip; the sheet keeps "Log in to a character to change it." without a GMCP hint | P2, `ChatComposer-language-test` |
| E17 | - | in the game, a language change is waiting | the sheet's "Waiting for the language change." is unchanged | P2, `ChatComposer-language-test` |
| E18 | - | `/speak <language>` typed with no character | the strip gives the hint; Send off; nothing sent | P2, `ChatComposer-language-test` |
| E19 | COMPOSE-01 | the state changes while a draft is open | destination and draft unchanged | P2, `ChatComposer-test` (with E15) |
| E20 | PRIVNAME-01 | tests and docs quote game text | placeholders only (`<character>`, `Testchar`) | P3, search of the diff |
| E21 | - | `trackGmcpState` called twice | one subscription | P1, `gmcp-state-test` |

Classifiers not applicable:
- COMPOSE-02: no new input. COMPOSE-05: the field's props are not touched. COMPOSE-06: word recognition is not touched.
- CONNLIFE-03: nothing stored per connection. CMDTPL-01, -02, -03: the app sends no command and hides no line.
- PORT-01, PORT-02: no web code is ported; nothing is stored. LIVESTRM-01: a boolean, no buffer.
- INSET-01, INSET-02: no edge control and no rail; the strip and the sheet keep their insets.
- TESTENV-01, TESTENV-02: no emulator, sign-in or fixture file. The device check is on the owner's phone with the owner's own sign-in.
- ANSI-02: BEL handling is not touched (a line with a BEL does not match, like the quit line). ANSI-03, ANSI-04: no new colour.
- SETTINGS-01 to SETTINGS-07: nothing persisted. UNREAD-01, UNREAD-02: unread state is not touched. EVENTBUS-01: no event bus name is used.

New classifiers: none proposed. E6 (a late packet erasing a just-learned state) is particular to this pair of signals; the others are in the catalog already.

## Verification toolbox

Run from `M:dsl-client` (PowerShell or `bash -c 'cd … && …'`); never `pnpm exec` in a copy with a linked `node_modules`.

- Tests: `pnpm test --runInBand` (one file: `pnpm test --runInBand <name>`). Filter: `2>&1 | grep -E "Tests:|Test Suites:|FAIL|✕"`
- Typecheck: `node node_modules/typescript/bin/tsc --noEmit`
- Lint: `pnpm lint` covers only part of the app, so also `node node_modules/eslint/bin/eslint.js --quiet <changed files>` (the known error at `features/chat/chat-store.ts:66` is on `main` too)
- Coverage: `node node_modules/jest/bin/jest.js --runInBand --coverage --collectCoverageFrom=<changed files> <tests>`
- Doc impact (from `SA:`): `node scripts/check-doc-impact.mjs .ai-plans/active/2026-11-30_mobile-chat-gmcp-off-hint <mobile repository>`
- Build: the app has no separate build script for Jest phases; typecheck is the per-phase build check. The Android build and an install on the phone happen only when the owner asks.
- API call: none (no endpoint). UI photographs: from the owner's phone; a screenshot with player names stays out of the item.

## Phases

### [ ] Phase 1 — The app knows when the game said GMCP is off
Goal:        `isGmcpKnownOff()` is true from the game's "disabled" line until the "enabled" line, a character entering the game, or a drop; nothing on screen changes.
Depends on:  nothing
Workflow:    W2

Work
- [ ] 1.1 `features/chat/gmcp-state.ts` (new), following `features/chat/chat-session.ts` (whole-line match) and `features/chat/speak-replies.ts:84` (tracking):
      the two sentences; `noteGmcpStateLine` with the pre-test `includes('Generic Mud Communication Protocol')`, then `stripAnsi(rawLine).trim()` compared whole; a boolean with
      `isGmcpKnownOff` / `subscribeGmcpState`, notified only on a change, a throwing listener caught; `trackGmcpState` (idempotent): `subscribeCharacterInGame` clears when
      `isCharacterInGame()`, `subscribeSession` clears on `down`; `resetGmcpStateForTests`.
- [ ] 1.2 `features/scripts/script-engine.ts:164` (`noteSpeakingLanguageLine`): call `noteGmcpStateLine(rawLine)` beside it.
- [ ] 1.3 `features/connection/connection-manager.ts:104` (`trackSpeakingLanguage()`): call `trackGmcpState()` after it.
- [ ] 1.4 Tests: `gmcp-state-test.ts`: E2, E3, E4, E5, E6, E7, E8, E10, E11, E12, E21, each asserting `isGmcpKnownOff()` or the notifications; `script-engine-session-events-test.ts`: the "disabled" line
      through the engine sets it and is still shown, a quoted one does not (E8), one omitted by a trigger still sets it (E9); `connection-manager-session-end-test.ts`: mock added, tracked on `init`.
- [ ] 1.5 Docs and indexes: `features/chat/.annotated` (sentences matched whole, why the clear is the flag and not each packet, change with `chat-session.ts`), `features/scripts/.annotated`
      (the call must stay before the omit decision), `M:docs/features/scripts-plugins.md:389`. End-user doc: no user-visible effect yet.

Sign-off
- [ ] 1.S Exit gate verified and recorded in test-results.md (<date>): build (typecheck) · lint · all tests of `dsl-client` (a failing test is fixed now, even if this phase did not write it) · coverage of
      new code · API and UI checks none in this phase · the doc-impact check reports 0 unresolved · the After diagram of W2 matches the behaviour as built

State on exit: the app tracks the state, nothing reads it on screen, Chat looks and behaves as before.

### [ ] Phase 2 — The strip, the language sheet and Help say it
Goal:        a player with no character known in the game reads how to turn GMCP on, on the strip once they type and in the language sheet; the empty box is unchanged.
Depends on:  Phase 1
Workflow:    W1

Work
- [ ] 2.1 `features/chat/gmcp-state.ts`: `notInGameReason(knownOff, purpose)`. Chat, not known: "Log in to a character to chat. Already logged in? Type gmcp on the Play tab."; chat, known off:
      "GMCP is off, so Chat cannot send. Type gmcp on the Play tab."; language, not known: "Log in to a character to change it. Already logged in? Type gmcp on the Play tab."; language, known off:
      "GMCP is off, so the language cannot change. Type gmcp on the Play tab."
- [ ] 2.2 `components/chat/ChatComposer.tsx:165,278,295` (`inGame`, `reason`, `speakHint`): `useSyncExternalStore(subscribeGmcpState, isGmcpKnownOff, isGmcpKnownOff)` and the reason from 2.1.
      `:55` `SHORT_BOX_REASON` and `:305` `boxReason` are not changed (D1). Send's `accessibilityHint` (`:451`) follows `reason`, so a screen reader gets the hint on the disabled Send.
- [ ] 2.3 `components/chat/ChatComposer.tsx:406` and `components/chat/LanguageSelector.tsx:41,86,108`: prop `disabledReason` (from 2.1 while connected; "Log in to a character to change it." while not), used for the control's
      `accessibilityHint` and the sheet's `chat-language-reason` (D3).
- [ ] 2.4 Tests: `ChatComposer-test.tsx`: E1, E13, E14, E15, E19 and the generic text at :648, :668, :768; `ChatComposer-language-test.tsx`: E16, E17, E18, both sheet texts, :150, :289, :368; `ChatScreen-test.tsx:794`.
- [ ] 2.5 UI check (owner's phone, when a build is asked for): type `gmcp` in the game, quit to the menu, type in Chat: the "GMCP is off" strip; log in with GMCP off: the same; type `gmcp` on Play: the strip
      goes and Send works; a fresh connection at the menu: the generic strip, unwrapped text readable at the phone's font size; the language sheet through `/speak`. Shots `phase-02_<name>.png` without player names.
- [ ] 2.6 Docs and indexes: `M:docs/features/chat.md` (:112-117, the reason diagram at :303, W1 and W2 After diagrams), `components/chat/.annotated`. End-user doc: Help, `app/(tabs)/explore.tsx:64-65`: the
      reason is in the empty box, or on the strip above it once there is text; Chat needs GMCP to know a character is in the game, and `gmcp` on Play turns it on and off.

Sign-off
- [ ] 2.S Exit gate verified and recorded in test-results.md (<date>): build (typecheck) · lint · all tests of `dsl-client` (a failing test is fixed now, even if this phase did not write it) · coverage of
      new code · API none, UI check 2.5 done or its box deferred to 3.2 · the doc-impact check reports 0 unresolved · the After diagram of W1 matches the behaviour as built

State on exit: the feature is complete in code, tests and docs; the phone check may be outstanding and then owned by 3.2.

### [ ] Phase 3 — Final checks and the phone
Goal:        everything is verified together, on the owner's phone, and the records are complete.
Depends on:  Phases 1, 2
Workflow:    none

Work
- [ ] 3.1 Full test suite, typecheck, lint and coverage of the changed files; doc impact (the `SA:` docs and `./` recorded as "checked, no change"); E20: search the diff and the item for names, secrets and files that stay local.
- [ ] 3.2 UI check: the owner runs 2.5 on an installed build (only when asked to build and install); `showcase_01_gmcp-off-strip.png` and `showcase_02_generic-strip.png`, without player names.
- [ ] 3.3 Tests: None - no new code in this phase.
- [ ] 3.4 Docs and indexes: the documentation sweep, and the Final state block in test-results.md.

Sign-off
- [ ] 3.S Exit gate verified and recorded in test-results.md (<date>): build (typecheck) · lint · all tests of `dsl-client` · coverage of new code · API none, UI check done · the doc-impact check reports
      0 unresolved · the After diagrams of W1 and W2 match the behaviour as built

State on exit: ready for the owner's sign-off.

## Risks and rollback

- The two sentences are the owner's words for them, not captured output. If the game's line differs (other words, a prompt on the same line), the state is never set and the generic hint shows: the safe side. The phone check proves it.
- Unknown: whether turning GMCP on again enables Chat without a new login. Expected from `script-engine.ts:247`; the phone check shows it. If not, the text must change (significant, ask).
- The generic hint is shown at the main menu too, where `gmcp` does nothing (owner). A player in the game with GMCP on can turn it off only in the moment before the first data.
- After a quit to the menu with "disabled" known, the strip names GMCP at the menu, where the command does nothing (accepted with D2).
- Owner, 2026-11-30: this may be its own thing, so it stays out of PR 15. It builds on PR 15's code and lands after it, on its own branch (or on top of that branch while PR 15 is open).
- Rollback: revert the commit. No stored data, contract, native code or dependency is involved.

## Plan amendments

- **A1 (2026-11-30, Phase 2, minor).** The Help correction of step 2.6 (where the reason is shown) is done in PR 15 by its second review. 2.6 adds only the GMCP
  sentence; `explore.tsx` lines and `components/chat/.annotated` are to be re-read first.

## Progress log

- 2026-11-30: planned. Parked by the owner, to be its own piece of work after PR 15.

## Plan sign-off
- [ ] Every phase above is ticked (work, sign-off and heading boxes)
- [ ] `node scripts/check-doc-impact.mjs <item folder>` reports 0 unresolved
- [ ] The After diagrams are in the developer doc (`M:docs/features/chat.md`) and match the built behaviour
- [ ] Owner sign-off recorded: Signed off by the user on <yyyy-mm-dd>
