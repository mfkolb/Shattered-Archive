---
topic: "Views that capture a live stream (GMCP, logs, socket output) in memory"
prefix: LIVESTRM
applies-when: "live stream, GMCP debug view, packet log, socket output, raw message view, event listener that collects messages, rolling buffer, message cap, restoring a scroll position in a capped list"
---

### LIVESTRM-01 An in-memory capture of a live stream has no cap and keeps listening after the view closes
- Applies when: a view collects messages from a stream that never ends (GMCP, raw socket text, a tailed log) into component or module state.
- Edge case: the buffer grows for as long as the page lives, each new message re-renders a long list, and the listener keeps collecting after the view is hidden or closed.
- Required behaviour: the buffer has a fixed maximum length that drops the oldest entries, rendering is bounded (windowed or capped), and the listener is removed when the view unmounts or the capture is stopped.
- Verify: a test pushes more than the cap and asserts the length equals the cap and the oldest entries are gone; after unmount no further message is stored and no listener remains.
- Origin: 2026-11-07_simulacrum-admin-panel

### LIVESTRM-02 A scroll place saved as a pixel offset points at other rows after a capped list drops its oldest entries
- Applies when: a view saves and restores a scroll position for a list fed by a capped, drop-oldest buffer, and the buffer can change while the view is not shown (another tab, a remounted list).
- Edge case: the place is saved as a pixel offset from the top. While the view is away the cap drops the oldest rows (and new ones arrive), so the same offset now lands on later rows: the player comes back somewhere they never were. `maintainVisibleContentPosition` does not help, because the list was not mounted when the head was trimmed.
- Required behaviour: save the place as an anchor (the id of the first visible row, plus how far into it) or as "at the bottom"; restore by finding that row in the current list; if the cap dropped it, open at the oldest remaining row; a pixel offset is only a fallback while rows are unmeasured.
- Verify: a test saves a place, pushes past the cap while the view is away, returns and asserts the restore targets the anchor row; a second where the anchor row was dropped asserts the top; at-bottom still follows the bottom.
- Origin: 2026-12-21_mobile-chat-remember-scroll-per-tab
