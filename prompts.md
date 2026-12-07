# Prompts

Every prompt sent to Claude Code (Opus 5.5) in this session, word for word.

---

## Prompt 1

**Produced:** `v1/` (absolute-positioned reproduction of the draft frame + 2 exported SVG assets), `v2/tokens.css`, `v2/components.css`, `v2/screens.css`, `v2/today.html`, `v2/new-task.html`, `v2/calendar.html`, and the root `index.html`.

```text
Use the Figma MCP server (get_design_context + get_variable_defs) to read these Figma frames and build a static website from them in plain HTML + CSS (no frameworks, no build step).

FRAMES
1) v1 draft (unstructured design): https://www.figma.com/design/WVCuyziBZKuWrxW6udTj3A/StudyFlow?node-id=3-149
2) v2 Today:    https://www.figma.com/design/WVCuyziBZKuWrxW6udTj3A/StudyFlow?node-id=3-2
3) v2 New task: https://www.figma.com/design/WVCuyziBZKuWrxW6udTj3A/StudyFlow?node-id=3-53
4) v2 Calendar: https://www.figma.com/design/WVCuyziBZKuWrxW6udTj3A/StudyFlow?node-id=3-86

TASK A — v1 (folder v1/)
- Reproduce frame 1 as v1/index.html + v1/styles.css, as close to the design as possible.

TASK B — v2 (folder v2/)
- v2/tokens.css: every Figma variable as a CSS custom property, using the exact names from the variables' code syntax (e.g. --color-bg-brand, --spacing-16, --radius-lg).
- v2/components.css: one class per Figma component (button, tag, checkbox, task-card, input, day-pill, tab-item); variants as modifier classes (e.g. .button--primary, .tag--urgent, .task-card--done).
- v2/today.html, v2/new-task.html, v2/calendar.html built from those classes.
- Mirror Auto Layout with flexbox: itemSpacing -> gap, padding -> padding, Fill -> flex: 1 / width: 100%, Hug -> auto.
- Use only tokens: no hard-coded colors, spacing or radii.
- Font: Inter (Google Fonts). Use the text styles from Figma (sizes, weights, line heights).
- The bottom tab bar links the three pages (Today, Calendar); "Save task"/"Cancel" link back to Today.

RULES FOR BOTH
- Mobile screen 390x844, centered in the browser on desktop, full width below 390px.
- Keep layer names from Figma as class names where it makes sense.
- Add a root index.html with links to v1 and the three v2 pages.
- When done, list the files you created and anything in the design you were unsure about.
```

---

## Prompt 2

**Produced:** `README.md`, `prompts.md`, `REPORT.md`, `screenshots/.gitkeep`, `.gitignore`, the git repository, the public GitHub repo, and GitHub Pages.

```text
Now prepare the repository for submission and push it to GitHub.

1. Create README.md in the project root with:
   - Title: "StudyFlow — Design-to-Code with Figma MCP"
   - Figma file link: https://www.figma.com/design/WVCuyziBZKuWrxW6udTj3A
   - Short description: v1 = unstructured draft (hard-coded colors, absolute positioning, unnamed layers), v2 = design system (variables/tokens, components with variants, Auto Layout, named layers)
   - Folder structure (v1/, v2/, screenshots/, prompts.md, REPORT.md)
   - How to run: open index.html in a browser
   - Live demo link placeholder for GitHub Pages

2. Create prompts.md and put there, word for word, every prompt I sent you in this chat (numbered Prompt 1, Prompt 2, ...), each with one line on what it produced.

3. Create REPORT.md with sections: Overview, MCP setup (include the access error we hit and how it was fixed), Prompts (link to prompts.md), Before/After screenshots (image links to screenshots/ — use file names figma-v1.png, code-v1.png, figma-v2-today.png, code-v2-today.png, figma-v2-new-task.png, code-v2-new-task.png, figma-v2-calendar.png, code-v2-calendar.png, mcp-check.png), Table of differences (columns: Aspect | Figma | v1 code | v2 code; rows: spacing, colors, fonts, responsiveness, layer/class naming, component reuse), Conclusions (what in a design helps AI and what gets in its way). Fill the table and conclusions honestly based on the code you actually generated for v1 and v2.

4. Create an empty screenshots/ folder with a .gitkeep file.

5. Create .gitignore (node_modules, .DS_Store, .vscode).

6. Run in the terminal:
   git init
   git add .
   git commit -m "StudyFlow: Figma MCP design-to-code (v1 + v2), report and prompts"
   git branch -M main

7. If the GitHub CLI (gh) is installed and logged in, run:
   gh repo create studyflow-figma-mcp --public --source=. --remote=origin --push
   then enable GitHub Pages from the main branch root:
   gh api -X POST repos/{owner}/studyflow-figma-mcp/pages -f "source[branch]=main" -f "source[path]=/"
   and put the Pages URL into README.md, commit and push again.
   If gh is not installed or not logged in, stop and tell me the exact commands to run manually.

8. At the end, give me the repository URL and the GitHub Pages URL.
```
