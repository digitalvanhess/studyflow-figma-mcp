# StudyFlow — Design-to-Code with Figma MCP

**Figma file:** https://www.figma.com/design/WVCuyziBZKuWrxW6udTj3A

**Live demo:** https://digitalvanhess.github.io/studyflow-figma-mcp/

An experiment in how the structure of a Figma file affects AI-generated code. The same mobile screen was designed twice, then turned into static HTML + CSS by Claude Code through the Figma MCP server:

- **v1: unstructured draft.** Hard-coded colors, absolute positioning, unnamed layers ("Rectangle", "Ellipse", "Group").
- **v2: design system.** Variables/tokens (primitives, semantic colors, spacing, radius), components with variants, Auto Layout, and named layers.

## Folder structure

```
.
├── index.html        # entry page with links to v1 and v2
├── v1/               # unstructured draft → absolute-positioned HTML/CSS
│   ├── index.html
│   ├── styles.css
│   └── assets/       # checkbox SVGs exported from Figma
├── v2/               # design-system version
│   ├── tokens.css    # every Figma variable as a CSS custom property
│   ├── components.css# one class per Figma component, variants as modifiers
│   ├── screens.css   # screen layout (Body, Header, TabBar, …)
│   ├── today.html
│   ├── new-task.html
│   └── calendar.html
├── screenshots/      # Figma vs code screenshots for the report
├── prompts.md        # every prompt used, word for word
└── REPORT.md         # MCP setup, before/after, differences, conclusions
```

## How to run

There is no build step. Open `index.html` in a browser.

The screens are 390 × 844 and centered on desktop. Below 390px wide they fill the screen.
