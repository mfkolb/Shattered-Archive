# Scope: Remember the mobile Chat history scroll position per channel tab

Item: item.md · Type: proposal (found to be a defect in an existing feature, see below) · Scoped against: `ShatteredArchive-Mobile-Apps`
`feature/responsive-channel-chat` @ 4a3f036 (working tree has an uncommitted change to `dsl-client/app/(tabs)/chat.tsx`); this repo
`feature/responsive-channel-chat` @ 94c7909 · Date: 2026-12-21
Data classification of this work: internal (rules: docs/standards/data-classification.md, DRAFT: "owner to confirm")

## What the work is

The item asks for each mobile Chat tab to remember its history scroll position so switching tabs does not make the history jump. Scoping
found that this already exists: the view store keeps one scroll place per view and the Chat screen saves it on leaving a view and restores it
on return. The owner still sees the jump on the installed phone build, when changing channel with the **sideways swipe** on the history.
So the work is to find and fix why the place is lost in that case (or confirm the installed build simply predates the current code), not to
build a new feature.

## Affected areas

| Area | Role in the work | Kind | Evidence |
|---|---|---|---|
| Mobile view store | Holds the scroll place per view in memory: `scrollByView: Map<ChatView, ScrollPlace>`, `ScrollPlace = { offset, atBottom }`; dropped by `resetChatFeedState` (chat cleared) | change (maybe) | `dsl-client/features/chat/chat-view-store.ts:16-19`, `:58`, `:225-231`, `:233-239` |
| Mobile Chat screen | Saves the leaving view's place, restores the returning view's place on the new list's first content-size event; a drag cancels a pending restore; the list is remounted per view (`key={chatView.view}`) | change | `dsl-client/app/(tabs)/chat.tsx:242-288` (save/restore), `:293-297` (`onScrollBeginDrag` clears `pendingRestoreRef`), `:303-308` (`onScroll` records `lastOffsetRef`), `:474-478` (keyed FlatList) |
| Channel swipe | Gesture-handler Pan around the history; on end it calls `selectView`, the same path as a tab tap | change (maybe) | `dsl-client/hooks/useChannelSwipe.ts:34-35` (claim rule), `:123-130`; wired at `chat.tsx:113-114`, `:449-454` |
| Developer doc | Documents scroll places and the follow-the-bottom rules | change | `docs/features/chat.md:88`, `:207-208` (in the mobile repo) |

## Stakeholders

- **Players on the mobile app** who swipe between channels while reading older lines.
- **Owner**: reproduces on the installed build; must confirm whether that build includes the current restore code.
- **Docs**: mobile `docs/features/chat.md` (developer). End-user help for the Chat screen: not checked this session.
- No server, web client or other repo is involved.

## Data touched

| Data | Class | Read/Write/Store/Send/Log | Change in handling |
|---|---|---|---|
| Scroll place per view (pixel offset, at-bottom flag) | internal | read/write, in memory only | none planned; persisting it would be a new store (see Decisions) |
| Chat messages (shown, not changed) | personal (character names, message text) | read | none |

## Inputs for sizing

Not sized: that is for a human.

- Repos touched: 1 (`ShatteredArchive-Mobile-Apps`). Packages: 1 (`dsl-client`).
- Code files in the scroll-place path: 3 (`chat-view-store.ts`, `chat.tsx`, `useChannelSwipe.ts`). Found with
  `grep -rn "saveScroll\|getScroll"` (2 production files) plus the swipe hook wired in `chat.tsx`.
- Existing tests: `components/__tests__/ChatScreen-test.tsx` (50 `it(`, including a `describe('the Chat screen swipe, scroll memory and
  unread markers')` at line 522), `hooks/__tests__/useChannelSwipe-test.ts` (18), `features/chat/__tests__/chat-view-store-test.ts` (36,
  scroll place cases at lines 68 and 214).
- New screens, endpoints, storage keys, schemas, migrations: none, unless the Decision below picks persistence (then one storage key).
- Deploy surface: none beyond a new app build.
- Unknowns: 4 (below).

## Memory cost (the user's question)

- **What the app does today:** one `{ offset: number, atBottom: boolean }` per view in a module-level `Map`
  (`chat-view-store.ts:58`). The views are `'all'` plus each channel subtype; the `ChatSubtype` union (`chat-classifier.ts:2`) has about two
  dozen literals. Even with every view visited, that is a few dozen small objects: on the order of a few kilobytes at most, negligible next to
  the 500-message chat store (`chat-store.ts:17`). Not measured on a device; this is an estimate from the data shape.
- **What would cost real memory:** keeping every tab's history list mounted at once instead of remounting it per view. Each mounted list
  keeps rows rendered around its window (`windowSize={10}`, `chat.tsx`), as native views, per tab. The code deliberately remounts per view
  (`chat.tsx:475-477`, owner's recording 2026-12-04). Its cost was not measured.
- So remembering positions does not need the expensive approach; the bug is in when the offset is saved or restored.

## Dependencies and order

1. Confirm which build is installed on the phone and whether it contains commits `cb4f108`/`1e8aff2` and the uncommitted restore change in
   `chat.tsx`. If it does not, reproduce on a current build first.
2. Reproduce the swipe case on the emulator per `docs/claude/emulator-testing.md`.

## Risks and unknowns

- **U1 Build age.** The installed build may predate the current restore logic (the working tree still changes it). A fix may already exist.
- **U2 Swipe vs. list drag (hypothesis, not verified).** A swipe that drifts vertically may start a native scroll on the history. On the
  leaving list that would update `lastOffsetRef` mid-gesture (`chat.tsx:303-304`), so a moved place is saved; on the new list a drag clears a
  pending restore (`chat.tsx:295`). Either would look like a jump only on swipe, not on tab tap.
- **U3 Swipe translation.** The history is drawn at the swipe offset (`chat.tsx:454`); whether the new list's first content-size event
  arrives while it is still translated or before layout height is known was not checked.
- **U4 Leaving the Chat screen / restart.** Places live only in memory and are cleared with the chat (`chat-view-store.ts:233-239`); not
  reported as the problem, but a wrong assumption here would mean a different fix.
- A fix in the follow/restore code can reintroduce earlier findings (F19, F20, the 2026-12-04 blank-view and All-at-top recordings), which
  the existing ChatScreen tests partly cover.

## Out of scope

- Tab order (`2026-11-28_mobile-chat-tab-reorder`).
- The tab strip's own horizontal scroll.
- The web client.
- Keeping every tab's list mounted.

## Decisions for the human

1. **Item type.** Decided 2026-12-22: keep this folder, type changed to `bug`.
2. **Persistence.** Decided 2026-12-22: no. Places stay in memory only; the work is the swipe case. No new storage key.
