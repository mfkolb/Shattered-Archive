# Summary: Mobile docs catch up with the Hardware keyboard features switch

For reviewers of mobile PR 15 (`feature/responsive-channel-chat`), where this lands as one documentation commit on top of 3a52657.

## What was built

Commit 3a52657 added **Settings → Screen → Hardware keyboard features** (off by default). It gates the tab keys (Ctrl+Tab, Ctrl+1..5,
Ctrl+9), the Chat tab's Alt keys, the hidden suggestion strip in text fields and the cursor going to the Play and Chat inputs on their own.
The Help and developer docs described those as always on. This work makes them say what needs the switch.

- **Phase 1, Help:** the Chat keyboard paragraph in `dsl-client/app/(tabs)/explore.tsx` names the switch and says the app leaves the keys alone
  while it is off; the `app/(tabs)/.annotated` entry ties that paragraph to the Settings row. Gate: type-check clean, lint 0 errors, 230/230
  suites.
- **Phase 2, developer docs:** `docs/features/chat.md` (focus and Channel keys), `docs/features/play-connection.md` (the switch and the four
  things it gates), `docs/features/play-layout.md` (the on-screen keyboard gotcha), `docs/reference/mobile.md` (`ChatComposer` row) and
  `components/chat/.annotated`. Gate: doc only; doc-impact check 0 unresolved.

## Test results

`dsl-client`, from the review run on 2026-12-04:
- `node node_modules/typescript/bin/tsc --noEmit`: clean (also after the review fixes).
- `node node_modules/eslint/bin/eslint.js "app/(tabs)/explore.tsx"`: 0 errors, 0 warnings; `pnpm lint`: 0 errors (375 warnings, the baseline count).
- `pnpm test --runInBand`: 230/230 suites, 3862 passed, 3 skipped.
- Tests added: none (text only).

## Coverage

No logic changed: one JSX text node and Markdown. Nothing to cover.

## Final showcase screenshots

None: Help text only.

## Skipped verification

- Tests and UI check: trivial, text only (precedent: the chat item's second review).
- Build: no build step for text.

## Open items (from pr-review.md)

- Manual testing: the new Help paragraph has not been looked at in the app.
- Help still names Ctrl+Tab but not Ctrl+Shift+Tab, Ctrl+1..5 or Ctrl+9 (pre-existing, out of scope).
- `docs/standards/kotlin.md` is still missing and cited twice in the mobile repo (deferred by the owner).
