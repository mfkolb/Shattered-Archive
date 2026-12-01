# Pull Request

## Summary

Turns the mobile Chat tab from a read-only list into a channel messenger: read per channel, send without typing the channel command, and see and change the language your character speaks. No new dependencies. It includes a native Android change (`modules/system-ui`), so it needs a new build.

---

## Type of Change

Please check all that apply:

- [x] Bug fix
- [x] New feature
- [x] Documentation update
- [ ] Refactor / cleanup
- [ ] Performance improvement
- [ ] Other (please describe)

---

## Motivation and Context

Chat could only be read; sending meant going to Play and typing the channel command. A first version of the composer could also type into the game's main menu; it now sends only while a character is in the game.

**Channels and layout**
- Channel tabs on phones, a sidebar on tablets and wide windows, a collapsible rail in phone landscape
- Per-channel history, unread markers and scroll positions; pin and hide channels
- Swipe between channels (instant with reduced motion)

**Composer**
- Always-visible destination; Tell's recipient is on the chip
- **Unlocked** (default): start with a channel word, with or without a slash (`cg hello`, `/cg hello`), in part from three letters (`cgos hello`). An unknown `/word` blocks Send
- **Locked**: every message is sent as typed (except `/speak`)
- A channel picked on the chip wins over a channel word already in the draft; a slash command keeps its meaning and the strip says to remove it
- Help text never moves the message box

**Membership and languages**
- Clan, kingdom and community channels the character can't use are disabled with the reason; Conclave is a Community destination
- Languages are shown on incoming messages; a language button and `/speak <language>` change yours. The list keeps its order and opens at the current language

**Hardware keyboard (Chat tab, Android)**
- Alt+Up/Down: previous / next channel; with Shift, only channels with new messages. Alt+L: lock or unlock

**After code review**
- Ten findings fixed with tests, and a case where one character's languages or Tell recipient could carry over to the next when GMCP is off

---

## How Has This Been Tested?

Describe the tests you ran to verify your changes.

- [x] Unit tests
- [ ] Integration tests
- [x] Manual testing
- [ ] Not tested (please explain)

Provide details if applicable:

- Jest: 198/198 suites, 3418 passed, 3 skipped, in a working tree that also holds local files. On a Windows checkout without LF fixtures, 8 tests in `withFmtConstevalFix-test.js` fail on line endings; this branch does not change that file
- Coverage: every statement and branch added after d332842 is executed; the first two commits (the redesign) were not measured again
- Manual: a Samsung phone (Android, SwiftKey and a hardware keyboard), portrait and landscape; findings F1-F19 confirmed
- Not tested on a device: a Conclave member, languages after a login with GMCP off (tests only), iOS

---

## Checklist

Please confirm the following before requesting review:

- [ ] My code follows the project’s coding standards
- [x] I ran `pnpm lint`
- [x] I ran `pnpm test` (including coverage)
- [ ] I ran `pnpm build`
- [x] I ran `pnpm typecheck`
- [x] I have added or updated tests where appropriate
- [x] I have updated documentation where necessary
- [ ] This change targets `release/dev` (unless otherwise discussed)

---

## Breaking Changes

- [ ] This change introduces breaking changes
- [x] This change does not introduce breaking changes

If yes, please describe the impact and any required migration steps:

---

## Additional Notes

Add any additional context, screenshots, or references here.

- The base is `release/develop`, this repository's equivalent of `release/dev`
- Lint: `pnpm lint` (`expo lint`) 0 errors, but it covers only part of the app. ESLint on every TypeScript file this branch changes: one error, `features/chat/chat-store.ts:66`, in code that is also on `main`. Typecheck: `tsc --noEmit`
- `pnpm build` is unticked: a store build was not made
- GMCP is needed to send from Chat. With it off, reading works and you can send from Play; a hint for that is planned separately
- The web client does not have the Conclave and own-line rules yet; a follow-up is proposed
- Your own Shalonesti and Thaxanos lines are assumed to look like Conclave's
- Suggested review order: `features/chat/chat-channels.ts`, `features/connection/session-gate.ts`, `components/chat/ChatComposer.tsx`, then `app/(tabs)/chat.tsx`

### Screenshots

**The main menu, sending off with the reason**
<!-- drag screenshots/showcase/showcase_01_portrait-main-menu.png here -->

**Landscape, with the channel sidebar**
<!-- drag screenshots/showcase/showcase_02_landscape-sidebar.png here -->

**A channel with a language tag**
<!-- drag screenshots/showcase/showcase_03_whisper-channel.png here -->

**The language list**
<!-- drag screenshots/showcase/showcase_04_speaking-language.png here -->

**Chat settings**
<!-- drag screenshots/showcase/showcase_05_chat-settings.png here -->

**The channel list**
<!-- drag screenshots/showcase/showcase_06_channel-list.png here -->

**The send list with reasons**
<!-- drag screenshots/showcase/showcase_07_send-to-reasons.png here -->
