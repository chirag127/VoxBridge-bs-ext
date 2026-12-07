# VoxBridge-bs-ext

Project goal: local-first video dubbing for Edge and Firefox without paid
inference APIs.

**Status:** Documentation-only scaffold. No installable browser extension or
dubbing implementation is available yet.

## What it is

VoxBridge-bs-ext is a planned browser extension. The goal is local-first video
dubbing in Microsoft Edge and Firefox, with no paid inference APIs.

## Install and run

There is nothing to install or run yet. The repository has no `package.json`,
no `manifest.json`, and no source code.

## Test

No runtime test suite exists. Documentation checks are listed in `AGENTS.md`
and `okf/commands.md`:

```sh
npx --yes markdownlint-cli2@0.24.2 README.md AGENTS.md
git diff --check
```

## Configuration

`.markdownlint.jsonc` allows the HTML elements used by the contact footer
(`footer`, `h3`, `p`, `a`). No other configuration exists.

## Project layout

- `README.md`: this overview.
- `AGENTS.md`: agent instructions and verification steps.
- `.markdownlint.jsonc`: Markdown lint settings.
- `okf/`: OKF v0.3 knowledge bundle.

<footer class="hire-me">
    <h3>Hire me</h3>
    <p>Chirag Singhal — building free, open APIs and tools.</p>
    <p>
        <a href="mailto:chirag@oriz.in">chirag@oriz.in</a> ·
        <a href="https://github.com/chirag127">GitHub</a> ·
        <a href="https://www.linkedin.com/in/chirag127/">LinkedIn</a> ·
        <a href="https://x.com/singhal127">X</a> ·
        <a href="https://www.youtube.com/@ChiragSinghal127">YouTube</a> ·
        <a href="https://www.instagram.com/chiragsinghal127/">Instagram</a> ·
        <a href="https://www.reddit.com/user/Far_Macaron_9910/">Reddit</a> ·
        <a href="https://buymeacoffee.com/chirag127">Buy me a coffee</a>
    </p>
</footer>
