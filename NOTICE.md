# Notice and Attribution

`Blood-Libs/orgize` is an independent pure-Blood implementation of an **Emacs Org-mode flat-arena AST parser, timestamp/planning/clock parser, drawer/table/list/Babel-block parser, inline object scanner, and HTML5 / Org / JSON exporter**, inspired by and validated against the upstream Rust reference implementation:

- **Upstream repository:** `https://github.com/PoiScript/orgize`
- **Exact commit SHA studied:** `5f26c94dcec2a33b37b1c880ace053b29b5d021e`
- **Upstream license:** `MIT`
- **Upstream copyright & author:**
  ```text
  Copyright (c) 2019-2023 Alex Lin (poi)
  ```

Additional specifications referenced during implementation:
- Nicolas Goaziou & Org-mode contributors, *Org Syntax (Draft)* (`org-element.el` — block elements, affiliated keywords, in-buffer `#+TODO:`/`#+SEQ_TODO:`/`#+FILETAGS:`/`#+OPTIONS:`, timestamps/repeaters/delays, comma-escaping, and inline object `PRE`/`POST` emphasis boundaries).
- Emacs Org-mode `org-entities.el` entity mapping table (`\alpha`, `\rightarrow`, `\nbsp`, `\_   `, etc.).

All `.blood` source code in this repository was written from scratch in pure Blood (`v0.0.26`) with `caps: []`, `deps: []`, and zero `unsafe`, and is distributed under the MIT License (see [`LICENSE`](./LICENSE)).
