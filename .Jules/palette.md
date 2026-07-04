# Palette's UX Journal

## 2025-05-14 - Robust Connection Button State Management
**Learning:** In asynchronous connection flows (like WhatsApp QR generation), the user needs immediate feedback and the UI should prevent multiple concurrent requests. Re-enabling the button should only happen on explicit failure or completion to avoid inconsistent states.
**Action:** Disable the connection button immediately upon click, update its text to reflect a "Connecting" state, and only re-enable it if the received status indicates an error or success.
