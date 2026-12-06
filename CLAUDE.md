# hackneyuniversity
_Last verified: 2026-12-06._

hackneyuniversity is a static multi-page education site; its live pages and assets are on `gh-pages`.
Product: Hackney University; unit: WorldEnterpriseGroup, WEG portfolio.

## Build, test, run, ship
- The static site has no build or test command; `index.html` is its entry page on `gh-pages`.
- CI on `gh-pages` runs `check:local-refs`, which calls `scripts/check-new-missing-refs.sh`; it checks local references and does not build.
- GitHub Pages publishes from `gh-pages`; the pipeline does not deploy the site.

## Layout and traps
- Default branch `main` contains only LICENSE, README.md, and `notes`; the site, CI config, and separate `CLAUDE.md` are on `gh-pages`.
- The README's `css/` and `js/` paths refer to `gh-pages`, not the default branch.

See fleet standards at `~/.claude/CLAUDE.md` and ownership at `hypervoid/hyperharness/src/hyperharness/prompts/ownership.md`.
