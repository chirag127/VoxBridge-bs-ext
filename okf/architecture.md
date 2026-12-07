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

`AGENTS.md` says the repository has a GPL-3.0 license, but no LICENSE file is
tracked in Git as of 2026-12-07.
