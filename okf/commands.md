---
type: Playbook
description: Documentation verification commands for VoxBridge-bs-ext and their healthy output.
tags: [commands, verification, markdownlint, git]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

Run from the repository root. There are no build or test commands.

## Markdown lint

```sh
npx --yes markdownlint-cli2@0.24.2 README.md AGENTS.md
```

Healthy output: a summary ending with `0 error(s)`. Not run on 2026-12-07
because it downloads a package. [GUESS] on exact wording.

## Whitespace checks

```sh
git diff --check
git diff --cached --check
```

Healthy output: no output and exit code 0. Verified on 2026-12-07.

## Origin

```sh
git remote get-url origin
```

Healthy output (verified):

```text
https://github.com/chirag127/VoxBridge-bs-ext.git
```

## Tracked files

```sh
git ls-files --stage
```

Healthy output lists `.markdownlint.jsonc`, `AGENTS.md`, and `README.md`
(and `okf/` files once committed), each with mode `100644`.
