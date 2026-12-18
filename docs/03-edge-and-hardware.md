# 03 · Edge controller & hardware

[← Architecture](02-architecture.md) · Next: [Trust & approval →](04-trust-and-approval.md)

<img src="../assets/photos/prototype-interior.jpg" alt="Inside the prototype" width="100%">

## The controller

An **ESP32-WROOM-32E** (dual-core, 240 MHz, WiFi) runs the greenhouse. Its non-volatile memory holds the last approved configuration and the emergency-stop state, both of which survive power cuts.

The firmware is layered so that networking can never become a dependency of control:

| Layer | Responsibility |
|---|---|
| Sensors | Read every sensor and attach a quality flag. Physical bounds come from datasheets: a sensor reporting 120 °C is broken, not hot. |
| Actuators | The only place that knows the relay board is active-LOW |
| Control | Thresholds with hysteresis and a rule arbiter. Reads sensors, writes actuators, **never reads the network** |
| Safety envelope | Rejects any value outside equipment limits |
| E-stop | Persistent stop state and the origin rule |
| Network link | Everything MQTT. It never blocks the loop |
| Local interface | 16×2 LCD status pages and a rotary encoder, with a local e-stop gesture |

**Boot order is the safety argument.** The first line of start-up drives every relay off. The second restores the emergency-stop state. Only after that does anything else start, the network last.

## The control loop

<img src="../assets/diagrams/control-loop-ar.png" alt="Control loop decision path (Arabic)" width="420">

<sub>The decision path of every control cycle (from the thesis, in Arabic).</sub>

```mermaid
flowchart TD
    R[Read sensors<br/>check quality: ok · stale · fail] --> O{Active manual<br/>override?}
    O -- yes --> SKIP[Respect override until it expires]
    O -- no --> ARB[Rule arbiter<br/>evaluate by priority]
    ARB --> ENV{Within safety<br/>envelope?}
    SKIP --> ENV
    ENV -- no --> REJ[Refuse the action]
    ENV -- yes --> HYS[Apply with hysteresis<br/>switch only on state change]
    HYS --> UPD[Update state<br/>memory · LCD · report]
    REJ --> UPD
```

Why thresholds and not fuzzy logic? Every actuator except the shade servo is **on or off**. "70 % ventilation" means nothing to a fan that only knows two states, so ventilation is staged across three independent fans instead (levels 0 to 3).

The arbiter resolves two designed conflicts:
- **Conflict A:** the fans cool the air but also remove the humidity the humidifier adds.
- **Conflict B:** closing the shade lowers heat but takes light from the plants.

Manual overrides expire on the **device's own clock**, so a lost network can never leave an actuator stuck in manual mode.

## Sensors

| Sensor | Qty | Measures | Honest note |
|---|---|---|---|
| BMP280 | 2 | Temperature, pressure (inside/outside) | Does not measure humidity |
| DHT11 | 2 | Humidity (inside/outside) | ±5 % RH, whole numbers only. The abstraction layer makes it a one-line swap |
| MQ135 | 1 | Air quality | A **relative trend**, never ppm |
| LDR | 2 | Light (inside/outside) | Relative, used to confirm the photoperiod |
| FC-28 | 1 | Soil moisture | Relative, configurable threshold |
| Water level | 1 | Reservoir level | Protects the pump from running dry |

## Actuators

Eight relay channels on an opto-isolated, active-LOW board: **pump · 3 staged fans · ultrasonic humidifier · LED string · 220 V grow light**. There is also one **MG996R servo** on a sliding shade canopy. The servo signal is cut after each move, so a jammed canopy cannot pull 2.5 A and drag down the supply.

## Electrical design rules

<img src="../assets/diagrams/circuit-wiring.jpg" alt="Circuit design" width="100%">

- **Analog only on ADC1.** ADC2 stops working once WiFi is on, so every analog sensor sits on GPIO 32 to 39.
- **No driven loads on strapping pins**, with one documented exception. The 220 V grow light is never on a strapping pin.
- **Mains isolated** behind relay contacts. A 5 V / 5 A supply feeds a 5 V rail, and a buck converter makes a clean 3.3 V rail.
- **Level shifting** only where it is needed (the 5 V LCD on the I²C bus).

## The enclosure

<img src="../assets/photos/cad-enclosure-design.jpg" alt="CAD design" width="100%">

The enclosure is an arched frame printed in segments, with plexiglass panels, a raised water tower and a separate electronics deck that keeps mains and logic away from water.
