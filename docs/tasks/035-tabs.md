# Immediate-mode tabs

## 035 — Add the immediate-mode tab API

- Depends on: 034.
- Scope: create `_tabs.h` with tab descriptions, selected index pointer and one
  content callback per tab, following the overlay callback style.
- Accept: only the selected callback executes in a frame; there is no retained
  widget tree or tab-manager allocation.
- Verify: callbacks increment separate counters in the demo.

## 036 — Draw themed RCT2-style tabs

- Depends on: 035.
- Scope: add compact pixel-aligned bevels, active/inactive states, icons and
  optional labels using existing theme/font/icon primitives.
- Accept: tabs remain legible at supported GUI scales and theme colors.
- Verify: capture active/inactive states under every built-in theme.

## 037 — Handle tab layout, clipping and overflow

- Depends on: 036.
- Scope: lay out horizontal tabs, clip them to their strip and allow simple
  scrolling when they exceed available width.
- Accept: switching tabs does not leak grid, scissor or scroll state.
- Verify: resize a window containing more tabs than fit.

## 038 — Integrate tabs with focus and scroll state

- Depends on: 034, 037.
- Scope: clear or restore focus safely when selected content changes and keep
  independent content scroll offsets where the API promises it.
- Accept: hidden tab controls cannot receive input or draw overlays.
- Verify: switch tabs while editing, scrolling and while a dropdown is open.

## 039 — Add optional icon animation

- Depends on: 036.
- Scope: expose a small time/frame hook in tab descriptions without requiring
  an animation system or retained tab objects.
- Accept: static icons pay no behavioral cost and animation is opt-in.
- Verify: animate one demo tab while other tabs remain static.
