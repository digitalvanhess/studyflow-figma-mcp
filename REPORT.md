# Report — StudyFlow: Design-to-Code with Figma MCP

## Overview

StudyFlow is a small study-planner mobile app (390 × 844). The Figma file holds the same "Today" screen in two forms:

- **v1 — Draft** (`node 3:149`): one flat frame of absolutely positioned layers. Colors are raw hex values, no variables are used, and layers keep default names ("Rectangle", "Ellipse", "Group").
- **v2 — Screens** (`3:2` Today, `3:53` New task, `3:86` Calendar): built on a **Foundations** page and a **Components** page.
  - 3 variable collections: *Primitives* (17), *Color* (18 semantic aliases) and *Spacing & Radius* (10).
  - 5 text styles.
  - 7 component sets with variants: Button, Tag, Checkbox, TaskCard, Input, DayPill and TabItem.
  - Auto Layout everywhere and named layers.

Claude Code (Opus 5.5) read both versions through the Figma MCP server and generated plain HTML + CSS for each. v1 is in `v1/` and v2 is in `v2/`.

**Result in one line:** at 390 × 844 both versions match Figma almost pixel for pixel. Only about 2% of pixels differ, all of them in text anti-aliasing. The difference between v1 and v2 is not how they look but how they behave: what happens at other widths, and how easy the code is to change.

## MCP setup

- **Server:** the official Figma MCP server (claude.ai Figma connector), used from Claude Code in VS Code.
- **Tools used:**
  - `create_session` to start a session.
  - `get_design_context` on all 4 frames and on the Button component set.
  - `get_variable_defs` on the 3 v2 frames and the Foundations frame.
  - `get_metadata` to list pages, components and Foundations.
  - `use_figma`, read-only, to list every local variable collection and inspect a few unbound values.
  - `get_screenshot` for the Figma images in this report.
- **Skills loaded before calling the tools:** `figma-design-to-code` and `figma-use`.
- **Errors hit and fixes:**
  - **No authentication or access error happened in this session.** The Figma connector was already authorized, and `get_design_context` worked on the first call.
  - **`get_variable_defs` returned only part of the variables.** It returns only the variables bound inside the node you query. On the screens it missed `color/bg/brand-pressed`, `color/bg/brand-subtle`, `radius/sm` and the whole *Primitives* collection.
  - **`get_variable_defs` failed on a whole page.** Calling it on the Components page (`1:3`) failed with *"You currently have nothing selected. You need to select a layer first before using this tool."*
  - **The fix for both:** a read-only `use_figma` script called `figma.variables.getLocalVariableCollectionsAsync()`. It returned all 45 variables with their alias targets and WEB code syntax, and that list became `v2/tokens.css`.
- **Network problems (not Figma's fault):**
  - Some `curl` downloads of the screenshot PNGs and the first `git push` attempts timed out with "Failed to connect to github.com port 443" / "Can't assign requested address".
  - Retrying with `--max-time` / `--retry` fixed the downloads. Retrying with `git -c http.version=HTTP/1.1` fixed the push.

> If you hit an access error yourself (e.g. the connector needing authorization), add it here. It did not happen in this session's transcript.

## Prompts

All prompts are in [prompts.md](prompts.md), word for word.

## Before / After screenshots

### How the screenshots were made

- **Figma images:** exported with `get_screenshot` at 1× (390 × 844).
- **Code images:** taken with headless Chrome.
  - Headless Chrome won't make a window narrower than **500px**. With `--window-size=390,844` the page is really laid out at 500px wide and then cropped, which shifted the centered screen 55px to the right.
  - So the pages were rendered at 500 × 844 and the centered 390 × 844 screen was cropped out with `sips`.
- **Side-by-side images:** ImageMagick isn't installed, so they were made with Python/PIL. Figma is on the left and code is on the right.

### v1 — Draft

| Figma | Code |
|---|---|
| ![Figma v1](screenshots/figma-v1.png) | ![Code v1](screenshots/code-v1.png) |

![Compare v1](screenshots/compare-v1.png)

### v2 — Today

| Figma | Code |
|---|---|
| ![Figma v2 Today](screenshots/figma-v2-today.png) | ![Code v2 Today](screenshots/code-v2-today.png) |

![Compare v2 Today](screenshots/compare-v2-today.png)

### v2 — New task

| Figma | Code |
|---|---|
| ![Figma v2 New task](screenshots/figma-v2-new-task.png) | ![Code v2 New task](screenshots/code-v2-new-task.png) |

![Compare v2 New task](screenshots/compare-v2-new-task.png)

### v2 — Calendar

| Figma | Code |
|---|---|
| ![Figma v2 Calendar](screenshots/figma-v2-calendar.png) | ![Code v2 Calendar](screenshots/code-v2-calendar.png) |

![Compare v2 Calendar](screenshots/compare-v2-calendar.png)

### Responsiveness at 360px (v1 left, v2 right)

![v1 vs v2 at 360px](screenshots/responsive-360.png)

### Source design system (v2)

| Components page | Foundations |
|---|---|
| ![Figma components](screenshots/figma-components.png) | ![Figma foundations](screenshots/figma-foundations.png) |

### Measured differences (Figma vs code, 390 × 844)

A pixel counts as different if any channel differs by more than 24/255. For each text row, the best ±4px shift was also searched to find real position offsets.

| Screen | Pixels different | Non-text areas | Position offsets found |
|---|---|---|---|
| v1 — Draft | 2.14% | identical (canvas `#f5f6fa`, card `#5c5cf0` match exactly) | 18px lines ("5 of 8 tasks done", "Due soon") 1px higher. "UI/UX brief" row 1px to the right. "Networks lab 6" 1px lower. |
| v2 — Today | 2.16% | identical | 18px H2 lines ("5 of 8 tasks done", "Due soon") 1px higher. "UI/UX brief" row and "In 2 days" tag 1px to the right. Everything else 0px. |
| v2 — New task | 0.77% | identical | **0px on every row** |
| v2 — Calendar | 2.00% | identical | Section title "Monday, 7 Dec · 3 tasks" (H2) 1px higher and 1px right. "UI/UX Design · Done" 1px right. Everything else 0px. |

All remaining differences are in the text itself.
- **Anti-aliasing:** Figma's renderer and Chrome rasterize Inter differently. Chrome's glyphs come out slightly thinner and lighter, most visibly on the 26px H1.
- **18px baseline:** the 1px vertical shift shows up only on 18px Semi Bold lines, and the same in v1 (absolute) and v2 (flexbox). So it comes from how Chrome places the baseline in a 24px line box, not from the layout method.
- **Checkmark glyph:** the "✓" in the checked Checkbox is a text character. Figma draws it bolder and Chrome draws it thinner, because the browser's fallback font is different. This is the only shape that visibly differs.

## Table of differences

| Aspect | Figma | v1 code | v2 code |
|---|---|---|---|
| **Spacing** | v1: no spacing model, only x/y coordinates. v2: Auto Layout with `itemSpacing` and padding bound to `spacing/4…24`. Exceptions: Body top padding 56 and TabBar bottom padding 28 are unbound. | `position: absolute` with pixel `left`/`top` copied from Figma, e.g. `left: 283.5px; top: 336px`. At 390px it matches to within 1px. | Flexbox. `gap` and `padding` use only `var(--spacing-*)`. The unbound 56 and 28 are built from tokens with `calc()`. At 390px it matches to within 1px, and New task is 0px off on every row. |
| **Colors** | v1: raw hex values that are *almost* the palette (`#5c5cf0` vs `#5b5bf0`, `#4b45da` vs `#4a44d9`, `#6b7186` vs `#6b7185`). v2: semantic variables that alias primitives. | 15+ hard-coded hex values. Every sampled background matches Figma exactly. The progress track is its own hex (`#8d8df5`), not "white at 30%". | No hex values outside `tokens.css`. Every sampled background matches Figma exactly (canvas `#f6f7fb`, brand `#5b5bf0`). The track uses `color-mix(on-brand 30%)` and matches the Figma fill opacity. |
| **Fonts** | v1: Inter with ad-hoc sizes (25px heading, `line-height: normal`). v2: 5 text styles (H1 26/32, H2 18/24, Body Strong 15/20, Body 14/20, Caption 12/16). | Raw `font-size`/`font-weight` per layer. Chrome draws Inter slightly thinner than Figma. 18px lines sit 1px higher. | `font: var(--text-*)` shorthand tokens with exact sizes, weights and line heights. The rendering differences are the same as v1 (thinner glyphs, 1px baseline on 18px lines). The "✓" glyph is thinner than Figma's. |
| **Responsiveness** | Both are fixed 390 × 844 frames. Only v2's Auto Layout (Fill/Hug) says how content should stretch. | **Breaks at 360px** (see `responsive-360.png`). Cards, tags and "See all" are cut off on the right. The tab bar, absolutely positioned at `top: 750px`, is **pushed out of view** on a 740px-tall viewport. Text can't wrap. | **Adapts at 360px.** Cards shrink, titles and meta text wrap ("Databases · Today, / 23:59"), tags stay right-aligned, the tab bar stays at the bottom, and Body scrolls. |
| **Layer / class naming** | v1: "Rectangle", "Ellipse", "Group", raw text names. v2: Body, Header, ProgressCard, ProgressTrack, Section / Due soon, TaskList, TabBar, WeekStrip, Form, Priority, Spacer, Actions. | I had to invent names from what layers looked like or where they were: `.card-bg`, `.row-1`, `.pill-bg--red`, `.tab-icon--today`. Backgrounds and their text are separate siblings, not parent and child. | Classes come straight from layer names: `.body`, `.header`, `.progress-card`, `.task-list`, `.tab-bar`, `.week-strip`, `.priority-options`, `.spacer`, `.actions`. Components use BEM. HTML is semantic (`main`, `header`, `nav`, `ul`, `label`). |
| **Component reuse** | v1: each row is a copy-pasted group of shapes. v2: 7 component sets with variant properties (Status, State, Checked, Selected, Active, Variant). | None. Three task rows need three blocks of coordinates (`.row-1/2/3 …`). The tab bar is 6 separately positioned elements. | 7 component classes and 14 modifiers. All three pages and the root `index.html` are built from the same classes. Changing one token or component class updates every screen. |

## Conclusions

The screenshots show that at the design's own size, **both versions look the same**. Pixel-level fidelity doesn't need a design system: the AI can copy coordinates just as well as it can copy tokens. The structure of the design decides everything *else*: whether the code works at other sizes and whether it can be maintained.

### What in a design helps AI

1. **Auto Layout.** This is the biggest win. `get_design_context` returned `gap`, `padding`, `flex-1` and `w-full` instead of x/y coordinates, so the mapping to flexbox was mechanical. Because of that, v2 survives 360px (wrapping, pinned tab bar) and v1 falls apart there.
2. **Variables with code syntax.** I could copy token names (`--color-bg-brand`, `--spacing-16`) straight into CSS with no renaming. Alias chains (semantic → primitive) carried over as `var()` references, and every sampled color matched exactly.
3. **Components with variant properties.** Properties like `Status=Urgent|Soon|Done|Neutral` turned directly into `.tag--urgent` etc. Four pages were built from 7 classes.
4. **Component descriptions.** For example *"Status maps to color tokens color/status/\*"* and *"Focused state uses color/border/brand"*. These settled questions the visuals alone left open.
5. **Named layers.** Body, ProgressCard, TaskList and Spacer became class names and semantic HTML elements with no guessing.
6. **Text styles.** Five named styles gave one consistent type scale. The New task screen, which uses only text styles and components, lines up 0px off on every row.

### What gets in its way

1. **Absolute positioning (v1).** It looks perfect at exactly 390 × 844 and breaks at any other size. At 360px the cards are cut off and the tab bar disappears off-screen. A static screenshot comparison would never catch this.
2. **Unnamed layers and background shapes standing in for containers.** A "Rectangle" behind a text is not a parent of that text. The AI has to guess what belongs together, e.g. the tag pills (`pill-bg` + `pill-text`).
3. **Raw hex colors that are almost the palette.** v1's `#5c5cf0` / `#4b45da` / `#6b7186` are 1 unit away from the tokens. They were reproduced faithfully, but nobody can tell whether they were meant to be the same color.
4. **Values with no variable, even in v2:**
   - Body top padding 56 and TabBar bottom padding 28.
   - The TabItem icon radius 6, which is not in the radius scale.
   - ProgressFill has a fixed width of 189px.
   - The track color is a token at 30% layer opacity.

   With a "tokens only" rule, each of these needs a workaround such as `calc()`, `color-mix()` or a percentage.
5. **Glyphs used as icons.** The checkbox "✓" is a text character, so it renders differently in Figma and Chrome. It is the only shape that visibly differs. An exported vector icon would have matched.
6. **Tool limits.**
   - `get_variable_defs` lists only the variables used in the selected node, not the whole file. Getting the full token set needed an extra `use_figma` read.
   - Design-context output is React + Tailwind and has to be translated.
   - In the code screenshots, ±1px text offsets and anti-aliasing differences come from the renderers (Figma vs Chrome), not from the generated code.
7. **Placeholders and missing screens.**
   - The tab icons are plain colored squares.
   - "Profile" and "See all" have no target screens.
   - Nothing in the design opens "New task".

   The AI has to either invent behavior or leave these inert. They were left inert, apart from the navigation links the brief asked for.
