---
title: "rattles GitHub 技术文档"
category: references
tags: [github, rattles]
sources: ["https://github.com/vyfor/rattles"]
created: 2026-11-12T09:01:01Z
updated: 2026-11-12T09:01:01Z
summary: "GitHub 仓库 vyfor/rattles 的代码结构、README 与示例，由 gitingest 抓取（Rust 终端 spinner 库，no_std 友好）"
github_repo: "vyfor/rattles"
github_branch: "master"
---

# vyfor/rattles

> 通过 gitingest 于 2026-11-12 抓取自 https://github.com/vyfor/rattles

Directory structure:
└── vyfor-rattles/
    ├── README.md
    ├── Cargo.toml
    ├── LICENSE-APACHE
    ├── LICENSE-MIT
    ├── examples/
    │   ├── no_std.rs
    │   ├── ratatui.rs
    │   └── showcase.rs
    ├── src/
    │   ├── clock.rs
    │   ├── lib.rs
    │   ├── macros.rs
    │   ├── size.rs
    │   ├── ticked.rs
    │   ├── timed.rs
    │   ├── util.rs
    │   └── presets/
    │       ├── mod.rs
    │       ├── arrows/
    │       │   └── mod.rs
    │       ├── ascii/
    │       │   └── mod.rs
    │       ├── braille/
    │       │   └── mod.rs
    │       └── emoji/
    │           └── mod.rs
    └── .github/
        └── workflows/
            └── rust.yml

================================================
FILE: README.md
================================================
# 🪇 Rattles

![Demo](./.github/assets/demo.gif)

**Rattles** is a minimal, dependency-free terminal spinner/throbber library for Rust. It makes no assumptions about how the output will be used.

## Quick Start

```sh
cargo add rattles
```

### Minimal example

```rust
use std::{io::Write, time::Duration};
use rattles::presets::prelude as presets;

fn main() {
    let rattle = presets::waverows();

    // change default interval
    // let rattle = presets::waverows().set_interval(Duration::from_millis(100));

    // reverse direction
    // let rattle = presets::waverows().reverse();

    loop {
        print!("\r{}", rattle.current_frame());
        std::io::stdout().flush().unwrap();
        std::thread::sleep(Duration::from_millis(20));
    }
}
```

### Custom keyframes

```rust
rattle!(
    Custom, // struct name
    custom, // method name
    1,      // row count (width of the spinner)
    100,    // interval in milliseconds
    ["⣾", "⣷", "⣯", "⣟", "⣻", "⣽", "⣾"] // keyframes
)
```

### `no_std`

`rattles` enables the `std` feature by default. To opt out:

```sh
cargo add rattles --no-default-features
```

Without `std`, the global clock is unavailable. Animations can still be driven three ways:

- Time-based, with an external clock: 
    ```rs
    rattle.frame_at(elapsed)
    ```
- Index-based:
    ```rs
    rattle.frame(n)
    ```
- Tick-based:
    ```rust
    let mut rattle = presets::dots().into_ticked();
    rattle.tick();
    let frame = rattle.current_frame();
    ```
    Note that `TickedRattler` is stateful and must be stored outside the render loop.

## Presets

Built-in presets are organized by category:

- `presets::arrows`
- `presets::ascii`
- `presets::braille`
- `presets::emoji`

A prelude is available `rattles::prelude`.

## Examples

- a minimal ratatui [example](./examples/ratatui.rs)
- a no_std-oriented [example](./examples/no_std.rs)

## Acknowledgements

Rattles includes spinners sourced from these wonderful projects. We gratefully acknowledge their work.

- [sindresorhus/cli-spinners](https://github.com/sindresorhus/cli-spinners)
- [gunnargray-dev/unicode-animations](https://github.com/gunnargray-dev/unicode-animations)

## Licensing

Dual licensed under MIT OR Apache-2.0 at your discretion. See [LICENSE-MIT](LICENSE-MIT) and [LICENSE-APACHE](LICENSE-APACHE) for details.



================================================
FILE: Cargo.toml
================================================
[package]
authors = ["vyfor"]
categories = ["command-line-interface", "no-std", "no-std::no-alloc"]
description = "Minimal terminal spinners/throbbers for Rust"
edition = "2024"
keywords = ["terminal", "tui", "spinner", "throbber", "ratatui"]
license = "MIT OR Apache-2.0"
name = "rattles"
repository = "https://github.com/vyfor/rattles"
version = "0.3.1"

[lib]
crate-type = ["lib"]

[features]
default = ["std"]
std = []

[dev-dependencies]
crossterm = "0.29"
ratatui = "0.30"



================================================
FILE: LICENSE-APACHE
================================================

                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   APPENDIX: How to apply the Apache License to your work.

      To apply the Apache License to your work, attach the following
      boilerplate notice, with the fields enclosed by brackets "[]"
      replaced with your own identifying information. (Don't include
      the brackets!)  The text should be enclosed in the appropriate
      comment syntax for the file format. We also recommend that a
      file or class name and description of purpose be included on the
      same "printed page" as the copyright notice for easier
      identification within third-party archives.

   Copyright 2026 vyfor

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.



================================================
FILE: LICENSE-MIT
================================================
MIT License

Copyright (c) 2026 vyfor

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.



================================================
FILE: examples/no_std.rs
================================================
#![no_std]

use core::time::Duration;
use rattles::presets::prelude as presets;

fn using_ticked() {
    let mut rattle = presets::dots().into_ticked();

    for _ in 0..8 {
        let _frame = rattle.current_frame();

        // do something with frame

        rattle.tick();
    }
}

// a simple clock for demonstration purposes
struct UserClock {
    elapsed_ms: u64,
}

impl UserClock {
    fn new() -> Self {
        Self { elapsed_ms: 0 }
    }

    fn elapsed(&self) -> Duration {
        Duration::from_millis(self.elapsed_ms)
    }

    fn tick_ms(&mut self, delta_ms: u64) {
        self.elapsed_ms += delta_ms;
    }
}

fn using_user_clock() {
    let rattle = presets::dots();
    let mut clock = UserClock::new();

    for _ in 0..8 {
        let elapsed = clock.elapsed();
        let _frame = rattle.frame_at(elapsed);

        // do something with frame

        clock.tick_ms(80);
    }
}

fn using_frame_index() {
    let rattle = presets::dots();

    for i in 0..8 {
        let _frame = rattle.frame(i);

        // do something with frame
    }
}

fn main() {
    using_ticked();
    using_user_clock();
    using_frame_index();
}



================================================
FILE: examples/ratatui.rs
================================================
use std::time::Duration;

use crossterm::event;
use ratatui::{
    layout::{Alignment, Constraint, Direction, Layout},
    widgets::Paragraph,
};
use rattles::presets::prelude as presets;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    ratatui::run(|terminal| {
        loop {
            terminal.draw(|frame| {
                let area = frame.area();
                let layout = Layout::default()
                    .direction(Direction::Vertical)
                    .constraints([
                        Constraint::Fill(1),
                        Constraint::Length(1),
                        Constraint::Fill(1),
                    ])
                    .split(area);

                let spinner =
                    Paragraph::new(presets::dots().current_frame()).alignment(Alignment::Center);

                frame.render_widget(spinner, layout[1]);
            })?;

            if event::poll(Duration::from_millis(10))? {
                break;
            }

            std::thread::sleep(std::time::Duration::from_millis(33));
        }

        Ok(())
    })
}



================================================
FILE: examples/showcase.rs
================================================
use rattles::presets;
use std::cell::RefCell;
use std::io;
use std::rc::Rc;
use std::time::Duration;

use crossterm::{
    event::{self, Event, KeyCode, KeyEventKind, KeyModifiers},
    execute,
    terminal::{EnterAlternateScreen, LeaveAlternateScreen, disable_raw_mode, enable_raw_mode},
};
use ratatui::{
    Terminal,
    backend::CrosstermBackend,
    layout::{Constraint, Direction, Layout},
    style::{Modifier, Style},
    text::Line,
    widgets::{Block, Borders, Paragraph},
};

struct Entry {
    label: &'static str,
    tick: Box<dyn FnMut() -> &'static str>,
    toggle_reverse: Box<dyn FnMut()>,
}

enum DirectionalRattler<T: rattles::Rattle> {
    Forward(rattles::Rattler<T, false>),
    Reverse(rattles::Rattler<T, true>),
}

impl<T: rattles::Rattle> DirectionalRattler<T> {
    fn tick_now(&mut self) -> &'static str {
        match self {
            Self::Forward(rattler) => rattler.current_frames()[0],
            Self::Reverse(rattler) => rattler.current_frames()[0],
        }
    }

    fn toggle_reverse(&mut self) {
        *self = match std::mem::replace(self, Self::Forward(rattles::Rattler::new())) {
            Self::Forward(rattler) => Self::Reverse(rattler.reverse()),
            Self::Reverse(rattler) => Self::Forward(rattler.reverse()),
        };
    }
}

impl Entry {
    fn new<T>(label: &'static str, rattler: rattles::Rattler<T>) -> Self
    where
        T: rattles::Rattle + 'static,
    {
        let shared = Rc::new(RefCell::new(DirectionalRattler::Forward(rattler)));
        let tick_shared = Rc::clone(&shared);
        let reverse_shared = Rc::clone(&shared);

        Self {
            label,
            tick: Box::new(move || tick_shared.borrow_mut().tick_now()),
            toggle_reverse: Box::new(move || reverse_shared.borrow_mut().toggle_reverse()),
        }
    }

    fn toggle_reverse(&mut self) {
        (self.toggle_reverse)();
    }
}

struct Category {
    title: &'static str,
    entries: Vec<Entry>,
}

impl Category {
    fn toggle_reverse(&mut self) {
        for entry in &mut self.entries {
            entry.toggle_reverse();
        }
    }
}

struct TerminalGuard;

impl TerminalGuard {
    fn install() -> io::Result<Self> {
        enable_raw_mode()?;
        execute!(io::stdout(), EnterAlternateScreen)?;
        Ok(Self)
    }
}

impl Drop for TerminalGuard {
    fn drop(&mut self) {
        let _ = disable_raw_mode();
        let _ = execute!(io::stdout(), LeaveAlternateScreen);
    }
}

macro_rules! push_rattler {
    ($entries:expr, $label:literal, $ctor:path) => {{
        $entries.push(Entry::new($label, $ctor()));
    }};
}

fn build_categories() -> Vec<Category> {
    let mut arrows = Vec::new();
    push_rattler!(arrows, "arrow", presets::arrows::arrow);
    push_rattler!(arrows, "double_arrow", presets::arrows::double_arrow);

    let mut ascii = Vec::new();
    push_rattler!(ascii, "dqpb", presets::ascii::dqpb);
    push_rattler!(ascii, "rolling_line", presets::ascii::rolling_line);
    push_rattler!(ascii, "simple_dots", presets::ascii::simple_dots);
    push_rattler!(
        ascii,
        "simple_dots_scrolling",
        presets::ascii::simple_dots_scrolling
    );
    push_rattler!(ascii, "arc", presets::ascii::arc);
    push_rattler!(ascii, "balloon", presets::ascii::balloon);
    push_rattler!(ascii, "circle_halves", presets::ascii::circle_halves);
    push_rattler!(ascii, "circle_quarters", presets::ascii::circle_quarters);
    push_rattler!(ascii, "point", presets::ascii::point);
    push_rattler!(ascii, "square_corners", presets::ascii::square_corners);
    push_rattler!(ascii, "toggle", presets::ascii::toggle);
    push_rattler!(ascii, "triangle", presets::ascii::triangle);
    push_rattler!(ascii, "grow_horizontal", presets::ascii::grow_horizontal);
    push_rattler!(ascii, "grow_vertical", presets::ascii::grow_vertical);
    push_rattler!(ascii, "noise", presets::ascii::noise);

    let mut braille = Vec::new();
    push_rattler!(braille, "dots", presets::braille::dots);
    push_rattler!(braille, "dots2", presets::braille::dots2);
    push_rattler!(braille, "dots3", presets::braille::dots3);
    push_rattler!(braille, "dots4", presets::braille::dots4);
    push_rattler!(braille, "dots5", presets::braille::dots5);
    push_rattler!(braille, "dots6", presets::braille::dots6);
    push_rattler!(braille, "dots7", presets::braille::dots7);
    push_rattler!(braille, "dots8", presets::braille::dots8);
    push_rattler!(braille, "dots9", presets::braille::dots9);
    push_rattler!(braille, "dots10", presets::braille::dots10);
    push_rattler!(braille, "dots11", presets::braille::dots11);
    push_rattler!(braille, "dots12", presets::braille::dots12);
    push_rattler!(braille, "dots13", presets::braille::dots13);
    push_rattler!(braille, "dots14", presets::braille::dots14);
    push_rattler!(braille, "dots_circle", presets::braille::dots_circle);
    push_rattler!(braille, "sand", presets::braille::sand);
    push_rattler!(braille, "bounce", presets::braille::bounce);
    push_rattler!(braille, "braillewave", presets::braille::wave);
    push_rattler!(braille, "scan", presets::braille::scan);
    push_rattler!(braille, "rain", presets::braille::rain);
    push_rattler!(braille, "pulse", presets::braille::pulse);
    push_rattler!(braille, "snake", presets::braille::snake);
    push_rattler!(braille, "sparkle", presets::braille::sparkle);
    push_rattler!(braille, "cascade", presets::braille::cascade);
    push_rattler!(braille, "columns", presets::braille::columns);
    push_rattler!(braille, "orbit", presets::braille::orbit);
    push_rattler!(braille, "breathe", presets::braille::breathe);
    push_rattler!(braille, "waverows", presets::braille::waverows);
    push_rattler!(braille, "checkerboard", presets::braille::checkerboard);
    push_rattler!(braille, "helix", presets::braille::helix);
    push_rattler!(braille, "fillsweep", presets::braille::fillsweep);
    push_rattler!(braille, "diagswipe", presets::braille::diagswipe);
    push_rattler!(braille, "infinity", presets::braille::infinity);

    let mut emoji = Vec::new();
    push_rattler!(emoji, "hearts", presets::emoji::hearts);
    push_rattler!(emoji, "clock", presets::emoji::clock);
    push_rattler!(emoji, "earth", presets::emoji::earth);
    push_rattler!(emoji, "moon", presets::emoji::moon);
    push_rattler!(emoji, "speaker", presets::emoji::speaker);
    push_rattler!(emoji, "weather", presets::emoji::weather);

    vec![
        Category {
            title: "Arrows",
            entries: arrows,
        },
        Category {
            title: "ASCII",
            entries: ascii,
        },
        Category {
            title: "Braille",
            entries: braille,
        },
        Category {
            title: "Emoji",
            entries: emoji,
        },
    ]
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut categories = build_categories();
    let _guard = TerminalGuard::install()?;
    let backend = CrosstermBackend::new(io::stdout());
    let mut terminal = Terminal::new(backend)?;

    terminal.clear()?;

    loop {
        terminal.draw(|frame| {
            let area = frame.area();
            let outer = Layout::default()
                .direction(Direction::Vertical)
                .constraints([Constraint::Length(1), Constraint::Fill(1)])
                .split(area);

            let hint = Paragraph::new(Line::raw("q - quit | r - reverse"));
            frame.render_widget(hint, outer[0]);

            let row_chunks = Layout::default()
                .direction(Direction::Vertical)
                .constraints([Constraint::Percentage(50), Constraint::Percentage(50)])
                .split(outer[1]);

            let top = Layout::default()
                .direction(Direction::Horizontal)
                .constraints([Constraint::Percentage(50), Constraint::Percentage(50)])
                .split(row_chunks[0]);
            let bottom = Layout::default()
                .direction(Direction::Horizontal)
                .constraints([Constraint::Percentage(50), Constraint::Percentage(50)])
                .split(row_chunks[1]);

            let chunks = [top[0], top[1], bottom[0], bottom[1]];

            for (chunk, category) in chunks.into_iter().zip(categories.iter_mut()) {
                let title = format!(" {} ", category.title);
                let block = Block::default().borders(Borders::ALL).title(Line::styled(
                    title,
                    Style::default().add_modifier(Modifier::BOLD),
                ));

                let content_width = chunk.width.saturating_sub(2) as usize;
                let content_height = chunk.height.saturating_sub(2) as usize;
                let mut lines = vec![String::new(); content_height];

                let frames: Vec<(&'static str, &'static str)> = category
                    .entries
                    .iter_mut()
                    .map(|entry| (entry.label, (entry.tick)()))
                    .collect();

                if !frames.is_empty() && content_width > 0 && content_height > 0 {
                    let max_label = frames
                        .iter()
                        .map(|(label, _)| label.len())
                        .max()
                        .unwrap_or(8);
                    let cell_width = (max_label + 5).max(16);
                    let label_width = max_label.min(cell_width.saturating_sub(2));
                    let cols = (content_width / cell_width).max(1);
                    let item_stride = if content_height >= 2 { 2 } else { 1 };
                    let rows_per_col = (content_height / item_stride).max(1);
                    let visible = rows_per_col.saturating_mul(cols).min(frames.len());

                    for (idx, (label, frame_text)) in frames.into_iter().take(visible).enumerate() {
                        let row = idx % rows_per_col;
                        let col = idx / rows_per_col;
                        let line_idx = row * item_stride;

                        if line_idx >= lines.len() {
                            continue;
                        }

                        let item_text = format!("{label:<label_width$} {frame_text}");
                        let padded = format!("{item_text:<cell_width$}");

                        if col > 0 {
                            lines[line_idx].push(' ');
                        }

                        lines[line_idx].push_str(&padded);
                    }
                }

                let paragraph =
                    Paragraph::new(lines.into_iter().map(Line::raw).collect::<Vec<_>>())
                        .block(block);
                frame.render_widget(paragraph, chunk);
            }
        })?;

        if event::poll(Duration::from_millis(10))?
            && let Event::Key(key) = event::read()?
            && key.kind == KeyEventKind::Press
        {
            let is_ctrl_c = matches!(key.code, KeyCode::Char('c') | KeyCode::Char('C'))
                && key.modifiers.contains(KeyModifiers::CONTROL);

            if is_ctrl_c
                || matches!(
                    key.code,
                    KeyCode::Esc | KeyCode::Char('q') | KeyCode::Char('Q')
                )
            {
                break;
            }

            if matches!(key.code, KeyCode::Char('r') | KeyCode::Char('R')) {
                for category in &mut categories {
                    category.toggle_reverse();
                }
            }
        }

        std::thread::sleep(Duration::from_millis(33));
    }

    Ok(())
}



================================================
FILE: src/clock.rs
================================================
use std::sync::LazyLock;
use std::time::{Duration, Instant};

static INSTANT: LazyLock<Instant> = LazyLock::new(Instant::now);

pub(crate) fn elapsed() -> Duration {
    INSTANT.elapsed()
}



================================================
FILE: src/lib.rs
================================================
#![cfg_attr(not(feature = "std"), no_std)]

#[macro_use]
mod macros;
#[cfg(feature = "std")]
mod clock;
pub mod presets;
mod size;
mod ticked;
mod timed;
mod util;

use core::time::Duration;

pub use size::Size;
pub use ticked::TickedRattler;
pub use timed::Rattler;

pub mod prelude {
    pub use crate::{Rattle, Rattler, Size, TickedRattler, presets::prelude::*};
}

pub trait Rattle: Copy + Default {
    const SIZE: Size;
    const INTERVAL: Duration;
    const FRAMES: &'static [&'static [&'static str]];
}



================================================
FILE: src/macros.rs
================================================
#[macro_export]
macro_rules! rattle {
    ($ty:ident, $fn_name:ident, ($width:literal, $height:literal), $interval_ms:literal, [$($frame:literal),+ $(,)?]) => {
        $crate::rattle!(@impl $ty, $fn_name, $width, $height, $interval_ms, @inline [$($frame),+]);
    };

    ($ty:ident, $fn_name:ident, $width:literal, $interval_ms:literal, [$($frame:literal),+ $(,)?]) => {
        $crate::rattle!(@impl $ty, $fn_name, $width, 1, $interval_ms, @inline [$($frame),+]);
    };

    ($ty:ident, $fn_name:ident, ($width:literal, $height:literal), $interval_ms:literal, $frames:path) => {
        $crate::rattle!(@impl $ty, $fn_name, $width, $height, $interval_ms, @path $frames);
    };

    ($ty:ident, $fn_name:ident, $width:literal, $interval_ms:literal, $frames:path) => {
        $crate::rattle!(@impl $ty, $fn_name, $width, 1, $interval_ms, @path $frames);
    };

    (@impl $ty:ident, $fn_name:ident, $width:literal, $height:literal, $interval_ms:literal, @inline [$($frame:literal),+]) => {
        $crate::rattle!(@emit $ty, $fn_name, $width, $height, $interval_ms, &[$(&[$frame]),+], [$($frame),+]);
    };

    (@impl $ty:ident, $fn_name:ident, $width:literal, $height:literal, $interval_ms:literal, @path $frames:path) => {
        $crate::rattle!(@emit $ty, $fn_name, $width, $height, $interval_ms, $frames, $frames);
    };

    (@emit $ty:ident, $fn_name:ident, $width:literal, $height:literal, $interval_ms:literal, $frames:expr, $docs:tt) => {
        #[derive(Debug, Clone, Copy, Default)]
        pub struct $ty;

        impl $crate::Rattle for $ty {
            const SIZE: $crate::Size = $crate::Size::new($width, $height);
            const INTERVAL: core::time::Duration =
                core::time::Duration::from_millis($interval_ms);
            const FRAMES: &'static [&'static [&'static str]] = $frames;
        }

        #[doc = concat!("```rust\n", stringify!($docs), "\n```")]
        pub fn $fn_name() -> $crate::Rattler<$ty> {
            $crate::Rattler::new()
        }
    };
}



================================================
FILE: src/size.rs
================================================
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct Size {
    pub width: usize,
    pub height: usize,
}

impl Size {
    pub const fn new(width: usize, height: usize) -> Self {
        Self { width, height }
    }
}

impl Default for Size {
    fn default() -> Self {
        Self::new(1, 1)
    }
}



================================================
FILE: src/ticked.rs
================================================
use crate::util::apply_direction;
use crate::{Rattle, Rattler, Size};
use core::marker::PhantomData;
use core::time::Duration;

#[derive(Debug, Clone)]
pub struct TickedRattler<T: Rattle, const REVERSED: bool = false> {
    pub(crate) interval_ms: u64,
    pub(crate) offset: usize,
    pub(crate) current: usize,
    pub(crate) _marker: PhantomData<T>,
}

impl<T: Rattle, const REVERSED: bool> TickedRattler<T, REVERSED> {
    pub fn new() -> Self {
        Self {
            interval_ms: T::INTERVAL.as_millis().max(1) as u64,
            offset: 0,
            current: 0,
            _marker: PhantomData,
        }
    }

    pub fn with_offset(offset: usize) -> Self {
        Self {
            interval_ms: T::INTERVAL.as_millis().max(1) as u64,
            offset: if T::FRAMES.is_empty() {
                0
            } else {
                offset % T::FRAMES.len()
            },
            current: 0,
            _marker: PhantomData,
        }
    }

    pub const fn size(&self) -> Size {
        T::SIZE
    }

    pub fn len(&self) -> usize {
        T::FRAMES.len()
    }

    pub fn is_empty(&self) -> bool {
        T::FRAMES.is_empty()
    }

    pub fn current_frames(&self) -> &'static [&'static str] {
        let len = T::FRAMES.len();
        if len == 0 {
            return &[];
        }

        let shifted = (self.current + self.offset) % len;
        let idx = apply_direction::<REVERSED>(shifted, len);
        &T::FRAMES[idx]
    }

    pub fn current_frame(&self) -> &'static str {
        self.current_frames()[0]
    }

    pub fn index(&self) -> usize {
        let len = T::FRAMES.len();
        if len == 0 {
            return 0;
        }

        apply_direction::<REVERSED>((self.current + self.offset) % len, len)
    }

    pub fn tick(&mut self) -> &'static [&'static str] {
        let len = T::FRAMES.len();
        if len == 0 {
            return &[];
        }

        self.current = (self.current + 1) % len;
        self.current_frames()
    }

    pub fn tick_by(&mut self, steps: usize) -> &'static [&'static str] {
        let len = T::FRAMES.len();
        if len == 0 {
            return &[];
        }

        self.current = (self.current + (steps % len)) % len;
        self.current_frames()
    }

    pub fn reset(&mut self) {
        self.current = 0;
    }

    pub const fn is_reversed(&self) -> bool {
        REVERSED
    }

    pub const fn interval(&self) -> Duration {
        Duration::from_millis(self.interval_ms)
    }

    pub fn set_interval(mut self, interval: Duration) -> Self {
        self.interval_ms = interval.as_millis().max(1) as u64;
        self
    }

    pub fn offset(mut self, offset: usize) -> Self {
        self.offset = if T::FRAMES.is_empty() {
            0
        } else {
            offset % T::FRAMES.len()
        };
        self
    }

    pub fn into_timed(self) -> Rattler<T, REVERSED> {
        Rattler {
            interval_ms: self.interval_ms,
            offset: self.offset,
            _marker: PhantomData,
        }
    }
}

impl<T: Rattle, const REVERSED: bool> Default for TickedRattler<T, REVERSED> {
    fn default() -> Self {
        Self::new()
    }
}

impl<T: Rattle> TickedRattler<T, false> {
    pub fn reverse(self) -> TickedRattler<T, true> {
        TickedRattler {
            interval_ms: self.interval_ms,
            offset: self.offset,
            current: self.current,
            _marker: PhantomData,
        }
    }
}

impl<T: Rattle> TickedRattler<T, true> {
    pub fn reverse(self) -> TickedRattler<T, false> {
        TickedRattler {
            interval_ms: self.interval_ms,
            offset: self.offset,
            current: self.current,
            _marker: PhantomData,
        }
    }
}

impl<T: Rattle, const REVERSED: bool> Iterator for TickedRattler<T, REVERSED> {
    type Item = &'static [&'static str];

    fn next(&mut self) -> Option<Self::Item> {
        Some(self.tick())
    }
}



================================================
FILE: src/timed.rs
================================================
use crate::util::{apply_direction, frame_at};
use crate::{Rattle, Size, TickedRattler};
use core::marker::PhantomData;
use core::time::Duration;

#[cfg(feature = "std")]
use crate::clock;

#[derive(Debug, Clone)]
pub struct Rattler<T: Rattle, const REVERSED: bool = false> {
    pub(crate) interval_ms: u64,
    pub(crate) offset: usize,
    pub(crate) _marker: PhantomData<T>,
}

impl<T: Rattle, const REVERSED: bool> Rattler<T, REVERSED> {
    pub fn new() -> Self {
        Self {
            interval_ms: T::INTERVAL.as_millis().max(1) as u64,
            offset: 0,
            _marker: PhantomData,
        }
    }

    pub fn with_offset(offset: usize) -> Self {
        Self {
            interval_ms: T::INTERVAL.as_millis().max(1) as u64,
            offset: if T::FRAMES.is_empty() {
                0
            } else {
                offset % T::FRAMES.len()
            },
            _marker: PhantomData,
        }
    }

    pub const fn size(&self) -> Size {
        T::SIZE
    }

    pub fn len(&self) -> usize {
        T::FRAMES.len()
    }

    pub fn is_empty(&self) -> bool {
        T::FRAMES.is_empty()
    }

    fn index_at_elapsed(&self, elapsed: Duration) -> usize {
        let len = T::FRAMES.len();
        let base = frame_at(elapsed.as_millis() as u64, self.interval_ms, len);
        let shifted = if len == 0 {
            0
        } else {
            (base + self.offset) % len
        };
        apply_direction::<REVERSED>(shifted, len)
    }

    pub fn frames(&self, index: usize) -> &'static [&'static str] {
        let len = T::FRAMES.len();
        if len == 0 {
            return &[];
        }
        let shifted = (index + self.offset) % len;
        let idx = apply_direction::<REVERSED>(shifted, len);
        &T::FRAMES[idx]
    }

    pub fn frame(&self, index: usize) -> &'static str {
        self.frames(index)[0]
    }

    pub fn frames_at(&self, elapsed: Duration) -> &'static [&'static str] {
        let idx = self.index_at_elapsed(elapsed);
        &T::FRAMES[idx]
    }

    pub fn frame_at(&self, elapsed: Duration) -> &'static str {
        self.frames_at(elapsed)[0]
    }

    #[cfg(feature = "std")]
    pub fn current_frames(&self) -> &'static [&'static str] {
        self.frames_at(clock::elapsed())
    }

    #[cfg(feature = "std")]
    pub fn current_frame(&self) -> &'static str {
        self.current_frames()[0]
    }

    #[cfg(feature = "std")]
    pub fn index(&self) -> usize {
        self.index_at_elapsed(clock::elapsed())
    }

    pub const fn is_reversed(&self) -> bool {
        REVERSED
    }

    pub const fn interval(&self) -> Duration {
        Duration::from_millis(self.interval_ms)
    }

    pub fn set_interval(mut self, interval: Duration) -> Self {
        self.interval_ms = interval.as_millis().max(1) as u64;
        self
    }

    pub fn offset(mut self, offset: usize) -> Self {
        self.offset = if T::FRAMES.is_empty() {
            0
        } else {
            offset % T::FRAMES.len()
        };
        self
    }

    pub fn into_ticked(self) -> TickedRattler<T, REVERSED> {
        TickedRattler {
            interval_ms: self.interval_ms,
            offset: self.offset,
            current: 0,
            _marker: PhantomData,
        }
    }
}

impl<T: Rattle, const REVERSED: bool> Default for Rattler<T, REVERSED> {
    fn default() -> Self {
        Self::new()
    }
}

impl<T: Rattle> Rattler<T, false> {
    pub fn reverse(self) -> Rattler<T, true> {
        Rattler {
            interval_ms: self.interval_ms,
            offset: self.offset,
            _marker: PhantomData,
        }
    }
}

impl<T: Rattle> Rattler<T, true> {
    pub fn reverse(self) -> Rattler<T, false> {
        Rattler {
            interval_ms: self.interval_ms,
            offset: self.offset,
            _marker: PhantomData,
        }
    }
}

#[cfg(feature = "std")]
impl<T: Rattle, const REVERSED: bool> Iterator for Rattler<T, REVERSED> {
    type Item = &'static [&'static str];

    fn next(&mut self) -> Option<Self::Item> {
        Some(self.current_frames())
    }
}



================================================
FILE: src/util.rs
================================================
pub(crate) fn apply_direction<const REVERSED: bool>(index: usize, len: usize) -> usize {
    if len == 0 {
        0
    } else {
        if REVERSED { len - 1 - index } else { index }
    }
}

pub(crate) fn frame_at(elapsed: u64, interval: u64, len: usize) -> usize {
    if len == 0 {
        0
    } else {
        ((elapsed / interval.max(1)) as usize) % len
    }
}



================================================
FILE: src/presets/mod.rs
================================================
pub mod arrows;
pub mod ascii;
pub mod braille;
pub mod emoji;

pub mod prelude {
    pub use super::{
        arrows::arrow,
        ascii::{
            arc, balloon, circle_halves, circle_quarters, dqpb, grow_horizontal, grow_vertical,
            noise, point, rolling_line, simple_dots, simple_dots_scrolling, square_corners, toggle,
            triangle,
        },
        braille::{
            bounce, breathe, cascade, checkerboard, columns, diagswipe, dots, dots_circle, dots2,
            dots3, dots4, dots5, dots6, dots7, dots8, dots9, dots10, dots11, dots12, dots13,
            dots14, fillsweep, helix, orbit, pulse, rain, sand, scan, snake, sparkle, wave,
            waverows, infinity,
        },
        emoji::{clock, earth, hearts, moon, speaker, weather},
    };
}



================================================
FILE: src/presets/arrows/mod.rs
================================================
rattle!(
    Arrow,
    arrow,
    1,
    100,
    ["←", "↖", "↑", "↗", "→", "↘", "↓", "↙"]
);

rattle!(
    DoubleArrow,
    double_arrow,
    1,
    100,
    ["⇐", "⇖", "⇑", "⇗", "⇒", "⇘", "⇓", "⇙"]
);



================================================
FILE: src/presets/ascii/mod.rs
================================================
rattle!(Dqpb, dqpb, 1, 100, ["d", "q", "p", "b"]);

rattle!(
    RollingLine,
    rolling_line,
    3,
    80,
    ["/", "-", "\\", "|", "\\", "-"]
);

rattle!(
    SimpleDots,
    simple_dots,
    3,
    400,
    [".  ", ".. ", "...", "   "]
);

rattle!(
    SimpleDotsScrolling,
    simple_dots_scrolling,
    3,
    200,
    [".  ", ".. ", "...", " ..", "  .", "   "]
);

rattle!(Arc, arc, 1, 100, ["◜", "◠", "◝", "◞", "◡", "◟"]);

rattle!(Balloon, balloon, 1, 120, [".", "o", "O", "o", "."]);

rattle!(CircleHalves, circle_halves, 1, 50, ["◐", "◓", "◑", "◒"]);

rattle!(
    CircleQuarters,
    circle_quarters,
    1,
    120,
    ["◴", "◷", "◶", "◵"]
);

rattle!(Point, point, 3, 200, ["···", "•··", "·•·", "··•", "···"]);

rattle!(SquareCorners, square_corners, 1, 180, ["◰", "◳", "◲", "◱"]);

rattle!(Toggle, toggle, 1, 250, ["⊶", "⊷"]);

rattle!(Triangle, triangle, 1, 50, ["◢", "◣", "◤", "◥"]);

rattle!(
    GrowHorizontal,
    grow_horizontal,
    1,
    120,
    ["▏", "▎", "▍", "▌", "▋", "▊", "▉", "▊", "▋", "▌", "▍", "▎"]
);

rattle!(
    GrowVertical,
    grow_vertical,
    1,
    120,
    ["▁", "▃", "▄", "▅", "▆", "▇", "▆", "▅", "▄", "▃"]
);

rattle!(Noise, noise, 1, 100, ["▓", "▒", "░", " ", "░", "▒"]);



================================================
FILE: src/presets/braille/mod.rs
================================================
rattle!(
    Dots,
    dots,
    1,
    80,
    ["⠋", "⠙", "⠹", "⠸", "⠼", "⠴", "⠦", "⠧", "⠇", "⠏"]
);

rattle!(
    Dots2,
    dots2,
    1,
    80,
    ["⣾", "⣽", "⣻", "⢿", "⡿", "⣟", "⣯", "⣷"]
);

rattle!(
    Dots3,
    dots3,
    1,
    80,
    ["⠋", "⠙", "⠚", "⠞", "⠖", "⠦", "⠴", "⠲", "⠳", "⠓"]
);

rattle!(
    Dots4,
    dots4,
    1,
    80,
    [
        "⠄", "⠆", "⠇", "⠋", "⠙", "⠸", "⠰", "⠠", "⠰", "⠸", "⠙", "⠋", "⠇", "⠆"
    ]
);

rattle!(
    Dots5,
    dots5,
    1,
    80,
    [
        "⠋", "⠙", "⠚", "⠒", "⠂", "⠂", "⠒", "⠲", "⠴", "⠦", "⠖", "⠒", "⠐", "⠐", "⠒", "⠓", "⠋"
    ]
);

rattle!(
    Dots6,
    dots6,
    1,
    80,
    [
        "⠁", "⠉", "⠙", "⠚", "⠒", "⠂", "⠂", "⠒", "⠲", "⠴", "⠤", "⠄", "⠄", "⠤", "⠴", "⠲", "⠒", "⠂",
        "⠂", "⠒", "⠚", "⠙", "⠉", "⠁"
    ]
);

rattle!(
    Dots7,
    dots7,
    1,
    80,
    [
        "⠈", "⠉", "⠋", "⠓", "⠒", "⠐", "⠐", "⠒", "⠖", "⠦", "⠤", "⠠", "⠠", "⠤", "⠦", "⠖", "⠒", "⠐",
        "⠐", "⠒", "⠓", "⠋", "⠉", "⠈"
    ]
);

rattle!(
    Dots8,
    dots8,
    1,
    80,
    [
        "⠁", "⠁", "⠉", "⠙", "⠚", "⠒", "⠂", "⠂", "⠒", "⠲", "⠴", "⠤", "⠄", "⠄", "⠤", "⠠", "⠠", "⠤",
        "⠦", "⠖", "⠒", "⠐", "⠐", "⠒", "⠓", "⠋", "⠉", "⠈", "⠈"
    ]
);

rattle!(
    Dots9,
    dots9,
    1,
    80,
    ["⢹", "⢺", "⢼", "⣸", "⣇", "⡧", "⡗", "⡏"]
);
rattle!(Dots10, dots10, 1, 80, ["⢄", "⢂", "⢁", "⡁", "⡈", "⡐", "⡠"]);

rattle!(
    Dots11,
    dots11,
    1,
    100,
    ["⠁", "⠂", "⠄", "⡀", "⢀", "⠠", "⠐", "⠈"]
);

rattle!(
    Dots12,
    dots12,
    2,
    80,
    [
        "⢀⠀", "⡀⠀", "⠄⠀", "⢂⠀", "⡂⠀", "⠅⠀", "⢃⠀", "⡃⠀", "⠍⠀", "⢋⠀", "⡋⠀", "⠍⠁", "⢋⠁", "⡋⠁", "⠍⠉",
        "⠋⠉", "⠋⠉", "⠉⠙", "⠉⠙", "⠉⠩", "⠈⢙", "⠈⡙", "⢈⠩", "⡀⢙", "⠄⡙", "⢂⠩", "⡂⢘", "⠅⡘", "⢃⠨", "⡃⢐",
        "⠍⡐", "⢋⠠", "⡋⢀", "⠍⡁", "⢋⠁", "⡋⠁", "⠍⠉", "⠋⠉", "⠋⠉", "⠉⠙", "⠉⠙", "⠉⠩", "⠈⢙", "⠈⡙", "⠈⠩",
        "⠀⢙", "⠀⡙", "⠀⠩", "⠀⢘", "⠀⡘", "⠀⠨", "⠀⢐", "⠀⡐", "⠀⠠", "⠀⢀", "⠀⡀"
    ]
);

rattle!(
    Dots13,
    dots13,
    1,
    80,
    ["⣼", "⣹", "⢻", "⠿", "⡟", "⣏", "⣧", "⣶"]
);

rattle!(
    Dots14,
    dots14,
    2,
    80,
    [
        "⠉⠉", "⠈⠙", "⠀⠹", "⠀⢸", "⠀⣰", "⢀⣠", "⣀⣀", "⣄⡀", "⣆⠀", "⡇⠀", "⠏⠀", "⠋⠁"
    ]
);

rattle!(
    Sand,
    sand,
    1,
    80,
    [
        "⠁", "⠂", "⠄", "⡀", "⡈", "⡐", "⡠", "⣀", "⣁", "⣂", "⣄", "⣌", "⣔", "⣤", "⣥", "⣦", "⣮", "⣶",
        "⣷", "⣿", "⡿", "⠿", "⢟", "⠟", "⡛", "⠛", "⠫", "⢋", "⠋", "⠍", "⡉", "⠉", "⠑", "⠡", "⢁"
    ]
);

rattle!(Bounce, bounce, 1, 120, ["⠁", "⠂", "⠄", "⡀", "⠄", "⠂"]);

rattle!(
    DotsCircle,
    dots_circle,
    2,
    80,
    ["⢎ ", "⠎⠁", "⠊⠑", "⠈⠱", " ⡱", "⢀⡰", "⢄⡠", "⢆⡀"]
);

rattle!(
    Wave,
    wave,
    4,
    100,
    [
        "⠁⠂⠄⡀",
        "⠂⠄⡀⢀",
        "⠄⡀⢀⠠",
        "⡀⢀⠠⠐",
        "⢀⠠⠐⠈",
        "⠠⠐⠈⠁",
        "⠐⠈⠁⠂",
        "⠈⠁⠂⠄"
    ]
);

rattle!(
    Scan,
    scan,
    4,
    70,
    [
        "⠀⠀⠀⠀",
        "⡇⠀⠀⠀",
        "⣿⠀⠀⠀",
        "⢸⡇⠀⠀",
        "⠀⣿⠀⠀",
        "⠀⢸⡇⠀",
        "⠀⠀⣿⠀",
        "⠀⠀⢸⡇",
        "⠀⠀⠀⣿",
        "⠀⠀⠀⢸"
    ]
);

rattle!(
    Rain,
    rain,
    4,
    100,
    [
        "⢁⠂⠔⠈",
        "⠂⠌⡠⠐",
        "⠄⡐⢀⠡",
        "⡈⠠⠀⢂",
        "⠐⢀⠁⠄",
        "⠠⠁⠊⡀",
        "⢁⠂⠔⠈",
        "⠂⠌⡠⠐",
        "⠄⡐⢀⠡",
        "⡈⠠⠀⢂",
        "⠐⢀⠁⠄",
        "⠠⠁⠊⡀"
    ]
);

rattle!(Pulse, pulse, 3, 180, ["⠀⠶⠀", "⠰⣿⠆", "⢾⣉⡷", "⣏⠀⣹", "⡁⠀⢈"]);

rattle!(
    Snake,
    snake,
    2,
    80,
    [
        "⣁⡀", "⣉⠀", "⡉⠁", "⠉⠉", "⠈⠙", "⠀⠛", "⠐⠚", "⠒⠒", "⠖⠂", "⠶⠀", "⠦⠄", "⠤⠤", "⠠⢤", "⠀⣤", "⢀⣠",
        "⣀⣀"
    ]
);

rattle!(
    Sparkle,
    sparkle,
    4,
    150,
    ["⡡⠊⢔⠡", "⠊⡰⡡⡘", "⢔⢅⠈⢢", "⡁⢂⠆⡍", "⢔⠨⢑⢐", "⠨⡑⡠⠊"]
);

rattle!(
    Cascade,
    cascade,
    4,
    60,
    [
        "⠀⠀⠀⠀",
        "⠀⠀⠀⠀",
        "⠁⠀⠀⠀",
        "⠋⠀⠀⠀",
        "⠞⠁⠀⠀",
        "⡴⠋⠀⠀",
        "⣠⠞⠁⠀",
        "⢀⡴⠋⠀",
        "⠀⣠⠞⠁",
        "⠀⢀⡴⠋",
        "⠀⠀⣠⠞",
        "⠀⠀⢀⡴",
        "⠀⠀⠀⣠",
        "⠀⠀⠀⢀"
    ]
);
rattle!(
    Columns,
    columns,
    3,
    60,
    [
        "⡀⠀⠀",
        "⡄⠀⠀",
        "⡆⠀⠀",
        "⡇⠀⠀",
        "⣇⠀⠀",
        "⣧⠀⠀",
        "⣷⠀⠀",
        "⣿⠀⠀",
        "⣿⡀⠀",
        "⣿⡄⠀",
        "⣿⡆⠀",
        "⣿⡇⠀",
        "⣿⣇⠀",
        "⣿⣧⠀",
        "⣿⣷⠀",
        "⣿⣿⠀",
        "⣿⣿⡀",
        "⣿⣿⡄",
        "⣿⣿⡆",
        "⣿⣿⡇",
        "⣿⣿⣇",
        "⣿⣿⣧",
        "⣿⣿⣷",
        "⣿⣿⣿",
        "⣿⣿⣿",
        "⠀⠀⠀"
    ]
);

rattle!(
    Orbit,
    orbit,
    1,
    100,
    ["⠃", "⠉", "⠘", "⠰", "⢠", "⣀", "⡄", "⠆"]
);

rattle!(
    Breathe,
    breathe,
    1,
    100,
    [
        "⠀", "⠂", "⠌", "⡑", "⢕", "⢝", "⣫", "⣟", "⣿", "⣟", "⣫", "⢝", "⢕", "⡑", "⠌", "⠂", "⠀"
    ]
);

rattle!(
    WaveRows,
    waverows,
    4,
    90,
    [
        "⠖⠉⠉⠑",
        "⡠⠖⠉⠉",
        "⣠⡠⠖⠉",
        "⣄⣠⡠⠖",
        "⠢⣄⣠⡠",
        "⠙⠢⣄⣠",
        "⠉⠙⠢⣄",
        "⠊⠉⠙⠢",
        "⠜⠊⠉⠙",
        "⡤⠜⠊⠉",
        "⣀⡤⠜⠊",
        "⢤⣀⡤⠜",
        "⠣⢤⣀⡤",
        "⠑⠣⢤⣀",
        "⠉⠑⠣⢤",
        "⠋⠉⠑⠣"
    ]
);

rattle!(
    Checkerboard,
    checkerboard,
    3,
    250,
    ["⢕⢕⢕", "⡪⡪⡪", "⢊⠔⡡", "⡡⢊⠔"]
);

rattle!(
    Helix,
    helix,
    4,
    80,
    [
        "⢌⣉⢎⣉",
        "⣉⡱⣉⡱",
        "⣉⢎⣉⢎",
        "⡱⣉⡱⣉",
        "⢎⣉⢎⣉",
        "⣉⡱⣉⡱",
        "⣉⢎⣉⢎",
        "⡱⣉⡱⣉",
        "⢎⣉⢎⣉",
        "⣉⡱⣉⡱",
        "⣉⢎⣉⢎",
        "⡱⣉⡱⣉",
        "⢎⣉⢎⣉",
        "⣉⡱⣉⡱",
        "⣉⢎⣉⢎",
        "⡱⣉⡱⣉"
    ]
);

rattle!(
    FillSweep,
    fillsweep,
    2,
    100,
    [
        "⣀⣀", "⣤⣤", "⣶⣶", "⣿⣿", "⣿⣿", "⣿⣿", "⣶⣶", "⣤⣤", "⣀⣀", "⠀⠀", "⠀⠀"
    ]
);

rattle!(
    DiagSwipe,
    diagswipe,
    2,
    60,
    [
        "⠁⠀", "⠋⠀", "⠟⠁", "⡿⠋", "⣿⠟", "⣿⡿", "⣿⣿", "⣿⣿", "⣾⣿", "⣴⣿", "⣠⣾", "⢀⣴", "⠀⣠", "⠀⢀", "⠀⠀",
        "⠀⠀"
    ]
);

rattle!(
    Infinity,
    infinity,
    4,
    60,
    [
        "⢎⡱⣉⠆", "⢎⡱⣈⠆", "⢎⡱⣀⠆", "⢎⡱⣀⠄", "⢎⡱⣀ ", "⢎⡱⡀ ", "⢎⡱  ", "⢎⡱  ", "⢎⡡  ", "⢎⡠  ", "⢆⡠  ",
        "⢄⡠  ", "⢀⡠  ", " ⡠  ", " ⠠  ", " ⠰  ", " ⠐  ", " ⠐⠁ ", " ⠐⠉ ", " ⠐⠉⠂", " ⠐⠉⠆", " ⠐⢉⠆",
        " ⠐⣉⠆", " ⠰⣉⠆", " ⠰⣉⠆", " ⠱⣉⠆", "⠈⠱⣉⠆", "⠊⠱⣉⠆", "⠎⠱⣉⠆", "⢎⠱⣉⠆", "⢎⡱⣉⠆", "⢎⡱⣉⠆"
    ]
);



================================================
FILE: src/presets/emoji/mod.rs
================================================
rattle!(
    Hearts,
    hearts,
    1,
    120,
    [
        "🩷", "🧡", "💛", "💚", "💙", "🩵", "💜", "🤎", "🖤", "🩶", "🤍"
    ]
);

rattle!(
    Clock,
    clock,
    1,
    100,
    [
        "🕛", "🕐", "🕑", "🕒", "🕓", "🕔", "🕕", "🕖", "🕗", "🕘", "🕙", "🕚"
    ]
);

rattle!(Earth, earth, 1, 180, ["🌍", "🌎", "🌏"]);

rattle!(
    Moon,
    moon,
    1,
    80,
    ["🌑", "🌒", "🌓", "🌔", "🌕", "🌖", "🌗", "🌘"]
);

rattle!(Speaker, speaker, 1, 160, ["🔈", "🔉", "🔊", "🔉"]);

rattle!(
    Weather,
    weather,
    1,
    100,
    ["☀️", "🌤", "⛅️", "🌥", "☁️", "🌧", "🌨", "⛈"]
);



================================================
FILE: .github/workflows/rust.yml
================================================
name: Rust

on:
  push:
    branches: [ "master" ]
    paths:
      - "src/**"
      - "examples/**"
  pull_request:
    branches: [ "master" ]
    paths:
      - "src/**"
      - "examples/**"

env:
  CARGO_TERM_COLOR: always

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Build
      run: cargo build --verbose


