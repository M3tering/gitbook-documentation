---
description: How an application chooses a source of verified energy and keeps its agreements consistent across forks.
---

# Building on verified state

A cooperative paying a generator can read the meter’s cumulative Wh from its chosen Rollup and apply its tariff to the increase since its last settled reading. The Rollup supplies the measurement account. The cooperative supplies the identity of the generator, its agreement and the checkpoint through which it has already paid.

## Keep the contract immutable and the fork choice explicit

An agreement can bind itself permanently to a chain and Rollup address. Another option is to bind its code to a particular **ENS name and resolution mechanism**, then resolve that name’s address when it uses the Rollup. When the designated name changes, the same deployed agreement can read the successor. This works only if the application resolves changes at use time or has an explicit, verifiable refresh policy. Resolving a name once at deployment fixes that address.

An application can control its own name or follow a community-maintained one. Its users should be able to identify who controls that record and which changes the application will accept. A contract that must resolve the name within an Ethereum transaction needs a record and resolution path callable on its execution chain. A client can follow an offchain lookup or consult another chain, but a contract would need a way to authenticate such a result. [ENS resolution](https://docs.ens.domains/resolution/)

Define what happens when the record is missing or points to an incompatible contract. For example, an agreement can pause new settlements until it can authenticate an eligible target. A matching interface alone is weak evidence. Check the child’s verification rules and authority to change them, its parent, and the block hash at which its accounts began. The Sepolia reference deployment allows its deployer to change the ordinary proof program for testing. That authority matters to anyone relying on it. [Forks and fork choice](forks.md) · [Reference Rollup](https://github.com/M3tering/Rollup)

## Settle the same energy once

Suppose the cooperative has paid through nonce 105 on the parent and its chosen child forked at nonce 100. A valid genesis proof establishes the balance at 100. Paying the child’s balance again, or treating the next five readings as fresh revenue, would pay twice for part of the same history.

Record the branch, meter, nonce and cumulative Wh used for a settlement, with a block reference and a finality policy. On a fork, reconcile what was already paid before allowing a new withdrawal. If the checkpoint predates a payment, verify the overlapping readings or apply a reconciliation rule agreed in advance. Equal nonces alone do not establish equal energy on divergent histories. If there is insufficient evidence, the agreement can wait. [What the Rollup verifies](state-evaluation-rollup.md)

## Independence in practice

An application can read verified state directly onchain, operate its own Ethereum node for offchain reads, subscribe to meter traffic and run its own prover. That gives it a route to inclusion when a hosted prover goes offline or omits a meter. It can also retain the signed inputs wherever its auditors can retrieve them. A read-only application can use the same verified state and leave publication and proving to other participants. Each choice addresses a different dependence. [Delivery and independent provers](running-a-prover.md) · [Archives and recovery](archives.md)
