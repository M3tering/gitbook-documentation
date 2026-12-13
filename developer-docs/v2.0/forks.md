---
description: How a child inherits a verified history and how each participant chooses whether to follow it.
---

# Forks and fork choice

Two communities can agree on all the energy recorded up to a particular Ethereum block and disagree about the rules they want to use tomorrow. A fork lets each continue from that shared history. **Anyone may deploy a child Rollup.** The protocol gives no account a special role to authorize a fork, seal the parent or declare a successor for everyone.

## What the child inherits

A fresh Rollup begins at zero. A v2 fork instead identifies a parent Rollup and a historical block on the same chain. At deployment, the child verifies a genesis proof binding that parent, the canonical block hash and the complete snapshot of meter accounts and nonces. This prevents a fork publisher from silently omitting a meter or editing its starting balance while claiming the same checkpoint. All imported accounts must fit in the child’s deployment transaction for this form of atomic migration. Applications can inspect both the origin of the snapshot and the rules the child will use afterward.

If a meter held 8,400 Wh at nonce 100 in that snapshot, the child opens at 8,400 Wh and expects nonce 101 next. The parent can continue to accept readings while the child is being prepared and after it goes live. Later changes on either branch stay on that branch.

**The child starts with an empty key registry.** Each M3ter NFT owner chooses whether to register a key there. Registering the existing key lets the device continue with its existing signed format. The owner can also revoke the key on the parent to stop further updates for that meter there. Adoption by the meter owner and adoption by an application are independent decisions. [M3ter identity](../m3ters.md)

## Who chooses which fork counts?

An application can pin a Rollup address on a specific chain, publish its choice under an ENS name it controls, or follow a name maintained by a community it trusts. Anyone can offer a fork choice through a name they control. Only those who elect to follow that name adopt its changes. Publishing a child, or pointing one prover at it, leaves every other participant’s choice intact.

Consider two cooperatives that initially follow the same parent. The first updates its ENS record to point to a verified child. Its applications that resolve that name can follow the child with their existing contract code. The second keeps its record pointing at the parent and continues using it. Neither cooperative needs the other’s permission. Whoever can update a chosen name or its resolver has influence over *its followers*. An application can make that authority as narrow and visible as its agreement requires. [Building on verified state](applications.md)

A genesis proof establishes historical continuity at one block. It does not choose the most legitimate successor or vouch for the child’s future verification rules. Those judgments belong to the people and applications adopting it.
