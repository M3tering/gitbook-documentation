---
description: What a meter signs, how its actions reach independent provers and how clients preserve the originals.
icon: binary
cover: ../../.gitbook/assets/uplink.png
coverY: 275.4842924501505
---

# Meter data

A meter action reports an **energy increment**. Its nonce puts that increment in order with the meter’s other actions. The device signs once, so a gateway can batch, relay, archive or resend the action without access to the private key.

## What the device signs

A v2 action occupies 72 bytes. The device signs the first eight binary bytes with Ed25519 and appends the 64-byte signature. Both message fields are unsigned, four-byte integers in big-endian order.

```text
offset   0              4               8                         72
         +--------------+---------------+--------------------------+
         | nonce        | energy in mWh | Ed25519 signature        |
         +--------------+---------------+--------------------------+
         |<------- signed bytes ------->|
```

For example, `00000001 00000258` encodes nonce 1 and 600 milliwatt-hours (mWh). The space and hex notation are for display. Unlike v1’s signed JSON string, v2 signs the bytes themselves. The enclosing message supplies the M3ter ID. A gateway may append a timestamp, voltage or other telemetry, but the signature authenticates only the nonce and energy increment. An application that bills by time of use needs its own authenticated source of measurement time. [V1 payload](../v1.0/data-payload-format.md) · [RFC 8032, Ed25519](https://www.rfc-editor.org/rfc/rfc8032#section-5.1)

The current M3ter NFT owner registers the device’s full 32-byte public key on the chosen Rollup. Anyone can look up the key by meter ID, or find the ID for a registered key. A prover checks the signature using the registered key and the same strict Ed25519 verification rules as the accounting program. Rotating or revoking a key preserves the meter’s existing account and nonce. The signed bytes name no chain or Rollup, so an owner can enroll the same device on a compatible fork without changing its firmware. [M3ter identity and ERC-721 ownership](../m3ters.md) · [Signature verification](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/lib/src/accounting.rs)

## Parallel delivery

Publishers and provers choose their paths independently. A publisher can use all three at once. Direct HTTPS reaches a prover at a known URL. Streamr and Waku let a new prover subscribe to meter traffic without requiring publishers to know that prover exists.

```text
                     +--> HTTPS endpoint ---------> known prover
publisher / gateway -+--> Streamr action stream --> subscribers
                     +--> Waku action topic ------> subscribers
```

Delivery needs at least one reachable path in common. Streamr peers need the same stream and appropriate permissions. Waku peers need compatible routing and a shared action topic. A managed gateway can use its own configured paths if its central publisher goes offline. Routes that share a gateway or upstream connection can still fail together.

Publishers retain pending actions and periodically resend them until the finalized nonce on their chosen Rollup covers them. An HTTP acknowledgement alone is insufficient to retire a reading. A prover can receive several copies or see nonce 43 before 42. It can keep 43 while waiting for 42 from a rebroadcast, a peer or an archive. Each nonce can advance that meter’s account once on a branch. A gap in one meter’s sequence leaves other meters free to advance.

## Archival and recovery

Ethereum stores the accepted total and nonce. Recovering a particular signed reading requires someone to retain its bytes. Clients can keep private copies, publish to **Arweave**, pin to **IPFS**, write to **EthStorage** or upload to **Ethereum Swarm (EthSwarm)**. Each client chooses its own combination and can write to several destinations while publishing to provers. An archive outage need not delay a commitment.

For a copy to help another prover, that prover must be able to find it. A useful archive indexes batches by meter ID and nonce range and preserves the original bytes. A recipient can then recover a missing action and check its signature. An auditor examining an old commitment also needs the branch, batch boundaries and key used at the time, particularly after key rotation. A content identifier helps check retrieved bytes. Continued access still depends on retention, such as someone maintaining an IPFS pin. [IPFS persistence](https://docs.ipfs.tech/concepts/persistence/)

A Rollup proof covers the change in account state. It contains no archive index or commitment to each individual action. Applications that need exact mWh histories should arrange their own retention and decide who may see the underlying consumption data. Applications interested in the settled totals can read them directly. [Rollup state](state-evaluation-rollup.md)
