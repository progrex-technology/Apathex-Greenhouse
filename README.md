<div align="center">

<img src="assets/social-preview.jpg" alt="Apathex Greenhouse by Progrex: a secure, decentralized IoT greenhouse framework" width="100%">

### A Secure and Decentralized IoT-Based Greenhouse Framework (SDIGF)

**From trusting people to proof you can verify.**<br>
The greenhouse keeps itself alive, and no single person can change how it runs.

[العربية](README.ar.md) · [Overview](docs/01-overview.md) · [Architecture](docs/02-architecture.md) · [Security](docs/04-trust-and-approval.md) · [Use cases & partnership](docs/11-use-cases-and-partnership.md)

![IoT](https://img.shields.io/badge/IoT-ESP32-2E7D32?style=flat-square)
![Edge](https://img.shields.io/badge/Edge-Autonomous-1B5E20?style=flat-square)
![Zero Trust](https://img.shields.io/badge/Zero%20Trust-ECDSA%20P--256-0D47A1?style=flat-square)
![Audit](https://img.shields.io/badge/Audit-Tamper--evident-4A148C?style=flat-square)
![Status](https://img.shields.io/badge/Prototype-Tested%20%26%20exhibited-B71C1C?style=flat-square)

</div>

---

## The problem

Smart greenhouses solve a lot, but they create a new risk: **one wrong setting can destroy a whole season, and there is usually no way to know who changed it, or to prove it.**

| Problem | What happens today |
|---|---|
| **Fragile central control** | Whoever holds the admin account, or breaks into the server, controls every greenhouse and can ruin a season with one click. |
| **No accountability** | Even where change logs exist, the administrator can edit or delete them without leaving a trace. |
| **Human error** | A mistyped temperature or irrigation value goes straight to the equipment, with no review. |
| **Dependence on the internet** | Many systems stall or lose control when the connection drops, which is common in rural areas. |
| **Lost agronomic knowledge** | The settings that produced the best yield are noted by hand, or not at all, so success is hard to repeat. |
| **Funder and regulator trust** | Funded and regulated projects need trustworthy proof of what was actually run, not reports the operator writes about itself. |

## The idea

> **Think of a bank vault that opens only with two keys held by two different people.** The bank manager appoints the staff but holds no key, and the vault checks the keys itself instead of believing anyone who claims to have one.

Apathex applies that idea to a greenhouse:

1. **Propose.** A farmer or engineer proposes a change, such as raising the target temperature.
2. **Approve.** Two or more engineers *other than the proposer* sign it digitally from their own devices. The owner sets how many approvals are required, above a floor that cannot be lowered.
3. **Verify and apply.** The controller inside the greenhouse checks the signatures itself, and checks that the values are physically safe, before anything moves.
4. **Record.** Every step lands in a log that exposes any later attempt to alter it.

**Breaking into the platform is not enough to push an unapproved setting into the greenhouse.**

## What you get

| | |
|---|---|
| 🌱 **Autonomous at the edge** | An ESP32 controller runs fans, pump, humidifier, lighting and shading by itself, and restores its last approved configuration before it even joins WiFi. |
| 🔏 **Multi-signature control** | Engineers' keys are created in their own browsers. The server never holds them and cannot forge an approval. |
| 🛡️ **Verified on the device** | The controller checks signatures on-chip, so the approval guarantee reaches the actuator, not just the server. |
| 🧱 **Safety beyond approval** | A dangerous value is refused even if everyone approved it. The last good configuration keeps running. |
| 🛑 **Emergency stop** | Works locally and remotely, survives reboots, has clear rules on who may clear it, and records who triggered and who cleared it. |
| 🔗 **Tamper-evident audit trail** | Answers *who changed the settings, who approved, who added this user, who stopped the system*, and exposes any later edit to that history. |
| 📊 **Settings tied to conditions** | Every configuration is stored with the conditions it ran under, so trials can be compared and the best settings re-applied precisely. |
| 📷 **Camera that observes, never acts** | A separate vision node photographs the crop daily and archives the images by day. |
| 💬 **Assistant that explains, never acts** | Ask about the greenhouse's state and history in plain language. It is read-only and cannot change any setting. |

These are **technical guarantees, not administrative policies**, and every one can be demonstrated live.

---

## See it

<img src="assets/photos/exhibition-live-demo.jpg" alt="The Apathex Greenhouse prototype under its grow light, beside the live control dashboard" width="100%">

<sub>The working prototype at exhibition, running beside its live dashboard.</sub>

<table>
<tr>
<td width="50%"><img src="assets/photos/prototype-front.jpg" alt="Prototype exterior"><br><sub>The 3D-printed, plexiglass-panelled enclosure, with sensors on the frame and the irrigation reservoir.</sub></td>
<td width="50%"><img src="assets/photos/prototype-interior.jpg" alt="Prototype interior"><br><sub>Inside: grow light on a servo-driven shade, the camera node, circulation fan and planters of lettuce and chicory.</sub></td>
</tr>
<tr>
<td width="50%"><img src="assets/photos/cad-enclosure-design.jpg" alt="CAD design of the enclosure"><br><sub>The enclosure design: arched frame, water tower and the electronics deck below.</sub></td>
<td width="50%"><img src="assets/diagrams/circuit-wiring.jpg" alt="Circuit design"><br><sub>The full circuit: 9 sensors, an 8-channel relay board, a servo and the local interface.</sub></td>
</tr>
</table>

---

## How it works

```mermaid
flowchart LR
    subgraph PEOPLE["👥 People"]
        E1[Engineer] & E2[Engineer] -->|sign in browser| UI[Dashboard]
        F[Farmer] -->|propose · monitor · e-stop| UI
    end
    subgraph SERVER["☁️ Platform (not in the control path)"]
        API[Backend<br/>roles · approvals · audit chain · assistant]
        B[Message broker]
        DB[(Telemetry &<br/>audit databases)]
    end
    subgraph EDGE["🌱 Greenhouse (works offline)"]
        C[ESP32 controller<br/>verifies signatures · safety limits<br/>local rules · e-stop]
        S[Sensors] --> C --> A[Fans · pump · humidifier<br/>lights · shade]
        CAM[Camera node<br/>observes only]
    end
    UI <--> API
    API <--> B
    API --> DB
    B <-->|readings ↑ signed settings ↓| C
    CAM -->|daily photo| API
```

| Layer | Role | Keeps working without |
|---|---|---|
| **Edge** (in the greenhouse) | ESP32 controller reads sensors, drives actuators, verifies signatures and safety limits; a separate camera node | the internet and the platform |
| **Messaging** | MQTT broker carrying readings and commands; settings are signed, so they cannot be altered on the way | — |
| **Platform** (cloud) | Application server, time-series database, dashboard, audit chain and assistant | — the greenhouse does not stop if it disappears |

Read more in [Architecture](docs/02-architecture.md) and [Trust & approval](docs/04-trust-and-approval.md).

---

## Guarantees, and their limits

We state what the system guarantees and what it does not with the same clarity, because an overstated guarantee falls apart at the first technical review.

| ✅ Guarantees | ⚠️ Does not guarantee |
|---|---|
| An engineer's approval cannot be fabricated without their private key, even by whoever controls the server. | It cannot stop someone who controls the server from disrupting the service or deleting data. |
| The device refuses any physically dangerous value, even if everyone approved it. | It does not decide optimal growing conditions; it executes the expert's decision within safe limits. |
| The greenhouse keeps running and protecting itself during an internet outage. | Revoking an engineer does not reach a disconnected greenhouse until it reconnects. |
| The audit chain exposes any edit to an old record. | It detects tampering but does not prevent it; records newer than the last independent checkpoint can be removed undetected. |
| The log proves data was not altered after it was written. | It cannot prove a faulty sensor's reading was correct when recorded. |

**The precise word is tamper-*evident*, not tamper-*proof*.** See [Limits & roadmap](docs/10-limits-and-roadmap.md).

---

## Who it is for

Apathex is aimed at operations where a wrong or manipulated setting is costly, not at every greenhouse.

| Segment | Need |
|---|---|
| **Protected agriculture in Syria** | Large investable areas, and a need to raise and control yield in support of food security |
| **Protected agriculture in the Gulf** | Water scarcity makes it a supported sector with heavy investment that needs oversight and protection |
| **Agricultural research centres & universities** | Proof that trial conditions were not changed mid-experiment, and data to study and improve optimal conditions |
| **Internationally funded agricultural projects** | Proof to the funder of what was actually run and what it yielded |
| **Regulated agriculture** | Mandatory audits, with records proven technically rather than by hand |

See [Use cases & partnership](docs/11-use-cases-and-partnership.md).

---

## Documentation

| # | Topic |
|---|---|
| 01 | [Overview: the idea and the four pillars](docs/01-overview.md) |
| 02 | [Architecture: tiers, messages and separations](docs/02-architecture.md) |
| 03 | [Edge controller & hardware](docs/03-edge-and-hardware.md) |
| 04 | [Trust & multi-signature approval](docs/04-trust-and-approval.md) |
| 05 | [Emergency stop](docs/05-emergency-stop.md) |
| 06 | [Tamper-evident audit chain](docs/06-audit-ledger.md) |
| 07 | [Dashboard, roles & the read-only assistant](docs/07-dashboard-and-assistant.md) |
| 08 | [Vision node](docs/08-vision-node.md) |
| 09 | [Technology stack](docs/09-tech-stack.md) |
| 10 | [Limits & roadmap](docs/10-limits-and-roadmap.md) |
| 11 | [Use cases & partnership](docs/11-use-cases-and-partnership.md) |

---

## By the numbers

| | |
|---|---|
| **9** sensors · **8** actuators | temperature, pressure, humidity, air quality, light, soil and water level; 3 staged fans, pump, humidifier, two lighting circuits and a servo |
| **2-of-N** engineer signatures | verified on the microcontroller itself |
| **3** roles | administrator, engineer, farmer, with no operational authority for the administrator |
| **140+** automated tests | firmware logic, cryptography, approvals, the audit chain and the assistant's guardrails |
| **6** attack scenarios | run against the audit chain and reported honestly, including the one it cannot catch |

---

## Concept: where this goes

<img src="assets/concepts/concept-commercial-scale.jpg" alt="Concept render of the framework at commercial scale" width="100%">

<sub><b>Concept render (AI-generated), not the built prototype.</b> The same edge-controller and signed-approval model is designed to scale to commercial growing rooms, each with its own room server and its own trust domain.</sub>

---

## Team

Developed by six engineers for the **Bachelor's degree in Informatics Engineering** at the **Faculty of Informatics Engineering, University of Aleppo**, under the academic supervision of **Dr. Fadi Farha**, and presented by **[Progrex](https://progrex.tech)**.

| Member | Specialty |
|---|---|
| **Ahmad Shaaban** | Cybersecurity · Web Security · Cloud & Automation · Offensive Research |
| **Omar Sawas** | Cybersecurity · Security Analysis · Security Automation & AI Integration |
| **Mauricio Sayegh** | Artificial Intelligence · Algorithms · Competitive Programming · ACPC Africa & Arab 2025 Medalist |
| **Elias Zikra** | Artificial Intelligence · Machine Learning · Data Modeling |
| **Dalaa Haj Mohammed** | Software Engineering · Frontend Development · Next.js & TypeScript · AI Integration & MCP |
| **Maram Mohammed** | Software Engineering · Backend Development · APIs & Databases · Cybersecurity |

---

## Work with us

Apathex is open to **adoption, funding and investment**, as a pilot deployment or an exclusive limited licence. Progrex remains the development, installation and support partner in every model.

- **Project page:** [progrex.tech/work/smart-agriculture](https://progrex.tech/work/smart-agriculture)
- **Company:** [progrex.tech](https://progrex.tech)
- **Live dashboard:** a view-only account is available on request
- **Live demo** of the system and its tamper detection: available on request

---

## About this repository

This is a **showcase repository**. It explains the project, its design and the technologies behind it. **Source code, firmware, infrastructure configuration and deployment details are intentionally not published.** Short snippets in the docs are illustrative only.

© 2026 Progrex and the Apathex Greenhouse team. All rights reserved. See [LICENSE](LICENSE).
