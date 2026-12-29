# Changelog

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
