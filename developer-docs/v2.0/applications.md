---
description: Runtime consumption, ENS trust boundaries and settlement across branch changes.
---

# Building on verified state

An application consumes meter state in the context of `(chainId, rollup, block, meterId)`. Its contract can read the cumulative whole-Wh account and last accepted nonce during EVM execution. Offchain consumers comparing multiple accounts should read against one block hash and choose a finality policy. Cross-chain consumption requires a separately authenticated state-transfer mechanism.

## Binding immutable code to a fork choice

```text
immutable application
    |
    +-- fixed address ---------------------------> Rollup R
    |
    +-- fixed ENS name + resolution mechanism
                    |
                    +-- resolve at use time -----> R or R'
                              ^
                              |
                      name / resolver authority
```

These are alternative application designs. Pinning a contract address fixes the endpoint. Pinning an ENS name permits subsequent branch selection without redeploying application bytecode. The consumer must resolve the name at use time or implement an explicit, verifiable refresh policy. Caching its initial address indefinitely fixes the original target.

ENS name resolution follows the registry and resolver model specified by ERC-137. An address record expresses a fork choice only because the consuming application assigns it that meaning. ERC-3668 specifies the CCIP Read callback protocol for resolutions that request data from an offchain gateway. A synchronous contract read needs an onchain result or a separate flow that verifies the callback result. [ERC-137, Ethereum Name Service](https://eips.ethereum.org/EIPS/eip-137) · [ERC-3668, CCIP Read](https://eips.ethereum.org/EIPS/eip-3668)

The record may be application-controlled or community-maintained. Control over resolution is authority over which state its followers consume. An onchain consumer needs a resolution path callable on its execution chain. Offchain or cross-chain lookups require authenticated results before a contract can rely on them. A consumer can suspend settlement on a missing record, incompatible implementation or unaccepted checkpoint. A matching ABI or self-reported parent alone does not establish a valid successor. The Sepolia reference Rollup also gives its deployer test-only authority to change the ordinary proof program. [ENS resolution](https://docs.ens.domains/resolution/) · [Fork validity](forks.md) · [Reference Rollup](https://github.com/M3tering/Rollup/blob/21556031c4517b18b774e93d2f8c880b7ab1a0e9/src/Rollup.sol)

## Settlement invariant

Within one accepted history, an agreement can compute payable energy as the difference between the current account and its last settled account. Record the branch, meter, nonce, cumulative Wh and checkpoint used for settlement. Tariffs, entitlement to revenue and finality thresholds are application rules.

Across a branch change, the invariant is **no previously settled increment becomes payable a second time**. If the fork checkpoint precedes the last paid nonce, the child initially lacks part of the settled interval. A consumer needs an explicit reconciliation rule before accepting a new delta. Equal nonces on divergent suffixes need not represent equal energy. Even identical actions can yield different whole-Wh totals if batch boundaries differ. A contract cannot infer payment continuity from nonce comparison alone. [Accounting and rounding](state-evaluation-rollup.md)

## Operational independence

A consumer may verify finalized Ethereum state using its own node, retain signed inputs, and operate a prover with its own subscriptions and inclusion policy. These address distinct dependencies on RPC providers, historical data providers and hosted provers. The remaining trust assumptions include meter enrollment and calibration, the chosen Rollup’s verifier, Ethereum finality, and any authority the application delegates to its ENS resolver. [Independent proving](running-a-prover.md) · [Historical evidence](archives.md)
