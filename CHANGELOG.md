# Changelog

All notable changes to `Blood-Libs/uri-template` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- Pure Blood (`v0.0.26`) RFC 6570 URI Template (Levels 1–4) library (`caps: []`, `deps: []`,
  `0 unsafe`, compatible with native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown`).
- **Strict RFC 6570 Parser & Zero-Allocation Validator (`parser.blood`, `ast.blood`, `error.blood`):**
  - Full Levels 1–4 grammar covering all 8 expansion operators (simple, `+`, `#`, `.`, `/`, `;`,
    `?`, `&`), variable lists, `varname` with `%XX` and non-leading/non-trailing/non-consecutive
    dots, prefix modifiers (`:1`..`:9999`, rejecting leading zeros and `>= 10000`), and explode
    modifiers (`*`).
  - Explicit rejection of all 5 RFC 6570 §2.2 reserved operators (`=`, `,`, `!`, `@`, `|`).
  - Strict RFC 6570 §2.1 literal validation (ASCII URI subset + `%XX` + RFC 3987 `ucschar` /
    `iprivate`; rejects spaces, controls, `<`, `>`, `"`, `\`, `^`, `` ` ``, `|`, unmatched braces,
    and malformed percent triplets).
  - Zero-allocation `validate`, `validate_bytes`, and `template_level` verified under
    `@budget(max_heap_allocs: 0)` with exact 0-based `TemplateError { byte_offset, kind }`.
  - Structural inspection: `Template.level() -> u8`, `Template.variables() -> Vec<str>`,
    `Template.source() -> view str`, `Template.parts() -> [Part]`, `Template.is_literal_only()`.
- **RFC 6570 Expander & 256B LUT Encoder (`expand.blood`, `encode.blood`, `vars.blood`):**
  - 256-byte O(1) lookup tables (`UNRESERVED_LUT`, `RESERVED_PLUS_UNRESERVED_LUT`,
    `VARCHAR_ASCII_LUT`, `HEX_UPPER`, `HEX_DECODE`).
  - Unicode scalar-aware prefix truncation (`:N`) that never splits multibyte UTF-8 characters.
  - Preservation of pre-encoded `%XX` triplets in reserved modes (`+`, `#`) and RFC 6570 §3.1
    UTF-8 percent-encoding of non-ASCII literals (`ucschar`/`iprivate`).
  - Exact empty string vs undefined vs empty list/assoc vs `ifemp` (`;empty` vs `?empty=`)
    semantics, plus `.PrefixOnComposite` enforcement per RFC 6570 §2.4.1 with atomic rollback on
    buffer sinks (`expand_into`, `expand_into_builder`).
  - HashDoS-resistant `Vars` backed by `std.SecureMap<str, Value>` with fluent builders
    (`Vars.new().set_str(...).set_list(...).set_assoc(...)`), `Vars.with_key(SipKey)`, and
    `Vars.from_json(json_str)` / `Vars.from_json_value(Value)`.
- **Reverse Matcher / Variable Extractor (`extract.blood`):**
  - `Template.extract(uri) -> Option<Vars>` and `extract(template, uri)` across all 8 operators
    with automatic UTF-8 percent-decoding, duplicate-variable and prefix consistency checks, and
    ReDoS-bounded backtracking (`MAX_EXTRACT_STEPS`).
- **Conformance & Property Test Suite:**
  - 100% of official `uri-templates/uritemplate-test` (270/270 cases: `spec-examples.json`,
    `spec-examples-by-section.json`, `extended-tests.json`, `negative-tests.json`).
  - `@budget(max_heap_allocs: 0)` proofs, reverse extractor coverage, and `std.Tape` fuzzing and
    expand/extract roundtrip property tests.
