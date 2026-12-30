---
description: Meter identity, enrollment authority and physical attribution across protocol versions.
icon: hexagon-vertical-nft
cover: ../.gitbook/assets/Screenshot 2023-12-18 at 05-48-17 1000x Podcast.png
coverY: 132.37112081584854
---

# M3ters

<figure><img src="../.gitbook/assets/twitter-avatar.png" alt=""><figcaption></figcaption></figure>

<div><figure><img src="../.gitbook/assets/png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/[0_0].png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/{0_0}.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/georg.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/kingslays.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/ichristwin.png" alt=""><figcaption></figcaption></figure></div>

A M3ter is an ERC-721 identity for a physical metering boundary. The NFT contract and token ID identify the meter on its chain. ERC-721 supplies the ownership query and transfer semantics. M3tering uses current ownership to authorize key registration. Device authorization, accounting state and application rights have separate lifecycles. [ERC-721](https://eips.ethereum.org/EIPS/eip-721)

## Identity and signing authority

In [v1](v1.0/state-evaluation-smartweave.md), SmartWeave evaluators used registration events to associate a public key with a M3ter. In v2, the current NFT owner enrolls the device’s 32-byte Ed25519 public key on each Rollup they choose. The device keeps its private key. The two lookups answer different questions.

| Lookup | Meaning on the chosen Rollup |
| --- | --- |
| [`m3terId(key)`](https://github.com/M3tering/Rollup/blob/7f8d017accf8391758db6537efadda959f27edd2/src/Rollup.sol#L149-L154) | Which M3ter first registered this key? The ID remains available after rotation or revocation. Unknown keys and the zero key revert. ID zero is valid. |
| `publicKey(id)` | Which key can sign for this M3ter now? Zero means there is no active key. |

The [signed payload](v2.0/data-payload-format.md#what-the-device-signs) carries the lifetime account and a format byte. The meter ID travels separately. To prevent the same signature from advancing two meters, the Rollup permanently reserves a key for the first ID that registered it on that deployment. Only that ID can reactivate it.

For example, after M3ter 33 rotates from key A to key B, both keys resolve to 33. Only B can authorize new readings. For a live reading, require a nonzero key equal to `publicKey(id)` and verify the signature against it. An indexer can use the reverse lookup to identify archived readings. To establish which key was active at a particular block, query `publicKey(id)` at that block or replay `KeyChanged` events in order. The signature itself carries no measurement timestamp.

Transferring the NFT changes who can enroll a key. The active key and lifetime account stay in place. Rotating the key or setting it to zero also preserves the account. A rotation or revocation also [checkpoints the shared word](v2.0/state-evaluation-rollup.md#concurrent-updates) so an older proof cannot override the change. A replacement device must continue from the same lifetime account to measure subsequent energy correctly.

A [fork](v2.0/state-evaluation-rollup.md#forks-and-fork-choice) defines how it imports the parent’s accounts. The reference child starts with an empty key registry and no reservations. Each owner decides whether to enroll a device on the child. Applications following several Rollups should check that the same key identifies the same metering boundary on each.

## Physical and contractual attribution

The token identifies the boundary to which an application attributes measurements. Physical installation, calibration, ownership of equipment, and entitlement to energy or revenue require their own evidence or agreement. A power purchase agreement may direct revenue to an NFT owner or to a separate beneficiary. That attribution belongs to the consuming agreement. [Application settlement](v2.0/state-evaluation-rollup.md#choosing-a-rollup-in-an-application)
