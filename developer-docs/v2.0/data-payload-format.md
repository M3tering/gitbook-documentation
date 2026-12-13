---
description: Binary action encoding, signature scope and sequence domains.
icon: binary
cover: ../../.gitbook/assets/uplink.png
coverY: 275.4842924501505
---

# Signed meter actions

V1 signs the serialized representation of nonce, voltage, current and energy and carries the public key alongside the signature. V2 defines a fixed binary accounting message and resolves the authorized key from the selected Rollup. Publishers can change envelope encoding, aggregate messages or switch transports while preserving the original signature. [V1 payload format](../v1.0/data-payload-format.md)

```text
offset   0             4             8                            72
         +-------------+-------------+-----------------------------+
         | nonce       | energy_mWh  | Ed25519 signature           |
         | uint32 BE   | uint32 BE   | 64 bytes                    |
         +-------------+-------------+-----------------------------+
         |<------ signed bytes ----->|                             |
         |<---------------- canonical action --------------------->|
```

The signature preimage is exactly `BE32(nonce) || BE32(energy_mWh)`. The second field is the incremental energy for that action. Its range is 0 through 4,294,967,295 mWh inclusive. The eight bytes `0000000100000258` encode nonce 1 and 600 mWh. A signature over the hex characters authenticates a different message.

## Signature profile

The device uses pure Ed25519 as specified in RFC 8032 §5.1. The public key is 32 octets and the signature encodes `R || S` in 64 octets. RFC 8032 defines the internal point and scalar encodings. M3tering’s big-endian rule applies only to its two uint32 message fields. The reference guest calls `verify_strict` on those eight bytes with the enrolled key. An interoperable verifier must match the guest’s acceptance rules, including rejection of weak-key and small-order cases. [RFC 8032, Ed25519](https://www.rfc-editor.org/rfc/rfc8032#section-5.1) · [Guest signature verification](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/lib/src/accounting.rs)

## Sequence and domain binding

The transport envelope supplies the M3ter ID used to locate the verification key. The ID, chain, Rollup, recipient and any telemetry appended after byte 71 lie outside the device signature. In particular, a client that prices by measurement time needs independently authenticated timing evidence. V1 and v2 authenticate different telemetry.

Within a branch, a fresh meter starts at nonce zero. Accepted actions form a contiguous sequence beginning at the stored nonce plus one. Zero-energy actions advance the nonce. Although the wire field is 32 bits, the settled nonce is 24 bits and its maximum is 16,777,215. At exhaustion the current transition admits no subsequent action for that meter.

Domain separation occurs at the proof layer. Compatible branches with the same enrolled key and nonce prefix can independently account for the same signed action. A batch proof binds the destination chain and Rollup, together with the prior values it consumes. [Transition statement](state-evaluation-rollup.md) · [Fork choice](forks.md)
