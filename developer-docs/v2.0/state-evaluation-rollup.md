---
description: How Ethereum verifies lifetime accounts, merges concurrent claims and lets applications choose a fork.
icon: terminal
cover: ../../.gitbook/assets/bafybeig7vgexhnre4doaqowyrhppq4mxrmy5h2kteaur73jakskhx7gcaq.png
coverY: 293.97326058923727
---

# Rollup state

On a chosen Rollup, `account(id)` returns a meter’s **lifetime account** in milliwatt-hours (mWh). A fresh account starts at zero. Each accepted update keeps the greater of the stored account and the authenticated claim for that meter. No conversion or rounding occurs between the signed value and Ethereum storage.

## Two ways to advance an account

Anyone with a [signed payload](data-payload-format.md#what-the-device-signs) can pay to submit it. The M3ter NFT owner controls which key can sign for the meter. Relaying that evidence requires no special role.

* **Direct submission.** A relayer calls `submitReading(id, message, r, s)`. The Rollup checks the nine-byte message and verifies the Ed25519 signature on Ethereum using the active key. The two 32-byte signature halves follow their original wire order. The call reverts unless the account strictly increases. This path remains available when no batch prover includes a reading.
* **Batch submission.** An independent prover selects one authenticated claim per meter and submits a proof with the packed claims through `commitState(updates, proof)`. Many meters share the cost of Ethereum proof verification. A prover can choose any subset of meters that fits its proving resources and the transaction gas limit.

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

The guest checks the signed format, nonzero accounts, meter ID bounds, strict ordering and Ed25519 signatures. A prover normally chooses the highest valid account it has seen for each meter. The proof establishes that the selected claims are authentic. It cannot establish that the prover saw every reading or chose the highest one in existence. A higher reading remains independently usable.

Two kinds of keys serve different purposes. The meter’s public key authenticates a reading. The **program verification key** selects the guest whose execution the Rollup accepts. The Rollup reconstructs a digest from the chain ID, its own address, the ordered claims and the current keys for every claimed meter. It verifies the Groth16-wrapped SP1 proof against that digest and the program key. Verification failure reverts the entire transaction. Groth16 verification uses Ethereum’s BN254 precompiles and relies on a trusted setup. [Guest](https://github.com/M3tering/Prover/blob/4f7cea0505ca257b15973f094a2cafeab01a8920/program/src/main.rs) · [Groth16](https://eprint.iacr.org/2016/260) · [EIP-196](https://eips.ethereum.org/EIPS/eip-196) · [EIP-197](https://eips.ethereum.org/EIPS/eip-197)

## Concurrent updates

The proof is independent of the accounts already in storage. A prover reads them to avoid unnecessary work and estimate gas. Ethereum compares the claims with the accounts present **when the transaction executes**. Ordinary batches need no historical block anchor or Ethereum storage proofs.

Suppose a direct submission advances meter 33 while a batch is being proved. All four meters below share one storage word. Values are in mWh.

| Meter ID | Stored at execution | Batch claim | Stored after merge |
| --- | ---: | ---: | ---: |
| 32 | 100 | 120 | 120 |
| 33 | 250 | 230 | 250 |
| 34 | 300 | Omitted | 300 |
| 35 | 400 | 450 | 450 |

The proof still advances meters 32 and 35. With unchanged signing keys, overlapping valid claims converge to the same account values in either order. If every claim is already covered, a valid batch succeeds without a storage update or event.

A change to a **claimed key** affects proof validity even if the corresponding account has already advanced. A proof made under the old key fails while the active key differs. Rotating an omitted meter’s key has no effect on that proof.

## What Ethereum writes

Four consecutive meter IDs share a 32-byte word. Each lifetime account occupies an unsigned 64-bit lane. The maximum is 18,446,744,073,709,551,615 mWh. An erroneously signed high account can prevent smaller readings from advancing state, even after key rotation.

```text
word 8       most significant                       least significant
             +------------+------------+------------+------------+
             | meter 35   | meter 34   | meter 33   | meter 32   |
             +------------+------------+------------+------------+
lane               3            2            1            0
```

For direct reads, use `account(id)`. For bulk reads, the slot is the integer quotient of `id / 4`. Shift `words(slot)` right by `64 * (id % 4)` bits and take the low 64 bits. A slot at or above the array length represents zero. Check `wordCount()` before calling the array getter. Offchain readers comparing several accounts should read at the same Ethereum block.

**Indexers should use the event.** Batch calldata contains claims, with zero for omitted meters. When any account advances, `StateCommitted(bytes updates)` contains the complete resulting words for all submitted slots. In the example, the event includes 250 and 300 for meters 33 and 34. Applying the calldata as a replacement would corrupt both accounts. A successful direct update also emits its full resulting word. [Rollup contract](https://github.com/M3tering/Rollup/blob/db1a07f7ff811a334cabdd645da9e9a24b65d753/src/Rollup.sol)

<details>
<summary>Exact batch encoding for implementers</summary>

Each 36-byte record contains a four-byte slot followed by a 32-byte claim word. Slots are strictly increasing. Empty batches and all-zero claim words are invalid. The uint32 slot range accommodates meter IDs from 0 through 17,179,869,183.

The proof’s public value is one Keccak-256 digest. The following field widths are in bytes. Integers are big-endian and adjacent fields have no extra padding.

```text
keysHash = keccak256(key0[32] || key1[32] || key2[32] || key3[32])
record   = slot[4] || claims[32] || keysHash[32]
digest   = keccak256(chainId[32] || rollup[20] || record0 || ... || recordN)
```

The key list begins with lane zero, the least significant account in the claim word. Include the active key for every nonzero claim and 32 zero bytes for every omitted lane. The Rollup computes these key hashes locally. Only the slot and claim word travel in the updates parameter. [Statement encoding](https://github.com/M3tering/Prover/blob/4f7cea0505ca257b15973f094a2cafeab01a8920/lib/src/transition.rs) · [Encoding fixture](https://github.com/M3tering/Prover/blob/4f7cea0505ca257b15973f094a2cafeab01a8920/fixtures/encoding.json)

</details>

## Forks and fork choice

Anyone can deploy a child Rollup from a compatible parent’s lifetime accounts at a particular Ethereum block. A separate SP1 *genesis* program proves the snapshot is complete. The child verifies this proof and installs the accounts in its constructor. The parent stays live. No protocol role can require other participants to adopt the child.

```text
parent Rollup ---- snapshot block ------------------> parent updates
                         |
                         +--> child genesis --------> child updates
                              same lifetime accounts
                              empty key registry
```

Each NFT owner chooses whether to enroll a device on the child. An owner may reuse its signing key or enroll a new one. Revoking the parent key separately stops new readings from advancing that meter there while the key remains unset. A fork copies one checkpoint. Later parent updates stay on the parent, although eligible signed readings can also be submitted to the child.

A compatible parent must use the same account representation. Earlier words that combined whole watt-hours and a nonce cannot be interpreted as four lifetime accounts in mWh. A format marker alone cannot establish that a parent implements the expected rules.

<details>
<summary>How the child authenticates its starting state</summary>

The genesis program checks an Ethereum account proof for the parent and reconstructs its storage trie. Matching the historical storage root establishes that the exported words are complete, including gaps. The proof binds the parent address, block hash, array length and hash of the indexed nonzero words. The reference prover obtains the account proof through `eth_getProof`.

The constructor checks the block hash with `BLOCKHASH` or, where available, the EIP-2935 history contract. The latter covers up to 8,191 ancestor blocks. All imported words must fit in one deployment transaction, including its gas and initcode limits. [Genesis program](https://github.com/M3tering/Prover/blob/4f7cea0505ca257b15973f094a2cafeab01a8920/genesis/src/lib.rs) · [Fork constructor](https://github.com/M3tering/Rollup/blob/db1a07f7ff811a334cabdd645da9e9a24b65d753/src/ForkRollup.sol) · [EIP-1186](https://eips.ethereum.org/EIPS/eip-1186) · [EIP-2935](https://eips.ethereum.org/EIPS/eip-2935) · [EIP-3860](https://eips.ethereum.org/EIPS/eip-3860)

</details>

## Choosing a Rollup in an application

An application can pin a chain and Rollup address, follow a community’s ENS name or publish its choice under a name it controls. An immutable contract can follow a fork by resolving its chosen name whenever it reads state. Resolving once during deployment fixes the original address. Whoever controls the ENS record can redirect its followers. An onchain application needs resolution on its execution chain or a result the contract can authenticate. [ERC-137, ENS](https://eips.ethereum.org/EIPS/eip-137) · [ERC-3668, offchain lookups](https://eips.ethereum.org/EIPS/eip-3668)

Before adopting a child, check the parent, snapshot block, code, verifier and who can change the accepted program. The reference contract allows its deployer to change the program key on Sepolia for testing. A genesis proof establishes where a child began. The child’s code determines what it can accept next.

### Settling across a fork

Keep an application checkpoint with the chain, Rollup address, block, meter ID and lifetime account through which payment has been made. Resolve the address once per settlement and verify continuity of the metering boundary before carrying that checkpoint across branches.

Suppose an agreement paid through 1,000 kWh on the parent. The child began at 980 kWh. Paying from the child’s starting value would pay for the same 20 kWh twice. Keep the paid checkpoint at 1,000 kWh. When the child reaches 1,015 kWh, the newly payable amount is 15 kWh. The application owns that settlement rule. The Rollup supplies the account.
