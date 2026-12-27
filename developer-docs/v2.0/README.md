---
description: How signed lifetime accounts make energy measurements available to Ethereum applications.
icon: code-merge
cover: ../../.gitbook/assets/monzov2-OG.png
coverY: -67.4265339626058
---

# V2.0 · Protocol architecture

M3tering aims to be the **cryptographic world meter**. Ethereum gives applications a shared computer. M3tering gives those applications a common way to verify how much energy a particular meter has reported.

The unit of state in v2 is the **lifetime account** of a meter. The meter signs cumulative energy in milliwatt-hours (mWh). The Ethereum Rollup keeps the highest authenticated total accepted for that meter, rounded down to a multiple of 256 mWh. A reading can advance the account whenever it crosses another 256 mWh boundary.

## From v1 to v2

[V1](../v1.0/state-evaluation-smartweave.md) established device identity and signed measurements. SmartWeave evaluators replayed Arweave interactions alongside registration and payment events to calculate the state of a power purchase agreement. V2 makes the underlying meter account available during Ethereum contract execution. Many agreements can read the same account and apply different rules to it.

Earlier designs added signed energy increments in nonce order. A missing increment could hold back every later reading. V2 moves accumulation to the meter. Each signed account already includes the energy measured up to that point. A higher account can advance the Rollup even when intermediate readings never arrive.

```text
V1   Arweave interactions + EVM events --> SmartWeave --> agreement state

V2   signed lifetime accounts
          |
          +--> independent provers --> SP1 batch proof --+
          |                                              |
          +--> any relayer ---------> direct submission -+
                                                         |
                                                         v
                                               Ethereum Rollup
                                                         |
                                      +------------------+------------+
                                      v                  v            v
                                   billing          asset income    other apps
```

## Why repeated readings are safe

Suppose a meter reports 600, 1,250, 900 and 1,250 mWh in arrival order. The highest signed total is **1,250 mWh**. It already includes the first 600. The onchain account reaches **1,024 mWh** (four counts of 256 mWh). Neither the delayed 900 nor the repeated 1,250 adds energy. When the meter reaches 2,000 mWh, the account advances to 1,792 mWh.

Rounding applies to the lifetime total. Fractional energy carries forward in the meter even across thousands of commitments. At any one accepted reading, the difference due to rounding alone is at most 255 mWh. Delivery delays or missing evidence can create a larger difference.

This lets publishers send the same evidence over several paths. A new prover can start with the Rollup and fresh or rebroadcast readings. It needs no private history of previously counted messages. Applications that need a measurement history can retain the original signed data independently.

## What determines scale

A prover can select the highest valid account it has for each meter. If 1,000 reports come from 20 meters, a batch can cover them with 20 signatures. Ethereum verifies one proof. Four accounts fit in one storage word. If those meters occupy five words, the encoded claims take **160 bytes**. If they occupy 20 words, they take **640 bytes**. Both figures exclude the proof and outer transaction encoding.

Proving work depends on the selected signatures and the Ethereum storage proofs for their keys. Ethereum verifies one proof and merges claims word by word. Creating a word costs more than updating an existing word. Packing nearby IDs into a batch spreads that cost across as many as four meters. Independent provers can split the work without agreeing on a global order. Applications decide which Rollup to follow, and can operate their own prover or submit evidence directly.

## What the account establishes

A signature authenticates what a device key reported. Calibration, installation and the association between that key and a physical boundary determine what the measurement represents. A grid-wide total also needs a model of those boundaries. Adding the accounts of a generator and a downstream consumer could count the same energy twice.

* [Meter data](data-payload-format.md) covers the signed payload, parallel delivery, archival and recovery after a reboot.
* [Rollup state](state-evaluation-rollup.md) covers proof verification, concurrent updates, contract reads, settlement and opt-in forks.
