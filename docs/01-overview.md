# 01 · Overview

[← Back to README](../README.md) · Next: [Architecture →](02-architecture.md)

<img src="../assets/concepts/concept-architecture.jpg" alt="Concept illustration: greenhouse, zero-trust layer, server and engineers approving" width="100%">

<sub><b>Concept illustration (AI-generated).</b> The idea in one image: an autonomous greenhouse, a zero-trust boundary, a server that supports but does not control, and approval shared among engineers.</sub>

## The idea

Apathex Greenhouse, academically **SDIGF** (*Secure and Decentralized IoT-Based Greenhouse Framework*), is a working greenhouse prototype and the framework behind it. It grows lettuce and chicory in a sealed, 3D-printed plexiglass enclosure, watched by nine sensors and served by eight actuators.

The prototype is small on purpose. The framework is the real subject. It is an answer to a question most smart-farming systems skip:

> *What happens to the plants when the network, the server or the people running them fail?*

## One principle

**The server is never in the life-critical path.**

Every design decision follows from this. The controller in the greenhouse decides on its own, and the server only records, coordinates and explains. If the server disappears, the greenhouse keeps running on the last configuration it accepted.

## Four pillars, four constraints

The four pillars are not a feature list. Each one constrains the others:

| Pillar | What it forces |
|---|---|
| **Internet of Things** | Small devices with tight memory, cheap sensors with honest limits |
| **Edge computing** | Decisions stay in the greenhouse, not in the cloud |
| **Autonomous control** | Control loops must work with no network at all |
| **Zero Trust** | Every component proves who it is and what it may do, every time, wherever it sits on the network |

## What "decentralized" means here

It is **not** a public blockchain. Decentralization here means two concrete things:

1. **Operational autonomy.** The edge runs itself, and the server is optional for survival.
2. **Distributed control authority.** No single person, including the administrator, can change how the greenhouse runs. A change needs signatures from several engineers, and the device itself checks them.

## Who it is for

- **Growers** who cannot afford to lose a crop to an outage.
- **Operators** who need to prove who changed what, and when.
- **Integrators and researchers** looking for a reference design for safety-critical IoT that treats its own server as untrusted.

## Status

The prototype is built, wired and exhibited, with the full stack running live: edge controller, broker, backend, dashboard, camera and audit chain. Some refinements are still open; see [Limits & roadmap](10-limits-and-roadmap.md).
