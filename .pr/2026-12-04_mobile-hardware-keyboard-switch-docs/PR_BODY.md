# Pull Request

## Summary

Documentation follow-up inside PR 15. The new **Hardware keyboard features** switch (Settings → Screen, off by default) gates the tab keys, the
Chat tab's Alt keys, the hidden suggestion strip and the automatic focus of the Play and Chat inputs, but the in-app Help and the developer docs
still described those as always on. This commit makes the Help and four developer docs say what needs the switch. Text only, no code change.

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

A player with a hardware keyboard who reads Help and presses Alt+L or Ctrl+Tab sees nothing happen, because the switch is off by default.
The developer docs said the Chat field takes focus "with a hardware keyboard" and that a hardware keyboard means the on-screen one never opens,
both now true only with the switch on.

Index notes added with this change:
- `app/(tabs)/.annotated`: the Help keyboard paragraph changes together with the Settings row `hardware-keyboard-row`.
- `components/chat/.annotated`: the hardware-keyboard focus (F24) applies only while the switch is on.

---

## How Has This Been Tested?

Describe the tests you ran to verify your changes.

- [ ] Unit tests
- [ ] Integration tests
- [ ] Manual testing
- [ ] Not tested (please explain)

Provide details if applicable:

No tests were added (text only). The full suite still passes: `pnpm test --runInBand` 230/230 suites, 3862 passed, 3 skipped. Each changed sentence
was checked against the code (`chat-key-shortcuts.ts`, `_layout.tsx`, `PlainTextInput.tsx`, `AnsiViewer.tsx`, `hud-types.ts`). The Help
paragraph has not yet been viewed in the app.

---

## Checklist

Please confirm the following before requesting review:

- [x] My code follows the project’s coding standards
- [x] I ran `pnpm lint`
- [ ] I ran `pnpm test` (including coverage)
- [ ] I ran `pnpm build`
- [x] I ran `pnpm typecheck`
- [ ] I have added or updated tests where appropriate
- [x] I have updated documentation where necessary
- [ ] This change targets `release/dev` (unless otherwise discussed)

---

## Breaking Changes

- [ ] This change introduces breaking changes
- [x] This change does not introduce breaking changes

If yes, please describe the impact and any required migration steps:

---

## Additional Notes

- Lint: `pnpm lint` 0 errors; eslint on `explore.tsx` 0 errors. Type-check: `tsc --noEmit` clean (the app has no `typecheck` script).
- Tests: run without coverage, since no logic changed; `pnpm build` not run, since nothing builds for text.
- Base: PR 15 targets `release/develop`, this repository's equivalent of `release/dev`.
- Not covered here: Help names Ctrl+Tab but not Ctrl+1..5 or Ctrl+9; `docs/standards/kotlin.md`, cited in `modules/system-ui`, does not
  exist yet (deferred).
