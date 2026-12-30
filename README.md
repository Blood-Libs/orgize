# `orgize` (Blood)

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

## License & Credits

Licensed under the [MIT License](./LICENSE). See [`NOTICE.md`](./NOTICE.md) for full upstream attribution (`PoiScript/orgize` @ `5f26c94dcec2a33b37b1c880ace053b29b5d021e`).
