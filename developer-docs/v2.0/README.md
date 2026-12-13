---
description: How v2 turns signed meter readings into energy accounts that contracts can use.
icon: code-merge
cover: ../../.gitbook/assets/monzov2-OG.png
coverY: -67.4265339626058
---

# V2.0 · Protocol architecture

M3tering aims to be the **cryptographic world meter**. Ethereum gives contracts a shared way to run computations. M3tering gives those contracts a shared way to ask how much energy a particular meter has reported and to verify how that total was calculated. Each meter measures a physical boundary. Combining accounts into a grid-wide total requires knowing how those boundaries connect, since the same energy can pass through several meters.

## From v1 to v2

V1 established the meter’s identity and its ability to sign its own readings. It recorded interactions on Arweave. SmartWeave evaluators replayed them alongside registration and payment events to calculate the state of a power purchase agreement. [V1 state evaluation](../v1.0/state-evaluation-smartweave.md)

V2 makes the **meter account** available to any application. An Ethereum contract called the Rollup holds a cumulative total in whole watt-hours for each meter. It also records the sequence number of the last accepted reading, called the *nonce*. Anyone can submit a proof that a batch of signed readings advances those values correctly. A billing contract can read the result during its own execution and apply its own tariff. The device signature establishes which key reported the energy. Calibration and correct installation still determine how faithfully it represents the physical system.

```text
V1   Arweave interactions + EVM events --> SmartWeave --> agreement state

V2   signed readings --> independent provers --> Ethereum Rollup
                                                       |
                                                       +--> billing
                                                       +--> asset accounting
                                                       +--> other contracts
```

## Why v2 can handle more readings

The prover checks every signature offchain. Ethereum verifies one proof for the batch and writes only the storage words that changed. Four meter accounts fit in one word. If 1,000 readings come from 20 meters packed into five words, the encoded updates occupy **180 bytes**. If those meters occupy 20 separate words, the updates occupy **720 bytes**. Both figures exclude the proof and outer transaction encoding. More readings from the same meters add proving work without increasing the number of words Ethereum must write.

This division of work lets contracts read current accounts without replaying the measurement history. How quickly accounts advance still depends on readings reaching a prover, proving capacity and Ethereum gas. Participants choose their delivery paths, archives, provers and the Rollup their applications follow.

* [Meter data](data-payload-format.md) covers the signed bytes, key registration, parallel delivery and recovery of original readings.
* [Rollup state](state-evaluation-rollup.md) covers accounting, SP1 proofs, Ethereum commitments, contract reads and opt-in forks.
