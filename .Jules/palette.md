## 2026-06-15 - [Better status updates and loading states]
**Learning:** Using `textContent` for status updates from sockets is safer and cleaner than `innerHTML`. CSS can handle the styling (like `font-weight: 700`) to replace inline tags like `<b>`.
**Action:** Always prefer `textContent` and CSS for dynamic status messages unless complex HTML is strictly required.

**Learning:** Loading states on buttons (disabling + text change) are crucial for prevent multiple clicks on long-running async operations like QR code generation.
**Action:** Implement button disabled states and 'Conectando...' text for any operation that takes more than 500ms.
