# 05 · Emergency stop

[← Trust & approval](04-trust-and-approval.md) · Next: [Audit chain →](06-audit-ledger.md)

Configuration changes are slow on purpose: they need a quorum. Stopping must be the opposite: **no quorum, no delay**.

## What a stop does

- Switches **every actuator off** and suspends automatic control.
- Is **sticky**. It stays in force until it is explicitly cleared. A new configuration does not clear it, and no timer expires it.
- **Survives reboot.** It is written to the controller's permanent memory before it is acknowledged, and restored before WiFi starts. A controller that reboots into a halted greenhouse comes back halted.
- Shows on the device itself: a dedicated LED and an LCD screen that read `E-STOP` whatever page was open.

## Who can clear it

```mermaid
flowchart LR
    L[Stop triggered locally<br/>at the greenhouse] -->|clear locally| OK1[✓]
    L -->|clear from dashboard| OK2[✓]
    R[Stop triggered remotely<br/>by an identified engineer] -->|clear from dashboard| OK3[✓]
    R -->|clear locally| NO[✗ refused]
```

Physical access must never override an identified engineer's decision. **The device enforces this rule itself**, because nothing on the server could.

## Fail-closed

If the stored record is missing or corrupt, the device assumes the stop came **remotely**. The cost is that a genuinely local stop whose record was lost can only be cleared from the dashboard. That trade-off is deliberate.

## Ordering without trusting the device's clock

Only the server numbers stop and clear events. The device stores the highest number it has seen and ignores anything older. On reconnect it ignores replays silently, without even acknowledging them:

```text
[EST] STOPPED: all actuators off (seq 23, source remote)
…reboot…
e-stop ACTIVE: all actuators held off (seq 25, origin remote)
ignored: seq 25 is not newer than stored 25
[CMD] REJECTED … ESTOP          ← commands refused while stopped, with the reason
[EST] CLEARED: autonomous control resumes (seq 28, source remote)
```

## Never blocked by bookkeeping

A stop is published even if the audit system is broken. This was tested by removing the audit table entirely: the stop still went out, and the missing record was flagged afterwards instead of silently lost. Safety comes first, and the record catches up.
