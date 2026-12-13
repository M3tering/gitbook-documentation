---
description: Encode, sign and deliver a meter action.
icon: binary
cover: ../../.gitbook/assets/uplink.png
coverY: 275.4842924501505
---

# Data Payload Format

A meter signs **eight binary bytes** with Ed25519. The nonce orders its actions. The energy field is the amount measured during **this action**, in milliwatt-hours (mWh). Both integers are unsigned and big-endian.

| Offset | Length | Field | Encoding |
| --- | ---: | --- | --- |
| 0–3 | 4 bytes | Nonce | uint32 on the wire. Accepted range 1–16,777,215 in the current Rollup |
| 4–7 | 4 bytes | Energy increment | uint32 mWh, 0–4,294,967,295 inclusive |
| 8–71 | 64 bytes | Signature | Ed25519 over bytes 0–7 |
| 72 onward | Variable | Optional device telemetry | Outside the signature and the Rollup proof |

For a fresh account the first accepted nonce is 1. For an existing account it is `nonce(id) + 1`. The 24-bit on-chain nonce sets the usable limit. A valid zero-energy action advances the nonce. Accounts are stored in whole Wh: 1,000 mWh = 1 Wh, and 1,000,000 mWh = 1 kWh.

## Worked example

A nonce of 1 and an increment of 600 mWh encode as `00000001 00000258` (spaces for readability). Sign those eight bytes, then append the 64-byte signature. Signing the text characters of the hex representation produces a different message.

```python
import struct
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey

# Temporary example key. A commissioned device uses its registered key.
signing_key = Ed25519PrivateKey.generate()
message = struct.pack(">II", 1, 600)
assert message.hex() == "0000000100000258"
reading = message + signing_key.sign(message)
assert len(reading) == 72
```

For direct HTTPS, post JSON to `/batch-payloads`. Set `m3ter_id` to the numeric NFT ID and `message` to the hex encoding of the entire reading. The endpoint accepts a single object or an array. This Python expression builds the body for meter 7 using the bytes above.

```python
import json

body = json.dumps({"m3ter_id": 7, "message": reading.hex()})
```

The ID tells the prover which registered key to use. The signed eight bytes contain neither the ID nor the Rollup address. Registering the same key on two deployments with compatible nonce histories can allow the same signed actions to be proved on both. Ordinary *batch proofs* bind their destination chain and Rollup.

## What the prover keeps

The reference prover validates the first 72 bytes of each hex reading and discards any suffix. Console can attach fields such as voltage and location for its own consumers. Applications that need authenticated telemetry must define how those fields are signed. The Rollup’s meter signature authenticates the nonce and mWh alone.

An HTTP `202` response includes counts for `accepted`, `duplicates` and `discarded`. Check the counts to see what entered the queue. A reading can arrive over several transports or before a missing nonce. The definitive progress indicator is the meter’s on-chain nonce. [Reference decoder](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/services/validation.js) · [Console encoder](https://github.com/M3tering/Console/blob/ea7c785fa7aa9ac3ee610b55aacf44886e5faf32/src/lib/encode.ts)
