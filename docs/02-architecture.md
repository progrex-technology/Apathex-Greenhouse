# 02 · Architecture

[← Overview](01-overview.md) · Next: [Edge & hardware →](03-edge-and-hardware.md)

## Three tiers and a side node

```mermaid
flowchart TB
    subgraph EDGE["Edge tier: autonomous"]
        direction LR
        SEN[9 sensors] --> MCU["ESP32 controller<br/>quality flags · rules<br/>safety envelope · verifier<br/>e-stop · local memory"]
        MCU --> ACT[Relays + servo]
        MCU <--> HMI[LCD + rotary encoder]
    end

    subgraph MSG["Messaging"]
        BRK[MQTT broker<br/>retained state]
    end

    subgraph SRV["Server tier: supports, never controls"]
        direction LR
        BR["Bridge<br/>listens only"] --> TS[(Telemetry DB)]
        API["Backend<br/>roles · approvals<br/>audit chain · assistant"] --> AD[(Application DB)]
        API -. read-only .-> TS
    end

    subgraph UI["People"]
        DASH[Dashboard in the browser<br/>engineer keys live here]
    end

    CAM["Camera node<br/>separate ESP32-CAM"]

    MCU -- "telemetry · state · acks ↑" --> BRK
    BRK -- "signed config · commands · e-stop · key list ↓" --> MCU
    BRK --> BR
    API <--> BRK
    DASH <--> API
    CAM -- "HTTPS upload, polls for requests" --> API
```

## Who talks to whom

| Component | Publishes | Listens to | Can affect actuators? |
|---|---|---|---|
| Edge controller | telemetry, actuator state, health, acknowledgements, online/offline | config, commands, e-stop, trusted key list | **Yes, and it is the only one that can** |
| Bridge | nothing | everything the edge sends | **No.** There is no code path to do so |
| Backend | configs (signed), commands, e-stop, key list | acknowledgements | Only by sending messages the edge may refuse |
| Camera node | photos over HTTPS | "has anyone asked for a photo?" | **No.** It has no role and no channel |

## Separations that are structural, not just policy

- **The logging tier cannot actuate.** The bridge never subscribes to downward topics and never publishes. "Logging has no path to an actuator" is a fact about the code, not a rule someone has to remember.
- **The camera is isolated.** It shares only the 5 V supply with the controller. It has no data link, no user role and its own credential, checked by a module that shares nothing with human login.
- **Two databases.** Telemetry and the application's trust data (users, approvals, audit chain) live apart. The backend reads telemetry through a read-only connection.

## Message design highlights

The topic tree is versioned and organised by direction:

```text
sdigf/v1/<greenhouse>/up/telemetry     edge → server   stream
sdigf/v1/<greenhouse>/up/actuators     edge → server   current state (retained)
sdigf/v1/<greenhouse>/up/ack           edge → server   what the device actually applied
sdigf/v1/<greenhouse>/down/config      server → edge   signed configuration (retained)
sdigf/v1/<greenhouse>/down/estop       server → edge   emergency stop state (retained)
sdigf/v1/<greenhouse>/down/keys        server → edge   root-signed engineer list (retained)
```

- **Retain state, never events.** A rebooting controller immediately receives its current configuration and stop state. Commands are not retained, so they never replay.
- **The database is the source of truth, not the broker.** The backend rebuilds every retained message from its own records on startup. This was tested by wiping the broker's store completely.
- **One batch, one timestamp.** All eleven readings travel together every 30 seconds. That is slow enough to avoid storing noise and fast enough to catch fans fighting a humidifier.
- **Honest data.** Every reading carries a quality flag (`ok`, `stale`, `fail`, `init`). A failed reading is stored as *null*, never as a fake zero that would corrupt averages.

## Reconnect without being noticed

The controller does not need the server to notice it came back. It boots, restores its last approved configuration from local memory, then picks up any newer retained state when the network returns. A repeated configuration is politely refused as "not newer". That refusal is replay protection doing its job.
