---
description: How signed energy increments become contract-readable accounts and nonces.
icon: terminal
cover: ../../.gitbook/assets/bafybeig7vgexhnre4doaqowyrhppq4mxrmy5h2kteaur73jakskhx7gcaq.png
coverY: 293.97326058923727
---

# State Evaluation (Rollup)

## From readings to watt-hours

For each meter, the SP1 guest starts with the stored account and nonce. It counts consecutive, correctly signed actions under the registered key. If the stored nonce is 9 and the queue holds 10 and 12, action 10 can advance the state. Action 12 waits for 11. Other meters can continue.

For one meter in one commit, the new account is `oldWh + floor(sum(accepted_mWh) / 1000)`. The new nonce is the last accepted nonce. For example, two 600 mWh readings in the **same commit** add 1 Wh and advance the nonce twice. In **separate commits** they each add 0 Wh. Fractional Wh are discarded at each commit. The guest enforces the account and nonce bounds before packing the result. [Accounting implementation and tests](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/lib/src/accounting.rs)

The proof establishes that the accepted readings were signed under the registered key and counted according to these rules. Meter calibration, physical installation and the relationship between the device and the measured circuit remain properties of the installation.

## Read native contract storage

Most applications need only `account(uint64 id) → uint40` and `nonce(uint64 id) → uint24`. Both are view calls. One storage word holds four meters. To decode it yourself, compute the slot as `id / 4` using integer division and the lane as `id % 4`. Lane zero occupies the least significant 64 bits. Within a lane the low 40 bits hold cumulative Wh and the high 24 bits hold the nonce.

```solidity
interface IMeterWords {
    function wordCount() external view returns (uint256);
    function words(uint256 slot) external view returns (uint256);
}

function readMeter(IMeterWords rollup, uint64 id) view
    returns (uint40 wh, uint24 lastNonce)
{
    uint256 slot = id / 4;
    if (slot >= rollup.wordCount()) return (0, 0);
    uint64 lane = uint64(rollup.words(slot) >> (64 * uint256(id % 4)));
    return (uint40(lane), uint24(lane >> 40));
}
```

For example, IDs 32–35 share slot 8. ID 33 uses bits 64–127. The generated `words(slot)` getter reverts outside the array. Inside its logical length an unwritten slot reads as zero. `wordCount()` returns the array length, including gaps. Each meter can hold up to 1,099,511,627,775 Wh and nonce 16,777,215.

## What a commitment verifies

`commitState(bytes updates, bytes proof)` takes one **36-byte record per changed slot**, ordered by strictly increasing slot number. Each record is a 4-byte big-endian uint32 slot followed by the full 32-byte big-endian replacement word. A record for slot 8 begins with `00000008`. Unchanged lanes in that word retain their previous values.

The ordinary proof’s public value is one 32-byte Keccak-256 digest. The chain ID occupies 32 bytes and the destination Rollup address occupies 20. Each record then contributes 100 bytes to the hashed transcript, in this order:

```text
chainId || rollupAddress ||
    (slot[4] || oldWord[32] || newWord[32] || usedKeysHash[32]) ...
```

For each slot, `usedKeysHash` hashes four 32-byte entries in lane order. A changed lane contributes its registered key and an unchanged lane contributes 32 zero bytes. The contract obtains the old words and keys from its own storage. The guest checks the meter signatures and accounting. Changing a used key or the starting word invalidates a proof prepared against the earlier values. Batches that touch disjoint slots can remain valid independently. Ordinary updates need no historical block header or trie witness. [Guest transition](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/lib/src/transition.rs) · [Rollup implementation](https://github.com/M3tering/Rollup/blob/ac57e17cddc86ccc70a3246bcdcd63db6c49a733/src/Rollup.sol)

## Index state changes

A successful call emits `StateCommitted(bytes updates)` containing the exact records from calldata. An indexer splits the bytes every 36 bytes and overwrites each indicated word. Follow logs from the chosen contract in chain order and account for reorganizations. Failed verification reverts the entire transaction, including provisional storage writes. Applications can read current state immediately after a successful transaction; consumers that require finality should read at a finalized block.

The event supplies aggregate meter state. It contains no individual signatures, per-reading timestamps or counterparty information. Retain the signed actions separately if an application needs that history. [Contract interface](https://github.com/M3tering/Rollup/blob/ac57e17cddc86ccc70a3246bcdcd63db6c49a733/src/interfaces/IRollup.sol)
