# XEN

XEN is a native Rust UI engine. The application composes a flat scene every frame; XEN turns that scene into pixels on a software rasterizer, OpenGL ES or Vulkan, and turns platform input into one stream of targeted events. There is no widget tree, no markup language and no stored callbacks.

> **Development pre-release.** Every release is `0.1.0-dev.N` and any of them can change the API. Require one exactly and read the [current limits](https://github.com/axxa-dev/Xen#limits) first.

## Start here

| I want to… | Go to |
|---|---|
| Open a first window in five minutes | [Getting started](Getting-started) |
| Use the ready-made controls | [Components](Components) |
| Have a coding agent write XEN code | [For coding agents](For-coding-agents) |
| Know whether XEN fits my project | [FAQ](FAQ) |
| Ask a question, propose an idea or show what I built | [Discussions](https://github.com/axxa-dev/Xen/discussions) |
| Try the controls in a browser | [Interactive Studio](https://xen.axxa.dev/try) |
| See how a frame goes from input to pixels | [Architecture map](https://xen.axxa.dev/architecture) |
| Read the exact rules | [Documentation](https://xen.axxa.dev/docs) |

## Crates

| Crate | Role |
|---|---|
| [`xen-ui`](https://crates.io/crates/xen-ui) (library `xen`) | Host, input resolution, text, software rasterizer, OpenGL ES and Vulkan backends |
| [`xen-kit`](https://crates.io/crates/xen-kit) | Standard controls, written only against the public API |
| [`xen-scene`](https://crates.io/crates/xen-scene) | Scene, layout, event and key vocabulary; re-exported by `xen-ui` |
| [`xen-terminal`](https://crates.io/crates/xen-terminal), [`xen-vector`](https://crates.io/crates/xen-vector), [`xen-meter`](https://crates.io/crates/xen-meter), [`xen-reach`](https://crates.io/crates/xen-reach), [`xen-fonts`](https://crates.io/crates/xen-fonts) | Optional extensions |
| [`xen-android-ime`](https://crates.io/crates/xen-android-ime) | Android text-input bridge used by `xen-ui` |

## Where the truth lives

This wiki is a short way in. The repository is the source: the [README](https://github.com/axxa-dev/Xen#readme), [`docs/semantics.md`](https://github.com/axxa-dev/Xen/blob/main/docs/semantics.md) (what each concept guarantees), [`docs/architecture.md`](https://github.com/axxa-dev/Xen/blob/main/docs/architecture.md) (how it works), [`docs/decisions/`](https://github.com/axxa-dev/Xen/tree/main/docs/decisions) (why) and [`docs/changes.json`](https://github.com/axxa-dev/Xen/blob/main/docs/changes.json) (what changed). If a page here disagrees with them, they are right.

Applications built with XEN are listed on [the site](https://xen.axxa.dev/apps).
