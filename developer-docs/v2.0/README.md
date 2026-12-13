---
description: Read verified meter accounts on Ethereum Sepolia and follow a signed reading to settlement.
icon: code-merge
cover: ../../.gitbook/assets/monzov2-OG.png
coverY: -67.4265339626058
---

# V2.0 (Current)

A meter signs the energy measured since its previous reading. A prover checks consecutive readings and submits a proof to an Ethereum contract called the Rollup. Once Ethereum accepts the update, another contract on the same chain can read the meter’s cumulative watt-hours and its last accepted nonce. A billing application supplies its own tariff, payer and settlement rules.

## Read a meter on Sepolia

The documented deployment is on **Ethereum Sepolia, chain ID 11155111**. Pin both the chain ID and the Rollup address in your application. Two Rollups on the same chain can have different histories and registered keys. A contract on another chain needs a separately authenticated way to obtain this state.

| Sepolia contract | Address |
| --- | --- |
| Rollup and meter-key registry | `0x9a9ED9b9A9BEC10d1B5E41b1873E78d19501D5Fa` |
| M3ter ERC-721, used to check token ownership | `0x2c0008b6ea87802fc729A8f34B534F9D90d7Ac53` |
| SP1 proof verifier gateway | `0x397A5f7f3dBd538f23DE225B51f532c34448dA9B` |

With Foundry and a Sepolia RPC, read meter 7 with two unsigned calls. To compare several readings at the same instant, pass the same block number to each call via `--block`.

```sh
ROLLUP=0x9a9ED9b9A9BEC10d1B5E41b1873E78d19501D5Fa
cast call "$ROLLUP" 'account(uint64)(uint40)' 7 --rpc-url "$RPC_URL"
cast call "$ROLLUP" 'nonce(uint64)(uint24)' 7 --rpc-url "$RPC_URL"
```

The first result is whole Wh. The second is the last action included for that meter. For an unused meter both are zero. On Sepolia the deploying wallet can change the ordinary transition program’s verification key via `setProgramVKey`. This is a testnet trust assumption. [Deployment record](https://github.com/M3tering/Rollup/blob/ac57e17cddc86ccc70a3246bcdcd63db6c49a733/deployments/sepolia.json) · [Verified contract](https://sepolia.etherscan.io/address/0x9a9ED9b9A9BEC10d1B5E41b1873E78d19501D5Fa#code)

## Follow a reading

1. **Register the meter.** The current NFT owner registers the device’s Ed25519 public key on the chosen Rollup. [M3ter identity and keys](../m3ters.md)
2. **Publish an action.** The signed message contains a nonce and an energy increment in milliwatt-hours. Console can send it directly to a prover and over configured gossip networks. [Wire format and example](data-payload-format.md)
3. **Prove and commit.** A prover collects readings, validates them and proves the resulting changes. The Rollup writes the changed words to its own storage. [Accounting, proof and contract reads](state-evaluation-rollup.md)
4. **Operate or fork.** Operators choose their intake paths and proving schedule. A node can also deploy a child from proven historical state and adopt its address. [Running a prover](running-a-prover.md) · [Forks and adoption](forks.md)
