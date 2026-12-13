---
description: Continue a parent Rollup’s accounts and nonces on a new contract.
---

# Forks and adoption

A fork deploys a new Rollup on the same chain, starting from the parent’s meter accounts and nonces at one historical block. The parent stays live and can advance independently. A meter at nonce 100 in that snapshot starts its next action on the child at 101. **Keys start empty on the child.** Each NFT owner opts in by registering a key there. Neither the existing firmware nor the signed action format needs to change.

A historical snapshot can be older than the parent’s latest commit. Applications should record the parent, snapshot block hash and child address when choosing which history to follow. An operator’s local fork name is only a way to resume work. Other applications choose a chain and contract address independently.

## Create and adopt a fork

The published polar-bear prover includes the genesis guest and matching child creation bytecode. Choose a local name, such as `sepolia-december`, and run these from the prover checkout:

| Command | Result |
| --- | --- |
| `./node fork sepolia-december` | Collect and check the snapshot without spending ETH or PROVE |
| `./node fork sepolia-december --prove` | Obtain a genesis proof and save the constructor inputs; the node keeps its current target |
| `./node fork sepolia-december --broadcast` | Obtain or reuse the proof, deploy the child and switch this node after finality |

Reuse the name to continue the same operation. Use a new name for a new snapshot. The worker stores `snapshot.json`, `witness.rlp` and, after proving, `proof.hex` under `/data/forks/<name>/`. An explicit proof request can spend SP1 credits even when scheduled proving is disabled. Broadcasting also requires deployment ETH. [Operator instructions](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/README.md#forking-a-rollup)

## What the genesis proof establishes

The guest authenticates the parent account against the state root in the Ethereum block header and reconstructs its complete storage trie off-chain. A match with the authenticated storage root establishes that the exported words are complete. The constructor receives only the parent address, block number, logical array length, sorted nonzero word records and succinct proof. It derives the canonical block hash and verifies public values encoded as `abi.encode(parent, blockHash, length, keccak256(records))`. The child preserves the full array length, including empty slots.

The CLI normally selects a finalized block. With an RPC that only serves account proofs at the head, it can capture the witness there and wait for that exact block to finalize before requesting a paid proof. For a specific older finalized block, use `--block NUMBER` and a suitable archive RPC. The constructor must still be able to authenticate the block hash at deployment using `BLOCKHASH` or the EIP-2935 history contract (up to 8,191 ancestor blocks where available). All imported words must fit in one creation transaction. [Fork constructor](https://github.com/M3tering/Rollup/blob/21556031c4517b18b774e93d2f8c880b7ab1a0e9/src/ForkRollup.sol) · [Genesis guest](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/genesis/src/lib.rs) · [EIP-2935](https://eips.ethereum.org/EIPS/eip-2935)

## When the node switches

Parent commitments can continue while the genesis proof is prepared. Before sending the deployment, the node journals one signed Ethereum transaction and pauses parent submissions. A successful child emits `Forked(parent, blockNumber, blockHash)` and `StateCommitted(records)` in its creation receipt. After that receipt is finalized and checked, a single PostgreSQL transaction changes the active Rollup address and reclassifies the queue against the imported nonces. A reverted deployment keeps the parent active. After interruption the worker can resume the journaled transaction.

Readings already counted at genesis stay consumed. Retained readings newer than the snapshot can advance the child once their signatures match its registered keys. A fork changes this node’s target; publishers, other provers and application developers choose whether to follow. [Cutover implementation](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/services/fork/deploy.cjs)
