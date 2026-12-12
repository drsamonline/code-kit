# Changelog

## 1.1.0 — 2026-12-12
### Added
- **`Code.diff`** — a side-by-side diff for the consumers that show code.
  `lines()` returns aligned rows (a changed line puts its old and new halves on the
  same row) plus `{ same, added, removed }`; `text()` is the plain form; `unified()`
  emits `@@` hunks with configurable context; `html()` is the table, with every line
  escaped, so diffing an HTML file does not render the HTML it is showing.
- The alignment is an LCS over lines — the same edit script `git diff` computes for one
  file — capped at 2,000 lines because the table is O(n·m). Past the cap the two sides
  are trimmed to their common head and tail and the middle is reported as replaced,
  which is honest about what it did instead of taking a minute quietly.

### Verified
- 119 assertions (97 before). 22 new: pairing, 1-based numbers, added and removed
  rows with a missing half, CRLF treated as LF, a trailing newline not counted as a
  line, hunk headers, context 0, escaping, and the coarse path past the cap.

## 1.0.0 — 2026-11-09
### Added
- `qr.encode` for versions 1-40, L/M/Q/H, all eight masks chosen by the standard penalty
- `qr.svg`, `qr.ascii`, `qr.matrix`, `qr.functionMap`, `qr.tables`
- a small syntax highlighter for 10 languages and copyable snippet blocks

### Verified
- 95 assertions, which read the encoder's own symbols back: format BCH, unmasking, de-interleaving, RS syndromes, payload
- `scripts/verify-qr.py` compares against segno: ECC, placement and a full matrix, 10 of 10 cases

PolyForm Noncommercial 1.0.0. (c) 2026 Dr Sohil Momin.
