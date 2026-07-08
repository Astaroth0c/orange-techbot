## 2025-05-14 - Orange Brand Consistency
**Learning:** The admin panel UI should implement a simplified 'Orange' brand theme (#ff6600, #e65c00) with modern typography and accessibility features like aria-live='polite', role='status', and alt text for images.
**Action:** Use CSS variables for primary colors and ensure all interactive elements have proper ARIA attributes.

## 2025-05-14 - Connection Button State
**Learning:** The connection button should stay disabled during 'Conectando...' to prevent multiple redundant socket emits.
**Action:** Disable the button on click and only re-enable if an error occurs or connection is lost.

## 2025-05-14 - Socket Robustness
**Learning:** To prevent frontend crashes when the socket.io server is unreachable, the client-side socket initialization should use a robust conditional check.
**Action:** `const socket = (typeof io !== 'undefined') ? io() : { emit: () => {}, on: () => {} };`
