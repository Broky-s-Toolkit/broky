# Demo, verification and documentation

## 055 — Expand the standalone controls demo

- Depends on: 025, 030, 033, 039.
- Scope: demonstrate selection/clipboard, multiline wrapping/navigation, nested
  scrolling, dropdowns and tabs with visible state readouts.
- Accept: each feature can be exercised without game modules or Broky paths.
- Verify: follow a short manual interaction checklist included with the demo.

## 056 — Expand the standalone window demo

- Depends on: 054, 055.
- Scope: demonstrate several floating windows, minimize/restore, maximize,
  docking/undocking and layout save/restore.
- Accept: switching tabs or docking cannot corrupt control contents/state.
- Verify: restart the demo and restore the previously saved mixed layout.

## 057 — Add the overlap and focus verification matrix

- Depends on: 056.
- Scope: record reproducible mouse/keyboard checks for windows, tabs, controls,
  overlays and nested scroll regions in overlapping combinations.
- Accept: every input event has one expected owner and an observable result.
- Verify: execute the matrix on Linux and record any platform-specific gaps.

## 058 — Update public and technical documentation

- Depends on: 011, 057.
- Scope: update README integration, public API examples, ownership/lifetime,
  focus precedence, docking model and layout format/versioning.
- Accept: docs clearly separate reusable library code from demo/application
  code and retain the Broky programming philosophy.
- Verify: all referenced paths, scripts and function names exist.

## 059 — Perform the extraction release check

- Depends on: 058.
- Scope: build the standalone demo with supported `run/` scripts, build the
  preserved Broky integration and inspect the final public include surface.
- Accept: another raylib C99 project can copy/import the GUI without game
  modules, and all features in the original brief appear in the demo/checklist.
- Verify: archive exact commands and results in a concise release note.
