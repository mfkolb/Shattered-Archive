---
type: proposal
title: Mobile docs catch up with the Hardware keyboard features switch and the Kotlin standard
slug: 2026-12-04_mobile-hardware-keyboard-switch-docs
created: 2026-12-04
state: completed
data-classification: internal
---

# Mobile docs catch up with the Hardware keyboard features switch and the Kotlin standard

## Problem or opportunity

The latest commit of mobile PR 15 (`feature/responsive-channel-chat` @ 3a52657) added a **Hardware keyboard features** switch under
Settings → Screen (`hardwareKeyboardFeatures` in `features/hud/hud-types.ts`, off by default). Ctrl+Tab and the Chat tab's Alt keys
(Alt+Up/Down, Alt+Shift+Up/Down, Alt+L) now work only while it is on. The documentation was not updated with it:

- In-app Help, `dsl-client/app/(tabs)/explore.tsx:114-116`, lists the Alt keys and says "Ctrl+Tab still switches tabs", with no word that
  the switch has to be on first. A player who reads Help and presses Alt+L with the switch off sees nothing happen.
- The developer doc `docs/features/chat.md:223-228` describes the same keys without the switch.
- `dsl-client/modules/system-ui/.annotated:7` and `ChatShortcutDecisionTest.kt:9` cite `docs/standards/kotlin.md`, which does not exist
  (in the mobile repo or in `docs/standards/` here, which has csharp, javascript, scss and typescript only).

Only `docs/screenshots/README.md` (lines 34, 93, 106) already describes the switch.

## Proposed work

Documentation updates (the owner's words). From the gaps above: say in Help and in `docs/features/chat.md` that the hardware-key
shortcuts need the switch, describe the switch itself where the settings are documented, and resolve the `docs/standards/kotlin.md`
reference.

## Who benefits

- Players with a hardware keyboard, who otherwise find the keys from Help do nothing.
- Developers working on the native key rules, who are pointed at a standard that is missing.
- The PR 15 reviewers, if this lands before the merge.

## Constraints and known unknowns

- Whether this goes into PR 15 (a commit on `feature/responsive-channel-chat`) or a follow-up PR after it merges. The switch was the
  PR owner's commit, so the owner of that commit may want to write or review it.
- Whether `docs/standards/kotlin.md` should be written (as a standard the owner decides, per the `/tech-plan` standards gate) or the
  two references should be removed or pointed elsewhere.
- Whether the Settings screen's own note under the switch already explains enough, and where else settings are documented for players.
- Other docs that name the Alt keys or Ctrl+Tab were not searched beyond Help, `chat.md` and the screenshots README.
- Placeholders only: no character names in examples.

## Related

- Mobile PR 15 (ShatteredArchive/ShatteredArchive-Mobile-Apps), head 3a52657 ("More testing / corrections").
- `.pr/2026-11-29_chat-composer-lock-and-language/` — the packaged chat item whose Help text and `chat.md` sections this touches.
- `.ai-plans/proposed/2026-11-30_mobile-chat-gmcp-off-hint/` — also changes Help (`explore.tsx`) on the Chat page; the two edits overlap.
