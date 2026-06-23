## 2026-06-23 - [Palette Constraints and Redesign Creep]
**Learning:** For a "micro-UX" role like Palette, it is crucial to stay within the 50-line diff limit and avoid full page redesigns. Large changes, even if visually appealing, can be rejected for violating role boundaries and increasing PR noise (e.g., large lockfiles).
**Action:** Focus on high-impact, low-line-count changes like accessibility attributes, loading states, and minimal styling tweaks. Always check the diff size before proposing a change.

## 2026-06-23 - [CSS Syntax and PR Quality]
**Learning:** Invalid CSS syntax (e.g., `#white`) can block a PR. Additionally, environment files like `.gitignore` or generated `pnpm-lock.yaml` should be handled carefully to avoid polluting a UX-focused PR.
**Action:** Double-check CSS syntax and ensure that the final submission only includes essential files.
