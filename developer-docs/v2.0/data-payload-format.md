---
description: What the meter signs and why one reading can travel over many networks.
icon: binary
cover: ../../.gitbook/assets/uplink.png
coverY: 275.4842924501505
---

# Signed meter actions

The unit that travels between participants is an action signed by the meter. A gateway can batch it, relay it tomorrow or send it to a prover it has just discovered. None of those operations requires the device to sign again.

| Bytes | Meaning |
| --- | --- |
| 0–3 | Unsigned, big-endian nonce. It increases by one for each accepted action from this meter. |
| 4–7 | Unsigned, big-endian energy increment for this action in milliwatt-hours (mWh). |
| 8–71 | The device’s 64-byte Ed25519 signature over the first eight binary bytes. |

For example, the eight bytes `00000001 00000258` represent nonce 1 and 600 mWh. The space is only for readability. A device signs those bytes before any hex, JSON or transport encoding. A valid action reporting zero mWh still consumes its nonce.

The surrounding message identifies the M3ter so a recipient can find its public key. An implementation may also carry a timestamp, voltage, location or other telemetry. The meter signature described here authenticates only the nonce and the energy increment. Anyone pricing energy by time of use needs a separately authenticated source of time.

## A sequence belongs to a meter

A fresh account begins at nonce zero and accepts action 1 first. If actions 41 and 43 arrive, another relay can supply 42. A prover can then account for them in sequence. Reordering delivery or repeating a batch does not change the order within a meter’s history. Although the wire reserves four bytes for the nonce, v2 state can hold a last accepted nonce of at most 16,777,215.

The device signs without naming a chain, Rollup, recipient or transport. An owner can enroll the same hardware on a compatible fork without a firmware change. If the key and starting nonce match on two branches, both may accept the same reading. The *proof of a batch* binds its destination, and the *application* decides which branch counts toward its agreement. [Verified energy state](state-evaluation-rollup.md) · [Fork choice](forks.md)
