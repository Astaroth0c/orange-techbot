## 2025-05-22 - [Loading Feedback & Accessibility]
**Learning:** Even a simple admin panel needs immediate feedback on long-running actions (like QR generation) to prevent double-clicks and confusion. ARIA roles like `status` and `aria-live="polite"` are essential for ensuring dynamic updates are communicated to screen readers.
**Action:** Always implement disabled states and loading text for async buttons, and ensure status containers have appropriate ARIA attributes.

## 2025-05-22 - [Contextual Re-enabling of Buttons]
**Learning:** Automatically re-enabling a button on *any* status update can lead to a broken UX if the updates are intermediate.
**Action:** Filter status messages to only re-enable action buttons on explicit error or failure states.
