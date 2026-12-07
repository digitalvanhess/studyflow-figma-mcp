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

## MCP setup

- **Server:** the official Figma MCP server (claude.ai Figma connector), used from Claude Code in VS Code.
- **Tools used:**
  - `create_session` to start a session.
  - `get_design_context` on all 4 frames and on the Button component set.
  - `get_variable_defs` on the 3 v2 frames and the Foundations frame.
  - `get_metadata` to list pages, components and Foundations.
  - `use_figma`, read-only, to list every local variable collection and inspect a few unbound values.
- **Skills loaded before calling the tools:** `figma-design-to-code` and `figma-use`.
- **Errors hit and fixes:**
  - **No authentication or access error happened in this session.** The Figma connector was already authorized, and `get_design_context` worked on the first call.
  - **`get_variable_defs` returned only part of the variables.** It returns only the variables bound inside the node you query. On the screens it missed `color/bg/brand-pressed`, `color/bg/brand-subtle`, `radius/sm` and the whole *Primitives* collection.
  - **`get_variable_defs` failed on a whole page.** Calling it on the Components page (`1:3`) failed with *"You currently have nothing selected. You need to select a layer first before using this tool."*
  - **The fix for both:** a read-only `use_figma` script called `figma.variables.getLocalVariableCollectionsAsync()`. It returned all 45 variables with their alias targets and WEB code syntax, and that list became `v2/tokens.css`.

> If you hit an access error yourself (e.g. the connector needing authorization), add it here. It did not happen in this session's transcript.

## Prompts

All prompts are in [prompts.md](prompts.md), word for word.

## Before / After screenshots

| | Figma | Code |
|---|---|---|
| v1 — Draft | ![Figma v1](screenshots/figma-v1.png) | ![Code v1](screenshots/code-v1.png) |
| v2 — Today | ![Figma v2 Today](screenshots/figma-v2-today.png) | ![Code v2 Today](screenshots/code-v2-today.png) |
| v2 — New task | ![Figma v2 New task](screenshots/figma-v2-new-task.png) | ![Code v2 New task](screenshots/code-v2-new-task.png) |
| v2 — Calendar | ![Figma v2 Calendar](screenshots/figma-v2-calendar.png) | ![Code v2 Calendar](screenshots/code-v2-calendar.png) |

MCP connection check:

![MCP check](screenshots/mcp-check.png)

## Table of differences

| Aspect | Figma | v1 code | v2 code |
|---|---|---|---|
| **Spacing** | v1: no spacing model, only x/y coordinates. v2: Auto Layout with `itemSpacing` and padding bound to `spacing/4…24`. | Every element uses `position: absolute` with pixel `left`/`top` copied from Figma, e.g. `left: 283.5px; top: 336px`. Nothing reflows. | Flexbox. `gap` and `padding` use `var(--spacing-*)` only. Two values Figma left unbound are built from tokens with `calc()`: Body top padding 56 and TabBar bottom padding 28. |
| **Colors** | v1: raw hex fills, slightly different from the v2 palette, e.g. `#5c5cf0`, `#4b45da`, `#8d8df5`. v2: semantic variables that alias primitives. | 15+ hard-coded hex values in `styles.css`. The lighter progress track is its own hex (`#8d8df5`), not "white at 30%". | No hex values outside `tokens.css`. Semantic tokens alias primitives exactly as in Figma, e.g. `--color-bg-brand: var(--indigo-500)`. The track is `color-mix(--color-text-on-brand 30%)`, which matches the Figma fill opacity. |
| **Fonts** | v1: Inter with ad-hoc sizes (25px heading) and `line-height: normal`. v2: 5 text styles (H1 26/32, H2 18/24, Body Strong 15/20, Body 14/20, Caption 12/16). | Raw `font-size` and `font-weight` on each text layer. Heading is 25px. No line heights. | Each text style is a `--text-*` font-shorthand token, used as `font: var(--text-heading-h1)`. Sizes, weights and line heights match Figma exactly. |
| **Responsiveness** | Both are fixed 390 × 844 frames. v2's Auto Layout (Fill/Hug) shows how content should stretch. | The frame goes full width below 390px, but the absolutely positioned children keep 390-based coordinates. Right-aligned items like the tags and "See all" don't move, and text can't wrap. | Fill becomes `flex: 1` / `width: 100%` and Hug becomes `auto`. The screen goes full width and full height below 390px, cards stretch, long titles wrap ("Networks lab 6 (Packet Tracer)"), and the Spacer pushes the actions down. |
| **Layer / class naming** | v1: "Rectangle", "Ellipse", "Group", raw text names. v2: Body, Header, ProgressCard, ProgressTrack, Section / Due soon, TaskList, TabBar, WeekStrip, Form, Priority, Spacer, Actions. | I had to invent names from what layers looked like or where they were: `.card-bg`, `.row-1`, `.pill-bg--red`, `.tab-icon--today`. Background shapes and their text are separate siblings, not parent and child. | Classes come straight from layer names: `.body`, `.header`, `.progress-card`, `.progress-track`, `.task-list`, `.tab-bar`, `.week-strip`, `.priority-options`, `.spacer`, `.actions`. Components use BEM (`.task-card__content`). |
| **Component reuse** | v1: each row is a copy-pasted group of shapes. v2: 7 component sets, with variants as properties (Status, State, Checked, Selected, Active, Variant). | None. Three task rows need three blocks of coordinates (`.row-1/2/3 …`). The tab bar is 6 separately positioned elements. | 7 component classes with modifiers: `.button--primary/secondary/ghost`, `--pressed`/`:active`, `.tag--urgent/soon/done/neutral`, `.checkbox--checked`, `.task-card--done`, `.input--focused`/`:focus-within`, `.day-pill--selected`, `.tab-item--active`. All three pages are built from the same classes. |

## Conclusions

### What in a design helps AI

1. **Variables with code syntax.** I could copy token names (`--color-bg-brand`, `--spacing-16`) straight into CSS, with no guessing or renaming. Alias chains (semantic → primitive) carried over as `var()` references.
2. **Auto Layout.** `get_design_context` returned `gap`, `padding`, `flex-1` and `w-full` instead of x/y coordinates, so the mapping to flexbox was mechanical. Content could wrap and stretch, which absolute positioning can't do.
3. **Components with variant properties.** Properties like `Status=Urgent|Soon|Done|Neutral` turn directly into `.tag--urgent` etc. The tool output even included one shared function per component, which pointed at a single CSS class.
4. **Component descriptions.** For example *"Status maps to color tokens color/status/\*"* and *"Focused state uses color/border/brand"*. These settled questions the visuals alone left open.
5. **Named layers.** Body, ProgressCard, TaskList and Spacer became class names and semantic HTML (`<main>`, `<header>`, `<nav>`, `<ul>`) with no guesswork.
6. **Text styles.** Five named styles with exact line heights gave one consistent type scale, instead of reading each text node's size separately.

### What gets in its way

1. **Absolute positioning (v1).** The output is a pile of coordinates. The code looks right at exactly 390px but has no structure, can't reflow, and can't be reused.
2. **Unnamed layers and background shapes standing in for containers.** A "Rectangle" behind a text is not a parent of that text. The AI has to guess which shapes and texts belong together, e.g. the tag pills (`pill-bg` + `pill-text`).
3. **Raw hex colors that are almost the palette.** v1 uses `#5c5cf0` vs token `#5b5bf0`, `#4b45da` vs `#4a44d9`, `#6b7186` vs `#6b7185`. It's impossible to tell whether they are meant to be the same color.
4. **Values with no variable, even in v2:**
   - Body top padding 56 and TabBar bottom padding 28 are not on the spacing scale.
   - The TabItem icon radius is 6, which is not in the radius scale (sm = 8).
   - ProgressFill has a fixed width of 189px instead of a percentage.
   - The track color is a token at 30% layer opacity rather than its own token.

   With a "tokens only" rule, each of these needs a workaround such as `calc()` or `color-mix()`.
5. **Tool limits.**
   - `get_variable_defs` only lists the variables used in the selected node, not the whole file. Getting the full token set needed an extra `use_figma` read.
   - Design-context output is React + Tailwind and has to be translated.
6. **Placeholders and missing screens.**
   - The tab icons are plain colored squares.
   - "Profile" and "See all" have no target screens.
   - Nothing in the design links to "New task".
   - The checkbox check is a text glyph "✓", not an icon.

   The AI has to either invent behavior or leave these inert. They were left inert, apart from the navigation links the brief asked for.
