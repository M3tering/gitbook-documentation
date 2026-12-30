---
description: What a meter signs, how evidence reaches independent provers and what clients can preserve.
icon: binary
cover: ../../.gitbook/assets/uplink.png
coverY: 275.4842924501505
---

# Meter data

Each time a meter reports its **lifetime account**, one signature lets any number of recipients authenticate that reading. A gateway can change networks, a prover can go offline and an archive can change operators. A reader who obtains the original bytes and the authorized public key can still verify the reading independently.

## What the device signs

A V2 reading is **73 bytes**. The first nine bytes are the message. The remaining 64 bytes are its [Ed25519 signature](https://www.rfc-editor.org/rfc/rfc8032#section-5.1).

```text
offset   0         1                        9                       73
         +---------+------------------------+------------------------+
         | 0x00    | lifetime account (mWh) | Ed25519 signature      |
         +---------+------------------------+------------------------+
         |<-------- signed bytes ---------->|
         |<---------------------- payload -------------------------->|
```

The first byte selects the format. In format zero, the next eight bytes are an unsigned, big-endian integer in milliwatt-hours. For 600 mWh the nine bytes are `00 00 00 00 00 00 00 02 58` in hexadecimal. The meter signs the raw bytes, including the format byte. Hexadecimal and spaces here are for display.

The format byte lets clients distinguish incompatible messages. A client that does not recognize a format must leave it uninterpreted. For format zero, verify the signature over all nine bytes before using the total. The signature covers even the low eight bits that fall below Ethereum’s settlement precision.

<details>
<summary>Interoperability example for independent readers</summary>

The following values are hexadecimal. Join the message and signature in that order to form the payload. The public key is provided separately for verification.

```text
Public key
197f6b23e16c8532c6abc838facd5ea789be0c76b2920334039bfa8b3d368d61

Message
00fedcba9876543210

Signature (two consecutive 32-byte halves)
add69e0924fdf0449215886a877a9b6f7db858b4eeb3743e99cc6408288caa80
97c007d7cfa78323692c91356812ef7a30bf7106aeb84456059a5850b1234506
```

The signature verifies and the unsigned account is 18,364,758,544,493,064,720 mWh. The settled value is 18,364,758,544,493,064,704 mWh. A reader needs exact integer arithmetic throughout this range.

</details>

### Identity and envelopes

A [M3ter’s identity](../m3ters.md) comes from its registered signing key on a chosen Rollup. The ID, chain, Rollup address and time of measurement are outside the nine signed bytes. A gateway can attach a routing envelope, and several independent networks can carry the same evidence. An application relying on additional telemetry such as voltage or time needs separate authentication for those fields.

On first contact a device can append its 32-byte public key, bringing the transmission to 105 bytes. A receiver can look up the ID with `m3terId(key)`. This lookup also resolves retired keys. Before accepting a live reading, the receiver must confirm that the key is nonzero, matches `publicKey(id)` and verifies the signature. A remembered route supplies the ID for later messages. Signing authority can change even when the route stays the same.

The same evidence can support a claim on more than one branch when each branch authorizes that key. The [batch proof](state-evaluation-rollup.md#sp1-execution-and-groth16-verification) binds a particular submission to its chain and Rollup.

## Parallel delivery

Publishers and provers choose their own combination of paths. A publisher can use all of them simultaneously. There is no designated inbox that every reading has to pass through.

```text
                    +--> HTTPS ------------------> known prover
                    |
signed payload -----+--> Streamr stream ---------> subscribers
                    |
                    +--> Waku topic -------------> subscribers
                    |
                    +--> optional archives ------> readers and auditors
```

HTTPS is useful when a publisher knows a prover’s address. Streamr and Waku let independent provers subscribe without a separate arrangement with each publisher. Delivery requires at least one reachable path in common. Participants must agree on stream or topic, access permissions and envelope encoding. Paths sharing one gateway or uplink can still fail together.

A publisher can keep the highest valid reading for each meter and rebroadcast it periodically. Once the finalized account on a chosen Rollup reaches the reading’s rounded value, the publisher can stop resending it for that branch. A newer signed total can replace an outstanding reading because it already covers the earlier energy. A publisher following several branches tracks confirmation separately for each.

## Archival and recovery

**Delivery, settlement and preservation serve different purposes.** A prover can discard a superseded reading for batching. An auditor may need that same reading years later. Ethereum makes the settled account available to contracts, but the account alone cannot reproduce a signature, an intermediate observation or the time at which energy flowed.

Clients choose what to retain and where. They can keep private copies, publish to **Arweave**, pin to **IPFS**, write to **EthStorage** or upload to **Ethereum Swarm (EthSwarm)**. Several archives can operate independently and in parallel. No particular archive has to acknowledge a reading before it can settle.

An archive should preserve the original signed bytes, the signing key and enough context to establish the key’s association with a M3ter on the relevant branch. Two identical accounts may have been observed at different times. Record observation times separately from the evidence signed by the meter. Content identifiers help verify retrieved bytes. Continued access also requires retention, such as maintaining an [IPFS pin](https://docs.ipfs.tech/concepts/persistence/).

<details>
<summary>Recovering a meter after a reboot</summary>

A prover can rebuild its working view from Ethereum and rebroadcast evidence. A meter may have measured energy that nobody else has seen. It should persist its full lifetime account across restarts.

For example, a device may have reached 1,000 kWh while Ethereum shows 980 kWh. Restarting from the settled account would lose 20 kWh from the device’s running total. The onchain value gives a lower bound.

One optional recovery exchange uses the device’s own signature to authenticate a saved reading.

```text
meter  -- signed zero account + optional public key --> gateway
meter  <-- highest retained signed account ------------ gateway
                 verify locally, then persist
```

In this exchange, a signed zero requests recovery and cannot advance the Rollup. The gateway checks the active key and returns the original nonzero payload only if its signature verifies and its account is at least the settled value. The meter verifies the response with its own provisioned key, rejects a rollback below any surviving local account and persists the value before resuming measurement.

When all local state is lost, the device cannot tell from a signature alone whether a newer account exists. An older valid reply can still cause undercounting. Silence gives no authority to reset the account.

</details>
