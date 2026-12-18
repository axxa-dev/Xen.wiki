# For coding agents

XEN does not look like the UI toolkits a language model has seen most: there is no widget tree, no hooks, no signals and no markup. An agent that guesses from GPUI, Freya, Slint or egui will invent API that does not exist. Give it the guide instead.

## The guide

**[`skills/xen/SKILL.md`](https://github.com/axxa-dev/Xen/blob/main/skills/xen/SKILL.md)** is one file with the model, the dependency lines, the kit controls, text input, motion, a headless test and the common mistakes.

- Raw text for a tool that fetches URLs: `https://raw.githubusercontent.com/axxa-dev/Xen/main/skills/xen/SKILL.md`
- Its Rust examples are documentation tests of `xen-kit`: they are compiled, and the headless test is run, every time the project's gate runs. If the API changes, the guide fails the build until it is corrected.
- It is a standard skill file (front matter with `name` and `description`), so it can be copied into the skills directory of an agent that supports them.

A shorter index for agents that start from the website is [`llms.txt`](https://xen.axxa.dev/llms.txt).

## What to tell the agent

1. Read the guide before writing any XEN code.
2. Keep all state in the one value that implements `Render`; never store closures, handles or references to the scene between frames.
3. Use an `enum Action` as identity; put the stable data id in the variant (`Action::Open(ItemId)`), not a row index.
4. Test through `xen::Headless`, finding controls by role and name, not by coordinates.
5. If a name is not in the guide, check [`docs/semantics.md`](https://github.com/axxa-dev/Xen/blob/main/docs/semantics.md) or the rustdoc on [docs.rs](https://docs.rs/xen-ui) instead of guessing.

## Reporting what the agent found

An agent must have its user's permission before it opens an issue. A report needs the revision or version, the operating system, the renderer, what was expected and what happened, and a minimal example with synthetic data. A possible vulnerability does not go to the public tracker: use **Security → Report a vulnerability** on the repository if it is offered, or ask a maintainer for a private channel without describing the issue.
