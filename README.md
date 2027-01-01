# `orgize` (Blood)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/orgize/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/orgize/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/orgize@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/orgize/](https://blood-libs.github.io/orgize/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.518 ms | 2.040 ms | **Blood 3.94× faster** |
| WASM32 `Oz` gz | 66.5 KiB | 81.4 KiB | -18% |
| Native ELF / RSS | 337.2 KiB / 2460 KiB | 635.6 KiB / 2428 KiB | -47% ELF |
| LLVM Tests | 20/20 passed (1.02s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) **Emacs Org-mode parser, flat-arena AST, timestamp/planning/clock engine, and HTML5 / Org / JSON exporter**, inspired by [`PoiScript/orgize`](https://github.com/PoiScript/orgize).

- **`caps: []` & `0 unsafe`:** 100% pure, zero external dependencies (only `std`).
- **Portable:** compiles cleanly for native LLVM, the BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Flat-Arena AST:** contiguous `Vec` arenas (`blocks`, `inlines`, `headlines`, `list_items`, `table_rows`) with iterative headline linking and `MAX_DEPTH = 64` recursion guard for stack safety on adversarial inputs.

## Installation

```sh
blood pkg add github:Blood-Libs/orgize@v0.1.0
```

## Quick Start

```blood
namespace example

pub fn demo() fails { std.json.Bad } {
    let src: str = "#+TITLE: Release Notes\n#+TODO: TODO NEXT | DONE CANCELLED\n\n* NEXT [#A] Ship *orgize* :blood:parser:\nSCHEDULED: <2026-12-30 Wed 14:30 +1w -2d>\n:PROPERTIES:\n:CUSTOM_ID: ship-orgize\n:END:\n\nSee [[https://orgmode.org][Org Mode]] and ~code~.\n\n#+BEGIN_SRC blood\nlet doc = orgize.parse(\"* Hello\")\n#+END_SRC\n"

    let doc: orgize.Document = orgize.parse(src)

    // Metadata & queries
    let _title: Option<str> = doc.title()          // .Some("Release Notes")
    let _todos: Vec<orgize.Headline> = doc.todos() // 1 headline (`NEXT`)
    let _blocks: Vec<orgize.CodeBlockInfo> = doc.code_blocks()
    let _links: Vec<orgize.LinkInfo> = doc.links()

    // Exporters
    let _html: str = doc.to_html()
    let _org: str = doc.to_org()
    let _json: str = doc.to_json()
    let _pretty: str = doc.to_json_pretty()?
}
```

### Custom Configuration & HTML Options

```blood
namespace example

pub fn custom_demo() {
    let cfg: orgize.ParseConfig =
        orgize.ParseConfig.with_todo_keywords(["BUG", "WIP"], ["FIXED", "CLOSED"])
    let doc: orgize.Document = orgize.parse_with("* BUG Fix parser\n* COMMENT Draft\n", move cfg)

    let opts: orgize.HtmlOptions = orgize.HtmlOptions {
        include_commented: false,
        include_priority: true,
        include_tags: true,
        allow_raw_html: false,
        ..orgize.HtmlOptions.default()
    }
    let _safe_html: str = doc.to_html_with(opts)
}
```

## Module Layout

| File | Responsibility |
|---|---|
| `config.blood` | `ParseConfig`, `UseSubSuperscript`, in-buffer `#+TODO:` / `#+SEQ_TODO:` / `#+FILETAGS:` / `#+OPTIONS:` |
| `timestamp.blood` | Active/inactive/diary timestamps, ranges, time ranges, repeaters (`+`/`++`/`.+`), delays (`-`/`--`), `Planning`, `Clock` |
| `entities.blood` | Emacs `org-entities` table (`\alpha`, `\rightarrow`, `\nbsp`, `\_   `, etc.) |
| `ast.blood` | Flat-arena `Document`, `Headline`, `Block`, `Inline`, `ListItem`, `TableRow`, query API (`title`, `author`, `headlines`, `todos`, `code_blocks`, `links`, `effective_tags`, `headline_property`, `plain_text`) |
| `inline.blood` | Zero-copy byte-scanning Org inline object parser (`Standard`, `Minimal`, `LinkDescription`) |
| `block.blood` | Org block elements (affiliated keywords, greater/lesser/dynamic blocks with `,`-unescaping, pipe & `table.el` tables, nested indented lists, drawers, rules, fixed-width, comments, footnote defs, LaTeX environments) |
| `parser.blood` | Document & iterative headline hierarchy parser (`parse`, `parse_with`, `parse_bytes`) |
| `html.blood` | Safe HTML5 exporter (`html_escape`, `HtmlOptions`, `to_html`, `to_html_with`) |
| `org_writer.blood` | Canonical Org-mode serializer (`to_org`) with automatic `,`-escaping |
| `json.blood` | Structured RFC 8259 JSON AST exporter (`to_json`, `to_json_pretty`) via `std.json.Writer` |

## Parity & Coverage vs Upstream (`PoiScript/orgize`)

| Feature Area | Upstream (`orgize` v0.10) | `Blood-Libs/orgize` v0.1.0 | Notes |
|---|---|---|---|
| Headlines, levels, priorities, `COMMENT`, tags | Supported | Supported | Includes Unicode priorities/tags + optional `#+FILETAGS:` & ancestor tag inheritance |
| Custom & in-buffer `#+TODO:` / `#+SEQ_TODO:` | Config only | Config + in-buffer | Honors fast-selection suffixes like `TODO(t)` and `DONE(d!)` |
| Planning (`SCHEDULED`/`DEADLINE`/`CLOSED`) & `CLOCK` | Supported | Supported | Includes `:LOGBOOK:` extraction and `duration_minutes` |
| Timestamps (active, inactive, diary, ranges, repeaters, delays) | Supported | Supported | Full `to_org` canonical roundtrip |
| Property drawers (`:PROPERTIES:` + `:KEY+:`) & custom drawers | Supported | Supported | Case-insensitive lookup + ancestor/file inheritance |
| Keywords & affiliated keywords (`#+NAME`, `#+CAPTION[opt]`, `#+ATTR_*`) | Supported | Supported | Blank-line/EOF fallback to standalone keyword |
| Greater/lesser/dynamic blocks (`SRC`, `QUOTE`, `VERSE`, `CENTER`, `EXAMPLE`, `COMMENT`, `EXPORT`, special) | Supported | Supported | Case-insensitive + `,`-unescaping and re-escaping |
| Pipe tables (`Standard`/`Rule`/`#+TBLFM:`) & `table.el` | Supported | Supported | Multi-`<tbody>` and header detection (`<thead>`/`<th>`) |
| Nested lists (unordered, ordered, `[@N]`, checkboxes, `term :: desc`) | Supported | Supported | Embedded blocks inside list items + 2-blank-line termination |
| Rules, fixed-width, comments, footnote defs, LaTeX environments | Supported | Supported | Full support |
| Inline objects (emphasis, bracket & angle links, footnotes, LaTeX, entities, sub/sup, line breaks, cookies, timestamps, macros, targets, radio targets, snippets, inline src/call) | Supported (bracket links) | Supported (bracket + angle links) | Official `PRE`/`POST` boundary rules + protocol classification |
| Exporters (`to_html`, `to_org`, `to_json`) | HTML + Markdown + Rowan CST | HTML5 + Canonical Org + JSON (`std.json.Writer`) | Escapes `&<>"'`, footnotes section, configurable `allow_raw_html` |
| Lossless CST editing (`rowan` / `replace.rs`) & Org-FC clozes | Supported | Out of scope (v0.1.0) | Flat-arena semantic AST with `Span` offsets; CST editing & Markdown exporter deferred |

## Known Limitations

- **Lossless whitespace/CST editing:** unlike upstream's `rowan` concrete syntax tree, `orgize` uses a flat-arena semantic AST with byte `Span`s; `to_org(doc)` produces canonical Org-mode output rather than preserving arbitrary original whitespace/alignment.
- **Markdown exporter & Org-mode citations (`[cite:@key]`):** not included in `v0.1.0`; planned for a future release.
- **Macro expansion & Babel execution:** `{{{macro(...)}}}` and `#+BEGIN_SRC` / `#+CALL:` are parsed into typed AST nodes without evaluating code or expanding macros.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `orgize` 0.10.0-alpha.10 using identical fixtures, identical FNV-1a 64-bit output checksums (`6387856028974846088`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 66-orgize Benchmark Workload (Emacs Org-Mode Full Document Parsing & Structural AST Extraction)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.518 ms/call | 2.040 ms/call | **Blood 3.94× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2460 KiB | 2428 KiB | +1% |
| **Native ELF binary** (stripped release) | 337.2 KiB | 635.6 KiB | -47% |
| **Release build time** (cold) | 3.5s | 8.1s | 2.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.003 ms/call | 3.413 ms/call | **Blood 3.40× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 238.9 KiB / **82.5 KiB** | 292.2 KiB / 90.4 KiB | -9% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 149.6 KiB / **66.5 KiB** | 221.4 KiB / 81.4 KiB | -18% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=20 executed=20 passed=20 failed=0 skipped=0 refused=0` (1.02s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 3.94× faster natively** (`0.518 ms` vs `2.040 ms`) and **Blood is 3.40× faster in WASM32** (-18% `Oz` gz), with `0 unsafe`, `caps: []`, -47% native ELF, and +1% Peak RSS.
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

## License & Credits

Licensed under the [MIT License](./LICENSE). See [`NOTICE.md`](./NOTICE.md) for full upstream attribution (`PoiScript/orgize` @ `5f26c94dcec2a33b37b1c880ace053b29b5d021e`).
