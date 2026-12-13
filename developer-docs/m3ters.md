---
description: How a physical meter gets a persistent identity and a voice on each Rollup.
icon: hexagon-vertical-nft
cover: ../.gitbook/assets/Screenshot 2023-12-18 at 05-48-17 1000x Podcast.png
coverY: 132.37112081584854
---

# M3ters

<figure><img src="../.gitbook/assets/twitter-avatar.png" alt=""><figcaption></figcaption></figure>

<div><figure><img src="../.gitbook/assets/png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/[0_0].png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/{0_0}.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/georg.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/kingslays.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/ichristwin.png" alt=""><figcaption></figcaption></figure></div>

A M3ter is the persistent onchain identity of a smart meter in the M3tering Protocol. It is the protocol object through which a particular physical interface becomes identifiable, ownable, addressable, and usable by smart contracts.

### &#x20;ERC-721 Non-Fungible Tokens&#x20;

Every meter participating in the protocol must be distinguishable from every other meter. Its measurements contribute to a particular energy account, its cryptographic key must be discoverable, and applications need a durable identifier through which to reference it.

An ERC-721 non-fungible token (NFT)  provides these properties in a standard form.

{% hint style="info" %}
NFTs are unique digital assets that cannot be exchanged on a one-to-one basis unlike fungible tokens. Instead, each NFT has a distinct and indivisible identity, making it unique and valuable in its own right. Learn more [here](https://www.investopedia.com/non-fungible-tokens-nft-5115211)
{% endhint %}

Unlike a fungible token, each NFT has a unique `tokenId`. That identity can persist even when the physical asset changes operator, joins a different application, rotates its signing key, or accumulates a longer operating history. In the protocol, non-fungibility reflects a physical reality. Two devices of the same model are not interchangeable in protocol state because each measures a different system boundary and signs with a different key.

The M3ter NFT therefore provides:

* **unique identity** — one stable token ID for one registered meter identity;
* **key discovery** — a token ID that identifies the device’s key on the selected Rollup;
* **ownership and administration** — a standard account with authority over defined identity operations;
* **contract composability** — a reference that application contracts can use in agreements and accounting;
* **provenance** — an onchain history of minting, ownership transfers, and key updates; and
* **extensibility** — a link to descriptive metadata and independently issued attestations.

### Ownership and the v2 key registry

The NFT identifies the meter across applications and forks. Its current owner chooses which public key may speak for it on each Rollup. The device holds the private signing key. Any participant can read the full registered public key onchain, look up the meter associated with it and independently check an action before relaying or proving it.

A nonzero key can belong to one meter at a time on a Rollup. Rotating it replaces the previous registration. Revoking it stops new readings from advancing that meter on that branch. Both operations preserve the energy already counted and the last accepted nonce. Transferring the NFT gives the new owner authority over future registration while the existing key remains in effect until changed.

When a Rollup forks, accounts and nonces carry over at the fork checkpoint. Each NFT owner decides whether to enroll the device on the child. That choice can be made without replacing the device or changing its signed message. [Signed meter actions](v2.0/data-payload-format.md) · [Forks and fork choice](v2.0/forks.md)

### What does a M3ter NFT represent?

Token ownership and physical ownership may coincide, but they are not automatically the same legal fact. Holding a token proves control of the ERC-721 identity under the contract's rules. Whether it also conveys title to hardware, revenue rights, operating authority, a lease, or another legal interest depends on the agreement and law surrounding a particular deployment.

Applications may deliberately attach such rights to the NFT. For example, a project contract could direct revenue associated with a meter to the current token owner, or require the owner to authorize a key rotation. But those effects arise from the application contract and its real-world agreement; they should not be assumed merely from ERC-721 ownership.

The common element is not the type of equipment. It is that the meter observes energy crossing a defined boundary and can authenticate its reports.

In one sentence

> **A M3ter NFT is the persistent onchain identity for a physical metering endpoint, linking its ownership, descriptive context, verified energy state, and application agreements through one stable token ID.**

The NFT makes the meter addressable. The device signature makes its reports authentic. Together, these functions allow a physical energy resource to participate as a first-class actor in the energy internet.

{% content-ref url="v2.0/" %}
[v2.0](v2.0/)
{% endcontent-ref %}
