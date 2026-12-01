# Summary: Chat composer destination lock and spoken-language support (mobile)

Written for: reviewers of the pull request. The code is in ShatteredArchive-Mobile-Apps (pull request 15, branch `feature/responsive-channel-chat`).
This repository holds the item, the standards and edge-case entries it added, and follow-up proposals.

## What was built
- Chat sends only while a character is in the game, so nothing is typed into the main menu.
- Clan, kingdom and community channels the character cannot use are listed, disabled, with the reason; Conclave added as a Community destination.
- A lock: Unlocked reads a channel word at the start of a message (whole, or in part from three letters), Locked sends everything as typed. A channel picked on the
  chip wins over a channel word in the draft (F19).
- Spoken languages on incoming messages, a language button and `/speak`, with the app's own `speak` replies hidden; the language list keeps its order (F18).
- Hardware-keyboard keys on the Chat tab: channels (Alt+Up/Down, Shift for unread) and the lock (Alt+L).
- Nineteen findings from the owner's device testing, F1-F19, fixed and confirmed (`signoff-findings.md`).
- The ten findings of a code review, and a leak of one character's languages and Tell recipient to the next with GMCP off, fixed with tests.

## Phases
Phases 1 to 12 are ticked in `tech-plan.md`; `test-results.md` has the exit-gate results. Amendments A1 to A14; A14 withdraws the GMCP fallback of A1
(steps 1.3a and 1.3b were not built). The code-review fixes, F18 and F19 came after the plan and have no amendment.

## Test results (second review, 2026-11-30, mobile 1e8aff2 plus a Help sentence and an index note, committed as 2bbc851)
| Package | Command | Result |
|---|---|---|
| dsl-client | `tsc --noEmit` | clean |
| dsl-client | eslint on the 52 changed `.ts`/`.tsx` files | 0 errors |
| dsl-client | full jest suite, `--runInBand` | 198/198 suites, 3418 passed, 3 skipped (some suites exist only in the author's local tree) |
| system-ui (Kotlin) | `gradlew :system-ui:compileReleaseKotlin` | BUILD SUCCESSFUL at 8ad1278; no Kotlin change since |

On a clean checkout of 8ad1278 195/195 suites pass with LF fixtures; on a Windows checkout 8 tests of `withFmtConstevalFix-test.js` fail on line endings, a file
this work does not touch. A clean checkout of 1e8aff2 was not run.

## Coverage
Every statement and branch added since d332842 is executed, in all 27 changed source files. Older uncovered lines remain in some of them.

## Final showcase screenshots
Taken before F18 and F19; what they show is not changed by them except the order of the language list.
- `showcase_01_portrait-main-menu.png`: the main menu, sending off with the reason in the box
- `showcase_02_landscape-sidebar.png`: landscape, the channel sidebar and the language button
- `showcase_03_whisper-channel.png`: a channel with a language tag
- `showcase_04_speaking-language.png`: the language list
- `showcase_05_chat-settings.png`: Chat settings with the language preview
- `showcase_06_channel-list.png`: the channel list
- `showcase_07_send-to-reasons.png`: the send list with reasons (cropped to remove another player's line)

## Skipped or open
- Not verified on a device: Conclave (no member has tried it), languages after a login with GMCP off (tests only), iOS, a store build.
- No test for the corrected Help sentence (text only).
- The web copies of the chat classifier and display text are behind; proposal `2026-11-30_web-session-gate-quit-to-menu`.
- A hint for players whose GMCP is off is planned separately: `2026-11-30_mobile-chat-gmcp-off-hint`.
- Other open items: `pr-review.md`, non-blocking findings.
