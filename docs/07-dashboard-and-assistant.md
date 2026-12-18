# 07 · Dashboard, roles & the read-only assistant

[← Audit chain](06-audit-ledger.md) · Next: [Vision node →](08-vision-node.md)

<img src="../assets/photos/exhibition-live-demo.jpg" alt="Prototype beside the live dashboard" width="100%">

## The dashboard

A single-page web app served from the same origin as the backend, in a dark instrumentation theme. Its pages:

| Page | What it shows |
|---|---|
| **Live** | Every sensor with its quality flag and freshness, plus the actuator states and why each one is on |
| **Actuators** | Temporary manual commands with a visible countdown to when automation resumes, and the emergency stop |
| **Configuration** | Edit values in human units, propose, review the difference from what is running, and approve with your own key |
| **Activity** | The event history and the audit-chain verification panel |
| **Camera** | Today's photo and a day-by-day gallery |
| **Assistant** | Plain-language questions about the greenhouse |
| **My signing key** | The engineer's own key, created in the browser |

### Two numbers that must agree

The status bar shows **Server active: v12** beside **Device running: v12**. They come from different sources: the server's database and the hardware's own acknowledgement. Only their agreement proves the loop closed. The signature status shows the same honesty. If the device cannot verify signatures, the dashboard says *"Signature verification: not active"*. It never shows a green tick it has not earned.

## The read-only assistant

Staff can ask things like *"Why is the fan on?"* or *"What changed today?"* and get an answer in plain language.

**It cannot do anything. It can only explain.** Every tool it has reads, and none writes. It calls the server's own API with the asking user's own session, so it has no privileges of its own and no direct database access. The failure where an AI "misunderstood and did something" is absent, because there is nothing it could do.

### Same facts, a suggestion fitted to the role

| Asked by | Suggested next step |
|---|---|
| Farmer | Issue a temporary command, or raise it with an engineer |
| Engineer | Review the active configuration, or issue a temporary command |
| Administrator | An explanation only, because administrators hold no operational authority |

### Five rules, each with a mechanism

| Rule | How it is enforced |
|---|---|
| Never overclaim the audit chain | The chain's own "proves / does not prove" text is supplied verbatim, and replies using words like *tamper-proof* or *blockchain* are rejected |
| Never present stale data as current | Device freshness is fetched first on every turn, and a reply that ignores staleness is rejected |
| Never claim regulation that is not happening | The assistant is told the real state of the controller, and contradicting phrasing is rejected |
| Never recommend growing values | Advice with a number and a unit is rejected, because agronomy belongs to the expert |
| Failed sensors are never reported as numbers | A flagged reading is handed over as words ("STALE, last good 15 min ago"), so there is no number to misreport |

A rejected reply is retried with the reason given. If it still fails, a fixed and clearly marked fallback is shown. Every answer displays whether the checks passed first time, on a retry, or not at all.

### Why "assistant" and not "MCP server"

Its tools are shaped so they could be exposed over the Model Context Protocol later without a rewrite. But today they run inside the web server, so the honest name is a **read-only, tool-calling assistant**.

### Protecting the AI provider's key

The provider's API key is stored **encrypted (AES-256-GCM)**, with the encryption key held separately in the deployment environment. Neither the database alone nor the dashboard administrator can read it, and there is no "reveal" button. If the stored bytes are tampered with, the server detects it and logs it loudly instead of using a corrupted key.
