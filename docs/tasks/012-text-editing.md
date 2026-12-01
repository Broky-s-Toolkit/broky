# Text editing

## 012 — Introduce explicit text editing state

- Depends on: 010.
- Scope: replace the function-static caret/blink variables in `GUI_Input()`
  with a minimal state owned by `GUI_State` or an explicit context structure.
- Accept: two contexts and multiple inputs do not share caret/blink state.
- Verify: switch focus repeatedly between two inputs in two windows.

## 013 — Add UTF-8 boundary helpers

- Depends on: 012.
- Scope: add internal next/previous codepoint and byte-range helpers for valid
  UTF-8 buffers; do not introduce a general Unicode library.
- Accept: navigation and deletion never stop inside a multibyte sequence.
- Verify: focused cases for ASCII and 2-, 3- and 4-byte codepoints.

## 014 — Centralize text buffer mutations

- Depends on: 013.
- Scope: implement bounded insert, erase and replace-range operations using
  byte offsets while respecting codepoint boundaries.
- Accept: every operation preserves NUL termination and buffer capacity.
- Verify: cases at start/end, full capacity and multibyte boundaries.

## 015 — Correct caret hit testing

- Depends on: 013.
- Scope: map a mouse x-coordinate to the nearest codepoint boundary, including
  border, font delta, scale and horizontal scroll offset.
- Accept: clicks place the caret on the visually nearest side of a glyph.
- Verify: test several fonts/scales and clicks before, inside and after text.

## 016 — Make keyboard caret navigation UTF-8 aware

- Depends on: 013, 015.
- Scope: update Left, Right, Home and End to use codepoint boundaries and reset
  caret blink after movement.
- Accept: navigation matches visible glyph positions for supported fonts.
- Verify: navigate mixed ASCII and non-ASCII input in both directions.

## 017 — Add the selection model and drawing

- Depends on: 014, 016.
- Scope: store anchor/caret byte offsets and draw a clipped selection range.
- Accept: forward, backward, empty and full selections render correctly.
- Verify: set representative ranges programmatically in the demo.

## 018 — Add mouse selection

- Depends on: 015, 017.
- Scope: support click-to-place and drag-to-select within one input, retaining
  capture while dragging just outside its horizontal bounds.
- Accept: dragging in either direction updates anchor/caret predictably.
- Verify: select partial and full text at multiple GUI scales.

## 019 — Add keyboard selection

- Depends on: 016, 017.
- Scope: implement Shift+Left/Right/Home/End and collapse selection on an
  unmodified arrow key using conventional direction rules.
- Accept: anchor behavior remains stable as the caret crosses it.
- Verify: cover forward/backward extension and selection collapse.

## 020 — Make edits replace the active selection

- Depends on: 014, 017.
- Scope: insertion, Backspace and Delete first consume the selected range,
  then perform their normal action when the selection is empty.
- Accept: all mutations use the bounded helper path from task 014.
- Verify: replace and delete forward/backward selections near capacity.

## 021 — Add Select All and clipboard shortcuts

- Depends on: 020.
- Scope: implement Ctrl+A/C/X/V with raylib clipboard calls and bounded UTF-8
  insertion; ignore unsupported control characters.
- Accept: copy is non-mutating, cut/paste update selection and caret correctly.
- Verify: round-trip ASCII and non-ASCII text between two inputs.

## 022 — Persist single-line horizontal scrolling

- Depends on: 012, 015.
- Scope: store an x offset per active editor instead of recomputing it from
  zero, and keep the caret visible after mouse, keyboard and clipboard edits.
- Accept: long input can be navigated to both ends without visual jumps.
- Verify: resize the window while editing text wider than the input.

## 023 — Add a minimal multiline input API

- Depends on: 014, 022.
- Scope: add an input option or additive control that accepts newline insertion
  while reusing the single text state and mutation helpers.
- Accept: the existing single-line API and Enter behavior stay compatible.
- Verify: edit multiple explicit lines and delete across a newline.

## 024 — Add multiline layout and wrapping

- Depends on: 023.
- Scope: calculate visual lines from newlines and available width, with a
  simple deterministic wrap rule and no retained document tree.
- Accept: drawing and hit testing use the same line boundaries.
- Verify: resize the editor and compare caret/selection with wrapped glyphs.

## 025 — Add vertical navigation and selection

- Depends on: 024.
- Scope: implement Up/Down with a preferred x position, multiline Home/End,
  Shift variants and vertical caret visibility.
- Accept: navigation crosses wrapped and explicit lines without corrupting
  UTF-8 state.
- Verify: exercise short/long lines, blank lines and selections across lines.
