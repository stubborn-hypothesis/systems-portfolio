# systems-portfolio

Engineering portfolio and technical case studies hosted on GitHub Pages, authored in Obsidian and managed via Working Copy and GitHub.

## Live Site & Key Directories
- **Live Portfolio:** `https://stubborn-hypothesis.github.io/systems-portfolio/`
- **Landing Page:** `index.md`
- **Layout & Rendering Engine:** `_layouts/default.html` (Jekyll layout with MathJax, Mermaid.js, and responsive card/tilt styling)
- **CV:** `cv/Jeremy_Tuttle_CV.md`
- **Case Studies:** `case-studies/` (`01` through `04`)
- **Governance:** `governance/CHANGE_CONTROL.md`

## Authoring & Release Notes (Internal Reference)
- **Branching:** Create a feature/fix/docs/chore branch from `main`, commit with Conventional Commits, merge back to `main`, delete the merged branch, and push `main` + tags.
- **Rendering Rules:**
  - Keep `_layouts/default.html` with a `.html` extension (never `.html.md`).
  - Do not wrap raw HTML layout blocks in `index.md` inside triple backticks.
  - Keep script import URLs as plain strings without Markdown link syntax.
- **IP & Hygiene Check:** Ensure no proprietary/confidential details, scratch notes, or local editor clutter are committed.

## Future Backlog / Ideas
- [ ] Add post-`v3.x` enhancements or additional systems engineering artifacts as needed.
