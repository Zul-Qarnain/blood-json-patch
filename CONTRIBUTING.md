# Contributing to blood-json-patch

Thanks for your interest in contributing! Issues and pull requests
are welcome.

A star is appreciated — it helps this small project get
discovered — but it is not required to contribute or merge.

## Before you push

- Keep all example and test data obviously fake. Never commit real
  personal data.
- Run the full check suite and make sure it is green:

  ```sh
  blood check && blood lint && blood test
  blood run json_patch.examples.order_patch.main
  ```

- Behaviour must keep matching RFC 6901/6902/7396 and the Rust
  `json-patch` 6.0.0 semantics, including error kinds and edge
  cases. If you change behaviour, add or update tests (prefer the
  RFC appendix examples) and note it in `CHANGELOG.md`.
- Blood is pre-alpha: pin versions and expect breakage. This package
  is pinned to Blood 0.0.26 and declares `caps: []` — keep it that
  way; no host access.
- Write examples, tests and docs in English so everyone can follow.
