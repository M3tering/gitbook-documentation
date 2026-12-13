---
description: The evolution from SmartWeave interaction replay to proof-verified energy accounts on Ethereum.
icon: code-merge
cover: ../../.gitbook/assets/monzov2-OG.png
coverY: -67.4265339626058
---

# V2.0 · Protocol architecture

M3tering’s objective is a **cryptographic world meter**. Ethereum provides a common execution environment in which mutually distrustful parties can verify the same computation. M3tering aims to make energy measured at independently operated physical boundaries available to that environment as verifiable, addressable state. The unit of agreement is a meter account at a specified block on a chosen Rollup. A global sum would require a model of topology and flow direction to avoid counting the same energy at successive boundaries.

## From v1 to v2

V1 established the primitives that survive the change in architecture. These include a persistent M3ter identity, device-held Ed25519 keys, and ordered measurements that third parties can authenticate. Its SmartWeave evaluator combined metering interactions with registration and top-up records to compute a power purchase agreement’s state. V2 exposes cumulative whole watt-hours and the last accepted nonce for each meter as a common input to independent contracts. Ethereum verifies a succinct proof of the transition (Groth16 in the reference prover) and makes the result available during EVM execution. [V1 state evaluation](../v1.0/state-evaluation-smartweave.md) · [V2 state evaluation](state-evaluation-rollup.md)

```text
V1   Arweave interaction history        EVM registration / payment events
                  |                                     |
                  +------------> SmartWeave <-----------+
                                 evaluation
                                     |
                                     v
                              PPA account state

V2   signed actions ---> independent prover ---> proof + changed words
                               ^                          |
                               | old words and keys       v
                               +------------------- Ethereum Rollup
                                                          |
                                                          v
                                                 application contracts
```

| Design dimension | V1 · SmartWeave | V2 · Ethereum Rollup |
| --- | --- | --- |
| Signed measurement | Stringified nonce, voltage, current and energy in kWh | Eight binary bytes encode a nonce and an increment in mWh |
| State evaluation | An evaluator derives PPA state from ordered interactions on Arweave and referenced EVM events | A prover verifies a batch offchain. Ethereum checks its proof against the destination Rollup’s live state |
| Availability | The Arweave interaction history is an input to evaluation | Ethereum exposes the accepted account state. Clients independently retain and distribute signed inputs |
| Application interface | PPA-specific registration, top-up and metering functions | Meter-indexed Wh and nonce available to contracts with independent tariffs, claims and settlement rules |
| Continuity | An evaluator can reconstruct the contracted history from its inputs | A v2 child can authenticate a parent snapshot at genesis. Each consumer independently chooses a branch |

This is an architectural evolution. A v1 SmartWeave payload and a v2 binary action have different signed preimages. The v2 fork proof imports accounts from a compatible Ethereum Rollup. Translating historical v1 interactions into v2 genesis would require its own authenticated mapping. [V1 payload](../v1.0/data-payload-format.md) · [V2 payload](data-payload-format.md) · [Fork genesis](forks.md)

## Scaling model

Let **A** be the number of accepted actions, **M** the number of distinct updated meters, and **W** the number of distinct storage words they occupy in a batch. Signature checking scales with A offchain. Ethereum verifies one ordinary batch proof and receives **36W bytes** of encoded state updates, excluding the proof and outer ABI framing. Four meter accounts share each word, so `ceil(M / 4) <= W <= M <= A`. Repeat observations of an active meter increase proving work without increasing its word count.

For 1,000 actions from 20 meters, the update body is 180 bytes if those meters occupy five words, or 720 bytes if they occupy 20. Both cases verify 1,000 device signatures offchain. The gain is amortization over readings and constant-size access to one meter’s settled account. Signature throughput, missing nonces, L1 gas per changed word and competition for the same word still bound settlement. Establishing end-to-end throughput requires measurements for a particular workload.

## Independent choices and trust boundaries

* **Identity and measurement.** The NFT owner authorizes a key on a particular Rollup. A proof authenticates increments under that key. Calibration, installation and the physical boundary observed remain external assumptions. [M3ter identity](../m3ters.md)
* **Inclusion and retention.** Publishers and provers choose overlapping transport paths. Archive writers choose retention targets independently. Validity, timely inclusion and later retrieval have different requirements. [Delivery and independent provers](running-a-prover.md) · [Archives and recovery](archives.md)
* **Canonical state.** Ethereum consensus orders transactions to each Rollup. Selecting a Rollup among compatible forks is application policy. A consumer can bind itself to an address or delegate branch selection through an ENS record it chooses. [Fork choice](forks.md) · [Application dependencies](applications.md)
