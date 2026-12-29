---
name: blood-json-patch
description: JSON Patch (RFC 6902), merge patch (RFC 7396), JSON Pointer (RFC 6901) and diff for Blood — json_patch.patch, patch_mut, merge, diff, parse_patch, encode_patch over std.json.Value, caps []. Use when a Blood program must apply or generate partial JSON updates, sync agent/API state, or merge config documents.
---

# blood-json-patch

Package `json_patch` (repo `Zul-Qarnain/blood-json-patch`), pinned
to Blood 0.0.26. Pure Blood, `caps: []`. Port of Rust json-patch
6.0.0 semantics and error kinds. Documents are `std.json.Value`
(`std.json.Value.parse(text)?`, `value.encode()`).

## Install

```sh
blood pkg add github:Zul-Qarnain/blood-json-patch@v0.1.1 --name json_patch
blood pkg lock
```

No caps or grants lines needed.

## API

```blood
json_patch.patch(doc, patch)?        // new Value; input never mutated, failure atomic
json_patch.patch_mut(mut doc, patch)? // in place; assigns only on success
json_patch.merge(doc, patch)         // RFC 7396; null deletes, objects recurse
json_patch.merge_mut(mut doc, patch)
json_patch.merge_diff(left, right)   // generate RFC 7396 merge patch (cannot set null)
json_patch.patch_unsafe_mut(mut doc, patch)? // Rust patch_unsafe: NON-atomic, partial on failure
json_patch.diff(left, right)         // Patch; patch(left, diff) deep-equals right
json_patch.parse_patch(text)?        // Patch fails { ParseError }
json_patch.from_value(value)?        // Patch from parsed JSON value
json_patch.to_value(patch)           // Value
json_patch.encode_patch(patch)       // compact JSON text
json_patch.pointer_get(doc, "/a/0")  // Option<Value>
json_patch.equal(a, b)               // test-op deep equality
json_patch.escape_token(t)           // ~ -> ~0, / -> ~1
json_patch.unescape_token(t)         // Option<str>
```

Build operations with `json_patch.Patch.new()` + `patch.push(op)`
(`patch.len()`, `patch.is_empty()`; inspect with `op.name()`,
`op.path()`, `op.from()`, `op.value()`)
and `PatchOperation.add(path, value)`, `.remove(path)`,
`.replace(path, value)`, `.move_to(from, path)`,
`.copy_to(from, path)`, `.test(path, value)`. (`move` is a Blood
keyword, `copy` is reserved.)

## Rules an agent must not get wrong

- `patch` never mutates its input and returns the new document;
  on failure it fails with `json_patch.PatchError { operation,
  path, kind }` where kind is `TestFailed`, `InvalidFromPointer`,
  `InvalidPointer` or `CannotMoveInsideItself` — the Rust kinds.
  Every bad/missing `path` is `InvalidPointer`; the same in a
  `move`/`copy` `from` is `InvalidFromPointer`.
- `patch_mut`/`merge_mut` need `mut` at the call site:
  `json_patch.patch_mut(mut doc, p)?`.
- Pointers: `""` is the root, `"/"` is the empty-string key,
  `~1` is `/` and `~0` is `~` inside a token (`/~01` names key
  `"~1"`). A non-empty pointer must start with `/`.
- Array indexes: `0` or digits with no leading zero. `"-"` appends
  only as the final add/move/copy destination token. `"01"` and
  `"-"` are ordinary object keys.
- `add` creates or replaces an object member and inserts into an
  array (index may equal the length); the parent must exist.
  `remove`/`replace`/`test` targets must exist. Removing the root
  `""` is rejected; add/replace/test at `""` work.
- Move into its own child fails; move onto itself is a no-op if
  the source exists; copy into its own child is fine.
- `test` equality is mathematical: `1 == 1.0 == 1e0`, `"1" != 1`,
  object order ignored, array order matters. Do not use
  `std.json.Value`'s `==` for this; it compares member order and
  number spelling. Use `json_patch.equal`.
- Merge patch cannot set a member to `null` (null deletes) and
  replaces arrays wholesale. Use RFC 6902 patch when you need
  either.
- Duplicate object keys: lookup takes the last; a touched key
  collapses to one member; untouched duplicates are preserved.
  Member order is preserved (replaced key keeps its position, new
  key appended).
- Diff is deterministic but not minimal: arrays diff by position,
  no move detection.
- Example/test data must be clearly fake. Docs and examples in
  English.
