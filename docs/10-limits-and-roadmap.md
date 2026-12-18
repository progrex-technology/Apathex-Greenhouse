# 10 · Limits & roadmap

[← Tech stack](09-tech-stack.md) · Next: [Use cases & partnership →](11-use-cases-and-partnership.md)

A system that hides its limits claims more than it can deliver. These are stated on purpose.

## Guarantees and their limits

| ✅ Guarantees | ⚠️ Does not guarantee |
|---|---|
| An engineer's approval cannot be fabricated without their private key, even by whoever controls the server. | It cannot stop someone who controls the server from disrupting the service or deleting data. |
| The device refuses any physically dangerous value, even if everyone approved it. | It does not decide optimal growing conditions; it executes the expert's decision within safe limits. |
| The greenhouse keeps running and protecting itself during an internet outage. | Revoking an engineer does not reach a disconnected greenhouse until it reconnects. |
| The audit chain exposes any edit to an old record. | It detects tampering but does not prevent it; records newer than the last independent checkpoint can be removed undetected. |
| The log proves data was not altered after it was written. | It cannot prove a faulty sensor's reading was correct when it was recorded (the Oracle Problem). |

**The precise word is tamper-*evident*, not tamper-*proof*.** No system can stop stored data from being modified. The value here is that no modification passes unnoticed, and the record of it cannot itself be tampered with unnoticed.

## Other honest notes

| Area | Statement |
|---|---|
| **Approvals** | Separation of duties makes misuse *visible and costly*, not impossible. Today an administrator issues engineer accounts, which is the reason for the first item in the next phase. |
| **Sensors** | Low-cost prototype parts with stated limits: humidity in whole percent (±5 %), air quality as a relative trend (not ppm), and light and soil as relative values. |
| **Vision** | Photos are collected and archived. Image analysis is on the roadmap, not built. |
| **Scale** | A single prototype enclosure, tested in a lab setting, not yet with end users in a production environment. |

## Next phase: closing the remaining gaps

**1 · Granting authority by threshold.** Today the administrator issues engineer accounts. Next, granting authority will itself need a threshold of existing engineers, so no new account can gain power over the greenhouse without their approval.

**2 · Protecting the log from the administrator.** Today the log lives on one server, so tampering is exposed to anyone who does not control that server. Next, engineers will periodically sign the log's state, and its fingerprint will be anchored with an independent external party (for example, OpenTimestamps). Any edit then becomes visible, even one made by the administrator.

**3 · Recovery after tampering.** The log is never repaired in place. It is frozen, the last trustworthy point is identified, and a new log epoch is opened that explicitly references the tampered one, with approval from a quorum of engineers. The incident stays a permanent part of the history, and the greenhouse keeps running throughout.

## Next version: planned features

| Feature | What it adds |
|---|---|
| **Agricultural knowledge base** | Links each configuration to the crop's actual yield, building a library of proven settings per crop |
| **AI image analysis** | Detects plant disease and growth stages from the camera images already being collected |
| **Smart agricultural recommendations** | The assistant suggests settings based on history, while the decision stays with the engineers' signatures |
| **Mobile app** | Monitoring, alerts and emergency stop from the phone |
| **More crops and environments** | Ready-made configuration templates for different crops, and safety limits extended for larger facilities |
| **External integrations** | Weather stations, large irrigation systems and farm-management systems |
| **Multi-party log network** | For cooperatives and multi-stakeholder projects: each party runs a node, and a record is accepted only with a majority's signatures |
| **Hardware security keys** | Moving engineers' keys from the browser to physical security keys or NFC for a higher level of protection |

**Infrastructure:** encrypted transport and certificate validation on every device link, stricter broker access control, a local server per growing room with a central dashboard across rooms (offline rooms shown with their last data), connected through secure tunnels instead of open ports, and each greenhouse as its own trust domain.

## Research contribution

The project is accompanied by an Arabic thesis at the Faculty of Informatics Engineering, University of Aleppo. It documents the architecture, the two-gate approval model, the honest boundary of an unanchored audit chain, and the Oracle Problem in agricultural IoT.
