---
type: Reference
description: Scope and process decisions recorded in AGENTS.md for VoxBridge-bs-ext.
tags: [decisions, scope]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Local-first only: no paid inference APIs. Source: `AGENTS.md`.
- Target browsers: Edge and Firefox. Source: `README.md`.
- The workspace tracks this repository as a Git submodule, not copied source.
- Markdown pages keep an HTML contact footer, so `.markdownlint.jsonc` allows
  `footer`, `h3`, `p`, and `a` under rule MD033.
