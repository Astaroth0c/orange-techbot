## 2026-06-18 - [Logging and Transport Optimization]
**Learning:** The `@whiskeysockets/baileys` library defaults to verbose JSON logging which increases CPU and I/O overhead. Additionally, Socket.io defaults to HTTP long-polling before upgrading to WebSockets, adding latency to the initial connection.
**Action:** Implement a minimal dummy logger for Baileys and force WebSocket transport in Socket.io to eliminate logging overhead and improve connection speed.
