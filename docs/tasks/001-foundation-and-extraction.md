# Foundation and extraction

## 001 — Record the current GUI behavior

- Scope: document the current public calls, state ownership and frame order.
- Accept: the note distinguishes working behavior from missing behavior and
  links each claim to the relevant `lib/gui/` file.
- Verify: review the note against the demo without changing runtime code.

## 002 — Add a minimal standalone GUI smoke demo

- Depends on: 001.
- Scope: open raylib, create GUI state/setup/temp, draw one control and exit.
- Accept: the demo imports `gui.h` and no `src/game/` header.
- Verify: build and run it through a dedicated `run/` script.

## 003 — Inventory non-raylib GUI dependencies

- Depends on: 002.
- Scope: list every symbol and macro used by `lib/gui/` that comes from
  `global.h`, `rayext` or Broky game configuration.
- Accept: each dependency is classified as copy-small-helper, public option,
  raylib replacement or demo-only dependency.
- Verify: compare the inventory with compiler errors from an isolated include.

## 004 — Isolate geometry and assertion helpers

- Depends on: 003.
- Scope: move only the small helpers required by the GUI into a GUI-owned
  internal header; preserve their behavior and names where practical.
- Accept: `lib/gui/` no longer needs `rayext/rayext.h` for those helpers.
- Verify: build the Broky application and standalone smoke demo.

## 005 — Make asset paths configurable

- Depends on: 003.
- Scope: replace direct `BROKY_FNT_ROOT` and `BROKY_ICO_ROOT` use with setup
  options or documented compile-time defaults.
- Accept: existing Broky paths remain a compatible default for the old app.
- Verify: run the smoke demo with an alternate asset root.

## 006 — Define texture and font ownership

- Depends on: 005.
- Scope: make it explicit whether setup loads assets or accepts caller-owned
  assets; add the smallest API needed for both paths.
- Accept: ownership and lifetime are unambiguous and double-unload is avoided.
- Verify: exercise default-loaded and caller-supplied assets in the demo.

## 007 — Add GUI resource cleanup

- Depends on: 006.
- Scope: unload render textures, GUI-owned textures and GUI-owned fonts.
- Accept: cleanup is safe after partial setup and does not unload caller-owned
  assets.
- Verify: close the demo under a graphics/resource diagnostic build.

## 008 — Remove game-only choices from reusable setup

- Depends on: 006.
- Scope: move Broky-specific cursor, face, dog and menu choices to the demo or
  caller configuration while retaining general icon/theme hooks.
- Accept: reusable defaults do not require the Broky art repository.
- Verify: build and run with the Broky art submodule absent.

## 009 — Make the standalone target C99

- Depends on: 004, 008.
- Scope: compile the reusable library and demo using `-std=c99` without
  changing the game target's unrelated Box2D requirements.
- Accept: no C11/C17 language feature remains in the reusable GUI path.
- Verify: the dedicated Linux script completes with pedantic warnings enabled.

## 010 — Stabilize the single public entrypoint

- Depends on: 009.
- Scope: keep `gui.h` as the only public include and mark the remaining headers
  as internal unity-build modules.
- Accept: a consumer includes one header and controls implementation emission
  with the established build convention.
- Verify: compile two small translation-unit arrangements to catch duplicates.

## 011 — Document minimal integration

- Depends on: 010.
- Scope: document required raylib version, include paths, implementation macro,
  setup/frame/cleanup order and asset configuration.
- Accept: the smoke demo can be recreated from the instructions alone.
- Verify: follow the instructions in a temporary empty sample directory.
