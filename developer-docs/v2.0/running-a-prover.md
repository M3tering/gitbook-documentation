---
description: How readings reach known and unknown provers, even when a delivery path fails.
---

# Delivery and independent provers

A publisher should be able to go offline after sharing a signed reading and have someone else prove it. A new prover should be able to start collecting readings without persuading every meter owner to add its URL. These two goals are why v2 supports parallel delivery paths.

| Path a participant can opt into | How a reading reaches a prover |
| --- | --- |
| Direct HTTPS | A publisher sends to a prover whose endpoint it already knows. This gives the two parties a direct route. |
| Streamr | A publisher writes to a M3tering action stream it has permission to publish to. Provers subscribe to that stream. |
| Waku | Publishers and provers use an agreed M3tering action topic and compatible network routing. A publisher can reach subscribers it has never met. |

Each side chooses its own paths. A publisher can use all three **at the same time**. Failure of its HTTPS endpoint need not delay gossip, and a prover can subscribe to both networks without exposing an inbound HTTPS endpoint. Delivery requires at least one reachable path in common. Independent peers and infrastructure matter here. Three paths that all depend on the same gateway can fail together.

## Publish until counted

A publisher retains unproved actions and periodically republishes them, including older nonces in a batch. It can stop retrying an action on a branch once that meter’s nonce in finalized Rollup state covers it. An HTTP acknowledgement or a peer accepting a message only reports delivery on that path.

A receiving prover checks the signature and sequence against its chosen Rollup and recognizes repeated copies. If it sees 43 while 42 is missing, it can retain 43 and obtain 42 from a later broadcast, another peer or an archive. Other meters can advance in the meantime. Gateways that normally rely on a central publisher can use their own configured paths during an outage. The original signed action remains valid through that change of route. [Archives and recovery](archives.md)

Independent implementations also need to agree on the stream or topic and its message envelope. A publisher can batch several actions from one meter while preserving the original signed bytes inside. A prover can extract the same action from any supported envelope and validate it once. Implementers joining existing peers can consult their transport formats. [Reference publisher](https://github.com/M3tering/Console) · [Reference prover](https://github.com/M3tering/Prover/tree/propter-polar-bear)

## Who may prove

Provers gather consecutive actions, compute the resulting accounts and present a proof to the Rollup. Submission is open to anyone who can satisfy the verifier and pay for the transaction. Provers can choose different schedules, data sources and proving infrastructure. If two provers race to update the same storage word, the later submitter must work from the state that Ethereum actually accepted.

An application can run its own prover when timely inclusion matters. It then controls which available actions it collects and when it tries to commit them. It still needs access to the signed readings, the registered keys, proving resources and Ethereum. Readers that only need verified totals can use the Rollup without operating a prover. [Building on verified state](applications.md)
