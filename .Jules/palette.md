## 2026-06-20 - [Redundant ARIA Labels]
**Learning:** Adding `aria-label` to buttons with clear text content is redundant and can lead to out-of-sync labels if the button text changes dynamically (e.g., from "Connect" to "Connecting").
**Action:** Trust semantic text content for buttons when available; only use `aria-label` for icon-only buttons or when the visual text is ambiguous.

## 2026-06-20 - [Repository Hygiene for pnpm]
**Learning:** In projects using `pnpm`, the `pnpm-lock.yaml` file is critical for reproducible builds and should not be ignored in `.gitignore`.
**Action:** Always ensure `pnpm-lock.yaml` is tracked in version control.
