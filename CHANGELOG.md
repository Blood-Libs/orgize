# Changelog

All notable changes to `Blood-Libs/orgize` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- Pure Blood (`v0.0.26`) Emacs Org-mode parser and exporter with `caps: []`, `deps: []`, `0 unsafe`, compatible with native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Flat-Arena Document & Query API (`ast.blood`, `parser.blood`, `config.blood`):**
  - Contiguous flat-arena storage (`blocks`, `inlines`, `headlines`, `list_items`, `table_rows`) with zero recursive `Box` allocation and `MAX_DEPTH = 64` recursion guard.
  - Configurable `ParseConfig` (`todo_keywords`, `done_keywords`, `use_sub_superscript`, `affiliated_keywords`, `honor_in_buffer_settings`), honoring in-buffer `#+TODO:`, `#+SEQ_TODO:`, `#+TYP_TODO:`, `#+FILETAGS:`, and `#+OPTIONS: ^:nil|{}|t`.
  - Hierarchical headlines (`*+ `), TODO/DONE states, priorities `[#A]`..`[#Z]` (including Unicode), `COMMENT` keyword, `:tag1:tag2:` tags with optional `#+FILETAGS:` + ancestor tag inheritance (`effective_tags`), and property inheritance (`headline_property` + `:KEY+:` append).
  - Query helpers: `doc.title()`, `doc.author()`, `doc.date()`, `doc.keyword()`, `doc.keywords_by()`, `doc.headlines()`, `doc.todos()`, `doc.open_todos()`, `doc.code_blocks()`, `doc.links()`, `doc.footnotes()`, `doc.plain_text()`, `doc.table_has_header()`.
- **Timestamps, Planning & Clocks (`timestamp.blood`):**
  - `SCHEDULED:`, `DEADLINE:`, `CLOSED:` planning lines and `CLOCK: [...]--[...] => H:MM` tracking entries (including `:LOGBOOK:` drawer extraction and `duration_minutes`).
  - Active `<...>`, inactive `[...]`, diary `<%%(...)>`, date ranges `<...>--<...>`, intra-day time ranges `10:00-11:30`, repeaters (`+`, `++`, `.+`), and warning delays (`-`, `--`).
- **Block Elements (`block.blood`):**
  - Affiliated keywords (`#+NAME:`, `#+CAPTION[opt]:`, `#+ATTR_*`, `#+HEADER:`, etc.) and standalone keywords / `#+CALL:`.
  - Greater & lesser blocks (`SRC` with language/switches/parameters and `,`-unescaping, `QUOTE`, `VERSE`, `CENTER`, `EXAMPLE`, `COMMENT`, `EXPORT <backend>`, `SPECIAL`, and `#+BEGIN: ... #+END:` dynamic blocks), case-insensitive.
  - Pipe tables (`TableRow.Standard` / `TableRow.Rule` + `#+TBLFM:` formulas) and `table.el` ASCII tables.
  - Indentation-nested lists (unordered `-`/`+`/`*`, ordered `1.`/`1)` with `[@N]` counters, checkboxes `[ ]`/`[X]`/`[-]`, description lists `- term :: desc`, embedded blocks, and two-blank-line termination).
  - Property drawers (`:PROPERTIES:`), custom drawers (`:NAME:`), horizontal rules (`-----`), fixed-width (`: `), comments (`# `), footnote definitions (`[fn:label]`), and LaTeX environments (`\begin{...}...\end{...}`).
- **Zero-Copy Inline Scanner & Entities (`inline.blood`, `entities.blood`):**
  - Bracket links (`[[target][desc]]`, `[[target]]`) with protocol detection (`https:`, `http:`, `file:`, `#custom-id`, `id:`, `mailto:`, internal, custom) and angle links (`<https://...>`).
  - Emphasis with official Org `PRE`/`POST` boundary rules (`*bold*`, `/italic/`, `_underline_`, `+strike+`, `~code~`, `=verbatim=`).
  - Footnote refs (`[fn:label]`, `[fn:label:def]`, `[fn::def]`), LaTeX fragments (`$...$`, `$$...$$`, `\(...\)`, `\[...\]`, `\cmd{...}`), full Emacs `org-entities` table (`\alpha`, `\rightarrow`, `\nbsp`, `\_   `), sub/superscripts, line breaks (`\\`), statistics cookies (`[1/3]`, `[50%]`), inline timestamps, macros (`{{{name(args)}}}`), targets (`<<t>>`), radio targets (`<<<t>>>`), export snippets (`@@html:...@@`), inline `src_lang{...}`, and inline `call_name(...)`.
- **Exporters (`html.blood`, `org_writer.blood`, `json.blood`):**
  - Safe HTML5 exporter (`to_html` / `to_html_with`) with `&<>"'` escaping, `<section>`/`<h1>..<h6>`, `<pre><code class="language-...">`, `<table>` (`<thead>`/`<tbody>`), lists with disabled checkboxes, `<blockquote>`, `<a>`/`<img>`, and footnotes section.
  - Canonical Org-mode serializer (`to_org`) with automatic `,`-escaping for roundtrips.
  - Structured RFC 8259 JSON exporter (`to_json` / `to_json_pretty`) via `std.json.Writer`.
- **Test Suite:**
  - 20 tests (unit, upstream-ported regressions, HTML/Org/JSON validation, and `std.Tape` property roundtrip + arbitrary-byte fuzz tests).
