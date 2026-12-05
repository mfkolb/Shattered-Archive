# Scope: Mobile docs catch up with the Hardware keyboard features switch and the Kotlin standard

Item: item.md · Type: proposal · Scoped against: mobile `feature/responsive-channel-chat` @ 3a52657 (records here: `feature/responsive-channel-chat` @ 54df326) · Date: 2026-12-04
Data classification of this work: internal (rules: docs/standards/data-classification.md, DRAFT)

## What the work is

Commit 3a52657 added the **Hardware keyboard features** switch (Settings → Screen, off by default). The documentation still describes
the behaviour it now gates as if it were always on. The work brings the in-app Help, the developer docs and the indexes in line with the
switch, and resolves the two references to a `docs/standards/kotlin.md` that does not exist.

## Affected areas

What the switch gates (read at 3a52657): `hooks/useHardwareKeyboardFeatures.ts:9-14` returns "keyboard connected AND switch on", and is
used by `components/AnsiViewer.tsx:78` (Play puts the cursor in the command box), `components/ui/PlainTextInput.tsx:30` (text fields hide
the suggestion strip) and `hooks/useHardwareKeyboardFocus.ts:24` (the Chat field takes focus). The tab keys (`app/(tabs)/_layout.tsx:101`)
and the Chat Alt keys (`features/chat/chat-key-shortcuts.ts:57`) follow the switch alone. The Settings row describes all four
(`app/(tabs)/settings.tsx:410-415`).

| Area | Role in the work | Kind | Evidence (path:line at 3a52657) |
|---|---|---|---|
| In-app Help, Chat section (players) | Says the Chat field is ready to type into "with a keyboard attached" and lists the Alt keys and Ctrl+Tab, with no mention of the switch | change | `dsl-client/app/(tabs)/explore.tsx:113`, `:114-116` |
| Chat developer doc | Focus with a hardware keyboard (F24) and the Alt-key section describe the keys without the switch | change | `docs/features/chat.md:157-158`, `:223-228` |
| Play / connection developer doc | Settings table lists Fullscreen and Hide navigation bar but not the new switch; the suggestion-strip paragraph says it applies "while `useHardwareKeyboard()` reports a physical keyboard", now also gated by the switch | change | `docs/features/play-connection.md:68-69`, `:73` |
| Play layout developer doc | Gotcha says a hardware keyboard "means the app never opens the on-screen one", which the switch changed (off = the soft keyboard rises, per `docs/screenshots/README.md:93`) | change | `docs/features/play-layout.md:89-90` |
| Mobile reference | `ChatComposer` row: "with a hardware keyboard it takes focus like the Play input", without the switch | change | `docs/reference/mobile.md:59` |
| Indexes | `components/chat/.annotated:10` names the F24 focus without the switch; `hooks/.annotated:28` already describes it | change (checked) | `dsl-client/components/chat/.annotated:10`, `dsl-client/hooks/.annotated:28` |
| Kotlin standard reference | Two places cite `docs/standards/kotlin.md`, which exists in neither repo (mobile has no `docs/standards/`; here it holds csharp, javascript, scss, typescript, data-classification) | new or remove | `dsl-client/modules/system-ui/.annotated:7`, `.../systemui/ChatShortcutDecisionTest.kt:9` |
| Already correct | Screenshots README describes the switch | none | `docs/screenshots/README.md:34`, `:93`, `:106` |

## Stakeholders

- **Players with a hardware keyboard** (end-user audience of Help): today Help tells them keys and auto-focus that do nothing until they
  find the switch.
- **The author of commit 3a52657** (the repository maintainer who added the switch): their behaviour is being described; they may want to
  write or review the text, and they own where it lands in PR 15.
- **The owner**: decides whether a Kotlin standard is written (the `/tech-plan` standards gate needs the owner's choices for it).
- **PR 15 reviewers**, if it lands in that PR.
- No services, deploy or other repos: the mobile app only.

## Data touched

| Data | Class | Read/Write/Store/Send/Log | Change in handling |
|---|---|---|---|
| Help text and Markdown docs | public (ships in the app / public repo docs) | Write | none: text only, placeholders for any examples |
| `hardwareKeyboardFeatures` setting | internal (device-local preference) | none: described, not changed | none |

## Inputs for sizing

- Repos: 1 (mobile), plus possibly 1 standards file in either repo (decision below). Packages: 1 (`dsl-client`) for the Help text.
- Places found stale: 9 line ranges in 6 files (`explore.tsx`, `chat.md`, `play-connection.md`, `play-layout.md`, `mobile.md`,
  `components/chat/.annotated`), from `git grep -i -E 'ctrl\+tab|alt\+(up|down|l\b|shift)'`, `git grep -i 'useHardwareKeyboard|suggestion (row|strip)|visible-password|Ctrl\+[0-9]'` over `docs`, Help and the indexes at 3a52657.
- Kotlin standard references: 2. Kotlin files in the mobile repo: 9 (`git ls-tree -r ... | grep -c '\.kt$'`).
- Code changes: none required (the Help is a `.tsx` file, so the completion and doc-impact checks still apply to it).
- Tests: Help text has no test today (pr-review of the chat item skipped a test for a Help sentence as text-only).
- No endpoints, storage keys, schemas, migrations or deploy artifacts.
- Unknowns: 4 (below).
- Not sized: that is for a human.

## Dependencies and order

- Where it lands (PR 15 or after it merges) decides the base branch; PR 15 is open on `release/develop`.
- `.ai-plans/proposed/2026-11-30_mobile-chat-gmcp-off-hint/` also edits the Help Chat section (`explore.tsx`); whichever goes second
  re-reads those lines.
- A Kotlin standard, if wanted, needs the owner's answers per category before it is written.

## Risks and unknowns

- Whether the Help should gain a line about the switch itself, or only qualify the key and focus lines (Help has no Settings section
  today: `explore.tsx` mentions the keyboard only at 113 and 116).
- The search covered `docs/`, Help and the indexes; README files at the repo root, store listing text (`docs/playstore`) and code comments
  were not searched for these behaviours.
- Whether the maintainer plans further changes to the switch in PR 15 (the docs would then trail again).
- Data classification rules are still marked DRAFT.

## Out of scope

- Any change to the switch's behaviour or default.
- Screenshots (the README already lists the switch shots).
- Documentation of other keyboard work (`2026-11-26_mobile-keyboard-smooth-follow-play-and-library`).

## Decisions for the human

1. **Where it lands.** (a) A commit on PR 15's branch: the docs merge with the switch; needs the maintainer's agreement since the switch is
   their commit. (b) A follow-up PR after PR 15 merges: PR 15 stays as reviewed; the docs are stale on `release/develop` until then.
2. **The Kotlin standard.** (a) Write `docs/standards/kotlin.md` (here, where the other standards are) with the owner's choices, and point
   the two references at it. (b) Remove the two references, or point them at the testing rule they mean, and leave a standard for later.
   (c) Leave them and record it as tech debt.

Answered by the owner, 2026-12-04:
1. **A commit on PR 15** (`feature/responsive-channel-chat`). The maintainer who added the switch is to agree to it, since it is their commit.
2. ~~Write `docs/standards/kotlin.md`~~ — changed by the owner during `/tech-plan`, 2026-12-04: **defer the Kotlin standard; this item only
   modifies existing docs.** No `kotlin.md` is written and the two references to it stay as they are for now.
