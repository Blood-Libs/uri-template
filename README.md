# `uri_template` — Pure Blood RFC 6570 URI Templates (Levels 1–4) + Reverse Extractor

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/uri-template/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/uri-template/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/uri-template@v0.1.0 --name uri_template`
> **Docs & Benchmarks:** [blood-libs.github.io/uri-template/](https://blood-libs.github.io/uri-template/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.011 ms | 0.027 ms | **Blood 2.55× faster** |
| WASM32 `Oz` gz | 27.7 KiB | 40.2 KiB | -31% |
| Native ELF / RSS | 226.6 KiB / 1896 KiB | 400.1 KiB / 2160 KiB | -43% ELF |
| LLVM Tests | 34/34 passed (0.96s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

A zero-dependency, pure Blood (`v0.0.26`) implementation of **RFC 6570 URI Templates** (Levels 1–4)
with a **zero-allocation validator**, **256-byte LUT percent-encoder**, **HashDoS-safe variable
bindings**, **JSON bridge**, and **deterministic reverse variable extractor**.

- **Pure & Portable:** `caps: []`, `0 unsafe`, `0 external dependencies` (standard library only),
  compatible with native LLVM builds, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **100% RFC 6570 Conformant:** passes **270 / 270** official test cases from
  `uri-templates/uritemplate-test` (`spec-examples.json`, `spec-examples-by-section.json`,
  `extended-tests.json`, and `negative-tests.json`).
- **Zero-Allocation Fast Paths:** `validate`, `validate_bytes`, and `template_level` are proven
  under `@budget(max_heap_allocs: 0)` for both valid and invalid inputs.
- **Direct Buffer Expansion:** writes straight into pre-allocated `std.bytes.Bytes` (`expand_into`)
  or `std.text.Builder` (`expand_into_builder`) with atomic rollback on expansion error.
- **Reverse Extraction:** `Template.extract(uri)` recovers variable bindings across all 8 operators
  with automatic UTF-8 percent-decoding, duplicate-variable consistency, and ReDoS-bounded
  backtracking.

## Installation

Add `uri_template` to your Blood project:

```sh
blood pkg add github:Blood-Libs/uri-template@v0.1.0
```

## Quick Start

### Compile, Inspect, and Expand

```blood
let tmpl: uri_template.Template = uri_template.Template.parse(
    "https://api.example.com{/org,repo}/issues{?state,labels*}{#section}"
)?

assert tmpl.level() == 4u8
assert tmpl.variables() == ["org", "repo", "state", "labels", "section"]

let vars: uri_template.Vars = uri_template.Vars.new()
    .set_str("org", "Blood-Libs")
    .set_str("repo", "uri-template")
    .set_str("state", "open")
    .set_list("labels", ["rfc6570", "fast"])
    .set_str("section", "top")

let uri: str = tmpl.expand(vars)?
assert uri == "https://api.example.com/Blood-Libs/uri-template/issues?state=open&labels=rfc6570&labels=fast#top"
```

### Zero-Allocation Validation & Direct Buffer Reuse

```blood
// Proven under @budget(max_heap_allocs: 0)
uri_template.validate("/users/{id}{?page,limit}")?
let lvl: u8 = uri_template.template_level("/users/{id}{?page,limit}")?
assert lvl == 3u8

let tmpl: uri_template.Template = uri_template.Template.parse("/items/{id}{?q}")?
let buf: std.bytes.Bytes = std.bytes.Bytes.with_capacity(128u64)
tmpl.expand_into(uri_template.Vars.new().set_str("id", "42").set_str("q", "hello world"), mut buf)?
assert buf.to_str()? == "/items/42?q=hello%20world"
```

### JSON Variable Bridge (`Vars.from_json`)

```blood
let vars: uri_template.Vars = uri_template.Vars.from_json(r#"{
    "word": "drücken",
    "number": 6,
    "fields": ["id", "name"],
    "keys": {"semi": ";", "dot": "."},
    "undef": null
}"#)?

assert uri_template.expand("/service{?word,number,fields,undef}", vars)?
    == "/service?word=dr%C3%BCcken&number=6&fields=id,name"
```

### Reverse Variable Extraction (`Template.extract`)

```blood
let tmpl: uri_template.Template = uri_template.Template.parse(
    "https://api.example.com{/org,repo}/blob/{+file}{?ref,raw}{#line}"
)?

if tmpl.extract("https://api.example.com/Blood-Libs/uri-template/blob/src/extract.blood?ref=main&raw=1#L42") is .Some(vars) {
    assert vars.get_str("org") == .Some("Blood-Libs")
    assert vars.get_str("repo") == .Some("uri-template")
    assert vars.get_str("file") == .Some("src/extract.blood")
    assert vars.get_str("ref") == .Some("main")
    assert vars.get_str("raw") == .Some("1")
    assert vars.get_str("line") == .Some("L42")
}
```

## Public API Overview

| Module | Key Public Types & Functions |
|---|---|
| `error.blood` | `ErrorKind`, `TemplateError { byte_offset, kind }`, `TemplateError.new`, `TemplateError.format` |
| `ast.blood` | `Operator` (`Simple`, `Reserved`, `Fragment`, `Label`, `PathSegment`, `PathParam`, `Query`, `QueryCont`), `Modifier` (`None`, `Prefix(u16)`, `Explode`), `VarSpec`, `Part`, `Template.{source, parts, level, variables, is_literal_only}` |
| `parser.blood` | `MAX_PREFIX_LEN`, `validate`, `validate_bytes`, `validate_bytes_level`, `template_level`, `Template.parse`, `parse` |
| `vars.blood` | `Value` (`Undefined`, `String`, `List`, `Assoc`), `Vars.{new, with_capacity, with_key, len, is_empty, contains, get, get_cloned, get_str, get_list, get_assoc, keys, insert, insert_str, insert_list, insert_assoc, insert_undefined, remove, clear, set, set_str, set_list, set_assoc, set_undefined, from_json, from_json_value}` |
| `expand.blood` | `Template.{expand, expand_into, expand_into_builder}`, `expand`, `expand_into`, `expand_into_builder` |
| `extract.blood` | `Template.extract`, `extract` |
| `encode.blood` | `pct_decode` |

## RFC 6570 Conformance & Parity Matrix

| Feature / Suite | Coverage | Notes |
|---|---|---|
| `spec-examples.json` (Levels 1–4) | **64 / 64 (100%)** | Tested across `expand`, `expand_into`, and `expand_into_builder` |
| `spec-examples-by-section.json` (§2.1, §3.2.1–§3.2.9) | **117 / 117 (100%)** | All empty, undefined, list, assoc, and explode combinations |
| `extended-tests.json` (Additional Examples 1–8) | **53 / 53 (100%)** | Multibyte Unicode prefixes, numeric keys, `%XX` varnames, literal UTF-8 encoding |
| `negative-tests.json` (Failure Tests) | **36 / 36 (100%)** | Invalid syntax, reserved operators, bad prefixes, prefix on composite |
| RFC 6570 §2.2 Reserved Operators (`= , ! @ \|`) | **5 / 5 (100%)** | Explicit `ErrorKind.ReservedOperator` with exact byte offset |
| RFC 6570 §2.1 Literal Validation (`ucschar` / `iprivate` + `%XX`) | **Full** | Strict RFC 3629 UTF-8 + RFC 3987 ranges + Errata 6937 (`'`) |
| RFC 6570 §2.4.1 Unicode Scalar Prefix Truncation | **Full** | Truncates by codepoint before encoding; rejects composite values |
| Zero-alloc `validate` / `validate_bytes` / `template_level` | **Full** | Verified under `@budget(max_heap_allocs: 0)` |
| Reverse Matcher (`Template.extract`) | **All 8 operators** | Automatic UTF-8 percent-decoding, duplicate/prefix consistency, step-budgeted |

## Known Limitations & Design Notes

- **`Template.level()` inspects template syntax:** per RFC 6570 §1.2, a template such as `{list}`
  without modifiers or operators is syntactically Level 1 until expanded with a composite runtime
  value.
- **Ambiguous reverse extraction:** RFC 6570 expansion is not globally bijective (for example,
  `O{empty}X` and `O{undef}X` both expand to `"OX"`, and multiple adjacent exploded variables in
  one unnamed expression such as `{/a*,b*}` have no unambiguous split). `Template.extract` targets
  deterministic templates and enforces a hard `MAX_EXTRACT_STEPS` ceiling so untrusted inputs never
  trigger catastrophic backtracking.
- **HashDoS key in `caps: []`:** `Vars.new()` uses a deterministic built-in SipHash-1-3 key so the
  library remains 100% pure (`caps: []`) and `wasm32`-compatible. Hosts that process untrusted keys
  with OS entropy can pass a random `std.crypto.SipKey` via `Vars.with_key(key)`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `iri-string` 0.7.17 using identical fixtures, identical FNV-1a 64-bit output checksums (`18346670303210358429`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 53-uri-template Benchmark Workload (RFC 6570 Levels 1–4 Parse + Expand)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.011 ms/call | 0.027 ms/call | **Blood 2.55× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1896 KiB | 2160 KiB | -12% |
| **Native ELF binary** (stripped release) | 226.6 KiB | 400.1 KiB | -43% |
| **Release build time** (cold) | 2.0s | 5.2s | 2.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.023 ms/call | 0.061 ms/call | **Blood 2.70× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 108.4 KiB / **37.8 KiB** | 121.0 KiB / 53.1 KiB | -29% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 64.3 KiB / **27.7 KiB** | 87.7 KiB / 40.2 KiB | -31% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=34 executed=34 passed=34 failed=0 skipped=0 refused=0` (0.96s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.55× faster natively** (`0.011 ms` vs `0.027 ms`) and **Blood is 2.70× faster in WASM32** (-31% `Oz` gz), with `0 unsafe`, `caps: []`, -43% native ELF, and -12% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
Third-party attribution for the official `uri-templates/uritemplate-test` conformance suite and
IETF RFC specifications is documented in [`NOTICE.md`](NOTICE.md).
