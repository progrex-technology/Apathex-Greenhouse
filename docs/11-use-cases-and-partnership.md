# 11 · Use cases & partnership

[← Limits & roadmap](10-limits-and-roadmap.md) · [Back to README](../README.md)

Apathex turns control of a greenhouse **from trust in people into proof that can be verified**.

## Who benefits, and how

| Party | Benefit |
|---|---|
| **Greenhouse owner** | No single person, intruder or passing mistake can ruin the season by changing the settings. |
| **Agricultural engineers** | Their decisions carry their signature, and no decision they did not make can be attributed to them. |
| **Farmer** | Proposes, monitors and triggers the emergency stop without needing technical expertise. |
| **Agricultural researcher** | Structured data linking every setting to the conditions it ran under, so trials can be studied and compared. |
| **Funder or regulator** | An auditable record that does not depend on the operator's own reports. |
| **Investor** | A product that addresses an uncovered gap in a growing market, with a repeatable sales model. |

## Target segments

The product is aimed at operations where a wrong or manipulated setting is costly, not at every greenhouse.

| Segment | Need |
|---|---|
| **Protected agriculture in Syria** | Large investable areas, and a need to raise and control yield in support of food security |
| **Protected agriculture in the Gulf** | Water scarcity makes it a supported sector, with heavy investment that needs oversight and protection |
| **Agricultural research centres & universities** | Proof that trial conditions were not changed mid-experiment, and data to find and refine optimal conditions |
| **Internationally funded agricultural projects** | Proof to the funder of what was actually run and what it yielded |
| **Regulated agriculture** | Audits are mandatory, and the records here are proven technically rather than by hand |

## What a deployment includes

**Per greenhouse (one unit)**

| Item | Details |
|---|---|
| Controller | ESP32-WROOM-32E |
| Vision node | ESP32-CAM |
| Environment sensors | Temperature & pressure ×2, humidity ×2, air quality, light ×2 |
| Irrigation sensors | Soil moisture, water level |
| Actuators | 3 staged fans, irrigation pump, ultrasonic humidifier, interior lighting, grow light, shade/vent motor |
| Load control | 8-channel relay module |
| Local interface | Display and rotary knob |
| Power | 5 V supply, 3.3 V step-down and a backup power source |
| Room server | A small computer such as a Raspberry Pi, in the distributed setup |
| Enclosure | Housing, wiring and installation |

The current hardware suits the prototype. For commercial deployment, some sensors are replaced with industrial-grade parts rated for heat, humidity and dust.

**Central platform:** a cloud server (platform, database and message broker), domain and HTTPS certificates, an LLM API subscription for the assistant, periodic full backups, and external timestamping of the audit chain.

**People:** platform and interface development, controller programming, cybersecurity, field installation, training and post-delivery support.

## Partnership models

| Model | What the partner gets |
|---|---|
| **Pilot project funding** | A working system installed at the partner's site, with the right to use it |
| **Exclusive limited licence** | Exclusive rights in a sector or region for a set period |

In every model, **Progrex remains the development, installation and support partner**, which keeps the system maintained and evolving after delivery. Revenue is based on a unit sale per greenhouse plus a subscription to the central platform and support services, so income grows with the number of greenhouses.

## Paths to scale

| Phase | What it needs |
|---|---|
| **1 · Field-ready hardware** | Industrial-grade sensors and actuators to replace the prototype parts, and a real greenhouse for extended field testing |
| **2 · Agronomic partnership** | A partnership with a Faculty of Agricultural Engineering to set agronomic thresholds, validate their effect on the crop, and host a server and stable network for that greenhouse |
| **3 · Scale** | Funding to extend the model to multiple greenhouses or a full production environment, at government or large institutional scale |

## Risks and how we address them

| Risk | Impact | Mitigation |
|---|---|---|
| Prototype hardware in production | May not withstand heat, humidity and dust | Industrial-grade hardware for deployment |
| Complexity of multi-approval | Some users may see it as friction | The client sets the approval threshold to fit the size of the operation |
| Hardware supply | Import difficulty and price swings | Alternative suppliers and safety stock |
| Reliance on a small team | Risk of interrupted support | Full documentation and a clear support contract |
| Legal recognition of digital signatures | Varies by country | Legal review in the target market before committing to any legal value |

## Contact

- **Project page:** [progrex.tech/work/smart-agriculture](https://progrex.tech/work/smart-agriculture)
- **Company:** [progrex.tech](https://progrex.tech)
- A **view-only dashboard account** and a **live demonstration of tamper detection** are available on request.
