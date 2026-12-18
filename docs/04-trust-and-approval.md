# 04 · Trust & multi-signature approval

[← Edge & hardware](03-edge-and-hardware.md) · Next: [Emergency stop →](05-emergency-stop.md)

> **The approval guarantee extends to the actuator, not just the server.**

## A configuration's life

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> PROPOSED: engineer proposes
    PROPOSED --> PARTIALLY_APPROVED: first signature
    PARTIALLY_APPROVED --> APPROVED: quorum reached
    PROPOSED --> REJECTED: any rejection
    PARTIALLY_APPROVED --> REJECTED: any rejection
    APPROVED --> ACTIVE: published to the device
    ACTIVE --> SUPERSEDED: a newer version goes live
    PROPOSED --> EXPIRED
    ACTIVE --> [*]
```

The rules are enforced by the database, not left to the application:
- **The proposer cannot approve their own change.**
- **One rejection ends the proposal.**
- **One key, one vote.**
- **Only one configuration can be active per greenhouse.**

## From browser to relay

```mermaid
sequenceDiagram
    participant E as Engineer's browser
    participant S as Backend
    participant B as Broker
    participant D as ESP32

    E->>E: Generate a key pair in the browser (private key never leaves)
    E->>S: Propose values (human units → integers)
    S->>S: Validate structure & physics, canonicalise, SHA-256
    E->>S: Sign the hash (engineer 1)
    E->>S: Sign the hash (engineer 2)
    S->>B: Publish exact signed text + hash + signatures (retained)
    B->>D: Deliver
    D->>D: Hash the bytes received · check freshness
    D->>D: Verify ≥ M signatures against trusted keys
    D->>D: Check the safety envelope
    D->>B: Acknowledge what was actually applied
```

## The design decisions that matter

**1 · The exact bytes travel.** The configuration is turned into one canonical text (sorted keys, no spaces, arrays kept in order) and hashed. That *text itself* is published, and the device hashes exactly what it received. It never rebuilds the text, so the two ends cannot drift apart. The single canonicaliser checks itself against a frozen test vector at start-up and refuses to run if it does not match.

**2 · Integers only.** Floating-point numbers print differently in JavaScript and C. Temperatures travel as tenths of a degree and times as minutes from midnight.

**3 · The version is inside the signature.**

```json
{"cfg": { "…": "…" }, "gh": "gh1", "ver": 12}
```

If the version sat outside the signed content, someone could reuse a genuine old approval with a higher version number and pin the device forever. Inside it, any change breaks the signature. A copy outside that disagrees with the signed one *is* the attack signature.

**4 · The device is the second gate.** The ESP32 verifies ECDSA P-256 signatures on-chip. At every boot it first proves its verifier against a reference vector, including a deliberately corrupted copy that must fail. Only then does it declare `verify: enforced`. The device declares this itself, and the server cannot set it.

**5 · Approval is not safety.** A fully approved configuration can still be refused by the device if its values exceed what the equipment can survive. Those bounds come from datasheets and arithmetic, never from crop preferences. That keeps the agronomist in charge of agronomy:

```text
REJECTED ENVELOPE at pump.soil_start_pct, must be below pump.soil_stop_pct;
the pump would never reach its stop condition (still running ver 1)
```

Note the closing words: **a rejected configuration leaves the previous one running.** The greenhouse never falls back to running nothing.

## Who decides whom to trust

```mermaid
flowchart LR
    OP["Operator<br/>root key, kept offline"] -- signs engineer list --> ADM["Administrator<br/>can deliver, cannot write"]
    ADM -- publishes --> DEV["Device<br/>verifies against the root key<br/>flashed into firmware"]
```

Only one key is built into the firmware: the public half of an offline root key. The operator signs the list of trusted engineers at their desk, the administrator delivers it, and the device accepts it on its own. **The server cannot create approvers.** A brand-new device trusts no one and refuses every configuration until it receives a valid list. That is the correct state for a device that has not yet been told whom to trust.

## Seen on real hardware

```text
[VFY] self-test PASSED: DER byte-exact, vector verifies, corruption rejected
[CFG] REJECTED SIG_THRESHOLD_NOT_MET, device holds no trusted key list yet
[KEY] ACCEPTED list ver 1 applied: 6 key(s), M=2
[CFG] ACCEPTED ver 10 … verified_by [eng-1200…, eng-91bf…]
```

### The device caught the server

After a backend restart, the server republished the active configuration **without its signatures**. The ESP32 refused it (`0 valid signature(s) of 2 required`), which exposed a bug no amount of server-side testing had found. That is exactly what a second gate is for.

## Roles

| Role | Can do | Cannot do |
|---|---|---|
| **Engineer** | Hold a signing key, propose and approve configurations, issue temporary commands, trigger and clear the e-stop | Approve their own proposal |
| **Farmer** | View everything, issue temporary commands, trigger the e-stop | Change configuration, clear a stop |
| **Administrator** | Manage users and infrastructure | Hold operational authority, sign, or see anyone's private key |

New users are invited by a one-time link. Their key pair is generated in their own browser, and the administrator never sees a private key.
