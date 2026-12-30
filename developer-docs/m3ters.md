---
description: Meter identity, enrollment authority and physical attribution across protocol versions.
icon: hexagon-vertical-nft
cover: ../.gitbook/assets/Screenshot 2023-12-18 at 05-48-17 1000x Podcast.png
coverY: 132.37112081584854
---

# M3ters

<figure><img src="../.gitbook/assets/twitter-avatar.png" alt=""><figcaption></figcaption></figure>

<div><figure><img src="../.gitbook/assets/png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/[0_0].png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/{0_0}.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/georg.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/kingslays.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/ichristwin.png" alt=""><figcaption></figcaption></figure></div>

A **M3ter** is the identity participants use to attribute energy measurements to a physical boundary. A household’s connection to the grid and the output of its solar inverter are two possible boundaries. An agreement needs to specify which one it measures.

The chain, [ERC-721](https://eips.ethereum.org/EIPS/eip-721) contract and token ID identify the M3ter. The device holds a private signing key. The NFT owner chooses which public key can speak for that identity on each Rollup. The parties to an agreement decide what rights follow from those measurements.

## Identity and signing authority

In [V1](v1.0/state-evaluation-smartweave.md), SmartWeave evaluators used registration events to associate a public key with a M3ter. In V2, each Rollup maintains its own registry. The NFT owner can enroll, rotate or revoke the device’s 32-byte Ed25519 public key. Transferring the NFT changes who can make that decision. The active key and lifetime account remain in place.

The [signed payload](v2.0/data-payload-format.md#what-the-device-signs) carries the lifetime account and a format byte. The meter ID travels separately. Each Rollup therefore reserves a signing key permanently for the first ID that enrolled it there. This prevents a second ID on that Rollup from claiming the same key’s evidence.

| Question | How a reader answers it |
| --- | --- |
| Which M3ter enrolled this key? | `m3terId(key)` returns its ID, including after rotation or revocation. Unknown keys and the zero key revert. ID zero is valid. |
| Which key has authority now? | `publicKey(id)` returns the active signer. Zero means the M3ter has no active key. |
| Which key held authority at a past block? | Read `publicKey(id)` at that block or reconstruct the registry from ordered `KeyChanged` events. |

After M3ter 33 rotates from key A to key B, both keys resolve to 33. Only B can authorize new readings. The rotation also [checkpoints the shared word](v2.0/state-evaluation-rollup.md#concurrent-updates) so a proof using the previous authority cannot advance it. The time at which a reading was signed cannot be inferred from its signature.

A [fork](v2.0/state-evaluation-rollup.md#forks-and-fork-choice) gives each owner a fresh choice of signing authority. The V2 child begins with empty key registrations and reservations. An archive should identify the branch whose registry it used to attribute a reading.

## Equipment replacement

Replacing a device raises a question for the participants. Does the agreement follow the same metering boundary over time, or does the new equipment begin a separate account?

* **Continue the same ID.** The owner enrolls the replacement key. Rotation preserves the settled total. The new device needs a trustworthy starting value that includes the energy already accounted for. A device starting at zero would have to pass the entire settled total before its readings could advance the account.
* **Use a new ID.** The replacement starts a separate account. An application can settle the old one and start a new billing period. Another application can treat both as part of one installation’s history if it can establish where one measurement period ends and the next begins.

An installation can support both uses. A prepaid service may care only about energy since the last payment. A generation certificate issuer may require evidence linking both devices, the installation and the handover. The protocol provides signed accounts. Each agreement decides what evidence establishes continuity and how to avoid counting the same energy twice.

## Physical and contractual attribution

A device signature authenticates the reported value. Installation, calibration and the assignment of that device to a physical boundary require independent evidence. Ownership of the equipment and entitlement to its revenue also depend on the agreement. A power purchase agreement can direct payment to the NFT owner or to a separately designated beneficiary. [Using accounts in an application](v2.0/state-evaluation-rollup.md#choosing-a-rollup-in-an-application)
