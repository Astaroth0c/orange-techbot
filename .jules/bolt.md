# Bolt's Journal

## 2025-05-15 - Optimizing Socket.io and Baileys
**Learning:** Forcing WebSocket transport in Socket.io skips the HTTP long-polling upgrade handshake, reducing connection latency by at least one round-trip. Additionally, the @whiskeysockets/baileys library is extremely verbose by default; using a silent dummy logger significantly reduces I/O and CPU overhead.
**Action:** Always consider forcing WebSocket transport for internal/admin tools where proxy compatibility is less of a concern, and silence heavy third-party loggers in performance-sensitive paths.
