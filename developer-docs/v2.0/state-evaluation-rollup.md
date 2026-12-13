---
description: What a proof establishes and what a contract can read after settlement.
icon: terminal
cover: ../../.gitbook/assets/bafybeig7vgexhnre4doaqowyrhppq4mxrmy5h2kteaur73jakskhx7gcaq.png
coverY: 293.97326058923727
---

# Verified energy state

For every meter the Rollup answers two questions. How many whole watt-hours have been counted? Through which nonce? These two values let independent parties refer to the same point in a meter’s history.

## The accounting rule

A prover begins with the meter’s existing account and last accepted nonce. It verifies the signature on each new action against the registered key and counts consecutive nonces. For each meter in each commitment, it sums the energy increments in mWh, divides by 1,000, discards the fractional Wh and adds the whole Wh to the old account. The last accepted action becomes the new nonce. Neither field may overflow.

For example, two consecutive readings of 600 mWh in the same commitment add 1 Wh. In separate commitments they add 0 Wh each. The nonce advances twice in either case. **Batch boundaries can therefore affect the recorded Wh.** An application that needs the original mWh readings for an audit must arrange to retain them. [Signed actions](data-payload-format.md) · [Archives](archives.md)

## From a proof to public state

The proof binds the chain and Rollup, the changed storage slots, their old and new values, and the registered keys used for the changed meters. The Rollup supplies the old values and keys from its own state. If another commitment changes a starting word or an owner rotates a key used in the proof, a proof for the old inputs cannot advance that state. All changes in an accepted batch take effect together.

The accounts live in Ethereum contract storage. Four meters share each 32-byte word. Each meter has a 40-bit account in Wh and a 24-bit nonce. A commitment carries only the changed words, with their slot numbers and full replacement values. The Rollup emits the same updates for indexers. Applications can read a single meter’s account and nonce directly without retrieving the individual signed actions.

A verified total establishes that the enrolled key signed the increments counted under these rules. Meter placement, calibration and any commercial agreement are separate sources of evidence. A proof also leaves open whether every outstanding action has reached a prover. A quiet account may mean a quiet meter, a delivery problem or an outstanding nonce gap. [Delivery and independent provers](running-a-prover.md)
