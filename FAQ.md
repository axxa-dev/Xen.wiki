# FAQ

## Is XEN ready for my project?

It is a development pre-release: there is no supported stable version and any `0.1.0-dev.N` may change the API. The [limits in the README](https://github.com/axxa-dev/Xen#limits) are kept current; the ones that most often decide the answer:

- **Platforms.** Linux (X11 and Wayland) is verified with real windows on all three backends. Android is verified on one phone and one emulator. The windowless test suite also passes on Windows and macOS in CI, but opening a window on native Windows is not verified, and macOS and iOS are not supported.
- **Accessibility.** Controls describe their role, name and value, and tests can query them, but XEN does not expose them to platform assistive technology yet. An application that must work with a screen reader cannot use XEN today.
- **One window** per application.

## Where is the widget tree?

There is none. Your application is one value that implements `Render`. Each frame it paints primitives into a `Scene` and says which rectangle belongs to which identity; input comes back as `event(identity, event)`. Components are functions or values that paint and declare targets. See [Getting started](Getting-started).

## How do I keep state for a component?

In your application, next to the rest of the state. A list keeps a `ListState`, a text field an `Editor`, an animated marker a `Transition`; the component borrows it for the frame. Nothing lives inside the engine between frames.

## Why did my application stop drawing?

It is idle, which is the default: `render` returned `None` and nothing asked for another frame. Input that an `event` handler consumes (returns `true`) requests one. For animation call `scene.request_frame_in(..)` or return `Some(delay)` while something moves; for work finished on another thread keep the `Redraw` handle from `Render::mounted` and call `request()`.

## I asked for Vulkan and got an error instead of a window

That is intended. A backend requested explicitly (`Renderer::Exact(Backend::Vulkan)`) and unavailable is an error; XEN never switches renderer silently. Use `Renderer::Auto` to try Vulkan, then OpenGL ES, then software, or `Renderer::Prefer(..)`.

## Does Android need a patched `winit`?

No. On Android XEN reads the activity's events itself and does not run `winit`'s Android event loop: destroying the activity ends the run, and a replacement activity starts a new one in the same process. XEN does require exactly `winit` 0.31.0-beta.5 while 0.31 is a pre-release; an application that names `winit` itself must name the same version.

## Why does text not appear?

With the default `bundled-font` feature Noto Sans is included and text draws without setup. Without it you must register a typeface before measuring or painting; with an empty chain, text without an explicit font measures zero and is not drawn. Colour emoji are drawn in one ink, or not at all when the font has no outline for them.

## How do I test an interface?

With `xen::Headless`: it runs the same input resolution as a real window, on the software rasterizer, with time under your control. Find controls by role and name (`click_on(Role::Button, "Save")`) and assert on your state or on `pixels()`. Do not call `Render::event` directly: that skips the resolution the host guarantees. A complete test is in the [agent guide](https://github.com/axxa-dev/Xen/blob/main/skills/xen/SKILL.md#test-it-without-a-window).

## How fast is it?

No benchmark results are published for the current revision. The [measurement procedure](https://github.com/axxa-dev/Xen/blob/main/docs/development.md) says how to reproduce them: composition, preparation, rasterization, presentation and idle are measured separately, and a figure from one machine or backend is not extrapolated to another.

## Is XEN a fork of GPUI or Freya? GitHub lists it as depending on them

No. XEN is its own engine. It started from ideas in gpui-pre and gpui-mobile, and a few fragments were adapted from them; [`NOTICE`](https://github.com/axxa-dev/Xen/blob/main/NOTICE) lists every adapted fragment with its revision and licence, and the projects used only as design references. XEN does not depend on GPUI or Freya and promises no API compatibility with them. GitHub's dependency graph reads every manifest in a repository, including the comparison benchmarks under [`bench/freya`](https://github.com/axxa-dev/Xen/tree/main/bench/freya) and [`bench/gpui`](https://github.com/axxa-dev/Xen/tree/main/bench/gpui), which draw the same workload with those toolkits. None of the published crates depends on either.

## How do I add a library to XEN?

As a crate, never by changing the engine: a component (`Element`), a reader that returns a resource the engine draws, or a companion that works beside the application (`xen::Extension`). `python3 tools/new-extension.py` starts one with a passing test; the guide is [`docs/user/extensions.md`](https://github.com/axxa-dev/Xen/blob/main/docs/user/extensions.md).

## What is the license?

Apache-2.0. Each crate ships the license text and the provenance notice.

## Where do I ask a question or propose something?

In [Discussions](https://github.com/axxa-dev/Xen/discussions). **Q&A** is for how to do something with XEN, **Ideas** for a missing primitive, port or component, and **Show and tell** for an application, component or extension you built. An application can also be listed on [the Apps page](https://xen.axxa.dev/apps).

## Where do I report a problem?

Search the [issue tracker](https://github.com/axxa-dev/Xen/issues) first, then [open a report](https://github.com/axxa-dev/Xen/issues/new/choose): the form asks for the version or revision, the platform, the renderer, what you expected and what happened, and a minimal example with synthetic data. A possible vulnerability does not go to the public tracker: use **Security → Report a vulnerability** on the repository if it is offered, or ask a maintainer for a private channel without describing the issue.
