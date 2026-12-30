# Third-Party Notices and Attribution

This package (`Blood-Libs/uri-template`, Blood package `uri_template`) is an independent,
clean-room implementation of **RFC 6570 URI Templates (Levels 1–4)** plus a deterministic reverse
variable extractor written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero external
dependencies, compatible with native LLVM, the Blood BIR VM, and freestanding
`wasm32-unknown-unknown`).

## Conformance Test Suite Attribution

### `uri-templates/uritemplate-test`
- **Repository:** <https://github.com/uri-templates/uritemplate-test>
- **Commit studied:** `4171dac22aa67fc710b3f6df308a50bd08552986`
- **Original License:** Apache License, Version 2.0 (`Apache-2.0`)
- **Original Copyright:** Copyright 2011– The Authors

All 270 official test cases across `spec-examples.json` (64), `spec-examples-by-section.json`
(117), `extended-tests.json` (53), and `negative-tests.json` (36) were ported into Blood test files
(`rfc6570_spec_tests.blood` and `rfc6570_extended_negative_tests.blood`) to verify 100% RFC 6570
conformance.

## Standards & Specifications Implemented

- **RFC 6570** — *URI Template* (J. Gregorio, R. Fielding, M. Hadley, M. Nottingham, D. Orchard,
  March 2012), including Appendix A expansion rules and Errata 6937 (`'` in `literals`).
- **RFC 3986** — *Uniform Resource Identifier (URI): Generic Syntax* (`unreserved`, `reserved`,
  `pct-encoded`).
- **RFC 3987** — *Internationalized Resource Identifiers (IRIs)* (`ucschar` and `iprivate` scalar
  ranges for template literals).
