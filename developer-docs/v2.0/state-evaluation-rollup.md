---
description: How Ethereum verifies lifetime accounts, merges concurrent claims and lets applications choose a fork.
icon: terminal
cover: ../../.gitbook/assets/bafybeig7vgexhnre4doaqowyrhppq4mxrmy5h2kteaur73jakskhx7gcaq.png
coverY: 293.97326058923727
---

# Rollup state

On a chosen Rollup, `account(id)` returns a meter’s **lifetime account** in milliwatt-hours (mWh), rounded down to a multiple of 256 mWh. A fresh account starts at zero. Each accepted update keeps the greater of the stored account and the authenticated claim for that meter. Both submission paths verify the original signed mWh total and store the upper 56 bits. The getter restores the scale by multiplying by 256. An application can subtract two getter values on the same branch to measure the settled increase directly in mWh.

## Two ways to advance an account

Anyone with a [signed payload](data-payload-format.md#what-the-device-signs) can pay to submit it. The M3ter NFT owner controls which key can sign for the meter. Relaying that evidence requires no special role.

* **Direct submission.** A relayer calls `submitReading(id, message, r, s)`. The Rollup checks the nine-byte message and verifies the Ed25519 signature on Ethereum using the active key. The two 32-byte signature halves follow their original wire order. The call reverts unless the account strictly increases. This path remains available when no batch prover includes a reading.
* **Batch submission.** An independent prover selects one authenticated claim per meter and submits a proof with the packed claims through `commitState(anchor, updates, proof)`. Many meters share the cost of Ethereum proof verification. A prover can choose any subset of meters that fits its proving resources and the transaction gas limit.

```text
signed accounts --> SP1 guest --> Groth16 verification ----+
                                                          |
signed account ---> direct Ed25519 verification -----------+
                                                          v
                                         keep the higher account per meter
                                                          |
                                           Ethereum storage and events
```

## SP1 execution and Groth16 verification

The batch rules run as a Rust program, called the *guest*, inside the [SP1 zkVM](https://github.com/succinctlabs/sp1). Developers can review and test the rules as ordinary code. SP1 proves execution of the compiled RISC-V program, so the protocol needs no custom arithmetic circuit for its metering logic.

Two kinds of keys serve different purposes. A meter’s public key authenticates a reading. The **program verification key** selects the guest whose execution the Rollup accepts.

A prover chooses a recent Ethereum block as the **anchor** and obtains [EIP-1186 storage proofs](https://eips.ethereum.org/EIPS/eip-1186) for the enrolled keys. The guest checks the Rollup account against the state root in the block header and each key against the Rollup’s storage root. It verifies the meter signatures, format, ID bounds and ordering, then produces claims in units of 256 mWh. A prover can choose a subset of meters. The proof establishes that each claim has supporting evidence, without asserting that the prover saw every reading.

```text
Ethereum header --> state root --> Rollup storage root --> meter keys
        |                                                      |
        |                          signed accounts ------------+
        |                                                      v
        +--> anchor hash                            authenticated claims
                  |                                            |
                  +------------ SP1 public digest <------------+
```

The Rollup resolves the canonical block hash from the anchor height. Ethereum’s `BLOCKHASH` covers the previous 256 blocks and the [EIP-2935 history contract](https://eips.ethereum.org/EIPS/eip-2935) extends the window to 8,191 ancestor blocks. The Rollup reconstructs the digest from the chain ID, its own address, the block hash and the ordered claims. It verifies the Groth16-wrapped SP1 proof against that digest and the program key. A missing anchor or failed verification reverts the entire transaction. The header, storage paths, keys and signatures stay off the batch calldata. [Guest](https://github.com/M3tering/Prover/blob/bb2cab449e54448e7b0a1fb5b1a3a864d7f5c366/program/src/main.rs)

## Concurrent updates

The proof is independent of the accounts already in storage. A prover reads them to avoid unnecessary work and estimate gas. Ethereum compares the claims with the accounts present **when the transaction executes**. The anchor authenticates signing authority. It does not lock account values while a proof is being generated.

Suppose a direct submission advances meter 33 while a batch is being proved. All four meters below share one storage word. The table shows raw counts. For example, 250 counts represent 64,000 mWh.

| Meter ID | Stored at execution | Batch claim | Stored after merge |
| --- | ---: | ---: | ---: |
| 32 | 100 | 120 | 120 |
| 33 | 250 | 230 | 250 |
| 34 | 300 | Omitted | 300 |
| 35 | 400 | 450 | 450 |

The proof still advances meters 32 and 35. With unchanged signing keys, overlapping valid claims converge to the same account values in either order. If every claim is already covered, a valid batch succeeds without a storage update or event.

A key rotation or revocation changes the outcome for the entire word. The upper 32 bits record the block of the latest such change. If meter 34 rotates after the anchor, the Rollup skips word 8 even though meter 34 was omitted. Other eligible words still merge. A prover can retry the affected meters using a newer anchor and evidence valid under the keys at that block.

An anchor at the checkpoint height is valid because the block header commits to the state **after** all transactions in that block. Enrolling a key in an empty entry cannot revoke prior authority and leaves the checkpoint unchanged. Direct submission always checks the current key. Provers should compare finalized account values before retiring pending readings, since a successful receipt can include skipped words.

## What Ethereum writes

```text
word 8      most significant                              least significant
            +------------+-----------+-----------+-----------+-----------+
            | checkpoint | meter 35  | meter 34  | meter 33  | meter 32  |
            +------------+-----------+-----------+-----------+-----------+
bytes              4           7           7           7           7
lane                           3           2           1           0
```

Four consecutive meter IDs share a 32-byte word. Each account occupies an unsigned 56-bit lane. One count represents 256 mWh. The largest signed total, 2⁶⁴ − 1 mWh, fills the lane exactly and settles to 18,446,744,073,709,551,360 mWh (about 18.45 PWh).

Use `account(id)` for a single meter. It returns settled mWh directly. For bulk reads, check that the slot is below `wordCount()` before calling `words(slot)`. Higher slots represent zero. Read related accounts at the same Ethereum block.

```text
slot       = id / 4                         (integer division)
word       = words(slot)
checkpoint = word >> 224
count      = (word >> (56 * (id % 4))) & ((1 << 56) - 1)
accountMWh = count * 256
```

Use exact integer arithmetic. In Solidity, widen the extracted count to `uint64` before shifting left by eight. In JavaScript, use `BigInt`. The reference Rollup exposes `FORMAT() == 0`, `ACCOUNT_BITS() == 56` and `ACCOUNT_UNIT_MWH() == 256`. The last value tells readers how to interpret raw counts. Payload format and lane width alone do not identify their unit.

Each changed word shares one storage read and write across its claimed meters. Under [EIP-8038](https://eips.ethereum.org/EIPS/eip-8038) these operations consume regular gas. Creating a new storage entry also consumes state gas under [EIP-8037](https://eips.ethereum.org/EIPS/eip-8037). A batch of first readings can therefore cost considerably more than one updating the same number of existing accounts.

**Indexers should use the event.** Batch calldata contains claims, with zero for omitted meters. When any account advances, `StateCommitted(bytes updates)` contains the complete resulting words for all submitted slots. In the example, the event includes 250 and 300 for meters 33 and 34. Applying the calldata as a replacement would corrupt both accounts. Each event record contains a four-byte slot and a full 32-byte word. A successful direct update also emits its full resulting word. Track `KeyChanged` separately or reread the word to observe checkpoint changes between commitments. [Rollup contract](https://github.com/M3tering/Rollup/blob/0164e50565cab943cd6a868da4c2cfd1b4ba5f65/src/Rollup.sol)

<details>
<summary>Exact batch encoding for implementers</summary>

Each **32-byte calldata record** contains a four-byte slot followed by 28 bytes of claims. Slots are strictly increasing. Empty batches and all-zero claim records are invalid. The uint32 slot range accommodates meter IDs from 0 through 17,179,869,183.

The proof’s public value is one Keccak-256 digest. The following field widths are in bytes. Integers are big-endian and adjacent fields have no extra padding.

```text
record = slot[4] || lane3[7] || lane2[7] || lane1[7] || lane0[7]
digest = keccak256(chainId[32] || rollup[20] || anchorHash[32] || records)
```

The checkpoint comes from Ethereum storage. A prover cannot overwrite it through the claims. [Statement encoding](https://github.com/M3tering/Prover/blob/bb2cab449e54448e7b0a1fb5b1a3a864d7f5c366/lib/src/transition.rs) · [Encoding fixture](https://github.com/M3tering/Prover/blob/bb2cab449e54448e7b0a1fb5b1a3a864d7f5c366/fixtures/encoding.json)

</details>

## Forks and fork choice

Anyone can fork a Rollup at a particular Ethereum block. A separate SP1 *genesis* program authenticates the parent’s storage at that block. The child defines how to import the snapshot and which rules govern subsequent updates. The parent stays live and has no approval or veto over the fork.

```text
parent Rollup ---- snapshot block ------------------> parent updates
                         |
                  authenticated words
                         |
                         +--> child genesis --------> child updates
                              import rule             child proof rules
                              empty key registry
```

A child can adopt a new payload format, signature algorithm or proving system while preserving the original accounts. It can also change the account unit. These choices are independent of the proof that the snapshot came from the parent.

**Equal bytes can represent different amounts of energy.** Suppose a parent stores 100 counts of 1 Wh. The reference child clears the checkpoint and copies the four 56-bit counts unchanged. At 256 mWh per count, its getter would return 25,600 mWh. To preserve the parent’s 100,000 mWh as closely as possible without rounding up, a different child could import 390 counts (99,840 mWh). Its constructor or a verified migration program would define the conversion, rounding and overflow rules. A genesis proof over the original words alone cannot establish that the child preserved their meaning.

**Adoption is independent.** The reference child starts with no signing keys or reservations. Each M3ter NFT owner chooses whether to enroll a device and which key to authorize. Revoking the parent key separately stops new readings from advancing that meter there while the key remains unset. Applications choose which branch to recognize. Creating a child gives its operator no control over the parent, its keys or an application's fork choice. Later parent updates stay on the parent, although eligible signed readings can also be submitted to the child.

<details>
<summary>How the child authenticates its starting state</summary>

The genesis program checks an Ethereum account proof for the parent and reconstructs its storage trie. Matching the historical storage root establishes that the exported words are complete, including gaps. The proof binds the parent address, block hash, array length and hash of the indexed nonzero words. The reference prover obtains the account proof through `eth_getProof`. The reference guest reads a dynamic array rooted at storage slot 0. A different parent storage structure may require a different snapshot extractor and genesis program. No live parent getter is required.

The constructor checks the block hash with `BLOCKHASH` or, where available, the EIP-2935 history contract. The latter covers up to 8,191 ancestor blocks. After verifying the original parent words, the constructor clears the parent key checkpoints. The child starts with its own signing authority. All imported words must fit one deployment transaction within the gas and initcode limits. [Genesis program](https://github.com/M3tering/Prover/blob/bb2cab449e54448e7b0a1fb5b1a3a864d7f5c366/genesis/src/lib.rs) · [Fork constructor](https://github.com/M3tering/Rollup/blob/0164e50565cab943cd6a868da4c2cfd1b4ba5f65/src/ForkRollup.sol) · [EIP-1186](https://eips.ethereum.org/EIPS/eip-1186) · [EIP-2935](https://eips.ethereum.org/EIPS/eip-2935) · [EIP-3860](https://eips.ethereum.org/EIPS/eip-3860)

</details>

## Choosing a Rollup in an application

An application can pin a chain and Rollup address, follow a community’s ENS name or publish its choice under a name it controls. An immutable contract can follow a fork by resolving its chosen name whenever it reads state. Resolving once during deployment fixes the original address. Whoever controls the ENS record can redirect its followers. An onchain application needs resolution on its execution chain or a result the contract can authenticate. [ERC-137, ENS](https://eips.ethereum.org/EIPS/eip-137) · [ERC-3668, offchain lookups](https://eips.ethereum.org/EIPS/eip-3668)

Before adopting a child, check the parent, snapshot block, import rule, account units, getter semantics, verifier and who can change the accepted program. An immutable application following ENS still needs a compatible interface and accounting semantics at the resolved address. The reference contract allows its deployer to change the program key on Sepolia for testing. A genesis proof establishes where a child began. The child’s code determines what it can accept next.

### Settling across a fork

Keep an application checkpoint with the chain, Rollup address, block, meter ID and lifetime account through which payment has been made. Resolve the address once per settlement and verify continuity of the metering boundary before carrying that checkpoint across branches.

Suppose an agreement paid through 1,000 kWh on the parent. The child began at 980 kWh. Paying from the child’s starting value would pay for the same 20 kWh twice. Keep the paid checkpoint at 1,000 kWh. When the child reaches 1,015 kWh, the newly payable amount is 15 kWh. The application owns that settlement rule. The Rollup supplies the account.
