# blood-json-patch

[![CI](https://github.com/Zul-Qarnain/blood-json-patch/actions/workflows/ci.yml/badge.svg)](https://github.com/Zul-Qarnain/blood-json-patch/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-red.svg)](https://github.com/anomalyco/blood)
[![Tests](https://img.shields.io/badge/tests-24%20offline-brightgreen.svg)](#develop)
[![BloodPkg](https://bloodpkg.org/badge/zul-qarnain/blood-json-patch.svg)](https://bloodpkg.org/pkg/zul-qarnain/blood-json-patch/)

**JSON Patch for [Blood](https://github.com/anomalyco/blood)** —
[RFC 6902](https://www.rfc-editor.org/rfc/rfc6902) patch operations,
[RFC 7396](https://www.rfc-editor.org/rfc/rfc7396) merge patch,
[RFC 6901](https://www.rfc-editor.org/rfc/rfc6901) pointers and diff
generation, ported from the Rust
[`json-patch`](https://crates.io/crates/json-patch) crate (6.0.0)
with the same operation semantics and error kinds.

Pure Blood, `caps: []` — no filesystem, network, clock or randomness.
Documents are Blood's own `std.json.Value`, so there is no second
JSON type to convert between.

> **Pre-alpha warning:** Blood itself is early pre-alpha with no
> backward compatibility before 1.0. This package is pinned to Blood
> **0.0.26**.

## Install

```sh
blood pkg add github:Zul-Qarnain/blood-json-patch@v0.1.1 --name json_patch
blood pkg lock
```

Or from the [blood.supply registry](https://blood.supply/registry/#/zul-qarnain/json_patch):

```sh
blood pkg add zul-qarnain/json_patch
blood pkg lock
```

The package and namespace are `json_patch` (Blood namespaces cannot
contain `-`). No caps or grants lines are needed: this package asks
for nothing.

## Quick start

```blood
let doc = std.json.Value.parse(r#"[{"name":"Andrew"},{"name":"Maxim"}]"#)?
let p = json_patch.parse_patch(
    r#"[{"op":"test","path":"/0/name","value":"Andrew"},
        {"op":"add","path":"/0/happy","value":true}]"#,
)?
let patched = json_patch.patch(doc, p)?
// patched.encode() == [{"name":"Andrew","happy":true},{"name":"Maxim"}]
// doc is unchanged: patch never mutates its input.
```

Merge patch (RFC 7396) — `null` deletes, objects merge recursively:

```blood
let merged = json_patch.merge(
    std.json.Value.parse(r#"{"title":"Goodbye!","author":{"givenName":"John","familyName":"Doe"}}"#)?,
    std.json.Value.parse(r#"{"title":"Hello!","author":{"familyName":null}}"#)?,
)
// {"title":"Hello!","author":{"givenName":"John"}}
```

Diff generation:

```blood
let p = json_patch.diff(before, after)
let wire = json_patch.encode_patch(p)  // application/json-patch+json
```

Run the full example (all data fake):

```sh
blood run json_patch.examples.order_patch.main
```

## API

| Function | Returns | Notes |
|----------|---------|-------|
| `json_patch.patch(doc, patch)` | `std.json.Value` fails `{ PatchError }` | Apply in order, return the new document; input never mutated, so failure is atomic |
| `json_patch.patch_mut(mut doc, patch)` | `()` fails `{ PatchError }` | In place, like Rust's `patch(&mut doc, ..)`; assigns only on success |
| `json_patch.merge(doc, patch)` | `std.json.Value` | RFC 7396 merge patch, input unchanged |
| `json_patch.merge_mut(mut doc, patch)` | `()` | In place, like Rust's `merge(&mut doc, ..)` |
| `json_patch.patch_unsafe_mut(mut doc, patch)` | `()` fails `{ PatchError }` | Rust `patch_unsafe` parity: **non-atomic**, earlier ops stay applied on failure. Prefer `patch`/`patch_mut` |
| `json_patch.merge_diff(left, right)` | `std.json.Value` | Generate an RFC 7396 merge patch; cannot set a member to `null` (inherent to merge patch) |
| `json_patch.diff(left, right)` | `Patch` | Patch that turns `left` into `right`; deterministic, not guaranteed minimal |
| `json_patch.parse_patch(text)` | `Patch` fails `{ ParseError }` | Parse a patch document from JSON text |
| `json_patch.from_value(value)` | `Patch` fails `{ ParseError }` | Rust's `from_value`: build a patch from a parsed JSON value |
| `json_patch.to_value(patch)` / `encode_patch(patch)` | `std.json.Value` / `str` | Serialize a patch back to JSON |
| `json_patch.pointer_get(doc, path)` | `Option<std.json.Value>` | RFC 6901 lookup (extra; Rust leaves this to `jsonptr`) |
| `json_patch.equal(a, b)` | `bool` | Deep equality with `test` semantics (below) |
| `json_patch.escape_token(t)` / `unescape_token(t)` | `str` / `Option<str>` | `~` ↔ `~0`, `/` ↔ `~1` |

Types mirror the Rust crate: `Patch { operations }`,
`PatchOperation` with `Add`/`Remove`/`Replace`/`Move`/`Copy`/`Test`
variants wrapping `AddOperation` … `TestOperation` structs, and
`PatchError { operation, path, kind }` with kinds `TestFailed`,
`InvalidFromPointer`, `InvalidPointer`, `CannotMoveInsideItself`.
Constructors: `PatchOperation.add(path, value)`, `.remove(path)`,
`.replace(path, value)`, `.move_to(from, path)`, `.copy_to(from, path)`
(`move` is a Blood keyword and `copy` is reserved, hence the names),
`.test(path, value)`, plus `Patch.new()`, `patch.push(op)`,
`patch.len()` and `patch.is_empty()`. Inspect an operation with
`op.name()`, `op.path()`, `op.from()` (`Option<str>`, move/copy
only) and `op.value()` (`Option<Value>`, add/replace/test only;
a present `null` is `.Some(.Null)`).

Semantics worth knowing:

- **Atomicity.** `patch` returns a new document and never touches
  the input; `patch_mut` assigns only after every operation
  succeeds. A failure reports the 0-based operation index, its
  `path`, and the kind. `patch_unsafe_mut` exists for Rust
  `patch_unsafe` parity and is the one non-atomic entry point.
- **`test` equality is mathematical.** `1`, `1.0` and `1e0` are
  equal (compared exactly as decimals, any exponent size), `"1"`
  is not `1`, object member order does not matter, array order
  does. This differs from `std.json.Value`'s own `==`, which also
  compares member order and number spelling.
- **Array indexes** are `0` or digits with no leading zero;
  `"-"` appends and is only valid as the final `add` token
  (including `move`/`copy` destinations). `"01"` and `"-"` are
  ordinary object keys.
- **Root:** `add`/`replace`/`test`/`copy` at `""` work; removing
  the root is rejected (`InvalidPointer`), as in the Rust crate.
  Moving a value onto itself is a no-op if it exists; moving it
  into its own child fails with `CannotMoveInsideItself`; copying
  into its own child is fine.
- **Member order is preserved.** `std.json.Value` keeps members in
  written order, and so does this package: a replaced key keeps
  its position, a new key is appended. (Rust's `serde_json` sorts
  keys unless its `preserve_order` feature is on.)
- **Duplicate keys** are preserved by the parser. Lookups take the
  last occurrence; an operation that touches a key collapses its
  duplicates into one member, untouched duplicates stay as written.
  In a patch document, a duplicated member's last occurrence wins
  (RFC 6902 appendix A.13 is therefore a patch error here, not a
  parse error).

## Honest limits

- **Clone-heavy.** Each operation rebuilds the path it touches and
  clones the rest of the document. Correct and atomic, but not the
  choice for patching megabyte documents in a hot loop.
- **Diff is positional for arrays** (common prefix recursed, tail
  removed/added), with no move detection and no minimality
  guarantee. `patch(left, diff(left, right))` always deeply equals
  `right`, but number spelling and member order of untouched parts
  come from `left`.
- **Recursion depth** follows document nesting. Documents parsed by
  `std.json.Value.parse` are already depth-limited by the parser;
  hand-built values nested thousands deep can exhaust the stack.
- Parse errors carry a message and operation index, not serde's
  line/column detail.

## Attribution

Behaviour, operation semantics and error kinds are ported from the
Rust [json-patch](https://github.com/idubrov/json-patch) crate,
version 6.0.0, MIT/Apache-2.0 licensed (by Ivan Dubrov), and from
RFC 6901, RFC 6902 and RFC 7396, whose appendix examples are in the
test suite. This is an independent Blood implementation; see
[LICENSE](LICENSE) and [NOTICE](NOTICE).

Part of the **Rust to Blood** series: porting well-known Rust crates
to Blood, one by one, only where nobody else has made them yet.

## Develop

```sh
blood check
blood lint
blood test
blood run json_patch.examples.order_patch.main
```

24 offline tests: RFC 6902 appendix A, RFC 7396 examples, pointer
escaping, array-index rules, move/copy rules, atomicity and
`patch_unsafe_mut` partial results, parse errors, diff and
merge-diff round-trips, duplicate keys, Bangla and emoji.

## Contributing

Issues and pull requests are welcome; see
[CONTRIBUTING.md](CONTRIBUTING.md). A star is appreciated — it helps
this small project get discovered — but it is not required.

## License

MIT — see [LICENSE](LICENSE).
