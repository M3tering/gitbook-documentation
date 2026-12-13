---
description: Authenticated snapshot genesis, per-branch key enrollment and opt-in fork choice via ENS.
---

# Forks and fork choice

A fork is a new Rollup whose genesis imports the complete accounting state of a compatible parent Rollup at one canonical Ethereum block. Deployment is permissionless. The protocol provides no privileged fork proposer, parent-sealing role or mandatory successor. The parent and child can both accept new proofs after the snapshot.

```text
                         snapshot block B
parent R      -----------o---------------------> parent commitments
                         |
                         | genesis proof of R's accounts at B
                         v
child R'                 o---------------------> child commitments
                         |
                         +-- accounts and nonces inherited
                         +-- key registry initially empty
```

## Genesis validity

Fork genesis uses a separate SP1 guest and a dedicated program verification key. An ordinary batch proof cannot initialize a child. The genesis guest authenticates the parent account against the state root in the block header and reconstructs its storage trie. Matching the authenticated storage root establishes completeness of the witness. The program extracts the logical word-array length and its sorted, nonzero indexed words. The child constructor checks a succinct proof over `abi.encode(parent, blockHash, length, keccak256(records))` against a block hash obtained from Ethereum. A missing nonzero word or a substituted value would change the committed export.

Genesis authentication has different costs from ordinary settlement. It requires a historical witness offchain and writes the exported nonzero words onchain in one creation transaction. The snapshot block must remain within the history accessible to the constructor. Transaction gas and initcode limits bound the size of an atomic import even when the proof itself is small. A finalized checkpoint identifies a stable point of common ancestry. [Genesis program](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/genesis/src/lib.rs) · [Fork constructor](https://github.com/M3tering/Rollup/blob/21556031c4517b18b774e93d2f8c880b7ab1a0e9/src/ForkRollup.sol)

The reference prover obtains the parent account proof through the `eth_getProof` JSON-RPC method described by EIP-1186. The RPC returns trie witnesses that a verifier can check against an independently authenticated state root. Enumerating and authenticating the complete snapshot requires the additional trie reconstruction described above. At deployment the constructor first tries `BLOCKHASH` (the preceding 256 blocks), then the EIP-2935 history contract where available (up to 8,191 ancestor blocks). EIP-3860 bounds and meters initcode, which includes the encoded constructor arguments carrying the snapshot. These constraints apply to fork genesis. Ordinary batches authenticate their old words directly from live contract storage. [EIP-1186](https://eips.ethereum.org/EIPS/eip-1186) · [EIP-2935](https://eips.ethereum.org/EIPS/eip-2935) · [EIP-3860](https://eips.ethereum.org/EIPS/eip-3860)

## Adoption and authority

The copied nonce determines the first admissible action on the child. Key enrollment remains a decision for each NFT owner. Registering the existing device key permits continued operation under the same signed format without a firmware change. An owner may revoke the key on the parent to freeze that meter’s parent account. Neither decision changes any other meter or any application’s choice of branch. [Meter identity](../m3ters.md)

At the application layer, canonicality is opt-in. Consumers may pin a chain and Rollup address, resolve an ENS name they control, or follow a record published by another party. Updating a name changes the selected target for consumers that elected to resolve it. A prover adopting the child has no authority over another prover’s target or an application’s resolver.

The genesis proof certifies continuity at the named block. Adopters independently evaluate the intended parent, child code, verification program and future upgrade authority. A historical account snapshot alone imposes no constraints on successor rules. [Application fork-choice policy](applications.md)
