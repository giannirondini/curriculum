# Copilot Instructions

**[`CLAUDE.md`](../CLAUDE.md) at the repo root is the full guide for this repository.** Read it before making changes: architecture, `cv.md` conventions, skills-filter matching, the CLI (`cli/`), animations, theme, print and deploy are all documented there and kept up to date. This file deliberately repeats only the hard rules.

## Hard rules

- **No npm, bundlers, frameworks, or server-side code.** Vanilla HTML/CSS/JS, served as-is (`python3 -m http.server 8000` from the repo root).
- **`cv.md` is the single source of truth** for both front-ends (classic `/` and terminal `/cli/`). Never hardcode CV content in HTML or JS.
- **Follow the `cv.md` conventions in `CLAUDE.md`.** A section that breaks them silently falls back to plain markdown. Write "approximately" as `\~300`; a bare `~` can turn into strikethrough.
- **`vendor/marked.min.js` is vendored. Do not modify it.**
- **If a skill chip doesn't highlight under the right category,** fix the wording in the Core Competencies table, not `main.js` / `shared/skill-match.js`.
- **CSS targets only the enriched structure** (`.job`, `.chip`, `.skill-group`, `.edu-entry`), never raw marked output.
