# 09 · Technology stack

[← Vision node](08-vision-node.md) · Next: [Limits & roadmap →](10-limits-and-roadmap.md)

| Layer | Technologies | Why this choice |
|---|---|---|
| **Edge controller** | ESP32-WROOM-32E · Arduino core · C++ · mbedTLS · NVS · PubSubClient · ArduinoJson | Dual-core with WiFi, on-chip crypto, and permanent memory for the last-known-good configuration |
| **Vision node** | ESP32-CAM · software JPEG encoding · HTTPS upload | Isolated from control, cheap, and good enough for a daily dataset |
| **Messaging** | MQTT · EMQX broker | Lightweight publish/subscribe for constrained devices. Retained state lets a rebooting device recover without the server noticing |
| **Bridge** | Node.js | A listen-only process that writes telemetry and cannot reach an actuator |
| **Backend** | Node.js · Fastify | Fast and small. Serves the API and the dashboard from one origin, so there is no cross-origin surface |
| **Dashboard** | React · React Router · Recharts · Vite | Interactive charts and role-aware pages, built into static files |
| **In-browser crypto** | Web Crypto API (ECDSA P-256) | Engineers' private keys are generated and kept in their own browser |
| **Databases** | PostgreSQL · TimescaleDB | Time-series telemetry kept apart from the application and audit data |
| **Cryptography** | ECDSA P-256 · SHA-256 · AES-256-GCM | Signatures the ESP32 can verify natively, plus authenticated encryption for stored secrets |
| **AI assistant** | Tool-calling LLM (OpenAI or Anthropic) with read-only tools and output guardrails | Explains the system without being able to change it |
| **Deployment** | Docker (multi-stage) · Docker Compose | Reproducible builds; the container runs as a non-root user and checks its own health |
| **Testing** | Node's built-in test runner · host-compiled C++ tests | Firmware logic is tested on a PC against the same reference vectors the device uses |
| **Hardware design** | Fritzing circuit · 3D-printed enclosure · UML power diagrams | Every pin and rail documented before anything was soldered |

## Engineering practices

- **Contract first.** One versioned message contract is the single interface between the edge and the server. The simulator, bridge, backend and firmware were all built against it.
- **A simulator as the reference.** A software stand-in for the ESP32 let the entire server side be built and demonstrated before the firmware existed. Its decision logic became the specification for the firmware port.
- **Verified layer by layer.** Each tier was proven live before the next was built. Evidence came from logs, database rows and byte counts, not from assumptions.
- **Self-checks at start-up.** The canonicaliser, the signature verifier and the audit chain's time format each test themselves against frozen vectors, and refuse to claim correctness when they fail.
- **Secrets never committed.** Ignore rules were written before the secret files existed, which turned near-misses into one-line recoveries.
