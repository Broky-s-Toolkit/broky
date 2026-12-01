# Window lifecycle and docking

## 040 — Add an options-based window constructor

- Depends on: 034.
- Scope: define defaults for ID, title, colors, icon, initial geometry and
  callback; keep `GUI_OpenWindow()` as a compatible wrapper.
- Accept: old callers compile unchanged and new callers can omit optional data.
- Verify: open equivalent windows through old and new APIs.

## 041 — Focus an existing stable-ID window

- Depends on: 040.
- Scope: make open-by-ID return and raise/focus the existing window without
  resetting geometry or content state.
- Accept: duplicate IDs never create duplicate window slots.
- Verify: invoke open repeatedly from a menu after moving/resizing the window.

## 042 — Make window lifecycle transitions explicit

- Depends on: 041.
- Scope: represent open, normal, minimized, maximized and closed transitions
  with small named functions and documented invariants.
- Accept: close frees the slot and invalid focus/overlay references are cleared.
- Verify: trace every legal transition and reject invalid ones harmlessly.

## 043 — Implement minimize and restore

- Depends on: 042.
- Scope: make the existing minimize icon interactive, skip minimized content
  callbacks and provide a small restore strip/menu.
- Accept: restoring returns the prior geometry and raises the window.
- Verify: minimize focused/background windows and restore them in another order.

## 044 — Implement maximize and unmaximize

- Depends on: 042.
- Scope: maximize to the provided GUI limits, preserve floating geometry and
  restore it on unmaximize.
- Accept: resizing the application while maximized recomputes valid geometry.
- Verify: maximize, resize the app, unmaximize and compare restored bounds.

## 045 — Harden window z-order and input handling

- Depends on: 034, 043, 044.
- Scope: ensure raise, close, minimize, overlays and active drags update target
  and z-order consistently during the same frame.
- Accept: covered or minimized windows cannot consume pointer/control input.
- Verify: rapidly interact with three overlapping windows and overlays.

## 046 — Define the docking data model

- Depends on: 045.
- Scope: create `_dock.h` types for floating entries, leaf/tab groups and a
  small binary split tree with stable window IDs.
- Accept: types contain no OS-window concepts and require no generic layout
  engine or per-frame allocation.
- Verify: construct and validate representative trees without rendering.

## 047 — Add programmatic dock operations

- Depends on: 046.
- Scope: dock a window left/right/top/bottom/center, create/remove splits and
  normalize empty nodes.
- Accept: operations preserve every window exactly once.
- Verify: run sequences that remove first, middle and final leaf windows.

## 048 — Calculate docked geometry and split resizing

- Depends on: 047.
- Scope: map the split tree into the available GUI rectangle and add draggable
  splitters with clamped minimum sizes.
- Accept: geometry has no gaps/overlaps beyond splitter pixels.
- Verify: resize each split orientation and then resize the application.

## 049 — Draw docking previews

- Depends on: 048.
- Scope: derive left/right/top/bottom/center targets while a title bar is
  dragged and draw a clipped, themed preview overlay.
- Accept: preview drawing does not mutate the dock tree.
- Verify: hover every target over empty space and occupied leaves.

## 050 — Commit drag-and-drop docking

- Depends on: 049.
- Scope: apply the selected preview target on release and cancel cleanly when
  released outside a valid target.
- Accept: focus and capture move to the newly docked window exactly once.
- Verify: dock floating windows into all five target positions.

## 051 — Add dock tab groups

- Depends on: 035, 050.
- Scope: use immediate-mode tab visuals for windows sharing a center leaf and
  invoke contents only for the selected dock tab.
- Accept: close/minimize/reorder behavior updates the group without stale IDs.
- Verify: group at least three windows and switch/close the middle one.

## 052 — Undock and restore floating geometry

- Depends on: 051.
- Scope: drag a dock tab/title out of its leaf, normalize the tree and restore
  its last valid floating rectangle.
- Accept: redocking does not overwrite the remembered floating geometry.
- Verify: float → dock → undock → dock in a different leaf → undock.

## 053 — Reconcile docking focus, clipping and z-order

- Depends on: 045, 052.
- Scope: route input across floating/docked windows, splitters, dock tabs and
  overlays; clip each content callback to its dock leaf.
- Accept: floating z-order never changes dock-tree order and hidden dock tabs
  cannot receive input.
- Verify: overlap floating windows above multiple dock leaves and open menus.

## 054 — Save and restore layouts

- Depends on: 053.
- Scope: serialize versioned split ratios, stable IDs, tab selection, lifecycle
  state and floating/previous geometry; validate before applying loaded data.
- Accept: unknown/missing IDs degrade to a usable normalized layout.
- Verify: round-trip a mixed layout and load malformed/older-version samples.
