---
description: How provers update energy accounts, how contracts read them and how applications choose a fork.
icon: terminal
cover: ../../.gitbook/assets/bafybeig7vgexhnre4doaqowyrhppq4mxrmy5h2kteaur73jakskhx7gcaq.png
coverY: 293.97326058923727
---

# Rollup state

On a chosen Rollup, `account(id)` returns a meter’s total in whole watt-hours. `nonce(id)` returns the last action included for that meter. A fresh account starts at zero for both. An application can read these values from its own contract. Offchain readers comparing several meters should use the same Ethereum block so the values describe the same point in time.

For the two decisions an application makes when changing branches, see [what a fork inherits](#forks-and-fork-choice) and [how an application adopts it](#choosing-a-rollup-in-an-application).

## How readings become watt-hours

For each meter, the prover starts at the stored nonce and accepts consecutive, correctly signed actions beginning with the next nonce. It adds their energy in mWh, divides the sum by 1,000 and adds the whole Wh to the existing account. A valid zero-energy action advances the nonce too.

**Rounding happens once per meter per commitment.** Two readings of 600 mWh in the same commitment add 1 Wh. In separate commitments each adds 0 Wh. In both cases the nonce advances twice. The account therefore records whole Wh under the chosen batch boundaries. The [original signed readings](data-payload-format.md#archival-and-recovery) preserve the finer measurement.

## SP1 execution and Groth16 verification

M3tering expresses these rules as a Rust program that runs inside **SP1**, a zero-knowledge virtual machine (zkVM). This program, called the *guest*, checks device signatures, nonce order, energy arithmetic and field limits. Using a general-purpose VM lets implementers review and test the accounting as ordinary code. SP1 supplies the machinery to prove the compiled RISC-V program ran correctly, avoiding a separate custom circuit for the accounting rules. [SP1](https://github.com/succinctlabs/sp1) · [Transition guest](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/program/src/main.rs)

```text
Offchain                                  Ethereum
signed actions, old words, keys           proposed updates, live state
             |                                         |
             v                                         v
     SP1 accounting guest                      Rollup checks inputs
             |                                         |
             +-------- Groth16-wrapped proof --------> verifier
                                                       |
                                                       v
                                                commit or revert
```

Two keys play different roles. The meter’s Ed25519 key identifies who signed an action. The **program verification key** identifies which accounting program the Rollup accepts. The Rollup checks a Groth16-wrapped proof against that program key and a digest it builds from the chain ID, its own address, and the old words, new words and keys for the meters being updated. An ordinary batch needs no historical Ethereum storage proofs because the Rollup can read those inputs directly. Groth16 verification uses Ethereum’s BN254 curve and pairing operations and relies on the proof system’s trusted setup. [Groth16](https://eprint.iacr.org/2016/260) · [EIP-196](https://eips.ethereum.org/EIPS/eip-196) · [EIP-197](https://eips.ethereum.org/EIPS/eip-197)

Anyone can collect actions, generate a proof and pay to submit it. An application can run its own prover if timely inclusion matters. Different provers can advance disjoint storage words independently. If one changes a word another proof used as its starting point, that proof becomes stale, even if the two provers worked on different meters in the word. Rotating a key used in a pending proof can also invalidate it.

## What Ethereum writes

Four consecutive meter IDs share a 32-byte storage word. Each meter gets 40 bits for its Wh account and 24 bits for its nonce. For example, IDs 32 through 35 share word 8, with meter 32 in the least significant lane. The largest account is 1,099,511,627,775 Wh and the last usable nonce is 16,777,215. The accounting program checks both limits before writing a value.

Each changed word contributes a **4-byte slot index and a 32-byte replacement value**. The prover sends these records in ascending slot order and preserves the other meters in each word. A successful commitment emits the same bytes in `StateCommitted(updates)`. An indexer can apply the replacements in chain order. Contracts can read current totals directly from storage. [Rollup contract and getters](https://github.com/M3tering/Rollup/blob/21556031c4517b18b774e93d2f8c880b7ab1a0e9/src/Rollup.sol)

<details>
<summary>Exact encoding for implementers</summary>

Divide the meter ID by four using integer division to get its slot. The remainder selects one of four 64-bit lanes, numbered from the least significant end. Within each lane the nonce occupies the high 24 bits and the Wh account the low 40 bits.

The Rollup hashes the 32-byte chain ID and 20-byte contract address followed by one entry per changed slot. Each entry contains the 4-byte index, 32-byte old word, 32-byte new word and 32-byte key digest. To build the key digest, concatenate four entries in lane order, using the registered 32-byte public key for a changed lane and 32 zero bytes for an unchanged lane. Both hashes use Keccak-256. Integers use big-endian encoding and the fields are concatenated without padding between them. [Statement encoding](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/lib/src/transition.rs)

</details>

## Forks and fork choice

Anyone can deploy a child Rollup from a compatible parent’s state at a particular Ethereum block. A separate SP1 *genesis* program proves that the snapshot contains the parent’s complete set of accounts and nonces at that block. The child verifies this proof and installs the snapshot in its constructor. The parent stays live. No protocol role can require other participants to adopt the child.

```text
parent Rollup ---- snapshot block ------------------> parent updates
                         |
                         +--> child genesis --------> child updates
                              same accounts and nonces
                              empty key registry
```

The key registry starts empty on the child. Each M3ter NFT owner chooses whether to enroll the device there, and can reuse its existing key without changing the firmware. The owner can separately revoke the parent registration to stop that meter advancing there. A fork copies one checkpoint. It does not import subsequent parent updates or convert v1 SmartWeave history.

<details>
<summary>How the child authenticates its starting state</summary>

The genesis program checks the Ethereum account proof for the parent and reconstructs its storage trie. A match with the historical storage root lets it prove that the exported words are complete. The proof binds the parent address, block hash, array length and hash of the indexed nonzero words. The reference prover obtains the account proof through `eth_getProof`. The constructor checks the block hash with `BLOCKHASH` or, where available, the EIP-2935 history contract. The latter covers up to 8,191 ancestor blocks. All imported words must fit in one deployment transaction, including its gas and initcode limits. [Genesis program](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/genesis/src/lib.rs) · [EIP-1186](https://eips.ethereum.org/EIPS/eip-1186) · [EIP-2935](https://eips.ethereum.org/EIPS/eip-2935) · [EIP-3860](https://eips.ethereum.org/EIPS/eip-3860)

</details>

## Choosing a Rollup in an application

An application can pin a chain and Rollup address, follow a community’s ENS name, or publish a choice under a name it controls. An immutable contract can follow a fork by resolving its chosen name when it reads state. Resolving once during deployment fixes the original address. The party controlling the record can change which Rollup its followers read. For an onchain contract, the resolution must work on its execution chain or supply a result the contract can authenticate. [ERC-137, ENS](https://eips.ethereum.org/EIPS/eip-137) · [ERC-3668, offchain lookups](https://eips.ethereum.org/EIPS/eip-3668)

Before adopting a child, check its parent, snapshot block, code, verifier and who can change the accepted program. The Sepolia reference deployment gives its deployer that last power for testing. A genesis proof establishes where a child began. The child’s code determines what it can accept next.

Applications that settle payments also need a checkpoint of their own. Keep the Rollup, block, meter ID, nonce and Wh total through which payment has already been made. If a child starts before that checkpoint, some readings may appear again on the child. Reconcile the overlap before paying the next increase. Equal nonces can correspond to different energy totals across branches, even with identical readings if the batch boundaries changed.
