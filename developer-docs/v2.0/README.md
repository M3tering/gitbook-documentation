---
description: How independent participants agree on energy measurements and choose the rules that give them meaning.
icon: code-merge
cover: ../../.gitbook/assets/monzov2-OG.png
coverY: -67.4265339626058
---

# V2.0 · Protocol architecture

Ethereum gives applications a shared computer. M3tering aims to be the **cryptographic world meter**, giving those applications a common way to verify how much energy a particular meter has reported.

In V2, each [M3ter](../m3ters.md) has a **lifetime account**. A device signs the cumulative energy it has measured. Anyone can deliver that evidence, and anyone can help establish the account on Ethereum. A power purchase agreement, a prepaid service and a community energy dashboard can all use the same account while making their own decisions about what it means.

## From V1 to V2

[V1](../v1.0/README.md) made the state of a power purchase agreement independently reproducible. A participant could read the signed meter interactions on Arweave, combine them with events from Ethereum and evaluate the agreement using SmartWeave.

V2 makes the **measurement itself** independently reusable. Ethereum holds the settled account, so a contract can read it during execution. Two applications can agree on the amount a meter reported even if they disagree on tariffs, beneficiaries, settlement periods or the value of the energy.

| Design question | V1 · Genesis | V2 |
| --- | --- | --- |
| What does the meter sign? | [An interval record](../v1.0/data-payload-format.md) containing a nonce, voltage, current and energy | A format byte and a cumulative energy total |
| How is state established? | [SmartWeave evaluates](../v1.0/state-evaluation-smartweave.md) recorded interactions and contract events | Ethereum verifies a reading directly or verifies one proof covering many readings |
| What must a new participant obtain? | The interaction history needed to reproduce the agreement | The chosen Rollup’s state and any newer signed evidence it wants to submit |
| Who decides what history to keep? | Arweave holds the interactions used in evaluation | Clients choose how to preserve evidence and which archives to use |

Both versions use Ed25519 signatures. V2 changes what a signature attests to and how other participants can use it.

```text
V1   meter interactions on Arweave + Ethereum events
                         |
                         v
                SmartWeave evaluation --> agreement state

V2   signed lifetime accounts
             |
             +--> independent provers --> batch proof ----+
             |                                            |
             +--> any relayer ----------> direct reading -+
                                                          |
                                                          v
                                                  Ethereum Rollup
                                                          |
                                     +--------------------+-----------+
                                     v                    v           v
                                 prepaid service    power sales    other apps
```

## Why repeated readings are safe

The device accumulates energy locally. Every higher total includes the energy covered by earlier readings. On a given Rollup, each meter keeps the highest authenticated value accepted for it. Delivering the same reading twice adds no energy. Missing an intermediate reading leaves a gap in the observation history, but a later total can still advance the account.

Meters sign integer milliwatt-hours (mWh). Ethereum records complete units of 256 mWh. Rounding applies to the lifetime total, so a device keeps measuring from its full value across every settlement.

| Signed total in arrival order | Settled account | Reason |
| ---: | ---: | --- |
| 600 mWh | 512 mWh | Two complete units |
| 1,250 mWh | 1,024 mWh | Four complete units |
| 900 mWh | 1,024 mWh | A lower reading arrives late |
| 1,250 mWh | 1,024 mWh | The same reading arrives again |
| 1,280 mWh | 1,280 mWh | Another 30 mWh completes the fifth unit |

At most 255 mWh separates a signed total from its rounded value. Delivery delays or unavailable evidence can leave a larger gap between a device and Ethereum.

## Independent participation

**Publishers choose how evidence travels.** They can send the same signed bytes over several paths at once. A publisher can reach a known prover directly and reach others through peer-to-peer networks. A prover can join without asking every publisher to add its address.

**Provers choose which evidence to include.** A prover can start with an empty local database, read Ethereum state and listen for fresh or rebroadcast accounts. It needs no private record of every reading already counted. Applications can operate their own prover or submit a reading directly if other provers omit it.

**Applications choose which state to recognize.** A Rollup is an Ethereum contract that verifies claims and maintains accounts under a particular set of rules. Anyone can propose a different set of rules by deploying a fork. Each application can pin an address or follow a name it controls. Each meter owner decides whether to enroll a device on that branch.

## What determines scale

If 20 meters publish a thousand readings between them, a prover can bring all 20 accounts up to date using just 20 signatures, one for the highest eligible total per meter. Ethereum verifies one batch proof. Four consecutive meter IDs share a storage word. If those 20 meters occupy five words, the claims take 160 bytes. If they occupy 20 words, the claims take 640 bytes. Both figures exclude the proof and outer transaction encoding.

Proving work depends on the selected signatures and the evidence authenticating their keys. Ethereum work depends largely on the number of words touched. Packing four accounts together spreads the [cost of accessing state](https://eips.ethereum.org/EIPS/eip-8038) across their updates. Creating a storage entry can also incur a [separate cost for state growth](https://eips.ethereum.org/EIPS/eip-8037). Independent provers can work on overlapping sets of meters without agreeing on a global order.

## What the account establishes

A signature authenticates what a key reported. Calibration, installation and the relationship between the device and a physical boundary determine what that report means. A grid-wide total needs a model of those boundaries. Adding the accounts of a generator and a downstream consumer could count the same energy twice.

* [Meter data](data-payload-format.md) describes the signed evidence, parallel delivery, archival and recovery.
* [Rollup state](state-evaluation-rollup.md) explains verification, concurrent updates, reading accounts, settlement and voluntary fork choice.
