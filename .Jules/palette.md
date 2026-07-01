## 2025-05-15 - [Accessible Status Announcements]
**Learning:** Using `aria-live="polite"` and `role="status"` on dynamic message containers ensures that screen reader users are immediately informed of background processes (like QR code generation) without interrupting their current flow.
**Action:** Always wrap status messages and progress indicators in an `aria-live` region and use `textContent` instead of `innerHTML` to prevent XSS while updating UI text.
