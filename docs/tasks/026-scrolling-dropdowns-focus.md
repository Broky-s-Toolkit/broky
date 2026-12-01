# Scrolling, dropdowns and focus

## 026 — Define explicit scroll-region state

- Depends on: 010.
- Scope: introduce a small reusable state with content extent, viewport,
  x/y offsets and active scrollbar capture.
- Accept: a region can exist inside or outside a window without global statics.
- Verify: instantiate two independent regions with different offsets.

## 027 — Implement vertical wheel scrolling and clamping

- Depends on: 026.
- Scope: calculate content/viewport limits, clamp y offset and consume wheel
  input only for the topmost eligible region.
- Accept: a short region does not scroll and long content reaches exact ends.
- Verify: test regions with content smaller, equal to and larger than viewport.

## 028 — Implement vertical scrollbar interaction

- Depends on: 027.
- Scope: derive thumb size/position, drag the thumb and support track clicks.
- Accept: minimum thumb size and offset conversion remain stable at extremes.
- Verify: drag slowly/quickly, resize viewport and click above/below the thumb.

## 029 — Add horizontal scrolling

- Depends on: 026, 028.
- Scope: mirror the vertical calculations and interaction on the x axis,
  keeping horizontal and vertical offsets independent.
- Accept: either or both bars can appear without obscuring content corners.
- Verify: exercise wide, tall and wide+tall content.

## 030 — Support nested scroll clipping and input

- Depends on: 027, 029.
- Scope: intersect scissor rectangles and route wheel/drag input to the deepest
  hovered region that can move in the requested direction.
- Accept: an exhausted child may hand wheel input to its parent predictably.
- Verify: use an inner region at each edge of an outer scrolling window.

## 031 — Position dropdown overlays from their owner

- Depends on: 030.
- Scope: add a select/dropdown control that records its owner rectangle and
  places the overlay within the current GUI surface or window limits.
- Accept: it can flip above or shift horizontally when it would overflow.
- Verify: open controls near every viewport edge and inside scrolled content.

## 032 — Complete dropdown mouse behavior

- Depends on: 031.
- Scope: hover, select, close, outside-click and scrollbar behavior for long
  option lists while preserving the existing overlay callback style.
- Accept: the selected value changes once and the overlay closes consistently.
- Verify: select first/last items and click through overlapping windows.

## 033 — Add dropdown keyboard behavior

- Depends on: 032.
- Scope: open/focus with keyboard, move with arrows, accept with Enter and close
  with Escape while keeping the highlighted option visible.
- Accept: mouse and keyboard paths share one selected/highlighted state model.
- Verify: complete selection without using the mouse.

## 034 — Centralize focus and input routing

- Depends on: 025, 030, 033.
- Scope: define precedence among overlay, active drag, focused control, selected
  tab content and focused window; clear invalid focus when owners disappear.
- Accept: only one eligible target handles a keyboard or pointer event.
- Verify: overlap windows, dropdowns, inputs and nested scroll regions.
