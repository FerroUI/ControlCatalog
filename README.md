# ControlCatalog on FerroUI

This repository is the deployment of the browser site of the ControlCatalog of
[FerroUI](https://github.com/wieslawsoltes/FerroUI), a cross-platform UI framework for Rust. The
catalog shows the controls of FerroUI with their samples, in the themes of the framework, as a
WebAssembly module on a canvas.

**Open it in the browser:** https://ferroui.com/ControlCatalog/

The catalog is the sample
[`samples/ControlCatalog`](https://github.com/wieslawsoltes/FerroUI/tree/main/samples/ControlCatalog)
of FerroUI, with its browser host `samples/ControlCatalog.Browser` and the host page in its `wwwroot/`. Both
live in the FerroUI submodule of this repository, so this repository holds no copy of the
application: only the submodule and the workflow that builds the site from it and publishes it to
GitHub Pages.

## Repository layout

| Path | Content |
|---|---|
| `FerroUI/` | FerroUI as a git submodule, pinned to a commit of its `main`; the catalog, its browser host and the framework crates build from it |
| `.github/workflows/ci.yml` | the build of the site, its tests in headless Chrome and its deployment to GitHub Pages |
| `.github/workflows/follow-main.yml` | the deployment of the site FerroUI's Pages workflow built and tested, at the newest commit of FerroUI's `main` |

## Build

Every push to `main` builds the site and deploys it to GitHub Pages; pull requests build and test
it without deploying. The workflow builds the site as the Pages workflow of FerroUI does: the
module without threads and the module with threads, composed into one site whose host page loads
the one the browser can run. To build the site yourself:

```sh
git clone --recurse-submodules https://github.com/FerroUI/ControlCatalog.git
cd ControlCatalog
FerroUI/scripts/browser/setup.sh --threads .tools
source .tools/env.sh
FerroUI/scripts/build-browser.sh control-catalog-browser --both
```

`setup.sh` installs the browser toolchain FerroUI pins (the `wasm32-unknown-emscripten` target,
Emscripten, the `wasm-bindgen` command-line tool and, with `--threads`, the toolchain of the module
with threads); see
[FerroUI/docs/porting/browser-platform.md](https://github.com/wieslawsoltes/FerroUI/blob/main/docs/porting/browser-platform.md).
The site is written to `FerroUI/target/browser-both/control-catalog-browser`; serve that directory
with any static web server. Without `--both` and `--threads` the script builds only the module
without threads, which is quicker, into `FerroUI/target/browser/control-catalog-browser`.

The published site is packaged with brotli (`--both --brotli`): GitHub Pages compresses with gzip
only, so each module is published as `<module>.wasm.br` and the loader of the page decodes it while
it downloads. For a local server that negotiates compression itself, build without `--brotli`.

## Update FerroUI

The published site follows FerroUI's `main` by itself. Every push to FerroUI's `main` runs its Pages
workflow, which builds this site, tests it in headless Chrome and checks its size budget.
`.github/workflows/follow-main.yml` looks for the newest successful run of that workflow every 15
minutes. When its commit is newer than the submodule, it deploys that run's site here and moves the
submodule to the commit, so the submodule always names the commit the published site was built from.
Nothing is built a second time, and a commit of FerroUI whose site failed its tests is not published.

To pin a commit by hand, point the submodule at it and push; the push to `main` builds the site from
the submodule with `ci.yml` and publishes it:

```sh
git -C FerroUI fetch origin && git -C FerroUI checkout origin/main
git add FerroUI
git commit -m "Update FerroUI"
git push
```

## Licence

MIT, as FerroUI ([LICENSE](LICENSE)). See [NOTICE.md](NOTICE.md) for the notices of the catalog.
