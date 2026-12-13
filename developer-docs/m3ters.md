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

V1 associated the device public key with its M3ter identity and used registration events in SmartWeave evaluation. In v2 the current NFT owner enrolls the full 32-byte Ed25519 public key in each selected Rollup. The registry supports lookup by ID and reverse lookup by registered key. A nonzero key can authorize one ID at a time within a Rollup. The device retains the private signing key. [V1 registration](v1.0/state-evaluation-smartweave.md) · [V2 action domain](v2.0/data-payload-format.md)

Rotating or revoking a key preserves the stored Wh and nonce. A transfer of the NFT transfers enrollment authority while leaving the registered key intact until changed. Fork genesis copies accounts and nonces and initializes an empty registry. The owner chooses whether to authorize the same device on the child. [Fork enrollment](v2.0/state-evaluation-rollup.md#forks-and-fork-choice)

## Physical and contractual attribution

The token identifies the boundary to which an application attributes measurements. Physical installation, calibration, ownership of equipment, and entitlement to energy or revenue require their own evidence or agreement. A power purchase agreement may direct revenue to an NFT owner or to a separate beneficiary. That attribution belongs to the consuming agreement. [Application settlement](v2.0/state-evaluation-rollup.md#choosing-a-rollup-in-an-application)
