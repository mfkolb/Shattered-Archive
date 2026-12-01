# Scope: Tell a player whose GMCP is off how to turn it on, where mobile Chat says to log in

Item: item.md · Type: proposal · Scoped against: mobile `feature/responsive-channel-chat` @ 1e8aff2; Shattered-Archive `feature/responsive-channel-chat` @ fe6b5f4 · Date: 2026-11-30
Data classification of this work: internal (rules: docs/standards/data-classification.md, DRAFT)

Paths are in `ShatteredArchive-Mobile-Apps/dsl-client/` unless marked `SA:`. The code is on PR 15's branch and is not merged.

## What the work is

Mobile Chat sends only after GMCP data has shown a character in the game. A player whose GMCP is off in the game sees "Log in to a character to chat."
although they are logged in. The work makes the message say that GMCP may be off and how to turn it on, and makes it exact when the game itself has said so.

## Affected areas

| Area | Role in the work | Kind | Evidence |
|---|---|---|---|
| Chat composer | the reason in the empty box, the strip, and the Send hint | change | `components/chat/ChatComposer.tsx:56,278,295,305` |
| Language sheet | its own "Log in to a character to change it.": gets the same hint (D3) | change | `components/chat/LanguageSelector.tsx:86,108` |
| Session gate | holds the in-game flag the message depends on; a place for "the game said GMCP is off" | change | `features/connection/session-gate.ts:70,78,90,110` |
| Line handling | reads each game line; the quit line is read here already | change | `features/scripts/script-engine.ts:140,164,179` |
| GMCP arrival | any `login_data`, `char_data` or `room_data` means a character is in the game | read | `features/scripts/script-engine.ts:247` |
| Help | player text about Chat needing GMCP | change | `app/(tabs)/explore.tsx` (no `gmcp` mention today) |
| Developer doc | `docs/features/chat.md`, and `docs/features/scripts-plugins.md:389` for the gate | change | `docs/features/chat.md:115,311` |
| Quit line module | the pattern for a whole-line match of a game sentence | reference | `features/chat/chat-session.ts:9,16` |

## Stakeholders

Players (end users; the Help screen is their documentation), the owner (game facts, decisions), reviewers of PR 15, and whoever maintains the web client (its gate and messages
are separate, see Out of scope). No server, deployment or sibling service.

## Data touched

| Data | Class | Handling | Change |
|---|---|---|---|
| The two game sentences about GMCP | Public (game text) | read, in memory | new |
| "The game said GMCP is off/on" | Internal | read, in memory for the session | new; nothing stored, sent or logged in the item as written |
| In-game flag | Internal | read | unchanged |

## Inputs for sizing (counted; not sized: that is for a human)

- Repositories changed: 1 (`ShatteredArchive-Mobile-Apps`). Native code: none in the item as written. Storage keys, routes, dependencies: none.
- "Log in to a character" in source: 6 occurrences in 2 components (`ChatComposer.tsx` 4 lines, `LanguageSelector.tsx` 2; counted by search, 2026-11-30). In tests: 9 in 3 files.
- Files that read the in-game flag: 7 source, 2 test (`grep isCharacterInGame|subscribeCharacterInGame`).
- Game sentences to recognise: 2. Existing whole-line sentence readers to follow: 1 (`chat-session.ts`).
- Existing tests in the area: `session-gate-test.ts`, `chat-session-test.ts`, `script-engine-session-events-test.ts`, `ChatComposer-test.tsx`, `ChatComposer-language-test.tsx`,
  `ChatScreen-test.tsx`. No test mentions the GMCP sentences; no code or doc in either repository does (search 2026-11-30).
- Docs to change: 2 developer docs, 1 Help screen. Deploy artifacts: none. Unknowns: 5.

## Dependencies and order

- PR 15 (the composer and the gate this changes) is open. The work needs that code; on `main` there is no composer.
- The wording depends on decisions D1 to D3.

## Risks and unknowns

- The app cannot tell a main menu from a logged-in character with GMCP off when no toggle line was seen (both: connected, no GMCP data). A wrong text is shown to one of the two.
- `gmcp` is a toggle: following the hint with GMCP on turns it off. The owner reports it does nothing at the menu, so the exposure is a logged-in player in the moment before the first data.
- Unknown: whether the setting is saved per character or per account; whether anything prints at login when it is off (if it does, the app could know from the start).
- Unknown: whether the "disabled" line always means no GMCP data follows, for example an immortal's session setting (`SA: docs/game/gmcp-parity.md:74`).
- Unknown: how long a "disabled" line should count. Quitting to the menu keeps the connection and the gate has no signal for it other than the quit line; a drop resets the gate.
- Unknown: whether the two sentences can be coloured, split across packets, or appear inside another line (a chat line quoting them must not match; `chat-session.ts` matches the whole stripped line).
- Unknown: whether turning GMCP on again enables Chat without a new login (expected from `script-engine.ts:247`, not tried).
- If `gmcp on`-style wording is used, it would be wrong: the owner says it is a toggle.

## Out of scope

- The withdrawn fallback for servers without GMCP (A14 of `.pr/2026-11-29_chat-composer-lock-and-language/`).
- The web client's gate, messages and chat (proposal `2026-11-30_web-session-gate-quit-to-menu`).
- Turning GMCP on for the player, detecting it from any other source, and storing the setting.
- Clan, kingdom and language behaviour with GMCP off (recorded in the closed item, unchanged here).

## Decisions for the human

- **D1. Where the hint shows.** (a) only on the strip, so it appears once the player types (the empty box keeps its short text); (b) also as the empty box's text, which is cut to what fits;
  (c) only when the game has said "disabled" this session, otherwise today's text. (a) and (b) reach players who turned it off earlier; (c) never tells them.
- **D2. How long a "disabled" line counts.** (a) until the "enabled" line or GMCP data arrives, or the connection drops; (b) also cleared on the quit line, since the next login may be another character.
  With the setting saved, (b) falls back to the generic text after a quit.
- **D3. The language sheet.** (a) the same hint there; (b) leave its text as it is.

## Answers (owner, 2026-11-30)

- D1: (a) strip only; the empty box keeps its short text.
- D2: (a) until the "enabled" line, GMCP data, or a drop; quitting to the menu does not clear it.
- D3: (a) the same hint in the language sheet.
- The generic hint and the "disabled" message are both kept; reading the lines is an addition, not a replacement.
