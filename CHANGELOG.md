# Changelog

All notable changes to this crate are documented in this file. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
crate adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] — 2026-12-14

The engine plays **`sashite.sanki.kernel/2`**.

### Changed

- **The rules identifier is `sashite.sanki.kernel/2`** (`hello`'s `rules`,
  and the only value `search` accepts): the ōgi, the xiongqi and the pairing
  ōgi–xiongqi of that kernel, as `sashite-sanki-engine` 0.13 plays them —
  legal moves, terminal positions, and the canonical PMN of every move, the
  drop of a Prisoner (`F'*e7`) among them. Nothing of the engine's own
  changes: it reads no rule of an army.
- `sashite-sanki-engine` `^0.13` (was `^0.12`): a version the published
  engine of `kernel/1` does not satisfy.
- `Cargo.lock`: the engine from the registry (0.13.0); `serde_json` 1.0.151
  → 1.0.157 and `serde`, `serde_core`, `serde_derive` 1.0.229 → 1.0.230.
  `cargo deny check`, which this repository's CI runs, refused the former
  for three RustSec advisories (RUSTSEC-2026-0649, -0650 and -0659) — this
  engine reads its requests with `serde_json` — and reported the latter as
  yanked.
- The README's session and one test line are replayed on the armies of
  `kernel/2` (the chess–ōgi initial position; a reply that ignores a check).
- `RULES`, the identifier announced, is the rules crate's own statement
  (`sashite_sanki_engine::rules::KERNEL_ID`) rather than a literal of this
  crate: the engine cannot announce a kernel its rules crate does not play.
  The tests keep the literal.
- **`invalid` or `illegal`** — with `sashite-sanki-engine` 0.13 the line is
  PMN's grammar: the in-place mutation `e1=G`, a PMN form no Sanki move
  takes, is `illegal` (it was `invalid`); a capture suffix on a move to an
  empty square or on a drop, which PMN does not read, is `invalid` (it was
  `illegal`). A test sends both kinds.

## [0.1.0] — 2026-09-28

The first SEI engine: a complete implementation of the engine side of
[SEI 1.0.0](https://sashite.dev/specs/sei/1.0.0/) for Sanki
(`sashite.sanki.kernel/1`), whose only judgement is a random pick.

### Added

- The JSON Lines transport and the envelope: strict I-JSON (duplicate keys
  and non-integers refused), fatal errors without `re` and a non-zero exit,
  exit 0 at the end of the input, blank lines and CR tolerated.
- `hello` (version 1, the rules identifier, the `roots` feature, the `seed`
  option), `ping`, `configure` (atomic, complete), `search`, `cancel`.
- `search`: validation in SEI's order (`invalid`, then `unsupported`, then
  `illegal`, one defect with its JSON Pointer), the canonical FEEN and PMN
  of *SEI Rules Document — Sanki* through `sashite-sanki-engine`'s `pmn`,
  the replay of the history with the repetition, move-limit and move-cap
  endings, `roots`, the safety-net `info`, an infinite search ended by the
  next request, `fresh` and a seeded generator for reproducible games.
- Tests that drive the binary as a host does: the error classes, the fatal
  envelope errors and exit codes, the infinite search with `ping` and
  `cancel`, `roots`, seeded replay, and random games on the nine pairings
  with every answer validated by the rules.
