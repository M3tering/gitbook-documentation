---
description: The signed lifetime account, delivery to independent provers, archival and device recovery.
icon: binary
cover: ../../.gitbook/assets/uplink.png
coverY: 275.4842924501505
---

# Meter data

A meter signs its **lifetime account**, the cumulative energy it has measured in milliwatt-hours. Each reading can stand on its own. A gateway can relay, batch, archive and resend the same bytes without holding the meter’s private key.

## What the device signs

Format zero uses a **73-byte payload**. The meter signs exactly nine raw bytes with [Ed25519](https://www.rfc-editor.org/rfc/rfc8032#section-5.1) and appends the 64-byte signature. The first byte identifies the format. The next eight encode the lifetime account as an unsigned big-endian integer.

```text
offset   0         1                        9                       73
         +---------+------------------------+------------------------+
         | 0x00    | lifetime account (mWh) | Ed25519 signature      |
         +---------+------------------------+------------------------+
         |<-------- signed bytes ---------->|
         |<---------------------- payload -------------------------->|
```

For a lifetime account of 600 mWh, the signed message is `00 0000000000000258` in hexadecimal. The spaces and hexadecimal characters are only a way to display the bytes. A later account of 1,250 mWh includes those 600 mWh. There is no nonce, timestamp or per-reading increment. The signed prefix distinguishes formats so an incompatible encoding can use a different byte. [Signed test vector](https://github.com/M3tering/Prover/blob/60bd7cf4c3d5a0d154bb90216c0f68eb8a1f74fe/fixtures/register.json) · [V1 payload](../v1.0/data-payload-format.md)

### Identity and envelopes

A transport envelope can carry the M3ter ID. On first contact a device can instead append its 32-byte public key after the signature, bringing the message to 105 bytes. A gateway can resolve that key with `m3terId(key)`, confirm the association with `publicKey(id)` and remember the route for later messages. Every claimed account must still verify under the active key for that ID. [M3ter identity and key enrollment](../m3ters.md)

The signature covers only the format and account. A relayer can change an envelope without changing the evidence. A timestamp, voltage or other telemetry appended by a gateway needs separate authentication if an agreement relies on it. The signed bytes also omit the chain and Rollup address. This allows a device to serve compatible forks using the same firmware. The [batch proof](state-evaluation-rollup.md#sp1-execution-and-groth16-verification) binds a submission to a particular deployment.

## Parallel delivery

Publishers and provers choose their paths independently. A publisher can use all three concurrently. Direct HTTPS reaches a prover at a known URL. Streamr and Waku let a prover subscribe to meter traffic without individual publishers knowing its address.

```text
                     +--> HTTPS endpoint ---------> known prover
publisher / gateway -+--> Streamr action stream --> subscribers
                     +--> Waku action topic ------> subscribers
                     |
                     +--> optional archives ------> readers and auditors
```

Delivery requires at least one reachable path in common. Streamr peers need the same stream and appropriate permissions. Waku peers need compatible routing and a shared topic. Deployments can distribute publishing across gateways so a central publisher need not be the only route. Paths that share an upstream connection can still fail together.

A publisher can retain the highest valid signed account for each meter and rebroadcast it until the finalized account on its chosen Rollup reaches or exceeds that value. An HTTP acknowledgement confirms only receipt. When a higher authenticated reading arrives, it can replace the pending one for delivery. An archive may still retain both.

## Archival and recovery

### Preserving evidence

Clients choose where to preserve original signed payloads. They can keep private copies, publish to **Arweave**, pin to **IPFS**, write to **EthStorage** or upload to **Ethereum Swarm (EthSwarm)**. Several destinations can operate in parallel. Commitment can proceed while an archive is unavailable.

An archive can index evidence by meter ID, signing key and lifetime account. Keep the original payload and enough context to establish which key was authorized on the relevant branch. Two identical accounts may have been observed at different times. A content identifier helps check retrieved bytes, while continued access depends on retention such as maintaining an [IPFS pin](https://docs.ipfs.tech/concepts/persistence/).

A Rollup account alone cannot recover the signature, intermediate measurements or the time at which energy was consumed. Applications that need this detail should define their own access, retention and timekeeping rules.

### Recovering a meter after a reboot

Meters should persist their lifetime account across restarts. A prover can reconstruct its view from Ethereum and rebroadcast evidence. A meter may have measured energy that no other participant has seen.

For example, a device may have reached 1,000 kWh while Ethereum shows 980 kWh. Restarting measurement from the onchain account alone would lose the remaining 20 kWh from the device’s running total. The onchain value gives a lower bound.

The reference recovery exchange uses the meter’s own signature to authenticate a saved account.

```text
meter  -- signed zero account + optional public key --> gateway
meter  <-- highest retained signed account ------------ gateway
                 verify locally, then persist
```

A signed zero requests recovery and cannot advance the Rollup. The gateway checks the active key and returns the original nonzero payload only if it verifies and is at least as high as the onchain account. The meter verifies it using its locally provisioned key, rejects a rollback below any surviving account and persists the value before resuming measurement. A missing reply gives no authority to reset the account.

A valid signature proves origin. If all local state is lost, the meter cannot tell from that signature alone whether a newer account exists. An older valid reply can still cause undercounting. Durable device storage remains the strongest protection against that loss. [Reference recovery checks](https://github.com/M3tering/Console/blob/9178b17ed8f5d9b534a53a7de11fc70965433c16/firmware/register_recovery.h)
