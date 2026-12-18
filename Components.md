# Components

`xen-kit` is the standard set of controls. It is written only against the public API of the engine, so anything it does, your own component can do too.

```toml
[dependencies]
xen = { package = "xen-ui", version = "=0.1.0-dev.1" }
xen-kit = "=0.1.0-dev.1"
```

Use the newest version from [crates.io](https://crates.io/crates/xen-kit/versions), the same for both crates.

## How a control is used

A control is a value built during `render` and consumed by `.paint(scene, rect)`. It is not kept between frames. Bring `xen::Element` into scope for `.paint`, and pass a `Theme` by reference.

```rust
use xen::{Align, Element};
use xen_kit::{Button, Theme};

let theme = Theme::dark();
Button::new(
    Action::Add,
    theme.strong_label("Add", theme.on_accent).align(Align::Center),
    &theme,
)
.primary()
.paint(scene, rect);
```

The press arrives in `Render::event` as `(Action::Add, Event::Press)`.

## The controls

| Control | Compose in `render` | Handle in `event` |
|---|---|---|
| `Button` | `Button::new(Action::Save, theme.label("Save", theme.text), &theme)`, `.primary()`, `.enabled(false)`, `.bare()` | `(Action::Save, Event::Press)` |
| `Switch` | `Switch::new(Action::Sound, self.sound, &theme).named("Sound")` | `Switch::toggled(&event, self.sound)` returns `Option<bool>` |
| `Slider` | `Slider::new(Action::Level, self.level, 0.0..=100.0, &theme).named("Level")` | `Slider::changed(&event, 0.0..=100.0)` returns `Option<f32>` |
| `Tabs` | `Tabs::new(&["Day", "Month"], self.tab, &theme).on_select(Action::Tab)` | `(Action::Tab(i), Event::Press)` |
| `TextField` | `TextField::new(Action::Title, &mut self.title, &theme).placeholder("Name").focused(self.editing)` | `Event::Input(..)`; the engine edits the `Editor` you own |
| `List` | `List::new(Action::Scroll, &mut self.list, count, row_height, &theme).named("Stars").on_select(Action::Choose).row(...)` | `List::scrolled(&event, &mut self.list)`, `(Action::Choose(i), Event::Press)` |
| `Dialog` | `Dialog::new(panel, content, &theme).named("Review").on_dismiss(Action::Close)` | `(Action::Close, Event::Press)` |

Also in the kit: `Strip`, scrollbars, `Tooltip`, popups, segmented selectors and a pull switch whose motion style is chosen independently (`xen_kit::motion`).

Two patterns cover every control:

- **Event at composition.** `on_select(Action::Tab)` takes the enum variant as a function; the index is bound while painting, once per visible item.
- **Event at input.** `Switch::toggled` and `Slider::changed` are pure functions that read the engine's event and return the control's own value. Nothing is registered.

## Themes

`Theme::dark()` and `Theme::light()` are plain values. Derive a variant with struct update syntax:

```rust
let theme = Theme { accent: 0xf2cb90, on_accent: 0x20180d, ..Theme::dark() };
```

## Your own control

Compose primitives and declare the target; no registration is needed.

```rust
use xen::{Element, element};

element(|s, r| s.quad(r, 10., 0xf2cb90))
    .padded(4., 8.)
    .on_press(Action::Rate(3))
    .paint(scene, cell);
```

For a reusable type implement `Element<A>`. If something cannot be expressed with public primitives, that is a missing primitive: please [open an issue](https://github.com/axxa-dev/Xen/issues).

## Reference

- Every control with its options: [`kit/README.md`](https://github.com/axxa-dev/Xen/blob/main/kit/README.md)
- One complete program per control: [`site/examples/`](https://github.com/axxa-dev/Xen/tree/main/site/examples)
- All of them in one window: `cargo run --release -p xen-kit --example gallery` from a checkout
- Writing an extension crate: [`docs/user/extensions.md`](https://github.com/axxa-dev/Xen/blob/main/docs/user/extensions.md)
