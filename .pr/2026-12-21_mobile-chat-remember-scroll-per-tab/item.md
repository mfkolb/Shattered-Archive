---
type: bug
title: Remember the mobile Chat history scroll position per channel tab
slug: 2026-12-21_mobile-chat-remember-scroll-per-tab
created: 2026-12-21
state: completed
data-classification: internal
---

# Remember the mobile Chat history scroll position per channel tab

## Problem or opportunity

On the mobile Chat screen, switching to another channel tab and back loses the place the player was reading in the first channel: the
history jumps instead of returning to where it was. The user asked to "save location of each tab in the chat tab list so it doesn't jump"
and confirmed this means the history scroll position of each channel, on the mobile app.

Scoping (2026-12-22) found the app already saves and restores a place per tab. The owner still sees the jump on the installed phone
build when changing channel with the sideways swipe on the history, so this item now tracks that defect (see `scope.md`).

## Proposed work

Save the history scroll position of each channel tab, so that coming back to a tab shows the history where the player left it.

## Who benefits

Mobile players who move between several channels while catching up on older messages.

## Constraints and known unknowns

- The user's question, to answer during scoping: their understanding is that this increases memory usage, but by how much? Not known
  whether the cost is a stored offset per channel (small) or keeping each channel's rendered history alive between switches (larger), and
  what that comes to for the number of channels and history length the app keeps.
- Not known: what should win when new messages arrive in a channel while it is not shown (stay at the saved place, or follow the newest
  message when the player was already at the bottom), and how this fits the unread indicators.
- Not known: whether the position should survive leaving the Chat screen, backgrounding the app, or a restart, or only switches within one
  visit.
- Not known: how the saved place behaves when the keyboard opens, the window is resized or rotated, or the layout changes between the tab
  strip and the sidebar.
- Must not break the existing horizontal swipe between channels.

## Related

- `.ai-plans/proposed/2026-11-28_mobile-chat-tab-reorder` (tab order, a different "jump"; not this item)
- `.ai-plans/proposed/2026-11-26_mobile-keyboard-smooth-follow-play-and-library` (keyboard and scroll following)
- `2026-11-28_responsive-channel-chat-redesign` (the mobile Chat tabs, sidebar and swipe this builds on)
