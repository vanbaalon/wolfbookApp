# Wolfbook (desktop app)

A standalone desktop application for Wolfram Language notebooks and LaTeX papers: the
[Wolfbook](https://github.com/vanbaalon/wolfbook) extension, its WPaper paper workflow and its
MCP server, packaged so that it runs without a separate VS Code installation.

**Status: scaffolding. Nothing here builds yet.**

## What this repository is

Packaging only. It contains the product identity (name, icons, file associations), a small shell
extension for app-specific defaults, and the scripts that assemble, sign and package the app.

It does **not** contain Wolfbook's source. The app consumes a released Wolfbook extension build,
pinned by version and SHA-256 in `extension.lock.json`, on top of a pinned open-source Code-OSS
distribution. Features and fixes belong in
[vanbaalon/wolfbook](https://github.com/vanbaalon/wolfbook); they reach the app when the pin is
bumped.

## Requirements for users

A licensed Wolfram installation (Mathematica or Wolfram Engine). The app does not include a
Wolfram kernel.

## Planned layout

```
app.config.json        base distribution pin and product identity
extension.lock.json    pinned Wolfbook release
product/               product.json overrides, icons, built-in extension allow-list
shell-extension/       app-only defaults, welcome page, update notice
scripts/               fetch-base, sync-extension, assemble, sign, package, verify, dev
patches/               source patches, used only if a from-source build becomes necessary
test/                  smoke and acceptance tests
```

Build output (`build/`, `dist/`) and download caches are never committed.

## Licence

The packaging code in this repository is MIT-licensed (see `LICENSE`). The bundled components
keep their own licences: Code-OSS and VSCodium (MIT), Wolfbook (see its repository).
