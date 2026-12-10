---
type: Architecture
description: Current layout of the VoxBridge-bs-ext scaffold and its planned scope.
tags: [architecture, browser-extension, scaffold]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

The repository is a documentation-only scaffold. It tracks three files:
`README.md`, `AGENTS.md`, and `.markdownlint.jsonc`, plus this `okf/` bundle.

There is no extension manifest, source code, build, or dependency list.

Planned scope: local-first video dubbing for Edge and Firefox, without paid
inference APIs. How dubbing will work (speech-to-text, translation, speech
synthesis) is not defined yet. [GUESS] It will be a Manifest V3 extension.

The repository is licensed under MIT (`LICENSE`, added 2026-12-10 by owner
decision). An earlier GPL-3.0 file was removed in commit `80cbe04`.
