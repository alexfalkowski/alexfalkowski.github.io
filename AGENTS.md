# AGENTS.md

This repository is a small GitHub Pages site built with Jekyll.

## Shared guidance

Use [bin/AGENTS.md](bin/AGENTS.md) for shared skills and cross-repository defaults.

## Edit here

- `README.md`: repository documentation.
- `_includes/home.md`: primary page content.
- `index.md`: home page wrapper; includes `_includes/home.md`.
- `_config.yml`: Jekyll config, remote theme, plugin, navbar, social links, and exclusions.
- `_includes/head-custom.html`: favicon and manifest links injected into the page `<head>`.
- `assets/css/main.scss`: stylesheet entrypoint.
- `assets/images/`: favicons and related site assets.

## Tooling

- Ruby/Bundler project with dependencies in `Gemfile` and `Gemfile.lock`.
- Run `make help` to list available targets. See the [development commands](README.md#development)
  for setup and validation.
- Run `make serve` for the local Jekyll server or `make build` for a production
  build. To match a Pages deployment under `/project`, run `make build baseurl=/project`.

## Current config

- `_config.yml` owns the current remote theme selection.
- Plugins: `jekyll-remote-theme`.
- Generated site excludes `AGENTS.md` and `vendor`.
- `.rubocop.yml` owns the current Ruby lint target and excludes `bin/**/*`,
  `vendor/**/*`, and `_site/**/*`.
- `.editorconfig` uses spaces with size `2`; `Makefile` uses tabs.
- `Gemfile.lock` owns the current Bundler and dependency versions.

## CI

- CircleCI config is in [.circleci/config.yml](.circleci/config.yml).
- `build` runs submodule sync/init, `make source-key`, dependency restore/install/clean, `make build`, `make lint`, and `make sec`.
- The GitHub Pages workflow passes the configured Pages base path to `make build`
  and deploys `_site/`. See [.github/workflows/jekyll.yml](.github/workflows/jekyll.yml).
- Additional workflows run `make sync push` on non-`master` branches and `version` / `package` on `master`.

## Gotchas

- `bin/` is a git submodule, so initialize it before relying on shared Make
  targets.
- Local Jekyll builds write `_site/`.
