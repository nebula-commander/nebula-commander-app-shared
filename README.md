# Nebula Commander app-shared

What the native Nebula Commander apps have in common. The apps themselves use each
platform's own toolkit, so there is **no shared UI code** here:

| App | Toolkit |
|-----|---------|
| [app-windows](https://github.com/nebula-commander/nebula-commander-app-windows) | WinUI 3 |
| [app-linux](https://github.com/nebula-commander/nebula-commander-app-linux) | GTK4 / libadwaita |
| [app-macos](https://github.com/nebula-commander/nebula-commander-app-macos) | SwiftUI |

They look and feel native, but they must work and navigate the same way. This repo is
how they stay in step.

## Contents

| Path | Purpose |
|------|---------|
| `spec/` | Design spec: page map, navigation, status states, tray menu, behaviour rules |
| `brand/` | Icon and logo sources (SVG) and the script that generates each platform's formats |
| `strings/` | One catalog of user-facing text, and generators for each platform's format |
| `contract-tests/` | A fake service that speaks the service API schema, and fixtures for each state |

## What does not live here

- **The service API schema.** The service repo owns it. This repo pins a released
  version of it for the fake service and fixtures.
- **Installers and update signing.** See nebula-commander-distribution.
- **App code.** Each app implements the spec itself.

## Using it from an app

Pin this repo as a git submodule at a release tag (or pull the release tarball in CI).
Apps upgrade on purpose, so a spec change can't break an app build unannounced.

## Versioning

Semantic versioning. A change to the spec's behaviour is a minor or major release;
wording and asset changes are patch releases. Release notes say which apps need work.

## License

Not decided yet. The apps are GPL-3.0-or-later; brand assets and the spec may need a
different license from code.
