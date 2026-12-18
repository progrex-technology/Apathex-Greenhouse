# 06 · Tamper-evident audit chain

[← Emergency stop](05-emergency-stop.md) · Next: [Dashboard & assistant →](07-dashboard-and-assistant.md)

## First: this is not a blockchain

The correct name is a **hash-chained log**. A blockchain lets strangers agree on a shared history with no one in charge. This system has one server and one database. A blockchain here would add the machinery of distributed agreement without the problem it solves. So the project uses the one part of the idea that genuinely applies: **linking records mathematically so that changing an old one is detectable.**

## How it works

```mermaid
flowchart LR
    R1["Record 1"] --> H1["fingerprint A"]
    H1 --> R2["Record 2 + A"] --> H2["fingerprint B"]
    H2 --> R3["Record 3 + B"] --> H3["fingerprint C"]
```

Every authorised action (approving a configuration, issuing a command, registering a key) gets a fingerprint that includes the fingerprint before it. Edit record 2 and its fingerprint changes, so record 3 no longer matches. To hide one edit you would have to rebuild everything after it.

**It goes further for approvals.** An engineer's signature is part of the fingerprint. Editing an approval in a *different table* still breaks the chain.

## What is stored, and what is not

| | In the chain? |
|---|---|
| Configuration values | No, only their fingerprint |
| Sensor readings | No |
| Who did what, and when | Fingerprint only |
| Engineer approval signatures | Fingerprint only |

The chain holds **evidence about the data, not the data**. That keeps it small and keeps the application fast.

## Checking it

The dashboard's Activity page re-verifies the whole chain when it loads. It reports the result **in words**, together with what the check does and does not prove, at equal prominence. It never shows a bare green tick. The check asks five questions:

1. Does each link point correctly at the one before it?
2. Does each fingerprint still match its stored content?
3. Does that content still match the live records?
4. Does every referenced action still exist?
5. Is there any action with **no link at all**? This catches the tidy attacker who deletes both a record and its link.

## Attacked on purpose: six scenarios

| # | Attack | Result |
|---|---|---|
| 1 | Change who performed an action | **Detected**, naming the field and both values |
| 2 | Delete a recorded action | **Detected** |
| 3 | Alter an approval signature in another table | **Detected** |
| 4 | Delete a link from the chain | **Detected** |
| 5 | Delete a link *and* its record together | **Detected** |
| 6 | Delete records and rebuild the whole chain | **Not detected, and that is the point** |

### The honest boundary

Scenario 6 shows the limit of any chain that starts inside the system it protects. An administrator with full database access can erase a stretch of history and rebuild a consistent chain. The fix is to publish the latest fingerprint somewhere the administrator cannot reach. That is named future work.

What survives even scenario 6: after the rewrite, the engineer's original signature still verifies against their registered key. **A past approval cannot be forged, though it can be erased.** The project states the narrow claim, never the broad one.

## Three design choices that look like mistakes

- **No foreign key from the chain to the records.** If the database blocked deletions, the deletion check could never fire. A record must be *deletable* for its deletion to be *detectable*.
- **Sequence numbers written explicitly, never auto-generated.** An auto-generated sequence would drift after deletions and make honest records look tampered with.
- **Timestamps frozen to one exact text format.** A single changed character of formatting would break every fingerprint.

Each of these came out of testing, not theory.

## The deepest limit: the Oracle Problem

No chain can prove that a sensor told the truth, only that what was written has not changed since. If a sensor lies, the record is faithfully preserved, and faithfully wrong. Most published work combining farm sensors with blockchains does not mention this. This project states it plainly.
