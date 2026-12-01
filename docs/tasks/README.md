# Broky GUI backlog

This directory turns the extraction brief into small, ordered changes. The
tasks are intentionally implementation-ready, but none of them is an
authorization to redesign the library.

## Baseline

The repository starts from Broky commit `75258da` and preserves its history.
The current GUI already provides:

- the `GUI_` API and `GUI_MakeStateDefault()` / `GUI_SetContext()` model;
- unity-build headers under `lib/gui/`;
- grid layout, overlays and themed controls;
- floating windows with move, resize, close, focus and z-order;
- basic wheel scrolling and a drawn vertical scrollbar;
- single-line ASCII input with a caret, Backspace, Delete, Home and End.

The current implementation does not yet provide persistent per-control text
state, UTF-8 editing, selection, clipboard operations, multiline editing,
general nested scroll regions, tabs, minimize/maximize, docking, layout
persistence or a standalone GUI demo. Asset loading also depends on Broky
paths, and the module imports helpers from the wider game repository.

## Review rules

Every numbered task is one reviewable change:

- Preserve public APIs unless the task explicitly introduces an additive API.
- Prefer fewer than 250 changed implementation lines per task. Split the task
  before coding if it is likely to exceed 400 changed lines.
- Do not combine cleanup, renaming or formatting with feature work.
- Keep C99, `GUI_` naming, explicit state and unity-build compatibility.
- Build with the scripts in `run/`; add focused demo coverage when requested.
- A task is complete only when its acceptance and verification bullets pass.

## Ordered milestones

1. [Foundation and extraction](001-foundation-and-extraction.md) — tasks 001–011
2. [Text editing](012-text-editing.md) — tasks 012–025
3. [Scrolling, dropdowns and focus](026-scrolling-dropdowns-focus.md) — tasks 026–034
4. [Immediate-mode tabs](035-tabs.md) — tasks 035–039
5. [Window lifecycle and docking](040-windows-and-docking.md) — tasks 040–054
6. [Demo, verification and documentation](055-demo-verification-docs.md) — tasks 055–059

Work in numerical order unless a task explicitly says it can be done in
parallel. Later task files assume the APIs accepted in earlier reviews.
