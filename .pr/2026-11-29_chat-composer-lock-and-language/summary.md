# Summary: Chat composer destination lock and spoken-language support (mobile)

Written for: reviewers of the pull request. The code is in ShatteredArchive-Mobile-Apps (pull request 15, branch `feature/responsive-channel-chat`).
This repository holds the item, the standards and edge-case entries it added, and two follow-up proposals.

## What was built
- Chat sends only while a character is in the game, so nothing is typed into the main menu.
- Clan, kingdom and community channels the character cannot use are listed, disabled, with the reason; Conclave added as a Community destination.
- A lock: Unlocked reads a channel word at the start of a message (whole, or in part from three letters), Locked sends everything as typed.
- Spoken languages on incoming messages, a language button and `/speak`, with the app's own `speak` replies hidden.
- Hardware-keyboard keys on the Chat tab: channels (Alt+Up/Down, Shift for unread) and the lock (Alt+L).
- Seventeen findings from the owner's device testing, F1-F17, fixed and confirmed (`signoff-findings.md`).

## Phases
Phases 1 to 12 are ticked in `tech-plan.md`; `test-results.md` has the exit-gate results. Amendments A1 to A14; A14 withdraws the GMCP fallback of A1
(steps 1.3a and 1.3b were not built).

## Test results (review run, 2026-11-30)
| Package | Command | Result |
|---|---|---|
| dsl-client | `tsc --noEmit` | clean |
| dsl-client | eslint on the changed `.ts`/`.tsx` files | 0 errors |
| dsl-client | `pnpm test --runInBand` | 198/198 suites, 3386 passed, 3 skipped (12 tests exist only in the author's local tree) |
| system-ui (Kotlin) | `gradlew :system-ui:compileReleaseKotlin` | BUILD SUCCESSFUL |

On a clean checkout of 8ad1278 (the commit before the last) 195/195 suites pass with LF fixtures; on a Windows checkout 8 tests of
`withFmtConstevalFix-test.js` fail on line endings, a file this work does not touch. Two test files added by the review
(`modules/system-ui/__tests__/chat-shortcut-test.ts`, and a case in `speaking-language-store-test.ts`) were not committed when this was written.

## Coverage
Every statement and branch added since d332842 is executed, in all changed source files of the diff. Older uncovered lines remain in some of those files.

## Final showcase screenshots
- `showcase_01_portrait-main-menu.png`: the main menu, sending off with the reason in the box
- `showcase_02_landscape-sidebar.png`: landscape, the channel sidebar and the language button
- `showcase_03_whisper-channel.png`: a channel with a language tag
- `showcase_04_speaking-language.png`: the language list
- `showcase_05_chat-settings.png`: Chat settings with the language preview
- `showcase_06_channel-list.png`: the channel list
- `showcase_07_send-to-reasons.png`: the send list with reasons (cropped to remove another player's line)

## Skipped or open
- The swipe and focus refactor (7bb31da) was tried on the owner's phone on 2026-11-30: successful.
- Not verified: Conclave (no member has tried it), iOS, a store build.
- The web copies of the chat classifier and display text are behind; proposal `2026-11-30_web-session-gate-quit-to-menu`.
- Other open items: `pr-review.md`, non-blocking findings.
