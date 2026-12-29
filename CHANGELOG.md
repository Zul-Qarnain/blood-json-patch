# Changelog

## 0.1.1 — 2026-12-29

### Added

- `patch_unsafe_mut`, for Rust `patch_unsafe` parity: non-atomic,
  operations before a failure stay applied. `patch`/`patch_mut`
  remain atomic and are the recommended entry points.
- `merge_diff(left, right)`: generate an RFC 7396 merge patch
  (removed members become `null`, nested objects recurse), with
  the inherent merge-patch limit that a member cannot be set to
  `null`.
- `Patch.is_empty()`, `PatchOperation.from()` and
  `PatchOperation.value()` accessors.
- 5 more tests (24 total): unsafe partial results, merge-diff
  exact/round-trip/null limit, accessors, pointer-get `-`/huge
  index.

### Fixed

- CI was red on every push: `blood pkg fetch` failed because no
  `package.lock` was committed. The (empty) lockfile is now in
  the repo, so fetch/check/lint/test/example all run.
- README/CONTRIBUTING claimed a star-gate check blocked merging;
  no such workflow existed. Corrected: a star is appreciated,
  not required.

## 0.1.0 — 2026-12-29

First release. Pilot #2 of the Rust to Blood series.

### Added

- Port of the Rust `json-patch` 6.0.0 API to pure Blood
  (`caps: []`, pinned to Blood 0.0.26), over `std.json.Value`:
  `patch` (atomic, input never mutated), `patch_mut`, `merge` and
  `merge_mut` (RFC 7396), `diff`, `from_value`, plus
  `parse_patch`, `to_value` and `encode_patch` for patch documents
  as JSON text.
- RFC 6901 pointers with `~0`/`~1` escaping, `pointer_get`,
  `escape_token` and `unescape_token`.
- Rust error model: `PatchError { operation, path, kind }` with
  kinds `TestFailed`, `InvalidFromPointer`, `InvalidPointer` and
  `CannotMoveInsideItself`; `ParseError` for malformed patch
  documents.
- `test` deep equality with exact mathematical number comparison
  (`1 == 1.0 == 1e0` at any exponent size), unordered objects and
  ordered arrays, exposed as `equal`.
- 19 offline tests: RFC 6902 appendix A, RFC 7396 examples,
  array-index rules, move/copy rules, atomicity, parse errors,
  diff round-trips, duplicate keys, Bangla and emoji.
- `examples/order_patch.blood`: patch a fake order, merge a config
  update, generate and apply a diff.
