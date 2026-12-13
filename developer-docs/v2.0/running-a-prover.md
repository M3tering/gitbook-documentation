---
description: Parallel dissemination, nonce-gap recovery and permissionless proof submission.
---

# Delivery and independent provers

V2 defines no privileged ingestion endpoint or sequencer. A publisher distributes the same signed actions over any configured subset of direct HTTPS, Streamr and Waku. Each prover independently chooses its subscriptions, target Rollup and proving schedule. Interoperability requires a shared route and compatible envelope encoding. Gossip subscribers can collect actions without prior registration with individual publishers.

```text
                        enabled routes operate concurrently

                     +--> HTTPS endpoint ---------> addressed prover
                     |
publisher / gateway -+--> Streamr action stream --> subscribed provers
                     |
                     +--> Waku action topic ------> subscribed provers

          Any prover may receive copies through more than one route.
```

HTTPS requires prior endpoint discovery. Streamr requires agreement on the stream and appropriate publication permissions. Waku requires compatible routing, peers and an agreed action topic. A managed gateway can relay retained actions through its own configured paths when its central publisher is unavailable. Shared gateways, upstream connectivity and common peers can correlate failures across nominally distinct routes. [Reference publisher](https://github.com/M3tering/Console) · [Reference prover](https://github.com/M3tering/Prover/tree/propter-polar-bear)

## Delivery semantics and liveness

Publishers retain pending actions and periodically rebroadcast them. Transport acknowledgements report progress on a route. The finalized nonce on the publisher’s selected Rollup supplies the branch-specific cutoff for retransmission. Identical copies are idempotent for accounting. Distinct signed payloads under the same key and nonce constitute conflicting evidence and must not both contribute to a single history.

A prover can buffer out-of-order arrivals. Only a contiguous suffix beginning at the next expected nonce can advance a meter. A missing nonce stalls that meter while other meters remain eligible. Recovery uses a later rebroadcast, another peer or an archive containing the original signed action. [Archives and recovery](archives.md)

Permissionless submission makes hosted proving substitutable. An application can operate an independent prover to control its own inclusion policy, conditional on access to valid inputs, proving capacity, transaction funding and Ethereum inclusion. Parallel proving is useful across disjoint state words. Batches that contend for the same word may require reproving against the intervening commitment. [Word-level concurrency](state-evaluation-rollup.md)
