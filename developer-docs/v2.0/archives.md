---
description: Availability of original signed evidence, redundant retention and historical verification.
---

# Archives and recovery

V1 uses Arweave’s interaction log as an input to SmartWeave evaluation. V2 publishes the data required to read or reconstruct **committed account state** on Ethereum. The individual device signatures and per-action mWh increments remain offchain. Validating a transition, reading the resulting state and recovering its original evidence are distinct operations. [V1 state evaluation](../v1.0/state-evaluation-smartweave.md) · [V2 commitment format](state-evaluation-rollup.md)

| Material | What it supports |
| --- | --- |
| Rollup storage at a specified block | Direct access to account and nonce on the chosen branch |
| Ordered update events, including fork genesis where applicable | Reconstruction of committed words and batch boundaries |
| Original signed actions, meter identifiers and historical keys | Signature revalidation, exact mWh reconstruction and audit of individual readings |

## Retention policy

Each client chooses zero, one or several archive targets. Arweave, IPFS, EthStorage, Ethereum Swarm (EthSwarm) and local storage are independent options. A client can replicate to several concurrently with live publication. An archive receipt is outside the Rollup’s transition statement. Losing an archive can compromise historical auditability or recovery of an unproved nonce while previously committed state remains readable on Ethereum.

```text
                                      +--> Arweave
                                      +--> IPFS pins
signed action set --> client policy --+--> EthStorage
                                      +--> Ethereum Swarm
                                      +--> local retention

(meter ID, nonce range) --> index --> copy reference --> signed bytes
```

A recoverable archive needs both retained bytes and a discoverable index. A client can publish a mapping from meter and nonce range to content references, with branch and key-history context for verification. The metadata is an untrusted retrieval aid. Verifiers check the returned bytes against the enrolled key for the relevant transition. A key rotation makes the latest key alone insufficient for retrospective verification. Content addressing authenticates retrieved content against its identifier. Continued availability depends on the storage arrangement, including pinning for IPFS. [IPFS persistence](https://docs.ipfs.tech/concepts/persistence/)

A signature proves authorship of a candidate action. Matching it to a particular historical commitment also requires the prior state, accepted nonce range and batch boundaries. The ordinary statement binds the changed state and used keys. It contains no per-action archive root. Where different signed inputs produce the same public transition, it cannot distinguish which copy or witness the prover used. Public replication also exposes the underlying consumption series to archive readers. Retention and disclosure policy belong to the client.
