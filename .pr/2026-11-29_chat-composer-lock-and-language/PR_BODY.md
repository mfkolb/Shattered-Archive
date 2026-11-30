# Pull Request

## Summary

Adds the plans, review and test records of two mobile Chat work items, the edge-case classifiers they produced, and follow-up proposals. No application code changes in this repository: the code is in ShatteredArchive-Mobile-Apps pull request 15.

---

## Type of Change

Please check all that apply:

- [ ] Bug fix
- [ ] New feature
- [x] Documentation update
- [ ] Refactor / cleanup
- [ ] Performance improvement
- [ ] Other (please describe)

---

## Motivation and Context

The mobile Chat tab became a channel messenger, with a composer that could send into the game's main menu until it was fixed. These documents record what was decided and why, the owner's device findings (F1-F17), and the mistakes worth not repeating: COMPOSE-06, CONNLIFE-04, CMDTPL-03 and INSET-03, beside the earlier entries of the first chat item.

---

## How Has This Been Tested?

Describe the tests you ran to verify your changes.

- [ ] Unit tests
- [ ] Integration tests
- [ ] Manual testing
- [x] Not tested (please explain)

Provide details if applicable:

Documents only: there is nothing to run in this repository. The mobile code is tested in its own repository (198 suites, 3386 passed); see `.pr/2026-11-29_chat-composer-lock-and-language/summary.md`.

---

## Checklist

Please confirm the following before requesting review:

- [ ] My code follows the project’s coding standards
- [ ] I ran `pnpm lint`
- [ ] I ran `pnpm test` (including coverage)
- [ ] I ran `pnpm build`
- [ ] I ran `pnpm typecheck`
- [ ] I have added or updated tests where appropriate
- [x] I have updated documentation where necessary
- [x] This change targets `release/dev` (unless otherwise discussed)

---

## Breaking Changes

- [ ] This change introduces breaking changes
- [x] This change does not introduce breaking changes

If yes, please describe the impact and any required migration steps:

---

## Additional Notes

Add any additional context, screenshots, or references here.

- The work-item package is `.pr/2026-11-29_chat-composer-lock-and-language/`: `summary.md`, the plan, test results, findings, review and screenshots.
- Not verified: Conclave (no member has tried it), the last swipe and focus refactor on a device, iOS.
- The web client's copies of the chat classifier and display text are behind the mobile ones; a follow-up is proposed.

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
