---
description: Per-meter transition relation, word-level concurrency and the public proof statement.
icon: terminal
cover: ../../.gitbook/assets/bafybeig7vgexhnre4doaqowyrhppq4mxrmy5h2kteaur73jakskhx7gcaq.png
coverY: 293.97326058923727
---

# Verified energy state

For meter `i` on Rollup `R`, the accounting state is `S_R(i) = (E, n)`, where `E` is a uint40 cumulative whole-Wh account and `n` is a uint24 nonce. The key registry `K_R(i)` supplies the currently enrolled Ed25519 public key. An ordinary update is atomic across its changed words.

## Transition relation

Let a batch accept `k` actions for meter `i`, with consecutive nonces `n+1 ... n+k` and authenticated increments `e_j` in mWh. Each increment is an unsigned integer. Each signature must verify under the nonzero key `K_R(i)`. The post-state satisfies

```text
n' = n + k                         n' < 2^24
E' = E + floor(sum(e_j) / 1000)    E' < 2^40
```

The division occurs **per meter, per commitment**. The discarded remainder ranges from 0 to 999 mWh. Two 600 mWh actions contribute 1 Wh together and 0 Wh in separate commitments. Replicas evaluating the same committed transitions agree exactly. Repartitioning the same action stream into different valid batches can change cumulative Wh. Exact historical mWh therefore requires retention of the signed inputs. [Accounting rules and test vectors](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/lib/src/accounting.rs)

## Storage layout and update encoding

```text
word[s]      MSB                                           LSB
             +-----------+-----------+-----------+-----------+
             | lane 3    | lane 2    | lane 1    | lane 0    |
             +-----------+-----------+-----------+-----------+
meter ID       4s + 3      4s + 2      4s + 1      4s

one lane     bit 63            bit 40 39                     0
             +-----------------------+-----------------------+
             | nonce (24 bits)       | account Wh (40 bits)  |
             +-----------------------+-----------------------+
```

The logical word index is `s = floor(i / 4)`. Lane `i mod 4` starts at bit `64 * (i mod 4)`. Its integer value is `(n << 40) | E`. Each update record is `BE32(s) || BE256(newWord)`. Records are strictly increasing by index. The event `StateCommitted(updates)` carries these same absolute replacement words, allowing an indexer to apply sparse updates in chain order. The Rollup exposes individual accounts and nonces directly to other contracts.

## Ordinary proof statement

Let `H` denote Keccak-256 and `||` byte concatenation. For each changed word, form four 32-byte entries in lane order 0 through 3. Use the registered key for each changed lane and 32 zero bytes for each unchanged lane. Then compute

```text
keysHash_s = H(entry_0 || entry_1 || entry_2 || entry_3)
record_s   = BE32(s) || BE256(oldWord) || BE256(newWord) || keysHash_s
statement  = H(BE256(chainId) || address20(R) || concat_sorted(record_s))
```

The guest proves the accounting relation. The Rollup reconstructs the statement from calldata, its current words and its current keys. This binds the private witness to the exact state the transaction consumes without historical storage proofs on ordinary updates. A change to a consumed word invalidates an outstanding proof even if another meter in the word caused the change. Disjoint word sets can advance independently, subject to the enrolled keys and verifier remaining applicable. [Transition program](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/lib/src/transition.rs) · [Rollup verifier boundary](https://github.com/M3tering/Rollup/blob/21556031c4517b18b774e93d2f8c880b7ab1a0e9/src/Rollup.sol)

## SP1 execution and Groth16 verification

The offchain host assembles candidate actions, old words and keys into a witness. Inside SP1, the **transition guest** checks the signatures, advances consecutive nonces, enforces the integer bounds and emits the 32-byte statement digest as its public output. The host can preflight these computations, but only checks enforced inside the proved guest or by the Rollup constrain an accepted commitment. [Transition guest entry point](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/program/src/main.rs)

Two keys serve different purposes. The M3ter’s Ed25519 public key authenticates a device action. The SP1 **program verification key** identifies the guest whose execution the Rollup accepts. The Ethereum verifier checks the Groth16-wrapped proof against that program key and the public values reconstructed by the Rollup. Changing a host scheduler leaves the proved rule set intact. A guest build that produces a different program key needs a Rollup that explicitly accepts it. A prover can outsource proof generation. Acceptance still depends on the designated program, the verifier and the soundness assumptions of the proof system, including the Groth16 circuit’s trusted setup. [SP1 proving path](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/host/src/main.rs) · [Groth, *On the Size of Pairing-Based Non-interactive Arguments*](https://eprint.iacr.org/2016/260)

```text
Offchain                                      Ethereum
signed actions + witness                      updates + live words and keys
          |                                               |
          v                                               v
SP1 transition program                          reconstruct public values
          |                                               |
          v                                               v
   Groth16 proof -----------------------------> verifier <--- program key
                                                    |
                                                    v
                                            accept or revert
```

Groth16 is a pairing-based zk-SNARK. Ethereum supplies the BN254 (alt_bn128) group operations and pairing check used by the verifier. EIP-196 specifies G1 addition and scalar multiplication. EIP-197 specifies the pairing-product check. Ed25519 signature verification runs inside the proved computation. The onchain verifier checks a succinct proof covering all accepted signatures in the batch. State updates and their affected slots remain public, and disclosure of witness data to a proving service depends on the chosen proving arrangement. [EIP-196](https://eips.ethereum.org/EIPS/eip-196) · [EIP-197](https://eips.ethereum.org/EIPS/eip-197) · [SP1 Ethereum verifiers](https://github.com/succinctlabs/sp1-contracts)
