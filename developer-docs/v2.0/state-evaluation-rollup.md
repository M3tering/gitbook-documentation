---
description: How independent participants establish a shared energy account on Ethereum and choose which Rollup to follow.
icon: terminal
cover: ../../.gitbook/assets/bafybeig7vgexhnre4doaqowyrhppq4mxrmy5h2kteaur73jakskhx7gcaq.png
coverY: 293.97326058923727
---

# Rollup state

**What is the highest authenticated account accepted for this M3ter?** A Rollup gives independent applications a common answer on Ethereum. Each application can apply its own agreement to that value and participate in keeping it current.

A fresh account starts at zero. Each update keeps the greater of the existing account and the eligible claim for that meter. The contract returns the settled value in milliwatt-hours through `account(id)`. Subtracting two values on the same branch gives the settled increase. Applications should read finalized state before making irreversible decisions.

## Two ways to advance an account

The [M3ter owner](../m3ters.md) controls signing authority. Anyone holding valid [signed evidence](data-payload-format.md#what-the-device-signs) can pay to submit it. A device does not need an Ethereum wallet, a relationship with a particular prover or permission from an operator to have a reading included.

* **Direct submission.** Ethereum verifies one Ed25519 signature against the currently active key. A direct submission must strictly advance the settled account. An application can take this path whenever it has the evidence, including when a prover omits it.
* **Batch submission.** A prover selects one authenticated total per participating meter and proves the claims together. Many meters share the cost of verification. Anyone can operate a prover, choose which eligible readings to include and submit the proof.

```text
signed accounts --> SP1 execution --> Groth16 proof -----+
                                                         |
signed account ---> direct Ed25519 verification ----------+
                                                         v
                                          keep the higher total
                                              for each meter
                                                         |
                                                         v
                                             state and events
```

A prover can delay a reading or choose a smaller valid total. Other participants can submit stronger evidence independently. A proof establishes the validity of the claims it covers. It makes no claim that the prover saw every reading or chose the highest one in existence.

## SP1 execution and Groth16 verification

The batch rules run inside the [SP1 zero-knowledge virtual machine](https://github.com/succinctlabs/sp1). A program called the *guest* checks the evidence. SP1 proves execution of that program, so the metering rules can be expressed in ordinary software without designing a custom arithmetic circuit for each rule. A [Groth16](https://eprint.iacr.org/2016/260) proof lets Ethereum verify the result succinctly.

Two keys serve different purposes. A meter’s public key authenticates a reading. The program verification key identifies the computation a particular Rollup accepts. Independent provers can choose their own networking, archives and selection policies. To submit to the same Rollup they must produce proofs accepted by its verifier for the same program and public statement.

### Establishing who could sign

A prover chooses a recent Ethereum block as the **anchor**. The block fixes the signing authority used to evaluate a batch. It says nothing about when the device measured the energy.

The prover obtains [Ethereum account and storage proofs](https://eips.ethereum.org/EIPS/eip-1186) for the enrolled keys. The guest verifies the Rollup account against the state root in the block header, then verifies each signing key against the Rollup’s storage root. It checks each signature and derives the settled claim from the signed total.

```text
Ethereum header --> state root --> Rollup storage root --> meter keys
        |                                                      |
        |                          signed accounts ------------+
        |                                                      v
        +--> anchor hash                            authenticated claims
                  |                                            |
                  +------------ public digest <----------------+
```

Ethereum independently resolves the anchor hash. The `BLOCKHASH` opcode covers the preceding 256 blocks. Where available, [EIP-2935](https://eips.ethereum.org/EIPS/eip-2935) extends access to 8,191 ancestor blocks. The Rollup reconstructs the digest from the chain ID, its own address, that hash and the ordered claims. An unavailable anchor or failed proof reverts the entire submission. The batch can leave the header, key proofs and individual signatures offchain.

## Concurrent updates

The anchor fixes signing authority while the accounts remain free to advance. Ethereum compares each claim with the account present **when the transaction executes**. Independent provers can work at the same time without agreeing on a global order or reserving accounts.

Suppose a direct submission advances M3ter 33 while a batch is being proved. These four meters share one storage word. The table uses counts of 256 mWh, so 250 counts represent 64,000 mWh.

| M3ter ID | Stored at execution | Batch claim | Stored after merge |
| --- | ---: | ---: | ---: |
| 32 | 100 | 120 | 120 |
| 33 | 250 | 230 | 250 |
| 34 | 300 | Omitted | 300 |
| 35 | 400 | 450 | 450 |

The proof advances meters 32 and 35. The higher account for 33 survives, and 34 stays unchanged. For the same eligible claims, every ordering converges on the same result. A valid batch that is already covered can succeed without advancing any account.

**A change of signing authority affects eligibility.** Each word records the block of its latest key rotation or revocation. If M3ter 34 rotates after the anchor, the Rollup skips the entire word, including its neighbors. Other eligible words still merge. This trade-off lets four meters share a single checkpoint. A prover can retry with a newer anchor and evidence valid under the keys at that block.

An anchor at the checkpoint height is valid because the header commits to state at the end of the block. First enrollment into an empty key entry leaves the checkpoint unchanged. Revocation preserves amounts previously settled. A successful receipt can include skipped words, so a publisher should check the finalized account before retiring evidence.

## What Ethereum writes

Four consecutive M3ter IDs share a 32-byte word. Each account occupies 56 bits. The upper 32 bits hold the key checkpoint. For each eligible claim the Rollup keeps the higher count independently, so a change to one account cannot carry into its neighbor.

```text
word 8      most significant                              least significant
            +------------+-----------+-----------+-----------+-----------+
            | checkpoint | meter 35  | meter 34  | meter 33  | meter 32  |
            +------------+-----------+-----------+-----------+-----------+
bytes              4           7           7           7           7
lane                           3           2           1           0
```

The device signs integer mWh. The Rollup stores the top 56 bits of the total, equivalent to dividing by 256 and rounding down. The getter restores the scale. Both direct and batch submission therefore produce the same settled value. A signed total of 1,250 mWh yields a raw count of 4 and a getter value of 1,024 mWh.

**For indexers**, a batch describes proposed claims. The `StateCommitted` event describes the resulting words. In the example above, a reader replacing state with the submitted claims would lose the higher account for 33 and the omitted account for 34. Use finalized events or read the accounts directly. Track key changes separately to observe checkpoints between commitments.

<details>
<summary>Interoperability rules for reading state and submitting evidence</summary>

**Reading.** For a single meter use `account(id)`. For bulk reads, use integer arithmetic and read related words at the same block. A slot at or above `wordCount()` represents zero and should be handled before calling the array getter.

```text
slot       = id / 4                         (integer division)
word       = words(slot)
checkpoint = word >> 224
count      = (word >> (56 * (id % 4))) & ((1 << 56) - 1)
accountMWh = count * 256
```

The largest signed value, 2⁶⁴ − 1 mWh, settles to 2⁶⁴ − 256 mWh. Keep enough precision for the full unsigned result.

**Direct evidence.** In `submitReading(id, message, r, s)`, the message is the nine signed bytes. The two 32-byte halves of the signature follow their original wire order. The ID selects the active key.

**Batch evidence.** In `commitState(anchor, updates, proof)`, the anchor is the block number and the updates are concatenated 32-byte records. Within each record a four-byte slot precedes four seven-byte claims. Zero marks an omitted lane. Slots increase strictly. Empty batches and records with four zero lanes are invalid. The slot range supports meter IDs 0 through 17,179,869,183.

The proof’s public value is a single Keccak-256 digest. The following field widths are in bytes. Integers are big-endian and fields are adjacent without extra padding. Lane zero holds the lowest ID in a group.

```text
record = slot[4] || lane3[7] || lane2[7] || lane1[7] || lane0[7]
digest = keccak256(chainId[32] || rollup[20] || anchorHash[32] || records)
```

**Encoding check.** With chain ID 1, a Rollup address of twenty `11` bytes in hexadecimal and the following anchor hash, these three records yield the digest below. Concatenate the three record lines as bytes. The first record claims 100 counts for ID 0 and 390 for ID 3.

```text
Anchor hash
252d74028f8aa3af540de2cdec0093f836f3abe06ccecccbfad699cc555c2d30

Records
0000000000000000000186000000000000000000000000000000000000000064
0000000100000000000000000000000000000000000000000000000000000006
000003e80000000000000000000000000000000000000000000000000000001b

Digest
0310f719e744da7039d0e8acdb13b171d74c0e10cf5f4f6af9184d887de31bdd
```

**Resulting state.** When a batch advances any account, `StateCommitted(bytes updates)` contains one 36-byte record per submitted slot, including any skipped words. Each record contains the four-byte slot and the complete 32-byte word after the merge. The checkpoint comes from Ethereum state. A successful direct update emits its full resulting word. A batch that advances no account emits no commitment event.

</details>

## Forks and fork choice

Anyone can propose new rules by deploying a child Rollup from a snapshot of a parent. The parent stays live. Forking requires no approval from its operator, and creating a child gives the proposer no power to move applications or signing keys to it.

```text
parent Rollup ---- snapshot block ------------------> parent updates
                         |
                  authenticated words
                         |
                         +--> child genesis --------> child updates
                              import rule             child proof rules
                              empty key registry
```

Three independent decisions shape a fork.

1. **The child defines its rules.** A genesis proof authenticates the parent’s words at a particular Ethereum block. The child defines how those words become its starting accounts and what evidence can advance them. It can choose a new signature scheme, payload or proving system. If it changes account units, readers need to verify how its import preserves energy, including any rounding.
2. **Meter owners choose where to participate.** A V2 child starts with empty key registrations and reservations. Each owner can enroll the same device, choose a new key or stay on the parent. Revoking a key on the parent separately stops that meter from advancing there while the key remains unset.
3. **Applications choose which accounts to recognize.** They can continue reading the parent, adopt the child or track both. After the snapshot, each branch advances independently. One signed reading may be eligible on both branches. Summing both accounts would count shared history twice.

<details>
<summary>How the child authenticates its starting state</summary>

A separate SP1 genesis program authenticates the parent account against the Ethereum state root and reconstructs its storage trie. Matching the historical storage root establishes completeness, including gaps. The V2 snapshot covers the account array rooted at storage slot zero. Its proof binds the parent address, block hash, array length and hash of the indexed nonzero words.

The child verifies the canonical block hash and the proof before adopting the snapshot. For a V2 import, it preserves the lower 224 account bits and clears the parent’s upper 32 checkpoint bits. The child has its own signing authority. The proof establishes the origin of the bytes. A reader must still evaluate the import rule and the rules governing future updates.

</details>

## Choosing a Rollup in an application

An application can pin a chain and Rollup address, follow a community’s [Ethereum Name Service (ENS)](https://eips.ethereum.org/EIPS/eip-137) name or maintain its own name. An immutable contract can follow a fork by resolving its chosen name whenever it reads state. Resolving the name once at deployment fixes the original address.

Whoever controls the name and its resolution can redirect applications that follow it. An application that manages its own name retains its own fork choice. An onchain reader needs resolution on its execution chain or a result it can authenticate, for example through a compatible [CCIP Read](https://eips.ethereum.org/EIPS/eip-3668) resolver and client.

Before adopting a child, check its ancestry, import rule, units, interface, verifier and who can change the accepted program. An application can also operate a prover and preserve its own evidence to reduce dependence on other participants for inclusion and availability.

### Settling across a fork

An agreement should remember the chain, Rollup address, block, meter identity and lifetime account through which it has paid. Resolve the address once per settlement. Verify that the new branch represents the same physical boundary and uses compatible units before carrying a paid balance forward.

Suppose an agreement paid through 1,000 kWh on the parent. The child began at 980 kWh. Paying from the child’s starting value would pay for the same 20 kWh twice. Keep the paid checkpoint at 1,000 kWh. When the child reaches 1,015 kWh, the newly payable amount is 15 kWh. The application owns that settlement rule. The Rollup supplies the account.
