# Getting started

You need Rust 1.92 or newer and Linux (X11 or Wayland). Android is covered at the end.

## 1. Create the project

```sh
cargo new lamp
cd lamp
```

Add the engine to `Cargo.toml`. Use the newest version listed on [crates.io](https://crates.io/crates/xen-ui/versions) and keep the `=`: a development release may change the API, so a looser requirement can break the build without any change on your side.

```toml
[dependencies]
xen = { package = "xen-ui", version = "=0.1.0-dev.1" }
```

## 2. Write the application

An application is one value that implements `Render`. Replace `src/main.rs`:

```rust
use std::time::Duration;
use xen::{Event, Rect, Render, Renderer, Scene, run_with_renderer};

#[derive(Clone, Copy, PartialEq, Eq)]
enum Action {
    Toggle,
}

struct Lamp {
    on: bool,
}

impl Render for Lamp {
    type Action = Action;

    // Every targeted input arrives here, addressed to the identity that was under it.
    fn event(&mut self, target: Action, event: Event) -> bool {
        match (target, event) {
            (Action::Toggle, Event::Press) => {
                self.on = !self.on;
                true // consumed: a frame is requested
            }
            _ => false,
        }
    }

    // Called only when something changed. Returning None means "idle until the next event".
    fn render(&mut self, scene: &mut Scene<Action>, bounds: Rect) -> Option<Duration> {
        scene.quad(bounds, 0., 0x10_18_20);
        let button = Rect::new(24., 24., 160., 48.);
        let pressed = scene.feedback.pressed == Some(Action::Toggle);
        scene.quad(button, 8., if pressed { 0x2f_7f_e0 } else { 0x20_60_c0 });
        scene.label(40., 38., 18., true, 0xff_ff_ff, if self.on { "On" } else { "Off" });
        scene.control(button, Action::Toggle);
        None
    }
}

fn main() -> Result<(), String> {
    run_with_renderer("Lamp", Renderer::Auto, Lamp { on: false })
}
```

```sh
cargo run
```

Press the blue button: its label toggles.

## 3. What just happened

- **`Action` is the identity.** While painting you said "this rectangle is `Action::Toggle`" with `scene.control`. XEN keeps no tree of widgets; it only remembers, for one frame, which rectangle belongs to which value.
- **Input came back addressed.** The press arrived as `event(Action::Toggle, Event::Press)`. You changed state and returned `true`, which asks for a new frame.
- **`render` painted the whole window again** from the new state, then returned `None`: no more frames until the next event. An idle XEN application draws nothing.
- **Hover, pressed and focus are read while painting** from `scene.feedback`. They are never stored in your state.

## 4. Choose the renderer

`Renderer::Auto` tries Vulkan, then OpenGL ES, then the software rasterizer. To require one and get an error instead of a fallback:

```rust
use xen::{Backend, Renderer};
let renderer = Renderer::Exact(Backend::Software); // or Backend::OpenGl, Backend::Vulkan
```

## 5. Next

- Add the standard controls: [Components](Components).
- Test without a window: `xen::Headless` runs the same input resolution as a real window. The [agent guide](https://github.com/axxa-dev/Xen/blob/main/skills/xen/SKILL.md#test-it-without-a-window) has a complete test.
- Ten small complete programs, one per control: [`site/examples/`](https://github.com/axxa-dev/Xen/tree/main/site/examples), also runnable in the [Studio](https://xen.axxa.dev/try).

## Android

The same `Render` value runs on Android. The native entry point receives the activity and passes it to `xen::run`; `run` returns when the activity is destroyed, and a new activity calls the entry point again in the same process. XEN reads activity events itself, so no patched `winit` is needed. Text input needs the activity class and bridge described in [`docs/architecture.md`](https://github.com/axxa-dev/Xen/blob/main/docs/architecture.md). A working example is [`bench/android/`](https://github.com/axxa-dev/Xen/tree/main/bench/android).
